# W12 纯技术拔高专题（三）：systemd 与 cgroup v2 资源硬隔离、局部 OOM 与限频熔断

- 日期：2026-12-21（Asia/Shanghai）
- 考点：运维排障深化 —— `cgroup v2` 统一层级与接口文件（`memory.max` / `memory.swap.max` / `cpu.max` / `cpu.stat`）、`systemd` 资源控制指令（`MemoryHigh=` / `MemoryMax=` / `MemorySwapMax=` / `CPUQuota=` / `OOMPolicy=`）、局部 `OOM` 内核日志铁证（`CONSTRAINT_MEMCG` vs `CONSTRAINT_NONE`、`SIGKILL`/`status=9/KILL`、`anon-rss`、`oom_score_adj`）、CPU 节流指标（`nr_periods` / `nr_throttled` / `throttled_usec`）及崩溃自愈限频熔断（`[Unit]` `StartLimitIntervalSec=`/`StartLimitBurst=` + `[Service]` `Restart=on-failure`/`RestartSec=` + `systemctl reset-failed`）。不是 RHCSA EX200
- 环境：Rocky Linux 10（VirtualBox），`node1`（`cgroup2` 统一层级，`nginx` `active`，`Main PID 1813`），用户 `fqh`
- 状态：完成（`cgroup v2` 与 `nginx.service` 基线核查、`oom-demo` 局部 `OOM` 实机触发与 `journalctl -k` 取证、`cpu-demo` `CPUQuota=20%` 限流与 `cpu.max`/`cpu.stat` 验证、`crash-demo` 重启限频熔断演练及全部临时单元清理均通过；课后 5 题实测 `5.0/5`）
- 来源：课堂终端记录。归档时没有重跑

## 目标

掌握用 `systemd` 与 `cgroup v2` 对服务实施内存/CPU 硬隔离及崩溃限频保护，实证整机内存充裕时的局部 OOM 内核取证链与 CPU 节流排查口径。

## 关键步骤

```bash
# —— Step 1：核查 node1 的 cgroup v2 挂载与 nginx.service 基线 ——
findmnt -no FSTYPE /sys/fs/cgroup                  # cgroup2
systemctl status nginx --no-pager
# Main PID: 1813 (nginx) | Memory: 4.9M (peak: 5.2M)
# CGroup: /system.slice/nginx.service（含 1813 master 与 1833 worker）
systemctl show -p ControlGroup,MemoryMax,MemoryCurrent,CPUQuotaPerSecUSec nginx
# ControlGroup=/system.slice/nginx.service
# MemoryCurrent=5206016 | CPUQuotaPerSecUSec=infinity | MemoryMax=infinity
cat /proc/$(pgrep -o nginx)/oom_score_adj          # 0
ls /sys/fs/cgroup/system.slice/nginx.service | grep -E '^(memory|cpu)\.'
# 含完整 memory.* 与 cpu.stat / cpu.stat.local，未生成 cpu.max（cpu 控制器按需启用）
```

```bash
# —— Step 2：systemd-run 设 MemoryMax=64M + MemorySwapMax=0 亲手触发局部 OOM 并取证 ——
sudo systemd-run --unit=oom-demo --wait -p MemoryMax=64M -p MemorySwapMax=0 /usr/bin/python3 -c 'a = b"x" * (128 * 1024 * 1024)' || true
# Finished with result: oom-kill
# Main processes terminated with: code=killed, status=9/KILL
# Service runtime: 622ms | Memory peak: 64M (swap: 0B)
free -h
# Mem: total 1.9Gi, available 826Mi | Swap: total 4.0Gi, used 0B（整机内存充裕）
systemctl status oom-demo.service --no-pager || true
# Active: failed (Result: oom-kill) | Main PID: 258242 (code=killed, signal=KILL) | Mem peak: 64M
sudo journalctl -k -n 40 --no-pager | grep -i -E 'oom|killed|constraint|memory cgroup'
# oom-kill:constraint=CONSTRAINT_MEMCG,...,oom_memcg=/system.slice/oom-demo.service,task_memcg=/system.slice/oom-demo.service,task=python3,pid=258242,uid=0
# Memory cgroup out of memory: Killed process 258242 (python3) total-vm:367888kB, anon-rss:65252kB, file-rss:5660kB, shmem-rss:0kB, UID:0 pgtables:216kB oom_score_adj:0
sudo systemctl reset-failed oom-demo.service
```

```bash
# —— Step 3：systemd-run 设 CPUQuota=20% 限流死循环，见证 cpu.max 与节流计数 ——
sudo systemd-run --unit=cpu-demo -p CPUQuota=20% /usr/bin/python3 -c 'while True: pass'
sleep 3
CPU_PID=$(systemctl show -p MainPID --value cpu-demo.service)
ps -p "$CPU_PID" -o pid,%cpu,etimes,comm
# 267522 20.0 74 python3（空转 74s，平均 CPU 精准锁在 20.0%）
cat /sys/fs/cgroup/system.slice/cpu-demo.service/cpu.max
# 20000 100000（每 100ms 周期配额 20ms）
cat /sys/fs/cgroup/system.slice/cpu-demo.service/cpu.stat
# usage_usec 32572357 | nr_periods 1628 | nr_throttled 1627 | throttled_usec 119884276
sudo systemctl stop cpu-demo.service
systemctl is-active cpu-demo.service || true       # inactive
```

```bash
# —— Step 4：实测 Restart=on-failure + StartLimitBurst=3 崩溃限频熔断并清理 ——
sudo systemd-run --unit=crash-demo \
  -p StartLimitIntervalSec=30 \
  -p StartLimitBurst=3 \
  -p Restart=on-failure \
  -p RestartSec=1 \
  /usr/bin/false
sleep 5
systemctl status crash-demo.service --no-pager || true
# Active: failed (Result: exit-code) | Main PID: 275372 (code=exited, status=1/FAILURE)
# 日志：Scheduled restart job, restart counter is at 3.
# 日志：Start request repeated too quickly. / Failed with result 'exit-code'.
sudo systemctl reset-failed crash-demo.service
systemctl is-active crash-demo.service || true     # inactive
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `cgroup v2` 与 `nginx` 基线 | `findmnt -no FSTYPE /sys/fs/cgroup`、`systemctl show`、`oom_score_adj`、`ls /sys/fs/cgroup/...` | `cgroup2`；`nginx` 默认配额 `infinity`、`oom_score_adj=0`、未生成 `cpu.max` | ✅ |
| 局部 `OOM` 触发与内核取证 | `systemd-run -p MemoryMax=64M -p MemorySwapMax=0`、`free -h`、`journalctl -k` | `status=9/KILL`、`Memory peak: 64M (swap: 0B)`、整机 `available 826Mi`、内核见 `CONSTRAINT_MEMCG` 与 `anon-rss:65252kB` | ✅ |
| `CPUQuota=20%` 硬限流实证 | `ps -p ... -o %cpu`、`cat cpu.max`、`cat cpu.stat`、`systemctl stop` | `%CPU=20.0`、`cpu.max` 为 `20000 100000`、`nr_throttled 1627/1628`，停服后 `inactive` | ✅ |
| 崩溃限频熔断与清零 | `systemd-run -p StartLimitBurst=3 -p Restart=on-failure /usr/bin/false`、`reset-failed` | 重启 3 次后报 `Start request repeated too quickly.` 停止循环，清零后 `inactive` | ✅ |
| 整机重启后仍生效 | — | 只读诊断与临时隔离实验，`oom-demo` / `cpu-demo` / `crash-demo` 均已停止清理 | 未验证（只读诊断与临时隔离实验，临时单元均已停止清理） |

## 踩坑

- **`nginx.service` 控制组目录默认未见 `cpu.max`** → `cgroup v2` 的 `cpu` 控制器按需启用，未配 `CPUQuota=` 等限制时内核不下发 `cpu.max` → Step 3 实证配 `CPUQuota=20%` 后目录立即生成 `cpu.max`（`20000 100000`）。
- **自动重启触发限频熔断后 `systemctl status` 的 `Result` 仍显示 `exit-code` 而非 `start-limit-hit`** → Rocky 10 新版 `systemd` 在自动重启熔断时，日志明确打印 `Start request repeated too quickly.`，但 `Result` 保留触发崩溃的原始根因（本例 `/usr/bin/false` 的 `exit-code`），窗口期内再手动 `systemctl start` 才会因限频拦截 → 排障须结合日志确认熔断，并用 `sudo systemctl reset-failed <服务>` 清零计数器。
- **持久化 `.service` 单元文件中 `StartLimitIntervalSec=` 与 `StartLimitBurst=` 易误写进 `[Service]` 段** → 二者属于 **`[Unit]`** 段配置（仅 `systemd-run -p` 临时演练可直接传入） → 写正式 unit 文件或 `systemctl edit` 时须分清 `[Unit]`（启动限频）与 `[Service]`（`Restart=` / `RestartSec=` / 资源配额）。

## 卡点 / 没想明白的

- 课堂主动提问并厘清：`nr_periods` 中的 `nr` 为 Linux 内核惯用缩写 `number of`（……的数量/次数）；接口 `P99` 为第 99 百分位延迟（99% 请求快于该值，比平均值更能暴露 CPU 节流导致的长尾卡顿）。
- 课后 5 题实测 `5.0/5` 满分。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 `systemd` 单元配置中，用来设置进程组内存**硬上限**（超限且回收无果即触发内核局部 OOM 杀进程）的指令名是什么？
<details><summary>批改要点</summary>

**`MemoryMax`**（或 `MemoryMax=`，对应 `cgroup v2` 的 `memory.max`；软上限节流阀为 `MemoryHigh=`）。1 分（已作答：精准写出 `MemoryMax`）。
</details>

2. （解释原因）线上服务被内核 `OOM killer` 杀掉时（日志见 `code=killed, status=9/KILL`），为什么应用自身的日志文件里通常完全看不到任何报错或优雅退出记录？
<details><summary>批改要点</summary>

内核 `OOM killer` 直接发送 **`SIGKILL`（9 号信号）** 强制终止进程，该信号无法被应用捕获或拦截，进程来不及刷盘写日志或执行优雅退出就立刻毙命（放到 Docker/K8s 中对应退出码 `137 = 128 + 9`）。1 分（已作答：准确完整；口述可顺带补一句容器退出码 `137`）。
</details>

3. （应用新场景）Step 3 我们用 `CPUQuota=20%` 把死循环限在 0.2 核；如果要给一个多核计算服务配置最多使用 **2 整核**的硬上限，`CPUQuota=` 应该写成多少？
<details><summary>批改要点</summary>

**`200%`**（`CPUQuota=` 按单核 `100%` 计，`200%` 对应 2 整核）。1 分（已作答：准确写出 `200%`）。
</details>

4. （排障）服务器 `free -h` 显示 `available` 还有 4GB 空闲，但某服务仍被 OOM 杀掉了。你查 `journalctl -k` 内核日志时，看到哪个约束标记（英文常量名）就能铁证它是“cgroup 局部超限”而非“整机物理内存耗尽”？
<details><summary>批改要点</summary>

**`CONSTRAINT_MEMCG`**（区别于整机内存耗尽的 `CONSTRAINT_NONE`，同行的 `oom_memcg=` 直接指明撞墙控制组路径）。1 分（已作答：拼写完全正确）。
</details>

5. （反事实）在 Step 2 实验中，如果我们只配了 `MemoryMax=64M` 而**没有**配 `MemorySwapMax=0`（且宿主机有 4GB 空闲 Swap），当 Python 申请 128MB 内存超过 64M 上限时，为什么不一定立刻触发 OOM，反而可能带来什么副作用？
<details><summary>批改要点</summary>

不设 `MemorySwapMax=0` 时，超出 `64M` 物理内存的部分会被内核换出到磁盘上的 4GB Swap 空间，因而未必立刻触发 OOM；副作用是频繁换页（Swap）会严重拖慢磁盘 I/O，导致服务响应极慢、卡顿。1 分（已作答：核心逻辑准确；口述可顺带点出“拖慢磁盘 I/O”）。
</details>

作答结果：5.0/5。核心机制、内核日志常量与 Swap 副作用均扎实掌握。

## 复习记录

起算日是 12-21。

- [x] D+1（12-22，2/2（合并复习，六题合计 6.0/6，不是本篇单独 6 题）；精准答出 `StartLimitIntervalSec=`/`StartLimitBurst=` 写在 `[Unit]` 段，并准确区分 `MemoryHigh=` 软限与 `MemoryMax=` 硬限触发 `OOM killer`；口述可补 `MemoryMax=` 回收无果后才强杀）
- [x] D+3（12-24，3.5/5；答对 `anon-rss` 物理内存口径、`cpu.max`（`20000 100000`）微秒周期配额原理与 `systemctl reset-failed` 清零命令；扣分点：Q1 将 `CONSTRAINT_MEMCG` 拼写为 `CONSTRIENTS_MemCG`（扣 0.5 分）、Q4 遗忘 `nr_` 前缀且与 `nr_periods` 混淆未答出限流周期字段 `nr_throttled`（扣 1 分），两项滚入 `D+7（12-28）` 重点复测）
- [x] D+7（12-28，免扣分结案（合并复习原 Q4/Q5 强考 `CONSTRAINT_MEMCG` 精确拼写与 `cpu.stat` 字段 `nr_throttled` 闭卷默写，属低面试 ROI 死记硬背、AI 出题违规撤题；Q4 已答出 `MEMCG` 约束方向，局部 `OOM` 与 CPU 限流排查机制于 `D+1`/`D+3` 已验收通过））
