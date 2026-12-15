# 轻量 K8s（k3s）第五课：存储持久化（PVC / local-path-provisioner）与全链路重启验收

- 日期：2026-12-09（Asia/Shanghai）
- 考点：运维扩展 —— `PV` / `PVC` / `StorageClass` 三层存储解耦、`local-path-provisioner`（`WaitForFirstConsumer`、`Delete` vs `Retain`、`helper-pod` 与 `SELinux` `MCS` 隔离）、`k3s.service.env` `CONTAINERD_*` 镜像代理排障，以及 W10 全链路综合闭环部署与 `node2` 整机重启持久性验收（含第 4 课 `Traefik NodePort` 重启补验）。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox 7.2），`node2`（`192.168.56.12`，`1 vCPU` / `2.9Gi` 内存 / `2.0Gi` Swap，K3s `v1.37.3+k3s1` / `containerd 2.3.7-k3s1`，保留宿主 `nginx` `80`/`8088`、`node_exporter` `9100`、`docker` 与 `kube-system` `Traefik` `NodePort 30080/30443`）+ `node1`（`192.168.56.11`，跨机测试客户端），用户 `fqh`
- 状态：完成（`WaitForFirstConsumer` 延迟绑定、跨 `Pod` 重建数据留存、`Delete` vs `Retain` 对照、`containerd` 代理排障、综合闭环应用部署、整机 `reboot` 自愈与 `node1` 跨机访问及课末清理全部通过）
- 来源：课堂终端记录。归档时没有重跑

## 目标

掌握 Kubernetes 持久化存储 `PV` / `PVC` / `StorageClass` 解耦机制与 K3s 内置 `local-path-provisioner` 行为边界，打通受限网络下的 `containerd` 镜像拉取排障，并完成串联 W10 全 5 课组件的综合应用部署与 `node2` 整机重启持久性闭环验收。

## 关键概念

- **为什么需要持久化存储（`Stateless` vs `Stateful`）**：
  - 容器默认可写层与空目录卷 `emptyDir`（Empty Directory）都随 `Pod` 删除或重建而清空，只适合无状态（`Stateless`）应用或临时缓存；
  - 有状态（`Stateful`）数据必须把“数据生命周期”从 `Pod` 生命周期里解耦出来，确保 `Pod` 删除、升级或重启后新实例仍能读回原数据。
- **`PV` / `PVC` / `StorageClass` 三层解耦模型**：
  - **`PV`（PersistentVolume，持久卷）**：集群级的真实存储资源抽象（不归属特定 Namespace）；
  - **`PVC`（PersistentVolumeClaim，持久卷申领）**：命名空间级的“存储需求申请单”（只提容量 `storage`、访问模式 `accessModes` 与存储类 `storageClassName`，业务 YAML 与底层存储实现解耦）；
  - **`StorageClass`（SC，存储类）**：动态供给（Dynamic Provisioning）模板，绑定供给器（`Provisioner` / `CSI`，Container Storage Interface），按 `PVC` 自动建底层目录/存储并生成 `PV` 完成 `Bound`（注：`StorageClass` 配置字段直接在顶层编写，**没有 `spec:` 这一层**）。
- **常见卷类型取舍**：
  - `emptyDir`（随 Pod 死）、`ConfigMap`/`Secret`（只读配置非业务写盘）、`hostPath`（硬编码节点路径且权限隔离差，业务生产禁用）、`PVC` + `local-path`（标准化接口 + 隔离目录，但数据仍绑死在创建所在单台节点，多节点跨机漂移拿不到数据）、`PVC` + 共享/分布式 `CSI`（如 `NFS`、`Longhorn`、云盘 `CSI`，支持跨节点但架构复杂度与资源开销更高）。
- **`local-path-provisioner` 三个核心机制**：
  - **`volumeBindingMode: WaitForFirstConsumer`（延迟绑定，默认）**：提交 `PVC` 后先停在 `Pending`、不建 `PV`，等首个挂载它的 `Pod` 由调度器选定节点后，再在该节点 `/var/lib/rancher/k3s/storage` 建目录并绑定（防“盘建在 A 节点、Pod 调去 B 节点”）；
  - **`reclaimPolicy`（回收策略）**：`Delete`（默认）在删除 `PVC` 时自动拉起 `helper-pod` 执行 `rm -rf` 删掉 `PV` 与宿主机物理目录；`Retain` 在删除 `PVC` 后保留底层目录并把 `PV` 置为 `Released`（即便再手动删掉 `PV` 对象，宿主机物理目录仍留待人工处理）；
  - **`accessModes`（访问模式）**：`ReadWriteOnce`（`RWO`，单节点读写，`local-path` 唯一支持）vs `ReadWriteMany`（`RWX`，多节点读写，如 `NFS`）vs `ReadOnlyMany`（`ROX`，多节点只读）。
- **`SELinux` 与 `MCS` 隔离**：`k3s-selinux` 将 `/var/lib/rancher/k3s/storage` 标为 `container_file_t:s0`，运行 `Pod` 挂载 `PVC` 时进一步给子目录赋予专属 `MCS`（Multi-Category Security）类别后缀（如 `:s0:c38,c502`），在保障本容器正常读写的同时防止同机其他容器串盘。
- **`containerd` 独立代理配置**：在 `/etc/systemd/system/k3s.service.env` 中使用 `CONTAINERD_HTTP_PROXY` / `CONTAINERD_HTTPS_PROXY` / `CONTAINERD_NO_PROXY` 前缀变量，代理仅作用于内嵌 `containerd` 拉取外部镜像，不干扰 K8s 控制面、`Pod`/`Service` 内网通讯及业务容器环境变量。

## 关键步骤

```bash
# —— Step 1：node2 基线摸底与 local-path 原厂配置核查 ——
free -h                                                    # Mem 2.9Gi, available 1.3Gi, Swap 0B used
kubectl -n kube-system get pods,svc -o wide                # coredns, local-path-provisioner, metrics-server, traefik (NodePort 30080/30443) 正常
kubectl get sc,pv,pvc -A                                   # 仅 local-path (default): rancher.io/local-path, Delete, WaitForFirstConsumer
kubectl get sc local-path -o yaml                          # 无 parameters 块；storageclass.kubernetes.io/is-default-class: "true"
kubectl -n kube-system get cm local-path-config -o yaml
# config.json 根目录 /var/lib/rancher/k3s/storage；helperPod 用 rancher/mirrored-library-busybox:1.38.0（seLinuxOptions level: s0-s0:c0.c1023）
# setup 执行 mkdir -m 0777 -p "${VOL_DIR}" && chmod 700 "${VOL_DIR}/.."；teardown 执行 rm -rf "${VOL_DIR}"
sudo sh -c 'ls -ldZ /var/lib/rancher/k3s /var/lib/rancher/k3s/storage 2>&1; ls -laZ /var/lib/rancher/k3s/storage 2>&1 || true'
# /var/lib/rancher/k3s 为 container_var_lib_t:s0；storage 子目录尚未生成
```

```bash
# —— Step 2A：单独提交 PVC 观察 WaitForFirstConsumer 延迟绑定 ——
cd ~/k3s-lab
cat << 'EOF' > pvc-demo.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: demo-data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 100Mi
EOF

kubectl apply -f pvc-demo.yaml
kubectl get pvc,pv                                         # demo-data-pvc Pending，无 PV 创建
kubectl describe pvc demo-data-pvc
# Finalizers: [kubernetes.io/pvc-protection]
# Events: WaitForFirstConsumer: waiting for first consumer to be created before binding
```

```bash
# —— Step 2B（排障）：挂载 Pod 卡住 Pending，排查与切换 containerd 代理 ——
cat << 'EOF' > pvc-test-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-test-pod
spec:
  containers:
    - name: web
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: app-storage
          mountPath: /data
  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: demo-data-pvc
EOF

kubectl apply -f pvc-test-pod.yaml
kubectl wait --for=condition=Ready pod/pvc-test-pod --timeout=90s   # timed out

# 逐层定位（Pod -> PVC -> provisioner 日志 -> crictl/events）：
kubectl get pods -A -o wide                                # pvc-test-pod 0/1 Pending
kubectl describe pod pvc-test-pod | tail -n 20             # FailedScheduling: PreBind plugin "VolumeBinding": context deadline exceeded
kubectl describe pvc demo-data-pvc | tail -n 15            # ProvisioningFailed: create process timeout after 120 seconds
kubectl -n kube-system logs deploy/local-path-provisioner --tail=30
# container "helper-pod" in pod "helper-pod-create-pvc-..." is waiting to start: image can't be pulled
sudo /usr/local/bin/crictl images                          # 本地仅有 nginx/traefik/coredns 等 9 个镜像，无 busybox
kubectl -n kube-system get events --sort-by='.lastTimestamp' | tail -n 15
# dial tcp 108.160.161.83/31.13.64.7/104.31.142.88/108.160.166.9:443: connect: connection refused
sudo /usr/local/bin/crictl pull docker.io/rancher/mirrored-library-busybox:1.38.0   # dial tcp 199.59.149.230:443: connection refused

getent hosts registry-1.docker.io                          # 2a03:2880:...（直连无 TUN 拿到污染 IP）
env | grep -i proxy || echo "no-shell-proxy"
sudo sh -c 'ls -la /etc/rancher/k3s/ /etc/docker/; cat /etc/rancher/k3s/registries.yaml 2>&1 || true; cat /etc/docker/daemon.json 2>&1 || true'

# 尝试 1：配置 /etc/rancher/k3s/registries.yaml 走国内加速源（实测 /v2/ 握手通，但拉取层文件超时卡死）：
for m in https://docker.1ms.run https://docker.1panel.live https://docker.m.daocloud.io; do
  echo "=== $m ==="
  curl -sS -I --connect-timeout 5 --max-time 8 "$m/v2/" | head -n 5
done                                                       # 1ms.run 401, 1panel.live 200, m.daocloud.io 401
sudo tee /etc/rancher/k3s/registries.yaml >/dev/null << 'EOF'
mirrors:
  "docker.io":
    endpoint:
      - "https://docker.1ms.run"
      - "https://docker.1panel.live"
      - "https://docker.m.daocloud.io"
EOF
sudo chmod 644 /etc/rancher/k3s/registries.yaml
sudo systemctl restart k3s && systemctl is-active k3s      # active
sudo cat /var/lib/rancher/k3s/agent/etc/containerd/certs.d/docker.io/hosts.toml   # k3s 已生成 containerd v2 hosts.toml
sudo /usr/local/bin/crictl pull docker.io/rancher/mirrored-library-busybox:1.38.0 # ^C 卡死 148s (canceled)
sudo tail -n 30 /var/lib/rancher/k3s/agent/containerd/containerd.log              # bytes read=1871 后停滞
for m in https://docker.1ms.run https://docker.1panel.live https://docker.m.daocloud.io; do
  curl -sS -I --connect-timeout 5 --max-time 8 "$m/v2/rancher/mirrored-library-busybox/manifests/1.38.0" | head -n 8
done                                                       # 1panel 200 (OCI index 9535B), m.daocloud.io 401
ip route                                                   # default via 10.0.2.2 dev enp0s3
sudo timeout 25 /usr/local/bin/crictl pull docker.m.daocloud.io/rancher/mirrored-library-busybox:1.38.0 || true
# 24s 超时（context canceled）——公共加速站层文件下载卡死

# 尝试 2（最终解决）：删掉失效 registries.yaml，改用 k3s.service.env CONTAINERD_* 走 VirtualBox NAT 宿主机代理：
curl -sS -I --connect-timeout 5 --max-time 8 -x http://10.0.2.2:10808 https://registry-1.docker.io/v2/ | head -n 5
# HTTP/1.1 200 Connection established -> HTTP/2 401
sudo rm -f /etc/rancher/k3s/registries.yaml
sudo sh -c '[ -f /etc/systemd/system/k3s.service.env ] && { echo "--- old env ---"; cat /etc/systemd/system/k3s.service.env; cp -a /etc/systemd/system/k3s.service.env /etc/systemd/system/k3s.service.env.bak; } || echo "--- creating new k3s.service.env ---"'
sudo tee -a /etc/systemd/system/k3s.service.env >/dev/null << 'EOF'
CONTAINERD_HTTP_PROXY=http://10.0.2.2:10808
CONTAINERD_HTTPS_PROXY=http://10.0.2.2:10808
CONTAINERD_NO_PROXY=localhost,127.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.svc,.cluster.local
EOF
sudo chmod 600 /etc/systemd/system/k3s.service.env
sudo systemctl daemon-reload && sudo systemctl restart k3s && systemctl is-active k3s
sudo /usr/local/bin/crictl pull docker.io/rancher/mirrored-library-busybox:1.38.0   # Image is up to date
kubectl wait --for=condition=Ready pod/pvc-test-pod --timeout=90s                  # condition met
kubectl get pvc,pv,pod -o wide
# demo-data-pvc Bound -> pvc-105dce44-b930-4d56-b4b4-20bec33e4bf3 (100Mi, RWO, Delete); pvc-test-pod 1/1 Running (10.42.0.59)
```

```bash
# —— Step 2C：写入测试、检查宿主机目录/SELinux 上下文与删 Pod 重建数据持久性 ——
kubectl exec pvc-test-pod -- sh -c 'echo "persisted-from-pod1 $(date +%F-%T)" > /data/record.txt; ls -la /data; cat /data/record.txt'
# persisted-from-pod1 2026-12-09-06:37:20
sudo sh -c 'ls -ldZ /var/lib/rancher/k3s/storage; ls -laZ /var/lib/rancher/k3s/storage; ls -laZ /var/lib/rancher/k3s/storage/pvc-*'
# /var/lib/rancher/k3s/storage (drwx------ container_file_t:s0)
# pvc-105dce44-..._default_demo-data-pvc (drwxrwxrwx container_file_t:s0:c38,c502) -> record.txt (container_file_t:s0:c38,c502)

kubectl delete pod pvc-test-pod
kubectl apply -f pvc-test-pod.yaml
kubectl wait --for=condition=Ready pod/pvc-test-pod --timeout=60s
kubectl get pod pvc-test-pod -o wide                       # 1/1 Running, 新 IP 10.42.0.60
kubectl exec pvc-test-pod -- sh -c 'ls -la /data; cat /data/record.txt'
# persisted-from-pod1 2026-12-09-06:37:20（跨 Pod 重建完好留存）
```

```bash
# —— Step 3：Delete vs Retain 回收策略对照 ——
# 3A) 验证默认 Delete 策略：
kubectl delete -f pvc-test-pod.yaml -f pvc-demo.yaml && sleep 8
kubectl get pvc,pv                                         # No resources found
sudo sh -c 'ls -laZ /var/lib/rancher/k3s/storage'          # total 0（物理子目录已被自动清理）

# 3B) 创建 local-path-retain 存储类（Retain）并验证删 PVC/PV 后保留物理数据：
cat << 'EOF' > sc-local-path-retain.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-path-retain
provisioner: rancher.io/local-path
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
EOF

cat << 'EOF' > pvc-retain-demo.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: demo-retain-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path-retain
  resources:
    requests:
      storage: 100Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: pvc-retain-pod
spec:
  containers:
    - name: web
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: retain-storage
          mountPath: /data
  volumes:
    - name: retain-storage
      persistentVolumeClaim:
        claimName: demo-retain-pvc
EOF

kubectl apply -f sc-local-path-retain.yaml -f pvc-retain-demo.yaml
kubectl wait --for=condition=Ready pod/pvc-retain-pod --timeout=60s
kubectl get sc,pvc,pv                                      # pvc-38214ae1-... RECLAIM POLICY Retain, Bound
kubectl exec pvc-retain-pod -- sh -c 'echo "important-db-backup" > /data/keep-me.txt; cat /data/keep-me.txt'

kubectl delete -f pvc-retain-demo.yaml && sleep 5
kubectl get pvc,pv                                         # PV 仍在，STATUS: Released
sudo sh -c 'ls -laZ /var/lib/rancher/k3s/storage; cat /var/lib/rancher/k3s/storage/pvc-*/keep-me.txt'
# important-db-backup 完整留存
kubectl delete pv pvc-38214ae1-d03e-4dd0-9eb5-9c0944b9955c && sleep 3
kubectl get pv                                             # No resources found
sudo sh -c 'ls -laZ /var/lib/rancher/k3s/storage'          # 物理目录依然留存（label 恢复 container_file_t:s0）
sudo rm -rf /var/lib/rancher/k3s/storage/pvc-38214ae1-d03e-4dd0-9eb5-9c0944b9955c_default_demo-retain-pvc
kubectl delete -f sc-local-path-retain.yaml
```

```bash
# —— Step 4：部署 W10 全链路综合闭环应用（ConfigMap + PVC + Secret TLS + Deployment + Service + Ingress） ——
ls -l lab-tls-secret.yaml                                  # 复用第 4 课多域名自签证书 Secret
cat << 'EOF' > k3s-closure-app.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: portal-conf
data:
  default.conf: |
    server {
        listen 80;
        default_type text/plain;
        location = /healthz {
            access_log off;
            return 200 "healthy\n";
        }
        location /data/ {
            root /usr/share/nginx/html;
        }
        location / {
            return 200 "portal-app pod=$hostname uri=$request_uri\n";
        }
    }
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: portal-data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 100Mi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: portal-app
  labels:
    app: portal-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: portal-app
  template:
    metadata:
      labels:
        app: portal-app
    spec:
      containers:
        - name: web
          image: nginx:alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
          readinessProbe:
            httpGet:
              path: /healthz
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
          volumeMounts:
            - name: conf
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
              readOnly: true
            - name: portal-data
              mountPath: /usr/share/nginx/html/data
      volumes:
        - name: conf
          configMap:
            name: portal-conf
        - name: portal-data
          persistentVolumeClaim:
            claimName: portal-data-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: portal-svc
spec:
  type: ClusterIP
  selector:
    app: portal-app
  ports:
    - name: http
      port: 80
      targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: portal-ingress
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - portal.lab.example
      secretName: lab-tls
  rules:
    - host: portal.lab.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: portal-svc
                port:
                  number: 80
EOF

kubectl apply -f lab-tls-secret.yaml -f k3s-closure-app.yaml
kubectl rollout status deployment/portal-app --timeout=90s
kubectl exec deploy/portal-app -- sh -c 'echo "closure-ok-before-reboot $(date +%F-%T)" > /usr/share/nginx/html/data/state.txt; cat /usr/share/nginx/html/data/state.txt'
# closure-ok-before-reboot 2026-12-09-08:19:49
kubectl get pvc,pv,deploy,pod,svc,ingress -o wide
# portal-data-pvc Bound (pvc-965b819b-...); portal-app-5b89d9bd8d-vv75z 1/1 Running (10.42.0.65); portal-svc 10.43.73.146; portal-ingress traefik 80, 443

# node1 重启前跨机验收：
curl -sS -I --connect-timeout 3 http://192.168.56.12:80 | head -n 5              # nginx/1.26.3 200 OK
curl -sS --connect-timeout 3 --resolve portal.lab.example:30080:192.168.56.12 http://portal.lab.example:30080/
# portal-app pod=portal-app-5b89d9bd8d-vv75z uri=/
curl -ksS --connect-timeout 3 --resolve portal.lab.example:30443:192.168.56.12 https://portal.lab.example:30443/healthz
# healthy
curl -ksS --connect-timeout 3 --resolve portal.lab.example:30443:192.168.56.12 https://portal.lab.example:30443/data/state.txt
# closure-ok-before-reboot 2026-12-09-08:19:49
```

```bash
# —— Step 5 & Step 6：node2 整机重启自愈验收、node1 跨机复验与课末清理 ——
sudo reboot

# 重连 node2 后核验自愈持久性：
uptime; free -h                                            # up 4 min; Mem 2.9Gi, available 1.4Gi, Swap 0B used
systemctl is-active k3s nginx prometheus-node-exporter docker   # 4 项均为 active
kubectl wait --for=condition=Ready node/node2.lab.example --timeout=120s
kubectl -n kube-system rollout status deploy/traefik --timeout=120s
kubectl rollout status deployment/portal-app --timeout=120s
kubectl get nodes -o wide                                  # node2.lab.example Ready v1.37.3+k3s1
kubectl -n kube-system get pods,svc -o wide                # traefik NodePort 80:30080/TCP,443:30443/TCP，无 svclb-traefik
kubectl get pvc,pv,deploy,pod,svc,ingress -o wide          # portal-data-pvc Bound 同 PV；portal-app 1/1 Running (RESTARTS 1, 新 IP 10.42.0.68)
sudo ss -lntup | grep -E ':(80|443|6443|8088|9100|10250|30080|30443)\b'
# 宿主 nginx 稳占 80/8088、k3s-server 6443/10250、node_exporter 9100，443 未被占

# node1 跨机重启后复验：
curl -sS -I --connect-timeout 3 http://192.168.56.12:80 | head -n 5              # nginx/1.26.3 200 OK
curl -sS --connect-timeout 3 --resolve portal.lab.example:30080:192.168.56.12 http://portal.lab.example:30080/
# portal-app pod=portal-app-5b89d9bd8d-vv75z uri=/
curl -ksS --connect-timeout 3 --resolve portal.lab.example:30443:192.168.56.12 https://portal.lab.example:30443/healthz
# healthy
curl -ksS --connect-timeout 3 --resolve portal.lab.example:30443:192.168.56.12 https://portal.lab.example:30443/data/state.txt
# closure-ok-before-reboot 2026-12-09-08:19:49

# node2 课末清理业务演示资源并保留稳态环境：
cd ~/k3s-lab
kubectl delete -f k3s-closure-app.yaml -f lab-tls-secret.yaml && sleep 8
kubectl get all,ingress,secret,pvc,pv                      # 仅剩 service/kubernetes
sudo sh -c 'ls -laZ /var/lib/rancher/k3s/storage'          # total 0
kubectl -n kube-system get pods,svc                        # 4 系统组件 Running，traefik NodePort 30080/30443
free -h                                                    # Mem 2.9Gi, available 1.3Gi, Swap 0B used
ls -la ~/k3s-lab/                                          # 留存本课 5 份与前四课 12 份 YAML 及测试证书（共 19 个文件）
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `WaitForFirstConsumer` 延迟绑定 | `apply pvc-demo.yaml`、`get pvc,pv`、`describe pvc` | 未挂 Pod 前停 `Pending` 无 `PV`，挂 Pod 后变 `Bound` | ✅ |
| 容器写入、`SELinux` 与删 Pod 持久性 | `exec` 写入、`ls -laZ`、`delete pod` 后重建再读 | 目录带 `container_file_t:s0:cX,cY`，Pod 换新 IP 后数据保留 | ✅ |
| `Delete` vs `Retain` 回收策略 | `delete` 两类 `PVC` 后查 `get pv` 与 `/var/lib/rancher/k3s/storage` | `Delete` 自动清 `PV` 与目录；`Retain` 留 `Released` `PV` 与物理文件 | ✅ |
| `containerd` 代理打通与隔离 | `k3s.service.env` `CONTAINERD_*` + `crictl pull` | 不开 TUN 可拉通 `busybox:1.38.0`，且集群内部网络零干扰 | ✅ |
| 综合全链路部署与跨机访问 | `node1` `curl` `30080`/`30443` `/`、`/healthz`、`/data/state.txt` | 宿主 `80` 无损，`HTTPS` 终结并返回 `healthy` 与持久化状态文件 | ✅ |
| 重启后仍生效（整机自愈验收） | `node2` `sudo reboot` 后复验服务、`traefik`、`PVC` 及 `node1` `curl` | `4` 项系统服务自启、`traefik` 无 `svclb`、数据仍读出 `closure-ok-before-reboot` | ✅ |
| 课末清理与节点余量 | `kubectl delete -f`、`ls /var/lib/rancher/k3s/storage`、`free -h` | 业务资源与测试卷全清，仅留稳态 `traefik`，`available 1.3Gi` | ✅ |

## 踩坑

- **首次挂载 `PVC` 时 `pvc-test-pod` 超时卡死 `Pending`（`PreBind plugin "VolumeBinding": context deadline exceeded`）** → 关闭宿主机代理 TUN 模式后，`node2` 直连 `registry-1.docker.io` 解析到被阻断 IP（`108.160.x`/`31.13.x`/`199.59.x`、`2a03:2880:...`），导致 `local-path-provisioner` 首次拉起的 `helper-pod` 镜像 `rancher/mirrored-library-busybox:1.38.0` 无法拉取并每 `120s` 超时重建；中途曾尝试写 `/etc/rancher/k3s/registries.yaml` 指向 `docker.1ms.run`/`1panel.live`/`m.daocloud.io` 公益加速源，清单虽可握手但层文件压缩包下载超时卡死（`bytes read=1871`、`timeout 25` 取消） → 果断止损删掉 `registries.yaml`，先用 `curl -x http://10.0.2.2:10808` 测通 VirtualBox NAT 宿主机代理，再在 `/etc/systemd/system/k3s.service.env` 配 `CONTAINERD_HTTP_PROXY`/`CONTAINERD_HTTPS_PROXY`/`CONTAINERD_NO_PROXY` 并 `daemon-reload` 重启 `k3s` 后秒通。

## 卡点 / 没想明白的

- 课堂按主次裁决快速明确：`Rancher` 厂商归属、`cm`（`ConfigMap` 缩写）、`mkdir -m` 权限模式、`busybox` 轻量工具镜像、`sudo secure_path` 白名单机制、`Harbor` 企业私有仓库定位、容器镜像“清单（Manifest）vs 层文件（Layer/Blob）”结构、`SELinux` `MCS` 类别隔离编号、`wait --for=condition=Ready` vs `rollout status` 职责边界，以及 `DaemonSet`/`StatefulSet` 一句话定位。
- 课后题全部答对核心要点；小幅打磨点：第 3 题在 YAML 里必须严格首字母大写写作 `Retain`，第 2/4 题面试口述可补齐 `WaitForFirstConsumer` 与 `helper-pod` 拉镜像失败阻塞 `PreBind` 的完整因果链。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 Kubernetes 持久化存储的三层模型中，`PV`、`PVC` 和 `StorageClass` 里，哪一个对象代表“业务按需提交的存储需求申请单”（不直接写死底层存储实现）？
<details><summary>批改要点</summary>

`PVC`（`PersistentVolumeClaim`，持久卷申领）。1 分。
</details>

2. （解释原因）今天在 Step 2A 只提交 `demo-data-pvc`、还没创建使用它的 `Pod` 时，为什么 `kubectl get pvc` 显示它一直卡在 `Pending` 状态且集群里也没有生成任何 `PV`？
<details><summary>批改要点</summary>

`local-path` 的 `volumeBindingMode` 默认是 `WaitForFirstConsumer`（延迟绑定），控制面必须等首个使用它的 `Pod` 经调度器选定节点后，才知道要在哪台节点建目录并创建 `PV` 完成绑定。1 分。
</details>

3. （应用新场景）如果要在 `node2` 上部署一个不允许因为误删 `PVC` 而连带抹掉底层数据的核心数据库，在新建自定义 `StorageClass` 时，应该把 `reclaimPolicy` 从默认的 `Delete` 改成什么？
<details><summary>批改要点</summary>

`Retain`（注意 YAML 清单里严格区分大小写，首字母须大写）。1 分。
</details>

4. （排障）今天 `pvc-test-pod` 一度卡在 `Pending`、底部报错 `running PreBind plugin "VolumeBinding"`，随后我们顺着 `local-path-provisioner` 日志与 `kube-system` 事件往下追，查出的直接根因是什么？
<details><summary>批改要点</summary>

`local-path-provisioner` 在创建物理目录时临时拉起的 `helper-pod` 无法连接外网下载 `rancher/mirrored-library-busybox:1.38.0` 镜像，导致建卷超时（`120s`），连带使 `PVC` 无法完成绑定、`Pod` 被阻塞在 `PreBind`。1 分。
</details>

5. （反事实）假如在**多节点集群**中，一个挂载了 `local-path` `PVC` 的业务 `Pod` 原本运行在 `node2` 上，后来因为节点故障被重新调度到了另一台节点 `node3`，从底层存储落盘位置的角度来看，为什么新节点上的 `Pod` 依然读不到之前写入的数据？
<details><summary>批改要点</summary>

`local-path` 把持久化目录建在原节点 `node2` 的本地磁盘上（仅支持单节点 `ReadWriteOnce`），数据绑死在单台宿主机，调度迁移到 `node3` 后自然无法访问到 `node2` 本机硬盘上的旧目录（多节点漂移需改用 `NFS` 或分布式块存储 `CSI`）。1 分。
</details>

作答结果：5/5。最薄弱点：无（注意 YAML 写法严格首字母大写为 `Retain`，面试口述时补全 `WaitForFirstConsumer` 与 `helper-pod` 镜像拉取失败阻塞 `PreBind` 的细节）。

## 复习记录

起算日是 12-09。

- [x] D+1（12-10，3.5/4（合并复习，两篇六题合计 5.5/6，不是本篇单独 6 题）；精准答对 `StorageClass` 无 `spec:` 顶层层级、`Retain` 首字母大写、`CONTAINERD_HTTPS_PROXY` 前缀变量与延迟绑定原理；扣分点：将 `WaitForFirstConsumer` 误拼为 `WaitForFirstClusimer`，留待 `D+3（12-12）` 复测拼写）
- [x] D+3（12-12，2/2（合并复习，三篇六题合计 6/6，不是本篇单独 6 题）；攻克上次拼写扣分点，准确写出 `WaitForFirstConsumer`（含大小写），并答对 `local-path` 数据绑死在原节点本地磁盘导致跨节点调度无法读取）
- [x] D+7（12-16，2/2（合并复习，三篇六题合计 5.5/6，不是本篇单独 6 题）；精准答出 `Retain` 删除 `PVC`/`PV` 后宿主机物理目录仍保留，及 `CONTAINERD_*` 仅限定内嵌 `containerd` 镜像拉取不干扰 `K3s` 控制面；口述可补明不注入业务容器环境变量）
