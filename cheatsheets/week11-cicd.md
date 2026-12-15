# W11 速查：CI/CD 与 GitHub Actions

## CI/CD 核心概念与 GitHub Actions + GHCR 流水线（12-10，Git Bash + GitHub + node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 核查 GitHub CLI 登录与工作流权限 | `gh auth status`（推送 `.github/workflows/*.yml` 需含 `workflow` scope） |
| Git 日常提交最小闭环 | `git status` → `git diff` → `git add .` → `git commit -m "..."` → `git push`（查短哈希 `git log -n 1 --oneline`） |
| 用当前目录建仓并首次推送 | `gh repo create cicd-demo --public --source=. --remote=origin --push` |
| 查看云端流水线列表与执行摘要 | `gh run list --limit 3`、`gh run view <run-id>`（加 `-w` 在浏览器打开折叠视图） |
| 只看失败步骤报错日志 | `gh run view <run-id> --log-failed`（抓三处：`##[group]` 命令、`line N`/`^---^` 提示、`##[error]` 退出码） |
| 过滤指定 Job 镜像推送摘要 | `gh run view --job=<job-id> --log \| grep -F "image.name"`（`-F` 按纯字面量匹配，不把 `.` 当正则） |
| 验证拉取云端 `GHCR` `SHA` 制品 | `sudo /usr/local/bin/crictl pull ghcr.io/<owner>/<repo>:sha-<短哈希>`、`kubectl run ... --image=...` |

- **`CI` vs `Continuous Delivery` vs `Continuous Deployment`**：`CI` 管代码检查、测试与出制品；**持续交付**留人工审批门禁后上线；**持续部署**全自动无人值守上线。
- **`PR`（Pull Request）方向与意义**：是开发者请求维护者把自己的功能分支**拉取合并**进 `main`（GitLab 叫 `MR`），配合 `on: pull_request:` 提前触发检查、不合入不推送制品。
- **`Push` vs `Pull`（`GitOps`）**：`Push` 由 CI 拿 `SSH`/`kubeconfig` 主动推变更；`Pull`/`GitOps`（如 `Argo CD` / 内网 `Self-hosted Runner`）由内网侧主动拉取变更，凭据不出内网。
- **GitHub Actions 核心写法边界**：
  - `.github/workflows/*.yml` 必须放在此固定目录；`jobs:` 下多作业**默认并行**，须写 **`needs: <job_id>`** 串行卡门禁；
  - `run:` 默认使用 **`bash -e`**（遇非 0 退出码立刻熔断，**Fail Fast** 把轻量 `shellcheck` 放 `docker build` 之前）；Windows 仓库调脚本宜写 `bash scripts/xxx.sh` 避开跨平台可执行位丢失；
  - **最小权限与防污染**：顶层 `permissions: { contents: read }`，仅推送镜像 Job 单加 `packages: write` 并配 `if: github.event_name != 'pull_request'`；凭据统一走 `${{ secrets.GITHUB_TOKEN }}`（日志自动打码）；
  - **不可变标签**：`docker/metadata-action@v6` `tags:` 配 `type=sha` 生成 `sha-<短哈希>` 精准溯源回滚，`type=raw,value=latest,enable={{is_default_branch}}` 仅默认分支挂 `latest`；配合 `org.opencontainers.image.source` 元数据将包自动关联到仓库。
- **跨宿主机编码提示**：Windows 尽量在 **Git Bash** 写 Shell/YAML，避免 PowerShell 默认输出带 `BOM`（文件头隐形字节）导致 Linux 解释器报错。

## CD 自动化交付与零中断回滚（12-11，GitHub Environments + node1 Ansible + node2 K3s）

| 做什么 | 命令 / 要点 |
|---|---|
| 查看 `gh` Release 列表与最新已审批版 | `gh release list --limit 3`、`curl -sS https://api.github.com/repos/<owner>/<repo>/releases/latest` |
| 查询 K8s `all` 类别实际包含哪些资源 | `kubectl api-resources --categories=all`（`get all` **不含** `Ingress`、`PVC`/`PV`、`ConfigMap`/`Secret`、`CRD`） |
| 核查回滚历史与部署状态 | `kubectl rollout history deployment/cicd-web`、`kubectl rollout status deployment/cicd-web --timeout=40s` |
| 集群内秒级回滚（或指定版本） | `kubectl rollout undo deployment/cicd-web`（复用旧 `ReplicaSet` 并递增 `REVISION` 编号） |
| 源码级持久回滚（消配置漂移） | `git revert --no-edit HEAD`（共享主干禁 `git reset`，需保留历史并重新出新制品） |
| 提交前精简核对变更清单 | `git status -s`、`git diff`、`git log -n 2 --stat` |

- **内网 CD 架构选型**：公网 CI 连不上 `192.168.56.x`；**公开仓库严禁部署 `Self-hosted Runner`**（外部 Fork PR 可在运行器宿主机直接执行恶意代码并横向渗透内网）；`Argo CD` 占内存高不适合 `2.9Gi` 小内存虚机 → 采用**云端 `Environment`（`production` + `Required reviewers`）审批发 Release + 内网 `node1` Pull 驱动 Ansible 部署 `node2` K3s**（文档提示公开仓免费版支持 `Environment` 审批，已实测验证）。
- **RollingUpdate 防断流与超时止损**：`maxUnavailable: 0`（新 Pod 未通过 `readinessProbe` 前不删旧 Pod）+ `maxSurge: 1` + `progressDeadlineSeconds: 30`；K8s 超时只停不回滚，须由 Ansible `block/rescue` 接住 `rollout status` 非 0 退出码、先核对 `kubectl get rs` 数量 `>= 2` 再执行 `rollout undo` 并显式 `fail` 报错。
- **Ansible 非交互 `KUBECONFIG` 与变量边界**：非交互 SSH 不加载 `~/.bashrc`，必须显式写 `environment: { KUBECONFIG: /home/fqh/.kube/config }` 防 `permission denied`；Shell 用 `"$VAR"`、Ansible 用 `{{ var }}`、GitHub Actions 用 `${{ expr }}`；脚本首行写 `#!/usr/bin/env bash` 提升跨平台可移植性，清理兜底用 `trap '...' EXIT`。

## Redis 8.12 部署、持久化与运维排障（12-12，node2 Docker + node1）

| 做什么 | 命令 / 要点 |
|---|---|
| 启动离线容器与认证健康检查 | `compose.yaml` 配 `pull_policy: never`、`ports: ["127.0.0.1:6379:6379"]`、`REDISCLI_AUTH='...'` 传密免命令行明文 |
| 宿主机挂载数据目录授权 | 官方 `redis` 镜像 UID 为 `999`，须 `sudo chown -R 999:999 ~/redis-lab/data`（宿主机可能显示 `systemd-oom`） |
| 读写、过期时间与持久化检验 | `set k "v" EX 120`、`ttl k`（正数剩余/`-1` 永存/`-2` 不存在）、`bgsave`、`info persistence` |
| 查内存策略与淘汰统计指标 | `info memory` 查 `used_memory_human`/`maxmemory_human`/`maxmemory_policy`；`info stats` 查 `evicted_keys` |
| 安全遍历、慢日志与大 Key 排查 | `scan 0 count 10`（禁生产 `keys *`）、`slowlog get 5`（阈值 `slowlog-log-slower-than` 单位微秒）、`redis-cli --bigkeys` |

- **安全四道防线**：容器内 `bind 0.0.0.0`（接映射流量）+ 宿主机 `127.0.0.1:6379:6379` + `requirepass` + `enable-protected-configs no`（禁运行时 `CONFIG SET dir`/`dbfilename` 写任意文件）。
- **持久化与淘汰边界**：`RDB`（`BGSAVE` 快照恢复快、丢窗口期数据）vs `AOF`（`appendfsync everysec` 最多丢 `1s`，Redis `7/8` 为 `appendonlydir/` 多文件结构 + `aof-use-rdb-preamble yes` 混合持久化）；纯缓存淘汰用 **`allkeys-lru`**（连字符非下划线），保数据用默认 `noeviction`。
- **缓存三大故障 & Rocky 10**：穿透（查不存在数据 → 空值/布隆过滤器）、击穿（单热点过期 → 永不过期/互斥锁）、雪崩（大批量同过期或宕机 → 随机过期抖动+高可用）；Rocky 10 原生仓库用 **`Valkey`** 替代 `redis` 包。

## Python 运维实用脚本：HTTP API、JSON 与告警推送（12-13，node1）

| 做什么 | 命令 / 要点 |
|---|---|
| 命令行执行短句与内建工具 | `python3 -c "import requests; ..."`（执行短代码）、`python3 -m json.tool`（美化校验 JSON）、`python3 -m py_compile <脚本>`（静态语法检查） |
| 发起带超时的 HTTP `GET` 请求 | `with urllib.request.urlopen(url, timeout=3.0) as resp:` → `resp.status`、`resp.read().decode("utf-8", errors="replace")` |
| 序列化并发送 `POST` JSON 告警 | `body = json.dumps(payload, ensure_ascii=False).encode("utf-8")` → `urllib.request.Request(url, data=body, headers={"Content-Type": "application/json; charset=utf-8"}, method="POST")` |
| 第三方 `requests` 生产对照写法 | `resp = requests.post(url, json=payload, timeout=3)` + `resp.raise_for_status()` + `resp.json()`（需系统或 `pip` 安装，无依赖裸机仍用 `urllib.request` 兜底） |
| 后台运行实时刷盘与进程清理 | `python3 -u mock.py > mock.log 2>&1 &`（或 `print(..., flush=True)`）；`pkill -f 'mock.py'` 按完整命令行清理 |

- **异常捕获铁律与三态退出码**：`HTTPError` 是 `URLError` 的子类，**`except HTTPError` 必须排在 `except URLError` 之前**（再兜底 `TimeoutError` 与 `json.JSONDecodeError`）；巡检约定 `exit 0` 全健康、`1` 目标告警、`2` 脚本/API 自身异常（防止把超时误当成全健康）。
- **JSON 解析防崩两步**：先 `isinstance(obj, dict/list)` 校验外层结构（防 `null` 触发 `AttributeError`），再用 `dict.get("key", 默认值)` 代替 `dict["key"]`（防缺键抛 `KeyError` 崩溃）。
- **`http.server` 本地 Mock 关键点**：`send_response(码)` → `end_headers()`（必须补头与正文之间的分隔空行）→ `wfile.write(b"...")`（只写字节）；接 `POST` 先按 `int(self.headers.get("Content-Length", 0))` 读 `rfile.read(length)`。

## 私有环境 ↔ 公有云组件对照 & ELK/MQ 面试口径（12-15，架构与面试口径）

| 私有环境组件 | 阿里云 | 腾讯云 | AWS | 核心定位 / 上云排障差异 |
|---|---|---|---|---|
| 虚机 / `192.168.56.x` | `ECS` / `VPC` | `CVM` / `VPC` | `EC2` / `VPC` | 注意 `AWS ECS` 是容器服务而非虚机；无 `EIP` 内网机走 **`NAT` 网关**出网 |
| `Nginx` / `Keepalived` `VIP` | `SLB`（`ALB`/`NLB`/`CLB`） | `CLB` | `ELB`（`ALB`/`NLB`） | `ALB` 七层按域名/路径路由，`NLB` 四层高并发；阿里云 `CLB` 为传统型 |
| `MySQL` / `Redis` | `RDS` / `Tair`（Redis） | `TencentDB` / `Redis` | `RDS` / `ElastiCache` | 无宿主机 `SSH`，改参数走参数模板；新虚机连不上先查 **`RDS` IP 白名单** |
| `LVM` / `NFS` / 文件仓库 | `EBS`(`ESSD`) / `NAS` / `OSS` | `CBS` / `CFS` / `COS` | `EBS` / `EFS` / `S3` | 块存储挂单机、文件存储共享挂、对象存储 `HTTP` 存静态文件 |
| `K3s` / `GHCR` / 监控日志 | `ACK` / `ACR` / `CloudMonitor`+`SLS` | `TKE` / `TCR` / `CLS` | `EKS` / `ECR` / `CloudWatch` | 托管控制面/日志；权限用 **`RAM`/`CAM`/`IAM`**（`AK/SK` 禁入库） |

- **云上 `timed out` 排查双层门禁**：先查云控制台**安全组**入方向规则（有状态；`AWS` 另查无状态 `NACL`）→ 再查机内 `firewalld` → 若变 `refused` 用 `ss -lntp` 核实是否只监听了 `127.0.0.1`。
- **集中式日志 `ELK`/`EFK` vs `Grafana Loki`**：
  - `Filebeat`（`Go` 轻量采集）→ `[Kafka 削峰]` → `Logstash`（`JVM`/`Grok` 清洗；若直接打 `JSON` 日志可省）→ `Elasticsearch`（倒排索引全文快但极吃内存磁盘）→ `Kibana`（`KQL`）。`OpenSearch` 源自 `ES 7.10.2` 分叉，`Elastic 8.16+` 恢复 `AGPLv3` 选项。
  - `Grafana Loki`（配 `Promtail`/`Alloy`）：**仅索引元数据标签**、正文压缩存对象存储，省内存省成本且 `LogQL` 对齐 `PromQL`。
- **三大 `MQ` 选型与三大面试故障口径**：
  - `RabbitMQ`（`Erlang`/`AMQP`：低延迟灵活路由、弱堆积）vs **`Kafka`**（高吞吐强堆积；**`4.0` 已去 `ZooKeeper` 强制 `KRaft`**）vs **`RocketMQ`**（轻量 `NameServer`，**原生延时消息 + 分布式事务消息**，电商交易首选）。
  - **积压（`Lag`）**：同消费者组内一分区仅配一消费者，实例数已满分区数再扩无效（须治慢查询或建多分区中转 `Topic`）；**防丢三端**：`acks=all` + 副本 `ISR` + **业务写库成功后再手动提交 `Offset`**；**防重**：消费端业务幂等（唯一 `ID` 索引 / `Redis NX`）。
