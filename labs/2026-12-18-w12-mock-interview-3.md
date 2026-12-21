# W12 综合模拟面试 ③：网络/HA/SELinux、LVM/救援/SSH、Shell/Ansible/Python

- 日期：2026-12-18（Asia/Shanghai）
- 考点：Linux 运维技术综合模拟（补齐前两场未考的最后 4 块高频技术模块）—— `curl` 四路网络排障与 `Keepalived` `VRRP` 协议层级、`HTTPS` `443 ssl` 与 `SELinux` `fcontext` 持久修复、`LVM` `XFS` 在线扩容与 Rocky 10 重置 `root` 密码、`SSH` 密钥权限与 `sshd_config.d` 首个生效、`awk`/`sort`/`uniq -c` 管道与 `crontab`/`systemd timer`、Ansible 幂等/变量优先级/`Vault`+`no_log` 与 Python `HTTPError`/`URLError` 及三态退出码
- 环境：无实机实验（纯对话口述模拟面试 + 现场追问 + 复盘打分；未变更 `node1`/`node2` 运行态）
- 状态：完成（先清账 12-11 D+7 与 12-15 D+3 合并复习 4.5/5、验收模拟面试 ② 遗留 2 项复测，随后完成本场 4 题技术主问与 4 轮现场追问，总分 **38.0/40**，折合 **95/100**）
- 来源：课堂模拟面试对话记录。无实机命令重跑

## 目标

补全前两场模拟面试未覆盖的网络/高可用、`LVM`/救援/`SSH`、Shell/计划任务与 Ansible/Python 自动化四大核心技术模块，查漏补缺并沉淀高分技术排障口径。

## 关键步骤

```bash
# 无实机命令操作（本节先完成 12-11 D+7 与 12-15 D+3 合并复习 4.5/5、抽查模拟面试 ② 遗留项，随后按“2 分钟口袋卡热身 → 单题口述 → 1 句现场追问 → 点评打分”完成全 4 题）
```

## 验证

| 题号 | 考察模块 | 得分 | 核心亮点 | 暴露的缺口 / 改进点 |
|---|---|---|---|---|
| 开场复测 | 模拟面试 ② 遗留 2 项 | 基本通过 | `vmstat` `b` vs `si/so`、Docker `-p` `DNAT`/`docker-proxy` vs K8s `NodePort` 纯内核转发一次全对；`Pending`、`CrashLoopBackOff` 全对 | `ErrImagePull`/`ImagePullBackOff` 词序误写成 `PullImage`，`CreateContainerConfigError` 拼作 `CreateContinerConfigurationError`（已当场纠偏词序与 `Config` 缩写） |
| 第 1 题 | 网络四分流、`Keepalived`/`VRRP`、`HTTPS` 与 `SELinux`（W4/W5/W7） | `8.5/10` | `curl` 四分流、命令对位、无健康检查不漂移、协议号 `112`、`listen 443 ssl`、`semanage fcontext -a`+`restorecon -Rv` vs `chcon` 全中 | ① 误称 `VRRP` 封装在传输层/属传输层协议（实为直接封装在 IP 报文的**网络层 L3** 协议，类比 `ICMP=1`/`OSPF=89`）；② 同网段 `ARP` 找目标主机而非一概找网关 MAC；③ `ausearch -m AVC -ts recent` 误写 `-t` |
| 第 2 题 | `LVM` `XFS` 扩容、Rocky 10 重置 `root` 密码与 `SSH` 加固（W3/W4） | `10.0/10` | 全链路零失误：`lvextend -r -L +500M`、`xfs_growfs`、`XFS` 不可缩容、`init=/bin/bash` → `remount,rw` → `passwd` → `touch /.autorelabel`（`unlabeled_t`）→ `exec /sbin/init`、`SSH` 三层权限与 `05-` 首个生效 | 可选补充：`journalctl -u sshd` 典型英文报错为 `bad ownership or modes`，改后 `sshd -t && systemctl reload sshd` |
| 第 3 题 | Shell 日志管道、`crontab` 三坑、子进程与 `systemd timer`（W5/W7） | `9.5/10` | `awk '{print $9}' ... \| sort \| uniq -c \| sort -rn`、`uniq` 相邻去重、`-n` 数值排序、`crontab` 三坑、管道子进程丢变量、选 `systemd timer` 全对 | ① `Persistent=true` 须首字母大写（`systemd` 键名区分大小写）；② 针对命令输出的 `while read` 补用进程替换 `< <(命令)`；③ `crontab` 日志重定向补全 `2>&1` |
| 第 4 题 | Ansible 幂等/变量/`Vault`+`no_log` 与 Python 异常/三态退出码（W8/W11） | `10.0/10` | 自由字符串保守标 `changed` + `changed_when: false`、`-e` > `roles/*/vars` > `group_vars`、`Vault` + `no_log: true`、`URLError` 吞掉 `401/404`、三态退出码分离业务与监控链路故障全对 | 可选润色：YAML 写法冒号后留空格 `no_log: true`；口述 `URLError` 时顺带点明 `HTTPError` 是其子类 |
| **合计** | **4 大收官技术模块综合评估** | **`38.0/40`** | **纯技术 4 题达 95%，11 周核心技术模块全覆盖闭环** | **修正 `VRRP` L3 层级与同网段 `ARP` 对象，收敛 `ausearch -ts` / `Persistent=true` 写法** |

## 踩坑

- **反驳并厘清“直接封装在 IP 里 ≠ 传输层协议”** → 第 1 题将 `VRRP`（IP 协议号 `112`）误述为“封装在传输层/传输层协议”，用户主动追问质疑“和 TCP/UDP 一样封装在 IP 里为何不是传输层” → 用同属网络层（L3）的 `ICMP`（协议号 `1`）与 `OSPF`（协议号 `89`）作类比，彻底厘清“封装位置 ≠ 所属功能层级”，补上中级网工面试最容易被抓的口径漏洞。

## 卡点 / 没想明白的

1. **`VRRP` 协议层级与 `ARP` 对象精确口径**：
   - `VRRP` 直接封装在 **IP 报文（网络层 / L3）**中，协议号 `112`（类似 `ICMP=1`、`OSPF=89`），**不是传输层协议**、无 `TCP`/`UDP` 端口号，因此 `firewalld` 须按协议放行（`protocol value="vrrp"`）；
   - `No route to host`（约 3 秒）同网段访问时 `ARP` 解析的是**目标主机自身的 `MAC`**，跨网段路由时才解析下一跳网关的 `MAC`。
2. **三处小语法/大小写细节**：
   - `ausearch -m AVC -ts recent` 是 **`-ts`**（time start），不是 `-t`；
   - `systemd timer` 自动补跑字段须首字母大写 **`Persistent=true`**；
   - 规避 `命令 | while read` 子进程丢变量：读文件用 `< 文件`，读命令输出用进程替换 **`< <(命令)`**。

## 面试题（本场 4 题实录与高分定稿）

1. （网络排障 / `Keepalived` / `HTTPS` / `SELinux`）`curl` 报 `Connection refused`、`No route to host`（几毫秒 vs 约 3 秒）、`Connection timed out` 如何分流？`Keepalived` 不配健康检查停 Nginx 会漂移吗，`VRRP` 属于哪一层？`443` 报 `packet length too long` 及 `SELinux` `403` 如何处理？
<details><summary>高分口述要点</summary>

- 四分流：`refused` 查 `ss -lntp`（常见只听 `127.0.0.1`）；`No route` 几毫秒是对端回 `ICMP admin prohibited`（防火墙 **`REJECT`**），查 `firewall-cmd --list-all`；`No route` 约 3 秒是 `ARP` 解析失败（同网段找目标主机 `MAC`、跨网段找网关 `MAC`），查 `ip neigh`；`timed out` 是链路不通或防火墙 **`DROP`**，查防火墙并 `tcpdump -nn`。
- 不配 `vrrp_script`/`track_script` 只停 Nginx，`VIP` 不会漂移；`VRRP` 直接封装在 IP 报文内、协议号 `112`，属**网络层（L3）**协议（类比 `ICMP`/`OSPF`），无 `TCP`/`UDP` 端口，防火墙须按协议放行。
- 追问：`packet length too long` 常见是 `listen 443 ssl;` 漏写 `ssl` 导致回明文；`403` 先区分 `DAC`（`namei -l`）和 `SELinux`（`ausearch -m AVC -ts recent` + `ls -Z`），持久修复用 `semanage fcontext -a` + `restorecon -Rv`（`chcon` 不写规则库，`restorecon` 会还原）。
</details>

2. （`LVM` / 启动救援 / `SSH` 加固）`XFS` 逻辑卷如何在线扩容 `500M`、忘加 `-r` 怎么补救、能否缩容？Rocky 10 忘记 `root` 密码怎么救，漏打标签会怎样？`SSH` 传了公钥仍要密码怎么查，`sshd_config.d` 谁生效？
<details><summary>高分口述要点</summary>

- `lvextend -r -L +500M /dev/datavg/app`；忘加 `-r` 则 `df -h` 不涨，补执行 `xfs_growfs <挂载点>`；`XFS` 不支持缩小。
- `GRUB` 按 `e` 在 `linux` 行尾加 `init=/bin/bash` → `Ctrl+X` → `mount -o remount,rw /` → `passwd` → `touch /.autorelabel` → `exec /sbin/init`；漏做 `/.autorelabel` 会导致 `/etc/shadow` 变成 `unlabeled_t`，重启后被 `SELinux` 拦截致所有用户报密码错误。
- 追问：查服务端权限（`~` 不可他人写、`~/.ssh` `700`、`authorized_keys` `600`）与 `journalctl -u sshd`（`bad ownership or modes`）；`sshd_config.d` **第一个匹配值生效**（`05-` 胜过 `10-` 胜过主配置，与 `systemd` 相反），改完 `sshd -t && systemctl reload sshd`。
</details>

3. （Shell 管道 / `cron` / `systemd timer`）写命令统计 Nginx `access.log`（第 9 列状态码）次数并降序排序，解释 `sort` 与 `-n`；`crontab` 三大坑；`cmd | while read` 丢变量原因与 `systemd timer` 补跑配置？
<details><summary>高分口述要点</summary>

- `awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -nr`；`uniq` 只合并相邻相同行须先 `sort`；`-n` 按数值排，漏了按字典序排会导致 `20` 排在 `100` 前面。
- `crontab` 三坑：① `PATH` 极简不读 `~/.bashrc` 须用绝对路径；② 默认无输出须加 `>> /path/x.log 2>&1`；③ `%` 有特殊含义须转义 `\%`。
- 追问：管道右侧 `while` 跑在子进程里，修改的变量带不回父 Shell，改用 `< 文件` 或 `< <(命令)`；关机错过自动补跑选 `systemd timer`（自带 `journal` 日志与状态），在 `.timer` 配 **`Persistent=true`**（首字母大写）。
</details>

4. （Ansible / Python 运维脚本）Ansible `command`/`shell` 为何总报 `changed` 及改法、变量优先级与 `Vault`+`no_log`；Python `URLError`/`HTTPError` 顺序与 `0/1/2` 三态退出码？
<details><summary>高分口述要点</summary>

- `command`/`shell` 无法判断自由命令是否改动系统，保守标 `changed`，只读探测配 `changed_when: false`；优先级 `-e` > `roles/*/vars/main.yml` > `group_vars/web.yml`；`ansible-vault` 只保磁盘静态密文，运行期须补 **`no_log: true`** 防 `-v` 或报错泄露明文。
- 追问：`HTTPError` 是 `URLError` 子类，`URLError` 写前面会吞掉 `401`/`404` 拿不到状态码；三态退出码（`0` 正常、`1` 业务告警、`2` 脚本/采集链路自身异常）防止监控失明与业务故障混为一谈。
</details>

## 复习记录

起算日是 12-18（模拟面试收官复盘类笔记，薄弱项将直接滚入后续抽查复测）。

- [x] 复测项 1（12-19 开场抽查，2.5/3（合并复习，六题合计 4.0/6）；攻克 `VRRP` 属网络层（L3）与同网段 `ARP` 解析目标主机 `MAC`；扣分点（0.5 分）：Q6 将 `systemd` INI 语法 `Persistent=true` 串味写成 YAML 冒号 `Persistent: true`，另记 `ausearch -m AVC -ts recent`）
- [x] 复测项 2（12-21 开场回查，0.5/1（合并复习，五题合计 3.0/5，不是本篇单独 5 题）；已修正 `systemd` INI `=` 连接符与首字母大写，扣分点（0.5 分）：将 `Persistent=true` 拼写为 `Persistant = true`（`e` 误作 `a`，且标准写法等号两侧不留空格），留待后续抽查收口）
- [x] 复测项 3（12-22 开场收口，1/1（合并复习，六题合计 6.0/6，不是本篇单独 6 题）；彻底攻克拼写与格式细节，一字不差写出 `Persistent=true`，本篇全部复测项正式收口）
