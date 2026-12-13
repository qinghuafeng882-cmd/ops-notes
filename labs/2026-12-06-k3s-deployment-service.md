# 轻量 K8s（k3s）第二课：Deployment 滚动更新/回滚与 Service 暴露实战

- 日期：2026-12-06（Asia/Shanghai）
- 考点：运维扩展 —— `Deployment` / `ReplicaSet` / `Pod` 三级控制、删 `Pod` 自愈与 `scale` 扩缩容、`RollingUpdate` 滚动更新与 `rollout undo` 回滚、`Service`（`ClusterIP` / `NodePort`）、`Endpoints`/`EndpointSlice`、`CoreDNS` 服务发现及 Rocky 10 `iptables-nft` / `firewalld` 转发核验。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox 7.2），`node2`（`192.168.56.12`，`1 vCPU` / `2.9Gi` 内存 / `2.0Gi` Swap，K3s `v1.37.3+k3s1` / `containerd 2.3.7-k3s1`）+ `node1`（`192.168.56.11`，外部跨机测试客户端），用户 `fqh`
- 状态：完成（`web-deploy` 三级联动/自愈/扩缩容、`nginx:stable-alpine` 滚升 `nginx:alpine` 再回滚、`ClusterIP` 负载均衡与 `CoreDNS` 解析、`NodePort 30080` 跨机访问与内核 `nftables` 路径核验、实验清理全部通过）
- 来源：课堂终端记录。归档时没有重跑

## 目标

脱离裸 `Pod`，在 `node2` 单节点 K3s 上通过 `Deployment` 实现多副本自愈、零中断滚动升级与版本回滚，再通过 `Service`（`ClusterIP` 与 `NodePort`）屏蔽 `Pod` IP 漂移并打通集群内 `CoreDNS` 与 `node1` 跨机访问。

## 关键概念

- **为什么不用裸 `Pod`**：裸 `Pod` 无自愈（节点异常或被删不自动补建）、无多副本扩缩与版本回退能力，且重建后 `Pod` IP 必定漂移。
- **`Deployment` → `ReplicaSet`（`RS`）→ `Pod` 三级控制**：
  - `Deployment`（`apiVersion: apps/v1`）管版本演进与发布策略；下属 `ReplicaSet` 靠 `spec.selector.matchLabels` 死盯并维持 `replicas` 数量；
  - `spec.selector.matchLabels` 必须能匹配 `spec.template.metadata.labels`，否则 `kubectl apply` 提交阶段直接报错拒绝；
  - `Pod` 模板（`spec.template`）任何变更都会计算新的 `pod-template-hash` 并生成新的 `ReplicaSet`。
- **滚动更新（`RollingUpdate`）与回滚机制**：
  - 默认策略为 `RollingUpdate`，默认参数 `maxSurge: 25%`（向上取整）与 `maxUnavailable: 25%`（向下取整）；本课 `3` 副本实测节奏为「先起 1 新 `Pod`（`0→1`）→ 就绪后停 1 旧 `Pod`（`3→2`）」，保证在线副本始终 ≥ `3`；
  - 旧 `ReplicaSet` 副本缩至 `0` 后默认保留（`revisionHistoryLimit` 默认 `10`），供 `kubectl rollout undo` 直接复用拉起；版本序号只增不减（回滚后由 `1` 复用递增为 `3`）；
  - 新版 `kubectl` 已移除 `--record`，改用 `kubectl annotate ... kubernetes.io/change-cause="..." --overwrite` 记录变更原因（注：先 `annotate` 再 `set image` 会使旧版与新版显示同一 `CHANGE-CAUSE`，核对实际镜像需用 `--revision=<N>`）。
- **`Service`（`v1`）核心要素与 `ClusterIP` vs `NodePort`**：
  - **语法差异**：`Deployment` 用 `spec.selector.matchLabels`，而 `Service` 直接在 `spec.selector` 下写键值对（无 `matchLabels` 一层）；
  - **三端口分工**：`nodePort`（外部访节点端口，默认范围 `30000–32767`）→ `port`（`ClusterIP` / 集群内 `Service` 端口）→ `targetPort`（后端 `Pod` 容器实际监听端口）；
  - **动态后端发现**：`Service` 靠 `Label Selector` 自动维护 `Endpoints`（`v1.33+` 提示 `Endpoints` 弃用，主推分片对象 `EndpointSlice`），屏蔽 `Pod` IP 变化；
  - **`CoreDNS`（`10.43.0.10`）**：`kubelet` 向 `Pod` 注入 `/etc/resolv.conf`（`nameserver 10.43.0.10`，`search default.svc.cluster.local ...`），使 `Pod` 内可直接访问 `http://web-svc` 或 `http://web-svc.default.svc.cluster.local`，而宿主机 Shell 走本地 DNS 无法解析集群内部服务名。
- **`kube-proxy` `iptables-nft` 转发与 Rocky 10 `firewalld` 边界**：
  - `k3s` 的 `kube-proxy` 在 `iptables-nft` 模式下不在用户态 `bind` 端口套接字（`ss -lntup` 搜不到 `30080`），而是在内核 `ip nat` `KUBE-NODEPORTS`（`PREROUTING`）直接做 `DNAT`；
  - 经过 `PREROUTING` `DNAT` 的跨机 `NodePort` 流量目标已变成 `Pod` IP（`10.42.0.x`），不再进 `filter_INPUT`，而是走 `filter_FORWARD`，并命中 Rocky 10 `inet firewalld` `filter_FORWARD` 默认规则 `ct status dnat accept` 直接放行。

## 关键步骤

```bash
# —— Step 1：node2 环境前置巡检（1 vCPU / 2.9Gi 稳态、无测试残留） ——
uptime; free -h
# 06:52:44 up 21:40; Mem 2.9Gi (used 1.5Gi, available 1.4Gi); Swap 2.0Gi (0B used)
systemctl is-active k3s nginx prometheus-node-exporter     # 3 项均为 active
kubectl get nodes -o wide                                # node2.lab.example Ready v1.37.3+k3s1 192.168.56.12
kubectl get all                                          # 仅默认 service/kubernetes (10.43.0.1)
sudo /usr/local/bin/crictl images                        # 本地已缓存 docker.io/library/nginx:alpine (28.8MB)
```

```bash
# —— Step 2：创建 web-deploy.yaml，验证三级对象、删 Pod 自愈（IP 漂移）与扩缩容 ——
cd ~/k3s-lab
cat << 'EOF' > web-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deploy
  labels:
    app: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:stable-alpine
          ports:
            - containerPort: 80
EOF

kubectl apply -f web-deploy.yaml
kubectl rollout status deployment/web-deploy --timeout=90s
kubectl get deploy,rs,pods -l app=web -o wide
# deploy/web-deploy 2/2; rs/web-deploy-55fbf6bc44 2/2; Pod lrjs5 (10.42.0.10), tb24n (10.42.0.11)

kubectl delete pod web-deploy-55fbf6bc44-lrjs5
kubectl get pods -l app=web -o wide
# 自动补起 web-deploy-55fbf6bc44-bkd9t (10.42.0.12)，IP 从 10.42.0.10 漂移为 10.42.0.12

kubectl scale deployment/web-deploy --replicas=3
kubectl rollout status deployment/web-deploy --timeout=60s
kubectl get deploy,rs,pods -l app=web -o wide            # 3/3 Running: bkd9t (.12), pzqzw (.13), tb24n (.11)
curl -sS -I http://10.42.0.11 | head -n 5                # HTTP/1.1 200 OK; Server: nginx/1.30.8
```

```bash
# —— Step 3：滚动更新至 nginx:alpine、核对历史模板并一键回滚 ——
kubectl annotate deployment/web-deploy kubernetes.io/change-cause="upgrade to nginx:alpine" --overwrite
kubectl set image deployment/web-deploy web=nginx:alpine
kubectl rollout status deployment/web-deploy --timeout=90s
kubectl get deploy,rs,pods -l app=web -o wide
# 旧 rs/web-deploy-55fbf6bc44 降为 0/0/0（保留）; 新 rs/web-deploy-6c978fcdf4 3/3/3 (10.42.0.14/.15/.16)
kubectl rollout history deployment/web-deploy            # REVISION 1 与 2 均继承显示 upgrade to nginx:alpine
kubectl describe deployment web-deploy | grep -A 8 -E 'StrategyType|Events:'
# RollingUpdateStrategy: 25% max unavailable, 25% max surge; Events: 6c978fcdf4 0->1, 55fbf6bc44 3->2, 6c978fcdf4 1->2, 55fbf6bc44 2->1

curl -sS -I http://10.42.0.14 | head -n 5                # HTTP/1.1 200 OK; Server: nginx/1.31.10
kubectl rollout history deployment/web-deploy --revision=1   # 确认 REVISION 1 模板镜像为 nginx:stable-alpine
kubectl rollout undo deployment/web-deploy
# 提示 Warning: rollout undo 不更新 last-applied-configuration，需与 YAML 对齐
kubectl rollout status deployment/web-deploy --timeout=90s
kubectl get deploy,rs,pods -l app=web -o wide
# rs/55fbf6bc44 恢复 3/3/3 (10.42.0.17/.18/.19), rs/6c978fcdf4 降至 0/0/0
kubectl rollout history deployment/web-deploy            # REVISION 保留 2 与 3（原 1 复用递增为 3）
```

```bash
# —— Step 4：创建 ClusterIP Service，实测负载均衡与 CoreDNS 服务发现 ——
cd ~/k3s-lab
cat << 'EOF' > web-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  labels:
    app: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
EOF

kubectl apply -f web-svc.yaml
kubectl get svc,endpoints web-svc -o wide
# Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
# web-svc ClusterIP 10.43.185.108:80; endpoints 10.42.0.17:80,10.42.0.18:80,10.42.0.19:80
kubectl describe svc web-svc                             # Session Affinity: None; Internal Traffic Policy: Cluster

for i in $(seq 1 6); do curl -sS -o /dev/null -w "req-$i: %{http_code}\n" http://10.43.185.108; done  # 6 次均 200
curl -sS -I http://10.43.185.108 | head -n 5             # Server: nginx/1.30.8（实证回滚生效）
kubectl logs -l app=web --prefix --tail=5                # 流量分散命中 66qdh(HEAD)、dbsbq(2次GET)、qvm6m(4次GET)

getent hosts web-svc || echo "host DNS cannot resolve web-svc"   # 宿主机走 search lab.example 返回假 IP 198.18.2.175
kubectl exec web-deploy-55fbf6bc44-66qdh -- sh -c 'cat /etc/resolv.conf; nslookup web-svc; wget -qS -O /dev/null http://web-svc 2>&1 | head -n 5'
# Pod 内 nameserver 10.43.0.10, search 首项 default.svc.cluster.local -> 解析 10.43.185.108 -> HTTP/1.1 200 OK (nginx/1.30.8)
```

```bash
# —— Step 5：切换 NodePort 30080，node1 跨机实测、核对内核 nftables 规则并清理 ——
cd ~/k3s-lab
cat << 'EOF' > web-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  labels:
    app: web
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
EOF

kubectl apply -f web-svc.yaml
kubectl get svc web-svc -o wide                          # NodePort 10.43.185.108 80:30080/TCP
sudo ss -lntup | grep 30080 || echo "no ss listener for 30080"   # 输出 no ss listener for 30080
curl -sS -I http://192.168.56.12:30080 | head -n 5       # node2 本机 200 OK (nginx/1.30.8)
sudo firewall-cmd --list-ports                           # 6443/tcp 8088/tcp（未开 30080/tcp）

# 在 node1 (192.168.56.11) 执行跨机访问：
curl --connect-timeout 3 -sS -I http://192.168.56.12:30080 | head -n 5   # 直接 200 OK (nginx/1.30.8)

# 回到 node2 查内核放行路径并清理资源：
sudo nft list chain inet firewalld filter_FORWARD        # 含 ct status dnat accept
sudo nft list ruleset | grep -E -B 1 -A 2 '30080|KUBE-NODEPORTS' | head -n 20
# KUBE-SERVICES 命中 fib daddr type local 跳 KUBE-NODEPORTS -> tcp dport 30080 counter packets 2 bytes 120
kubectl delete -f web-svc.yaml -f web-deploy.yaml
kubectl get all && free -h                               # 恢复仅 service/kubernetes; Mem available 1.3Gi, Swap 0B used
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `Deployment` 三级控制、自愈与扩容 | `apply`、`delete pod`、`scale --replicas=3` | 删 `Pod` 自动重建（IP 漂移为 `.12`），扩至 `3/3` | ✅ |
| 滚动更新与一键回滚 | `set image`、`rollout history --revision=1`、`rollout undo` | `1.30.8 → 1.31.10 → 1.30.8`，旧 `RS` 保留复用（版本 `1→3`） | ✅ |
| `ClusterIP` 负载均衡与 `CoreDNS` | 连打 `10.43.185.108`、`logs --prefix`、`exec nslookup/wget` | 6 次 `200` 分流多副本，Pod 内 `10.43.0.10` 解析 `web-svc` 通 | ✅ |
| `NodePort 30080` 跨机访问与内核路径 | `node1` `curl 192.168.56.12:30080`、`nft list` | `node1` 直接 `200 OK`，`KUBE-NODEPORTS` 计数 `2` 且 `ct status dnat accept` 放行 | ✅ |
| 实验清理与节点资源余量 | `kubectl delete -f`、`kubectl get all`、`free -h` | 仅剩 `service/kubernetes`，`available 1.3Gi` | ✅ |
| 重启后仍生效 | — | 测试资源已按课末清理，YAML 保存在 `~/k3s-lab/` | 未验证（测试资源已清理） |

## 踩坑

- 先运行 `kubectl annotate deployment/web-deploy kubernetes.io/change-cause=...` 再运行 `kubectl set image` → `rollout history` 中 `REVISION 1` 与 `2` 显示了同一条变更原因 → `annotate` 立即同步到当前服役 `ReplicaSet`（`REVISION 1`），随后新版本再复制一份 → 核对历史版本实际镜像改用 `kubectl rollout history deployment/web-deploy --revision=<N>`，生产以 Git 声明式 YAML 历史为准。
- 执行 `kubectl rollout undo` → 终端输出 `Warning` 提示不会回写 `last-applied-configuration`，且此前命令式 `scale --replicas=3` 已使集群与本地 `web-deploy.yaml`（`replicas: 2`）产生漂移 → 应急回滚后须同步修改本地/Git YAML 清单再用 `kubectl apply` 对齐。
- 宿主机运行 `getent hosts web-svc` 返回 `198.18.2.175 web-svc.lab.example` 而非 `10.43.185.108` → 宿主机携带 `search lab.example` 命中外部虚 DNS，而 `CoreDNS`（`10.43.0.10`）仅由 `kubelet` 注入 `Pod` 内 `/etc/resolv.conf` 且把 `default.svc.cluster.local` 排在首位 → 集群内服务域名必须在 `Pod` 内验证。
- `NodePort 30080` 生效后 `sudo ss -lntup | grep 30080` 为空且 `firewalld` 未开放 `30080/tcp`，但 `node1` 跨机仍直接 `200 OK` → `k3s` `kube-proxy`（`iptables-nft`）不在用户态监听端口，而是在 `PREROUTING` `KUBE-NODEPORTS` 直接 `DNAT` 为 `Pod` IP，转走 `filter_FORWARD` 并命中 Rocky 10 `firewalld` 默认规则 `ct status dnat accept` → 排查 `NodePort` 须查 `kubectl get svc` 与 `nft list ruleset`（`KUBE-NODEPORTS`），不要只看 `ss -lntup`。

## 卡点 / 没想明白的

- 全程实操命令零报错、零拼写失误。
- 课后第 5 题回答「会直接报错」结论方向正确但过于简略，面试回答需补全「在 `kubectl apply` 提交校验阶段因 `selector` 与 `template` 标签不匹配被直接拒绝，不会创建资源」，分清提交期拦截与运行期失败。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 `Service` 清单中常见 `port`、`targetPort` 和 `nodePort` 三个端口字段，其中 **`targetPort`** 代表的是哪一侧的端口？
<details><summary>批改要点</summary>

后端 `Pod` 容器实际监听的端口（如本课 Nginx 容器的 `80` 端口）。1 分（可补充区分：`port` 是 `Service` 自己的虚拟 IP 端口，`nodePort` 是宿主机对外映射端口）。
</details>

2. （解释原因）今天执行完滚动更新（从 `nginx:stable-alpine` 升到 `nginx:alpine`）后，为什么系统里同时出现了两个 `ReplicaSet`，而且旧的 `web-deploy-55fbf6bc44` 副本数降到 `0` 后并没有被直接删除？
<details><summary>批改要点</summary>

每次修改 `Pod` 模板（如换镜像）都会计算新的 `pod-template-hash` 并生成对应的 `ReplicaSet`；旧 `ReplicaSet` 缩容到 `0` 后默认保留（受 `revisionHistoryLimit` 控制，默认 `10`），专门用于在故障时执行 `kubectl rollout undo` 秒级拉起回滚。1 分。
</details>

3. （应用新场景）假设你在同一集群（`default` 命名空间）里又起了一个新的调试 `Pod`，想从这个 `Pod` 内部通过今天建的 `web-svc` 访问后端服务、且不写死可能会变的虚拟 IP，在 `curl` 或 `wget` 里应该直接填写什么访问地址（短名或完整域名任写一种）？
<details><summary>批改要点</summary>

`http://web-svc`（或 `web-svc`、`http://web-svc.default.svc.cluster.local`），由 `Pod` 内 `CoreDNS`（`10.43.0.10`）结合 `search default.svc.cluster.local` 自动解析。1 分（建议命令行习惯写完整协议 `http://web-svc`）。
</details>

4. （排障）创建 `nodePort: 30080` 的 `Service` 后，我们在 `node2` 上执行 `sudo ss -lntup | grep 30080` 却一条监听记录都没查到，但 `node1` 跨机访问 `192.168.56.12:30080` 依然正常返回 `200 OK`。为什么 `ss -lntup` 看不到 `30080` 端口监听？
<details><summary>批改要点</summary>

`k3s` 的 `kube-proxy` 在 `iptables-nft` 模式下不在用户态 `bind` 端口套接字，而是在内核 `nftables`（`ip nat` `KUBE-NODEPORTS`）写入转发规则，在 `PREROUTING` 阶段直接 `DNAT` 转发到后端 `Pod` IP。1 分。
</details>

5. （反事实）写 `web-deploy.yaml` 时，如果在 `spec.selector.matchLabels` 里写 `app: web`，但在下面的 `spec.template.metadata.labels` 里不小心写成了 `app: api` 就直接运行 `kubectl apply -f web-deploy.yaml`，会发生什么结果？
<details><summary>批改要点</summary>

会直接报错（`kubectl apply` 提交阶段即被校验拒绝，不会创建出 `Deployment` 与失控 `Pod`，提示 `selector` 与 `template` 标签不匹配）。1 分（可优化：面试回答避免仅说「会直接报错」四个字，须点明是「提交校验阶段被拒绝、资源不会落地」）。
</details>

作答结果：5/5。整体掌握扎实；需注意的表达薄弱点：Q5 回答偏简略，面试口述须明确「在 `apply` 提交阶段被拒绝、不会创建资源」而非只答「会直接报错」。

## 复习记录

起算日是 12-06。

- [x] D+1（12-08，1.5/2（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；攻克课后 Q5 表达薄弱点，完整答出 `kubectl apply` 配置校验阶段即被拦截、资源未落地；扣分点：将 K3s `CoreDNS`（`10.43.0.10`）误写成 Docker 内嵌 DNS `127.0.0.11`，且未点明 `kubelet` 仅向 `Pod` 注入 `/etc/resolv.conf` 而宿主机走本地 DNS（`node2` 宿主机本身可通 `ClusterIP`），需在 `D+3（12-09）` 复测）
- [x] D+3（12-09，1/1（合并复习，四篇六题合计 4.0/6，不是本篇单独 6 题）；复测通过：明确答出 `CoreDNS` 与 `kubelet` 仅向 `Pod` 生成 `/etc/resolv.conf` 而宿主机不写入故走本地 DNS（顺带强化 `CoreDNS` 地址为 `10.43.0.10`））
- [x] D+7（12-13，1.5/2（合并复习，三篇六题合计 4.5/6，不是本篇单独 6 题）；答对 `targetPort` 与 `kube-proxy` `iptables-nft` `DNAT` 转发原理；扣分点（0.5 分）：误以为 `NodePort` “直接绕开了 `firewalld`”且漏提“不在用户态 `bind` 端口套接字”，实际是 `PREROUTING DNAT` 改目标为 `Pod` IP 后转进 `inet firewalld` `filter_FORWARD` 并命中 `ct status dnat accept` 放行）
