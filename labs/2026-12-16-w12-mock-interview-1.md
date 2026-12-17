# W12 综合模拟面试 ①：Linux 排障、Nginx/MySQL、监控告警与真实项目深挖

- 日期：2026-12-16（Asia/Shanghai）
- 考点：成都 8000+ Linux 运维岗技术一面综合模拟 —— 磁盘/`inode` 与已删未释放排障、Nginx `502` 与 `proxy_set_header` 不继承、MySQL 8.4 主从故障分流与 `binlog` 误删恢复、Prometheus `up`/`mysql_up` 双层盲区与 Alertmanager 抑制规则，以及真实园区网二层环路治理案例与现代运维防呆思路迁移
- 环境：无实机实验（纯对话口述模拟面试 + 现场追问 + 复盘打分；未变更 `node1`/`node2` 运行态）
- 状态：完成（5 题主问 + 5 轮现场追问全部完成，总分 **40.0/50**，折合 **80/100**）
- 来源：课堂模拟面试对话记录。无实机命令重跑

## 目标

以真实中初级 Linux 运维岗（8000+ 档位）一面标准检验前 11 周知识点的临场口述能力，暴露长期未复习旧课的命令毛边与回答表达结构问题，沉淀可直接用于真实面试的高分口径。

## 关键步骤

```bash
# 无实机命令操作（本节采用“先 2 分钟热身唤醒旧课 → 模拟面试口述 → 1 句现场追问 → 点评打分”节奏）
```

## 验证

| 题号 | 考察模块 | 得分 | 核心亮点 | 暴露的缺口 / 改进点 |
|---|---|---|---|---|
| 第 1 题 | Linux 磁盘 `inode` 满 & 已删未释放（W5 40 天旧课裸考） | `6.5/10` | 底层机制判断全对（`inode`、`df -i`、Bash 展开超限、`find ... -delete`、进程占用句柄） | `lsof +L1` 误作 `+L0` 且误述 `<= 1`（实际 `< 1` 即 `0`）；忘 `du --inodes -x --max-depth=1`；误将 `: > /proc/<PID>/fd/<N>` 截断清零说成“改文件描述符指向” |
| 第 2 题 | Nginx `502` 排障 & `proxy_set_header` 追问（热身后） | `9.0/10` | 顺着 `error.log` 三分流流畅准确，主动区分 `504` 超时，准确命中 `location` 写一条头导致 `server` 三条头失效 | 口述将“下层覆盖上层”打磨为**“下层写任意一条即整体不继承上层”**；补记本机 `.sock` 权限检查 |
| 第 3 题 | MySQL 8.4 主从中断分流 & `DROP TABLE` 恢复追问（热身后） | `8.5/10` | `SHOW REPLICA STATUS\G` 与 `IO`/`SQL` 双线程分流精准；答清复制 ≠ 备份与先停写止损 | 误删恢复漏说第一步**“先恢复最近全量备份（至临时库）”**再重放 `binlog`；补 `Last_IO_Error`/`Last_SQL_Error` 与“重做从库”表述 |
| 第 4 题 | Prometheus `up`/`mysql_up` 盲区 & Alertmanager 抑制追问 | `7.5/10` | 追问 `inhibit_rules` + `equal: ['instance']` 满分（举出 `node1` 误压 `node2` 案例） | 主问题未“先直答会漏报什么”，第一问因果绕反（漏说只配 `up == 0` 会漏报 `mysqld` 挂而 `exporter` 活）；笔误将 `mysql_up == 1` 写作 `mysqld_exporter = 1` |
| 第 5 题 | 简历真实二层环路治理 & 现代运维防呆迁移追问 | `8.5/10` | 主案例真实感极强（汇聚机房看灯、逐级拔口止血、端口房间映射表、机制防呆、影响面降 99%） | 迁移追问过短（仅一句“三大探针解决容器监控”），混淆“健康探针自动摘流/自愈”与“指标监控”，须落到具体防呆机制（`readinessProbe`+`maxUnavailable: 0`、`Retain`、`super_read_only`、`CI` 门禁与自动回滚） |
| **合计** | **5 大核心模块综合评估** | **`40.0/50`** | **热身后表达稳、真实排障底子扎实、能举具体案例** | **① 旧课需考前口袋卡快速唤醒；② 回答“会漏什么/什么后果”必须第一句先甩结论；③ 真实网工经验向 Linux/K8s/`CI/CD` 迁移的话术需提前定稿** |

## 踩坑

- **40 天未复盘旧课直接高压裸考体感极差** → 第 1 题直接突袭 11-06 的磁盘排障旧课，核心原理明明懂，但因 3 个短命令起毛边导致临场卡壳沮丧 → 教务当场调档为**「2 分钟旧课口袋卡热身唤醒 → 单题轻量口述 + 1 句追问」**，后续第 2–5 题表现立刻回升至 `8.5–9.0/10`。

## 卡点 / 没想明白的

1. **三个必补精准短命令（W5 磁盘）**：
   - 查已删未释放：`lsof +L1`（`+L<n>` 为硬链接数 `NLINK < n`，即 `0`）；
   - 查目录 `inode` 占比：`du --inodes -x --max-depth=1 / | sort -n`；
   - 原地截断释放句柄：`: > /proc/<PID>/fd/<N>`（底层截断文件至 0 字节而非改指向）；Nginx 日志更优用 `nginx -s reopen`；未删前清空活日志用 `: > 文件` 或 `truncate -s 0 文件`。
2. **表达习惯铁律（第 4 题暴露）**：面试官问“会漏报什么 / 会造成什么后果”，**第一句必须直接甩结论**（如“只配 `up == 0` 会漏报 MySQL 真宕机但采集器存活；只配 `mysql_up == 0` 会漏报采集器宕机导致监控失明”），再补底层机制。
3. **跨背景加分桥接话术（第 5 题追问定稿）**：
   - 将园区网“不靠宣导靠技术机制防呆 + 限爆半径”迁移到现代运维：
     - 容器与发布侧：`K3s` `readinessProbe` + `maxUnavailable: 0` 把坏版本挡在流量外、`livenessProbe` 假死自愈、`resources.limits` 防单容器打爆宿主机、`StorageClass` `Retain` 防误删 `PVC` 丢盘；`CI/CD` 配 `shellcheck` + 冒烟测试 Fail Fast 门禁、生产审批与 `rollout status` 超时自动 `rollout undo` 回滚；
     - 数据库侧：MySQL 从库开 `read_only` / `super_read_only` 防止管理员连错终端误写从库。

## 面试题（本场 5 题实录与高分定稿）

1. （Linux 排障）`df -h` 仅 60% 却报 `No space left on device`，以及 `rm -f` 删 20GB 日志后 `df -h` 仍 100%，如何定位与稳妥处理？
<details><summary>高分口述要点</summary>

- 情况一：`inode` 耗尽 → `df -i` 确认 → `du --inodes -x --max-depth=1` 逐层定位 → `find <目录> -type f -delete`（避开 `rm -f *` 触发 `Argument list too long`）→ 追查定时清理根因。
- 情况二：进程仍持有已删文件句柄 → `lsof +L1` 找 `NLINK=0` 的 `PID`/`FD` → Nginx 优先 `nginx -s reopen`；无法重启时 `: > /proc/<PID>/fd/<N>` 截断清零释放空间 → 平时清空活日志用 `: > 文件` / `truncate -s 0` 并核查 `logrotate`。
</details>

2. （Nginx 排障）反代大面积报 `502 Bad Gateway` 怎么查？在 `location` 块补写一条 `proxy_set_header X-Test 1;` 会导致什么后果？
<details><summary>高分口述要点</summary>

- 先看 `/var/log/nginx/error.log` 分流：`Connection refused` 查后端进程与 `ss -lntp`；`Permission denied` 查 `SELinux` 并 `setsebool -P httpd_can_network_connect 1`（本机 `.sock` 另查属主权限）；`timed out` 多表现为 `504`，查网络/防火墙或后端慢。
- 追问：下层写任意一条 `proxy_set_header` 后，**上层所有 `proxy_set_header` 整体不再继承**，导致 `Host`/`X-Real-IP`/`X-Forwarded-For` 全失效、后端看不到真实客户端 IP。
</details>

3. （MySQL 排障）MySQL 8.4 主从中断怎么分流排查？有主从后还需全量备份吗，误删表如何恢复？
<details><summary>高分口述要点</summary>

- `SHOW REPLICA STATUS\G` 看 `Replica_IO_Running`、`Replica_SQL_Running` 及 `Last_*_Error`：`IO=No` 查连主库段（网络、防火墙、账号密码、`server_id`）；`SQL=No` 查从库回放冲突（`GTID` 下确认允许差异后注入空事务跳过，或重做从库）。
- 追问：复制 ≠ 备份（`DROP TABLE` 会同步到从库）；恢复须先停写止损保护 `binlog` → **先恢复最近全量备份至临时库** → 用 `mysqlbinlog` 定位误删 `# at` 起点，重放全量位点至误删起点之前再导回线上。
</details>

4. （Prometheus & Alertmanager）监控 MySQL 时只配 `up{job="mysql"} == 0` 或只配 `mysql_up == 0` 分别会漏报什么？整机宕机防告警风暴用静默还是抑制，漏写 `equal: ['instance']` 会怎样？
<details><summary>高分口述要点</summary>

- 先给结论：只配 `up == 0` 会漏报 **MySQL 挂了但 `mysqld_exporter` 活着**（`up` 仍为 `1`）；只配 `mysql_up == 0` 会漏报 **`mysqld_exporter` 挂了导致监控失明**（无样本、`== 0` 不成立）。
- 追问：用抑制规则 `inhibit_rules`；漏写 `equal: ['instance']` 会导致跨机误抑制（如 `node1` 宕机压掉 `node2` 的 `mysql` 告警）。
</details>

5. （真实项目深挖）讲一个影响面最大的线上故障治理案例，并说明如何把“防呆 + 限爆半径”思路迁移到 Linux/容器/`CI/CD` 运维？
<details><summary>高分口述要点</summary>

- 真实案例：同 `VLAN` 整栋楼（约 1000 终端）断网 → 汇聚机房观察端口灯频闪疑二层环路 → 逐级拔上联口收敛定位（约 2 小时）→ `down` 口止血恢复全楼 → 查端口房间映射表锁定用户短接 `AP` 双口 → 接入交换机配环路检测自动 `shutdown` + 边缘端口/`MSTP` → 影响面收窄至单房间（降 99%）、处置提速至秒级自动阻断。
- 迁移现代运维：明确区分健康探针（自愈/摘流）与指标监控，举 `K3s` `readinessProbe` + `maxUnavailable: 0` + `Retain`、`CI/CD` 门禁审批与自动 `rollout undo` 回滚、MySQL 从库 `super_read_only` 等防呆实例。
</details>

## 复习记录

起算日是 12-16（模拟面试复盘类笔记，薄弱项将直接滚入后续 W12 模拟面试复测）。

- [x] 复测项 1（12-17 模拟面试 ② 开场抽查通过）：精准答出 `lsof +L1`（筛硬链接计数为 0 的已打开文件）、`du --inodes` 与 `: > /proc/<PID>/fd/<N>` 原地截断数据块清零
- [x] 复测项 2（12-17 模拟面试 ② 开场抽查通过）：第 4 题做到首句直甩双层漏报结论且讲清采集器宕机无样本导致 `== 0` 不成立；第 5 题已区分就绪探针（摘流）与存活探针（重启假死容器），口述可顺带补 `CI/CD` 门禁回滚与 MySQL `super_read_only` 拓宽维度
