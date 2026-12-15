# 轻量 K8s（k3s）第三课：ConfigMap / Secret、探针与 Pod 典型故障排查

- 日期：2026-12-08（Asia/Shanghai；12-07 上午起课，12-08 上午完成）
- 考点：运维扩展 —— `ConfigMap` / `Secret`（`stringData` 自动 `Base64` 编码、`envFrom`、整目录 `volumeMounts` `..data` 符号链接与 `subPath` 单文件挂载）、`readinessProbe` 与 `livenessProbe`（`HTTP GET` 探测、`EndpointSlice` `conditions.ready` 摘流边界、容器重启与 Pod IP 关系）及 4 类典型 Pod 故障复现排查（`CreateContainerConfigError` / `ImagePullBackOff` / `CrashLoopBackOff` / `Pending`）。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox 7.2），`node2`（`192.168.56.12`，`1 vCPU` / `2.9Gi` 内存 / `2.0Gi` Swap，K3s `v1.37.3+k3s1` / `containerd 2.3.7-k3s1`），用户 `fqh`
- 状态：完成（`ConfigMap`/`Secret` 双方式注入、`..data` 与 `subPath` 对比、`readinessProbe` 摘流恢复与 `livenessProbe` 强杀重启、4 类故障 Pod 定位与 `/var/log/pods` 落盘日志核查、资源清理全部通过）
- 来源：课堂终端记录。归档时没有重跑

## 目标

在 `node2` 单节点 K3s 上将配置与敏感凭据从容器镜像中解耦（`ConfigMap` / `Secret`），验证 `readinessProbe` 与 `livenessProbe` 的真实流量摘除与容器重启行为差异，并亲手复现定位 4 类高频 Pod 故障状态。

## 关键概念

- **`ConfigMap` 与 `Secret` 核心边界**：
  - 两者均无 `spec` 段；`ConfigMap` 用 `data:` 存非敏感文本/配置文件片段（多行文件用 YAML 字面块标量 `|` 保留换行符）；
  - `Secret`（`type: Opaque` 为通用自定义密文类型）可用 `stringData:` 写明文，提交给 `kube-apiserver` 后自动转为 `Base64` 存入 `data:`；
  - **`Base64` 是编码（Encoding）而非加密（Encryption）**：`echo '<串>' | base64 -d` 即可直接还原明文，且 `kubectl apply` 还会在 `metadata.annotations` 的 `last-applied-configuration` 中留存提交快照；真正防泄露需依赖 `RBAC`（基于角色的访问控制）与静态落盘加密（`Encryption at Rest`）。
- **配置注入容器的两种方式与热更新边界**：
  - **`envFrom`**（`configMapRef` / `secretRef`）：批量导入为容器进程环境变量（`Secret` 自动解码成明文），**进程启动后不会随配置修改自动热更新**，须重建 Pod；
  - **`volumes` + `volumeMounts` 整目录挂载**：`kubelet` 在挂载目录下维护带时间戳的实体目录与符号链接 `..data` 原子切换，配置修改后**会自动热更新文件内容**（应用是否重载另算），但直接挂到容器已有目录会遮蔽原文件；
  - **`subPath` 单文件挂载**：只将某一个键替换容器内指定路径文件而不遮蔽同级目录，代价是绕过了 `..data` 符号链接机制，文件表现为普通文件而非符号链接，**失去自动热更新能力**。
- **`readinessProbe`（就绪探针）vs `livenessProbe`（存活探针）**：
  - **`readinessProbe`**：判断「能不能接流量」；连续失败达 `failureThreshold` 后**绝不杀容器**，`READY` 变为 `0/1`（`RESTARTS` 为 `0`），并把 `EndpointSlice` 中对应后端的 `conditions.ready` 设为 `false`，`kube-proxy` 撤除转发规则实现摘流；恢复后自动加回；
  - **`livenessProbe`**：判断「进程是否死锁/卡死」；连续失败后 `kubelet` **杀掉容器并原地重建**（`RESTARTS` `+1`）。因底层维持网络的 `pause` 沙箱容器未销毁，**Pod 名字与 IP 保持不变**（区别于 `kubectl delete pod` 重建整 Pod 导致的 IP 漂移）。
  - 补充：`startupProbe`（启动探针）用于保护慢启动应用在启动完成前不被 `livenessProbe` 误杀；健康检查路径后缀 `z`（如 `/healthz`）源自 Google Borg 的 z-pages 命名习惯，用于避免与业务路径撞名。
- **Pod 四类典型故障排查路线**：
  - **`Pending`**：调度器阶段卡住（如 `requests.memory` 超出节点可用资源，见 `Events` `FailedScheduling`）；
  - **`CreateContainerConfigError`**：镜像已拉取但在启动容器前装配配置出错（如引用不存在的 `ConfigMap` / `Secret`）；
  - **`ErrImagePull` → `ImagePullBackOff`**：镜像拉取失败（如 Tag 不存在）并进入指数退避重拉；
  - **`CrashLoopBackOff`**：容器启动后立刻报错退出并不断退避重启；排查结合 `kubectl logs`（当前已退出时可直接不加 `--previous`，未回收时加 `--previous` 看上一任）、`kubectl describe pod` 的 `State`/`Last State`（`Reason` 与 `Exit Code`）与 `Events`，以及节点 `/var/log/pods/`（目录权限 `0750 root:root`）。

## 关键步骤

```bash
# —— Step 1：node2 基线巡检（1.4Gi 可用内存、三大服务正常、集群无残留、本地已缓存 nginx:alpine） ——
uptime; free -h
# 11:29:25 up 50 min; Mem 2.9Gi (used 1.5Gi, available 1.4Gi); Swap 2.0Gi (0B used)
systemctl is-active k3s nginx prometheus-node-exporter     # 3 项均为 active
kubectl get nodes -o wide; kubectl get all                 # node2.lab.example Ready v1.37.3+k3s1; 仅 service/kubernetes
ls -la ~/k3s-lab; sudo /usr/local/bin/crictl images        # 已缓存 nginx:alpine (28.8MB) 与 nginx:stable-alpine
```

```bash
# —— Step 2：创建 ConfigMap / Secret（stringData 自动转 Base64），验证 envFrom、..data 与 subPath 挂载 ——
cd ~/k3s-lab
cat << 'EOF' > app-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  APP_GREETING: "hello-k3s-configmap"
  default.conf: |
    server {
        listen 80;
        location / {
            root /usr/share/nginx/html;
            index index.html;
        }
        location = /healthz {
            access_log off;
            return 200 "healthy\n";
        }
    }
EOF

cat << 'EOF' > db-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_USER: "appuser"
  DB_PASS: "lab-demo-pass"
EOF

kubectl apply -f app-config.yaml -f db-secret.yaml        # configmap/app-config created; secret/db-secret created
kubectl get configmap app-config                           # DATA 3
kubectl get secret db-secret                               # TYPE Opaque, DATA 2
kubectl get secret db-secret -o yaml
# data.DB_PASS: bGFiLWRlbW8tcGFzcw==; annotations.last-applied-configuration 亦可见提交原文
echo 'bGFiLWRlbW8tcGFzcw==' | base64 -d; echo              # lab-demo-pass（证实 Base64 只是编码）

cat << 'EOF' > app-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-deploy
  labels:
    app: cfg-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cfg-demo
  template:
    metadata:
      labels:
        app: cfg-demo
    spec:
      containers:
        - name: web
          image: nginx:alpine
          ports:
            - containerPort: 80
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: db-secret
          volumeMounts:
            - name: config-vol
              mountPath: /etc/app-config
              readOnly: true
            - name: config-vol
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
              readOnly: true
      volumes:
        - name: config-vol
          configMap:
            name: app-config
EOF

kubectl apply -f app-deploy.yaml
kubectl rollout status deployment/app-deploy --timeout=60s
kubectl get pods -l app=cfg-demo -o wide                   # app-deploy-5bb75d4c-g67xm 1/1 Running 10.42.0.23
kubectl exec deploy/app-deploy -- sh -c 'env | grep -E "^(APP_|DB_)"; echo "---"; ls -la /etc/app-config; echo "---"; ls -la /etc/nginx/conf.d /usr/share/nginx/html; echo "---"; wget -qO- http://127.0.0.1/healthz'
# 1) env 见 DB_PASS=lab-demo-pass（已自动解码）；2) /etc/app-config 见 ..data -> ..2026_12_08_... 符号链接；
# 3) /etc/nginx/conf.d/default.conf 为常规文件；/usr/share/nginx/html 含 50x.html (497B) 与 index.html (896B)；4) /healthz 返回 healthy
```

```bash
# —— Step 3：配置双探针与 app-svc，实测 readinessProbe 摘流恢复与 livenessProbe 强杀重启 ——
cd ~/k3s-lab
cat << 'EOF' > app-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-deploy
  labels:
    app: cfg-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cfg-demo
  template:
    metadata:
      labels:
        app: cfg-demo
    spec:
      containers:
        - name: web
          image: nginx:alpine
          ports:
            - containerPort: 80
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: db-secret
          volumeMounts:
            - name: config-vol
              mountPath: /etc/app-config
              readOnly: true
            - name: config-vol
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
              readOnly: true
          readinessProbe:
            httpGet:
              path: /50x.html
              port: 80
            initialDelaySeconds: 2
            periodSeconds: 3
            timeoutSeconds: 1
            failureThreshold: 2
            successThreshold: 1
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 3
            timeoutSeconds: 1
            failureThreshold: 2
      volumes:
        - name: config-vol
          configMap:
            name: app-config
EOF

cat << 'EOF' > app-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: app-svc
spec:
  type: ClusterIP
  selector:
    app: cfg-demo
  ports:
    - name: http
      port: 80
      targetPort: 80
EOF

kubectl apply -f app-deploy.yaml -f app-svc.yaml
kubectl rollout status deployment/app-deploy --timeout=60s
kubectl get pods -l app=cfg-demo                           # app-deploy-89448c6c8-nmznp 1/1 Running
kubectl get svc app-svc                                    # ClusterIP 10.43.161.20:80
kubectl get endpointslices -l kubernetes.io/service-name=app-svc   # ENDPOINTS 10.42.0.24

# 3A) 破坏并恢复 readinessProbe（只摘流不重启）：
kubectl exec deploy/app-deploy -- mv /usr/share/nginx/html/50x.html /tmp/50x.html.bak
sleep 8
kubectl get pods -l app=cfg-demo                           # 0/1 Running, RESTARTS 0
kubectl get endpointslices -l kubernetes.io/service-name=app-svc   # 列表仍显示 10.42.0.24
kubectl describe pod -l app=cfg-demo | tail -n 15          # Warning Unhealthy: Readiness probe failed (404)
kubectl get endpoints app-svc                              # ENDPOINTS 列为空白（非 <none>）
kubectl get endpointslices -l kubernetes.io/service-name=app-svc -o yaml | grep -A 6 'endpoints:'
# conditions: ready: false, serving: false, terminating: false
curl --connect-timeout 2 -sS http://10.43.161.20/healthz || echo "traffic-blocked"
# curl: (7) Failed to connect to 10.43.161.20 port 80 -> traffic-blocked

kubectl exec deploy/app-deploy -- mv /tmp/50x.html.bak /usr/share/nginx/html/50x.html
sleep 5
kubectl get pods -l app=cfg-demo                           # 1/1 Running, RESTARTS 0
kubectl get endpoints app-svc                              # 10.42.0.24:80
kubectl get endpointslices -l kubernetes.io/service-name=app-svc -o yaml | grep -A 6 'endpoints:'   # ready: true, serving: true
curl --connect-timeout 2 -sS http://10.43.161.20/healthz   # healthy

# 3B) 破坏 livenessProbe（强杀重建容器，Pod 名与 IP 不变）：
kubectl exec deploy/app-deploy -- rm /usr/share/nginx/html/index.html
sleep 12
kubectl get pods -l app=cfg-demo -o wide                   # app-deploy-89448c6c8-nmznp 1/1 Running RESTARTS 1, IP 仍为 10.42.0.24
kubectl describe pod -l app=cfg-demo | grep -A 12 'State:' # Last State: Terminated / Reason: Completed / Exit Code: 0
kubectl describe pod -l app=cfg-demo | tail -n 15          # Events: Liveness probe failed (403) x2 -> Killing -> Pulled/Created/Started
kubectl exec deploy/app-deploy -- ls -la /usr/share/nginx/html   # 重建后 index.html (896B) 自动恢复
```

```bash
# —— Step 4：复现 4 类典型 Pod 故障并逐一排查 ——
cd ~/k3s-lab
cat << 'EOF' > bad-pods-prestart.yaml
apiVersion: v1
kind: Pod
metadata:
  name: bad-config-pod
  labels:
    role: troubleshoot
spec:
  containers:
    - name: web
      image: nginx:alpine
      envFrom:
        - configMapRef:
            name: missing-config
---
apiVersion: v1
kind: Pod
metadata:
  name: bad-image-pod
  labels:
    role: troubleshoot
spec:
  containers:
    - name: web
      image: nginx:nonexistent-tag-999
EOF

kubectl apply -f bad-pods-prestart.yaml
sleep 10
kubectl get pods -l role=troubleshoot                      # bad-config-pod CreateContainerConfigError; bad-image-pod ImagePullBackOff
kubectl describe pod bad-config-pod | tail -n 12           # Scheduled -> Pulled -> Failed: configmap "missing-config" not found
kubectl describe pod bad-image-pod | tail -n 12            # Pulling -> not found -> ErrImagePull -> BackOff -> ImagePullBackOff

cat << 'EOF' > bad-pods-runtime.yaml
apiVersion: v1
kind: Pod
metadata:
  name: bad-crash-pod
  labels:
    role: troubleshoot
spec:
  containers:
    - name: web
      image: nginx:alpine
      command: ["sh", "-c", "echo boot-error-missing-env >&2; exit 1"]
---
apiVersion: v1
kind: Pod
metadata:
  name: bad-pending-pod
  labels:
    role: troubleshoot
spec:
  containers:
    - name: web
      image: nginx:alpine
      resources:
        requests:
          memory: "10Gi"
EOF

kubectl apply -f bad-pods-runtime.yaml
sleep 15
kubectl get pods -l role=troubleshoot                      # bad-crash-pod Error (RESTARTS 2); bad-pending-pod Pending
kubectl logs bad-crash-pod --previous
# unable to retrieve container logs for containerd://8d91f5f1e997a2fb68b67a9a822b7c6c2005015946d406c0616ccefe019cb375
kubectl describe pod bad-crash-pod | grep -A 12 'State:'   # State/Last State: Terminated, Reason: Error, Exit Code: 1, Restart Count: 4
kubectl describe pod bad-crash-pod | tail -n 12            # Events: Back-off restarting failed container
kubectl describe pod bad-pending-pod | tail -n 10          # Events: FailedScheduling: 0/1 nodes are available: 1 Insufficient memory

kubectl get pods -l role=troubleshoot                      # bad-crash-pod 进入 CrashLoopBackOff (RESTARTS 6)
kubectl logs bad-crash-pod                                 # boot-error-missing-env（不加 --previous 直接读最新已退出容器日志）
```

```bash
# —— Step 5：验证节点 /var/log/pods 落盘日志并清理本课所有集群资源 ——
sudo ls -ld /var/log/pods                                  # drwxr-x---. 10 root root /var/log/pods
sudo sh -c 'ls -la /var/log/pods/default_bad-crash-pod_*/web/'   # -rw-r-----. 1 root root 68 10.log
sudo sh -c 'cat /var/log/pods/default_bad-crash-pod_*/web/*.log'
# 2026-12-08T10:44:33.371565459+08:00 stderr F boot-error-missing-env

kubectl delete -f bad-pods-runtime.yaml -f bad-pods-prestart.yaml -f app-svc.yaml -f app-deploy.yaml -f app-config.yaml -f db-secret.yaml
kubectl get all                                            # 仅剩 service/kubernetes
kubectl get configmap,secret                               # 仅剩 configmap/kube-root-ca.crt
free -h                                                    # Mem 2.9Gi, available 1.4Gi, Swap 0B used
ls -la ~/k3s-lab                                           # 保留本课 6 份 YAML 与前两课 3 份 YAML（共 9 份）
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `ConfigMap`/`Secret` 创建与 `Base64` 验证 | `apply`、`get secret -o yaml`、`echo ... \| base64 -d` | `stringData` 自动转 `Base64` 且可 `base64 -d` 还原明文 | ✅ |
| `envFrom`、整目录与 `subPath` 注入 | `kubectl exec` 查 `env`、`ls -la /etc/app-config`、`wget /healthz` | `DB_PASS` 解码入环境、见 `..data` 符号链接、`subPath` 替换 `default.conf` 返回 `healthy` | ✅ |
| `readinessProbe` 摘流与恢复 | 移走再还原 `50x.html`、查 `EndpointSlice` YAML 与 `curl 10.43.161.20` | `0/1 Running`（`RESTARTS 0`）、`ready: false`、`curl` 被拒；恢复后 `1/1` 且通 | ✅ |
| `livenessProbe` 强杀重启与 IP 保持 | `rm index.html`、查 `get pods -o wide`、`describe` `State`/`Events` | `403` 触发 `Killing` 重建容器，`RESTARTS 0→1`，Pod 名/IP 不变且 `index.html` 恢复 | ✅ |
| 4 类 Pod 故障与节点日志核查 | `bad-pods-*.yaml`、`describe`、`logs`、`sudo sh -c` 查 `/var/log/pods` | 四态同屏抓齐，`logs` 与 `10.log` 均打出 `boot-error-missing-env` | ✅ |
| 资源清理与节点余量 | `kubectl delete -f`、`get all`、`get configmap,secret`、`free -h` | 仅剩 `kubernetes` 与 `kube-root-ca.crt`，`available 1.4Gi` | ✅ |
| 重启后仍生效 | — | 测试资源已按课末清理，YAML 保存在 `~/k3s-lab/` | 未验证（测试资源已清理） |

## 踩坑

- `readinessProbe` 失败后执行 `kubectl get endpointslices -l kubernetes.io/service-name=app-svc`，发现 `ENDPOINTS` 列依然显示 `10.42.0.24`（同时老版 `kubectl get endpoints` 的 `ENDPOINTS` 列直接留白）→ `EndpointSlice` 列表摘要仅展示关联地址，真正控制 `kube-proxy` 摘流的是其内部 `conditions.ready: false` → 查 `EndpointSlice` 必须用 `-o yaml` 核对 `conditions.ready` 或用 `curl` 实测流量通断。
- `livenessProbe` 杀掉并重启 Nginx 容器后，`kubectl describe pod` 里的 `Last State` 显示 `Reason: Completed`、`Exit Code: 0` → `kubelet` 发 `SIGTERM` 使 Nginx 优雅退出导致退出码为 `0` → 排查重启根因不能只盯 `Exit Code`，必须结合底部 `Events` 的 `Unhealthy` 与 `Killing` 事件。
- `bad-crash-pod` 以 `0` 秒间隔快速循环崩溃重启后，执行 `kubectl logs bad-crash-pod --previous` 报 `unable to retrieve container logs for containerd://...` → `kubelet` 垃圾回收机制快速清理了早先的已退出容器实例 → 处于 `Terminated` 退避期时直接运行不加 `--previous` 的 `kubectl logs` 读最新已退出容器，同时用 `describe` 核对 `State`/`Last State` 退出码或查节点 `/var/log/pods/`。
- 宿主机直接执行 `sudo ls -la /var/log/pods/default_bad-crash-pod_*/web/` 报 `No such file or directory` → `/var/log/pods` 权限为 `drwxr-x--- root root`（`0750`），通配符 `*` 先在普通用户 `fqh` Shell 展开失败并把字面 `*` 传给了 `sudo ls` → 改用 `sudo sh -c 'ls -la ...*...'` 让通配符在 `root` 子 Shell 内展开后成功读取 `10.log`。

## 卡点 / 没想明白的

- 课堂按主次裁决快速明确：`..data` 符号链接原子切换原理、标签亲和性与 `PVC`（`PersistentVolumeClaim`）现阶段先不深究、`healthz` 尾缀 `z` 源于避免与业务路径撞名、`base64 -d` 表示解码。
- 课后第 2 题答对核心机制（`..data` 符号链接与 `subPath`），仅顺带提醒术语精确性：整目录挂载的文件支持热更新，真正不热更新的是加了 `subPath` 的单文件挂载（而非泛泛的“文件挂载”）。

## 面试题（5 道，对话中作答后批改）

1. （复述）在今天创建的 `db-secret.yaml` 里，即使 `kubectl get secret db-secret -o yaml` 看到的 `DB_PASS` 是 `bGFiLWRlbW8tcGFzcw==`，为什么说 Kubernetes 的 `Secret` 默认**并不等于加密**？
<details><summary>批改要点</summary>

`Secret` 默认仅使用 `Base64` 编码而非加密，任何能读到 `Secret` 的人直接执行 `base64 -d` 即可还原明文（真正的安全防护需配合 `RBAC` 权限控制与静态落盘加密 `Encryption at Rest`）。1 分。
</details>

2. （解释原因）今天我们用 `subPath: default.conf` 把配置单独挂进了容器里的 `/etc/nginx/conf.d/default.conf`。如果后续修改了 `ConfigMap` `app-config` 里的 `default.conf` 内容，容器里这个文件为什么**不会**像 `/etc/app-config` 目录那样自动热更新？
<details><summary>批改要点</summary>

整目录挂载依靠 `..data` 符号链接原子切换实现自动热更新；使用 `subPath` 单文件挂载绕过了 `..data` 符号链接机制（直接绑定创建时的文件对象），因此不会随 `ConfigMap` 更新而自动更新（注意：是 `subPath` 不热更新，整目录挂载下的文件本身支持热更新）。1 分。
</details>

3. （应用新场景）假设线上有个业务 Pod 因为依赖的外部服务短暂抖动，你希望在异常期间让 `Service` **暂时停止给它转发新流量、同时不要杀掉重启这个容器**，等依赖恢复后再自动重新接入流量，应该给容器配置 `readinessProbe` 还是 `livenessProbe`？
<details><summary>批改要点</summary>

配置 `readinessProbe`（就绪探针）。`readinessProbe` 失败只摘除转发流量（`EndpointSlice` `conditions.ready: false`）而不重启容器，恢复后自动重新接入。1 分。
</details>

4. （排障）上线新服务时，如果 `kubectl get pods` 显示 Pod 一直卡在 **`CreateContainerConfigError`** 状态（`RESTARTS` 为 `0`），结合今天 `bad-config-pod` 的现场复现，最常见是哪类问题导致的？
<details><summary>批改要点</summary>

容器引用了不存在的 `ConfigMap` 或 `Secret` 对象（或缺失对应 key），导致 `kubelet` 在启动容器前的配置装配阶段报错阻断。1 分。
</details>

5. （反事实）今天把 `index.html` 删掉触发 `livenessProbe` 失败后，`kubelet` 杀掉并重启了容器（`RESTARTS` 从 `0` 变成 `1`），但 Pod 的名字和 IP（`10.42.0.24`）却完全没变。为什么同样是“重启恢复”，它的 IP 没有像上节课 `kubectl delete pod` 那样发生漂移？
<details><summary>批改要点</summary>

`livenessProbe` 失败仅杀死并重启 Pod 内部的业务容器，而不是删除重建整个 Pod（底层维持 Pod 网络命名空间与 IP 的 `pause` 沙箱容器未销毁），因此 Pod 名称与 IP 保持不变。1 分。
</details>

作答结果：5/5。全部要点答全，无错误或关键遗漏；小幅措辞打磨点：第 2 题区分「整目录挂载下的文件可热更新」与「`subPath` 单文件挂载不热更新」，第 5 题面试口述可顺带提一句底层 `pause` 沙箱容器保留了网络命名空间。

## 复习记录

起算日是 12-08。

- [x] D+1（12-09，1/2（合并复习，四篇六题合计 4.0/6，不是本篇单独 6 题）；答对整目录 `volumeMounts` 通过 `..data` 符号链接热更新，遗忘 `readinessProbe` 摘流需查 `EndpointSlice` YAML 的 `conditions.ready` 字段，留待 `D+3（12-11）` 复测）
- [x] D+3（12-11，2/2（合并复习，四篇六题合计 4.5/6，不是本篇单独 6 题）；攻克 `D+1` 扣分点，精准答对 `EndpointSlice` YAML 的 `conditions.ready` 摘流字段，以及 `subPath` 单文件挂载绕过 `..data` 符号链接导致不热更新机制）
- [x] D+7（12-15，1/1（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；精准答出早先退出实例已被回收时直接执行不带 `--previous` 的 `kubectl logs <pod>` 读取最新一次日志）
