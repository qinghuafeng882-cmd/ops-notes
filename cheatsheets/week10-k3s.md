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

## Deployment 滚动更新/回滚与 Service 暴露（12-06，node2 + node1）

| 做什么 | 命令 / 要点 |
|---|---|
| 查看三层控制对象（按标签过滤） | `kubectl get deploy,rs,pods -l app=web -o wide` |
| 等待 `Deployment` 发布就绪 | `kubectl rollout status deployment/web-deploy --timeout=90s` |
| 命令式扩缩容（注意与 YAML 漂移） | `kubectl scale deployment/web-deploy --replicas=3` |
| 记录变更原因并滚动更新镜像 | `kubectl annotate deployment/web-deploy kubernetes.io/change-cause="..." --overwrite` 后 `kubectl set image deployment/web-deploy web=nginx:alpine`（`--record` 在新版已移除） |
| 查看版本历史与具体版模板 | `kubectl rollout history deployment/web-deploy`、`kubectl rollout history deployment/web-deploy --revision=1` |
| 一键回滚（或指定版本） | `kubectl rollout undo deployment/web-deploy`（`--to-revision=<N>`）；回滚后须同步本地/Git YAML 防 `apply` 漂移 |
| 查看 `Service` 与后端 `Endpoints` | `kubectl get svc,endpoints web-svc -o wide`、`kubectl describe svc web-svc`、`kubectl get endpointslices` |
| 多副本日志聚合追踪分发 | `kubectl logs -l app=web --prefix --tail=5` |
| 排查 `NodePort` 内核转发链 | `sudo nft list ruleset \| grep -E -B 1 -A 2 '30080\|KUBE-NODEPORTS'`、`sudo nft list chain inet firewalld filter_FORWARD` |

- **三层控制与 YAML 铁律**：`Deployment`（`apps/v1`）管多版本 `ReplicaSet`（命名后缀为 `pod-template-hash`），`RS` 维持期望 `Pod` 数；`spec.selector.matchLabels` 必须匹配 `spec.template.metadata.labels`，否则 `apply` 提交阶段直接报错拒绝。
- **滚动策略默认值**：`RollingUpdate` 默认 `maxSurge: 25%`（向上取整）与 `maxUnavailable: 25%`（向下取整），`revisionHistoryLimit` 默认 `10`（旧 `RS` 缩为 `0` 后保留，回滚时复用拉起且版本号继续递增）。
- **`Service`（`v1`）写法与三端口**：`Service` 直接在 `spec.selector` 下写标签键值对（**无 `matchLabels` 一层**）；`nodePort`（外部访问节点端口，默认 `30000–32767`）→ `port`（集群内 `ClusterIP` 端口）→ `targetPort`（后端 `Pod` 容器监听端口）。
- **`ClusterIP` 与 `CoreDNS` 边界**：`ClusterIP`（`10.43.0.0/16`）仅集群内可达，但集群内 `Pod` 才由 `kubelet` 注入 `/etc/resolv.conf`（`nameserver 10.43.0.10`，`search default.svc.cluster.local ...`）可解析 `http://web-svc`；宿主机 Shell 走本地 DNS 不可直接解析。
- **`NodePort` 无监听套接字与 `firewalld` 路径**：`k3s` `kube-proxy`（`iptables-nft`）不在用户态 `bind` 端口（`ss -lntup` 搜不到 `30080`），而是在 `PREROUTING` `KUBE-NODEPORTS` 直接 `DNAT` 到 `Pod` IP 后转走 `filter_FORWARD`，在 Rocky 10 上命中 `inet firewalld` `filter_FORWARD` 默认 `ct status dnat accept` 放行。

## ConfigMap / Secret、探针与 Pod 典型故障排查（12-07 ~ 12-08，node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 查 `Secret` 与本地解码核验 | `kubectl get secret db-secret -o yaml`、`echo '<Base64串>' \| base64 -d; echo` |
| 按 Deployment 直连容器巡检 | `kubectl exec deploy/app-deploy -- sh -c '...'`（免去复制随机 Pod 后缀） |
| 查真实就绪摘流状态 | `kubectl get endpointslices -l kubernetes.io/service-name=<svc> -o yaml`（核对 `conditions.ready`） |
| 查 `State`/`Last State` 与退出码 | `kubectl describe pod <名> \| grep -A 12 'State:'`、`kubectl describe pod <名> \| tail -n 15` |
| 查崩溃容器日志（两种时机） | `kubectl logs <pod> --previous`（未回收旧实例）；已处于 `Terminated` 且旧实例被回收时直接 `kubectl logs <pod>` |
| 查节点落盘 CRI 日志 | `sudo sh -c 'cat /var/log/pods/<ns>_<pod>_*/<容器>/*.log'`（`/var/log/pods` 为 `0750 root:root`，通配符须包进 `sudo sh -c`） |

- **`Secret` 安全真相**：`stringData` 提交后自动转为 `Base64` 存入 `data:`（且 `last-applied-configuration` 注解也会留存提交快照）；`Base64` 是编码不是加密，真正防泄露靠 `RBAC` 与静态落盘加密。
- **三种配置注入边界**：`envFrom`/`env` 在启动时注入、**不热更新**；`volumes` + `volumeMounts` 整目录挂载通过 `..data` 符号链接原子切换**自动热更新文件**（但会遮蔽原目录）；`subPath` 挂单文件不遮蔽目录，但绕过 `..data` **不会热更新**。
- **`readinessProbe` vs `livenessProbe`**：前者管流量（失败只把 `READY` 变 `0/1` 与 `EndpointSlice` `ready: false`，`RESTARTS` 为 `0`）；后者管重启（连续失败由 `kubelet` 杀掉并原地重建容器，`RESTARTS +1`，Pod 名与 IP 因 `pause` 沙箱保留而**不漂移**；Nginx 收 `SIGTERM` 退出码可为 `0`/`Completed`，根因看 `Events`）。
- **4 类故障定位口诀**：`Pending`（调度资源/条件不足）→ `CreateContainerConfigError`（缺 `ConfigMap`/`Secret`）→ `ErrImagePull`/`ImagePullBackOff`（拉镜像失败退避）→ `CrashLoopBackOff`（启动即崩退避，看 `logs`/`Exit Code`/`Events`）。

## Ingress 路由、Traefik 避让与 TLS 终结（12-08，node2 + node1）

| 做什么 | 命令 / 要点 |
|---|---|
| 覆盖内置 `Traefik` 避让宿主机端口 | 先写 `/var/lib/rancher/k3s/server/manifests/traefik-config.yaml`（`HelmChartConfig`：`service.spec.type: NodePort`，`ports.web.nodePort: 30080`，`ports.websecure.nodePort: 30443`），再移出 `config.yaml` 的 `disable: [traefik]` 并重启 `k3s` |
| 查内置 Helm 安装与 `IngressClass` | `kubectl -n kube-system get helmchartconfigs,pods,svc -o wide`、`kubectl -n kube-system get helmchart traefik -o yaml`、`kubectl get ingressclasses` |
| 生成三域名自签证书与 `TLS` `Secret` | `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout lab-tls.key -out lab-tls.crt -subj "/CN=portal.lab.example" -addext "subjectAltName=DNS:v1.lab.example,DNS:v2.lab.example,DNS:portal.lab.example"` 后 `kubectl create secret tls lab-tls --cert=... --key=... --dry-run=client -o yaml > lab-tls-secret.yaml` |
| 查看 `Ingress` 与路由绑定详情 | `kubectl get ingress demo-ingress -o wide`、`kubectl describe ingress demo-ingress` |
| 跨机带 `Host` 与 `SNI` 测试 `Ingress` | `curl -sS --resolve v1.lab.example:30080:192.168.56.12 http://v1.lab.example:30080/`；HTTPS：`curl -vk --resolve portal.lab.example:30443:192.168.56.12 https://portal.lab.example:30443/v2/health` |

- **`Ingress` vs `Ingress Controller`**：`Ingress`（`networking.k8s.io/v1`）只是静态七层路由清单；实际监听端口和转发由 `Ingress Controller`（如 `Traefik`）执行，靠 `spec.ingressClassName` 绑定；社区 `ingress-nginx` 已于 `2026-03` 退役，生产主推 `Traefik` 等控制器或演进至 `Gateway API`。
- **Traefik Helm Chart `v40+` 坑**：旧写法 `service.type` 会被静默忽略并回退默认 `LoadBalancer`（拉起 `svclb-traefik` 占宿主机端口）；新版必须写 **`service.spec.type: NodePort`**。且 `svclb-traefik` 靠 `CNI portmap` 在内核做 `DNAT`，`ss -lntup` 看不到监听进程，须联查 `get pods,svc` 与按端口过滤 `nft list ruleset`。
- **`pathType` 与 URI 透传边界**：`Exact` 优先级高于 `Prefix`；`Ingress` 默认**原样透传 `URI` 不剥离前缀**；K3s 默认 `Traefik` 将 `Prefix` 译为字符级 `PathPrefix`（实测 `/v10` 命中 `/v1`），需显式开启 `providers.kubernetesIngress.strictPrefixMatching: true` 才严格按 `/` 分段匹配。
- **`TLS` `Secret` 约定**：必须用 `type: kubernetes.io/tls` 与固定键名 `tls.crt`、`tls.key`；`curl --resolve 域名:端口:IP` 可同时确保 HTTP `Host` 头与 TLS 握手 `SNI` 一致。

## 存储持久化（PVC / local-path-provisioner）与重启闭环（12-09，node2 + node1）

| 做什么 | 命令 / 要点 |
|---|---|
| 查看存储类、持久卷与申领 | `kubectl get sc,pv,pvc -A`、`kubectl get sc local-path -o yaml` |
| 查看 `local-path` 底层脚本与路径 | `kubectl -n kube-system get cm local-path-config -o yaml` |
| 定位 `helper-pod` 建卷超时根因 | `kubectl -n kube-system get events --sort-by='.lastTimestamp' \| tail -n 15`、`kubectl -n kube-system logs deploy/local-path-provisioner --tail=30` |
| 核查宿主机卷目录与 `SELinux` | `sudo sh -c 'ls -ldZ /var/lib/rancher/k3s/storage; ls -laZ /var/lib/rancher/k3s/storage'` |
| 重启后等待节点与控制器就绪 | `kubectl wait --for=condition=Ready node/node2.lab.example --timeout=120s`、`kubectl rollout status deployment/portal-app --timeout=120s` |
| 清理 `Retain` 遗留 `PV`（需再人工清盘） | `kubectl delete pv <pv名>` 后，再 `sudo rm -rf /var/lib/rancher/k3s/storage/<对应目录>` |

- **三层解耦与语法陷阱**：`PV`（集群级真实存储）← `PVC`（命名空间级申领单）← `StorageClass`（动态供给模板，属 `storage.k8s.io/v1`；**所有配置字段写在顶层，没有 `spec:` 层**）。
- **`WaitForFirstConsumer` 与 `reclaimPolicy`**：`local-path` 默认 `WaitForFirstConsumer`（未挂 `Pod` 前 `PVC` 停 `Pending` 不建 `PV`）；`Delete` 在删 `PVC` 时自动拉起 `helper-pod` `rm -rf` 删目录，`Retain` 在删 `PVC` 后留住 `Released` `PV` 与物理目录（即使删掉 `PV` 对象，物理目录仍须运维手工删除）。
- **`local-path` 跨节点限制与 `SELinux`**：仅支持 `ReadWriteOnce`（`RWO`），数据绑死在创建所在节点磁盘，多节点漂移需上 `NFS` 或共享 `CSI`；`k3s-selinux` 搭配容器运行时给挂载目录自动打 `container_file_t:s0:cX,cY`（`MCS` 隔离）防跨 Pod 串盘。
- **`K3s` 外网拉镜像代理隔离**：在 `/etc/systemd/system/k3s.service.env` 写 `CONTAINERD_HTTP_PROXY`、`CONTAINERD_HTTPS_PROXY`、`CONTAINERD_NO_PROXY`（VirtualBox NAT 网关 `10.0.2.2`）并 `daemon-reload` + `restart k3s`，代理仅用于 `containerd` 拉镜像，不碰集群内网与业务 Pod。
- **`wait` vs `rollout status` 与负载控制器边界**：`wait --for=condition=Ready` 盯单个 `Pod`/`Node` 条件，`rollout status` 盯 `Deployment`/`DaemonSet`/`StatefulSet` 发布；`DaemonSet` 每节点跑 1 个守护副本，`StatefulSet` 管有序有状态集群。
