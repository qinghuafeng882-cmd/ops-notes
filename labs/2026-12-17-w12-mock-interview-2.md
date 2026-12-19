# W12 综合模拟面试 ②：Linux 性能/OOM、Docker、K8s、Redis 与 CI/CD 云上架构

- 日期：2026-12-17（Asia/Shanghai）
- 考点：Linux 运维岗技术一面综合模拟（覆盖模拟面试 ① 未考的另一半高频模块）—— Linux 高负载低 CPU / `available` / `OOM` 与 `cgroup` 限额、Docker `Bind Mount` vs `Named Volume` / `DNAT` 绕过 `firewalld` / `Compose` `--build` 与 `down -v`、K8s `Pending` vs `CrashLoopBackOff` / `livenessProbe` 与 `pause` 沙箱 / `ConfigMap` 热更新三方式、Redis `keys *` 阻塞 / `RDB`+`AOF` 混合持久化 / `allkeys-lru` 与缓存击穿雪崩、`CI/CD` 零中断滚动与双层回滚（`rollout undo` + `git revert`）及云上安全组 / `Loki` / `RocketMQ` 选型
- 环境：无实机实验（纯对话口述模拟面试 + 现场追问 + 复盘打分；未变更 `node1`/`node2` 运行态）
- 状态：完成（开场验收模拟面试 ① 全部 2 项遗留复测 + 本场 5 题主问与 5 轮现场追问全部完成，总分 **46.5/50**，折合 **93/100**）
- 来源：课堂模拟面试对话记录。无实机命令重跑

## 目标

检验 Linux 性能、容器编排、缓存数据库、自动化发布与云上架构五大高频模块的临场口述深度与结构稳定性，同时消账首场模拟面试遗留薄弱项，收敛最后几处细节毛边。

## 关键步骤

```bash
# 无实机命令操作（本节先完成 2026-12-10 D+7 复习 2.5/3 与模拟面试 ① 2 项开场复测，随后按“2 分钟口袋卡热身 → 单题口述 → 1 句现场追问 → 点评打分”推进全 5 题）
```

## 验证

| 题号 | 考察模块 | 得分 | 核心亮点 | 暴露的缺口 / 改进点 |
|---|---|---|---|---|
| 开场复测 | 模拟面试 ① 遗留 2 项 | 通过 | `lsof +L1`、`du --inodes`、`: > /proc/<PID>/fd/<N>` 全对；第 4 题先甩双层漏报结论与无样本机制极稳；第 5 题清晰区分就绪/存活探针 | 防呆迁移口述可顺口拓展到 `CI/CD` 门禁自动回滚与 MySQL `super_read_only` |
| 第 1 题 | Linux 负载/内存/`OOM` 与 `cgroup`（W5 旧课热身后） | `8.5/10` | 负载=`R+D` 首句直指 I/O、`available` 反驳 `free`；追问 `OOM killer` + `journalctl -k` + `cgroup` 限额满分 | `vmstat 1` 字段对位偏差：查 I/O 阻塞看 `b` 列而非 `si/so`，`si/so` 应联动第二问判断内存换页（并提首行为开机均值）；查 `D` 进程后补 `iostat -x 1` / `NFS` 与服务日志闭环 |
| 第 2 题 | Docker 卷/端口 & Compose `--build` / `down -v`（W8） | `9.5/10` | `Bind Mount` 遮蔽空目录报 `403` vs `Named Volume` 自动初始化返 `200`、`-p 127.0.0.1:8080:80`、`--build` 与 `down -v` 边界全对 | 区分 Docker `-p`（写底层 `nftables`/`iptables` `DNAT` + 放行规则绕过 `firewalld` `INPUT`，用户态仍有 `docker-proxy`）与 K8s `NodePort`（`kube-proxy` 纯内核 `DNAT` 无用户态 socket） |
| 第 3 题 | K8s Pod 排障、存活探针与 `ConfigMap` 热更新（W10） | `8.5/10` | `CrashLoopBackOff`、`describe`/`logs --previous`、`livenessProbe` `RESTARTS +1` 且 `pause` 保住 Pod 名与 IP；追问直接答出 `..data` 符号链接原子热更新 | `Pending`（卡调度：节点资源/污点/`PVC` 未绑定）与 `ErrImagePull`/`ImagePullBackOff`（已调度、拉镜像失败）混格，需用 4 阶段生命周期口诀焊牢 |
| 第 4 题 | Redis 排障、持久化、淘汰策略与缓存故障（W11） | `10.0/10` | 全链路零失误：拦 `keys *`、`slowlog get`/`scan`/`--bigkeys`、`RDB`/`AOF`/混合持久化、`allkeys-lru` vs `noeviction`、击穿 vs 雪崩 | 可选润色：说 `AOF` 最多丢 1 秒附前提 `appendfsync everysec`；说雪崩顺带补 Redis 宕机靠高可用兜底 |
| 第 5 题 | `CI/CD` 零中断自动回滚 & 云上/`Loki`/`MQ`（W11） | `10.0/10` | CI 门禁 + `maxUnavailable: 0`/`maxSurge: 1`/`readinessProbe` + Ansible `block`/`rescue` 调 `rollout undo` + `git revert`；追问安全组→`firewalld`、`Loki` 只索引标签、`RocketMQ` 延时/分布式事务消息全对 | 可选润色：点明 K8s `progressDeadlineSeconds` 超时只停不自动回滚（故由外层编排接管）及 `git reset` 会改写共享主干提交史 |
| **合计** | **5 大核心模块综合评估** | **`46.5/50`** | **较首场（40.0/50）跃升 6.5 分；Redis 与 CI/CD/云上双满分；口述结构稳健、结论前置习惯已成型** | **收敛最后 3 处微观细节：`vmstat` `b` vs `si/so`、Docker `DNAT` vs `kube-proxy`、`Pending` vs `ImagePullBackOff`** |

## 踩坑

- **旧课“口袋卡 2 分钟热身”策略持续验证有效**：相比首场第 1 题裸考 40 天旧课卡壳，本场同样覆盖 42 天前的 W5 性能排障（11-05）与半月前的 W8 Docker，经口袋卡唤醒工具词典后稳定拿下 `8.5–9.5/10`，且后两题连续斩获双满分。

## 卡点 / 没想明白的

1. **`vmstat 1` 字段精确分工**：
   - 看 CPU 排队：`r`；
   - 看 **I/O 阻塞（`D` 状态）**：**`b`**（配合 `iostat -x 1` / `mount | grep nfs`）；
   - 看 **内存真吃紧换页**：**`si` / `so`** 持续非 0（配合 `free -h` `available`）；
   - 切记第 1 行是开机以来均值，必须看第 2 行起。
2. **Docker `-p` 与 K8s `NodePort` 的网络细节边界**：
   - Docker `-p 8080:80` 绕过 `firewalld` 的根因是直接向内核 `nftables`/`iptables` 注入 `DNAT` 与放行规则（绕开 `firewalld` `INPUT` 白名单），宿主机用户态默认仍有 `docker-proxy`；
   - 不在用户态 `bind` 端口（`ss -lntup` 看不到监听套接字）、纯靠内核 `PREROUTING` `DNAT` 转发的是 `K8s` `kube-proxy` 的 **`NodePort`**。
3. **K8s Pod 故障四阶段生命周期口诀**：
   - 调度不了（资源/污点/`PVC`）→ **`Pending`**；
   - 已调度但拉镜像失败 → **`ErrImagePull` / `ImagePullBackOff`**；
   - 缺 `ConfigMap`/`Secret` 建容器失败 → **`CreateContainerConfigError`**；
   - 启动即崩退避 → **`CrashLoopBackOff`**。

## 面试题（本场 5 题实录与高分定稿）

1. （Linux 性能排障）4 核服务器负载飙到 12 但 CPU 几乎空闲、`free` 只剩 120MB，怎么排查与判断？服务每隔几天无应用日志自重启且整机内存充足，怀疑什么？
<details><summary>高分口述要点</summary>

- 负载 = `R + D`，低 CPU 高负载优先怀疑 I/O 阻塞：`vmstat 1`（看第 2 行起）查 **`b`** 列与 `wa` → `ps` 筛 `D` 状态进程 → `iostat -x 1` 查磁盘延迟/利用率（或 `mount | grep nfs` 查挂死共享盘）→ 看对应进程日志。
- 不看 `free` 看 **`available`**（`buff/cache` 可回收），同时看 `vmstat 1` **`si`/`so`** 是否持续非 0。
- 追问：怀疑被 **`OOM killer`** 杀掉，用 `journalctl -k | grep -i -E 'oom|killed'` 核实；整机内存充足仍可能因 **`cgroup` 内存限额**（systemd `MemoryMax` 或容器 `resources.limits`）触发局部 OOM（`CONSTRAINT_MEMCG`）。
</details>

2. （Docker & Compose）挂宿主机空目录进 Nginx 报 `403` 且 `firewalld` 未放行却可外部访问，原因与改法？Compose 改代码未加 `--build` 与误敲 `down -v` 的后果？
<details><summary>高分口述要点</summary>

- `Bind Mount` 直接遮蔽容器原目录导致无 `index.html` 报 `403`；空 `Named Volume` 首次挂载会自动复制镜像原目录内容初始化，正常返回 `200`。
- Docker `-p 8080:80` 直接在内核 `nftables`/`iptables` 写入 `DNAT` 与放行规则绕过 `firewalld` `INPUT` 白名单；仅允许本机访问应写 `-p 127.0.0.1:8080:80`。
- 追问：`compose up -d` 本地已有同名镜像时默认复用旧镜像，改源码/Dockerfile 后须加 `--build`；`down -v` 会删掉项目**命名卷**，但**不会删** `Bind Mount` 宿主机目录。
</details>

3. （K8s / K3s）`Pending` 与 `CrashLoopBackOff` 怎么分流查证据？`livenessProbe` 失败重建后 `RESTARTS`/Pod 名/IP 怎么变？`ConfigMap` 三种注入哪种能热更新？
<details><summary>高分口述要点</summary>

- `Pending` 查调度瓶颈（资源/污点/`PVC`），`CrashLoopBackOff` 查启动命令/应用报错/OOM；用 `kubectl describe pod <名>` 看底部 `Events`、`kubectl logs <名> --previous` 抓崩溃前日志。
- `livenessProbe` 失败由 `kubelet` 原地杀容器重建：`RESTARTS +1`，Pod 名与 Pod IP **不变**（底层 `pause` 沙箱维持网络命名空间）。
- 追问：仅 `volumes` + `volumeMounts` 整目录挂载可通过 **`..data` 符号链接原子切换**实现热更新；`env`/`envFrom` 与 `subPath` 挂载单文件均不热更新。
</details>

4. （Redis）晚高峰抖动能敲 `keys *` 吗，正确查慢命令/遍历/大 Key 的命令？`RDB` 与 `AOF` 优缺点及生产组合？纯缓存淘汰策略与击穿/雪崩区别？
<details><summary>高分口述要点</summary>

- 严禁生产 `keys *`（阻塞单线程）；安全遍历用 `scan`，慢命令用 `slowlog get`，大 Key 用 `redis-cli --bigkeys`。
- `RDB` 体积小恢复快但丢窗口期数据；`AOF`（默认 `appendfsync everysec`）最多丢 1 秒但体积大恢复慢；生产开**混合持久化**（`aof-use-rdb-preamble yes`），先载 RDB 再重放增量 AOF。
- 追问：纯缓存改 **`allkeys-lru`**（默认 `noeviction` 满后拒写保旧数据）；**击穿**是单热点 Key 过期打穿 DB（永不过期/互斥锁），**雪崩**是大量 Key 同时过期或 Redis 宕机（随机过期抖动 + 高可用）。
</details>

5. （CI/CD & 云上架构）如何保证 K3s 滚动更新零中断与超时自动回滚？`rollout undo` 后为何还要 `git revert`？云上 `timed out`、`Loki` vs `ELK`、`Kafka` vs `RocketMQ` 怎么答？
<details><summary>高分口述要点</summary>

- CI 门禁前置拦代码问题；发布期靠 `maxUnavailable: 0` + `maxSurge: 1` + `readinessProbe` 保零中断；K8s `progressDeadlineSeconds` 超时只停不自动回滚，靠 Ansible `block`/`rescue` 接住 `rollout status` 失败自动执行 `kubectl rollout undo`。
- `rollout undo` 仅集群内秒级止血，不改源码下次流水线会复发故障（配置漂移）；源码侧须用 **`git revert`**（保留共享主干历史，禁 `git reset` 改写历史丢审计）。
- 追问：云主机 `timed out` 先查云控制台**安全组**、再查机内 `firewalld`；`Loki` 省内存因**仅索引标签**而 `ELK` 全文倒排索引；电商订单优先 **`RocketMQ`**，看重原生**延时消息**与**分布式事务消息**。
</details>

## 复习记录

起算日是 12-17（模拟面试复盘类笔记，薄弱项将直接滚入后续 W12 抽查复测）。

- [x] 复测项 1（12-18 模拟面试 ③ 开场抽查通过）：精准答出 `vmstat 1` 看 I/O 用 `b` 列、换页用 `si/so`，及 Docker `-p` 写底层 `nftables`/`iptables` `DNAT` 绕过 `firewalld`（用户态有 `docker-proxy`）vs K8s `NodePort` 纯内核态转发无用户态监听
- [x] 复测项 2（12-18 模拟面试 ③ 课末抽查基本攻克）：`Pending` 与 `CrashLoopBackOff` 全对，已当场纠偏词序 `ErrImagePull`/`ImagePullBackOff`（非 `PullImage`）与缩写 `CreateContainerConfigError`（非 `Configuration`），按性价比门禁不再死背超长状态名
