# W12 速查：专项排障深化

## Linux `tcpdump` 抓包与 `BPF` 过滤（12-19，`node1` + `node2`）

| 参数 / 写法 | 作用与排障要点 |
|---|---|
| `-i <网卡>` | 指定监听接口（如 `enp0s8`、`lo`、`any`） |
| `-nn` | 同时禁用 IP→主机名 与 端口→服务名 反解（防 `DNS` 拖慢与输出变形，排障必加） |
| `-c <N>` | 抓满 `N` 个包自动退出，防高流量刷屏 |
| `-w /tmp/x.pcap` | 写原始二进制包供离线分析或传回 `Wireshark`（降权为 `tcpdump` 用户，写 `/tmp/` 避家目录权限拒） |
| `-r /tmp/x.pcap` | 离线读 `.pcap`（不碰网卡，普通用户可直接运行；清理用 `sudo rm -f`） |
| `-S` | 打印绝对原始 TCP 序列号（默认打印相对序列号） |
| `'host <IP> and (port <P> or icmp)'` | **防漏滤必写**：`firewalld` `REJECT` 回的是网络层 `ICMP`（无端口字段），单写 `port` 会漏包 |

### `tcpdump` TCP `Flags [...]` 标志位

| 标志位 | 含义 |
|---|---|
| `[S]` | `SYN`（发起握手） |
| `[S.]` | `SYN + ACK`（点号 `.` 固定表示 `ACK`） |
| `[.]` | 纯 `ACK` |
| `[P.]` | `PSH + ACK`（推送应用层数据，如 HTTP 请求/响应） |
| `[F.]` | `FIN + ACK`（发起正常关闭；常见三包合并挥手） |
| `[R]` / `[R.]` | `RST` / `RST + ACK`（内核/对端异常复位拒连） |

## 三类连接失败报文指纹对照（实机实测）

| 场景 | `curl -v` 报错 | `tcpdump` 报文指纹 | 根因定界 |
|---|---|---|---|
| 防火墙 `REJECT` | 几毫秒失败（`curl: (7)`） | 对端回 `ICMP ... unreachable - admin prohibited filter` | 对端防火墙策略拒绝（须加 `or icmp` 才抓得到） |
| 端口无监听 | 几毫秒 `Connection refused` | 对端内核回 `Flags [R.]`（`RST+ACK`） | 没被拦截，无进程监听该 IP:端口 |
| 防火墙 `DROP` / 半路丢包 | 卡满超时（`curl: (28)`） | 同一 `seq` 的 `Flags [S]` 重复重传、零回包 | **黄金定界**：`tcpdump` 抓包点在网卡驱动之后、`firewalld` 之前 → 服务端抓到 `SYN` 却零回包 = 本机防火墙 `DROP`；压根没抓到 `SYN` = 半路网络/云安全组丢包 |

- **现代内核 `SYN` 重传**：Rocky 10 实测 `net.ipv4.tcp_syn_linear_timeouts = 4`、`net.ipv4.tcp_syn_retries = 6`——客户端主动建连前 4 次重传先按**线性约 1 秒**间隔重试，超过后再指数退避（`2s → 4s → 8s...`）。

## `ss -ant` / `-antp` 与四大高频 TCP 状态归因

> **排障易踩坑**：`ss` 不加 `-a`（`--all`）时默认只显示 `ESTAB` 等已建连状态，会隐藏 `LISTEN` 和 `TIME-WAIT`。定位进程加 `-p`（`ss -antp`）。

| 状态 | 发生端 / 含义 | 大量堆积根因与方向 |
|---|---|---|
| `SYN_SENT` | 客户端发出 `SYN` 未收响应 | 路由不通、对端/中间 `DROP` → 抓包查 `SYN` 重传与防火墙 |
| `ESTABLISHED`（`ESTAB`） | 三次握手完成正常传输 | 正常业务并发或未及时关闭长连接 → 结合端口查业务进程 |
| `TIME_WAIT` | **主动关闭方**发完最后 `ACK` 后等 `2MSL` | 正常防旧包机制；短连接并发高打满临时端口 → 改长连接/连接池（如 Nginx `keepalive`） |
| `CLOSE_WAIT` | **被动关闭方**收 `FIN` 且内核已回 `ACK`，但**进程没调 `close()`** | **99% 是本机应用代码/连接池泄漏 Bug，不是网络问题** → `ss -antp` 看 `users:(...,pid=...,fd=...)` 抓本机进程 |
