# 轻量 K8s（k3s）第一课：核心架构、Rocky 10 适配安装与首个 Pod

- 日期：2026-12-05（Asia/Shanghai）
- 考点：运维扩展 —— `k3s` 架构轻量化取舍、Rocky Linux 10（`iptables-nft`、`firewalld`、`k3s-selinux`）安装适配、`config.yaml`、`KUBECONFIG` 权限隔离、声明式 `Pod` 清单与 `kubectl` / `crictl` 观测清理。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox 7.2，Windows 11 宿主机为 Hyper-V/NEM 绿色乌龟模式），`node2`（`192.168.56.12`，经 `4096 MB` 卡死与 `2 vCPU` 运行 `k3s` 断连排障后稳定为 `1 vCPU` / `2.9Gi` 内存 / `2.0Gi` Swap，K3s `v1.37.3+k3s1` / `containerd 2.3.7-k3s1` / `k3s-selinux 1.6-1.el9`，保留 Docker CE 与宿主 Nginx `80`/`8088`、`node_exporter` `9100`）、`node1`（`192.168.56.11`，`1 vCPU` / `1.9Gi`，保留作控制与监控/测试机），用户 `fqh`
- 状态：完成（双机评估与 `node2` 资源扩容、`iptables-nft`/`firewalld`/仓库安装、`config.yaml` 避让 `80` 端口与绑定 Host-Only IP、`~/.kube/config` 环境变量生效、`09:12` 重启自愈、首个声明式 `Nginx Pod` 验证与清理全部通过）
- 来源：课堂终端记录与 VirtualBox 控制台截图/日志。归档时没有重跑

## 目标

对比 `node1`/`node2` 资源后在 `node2` 单节点部署轻量 Kubernetes 发行版 `k3s`，完成 Rocky 10 网络/防火墙/SELinux 适配与多运行时共存，并在不干扰宿主机 `80`/`8088` Nginx 的前提下跑通首个声明式 `Pod` 的创建、访问、观测与清理闭环。

## 关键概念

- **`K3s` 命名与定位**：`K3s` 不是长英文单词缩写，而是对应 `K8s` 的谐音命名（“5 less than K8s”），意为体积与内存占用约减半的轻量级一致性 Kubernetes 发行版，常用于边缘、IoT、Homelab、CI 等场景。
- **K8s 控制面 vs 工作节点核心组件及 K3s 裁剪**：
  - **控制面**：`kube-apiserver`（唯一入口，默认 `6443/tcp`）、存储后端（标准 K8s 用独立分布式 **`etcd`**；单节点 K3s 默认改用 **`SQLite` + `Kine`** 适配层把 `etcd v3` 请求转成 SQL，大幅省内存）、`kube-scheduler`（Pod 调度）、`kube-controller-manager`（维持期望副本等控制循环）。
  - **工作节点**：`kubelet`（驻留节点代理，默认 `10250/tcp`，听从 `apiserver` 通过 `CRI` 启停容器并汇报状态）、`CRI` 容器运行时（K3s 内嵌独立 **`containerd`**，socket 为 `/run/k3s/containerd/containerd.sock`，与宿主 Docker 的 `/run/containerd/containerd.sock` 完全隔离）、`kube-proxy`（维护 `iptables`/`IPVS` 转发规则，依赖宿主机 `iptables` 工具）。
  - **单二进制打包**：`/usr/local/bin/k3s` 一个可执行文件包办 `k3s-server`（实测同一 `PID 1034` 同时监听 `6443` 与 `10250`），`kubectl` 与 `crictl` 均为指向 `k3s` 的软链接（已有 `/bin/ctr` 则安装脚本跳过覆盖）。
- **Rocky 10 三项前置适配**：
  - **`iptables-nft`**：Rocky 10 默认仅装 `iptables-libs` 而无 `iptables` 命令，需补装 `iptables-nft`（命令行兼容 `iptables`，底层写入内核 `nftables`，与 Docker `"firewall-backend": "nftables"` 并存不冲突）。
  - **`firewalld`**：保留开启时需放行 `6443/tcp`，并把 Pod CIDR（`10.42.0.0/16`）与 Service CIDR（`10.43.0.0/16`）加入 `trusted` 区域，避免集群内部回包与 CoreDNS 解析被拦。
  - **SELinux 与 `Swap`**：安装脚本在 Rocky 10 自动配置 Rancher 源并装入 `k3s-selinux`；配合 `/etc/rancher/k3s/config.yaml` 中 `selinux: true`，Pod 内 Nginx 运行在受限的 `container_t`（带 MCS 分类如 `:c103,c206`），而宿主 Nginx 为 `httpd_t`。此外，标准 `kubeadm` 传统默认拒绝在开 `Swap` 节点启动，而 `k3s` 内嵌 `kubelet` 默认带 `--fail-swap-on=false`，可保留 `2.0Gi` Swap 运行。
- **避让端口冲突与双网卡选址**：`node2` 已有宿主 Nginx 占 `80`，且有双网卡（NAT `10.0.2.15` + Host-Only `192.168.56.12`）。在 `/etc/rancher/k3s/config.yaml` 写入 `node-ip: "192.168.56.12"`、`tls-san`（含 IP 与主机名）和 `disable: [traefik]`，即可避免被 NAT 地址抢走 `INTERNAL-IP`，并先禁用默认占 `80/443` 的内置 Traefik 入口控制器。
- **`KUBECONFIG` 权限隔离与 `k3s kubectl` 特性**：`/etc/rancher/k3s/k3s.yaml` 含集群管理员私钥，默认 `0600 root:root`。**`k3s` 软链接版 `kubectl` 在未设 `KUBECONFIG` 时会优先死盯 `/etc/rancher/k3s/k3s.yaml`（不会像原版 `kubectl` 自动回退读 `~/.kube/config`）**，因此必须复制到 `0600` 的 `~/.kube/config` 并在 `~/.bashrc` 持久化 `export KUBECONFIG="$HOME/.kube/config"`。
- **声明式 `Pod` 清单与日常排障四件套**：
  - 顶层四段：`apiVersion: v1`、`kind: Pod`、`metadata`（`name`、`labels`）、`spec`（`containers` 列表；`containerPort` 仅作声明，不直接映射宿主机端口）。
  - 常用观测：`kubectl logs <pod>` 看标准输出、`kubectl exec <pod> -- <cmd>` 进容器、`kubectl describe pod <pod>` 看底部 `Events` 事件链、`kubectl top node` 看内置 `metrics-server` 实时资源；宿主机看 K3s 底层容器用 `sudo /usr/local/bin/crictl ps`（`sudo` 默认 `secure_path` 不含 `/usr/local/bin`，需写全路径），不要用 `docker ps`。

## 关键步骤

```bash
# —— Step 1：双机基准巡检（决定将 k3s server 放 node2 并调整虚机资源） ——
# node1: nproc=1, Mem 1.9Gi (available 787Mi), Swap 4.0Gi, / 剩 20G, Enforcing, firewalld active, iptables v1.8.11 (nf_tables), 443(nginx)/80(httpd) 已占
# node2: nproc=2, Mem 1.9Gi (available 1.0Gi), Swap 2.0Gi, / 剩 13G, Enforcing, firewalld active, iptables: command not found, 80(nginx) 已占

# node2 调为 4096 MB 后重启卡在 [ 4.056404] evm: HMAC attrs: 0x1；改 3072 MB 后开机正常：
free -h; nproc; systemctl is-active docker nginx prometheus-node-exporter
# Mem: 2.9Gi total, 954Mi used, 2.0Gi available; Swap: 2.0Gi; nproc=2; 3 服务均 active
```

```bash
# —— Step 2：node2 补装 iptables-nft、放行 firewalld 规则并测通 get.k3s.io ——
sudo dnf install -y iptables-nft
iptables --version; rpm -q container-selinux selinux-policy-base
# iptables v1.8.11 (nf_tables); container-selinux-2.246.0-1.el10.noarch; package selinux-policy-base is not installed

sudo firewall-cmd --permanent --add-port=6443/tcp
sudo firewall-cmd --permanent --zone=trusted --add-source=10.42.0.0/16
sudo firewall-cmd --permanent --zone=trusted --add-source=10.43.0.0/16
sudo firewall-cmd --reload
sudo firewall-cmd --list-all; sudo firewall-cmd --zone=trusted --list-all
# public 含 ports: 8088/tcp 6443/tcp 与原 9100/vrrp 富规则；trusted 含 sources: 10.42.0.0/16 10.43.0.0/16

curl -fsSLI --connect-timeout 5 https://get.k3s.io | head -n 10
# HTTP/2 200
```

```bash
# —— Step 3：写 /etc/rancher/k3s/config.yaml 并安装启动 k3s ——
rpm -q --whatprovides selinux-policy-base          # selinux-policy-42.1.18-4.el10.noarch
sudo mkdir -p /etc/rancher/k3s
sudo tee /etc/rancher/k3s/config.yaml >/dev/null << 'EOF'
node-ip: "192.168.56.12"
tls-san:
  - "192.168.56.12"
  - "node2"
selinux: true
disable:
  - traefik
EOF

curl -sfL https://get.k3s.io | sudo sh -
# 安装 v1.37.3+k3s1、Rancher 源 k3s-selinux-1.6-1.el9.noarch；建 kubectl/crictl 软链接，跳过 /bin/ctr，启用并拉起 k3s.service
systemctl is-active k3s; rpm -q k3s-selinux; k3s --version
# active; k3s-selinux-1.6-1.el9.noarch; k3s version v1.37.3+k3s1 (77c47460) / go1.26.11
```

```bash
# —— Step 4：配置 ~/.kube/config 与 KUBECONFIG（期间经历 2 vCPU NEM 断连，改回 1 vCPU 重启稳态复验） ——
ls -l /usr/local/bin/kubectl /usr/local/bin/crictl /etc/rancher/k3s/k3s.yaml
# k3s.yaml 为 -rw------- root:root；kubectl 与 crictl 均软链接 -> k3s
mkdir -p ~/.kube
sudo install -m 0600 -o fqh -g fqh /etc/rancher/k3s/k3s.yaml ~/.kube/config
kubectl get nodes -o wide                          # 报 permission denied（未设 KUBECONFIG 时先读 /etc/rancher/k3s/k3s.yaml）

# 08:58 跑命令期间断连重启并再次停在 [ 3.769326] evm: HMAC attrs: 0x1（VBox.log.1 见 NEM 2 VCpus）；调为 1 vCPU 重启：
uptime; free -h; nproc; systemctl is-active k3s docker nginx prometheus-node-exporter
# 09:13:03 up 0 min; Mem 2.9Gi (available 1.6Gi); nproc=1; k3s/docker/nginx/prometheus-node-exporter 均 active

grep -qxF 'export KUBECONFIG="$HOME/.kube/config"' ~/.bashrc || echo 'export KUBECONFIG="$HOME/.kube/config"' >> ~/.bashrc
source ~/.bashrc
kubectl get nodes -o wide
# node2.lab.example  Ready  control-plane  v1.37.3+k3s1  192.168.56.12  containerd://2.3.7-k3s1
kubectl get pods -A -o wide
# kube-system: coredns (10.42.0.7), local-path-provisioner (10.42.0.8), metrics-server (10.42.0.6) 均 1/1 Running (RESTARTS 1)；helm-install-gateway-api-crd 0/1 Completed；无 traefik
ls -l /run/k3s/containerd/containerd.sock /run/containerd/containerd.sock
# 两套 containerd.sock 各自独立
sudo ss -lntup | grep -E ':(80|6443|8088|9100|10250)\b'
# nginx 80/8088、node_exporter 9100、k3s-server(pid=1034) 监听 6443 与 10250
```

```bash
# —— Step 5：创建声明式 hello-pod.yaml、观测双运行时与 SELinux 隔离并清理 ——
mkdir -p ~/k3s-lab && cd ~/k3s-lab
cat << 'EOF' > hello-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello-nginx
  labels:
    app: hello
spec:
  containers:
    - name: web
      image: nginx:alpine
      ports:
        - containerPort: 80
EOF

kubectl apply -f hello-pod.yaml                   # pod/hello-nginx created
kubectl wait --for=condition=Ready pod/hello-nginx --timeout=60s   # condition met
kubectl get pod hello-nginx -o wide                # 1/1 Running, 10.42.0.9, node2.lab.example

curl -sS -I http://10.42.0.9 | head -n 5           # HTTP/1.1 200 OK, Server: nginx/1.31.10
kubectl logs hello-nginx                           # 末尾记录 10.42.0.1 "HEAD / HTTP/1.1" 200
kubectl exec hello-nginx -- sh -c 'nginx -v; cat /etc/hosts'      # nginx/1.31.10; 10.42.0.9 hello-nginx
kubectl describe pod hello-nginx | tail -n 15      # Events: Scheduled -> Pulling -> Pulled(11.289s) -> Created -> Started
sudo docker ps -a; sudo /usr/local/bin/crictl ps   # docker 空；crictl 含 web 及 3 个 kube-system 容器
ps -efZ | grep '[n]ginx'                           # 宿主 nginx 为 httpd_t；Pod nginx 为 container_t:s0:c103,c206
kubectl top node                                   # CPU 174m (17%), MEMORY 1971Mi (66%)
kubectl delete -f hello-pod.yaml && kubectl get pods               # deleted; No resources found in default namespace.
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| Rocky 10 前置包与防火墙 | `iptables --version`、`firewall-cmd --list-all`、`--zone=trusted --list-all` | `nf_tables` 后端、放行 `6443/tcp` 及 `10.42.0.0/16`/`10.43.0.0/16` | ✅ |
| `k3s` 安装与单进程控制面 | `systemctl is-active k3s`、`k3s --version`、`ss -lntup`、`get nodes -o wide` | `active`、`v1.37.3+k3s1`、`INTERNAL-IP 192.168.56.12`、监听 `6443`/`10250` | ✅ `pid=1034` |
| `traefik` 禁用与原有服务共存 | `kubectl get pods -A`、`ss -lntup` | 无 `traefik`，原有 `80`/`8088` Nginx 与 `9100` `node_exporter` 正常 | ✅ |
| 首个 `Pod`、日志、排障与清理 | `apply`/`wait`/`curl 10.42.0.9`/`logs`/`exec`/`describe`/`top`/`delete` | `200 OK`、`Events` 完整、`metrics-server` 有数据、清理后空 | ✅ `1971Mi (66%)` |
| 双运行时与 `SELinux` 隔离 | `docker ps -a` vs `/usr/local/bin/crictl ps`、`ls -l ...containerd.sock`、`ps -efZ` | Docker 空、`crictl` 有容器、双 sock 分离、Pod 跑在 `container_t` | ✅ `:c103,c206` |
| `node2` 重启后 `k3s` 自愈持久性 | `09:12` 调 `1 vCPU` 开机后 `is-active k3s`、`get pods -A` | `k3s` 自动 `active`，3 个系统 `Pod` 自动恢复（`RESTARTS 1`） | ✅ |

## 踩坑

- `node2` 内存调到 `4096 MB` 后启动画面停在 `[ 4.056404] evm: HMAC attrs: 0x1` → `EVM` 只是最后一行正常的内核安全初始化日志，根因是 VirtualBox 在 Windows Hyper-V 绿色乌龟（`NEM`）模式下的 `4 GB` 内存边界与多核兼容卡死 → 调回 `3072 MB` 后立即正常启动。
- `node2` 在 `2 vCPU` 下运行 `k3s` 期间（`08:58`）突发断连重启并再次卡死在 `evm: HMAC attrs: 0x1`（`VBox.log.1` 记录 `GIM: KVM: Resetting MSRs` 与 `NEM: Destroying partition ... with its 2 VCpus`）→ 将 `node2` 处理器改回 `1 vCPU`（保留 `3072 MB` 内存）后稳定开机。
- 已用 `install` 复制生成 `0600` 的 `~/.kube/config`，普通用户 `fqh` 运行 `kubectl get nodes` 仍报 `/etc/rancher/k3s/k3s.yaml: permission denied` → `/usr/local/bin/kubectl` 是软链接到 `k3s` 的包装器，未设 `KUBECONFIG` 时默认优先读 `0600 root:root` 的 `/etc/rancher/k3s/k3s.yaml` 而不会自动读 `~/.kube/config` → 在 `~/.bashrc` 追加 `export KUBECONFIG="$HOME/.kube/config"` 并 `source ~/.bashrc`。
- `rpm -q selinux-policy-base` 报未安装 → 该名称在 Rocky 10 是虚拟 RPM 能力名而非独立包名 → 用 `rpm -q --whatprovides selinux-policy-base` 确认由 `selinux-policy-42.1.18-4.el10.noarch` 提供。

## 卡点 / 没想明白的

- 课堂按主次裁决快速理清：`K3s` 数字 `3` 含义、`traefik`、环境变量 `export` 与当前 Shell 执行 `source`、`ssh -o`、`kubeadm`、`grep -qxF` 与 `kubelet` 职责。
- 课后第 5 题误以为未禁用 `traefik` 发生 `80` 端口冲突时会导致「整个 `k3s` 启动失败」（实际 `k3s` 主服务本身仍会正常拉起，受阻起不来的是内置 Traefik 入口组件 Pod）。

## 面试题（5 道，对话中作答后批改）

1. （复述）在单节点 `k3s` 默认安装中，控制面是用哪套轻量化组件替代标准 K8s 的独立 `etcd` 集群来保存集群状态数据的？
<details><summary>批改要点</summary>

`SQLite`（配合翻译适配层 `Kine`）。用户答出 `SQLite`，核心正确（建议顺带记住搭配的 `Kine` 适配层）。1 分。
</details>

2. （解释原因）我们在 Step 3 已经把 `/etc/rancher/k3s/k3s.yaml` 复制成属主为 `fqh` 的 `~/.kube/config` 了，为什么之后普通用户 `fqh` 直接执行 `kubectl get nodes` 时依然报 `/etc/rancher/k3s/k3s.yaml: permission denied`？
<details><summary>批改要点</summary>

`/usr/local/bin/kubectl` 是软链接到 `k3s` 的包装器，在未设置 `KUBECONFIG` 环境变量时默认优先读取 `0600 root:root` 的 `/etc/rancher/k3s/k3s.yaml`，不会像独立版 `kubectl` 那样自动回退读 `~/.kube/config`。1 分。
</details>

3. （应用新场景）在同时装有 Docker CE 和 K3s 的 `node2` 上，如果想直接从宿主机查看 K3s 底层 `containerd` 正在运行的容器列表，应该使用今天实操过的哪条命令行工具？
<details><summary>批改要点</summary>

`sudo /usr/local/bin/crictl ps`（工具为 `/usr/local/bin/crictl`）。1 分。
</details>

4. （排障）新建一个 `Pod` 后一直没变成 `Running`，结合今天用过的命令，第一时间应该执行哪一条 `kubectl` 命令去查看 `Scheduled`、`Pulling`、`Started` 等底层事件时间线？
<details><summary>批改要点</summary>

`kubectl describe pod <Pod名>`（查看输出结果底部的 `Events:` 事件段）。1 分。
</details>

5. （反事实）在今天写入 `/etc/rancher/k3s/config.yaml` 时，如果我们删掉 `disable: [traefik]` 而依然保留 `node2` 原有的宿主机 `nginx` 监听 `80` 端口不动，直接启动 `k3s` 会产生什么直接冲突？
<details><summary>批改要点</summary>

K3s 默认自带的 Traefik 入口控制器会试图在宿主机绑定 `80`（和 `443`）端口，与 `node2` 原有宿主 `nginx` 发生 `80` 端口冲突，导致 Traefik 入口组件（Pod）起不来；但 **`k3s` 主服务本身并不会因此启动失败**。用户答出 Traefik 监听 `80` 端口冲突，但误判为「导致 `k3s` 启动失败」。0.5 分。
</details>

作答结果：4.5/5。最薄弱点：混淆「内置插件（Traefik）因端口冲突起不来」与「整个 `k3s` 主服务启动失败」的故障边界。

## 复习记录

起算日是 12-05。

- [x] D+1（12-06，2.5/3（合并复习，六题合计 5.5/6，不是本篇单独 6 题）；重点攻克上次边界盲区：答对不禁用 `traefik` 时起不来的是 `traefik` 组件而非 `k3s` 主服务，并答对 `node-ip` 避让 VirtualBox NAT 地址；扣分点：将 `containerd` 误拼为 `contaired`（独立运行时原理正确））
- [x] D+3（12-08，1/1（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；攻克上次拼写扣分点，准确写出 `containerd` 及 Docker（`/run/containerd/containerd.sock`）与 K3s（`/run/k3s/containerd/containerd.sock`）独立容器运行时隔离机制）
- [x] D+7（12-12，2/2（合并复习，三篇六题合计 6/6，不是本篇单独 6 题）；毕业考通过：答对 `SQLite` 替代 `etcd`（口述可顺带提 `Kine` 适配层）及 `k3s` 包装版 `kubectl` 未设 `KUBECONFIG` 时优先读取 `0600 root:root` 的 `/etc/rancher/k3s/k3s.yaml` 导致 `permission denied`）
