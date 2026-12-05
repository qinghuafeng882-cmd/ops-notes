# W10 速查：轻量 K8s（k3s）

## K3s 架构、Rocky 10 安装与首个 Pod（12-05，node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 补装 Rocky 10 `iptables` 工具 | `sudo dnf install -y iptables-nft`（命令行兼容 `iptables`，底层走内核 `nftables`；查虚拟能力 `rpm -q --whatprovides selinux-policy-base`） |
| 放行 `firewalld`（保留防火墙） | `sudo firewall-cmd --permanent --add-port=6443/tcp`、`--zone=trusted --add-source=10.42.0.0/16`（Pod CIDR）、`--add-source=10.43.0.0/16`（Service CIDR），再 `--reload` |
| 写声明式服务端配置 | `/etc/rancher/k3s/config.yaml`：`node-ip: "192.168.56.12"`、`tls-san:`、`selinux: true`、`disable: [traefik]` |
| 官方脚本安装与校验 | `curl -sfL https://get.k3s.io \| sudo sh -`；核验 `systemctl is-active k3s`、`k3s --version`、`rpm -q k3s-selinux` |
| 安全配置用户 `KUBECONFIG` | `sudo install -m 0600 -o fqh -g fqh /etc/rancher/k3s/k3s.yaml ~/.kube/config`；在 `~/.bashrc` 加 `export KUBECONFIG="$HOME/.kube/config"` 并 `source ~/.bashrc` |
| 看节点与全命名空间 Pod | `kubectl get nodes -o wide`、`kubectl get pods -A -o wide`、`kubectl top node` |
| 声明式创建、等就绪与清理 | `kubectl apply -f hello-pod.yaml`、`kubectl wait --for=condition=Ready pod/hello-nginx --timeout=60s`、`kubectl delete -f hello-pod.yaml` |
| Pod 排障与查看底层运行时 | `kubectl describe pod <名>`（看底部 `Events`）、`kubectl logs <名>`、`kubectl exec <名> -- <命令>`、`sudo /usr/local/bin/crictl ps` |

- **K3s 轻量化与单进程**：`K3s` 意为“5 less than K8s”，单二进制 `/usr/local/bin/k3s` 同进程监听 `6443`（`kube-apiserver`）与 `10250`（`kubelet`）；单节点默认用 **`SQLite` + `Kine`** 替代独立 `etcd` 集群；`kubectl` / `crictl` 为指向 `k3s` 的软链接。
- **`KUBECONFIG` 与 `sudo` 路径陷阱**：`k3s` 包装版 `kubectl` 未设 `KUBECONFIG` 时优先读 `0600 root:root` 的 `/etc/rancher/k3s/k3s.yaml`（不会自动回退 `~/.kube/config`）；Rocky `sudo` 默认 `secure_path` 不含 `/usr/local/bin`，提权跑 `crictl` 需写全路径 `/usr/local/bin/crictl`。
- **双容器运行时与 SELinux 隔离**：K3s 内嵌 `containerd`（`/run/k3s/containerd/containerd.sock`），与 Docker CE（`/run/containerd/containerd.sock`）完全隔离（`docker ps` 看不到 K3s Pod）；开启 `selinux: true` 后 Pod 运行在 `container_t:s0:cX,cY` 域（宿主 Nginx 为 `httpd_t`）。
- **端口冲突边界**：禁用 `traefik` 是为避让宿主机 `nginx` 的 `80` 端口；若未禁用且端口被占，冲突的是 Traefik 入口组件 Pod 起不来，`k3s` 主服务本身不会因此启动失败。
- **排障记忆（VirtualBox NEM 绿色乌龟模式）**：`evm: HMAC attrs: 0x1` 仅是早期最后一行正常安全日志而非报错本身；在 Windows Hyper-V 接管（`NEM`）下，避开 `4096 MB` 边界（改 `3072 MB`）并保持 `1 vCPU` 可稳定启动并自愈运行 `k3s`。
