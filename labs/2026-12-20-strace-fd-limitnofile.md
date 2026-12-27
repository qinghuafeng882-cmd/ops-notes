# W12 纯技术拔高专题（二）：Linux strace 系统调用追踪与文件描述符上限（EMFILE / LimitNOFILE）

- 日期：2026-12-20（Asia/Shanghai）
- 考点：运维排障深化 —— `strace` 两种模式（拉起命令 / `-p` 附着）与高频参数（`-e trace=` / `-T` / `-c` / `-s` / `-f` / `-o`）、常见内核错误码（`ENOENT` / `EINPROGRESS` / `ECONNREFUSED` / `EMFILE`）、文件描述符（`FD`）三层上限（`file-max` / `Hard` / `Soft`）、`ulimit`（`PAM` `limits.conf`）vs `systemd` `LimitNOFILE=` 生效边界、`/proc/<PID>/limits` 与 `/proc/<PID>/fd` vs `lsof -p` 统计偏差。不是 RHCSA EX200
- 环境：Rocky Linux 10（VirtualBox），`node1`（`node1` 原未预装 `strace`，由 `fqh` 通过 `dnf` 安装 `strace-6.12-3.el10.x86_64`；`nginx` `active`，`PID 1748`），用户 `fqh`
- 状态：完成（环境与上限基线核查、`strace` 安装与文件/网络失败透视、`strace -p` 附着阻塞进程与 `-c` 汇总、子 Shell 压低 `ulimit -Sn 32` 复现 `EMFILE`、`systemd-run` 临时服务实证 `LimitNOFILE=4096:65536` 并清理、`nginx` `/proc/<PID>/fd` 与 `lsof -p` 对比全部通过；课后 5 题实测 `5.0/5`）
- 来源：课堂终端记录。归档时没有重跑

## 目标

掌握用 `strace` 诊断无日志报错与假死阻塞进程的方法，理清 `ulimit`（`PAM` `limits.conf`）与 `systemd` `LimitNOFILE=` 的生效边界，并实证文件描述符耗尽（`EMFILE`）及真实句柄统计口径。

## 关键步骤

```bash
# —— Step 1：核查 strace 安装状态、当前 Shell 上限、系统 file-max 与 nginx 上限 ——
command -v strace || echo "strace-not-installed"   # strace-not-installed
ulimit -Sn                                         # 1024
ulimit -Hn                                         # 524288
cat /proc/sys/fs/file-max                          # 9223372036854775807
systemctl is-active nginx                          # active
sudo grep -E 'Limit|Max open files' /proc/$(pgrep -o nginx)/limits
# Limit                     Soft Limit           Hard Limit           Units
# Max open files            1024                 524288               files
```

```bash
# —— Step 2A：安装 strace 6.12 并透视文件缺失与非阻塞端口拒连 ——
sudo dnf install -y strace                         # Installing: strace-6.12-3.el10.x86_64
strace -V                                          # strace -- version 6.12

strace -e trace=openat -s 128 cat /tmp/no-such-file
# openat(AT_FDCWD, "/tmp/no-such-file", O_RDONLY) = -1 ENOENT (No such file or directory)
# cat: /tmp/no-such-file...（与 strace 输出同打 stderr 交错）
# +++ exited with 1 +++

strace -e trace=network -T curl -s -m 2 http://127.0.0.1:19999 || true
# socket(AF_INET, SOCK_STREAM|SOCK_NONBLOCK, IPPROTO_TCP) = 4 <0.001553>
# connect(4, {sa_family=AF_INET, sin_port=htons(19999), sin_addr=inet_addr("127.0.0.1")}, 16) = -1 EINPROGRESS (Operation now in progress) <0.000206>
# getsockopt(4, SOL_SOCKET, SO_ERROR, [ECONNREFUSED], [4]) = 0 <0.000014>
# +++ exited with 7 +++
```

```bash
# —— Step 2B：strace -p 附着阻塞进程并和平脱钩，及 strace -c 调用汇总 ——
sleep 30 &
PID=$!
echo "target_pid=$PID"                             # target_pid=911023
sudo timeout 2 strace -p "$PID" || true
# strace: Process 911023 attached
# restart_syscall(<... resuming interrupted clock_nanosleep ...>strace: Process 911023 detached
kill "$PID"
wait "$PID" 2>/dev/null || true                    # [1]+  Terminated              sleep 30

strace -c curl -s -m 2 http://127.0.0.1:19999 || true
# 100.00    0.000000           0       443         9 total
# （其中 connect: 1 call / 1 error；openat: 42 / 3；access: 2 / 1；prctl: 6 / 4）
```

```bash
# —— Step 3：子 Shell 临时压低 ulimit -Sn 32，亲手复现 EMFILE（Too many open files） ——
(
  ulimit -Sn 32
  strace -e trace=openat python3 -c '
files = []
try:
    for i in range(40):
        files.append(open("/dev/null"))
except OSError as e:
    print("OPENED:", len(files), "ERR:", e)
'
)
# openat(AT_FDCWD, "/dev/null", O_RDONLY|O_CLOEXEC) = 3  .. = 31（共 29 个成功）
# openat(AT_FDCWD, "/dev/null", O_RDONLY|O_CLOEXEC) = -1 EMFILE (Too many open files)
# OPENED: 29 ERR: [Errno 24] Too many open files: '/dev/null'
# +++ exited with 0 +++
ulimit -Sn                                         # 1024（外层 Shell 未受影响）
```

```bash
# —— Step 4：systemd-run 实证 LimitNOFILE= 生效并对比 nginx 的 /proc/<PID>/fd 与 lsof -p ——
sudo systemd-run --unit=fd-demo -p LimitNOFILE=4096:65536 /usr/bin/sleep 60
sleep 1
FD_PID=$(systemctl show -p MainPID --value fd-demo.service)
echo "fd_demo_pid=$FD_PID"                         # fd_demo_pid=927919
sudo grep -E 'Limit|Max open files' /proc/"$FD_PID"/limits
# Limit                     Soft Limit           Hard Limit           Units
# Max open files            4096                 65536                files
sudo systemctl stop fd-demo.service
systemctl is-active fd-demo.service || true        # inactive

NGINX_PID=$(pgrep -o nginx)                        # 1748
sudo ls -l /proc/"$NGINX_PID"/fd
# 共 15 个整数句柄：0/1 -> /dev/null；2/5 -> /var/log/nginx/error.log；
# 15 -> /var/log/nginx/access.log；3、6..14 -> 'socket:[...]'
sudo lsof -p "$NGINX_PID" | head -n 15
# 前 14 行全为 cwd / rtd / txt / mem（共享库，不计入 Max open files 软限制）
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| 基线与 `strace` 安装 | `ulimit -Sn/-Hn`、`file-max`、`dnf install strace`、`strace -V` | 装好 `strace 6.12`，查清 `nginx` 默认 `1024/524288` | ✅ |
| 文件与网络失败透视 | `strace -e trace=openat` / `-e trace=network -T` | 抓到 `ENOENT` 及非阻塞 `EINPROGRESS` + `ECONNREFUSED`（`14μs`） | ✅ |
| 附着阻塞进程与汇总 | `strace -p "$PID"`、`strace -c curl` | 见 `clock_nanosleep` 并和平 `detached`；汇总 `443 calls / 9 errors` | ✅ |
| 子 Shell 复现 `EMFILE` | `( ulimit -Sn 32; strace ... python3 ... )`、`ulimit -Sn` | `FD 3..31`（29 个）后报 `EMFILE`/`Errno 24`；外层仍为 `1024` | ✅ |
| `systemd` `LimitNOFILE` 与句柄统计 | `systemd-run -p LimitNOFILE=4096:65536`、`/proc/<PID>/limits` 与 `fd` vs `lsof -p` | `Soft=4096 / Hard=65536`，停服后 `inactive`；实证 `lsof` 含 `mem` 共享库 | ✅ |
| 整机重启后仍生效 | — | 只读诊断与临时隔离实验，`fd-demo.service` 已停止清理 | 未验证（只读诊断与临时隔离实验，`fd-demo.service` 已停止清理） |

## 踩坑

- **`node1` 默认未预装 `strace`** → Rocky Linux 10 最小化环境默认无此工具 → 执行 `sudo dnf install -y strace` 安装 `strace-6.12-3.el10.x86_64`。
- **`strace` 与目标命令报错同打 `stderr` 造成文字交错** → 实测 `cat: /tmp/no-such-file` 被拆插在 `openat` 行之间 → 实战排查长日志时加 `-o /tmp/trace.log` 把追踪输出单独写文件分离。
- **`curl` 非阻塞建连时 `connect()` 不直接报拒连** → 套接字带 `SOCK_NONBLOCK`，`connect()` 立刻返回 `-1 EINPROGRESS`，真正的 `ECONNREFUSED` 出现在后续 `getsockopt(..., SO_ERROR)` → 网络排障过滤宜用 `-e trace=network` 而非只写 `connect`。
- **`lsof -p <PID>` 直接 `| wc -l` 会虚高误判 `FD` 占用** → 实测 `nginx`（`PID 1748`）前 14 行全为 `cwd`/`rtd`/`txt`/`mem`（内存映射共享库），不计入 `Max open files` 限制 → 真实占用以 `/proc/<PID>/fd` 条目数为准。

## 卡点 / 没想明白的

- 课堂逐一厘清：`python3 -u`（`unbuffered` 无缓冲）、`ulimit`（`user limit` 用户资源限制）、`strace` 两种调用模式（拉起新命令 vs `-p <PID>` 附着运行中进程）、时间单位换算（`s`/`ms`/`μs`/`ns` 相邻每级为 10³）。
- 课后 5 题实测 `5.0/5` 满分；口述可补齐 `PAM`、`LimitNOFILE=` 与 `ptrace` 三个关键词。

## 面试题（5 道，对话中作答后批改）

1. （复述）如果要用 `strace` 排查一个已经正在运行且疑似卡死的进程（已知其 PID），应该使用哪个核心参数附着上去而不必重启该进程？
<details><summary>批改要点</summary>

使用 **`-p <PID>`**（attach 到运行中进程；排查完断开时目标进程照常运行）。1 分（已作答：准确写出 `-p`）。
</details>

2. （解释原因）线上 `nginx` 报 `Too many open files`（`EMFILE`），有人把 `/etc/security/limits.conf` 里的 `nofile` 改成了 `65536` 并重启了 `nginx`，为什么 `/proc/<PID>/limits` 里的 `Max open files` 依然纹丝不动停在 `1024`？
<details><summary>批改要点</summary>

`limits.conf` 由交互式登录的 **`PAM`**（`pam_limits.so`）读取；`nginx` 由 `systemd`（`PID 1`）直接拉起，不经过 `PAM` 登录会话，因此会忽略 `limits.conf`。需用 `sudo systemctl edit nginx` 在 `[Service]` 下配置 **`LimitNOFILE=`**，再 `daemon-reload` + `restart`。1 分（已作答：核心原因准确；口述可补齐 `PAM` 与 `LimitNOFILE=` 关键词）。
</details>

3. （应用新场景）在 Step 3 实验中，我们把 `ulimit -Sn` 设为 `32`，但 Python 循环打开 `/dev/null` 且不关闭时，只成功打开了 `29` 个就触发了 `EMFILE`。为什么少了 `3` 个？
<details><summary>批改要点</summary>

每个进程启动时固定先占用 **`FD 0`（标准输入）、`1`（标准输出）、`2`（标准错误）** 共 3 个句柄，业务文件只能从 `FD 3` 分配到 `FD 31`（29 个），申请第 33 个即触发 `EMFILE`。1 分（已作答：准确）。
</details>

4. （排障）为什么不建议直接对线上高并发核心进程长时间裸跑 `strace -p <PID>`？
<details><summary>批改要点</summary>

`strace` 基于内核 **`ptrace`** 机制逐条拦截系统调用，会显著拖慢目标进程，造成高并发服务卡顿甚至请求超时；生产仅宜配合 `-e`/`-c` 极短时定位，或优先在测试环境复现。1 分（已作答：准确；口述可补齐 `ptrace` 机制名）。
</details>

5. （反事实）你想确认某个正在运行的 `nginx` 进程当前真实占用了多少个计入 `Max open files` 软限制的文件描述符，如果直接用 `sudo lsof -p <PID> | wc -l` 而不是统计 `/proc/<PID>/fd` 目录下的条目数，结果会有什么偏差？
<details><summary>批改要点</summary>

结果会严重**虚高**。`lsof -p` 会一并列出 `cwd`、`rtd`、`txt` 及大量 **`mem`（内存映射 `.so` 共享库）** 行，它们都不消耗 `Max open files` 计数；真实占用应统计 `/proc/<PID>/fd` 条目数。1 分（已作答：准确）。
</details>

作答结果：5.0/5。核心概念与排障逻辑全部扎实掌握；口述可顺带补齐 `PAM`、`LimitNOFILE=`、`ptrace` 三个面试关键词。

## 复习记录

起算日是 12-20。

- [x] D+1（12-21，2.5/4（合并复习，五题合计 3.0/5，不是本篇单独 5 题）；答对 `ptrace` 底层机制与 `-o` 落盘隔离；扣分点：Q1 忘记 `LimitNOFILE=` 正确拼写（写为 `LimitOFile`，扣 1 分）、Q3 仅笼统答出“会漏掉其他调用”，漏答 `curl` 非阻塞 `connect()` 先返回 `EINPROGRESS` 而真实 `ECONNREFUSED` 出现在后续 `getsockopt(..., SO_ERROR)`（扣 0.5 分），两项滚入 `D+3（12-23）` 重点复测）
- [x] D+3（12-23，1.0/2（合并复习，五题合计 4.0/5，不是本篇单独 5 题）；扣分点：Q1 记住全部字母但大小写错误（写为 `LimitnoFile`，正确为 `LimitNOFILE=`，`systemd` 严格区分大小写，扣 0.5 分）、Q2 答出非阻塞 `connect()` 立刻返回，但漏答 `connect()` 返回 `EINPROGRESS` 与真实 `ECONNREFUSED` 出现在后续 `getsockopt(..., SO_ERROR)`（扣 0.5 分），两项滚入 `D+7（12-27）` 终测清零）
- [x] D+7（12-28，2/2（合并复习，有效 4 题合计 4.0/4，不是本篇单独 4 题）；准确答出 `[Service]` 下配置 `LimitNOFILE` 与 `curl` 非阻塞异步建连致单滤 `connect` 漏抓真正拒连须用 `-e trace=network`；大小写及 `EINPROGRESS`/`getsockopt` 细节按新规不作闭卷默写扣分，结案）
