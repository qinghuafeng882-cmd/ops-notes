# W12 纯技术拔高专题（四）：Linux 内核参数调优（sysctl）与 TCP 全连接队列溢出排障

- 日期：2026-12-22（Asia/Shanghai）
- 考点：运维排障深化 —— `TCP` 半连接队列（`SYN Queue`）与全连接队列（`Accept Queue`）木桶短板原则（`min(应用 listen(backlog), net.core.somaxconn)`）、内核加 1 判定（`sk_ack_backlog > sk_max_ack_backlog`）、`ss -lnt` `LISTEN` 态 vs `ESTAB` 态的 `Recv-Q`/`Send-Q` 含义、`nstat -az`（`TcpExtListenOverflows` vs `TcpExtListenDrops`）、`net.ipv4.tcp_abort_on_overflow`（`0` 静默丢第 3 步 `ACK` vs `1` 回 `RST`）、生产高频 `sysctl` 参数（`somaxconn` / `tcp_max_syn_backlog` / `ip_local_port_range` / `tcp_tw_reuse` / `vm.swappiness`）、`sysctl -w` 临时调参与 `/etc/sysctl.d/` + `sysctl --system` 持久化加载顺序。不是 RHCSA EX200
- 环境：Rocky Linux 10（VirtualBox），`node1`（`nstat` 位于 `/usr/sbin/nstat`，`nginx` 监听 `80`，`sshd` 监听 `22`），用户 `fqh`
- 状态：完成（基线核查、Python `backlog=2` 不调 `accept()` 打满全连接队列与 `nstat -az` 溢出取证、`somaxconn=10` vs `4096` 截断对照与已运行服务不自动生效验证、`/etc/sysctl.d/99-lab-tuning.conf` + `sysctl --system` 持久化加载顺序与基线复原全部通过；课后 5 题实测 `5.0/5`）
- 来源：课堂终端记录。归档时没有重跑

## 目标

掌握高并发场景下 `TCP` 全连接队列溢出的实机定位链路（`ss -lnt` + `nstat -az`），厘清内核 `somaxconn` 与应用 `backlog` 的木桶短板关系，并规范使用 `sysctl -w` 与 `/etc/sysctl.d/` + `sysctl --system` 完成内核参数调优与校验。

## 关键步骤

```bash
# —— Step 1：核查 node1 内核参数基线、nstat 工具、现有端口 Send-Q 与溢出计数器 ——
sysctl net.core.somaxconn net.ipv4.tcp_max_syn_backlog net.ipv4.tcp_abort_on_overflow net.ipv4.ip_local_port_range net.ipv4.tcp_tw_reuse vm.swappiness
# net.core.somaxconn = 4096
# net.ipv4.tcp_max_syn_backlog = 128
# net.ipv4.tcp_abort_on_overflow = 0
# net.ipv4.ip_local_port_range = 32768    60999
# net.ipv4.tcp_tw_reuse = 2（现代内核默认：仅对 loopback 回环流量开启复用）
# vm.swappiness = 60
command -v nstat                                    # /usr/sbin/nstat
ss -lnt | grep -E 'State|:80\b|:22\b'
# LISTEN 0      128          0.0.0.0:22         0.0.0.0:*
# LISTEN 0      128             [::]:22            [::]:*
# LISTEN 0      511                *:80               *:*
nstat -az | grep -E 'TcpExtListenOverflows|TcpExtListenDrops'
# TcpExtListenOverflows           0                  0.0
# TcpExtListenDrops               0                  0.0
```

```bash
# —— Step 2：Python listen(2) 且故意不调 accept()，并发 6 个 curl 亲手打满全连接队列 ——
python3 -c '
import socket, time
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("127.0.0.1", 18899))
s.listen(2)
time.sleep(10)
' &
sleep 1
for i in 1 2 3 4 5 6; do
  curl -s -m 3 http://127.0.0.1:18899 >/dev/null 2>&1 &
done
sleep 1
ss -lnt | grep -E 'State|18899'
# LISTEN 3      2          127.0.0.1:18899      0.0.0.0:*（Recv-Q=3 > Send-Q=2）
ss -ant | grep 18899
# 3 条服务端 ESTAB（Recv-Q=79 字节待读 HTTP 请求，未 accept/read）
# 3 条客户端 SYN-SENT（全连接队列已满，新 SYN 在 tcp_conn_request 阶段被直接丢弃，最终均 Exit 28 超时）
nstat -az | grep -E 'TcpExtListenOverflows|TcpExtListenDrops'
# TcpExtListenOverflows           3                  0.0
# TcpExtListenDrops               3                  0.0
wait
```

```bash
# —— Step 3：sysctl -w 临时调参，正反实证 somaxconn 木桶短板截断与已运行服务不自动变更 ——
sudo sysctl -w net.core.somaxconn=10
python3 -c '
import socket, time
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("127.0.0.1", 18899))
s.listen(100)
time.sleep(5)
' &
sleep 1
ss -lnt | grep -E 'State|18899|:80\b'
# LISTEN 0      10         127.0.0.1:18899      0.0.0.0:*（申请 100 被内核截断为 10）
# LISTEN 0      511                *:80               *:*（已运行的 nginx 不受影响）
wait

sudo sysctl -w net.core.somaxconn=4096
python3 -c '
import socket, time
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("127.0.0.1", 18899))
s.listen(100)
time.sleep(5)
' &
sleep 1
ss -lnt | grep -E 'State|18899'
# LISTEN 0      100        127.0.0.1:18899      0.0.0.0:*（恢复 4096 后顺利生效为 100）
wait
```

```bash
# —— Step 4：/etc/sysctl.d/ 持久化加载顺序验证、/proc/sys/ 双向核验与清理复原 ——
echo 'vm.swappiness = 10' | sudo tee /etc/sysctl.d/99-lab-tuning.conf
sudo sysctl --system | grep -E 'Applying|swappiness'
# 先依次 Applying /usr/lib/sysctl.d/10~60-*.conf
# 再 Applying /etc/sysctl.d/99-lab-tuning.conf → /etc/sysctl.d/99-sysctl.conf → /etc/sysctl.conf
# vm.swappiness = 10
sysctl vm.swappiness                                # vm.swappiness = 10
cat /proc/sys/vm/swappiness                         # 10
sudo rm -f /etc/sysctl.d/99-lab-tuning.conf
sudo sysctl -w vm.swappiness=60
sysctl vm.swappiness net.core.somaxconn             # vm.swappiness = 60 / net.core.somaxconn = 4096
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| 内核参数与监听队列基线 | `sysctl ...`、`ss -lnt`、`nstat -az` | `somaxconn=4096`、`sshd Send-Q=128`、`nginx Send-Q=511`、`ListenOverflows`/`Drops` 为 `0` | ✅ |
| 全连接队列溢出实机复现 | Python `listen(2)` 不调 `accept()` + 6 路并发 `curl` + `ss`/`nstat -az` | `LISTEN Recv-Q=3 > Send-Q=2`、3 路 `ESTAB (Recv-Q=79)` + 3 路 `SYN-SENT`、`ListenOverflows`/`Drops` 均涨至 `3` | ✅ |
| `somaxconn` 截断与已运行服务隔离 | `sysctl -w net.core.somaxconn=10` / `4096` + `s.listen(100)` | `10` 时 `18899` `Send-Q=10` 且 `80` 保持 `511`；恢复 `4096` 后 `18899` `Send-Q=100` | ✅ |
| `/etc/sysctl.d/` 加载与清理复原 | `sysctl --system`、`/proc/sys/vm/swappiness`、`rm -f` + `sysctl -w` | 生效为 `10` 且双向一致；清理后还原 `vm.swappiness=60`、`somaxconn=4096` | ✅ |
| 整机重启后仍生效 | — | 本次为可控排障演练，临时配置文件已删除且参数全部还原回基线 | 未验证（临时实验配置已删除复原） |

## 踩坑

- **`listen(2)` 实测 `Recv-Q` 为 `3` 且后 3 个并发 `curl` 停在 `SYN-SENT` 而非 `SYN-RECV`** → ① Linux 内核源码以严格大于（`sk_ack_backlog > sk_max_ack_backlog`）判满，上限 `2` 实际可放 `3` 个；② 全连接队列已满后，后续新来的 `SYN` 在第一步 `tcp_conn_request` 即被直接丢弃并累加 `ListenOverflows`/`ListenDrops`（只有在队列未满瞬间都拿到 `SYN+ACK`、第 3 步 `ACK` 抵达才挤爆队列时，才由 `tcp_abort_on_overflow` 决定静默丢 `ACK` 或回 `RST`） → 结合 `ss -lnt`、`ss -ant` 与 `nstat -az` 三者交叉定界。
- **`/etc/sysctl.d/99-lab-tuning.conf` 在 `sysctl --system` 顺序中排在 `99-sysctl.conf` 与 `/etc/sysctl.conf` 之前** → `sysctl --system` 按文件名顺序加载（`l` 早于 `s`），若老旧 `/etc/sysctl.conf` 留有同名参数会反过来覆盖新片段 → 生产应保持 `/etc/sysctl.conf` 清空统一归口 `/etc/sysctl.d/`，变更后必用 `sudo sysctl --system` 核验加载顺序。
- **删除 `/etc/sysctl.d/` 文件不会自动回退内存中的内核参数** → 内核运行时值保留上次写入结果，除非重启或被其他文件显式覆盖 → 撤销调优须同步执行 `sudo sysctl -w <参数>=<原值>`。

## 卡点 / 没想明白的

- 课堂主动提问并厘清：`Redis SET ... NX EX` 防重锁与数据库 `UNIQUE` 唯一索引去重兜底、`tcp_abort_on_overflow=0` 丢弃的是三次握手第 3 步客户端发往服务端的 `ACK`、`accept()`（从全连接队列接新连接，消费 `LISTEN Recv-Q`）vs `read()`（读连接缓冲区应用字节数据，消费 `ESTAB Recv-Q`）、`TcpExtListenOverflows`（全连接溢出专用）vs `TcpExtListenDrops`（监听态总丢弃超集）、`TcpExt` 中 `Ext` 为 `Extended`（`/proc/net/netstat` 扩展统计）以及 `sysctl --system` 全量按优先级加载机制。
- 课后 5 题实测 `5.0/5` 满分；口述细节可进一步打磨两处：Q3 `-z` 准确表述为“打印值为 `0` 的统计计数器/指标”（而非“连接数/配置项”）；Q5 改 `somaxconn` 仅影响“新启动或重新调用 `listen()` 的监听套接字”（而非泛称“新的连接”）。

## 面试题（5 道，对话中作答后批改）

1. （复述）写完 `/etc/sysctl.d/99-xxx.conf` 后，要让系统按完整的目录优先级一次性重新加载所有内核参数配置，应该执行哪条 `sysctl` 命令？
<details><summary>批改要点</summary>

**`sudo sysctl --system`**（区别于仅加载单个文件的 `sysctl -p`）。1 分（已作答：完全准确）。
</details>

2. （解释原因）Step 1 中 `node1` 的 `net.core.somaxconn` 高达 `4096`，但 `ss -lnt` 查看到 Nginx（`80` 端口）的 `Send-Q` 却只有 `511`。请解释为什么它没有变成 `4096`？
<details><summary>批改要点</summary>

全连接队列最大容量遵循**木桶短板原则** `min(应用 listen(backlog), net.core.somaxconn)`；虽然内核天花板是 `4096`，但 Nginx 默认 `backlog` 为 `511`，取较小值后被应用自身配置卡在 `511`。1 分（已作答：准确完整）。
</details>

3. （应用新场景）在线上用 `nstat -az | grep -E 'TcpExtListenOverflows|TcpExtListenDrops'` 检查有没有全连接队列溢出时，为什么要特意加上 `-z` 参数？
<details><summary>批改要点</summary>

`nstat` 默认会隐藏**当前值为 `0` 的统计计数器**；加上 `-z`（`--zeros`）会把值为 `0` 的指标一并打印出来，防止配合 `grep` 查询时明明为 `0` 却搜不到任何输出。1 分（已作答：核心机制正确；用词优化为“值为 0 的统计计数器/指标”而非“连接数/配置项”）。
</details>

4. （排障）高并发压测时，你连续观察 `nstat -az` 发现 **`TcpExtListenOverflows` 始终为 `0`，但 `TcpExtListenDrops` 在持续上涨**。这说明当前建连丢弃是“全连接队列溢出”导致的，还是“其他监听阶段异常（如内存不足等）”导致的？
<details><summary>批改要点</summary>

**其他监听阶段异常（如内存不足等）导致的**。因为 `TcpExtListenDrops` 是监听态总丢弃超集，而 `TcpExtListenOverflows` 专计全连接队列溢出；若是全连接队列溢出，两者会同步上涨。1 分（已作答：结论与推理均准确）。
</details>

5. （反事实）假如线上 Nginx（监听 `80` 端口）正在运行中，你只在系统里执行了 `sudo sysctl -w net.core.somaxconn=65535`，但**没有重启或重新监听 Nginx**，此时现有 `80` 端口的 `Send-Q` 会立刻跟着变大吗？
<details><summary>批改要点</summary>

**不会**。内核只在进程调用 `listen()` 建立/重建监听套接字那一刻读取 `net.core.somaxconn` 计算全连接队列上限；已运行服务的旧监听套接字不会自动更新，必须重启或重新监听并用 `ss -lnt` 核验 `Send-Q`。1 分（已作答：结论与操作正确；用词优化为“只影响新启动/重新调用 `listen()` 的监听套接字”而非泛称“新的连接”）。
</details>

作答结果：5.0/5。原理与排障逻辑全部扎实；`D+1` 重点巩固 Q5「仅对新调用 `listen()` 的监听套接字生效」的精准表述与 `ss -lnt` `LISTEN` vs `ESTAB` 的 `Recv-Q` 区别。

## 复习记录

起算日是 12-22。

- [x] D+1（12-23，3.0/3（合并复习，五题合计 4.0/5，不是本篇单独 5 题）；答对 `LISTEN`/`ESTAB` `Recv-Q` 区分（`accept()` 连接数 vs `read()` 字节数）、`somaxconn` 仅在重启/重新监听时生效、`tcp_abort_on_overflow=0` 静默丢第 3 步 `ACK` 并累加 `ListenOverflows`/`ListenDrops`；口述可顺带补出调用 `listen()` 系统调用的时机细节）
- [x] D+3（12-28，1/1（合并复习，有效 4 题合计 4.0/4，不是本篇单独 4 题）；准确判断 `Drops` 涨而 `Overflows=0` 说明非全连接队列溢出，属其他监听阶段异常）
- [x] D+7（12-29，2.0/5；答对 `sysctl --system` 加载顺序覆盖机制（`/etc/sysctl.conf` 最后加载覆写 `/etc/sysctl.d/`）与调低 `vm.swappiness` 降低换页意图；失分点：Q1 遗忘 `ss -lnt` `LISTEN` 态 `Recv-Q >= Send-Q` 判满特征、Q2 漏答 `tcp_abort_on_overflow=1` 立刻回 `RST` 复位连接、Q4 误以为删配置后执行 `sysctl --system` 可还原内存默认值而未用 `sysctl -w` 显式回写；3 处失分点转入轻量抽测巩固）
