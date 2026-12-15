# 轻量 K8s（k3s）第四课：Ingress 七层路由、Traefik 避让宿主机端口与 TLS 终结

- 日期：2026-12-08（Asia/Shanghai）
- 考点：运维扩展 —— `Ingress`（`networking.k8s.io/v1`）与 `Ingress Controller`（`Traefik`）解耦架构、`HelmChartConfig` 避让宿主机 `80`/`8088`/`443` 改 `NodePort`（`30080`/`30443`）、基于域名（`Host`）与路径（`Exact` vs `Prefix`）路由、`kubernetes.io/tls` `Secret` 与 `TLS` 终结，及 `Chart v40+` `service.spec.type` 变更与 `Prefix` 匹配差异排查。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox 7.2），`node2`（`192.168.56.12`，`1 vCPU` / `2.9Gi` 内存 / `2.0Gi` Swap，K3s `v1.37.3+k3s1` / `containerd 2.3.7-k3s1`，保留宿主 Nginx `80`/`8088`、`node_exporter` `9100`）+ `node1`（`192.168.56.11`，跨机测试客户端），用户 `fqh`
- 状态：完成（`HelmChartConfig` 修正 `service.spec.type: NodePort` 撤除 `svclb-traefik`、`app-v1`/`app-v2` 双后端部署、自签多域名 `SAN` TLS 证书、跨机域名/路径分流及 `TLSv1.3` 终结、`/v10` 行为复验与测试资源清理全部通过）
- 来源：课堂终端记录。归档时没有重跑

## 目标

在不冲突 `node2` 宿主机 `80`/`8088` 与预留 `443` 的前提下，通过 `HelmChartConfig` 启用 K3s 内置 `Traefik` 入口控制器并固定为 `NodePort`（`30080`/`30443`），跑通基于域名与路径的七层分流以及 `HTTPS` `TLS` 终结。

## 关键概念

- **为什么需要 `Ingress`（L4 `Service` vs L7 `Ingress`）**：
  - `NodePort` 工作在四层（`L4` 传输层），每暴露一个服务就占一个 `30000–32767` 高位端口且看不懂 HTTP `Host` 与 `Path`；
  - `Ingress` 工作在七层（`L7` 应用层），对外只需统一入口端口，对内按**域名（Host）**和 **URL 路径（Path）**分发至不同后端 `ClusterIP Service`，并在网关层统一做 **`TLS` 终结（TLS Termination）**。
- **`Ingress` 清单与 `Ingress Controller` 解耦**：
  - `kind: Ingress` 本身只是存在 `kube-apiserver`（K3s 底层为 `SQLite`）里的静态路由规则声明，自己不监听端口也不转发流量；
  - 真正监听端口并动态执行转发的是后台运行的 **`Ingress Controller`（入口控制器，如 `Traefik`）** Pod；多控制器靠 `IngressClass` 与 `spec.ingressClassName` 绑定。
- **行业现状与组件选型**：
  - 社区版 `ingress-nginx` 已于 `2026-03` 正式退役（Retired），不再提供版本发布与安全补丁；业界转向仍积极维护的 `Traefik` 等控制器或新一代 `Gateway API`（K3s 默认预装其 `CRD`）。
  - **避让宿主端口方案选型**：通过 `HelmChartConfig` 将 K3s 内置 `Traefik` Service 改为 `NodePort`（`30080`/`30443`），相比保留默认 `LoadBalancer` 改 `exposedPort` 能彻底停掉 `svclb-traefik` `DaemonSet` Pod、不占宿主机 `hostPort` 且最省内存，同时直接复用 `NodePort` `iptables-nft DNAT` 通路。
- **`Helm` 与 `HelmChartConfig`**：
  - `Helm` 是 K8s 的包管理器（类比 `dnf`/`apt`），`HelmChart` 是带 YAML 模板与默认 `values.yaml` 的安装包；
  - K3s 内置 `helm-controller`，在 `/var/lib/rancher/k3s/server/manifests/traefik-config.yaml` 放置同名同命名空间（`kube-system`）的 `HelmChartConfig`，即可通过 `spec.valuesContent`（YAML 字面块标量 `|-`）覆盖内置 `Traefik` 参数。
  - **版本边界**：Traefik Helm Chart **`v40+`** 已将 `service.type` 改为 **`service.spec.type`**；写成旧版 `service.type` 会被静默忽略并回退默认的 `LoadBalancer`。
- **路径匹配、`URI` 透传与 `TLS` 约定**：
  - `URI`（统一资源标识符，Nginx `$request_uri` 常指域名后路径+参数）vs `URL`（统一资源定位符，含协议、主机、端口的完整地址；所有 URL 都是 URI）；
  - `Ingress` 默认**原样透传**请求 `URI`（不会自动剥离 `/v1` 这类匹配前缀）；
  - **`pathType`**：`Exact` 严格全字符匹配且优先级高于 `Prefix`；按 K8s 标准规范 `Prefix` 按 `/` 分段匹配，但 **K3s 默认 `Traefik` 将 `Prefix` 译为字符级 `PathPrefix`（需显式设 `providers.kubernetesIngress.strictPrefixMatching: true` 才按 `/` 分段）**；
  - `TLS` `Secret` 必须使用 `type: kubernetes.io/tls`，`data:` 下固定键名为 `tls.crt` 与 `tls.key`。

## 关键步骤

```bash
# —— Step 1：node2 基线与端口现状巡检 ——
free -h                                                    # Mem 2.9Gi, available 1.4Gi, Swap 0B used
systemctl is-active k3s nginx prometheus-node-exporter     # 3 项均为 active
sudo ss -lntup | grep -E ':(80|443|6443|8088|9100|10250|30080|30443)\b'
# nginx 8088/80、k3s-server 10250/6443、prometheus-node 9100；443/30080/30443 空闲
sudo cat /etc/rancher/k3s/config.yaml                      # 原含 disable: [traefik]
sudo ls -la /var/lib/rancher/k3s/server/manifests/         # 无 traefik.yaml 与 traefik-config.yaml
kubectl get pods -A -o wide                                # 仅 coredns, helm-install-gateway-api-crd, local-path-provisioner, metrics-server
```

```bash
# —— Step 2：先落盘 HelmChartConfig 再启用 Traefik；遇 Chart v40+ service.type 静默失效并修正 ——
# 2A) 首次按旧写法写了 service.type: NodePort，重启 k3s 后排查异常：
sudo tee /var/lib/rancher/k3s/server/manifests/traefik-config.yaml >/dev/null << 'EOF'
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: traefik
  namespace: kube-system
spec:
  valuesContent: |-
    service:
      type: NodePort
    ports:
      web:
        nodePort: 30080
      websecure:
        nodePort: 30443
EOF
sudo chmod 600 /var/lib/rancher/k3s/server/manifests/traefik-config.yaml

sudo cp /etc/rancher/k3s/config.yaml /etc/rancher/k3s/config.yaml.bak
sudo tee /etc/rancher/k3s/config.yaml >/dev/null << 'EOF'
node-ip: "192.168.56.12"
tls-san:
  - "192.168.56.12"
  - "node2"
selinux: true
EOF
sudo systemctl restart k3s
systemctl is-active k3s                                    # active

kubectl -n kube-system get helmchartconfigs,pods,svc -o wide
# 发现异常：svclb-traefik-6cb61bba-94rhc (2/2 Running) 被拉起，service/traefik TYPE 仍为 LoadBalancer (192.168.56.12, 80:30080/443:30443)
kubectl get ingressclasses                                 # traefik (default) traefik.io/ingress-controller
sudo ss -lntup | grep -E ':(80|443|8088|30080|30443)\b'    # 仅见 nginx 8088/80，未见 svclb 占用 443

# 2B) 核实内置 HelmChart 原厂结构与 nftables 抢端口规则，随后改为新版 service.spec.type: NodePort：
kubectl -n kube-system get helmchart traefik -o yaml | grep -A 8 'service:'
# 见原生配置使用 service.spec.ipFamilyPolicy: "PreferDualStack"
sudo nft list ruleset | grep -E -B 1 -A 2 'HOSTPORT|svclb|80|443' | head -n 30
# KUBE-SERVICES 中已挂上 ip daddr 192.168.56.12 tcp dport 80/443 跳转链，同时存在 CNI-HOSTPORT-DNAT

sudo tee /var/lib/rancher/k3s/server/manifests/traefik-config.yaml >/dev/null << 'EOF'
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: traefik
  namespace: kube-system
spec:
  valuesContent: |-
    service:
      spec:
        type: NodePort
    ports:
      web:
        nodePort: 30080
      websecure:
        nodePort: 30443
EOF
sudo chmod 600 /var/lib/rancher/k3s/server/manifests/traefik-config.yaml

kubectl -n kube-system get pods,svc -o wide
# helm-install-traefik-fft4h Completed; svclb-traefik 自动销毁消失; traefik-587fc9b5d6-bh6ht 1/1 Running
# service/traefik TYPE 变为 NodePort, EXTERNAL-IP <none>, PORT(S) 80:30080/TCP,443:30443/TCP
sudo nft list ruleset | grep -E 'HOSTPORT|30080|30443'
# 仅剩 30080/30443 转发规则与 CNI 空框架链，不再截流 192.168.56.12:80/443
```

```bash
# —— Step 3：部署 app-v1 / app-v2 业务后端与 ClusterIP Service ——
cd ~/k3s-lab
cat << 'EOF' > ingress-demo-apps.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-v1-conf
data:
  default.conf: |
    server {
        listen 80;
        default_type text/plain;
        location / {
            return 200 "backend=app-v1 uri=$request_uri host=$http_host\n";
        }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-v1
  labels:
    app: app-v1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-v1
  template:
    metadata:
      labels:
        app: app-v1
    spec:
      containers:
        - name: web
          image: nginx:alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: conf
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
              readOnly: true
      volumes:
        - name: conf
          configMap:
            name: app-v1-conf
---
apiVersion: v1
kind: Service
metadata:
  name: app-v1-svc
spec:
  type: ClusterIP
  selector:
    app: app-v1
  ports:
    - name: http
      port: 80
      targetPort: 80
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-v2-conf
data:
  default.conf: |
    server {
        listen 80;
        default_type text/plain;
        location / {
            return 200 "backend=app-v2 uri=$request_uri host=$http_host\n";
        }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-v2
  labels:
    app: app-v2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-v2
  template:
    metadata:
      labels:
        app: app-v2
    spec:
      containers:
        - name: web
          image: nginx:alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: conf
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
              readOnly: true
      volumes:
        - name: conf
          configMap:
            name: app-v2-conf
---
apiVersion: v1
kind: Service
metadata:
  name: app-v2-svc
spec:
  type: ClusterIP
  selector:
    app: app-v2
  ports:
    - name: http
      port: 80
      targetPort: 80
EOF

kubectl apply -f ingress-demo-apps.yaml
kubectl rollout status deployment/app-v1 --timeout=60s
kubectl rollout status deployment/app-v2 --timeout=60s
kubectl get pods,svc -o wide
# app-v1 (10.42.0.33) / app-v2 (10.42.0.34) 均 1/1 Running; app-v1-svc 10.43.52.70, app-v2-svc 10.43.113.5
```

```bash
# —— Step 4：补装 openssl 生成多域名自签 TLS Secret，创建 demo-ingress.yaml ——
cd ~/k3s-lab
curl -sS http://10.43.52.70                                 # backend=app-v1 uri=/ host=10.43.52.70
curl -sS http://10.43.113.5                                # backend=app-v2 uri=/ host=10.43.113.5

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout lab-tls.key -out lab-tls.crt \
  -subj "/CN=portal.lab.example" \
  -addext "subjectAltName=DNS:v1.lab.example,DNS:v2.lab.example,DNS:portal.lab.example"
# 首次报 -bash: openssl: command not found；误查一次 dnf provides openssh 后，执行 sudo dnf install openssl 安装 1:3.5.9-1.el10_3 后成功生成

kubectl create secret tls lab-tls --cert=lab-tls.crt --key=lab-tls.key --dry-run=client -o yaml > lab-tls-secret.yaml

cat << 'EOF' > demo-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - v1.lab.example
        - v2.lab.example
        - portal.lab.example
      secretName: lab-tls
  rules:
    - host: v1.lab.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app-v1-svc
                port:
                  number: 80
    - host: v2.lab.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app-v2-svc
                port:
                  number: 80
    - host: portal.lab.example
      http:
        paths:
          - path: /v1/admin
            pathType: Exact
            backend:
              service:
                name: app-v2-svc
                port:
                  number: 80
          - path: /v1
            pathType: Prefix
            backend:
              service:
                name: app-v1-svc
                port:
                  number: 80
          - path: /v2
            pathType: Prefix
            backend:
              service:
                name: app-v2-svc
                port:
                  number: 80
EOF

kubectl apply -f lab-tls-secret.yaml -f demo-ingress.yaml
sleep 3
kubectl get secret lab-tls                                 # TYPE kubernetes.io/tls, DATA 2
kubectl get ingress demo-ingress -o wide                   # CLASS traefik, PORTS 80, 443
kubectl describe ingress demo-ingress
# TLS: lab-tls terminates v1/v2/portal.lab.example; Rules 全部关联到 10.42.0.33:80 / 10.42.0.34:80
```

```bash
# —— Step 5：node1 跨机全方位验收路由与 TLS 终结，node2 清理业务测试资源 ——
# 5A) 在 node1 执行跨机测试：
curl -sS -I --connect-timeout 3 http://192.168.56.12:80 | head -n 5
# HTTP/1.1 200 OK; Server: nginx/1.26.3（宿主机 Nginx 毫发无损）

curl -sS --connect-timeout 3 --resolve v1.lab.example:30080:192.168.56.12 http://v1.lab.example:30080/
# backend=app-v1 uri=/ host=v1.lab.example:30080
curl -sS --connect-timeout 3 --resolve v2.lab.example:30080:192.168.56.12 http://v2.lab.example:30080/
# backend=app-v2 uri=/ host=v2.lab.example:30080

curl -sS --connect-timeout 3 --resolve portal.lab.example:30080:192.168.56.12 http://portal.lab.example:30080/v1/users
# backend=app-v1 uri=/v1/users host=portal.lab.example:30080（URI 原样透传）
curl -sS --connect-timeout 3 --resolve portal.lab.example:30080:192.168.56.12 http://portal.lab.example:30080/v1/admin
# backend=app-v2 uri=/v1/admin host=portal.lab.example:30080（Exact 压过 Prefix）
curl -sS --connect-timeout 3 --resolve portal.lab.example:30080:192.168.56.12 http://portal.lab.example:30080/v1/admin/1
# backend=app-v1 uri=/v1/admin/1 host=portal.lab.example:30080（回落 /v1 Prefix）

curl -sS --connect-timeout 3 -o /dev/null -w "path=/v10 status=%{http_code}\n" --resolve portal.lab.example:30080:192.168.56.12 http://portal.lab.example:30080/v10
# path=/v10 status=200
curl -sS --connect-timeout 3 --resolve portal.lab.example:30080:192.168.56.12 http://portal.lab.example:30080/v10
# backend=app-v1 uri=/v10 host=portal.lab.example:30080（证实 Traefik 默认按字符前缀匹配）
curl -sS --connect-timeout 3 -o /dev/null -w "bare-ip status=%{http_code}\n" http://192.168.56.12:30080/
# bare-ip status=404

curl -ksS --connect-timeout 3 --resolve portal.lab.example:30443:192.168.56.12 https://portal.lab.example:30443/v1/users
# backend=app-v1 uri=/v1/users host=portal.lab.example:30443
curl -vk --connect-timeout 3 --resolve portal.lab.example:30443:192.168.56.12 https://portal.lab.example:30443/v2/health
# TLSv1.3 / ALPN h2, Server certificate subject: CN=portal.lab.example (self-signed), HTTP/2 200, server: nginx/1.31.10
# backend=app-v2 uri=/v2/health host=portal.lab.example:30443

# 5B) 在 node2 清理业务资源并保留稳态 Traefik (NodePort 30080/30443)：
cd ~/k3s-lab
kubectl delete -f demo-ingress.yaml -f lab-tls-secret.yaml -f ingress-demo-apps.yaml
kubectl get all,ingress,secret                             # 仅剩 service/kubernetes
kubectl -n kube-system get pods,svc                        # traefik 1/1 Running, NodePort 80:30080/TCP,443:30443/TCP
free -h                                                    # Mem 2.9Gi, available 1.2Gi, Swap 524Ki used
ls -la ~/k3s-lab/                                          # 保留含本课 3 份 YAML 及测试证书在内的 14 个文件（共 12 份 YAML）
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `Traefik` 启用与 `NodePort` 避让 | `kubectl -n kube-system get pods,svc`、`ss -lntup`、`nft list ruleset` | `traefik` `NodePort 30080/30443`，无 `svclb-traefik`，宿主机 `80`/`8088` 仍属 `nginx` 且无截流 | ✅ |
| 宿主机 `80` 与容器后端隔离 | `node1` `curl -I http://192.168.56.12:80` | 宿主机返回 `nginx/1.26.3`，不与 `Ingress` 容器（`nginx/1.31.10`）混流 | ✅ |
| 域名与路径（`Exact`/`Prefix`）分流 | `node1` `curl --resolve ... :30080`（`v1`/`v2`/`portal`、`/v1/users`、`/v1/admin`、`/v1/admin/1`、裸 IP） | 域名分流准确、`/v1/admin` 走 `app-v2`、`/v1/admin/1` 回落 `app-v1`、裸 IP `404`、`URI` 原样透传（注：`/v10` 因 Traefik 默认字符前缀匹配进 `app-v1`） | ✅ |
| `HTTPS` `TLS` 终结 | `node1` `curl -vk --resolve ... https://portal.lab.example:30443/v2/health` | `TLSv1.3` 握手返回 `CN=portal.lab.example` 自签证书，解密后由 `app-v2` 返回 `200` | ✅ |
| 课末清理与节点余量 | `kubectl delete -f`、`get all,ingress,secret`、`free -h` | 测试业务全删，仅留 `traefik` `NodePort`，`available 1.2Gi` | ✅ |
| 重启后仍生效 | — | 业务资源按课末清理（YAML 留存 `~/k3s-lab/`）；`traefik-config.yaml` 与 `config.yaml` 已落盘，本课未执行整机重启 | 未验证（未执行整机重启） |

## 踩坑

- **Traefik Helm Chart `v40+` 破坏性变更导致 `NodePort` 配置静默失效** → 首次按旧版写法在 `traefik-config.yaml` 写 `service.type: NodePort`，重启 `k3s` 后 `service/traefik` 仍为 `LoadBalancer`（`192.168.56.12`）且拉起 `svclb-traefik` → 核对集群内 `helmchart traefik` 原厂结构及官方变更得知 `v40+` 将 `type` 移入 `service.spec.type`（旧键静默忽略）→ 改为 `service.spec.type: NodePort` 后，`svclb-traefik` 自动销毁，内核不再截流 `80`/`443`。
- **`svclb-traefik` `hostPort` 在 `ss -lntup` 下隐身** → `svclb-traefik` 为 `2/2 Running` 时，宿主机 `ss -lntup` 只见宿主 `nginx` 监听 `80`/`8088`、看不到 `443` 进程 → `svclb` 通过 `CNI portmap` 插件在内核 `nftables`/`iptables`（`CNI-HOSTPORT-DNAT` 与 `KUBE-SERVICES`）做 `DNAT`，不在用户态 `bind()` 端口套接字 → 不能仅靠 `ss -lntup` 排查端口冲突，须联查 `kubectl -n kube-system get pods,svc` 与按端口过滤的 `nft list ruleset`。
- **Rocky Linux 10 最小化安装缺失 `openssl` 命令行工具** → 执行 `openssl req` 报 `-bash: openssl: command not found`（期间曾误查 `dnf provides openssh`）→ 系统仅预装 `openssl-libs` 动态库 → 执行 `sudo dnf install openssl` 补装后顺利签发多域名 `SAN` 证书。
- **Traefik `pathType: Prefix` 默认按字符前缀匹配导致 `/v10` 命中 `/v1`** → 按 K8s 标准规范预期 `/v10` 返回 `404`，实测 `node1` 访问 `/v10` 返回 `200`（`backend=app-v1 uri=/v10`）→ Traefik 默认将 `Prefix` 译为字符级 `PathPrefix("/v1")`；只有在静态配置开启 `providers.kubernetesIngress.strictPrefixMatching: true` 才会严格按 `/` 路径段匹配。

## 卡点 / 没想明白的

- 课堂澄清概念：`Helm` / `Helm Chart` 作用、`kubectl -n` 命名空间、`CNI`（`Container Network Interface`）职责与 `nftables` 按端口过滤法（主次裁决不深究哈希链）、`LoadBalancer` 在 `NodePort` 之上再套 `80`/`443` 门面的双层结构、`URI` vs `URL` 区别；并在全局规则补入“按目标版本核对原厂 schema 及变更后核查实际状态”。
- 课后题薄弱点：第 4 题只答出 Traefik 默认配置需另设参数对齐标准分段规则，未点出「**默认按字符串字符前缀（`PathPrefix`）匹配**」这一直接原因；第 5 题误把顺序颠倒的冲突失败说成「`k3s` 重启端口冲突启动失败」，实际是 Traefik 先按默认 `LoadBalancer` 启动、`svclb-traefik` 入口 Pod 抢占宿主 `80`/`443` 冲突，`k3s` 主服务本身不因此失败。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 Kubernetes 中，如果只提交了一张 `kind: Ingress` 路由清单、而集群里没有运行 `Traefik` 这类 `Ingress Controller`，为什么外部请求依然无法转发到后端 `Service`？
<details><summary>批改要点</summary>

`Ingress` 资源本身只是保存在 `kube-apiserver` 中的静态路由声明规则，不会监听端口或转发流量；必须由运行中的 `Ingress Controller`（如 `Traefik`）监听 `Ingress` 规则并绑定入口端口完成七层动态路由转发。1 分。
</details>

2. （解释原因）今天第一步配置避让时，`service/traefik` 已经拿到了 `30080` 和 `30443` 端口映射，为什么此时内核态依然会多出 `192.168.56.12:80/443` 的截流规则和 `svclb-traefik` Pod？
<details><summary>批改要点</summary>

因为 `service.type` 被新版 Chart 静默忽略后，`service/traefik` 仍处于默认 `LoadBalancer` 模式；`LoadBalancer` 会在保留底层 `NodePort`（`30080`/`30443`）的同时，再通过 `svclb-traefik` 与内核规则在节点 `EXTERNAL-IP` 对外暴露 `80` 和 `443` 门面端口。1 分（注：口述注意 `443` 勿少打为 `43`）。
</details>

3. （应用新场景）假设一个业务后端容器自身只监听根路径 `/`，你在 `Ingress` 里为它配置了 `path: /api`（`pathType: Prefix`），结果客户端访问 `/api/login` 时后端直接报 `404`。结合今天实测后端打印出的 `uri=` 结果，最直接的原因是什么？
<details><summary>批改要点</summary>

`Ingress` 默认原样透传请求 `URI`（不自动剥离 `/api` 前缀），后端容器实际收到的请求路径是 `/api/login`，自身只监听 `/` 而无 `/api/login` 路由，因此返回 `404`。1 分。
</details>

4. （排障）今天按 Kubernetes 标准规范预期 `/v1`（`pathType: Prefix`）不会匹配 `/v10`，但实测 `/v10` 却意外返回了 `200`。结合我们核查的结论，这是什么原因导致的？
<details><summary>批改要点</summary>

`Traefik` 的 `Ingress` 控制器在默认配置下将 `pathType: Prefix` 翻译为按字符串字符前缀匹配的 `PathPrefix("/v1")`（而非按 `/` 路径段边界匹配），因此 `/v10` 命中了 `/v1`；需在 `Traefik` 静态配置显式开启 `providers.kubernetesIngress.strictPrefixMatching: true` 才会严格按 `/` 分段匹配。0.5 分（答出默认行为差异及需额外参数开启分段匹配，但漏答「默认按字符前缀匹配」直接原因）。
</details>

5. （反事实）在 `node2` 上重新启用 Traefik 时，如果颠倒操作顺序——**先**删掉 `/etc/rancher/k3s/config.yaml` 里的 `disable: [traefik]` 并重启 `k3s`，**之后**才放入 `traefik-config.yaml` 避让清单，会发生什么问题？
<details><summary>批改要点</summary>

重启 `k3s` 后由于尚未有 `traefik-config.yaml` 避让配置，内置 `Traefik` 会先按默认 `LoadBalancer` 模式拉起并创建 `svclb-traefik` 抢占宿主机 `80` 和 `443` 端口，导致与宿主机 `nginx` `80` 端口发生冲突并同时占走空闲的 `443`（注：`k3s` 主服务本身不会因此启动失败，失败/冲突的是入口代理组件）。0.5 分（答出端口冲突但误说成 `k3s` 重启启动失败，且漏点明默认 `LoadBalancer`/`svclb-traefik` 机制）。
</details>

作答结果：4.0/5。第 1–3 题全对；第 4 题关键遗漏 `Traefik` 默认按“字符前缀（`PathPrefix`）”匹配的直接原因；第 5 题误把端口冲突受阻对象说成 `k3s` 主服务本身，需强化「`k3s` 主服务正常起，冲突卡住的是 `svclb-traefik` 入口 Pod」边界。

## 复习记录

起算日是 12-08。

- [x] D+1（12-09，1.5/2（合并复习，四篇六题合计 4.0/6，不是本篇单独 6 题）；攻克 `Traefik` 默认按字符前缀匹配及 `k3s` 主服务正常启动两大卡点；Q6 漏点明冲突组件 `svclb-traefik` 与宿主机 `nginx` `80` 冲突，Q5 顺带强化 `strictPrefixMatching`，留待 `D+3（12-11）` 巩固）
- [x] D+3（12-11，0.5/2（合并复习，四篇六题合计 4.5/6，不是本篇单独 6 题）；Q4 遗忘默认 `LoadBalancer` 拉起的入口 Pod 前缀 `svclb-traefik`，Q5 记出 `strictPrefixMatching` 但遗漏完整静态配置前缀 `providers.kubernetesIngress.`，两项均留待 `D+7（12-15）` 重点复测）
- [x] D+7（12-15，0.5/2（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；Q5 记住构词意图但误拼为 `svb-traefic`（正确为 `svclb-traefik` = `svc`+`lb`+`traefik`，扣 0.5 分）；Q6 43 字符静态配置路径 `providers.kubernetesIngress.strictPrefixMatching` 经教务主次裁决判定非面试闭卷考点，降级为“记住 `/v1` 字符前缀误匹配 `/v10` 现象、参数名按需查 `week10-k3s.md`”，不再强制死背（按未作答计 0 分））
