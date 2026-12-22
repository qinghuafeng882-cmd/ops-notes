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

## Linux `strace` 系统调用追踪与文件句柄上限（12-20，`node1`）

> 两种用法：① 拉起新命令全程追踪 `strace [选项] <命令>`；② 附着运行中进程 `sudo strace [选项] -p <PID>`（断开后目标进程照常运行）。**生产红线**：基于内核 `ptrace` 逐条拦截会显著拖慢进程，高并发线上进程禁长时间裸跑。

| 参数 / 写法 | 作用与排障要点 |
|---|---|
| `-p <PID>` | 附着正在运行的进程查“假死/卡住”（可配 `timeout 2` 防忘断开） |
| `-f` | 跟随追踪子进程与线程（多进程/多线程服务必加） |
| `-e trace=<集合>` | 仅过滤指定调用或类别（如 `openat`、`network`、`file`），降噪降开销 |
| `-T` | 每行末尾打印该次调用在内核耗时（单位秒；`1s = 10³ms = 10⁶μs = 10⁹ns`） |
| `-c` | 结束后打印调用次数、耗时、报错汇总表（替代实时刷屏） |
| `-s <N>` | 拉长字符串显示上限（默认 32 字符，防路径或报错被截断） |
| `-o /tmp/x.log` | 输出写文件，避免与目标命令 `stderr` 报错文字交错 |

- **高频内核错误码实证**：`ENOENT`（文件/目录不存在）、`EINPROGRESS`（非阻塞套接字 `connect()` 进行中；真实拒连 `ECONNREFUSED` 在后续 `getsockopt(..., SO_ERROR)` 中返回）、`EMFILE`（`Errno 24`，`Too many open files`）。
- **文件描述符（`FD`）三层上限**：系统总上限 `/proc/sys/fs/file-max`（现代内核默认 `9223372036854775807`）> 进程 `Hard Limit`（普通用户只可降）≥ 进程 `Soft Limit`（实际触发 `EMFILE` 阈值）。启动固定占 `FD 0/1/2`（`stdin`/`stdout`/`stderr`），业务句柄从 `3` 起编。
- **高频坑：`limits.conf` 对 `systemd` 服务无效**：
  - 交互式 Shell 经 `PAM` 读取 `/etc/security/limits.conf`，用 `ulimit -Sn` / `ulimit -Hn` 查看与临调（子 Shell `( ulimit -Sn 32; ... )` 不污染外层）。
  - `systemd` 服务由 `PID 1` 直接拉起不走 `PAM`，彻底忽略 `limits.conf`；须用 `sudo systemctl edit <服务>` 写 `[Service]` 下 `LimitNOFILE=<值>` 或 `LimitNOFILE=<软>:<硬>`（临时验证可用 `systemd-run -p LimitNOFILE=4096:65536`），真实生效值**只认 `/proc/<PID>/limits`**。
- **真实句柄统计铁律**：统计 **`/proc/<PID>/fd`** 条目数；严禁直接用 `lsof -p <PID> | wc -l`（含 `cwd`/`rtd`/`txt`/`mem` 共享库，不计入 `nofile`，会导致严重虚高）。

## `systemd` 与 `cgroup v2` 资源硬隔离、局部 `OOM` 与限频熔断（12-21，`node1`）

> 验证统一层级：`findmnt -no FSTYPE /sys/fs/cgroup`（`cgroup2`）。Docker `--memory`/`--cpus` 与 K8s `resources.limits` 底层均依赖 `cgroup v2`。

| `systemd` 指令 | 底层 `cgroup v2` 文件 | 含义与超限行为 | 工程取舍 |
|---|---|---|---|
| `MemoryHigh=` | `memory.high` | 内存**软上限**（强力回收并拖慢进程，不直接 OOM） | 官方推荐第一道缓冲防线 |
| `MemoryMax=` | `memory.max` | 内存**硬上限**（回收无果即触发组内局部 `OOM killer`） | 防单服务泄漏拖垮整机 |
| `MemorySwapMax=` | `memory.swap.max` | 组内 Swap 上限；设 `0` 禁止换页 | 延迟敏感服务（Redis/DB）或 OOM 复现常设 `0`，防换页拖慢磁盘 I/O |
| `CPUQuota=` | `cpu.max` | 按单核 `100%` 计的 CPU 硬配额（`20%`=0.2 核，`200%`=2 核） | `cpu` 控制器按需启用，配额生效后生成 `cpu.max`（`<配额μs> <周期μs>`，如 `20000 100000`） |
| `OOMPolicy=` | systemd 单元策略 | 组内进程 OOM 后的动作：`continue`（默认）/`stop`/`kill` | 多进程服务设 `kill` 可防半死不活僵尸态 |

- **局部 `OOM` 内核取证铁律**：整机 `free -h` `available` 充裕仍可能发生局部 OOM；应用无退出日志因内核直接发 **`SIGKILL`（`9` 号信号，容器退出码 `137`）**无法捕获。查 `sudo journalctl -k | grep -i -E 'oom|killed|constraint|memory cgroup'`：
  - `constraint=CONSTRAINT_MEMCG`（局部 cgroup 超限）vs `CONSTRAINT_NONE`（整机物理内存耗尽）；
  - `oom_memcg=` 直接指明撞墙单元/容器路径；耗内存看 **`anon-rss`** 而非 `total-vm`；进程优先级调整值见 `/proc/<PID>/oom_score_adj`（`-1000` 豁免）。
- **CPU 节流（Throttling）排查**：查看 `/sys/fs/cgroup/.../cpu.stat` 中 **`nr_periods`**（调度周期总数，`nr` = `number of`）、**`nr_throttled`**（被强制限流周期数）与 **`throttled_usec`**（累计挂起微秒数），用于定位平均 CPU 不高但接口 **`P99`**（第 99 百分位延迟）周期性卡顿。
- **崩溃自愈限频熔断（防重启风暴）**：
  - 真实 `.service` 单元中 `StartLimitIntervalSec=` 与 `StartLimitBurst=` 写在 **`[Unit]`** 段，`Restart=on-failure` 与 `RestartSec=` 写在 **`[Service]`** 段（`systemd-run -p` 临时演练可直接传）；
  - 触发熔断时日志见 `Start request repeated too quickly.`（新版 `systemd` 自动重启熔断后 `Result` 保留原始根因如 `exit-code`）；修好后须执行 **`sudo systemctl reset-failed <服务>`** 清零失败与限频计数器。

## Linux 内核参数调优（`sysctl`）与 `TCP` 全连接队列排障（12-22，`node1`）

> 底层映射：`sysctl` 参数把 `.` 换成 `/` 即 `/proc/sys/` 对应文件（如 `vm.swappiness` ↔ `/proc/sys/vm/swappiness`）。

| 命令 / 指标 / 参数 | 作用与排障要点 |
|---|---|
| `ss -lnt`（`LISTEN` 态） | `Recv-Q` = 当前全连接队列排队等 `accept()` 的**连接数**；`Send-Q` = 全连接队列最大容量 `min(应用 listen(backlog), net.core.somaxconn)`（区别于 `ESTAB` 态 `Recv-Q` 为待 `read()` **字节数**） |
| `nstat -az \| grep -E 'TcpExtListenOverflows\|TcpExtListenDrops'` | `-a` 看开机累计绝对值（默认看增量），`-z` 打印值为 `0` 的计数器防 `grep` 搜空；`TcpExt` = `/proc/net/netstat` 扩展统计 |
| `TcpExtListenOverflows` vs `TcpExtListenDrops` | `Overflows` 专计全连接队列溢出；`Drops` 为监听态总丢弃超集（`Drops >= Overflows`）。两者**同步涨** = 全连接队列溢出；仅 `Drops` 涨 = 内存不足等其他监听异常 |
| `net.core.somaxconn` | 全连接队列系统级天花板（Rocky 10 默认 `4096`）。**木桶短板**：Nginx 默认 `backlog=511`、`sshd=128`，内核与业务须配合调大；**且仅对新调用 `listen()` 的监听套接字生效**，已运行服务须重启/重监听 |
| `net.ipv4.tcp_max_syn_backlog` | 半连接队列（`SYN Queue`）上限（`node1` 默认 `128`），高并发须与 `somaxconn` 配合调大 |
| `net.ipv4.tcp_abort_on_overflow` | 全连接队列在第 3 步 `ACK` 溢出时的动作：`0`（默认）静默丢第 3 步 `ACK` 致客户端卡顿重试；`1` 立刻回 `RST` 报 `Connection reset by peer` |
| `net.ipv4.ip_local_port_range` / `tcp_tw_reuse` | 主动建连临时源端口范围（默认 `32768 60999`）；`tcp_tw_reuse` 现代内核默认 `2`（仅 `loopback` 复用，`1` 全局启用，`0` 禁用） |
| `vm.swappiness` | 匿名页换出到 `Swap` 积极程度（默认 `60`，数据库/缓存常调低如 `1`/`10`） |
| `sudo sysctl -w k=v` vs `/etc/sysctl.d/99-*.conf` + `sudo sysctl --system` | `-w` 临时改内存（重启失效）；持久化写 `/etc/sysctl.d/` 并用 `--system` 按目录顺序全量重载（`/usr/lib/sysctl.d/` → `/etc/sysctl.d/` → `/etc/sysctl.conf`，后覆盖前，老 `/etc/sysctl.conf` 建议留空；删文件后需显式 `sysctl -w` 恢复内存值） |

- **两个底层实证细节**：① 内核判满为严格大于（`sk_ack_backlog > sk_max_ack_backlog`），故 `Send-Q=2` 时 `Recv-Q` 可达 `3`；② 全连接队列已满时，新来的第 1 步 `SYN` 在 `tcp_conn_request` 阶段即被直接丢弃（客户端卡 `SYN-SENT`）并累加 `ListenOverflows`/`ListenDrops`。
- **`accept()` vs `read()`**：`accept()` 操作监听套接字，从全连接队列取新连接并分配新 `FD`（消费 `LISTEN Recv-Q`）；`read()`/`recv()` 操作具体已建连套接字，读走客户端发来的字节数据（消费 `ESTAB Recv-Q`）。
