# W12 纯技术拔高专题（一）：Linux tcpdump 抓包实战与 TCP 状态机排障

- 日期：2026-12-19（Asia/Shanghai）
- 考点：运维排障深化 —— `tcpdump` 核心参数（`-i` / `-nn` / `-c` / `-w` / `-r` / `-S`）与 `BPF` 过滤（`or icmp`）、TCP 标志位（`[S]`/`[S.]`/`[.]`/`[P.]`/`[F.]`/`[R.]`）、三类失败报文指纹对比（`REJECT` `ICMP` vs 无监听 `RST` vs `DROP` `SYN` 重传）、`net.ipv4.tcp_syn_linear_timeouts` 实测、`ss -ant`/`-antp` 验证 `TIME_WAIT` 归属与 `CLOSE_WAIT` 进程定位。不是 RHCSA EX200
- 环境：Rocky Linux 10（VirtualBox），`node1`（`192.168.56.11`，`enp0s8`，客户端）+ `node2`（`192.168.56.12`，`enp0s8`，服务端；`node2` 原未预装 `tcpdump`，由 `fqh` 手动安装），用户 `fqh`
- 状态：完成（双机 `tcpdump` 与网卡核查、正常 HTTP 10 包抓包、防火墙 `REJECT` `ICMP` 抓包、`lo` 未监听 `RST` 抓包、临时 `drop` 富规则 `SYN` 重传与清理、`TIME-WAIT` 归属验证、Python 模拟并 `ss -antp` 定位 `CLOSE-WAIT`、以及 `-w`/`-r` `.pcap` 离线读取与清理全部通过；课后 5 题实测 `5.0/5`）
- 来源：课堂终端记录。归档时没有重跑

## 目标

在纯命令行 Linux 服务器中，通过实机抓包对齐 `REJECT` / `RST` / `DROP` 三类网络故障的报文层指纹，并用 `ss -ant`/`-antp` 实证 `TIME_WAIT` 与 `CLOSE_WAIT` 的归属及进程定位方法。

## 关键步骤

```bash
# —— Step 1：双机检查 tcpdump 与私网接口名（node2 手动安装 tcpdump 后核查） ——
# node1 & node2:
command -v tcpdump                               # 两机均输出 /usr/sbin/tcpdump
ip -br a
# node1: enp0s8 UP 192.168.56.11/24 192.168.56.50/24
# node2: enp0s8 UP 192.168.56.12/24 192.168.56.22/24（另有 docker0 DOWN、flannel.1、cni0、4 个 veth）
```

```bash
# —— Step 2A：正常 HTTP 交互 10 包抓包（三次握手 + 数据 + 三包合并挥手） ——
# node2:
sudo tcpdump -i enp0s8 -nn -c 10 'host 192.168.56.11 and port 80'
# node1:
curl -I -m 3 http://192.168.56.12              # HTTP/1.1 200 OK (nginx/1.26.3)

# node2 实测输出（节选关键字段）：
# dropped privs to tcpdump
# 12:02:35.317055 IP 192.168.56.11.55556 > 192.168.56.12.80: Flags [S], seq 437881534, ... length 0
# 12:02:35.317325 IP 192.168.56.12.80 > 192.168.56.11.55556: Flags [S.], seq 4057983170, ack 437881535, ... length 0
# 12:02:35.318346 IP 192.168.56.11.55556 > 192.168.56.12.80: Flags [.], ack 1, ... length 0
# 12:02:35.318909 IP 192.168.56.11.55556 > 192.168.56.12.80: Flags [P.], seq 1:79, ack 1, ... length 78: HTTP: HEAD / HTTP/1.1
# 12:02:35.318959 IP 192.168.56.12.80 > 192.168.56.11.55556: Flags [.], ack 79, ... length 0
# 12:02:35.331130 IP 192.168.56.12.80 > 192.168.56.11.55556: Flags [P.], seq 1:241, ack 79, ... length 240: HTTP: HTTP/1.1 200 OK
# 12:02:35.332076 IP 192.168.56.11.55556 > 192.168.56.12.80: Flags [.], ack 241, ... length 0
# 12:02:35.337068 IP 192.168.56.11.55556 > 192.168.56.12.80: Flags [F.], seq 79, ack 241, ... length 0
# 12:02:35.337403 IP 192.168.56.12.80 > 192.168.56.11.55556: Flags [F.], seq 241, ack 80, ... length 0
# 12:02:35.338232 IP 192.168.56.11.55556 > 192.168.56.12.80: Flags [.], ack 242, ... length 0
# 10 packets captured / 10 packets received by filter / 0 packets dropped by kernel
```

```bash
# —— Step 2B：抓取防火墙默认 REJECT 的 ICMP 回包（必须加 or icmp） ——
# node2:
sudo tcpdump -i enp0s8 -nn -c 4 'host 192.168.56.11 and (port 19999 or icmp)'
# node1:
curl -m 3 http://192.168.56.12:19999
# curl: (7) Failed to connect to 192.168.56.12 port 19999 after 3 ms: Could not connect to server

# node2 实测输出（Ctrl+C 结束）：
# 13:16:20.111192 IP 192.168.56.11.47384 > 192.168.56.12.19999: Flags [S], seq 3139749636, ... length 0
# 13:16:20.112992 IP 192.168.56.12 > 192.168.56.11: ICMP host 192.168.56.12 unreachable - admin prohibited filter, length 68
# 2 packets captured / 3 packets received by filter / 0 packets dropped by kernel
```

```bash
# —— Step 2C：lo 回环口抓内核未监听拒连 RST+ACK（无防火墙干扰） ——
# node2:
sudo -v
sudo tcpdump -i lo -nn -c 2 'port 19999' &
sleep 1
curl -v -m 2 http://127.0.0.1:19999
wait
# curl: connect to 127.0.0.1 port 19999 ... failed: Connection refused (6 ms)
# 13:30:25.072684 IP 127.0.0.1.58858 > 127.0.0.1.19999: Flags [S], seq 3945001268, ... length 0
# 13:30:25.072773 IP 127.0.0.1.19999 > 127.0.0.1.58858: Flags [R.], seq 0, ack 3945001269, win 0, length 0
# 2 packets captured / 4 packets received by filter / 0 packets dropped by kernel
```

```bash
# —— Step 2D：临时 drop 富规则抓取 SYN 线性重传与清理 ——
# node2:
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="192.168.56.11" port port="19999" protocol="tcp" drop'   # success
sudo tcpdump -i enp0s8 -nn -c 3 'host 192.168.56.11 and (port 19999 or icmp)'
# node1:
curl -v -m 5 http://192.168.56.12:19999
# curl: (28) Connection timed out after 5003 milliseconds

# node2 实测 3 次同一 seq 重传（间隔 +1.06s / +1.02s，零回包）：
# 13:45:18.246849 IP 192.168.56.11.33440 > 192.168.56.12.19999: Flags [S], seq 476820211, ... length 0
# 13:45:19.311195 IP 192.168.56.11.33440 > 192.168.56.12.19999: Flags [S], seq 476820211, ... length 0
# 13:45:20.334827 IP 192.168.56.11.33440 > 192.168.56.12.19999: Flags [S], seq 476820211, ... length 0

# node2 清理并核对：
sudo firewall-cmd --remove-rich-rule='rule family="ipv4" source address="192.168.56.11" port port="19999" protocol="tcp" drop'   # success
sudo firewall-cmd --list-rich-rules              # 仅剩原有 9100 与 vrrp 两条规则
```

```bash
# —— Step 3A：核查 SYN 线性重试参数与 TIME_WAIT 归属 ——
# node1:
sysctl net.ipv4.tcp_syn_linear_timeouts net.ipv4.tcp_syn_retries
# net.ipv4.tcp_syn_linear_timeouts = 4
# net.ipv4.tcp_syn_retries = 6
curl -s -o /dev/null http://192.168.56.12
ss -ant | grep 192.168.56.12:80
# TIME-WAIT 0      0               192.168.56.11:40396          192.168.56.12:80

# node2（紧接查询，无 80 端口 TIME-WAIT）:
ss -ant | grep 192.168.56.11
# 仅 2049 / 3306 / 9100 三条 ESTAB 长连接
```

```bash
# —— Step 3B：Python 模拟忘记 close() 制造并定位 CLOSE-WAIT（node2） ——
python3 -c '
import socket, time
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("127.0.0.1", 18888))
s.listen(1)
conn, _ = s.accept()
time.sleep(8)
' &
sleep 1
curl -m 1 http://127.0.0.1:18888
# curl: (28) Operation timed out after 1002 milliseconds with 0 bytes received
ss -antp | grep 18888
# LISTEN     0      1      127.0.0.1:18888  0.0.0.0:*        users:(("python3",pid=419101,fd=3))
# FIN-WAIT-1 0      1      127.0.0.1:37646  127.0.0.1:18888
# CLOSE-WAIT 80     0      127.0.0.1:18888  127.0.0.1:37646  users:(("python3",pid=419101,fd=4))
wait
ss -lntp | grep 18888 || echo "listener-18888-gone"   # listener-18888-gone
```

```bash
# —— Step 3C：-w 落盘 .pcap 与 -r 离线读取及清理（node2） ——
sudo -v
sudo tcpdump -i lo -nn -c 2 -w /tmp/demo.pcap 'port 19999' &
sleep 1
curl -s -m 2 http://127.0.0.1:19999 || true
wait
ls -lh /tmp/demo.pcap                            # -rw-r--r--. 1 tcpdump tcpdump 184 Dec 19 14:31 /tmp/demo.pcap
tcpdump -nn -r /tmp/demo.pcap                    # 普通用户直接还原 14:31:22.130129 [S] 与 .130203 [R.]
sudo rm -f /tmp/demo.pcap
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| 正常 HTTP 三次握手与挥手抓包 | `tcpdump -i enp0s8 -nn -c 10 ...` + `curl -I` | 抓齐 `[S]`/`[S.]`/`[.]`、`[P.]` HTTP 与三包合并挥手 `[F.]` | ✅ |
| 防火墙 `REJECT` 报文指纹 | `or icmp` 过滤 + `curl` 访问 `19999` | 几毫秒内失败，抓到 `ICMP ... admin prohibited filter` | ✅ |
| 端口无监听 `RST` 报文指纹 | `lo` 抓 `19999` + `curl -v` | 报 `Connection refused`，抓到 `Flags [R.]` | ✅ |
| 防火墙 `DROP` 与规则清理 | 临时 `drop` 富规则 + `-c 3` + `--list-rich-rules` | `curl: (28)` 超时、抓到 3 次相同 `seq` 的 `[S]` 零回包，规则已删净 | ✅ |
| `TIME-WAIT` 与 `CLOSE-WAIT` 实证 | `ss -ant`、`ss -antp` + 临时 Python 服务端 | `TIME-WAIT` 仅在主动关闭方 `node1`；`CLOSE-WAIT` 精准定位 `pid=419101,fd=4` 且退出后释放 | ✅ |
| `.pcap` 落盘、离线读与清理 | `-w /tmp/demo.pcap`、`ls -lh`、`-r`、`sudo rm -f` | 文件 `184B` 属主 `tcpdump:tcpdump`，普通用户可读还原并已删除 | ✅ |
| 整机重启后仍生效 | — | 本次为只读抓包与临时模拟实验，无持久化配置变更，临时规则与测试文件均已清理 | 未验证（临时实验已清理） |

## 踩坑

- **`node2` 未预装 `tcpdump`** → Rocky Linux 最小化环境默认未安装 → 由 `fqh` 手动安装后通过 `command -v tcpdump` 确认 `/usr/sbin/tcpdump`。
- **抓 `firewalld` `REJECT` 若只写 `port 19999` 会漏掉报错回包** → `REJECT` 返回的是网络层 `ICMP` 差错报文（无 `TCP`/`UDP` 端口字段） → 必须写成 `'host 192.168.56.11 and (port 19999 or icmp)'`，完整捕获 `ICMP host 192.168.56.12 unreachable - admin prohibited filter`。
- **`DROP` 场景前两次 `SYN` 重传实测为 `+1.06s` / `+1.02s` 而非老教材的 `1s → 2s`** → `node1` 默认开启 `net.ipv4.tcp_syn_linear_timeouts = 4`（主动建连前 4 次 `SYN` 先线性 1 秒重传再指数退避） → 用 `sysctl net.ipv4.tcp_syn_linear_timeouts net.ipv4.tcp_syn_retries` 实机核实（`4` 与 `6`）。
- **`sudo tcpdump -w` 自动降权为 `tcpdump` 用户写文件** → `/tmp/demo.pcap` 实测属主为 `tcpdump:tcpdump`，直接写进普通用户家目录易触发 `Permission denied` 且 `/tmp` 带粘滞位 → 抓包文件优先落 `/tmp/`，清理使用 `sudo rm -f`。

## 卡点 / 没想明白的

- 课堂逐一厘清：`git push --force-with-lease` 乐观锁机制、数据库行锁（锁粒度）vs 排他锁（互斥性）、`python3 -c`、`setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)` 三参数、`tcpdump` 默认显示相对序列号（查看原始序列号需加 `-S`）、`ss` 不加 `-a` 会隐藏 `TIME-WAIT`/`LISTEN`。
- 课后 5 题实测 `5.0/5` 满分。

## 面试题（5 道，对话中作答后批改）

1. （复述）使用 `tcpdump` 排障时，为什么几乎总是要加上 `-nn`（它具体禁用了哪两种解析）？
<details><summary>批改要点</summary>

单 `-n` 禁止将 IP 反解为主机名，双 `-nn` 同时禁止 IP 主机名解析与端口服务名解析（如保持 `80`/`22` 而非 `http`/`ssh`）。1 分（已作答：准确；口述可顺带补一句“避免 `DNS` 反解拖慢抓包速度”）。
</details>

2. （解释原因）在 Step 2B 抓 `node1` 访问 `node2:19999` 的拦截包时，为什么过滤条件不能只写 `port 19999`，而必须写成 `host 192.168.56.11 and (port 19999 or icmp)`？
<details><summary>批改要点</summary>

`firewalld` 默认 `REJECT` 回复的是网络层 `ICMP` 差错报文（无 `TCP`/`UDP` 端口字段），只过滤 `port 19999` 会把关键拦截回包漏掉。1 分（已作答：准确）。
</details>

3. （应用新场景）线上某台业务服务器出现大量 `CLOSE_WAIT` 连接，你用 `ss -antp` 看到全部指向本机某个应用进程，此时应该优先排查防火墙/交换机，还是优先排查本机应用代码或连接池？
<details><summary>批改要点</summary>

优先排查本机应用代码或连接池——`CLOSE_WAIT` 说明对端已发 `FIN` 且本机内核已回 `ACK`，但本机应用进程迟迟未调用 `close()` 释放连接。1 分（已作答：准确）。
</details>

4. （排障）客户端访问某台 Linux 服务器持续报 `Connection timed out`，你在目标服务器本机用 `tcpdump` 抓网卡，能看到客户端反复重传的 `Flags [S]`，但本机没有任何回包。这最可能说明包丢在半路网络/云安全组，还是被目标服务器本机防火墙 `DROP` 了？
<details><summary>批改要点</summary>

最可能被目标服务器本机防火墙 `DROP` 了（`tcpdump` 抓包点位于网卡驱动之后、`firewalld` 过滤之前，已抓到 `SYN` 说明包已到达本机，未丢在半路/云安全组）。1 分（已作答：准确；口述可补明抓包点在防火墙过滤之前）。
</details>

5. （反事实）在 `node1` 执行完 `curl` 后，如果忘了给 `ss` 加 `-a` 参数（只执行 `ss -nt`），还能查到那条 `TIME-WAIT` 记录吗？
<details><summary>批改要点</summary>

不能。`ss` 不加 `-a`（`--all`）时默认只显示 `ESTAB` 等已建连状态，会隐藏 `TIME-WAIT` 与 `LISTEN`。1 分（已作答：准确）。
</details>

作答结果：5.0/5。本节无明显扣分短板；口述可进一步顺带补齐 Q1“防 `DNS` 反解拖慢抓包”与 Q4“`tcpdump` 抓包点在防火墙之前”。

## 复习记录

起算日是 12-19。

- [x] D+1（12-20，2/2（合并复习，六题合计 6.0/6，不是本篇单独 6 题）；准确讲清 `tcpdump` 位于网卡驱动与本机防火墙之间从而排除半路/安全组丢包指向本机 `DROP`，以及 `REJECT` 回 `ICMP` vs 无监听回 `TCP RST` 的报文区别；口述可补充 `Flags [R.]` 与 `ICMP unreachable - admin prohibited filter`）
- [x] D+3（12-22，1/1（合并复习，六题合计 6.0/6，不是本篇单独 6 题）；完整讲清对端发 `FIN` 且本机内核已回 `ACK` 后，业务进程迟迟未调 `close()` 导致卡在 `CLOSE_WAIT`，准确指向线程卡住/连接泄漏需开发排查）
- [x] D+7（12-28，1/1（合并复习，有效 4 题合计 4.0/4，不是本篇单独 4 题）；准确答出 `firewalld` `REJECT` 回的是网络层 `ICMP` 报文故须加 `or icmp`）
