# ops-notes

个人运维知识库：Linux 运维 / RHCSA 学习记录、排障复盘、可复用的 Skill。

> **关于这个仓库怎么来的**：实验环境是两台 Rocky Linux 10 虚拟机（VirtualBox，node1 服务端 / node2 客户端），所有实验和每周考核都由我本人在虚拟机上动手完成。课程由 AI（Claude）按 RHCSA EX200 大纲讲授，笔记由 AI 根据我的终端记录、报错和答题整理成文，所以提交作者大多显示为 Claude。笔记里的「踩坑」都是实验中真实发生过的故障和排查过程。

## 目录

| 目录 | 放什么 | 命名 |
|---|---|---|
| `labs/` | 每次实验一页笔记 | `YYYY-MM-DD-主题.md`，如 `2026-10-12-lvm-extend.md` |
| `troubleshooting/` | 过往排障经历的脱敏复盘 | `主题.md`，如 `l2-loop-remediation.md` |
| `skills/` | 写给 AI 执行的固定流程 | `动作名.md`，如 `lab-wrapup.md` |
| `cheatsheets/` | 每周一页速查表（周测开卷时用） | `weekN-主题.md` |

每个目录下的 `_template.md` 是模板，新建笔记时复制一份。

## 硬规矩

**单位的任何数据都不进这个仓库**：真实主机名、IP、拓扑、配置、截图、账号、内部系统名。
排障复盘只写脱敏后的现象、思路和方法。

## 学习进度（Linux 运维 12 周课程）

| 周 | 日期 | 主题 | 笔记 |
|---|---|---|---|
| W1 | 09-21 | 发行版、man、FHS | [链接](labs/2026-09-21-linux-basics-fhs-man.md) |
| W1 | 09-22 | 文件、inode、链接、find | [链接](labs/2026-09-22-files-inode-links-find.md) |
| W1 | 09-22 | vim | [链接](labs/2026-09-22-vim.md) |
| W1 | 09-26 | 重定向、管道、grep | [链接](labs/2026-09-26-redirect-pipe-grep.md) |
| W1 | 09-27 | sed、awk | [链接](labs/2026-09-27-sed-awk.md) |
| W1 | 09-28 | 第 1 周周测 | [链接](labs/2026-09-28-week1-exam.md) |
| W2 | 10-04 | 用户、组、sudo | [链接](labs/2026-10-04-users-groups-sudo.md) |
| W2 | 10-05 | 权限 | [链接](labs/2026-10-05-permissions.md) |
| W2 | 10-06 | 软件包 | [链接](labs/2026-10-06-packages-dnf-rpm-flatpak.md) |
| W2 | 10-07 | 进程 | [链接](labs/2026-10-07-processes.md) |
| W2 | 10-10 | systemd | [链接](labs/2026-10-10-systemd.md) |
| W2 | 10-11 | 日志 | [链接](labs/2026-10-11-logs-journald-rsyslog-logrotate.md) |
| W2 | 10-12 | 第 2 周周测 | [链接](labs/2026-10-12-week2-exam.md) |
| W3 | 10-13 | 磁盘、分区、文件系统、挂载 | [链接](labs/2026-10-13-disk-partition-fs-mount.md) |
| W3 | 10-16 | LVM | [链接](labs/2026-10-16-lvm.md) |
| W3 | 10-17 | swap、RAID | [链接](labs/2026-10-17-swap-raid.md) |
| W3 | 10-18 | NFS、autofs | [链接](labs/2026-10-18-nfs-autofs.md) |
| W3 | 10-19 | tar 压缩、fstab 紧急救援 | [链接](labs/2026-10-19-tar-and-fstab-rescue.md) |
| W3 | 10-20 | 第 3 周周测（7.8/8） | [链接](labs/2026-10-20-week3-exam.md) |
| W4 | 10-21 | 网络：nmcli、名字解析 | [链接](labs/2026-10-21-networking-nmcli.md) |
| W4 | 10-22 | SSH：密钥登录、sshd 加固、scp/rsync | [链接](labs/2026-10-22-ssh.md) |
| W4 | 10-23 | firewalld | [链接](labs/2026-10-23-firewalld.md) |
| W4 | 10-24 | SELinux（上）：模式、上下文、fcontext | [链接](labs/2026-10-24-selinux-contexts.md) |
| W4 | 10-25 | SELinux（下）：端口、boolean；启动流程与 GRUB | [链接](labs/2026-10-25-selinux-boolean-port-boot.md) |
| W4 | 10-28 | 救援：重置 root 密码、修复无法启动 | [链接](labs/2026-10-28-rescue-root-password.md) |
| W4 | 10-30 | 第 4 周周测 / RHCSA 模拟 ①（闭卷 77%，最终 93%） | [链接](labs/2026-10-30-week4-exam-rhcsa-mock1.md) |
| W5 | 11-02 | shell 脚本（上）：执行方式、引号、参数、退出码、if/test | [链接](labs/2026-11-02-shell-script-basics.md) |
| W5 | 11-03 | shell 脚本（下）：循环、while read、case、函数、巡检脚本 | [链接](labs/2026-11-03-shell-loops-inspect.md) |
| W5 | 11-04 | 计划任务：cron 与 systemd timer | [链接](labs/2026-11-04-cron-systemd-timer.md) |
| W5 | 11-05 | 排障（一）：CPU、内存、负载 | [链接](labs/2026-11-05-troubleshoot-cpu-mem-load.md) |
| W5 | 11-06 | 排障（二）：磁盘满、inode、删了不释放、iostat | [链接](labs/2026-11-06-troubleshoot-disk.md) |
| W5 | 11-07 | 排障（三）：网站打不开——服务、端口、防火墙、SELinux、网络 | [链接](labs/2026-11-07-troubleshoot-service-network.md) |
| W5 | 11-08 | 小测与模拟面试复盘（A1–A4） | [链接](labs/2026-11-08-quiz-mock-review.md) |
| W6 | 11-09 | Nginx（一）：进程模型，新建 server 并逐层打通外部访问 | [链接](labs/2026-11-09-nginx-process-server-layers.md) |
| W6 | 11-09 | Nginx（二）：location 匹配规则与重启持久性验证（B1-3） | [链接](labs/2026-11-09-nginx-location.md) |
| W6 | 11-09 | Nginx（三）：反向代理 proxy_pass 与 URI 改写（B1-4） | [链接](labs/2026-11-09-nginx-proxy-pass.md) |
| W6 | 11-10 | Nginx（四）：反代传递客户端信息与 upstream 负载均衡（B1-5） | [链接](labs/2026-11-10-nginx-proxy-headers-upstream.md) |
| W6 | 11-11 | MySQL 第一课：安装、连接方式、账号与远程访问（B2-1） | [链接](labs/2026-11-11-mysql-install-connect-accounts.md) |
| W6 | 11-13 | MySQL 第二课：mysqldump 备份恢复 + binlog 时间点恢复（B2-2） | [链接](labs/2026-11-13-mysql-backup-restore.md) |
| W6 | 11-14 | MySQL 第三课：GTID 主从复制搭建与只读验证（B2-3） | [链接](labs/2026-11-14-mysql-replication.md) |
| W6 | 11-15 | MySQL 第四课：慢查询、PROCESSLIST、EXPLAIN 与主从报错处理（B2-4） | [链接](labs/2026-11-15-mysql-slow-explain-repl-errors.md) |
| W7 | 11-16 | LNMP 第一课：PHP-FPM、Nginx FastCGI、权限与 SELinux 部署 WordPress，502 演练（B3-1） | [链接](labs/2026-11-16-lnmp-wordpress.md) |
| W7 | 11-17 | Nginx HTTPS：openssl 自签证书、443 ssl、HTTP→HTTPS 301 跳转，SELinux 403 排障（B3-2） | [链接](labs/2026-11-17-nginx-https.md) |
| W7 | 11-18 | Nginx access log：字段拆分与状态码汇总脚本 | [链接](labs/2026-11-18-nginx-access-log-summary.md) |
| W7 | 11-18 | Keepalived：VRRP 浮动 IP（HA 基础，无健康检查） | [链接](labs/2026-11-18-keepalived-ha-vip.md) |
| W7 | 11-19 | Keepalived：Nginx 健康检查、自动切换与恢复抢占 | [链接](labs/2026-11-19-keepalived-nginx-healthcheck.md) |
| W7 | 11-20 | HA 正常重启验证，RHCSA 模拟②分段（用户组/SGID、Nginx location、日志、journal、防火墙） | [链接](labs/2026-11-20-ha-reboot-rhcsa-mock2.md) |
| W7 | 11-20 | ACL 基础：setfacl、mask、有效权限（模拟题撤出闭卷） | [链接](labs/2026-11-20-acl-basics.md) |
| W7 | 11-21 | 默认 ACL：只套到新建的文件和目录 | [链接](labs/2026-11-21-acl-default.md) |
| W7 | 11-21 | 只读诊断：本机、固定 IP、VIP 与 keepalived 的正常状态 | [链接](labs/2026-11-21-readonly-diagnose-ha.md) |
| W7 | 11-21 | find：-type、-user、-name，无匹配时退出码仍可为 0 | [链接](labs/2026-11-21-find-type-user-name.md) |
| W9 | 11-22 | Prometheus 首课：node1 本地 Prometheus 与 node_exporter | [链接](labs/2026-11-22-prometheus-node-exporter.md) |
| W9 | 11-22 | Grafana 基础：3000、数据源 9090、可用内存面板（监控模块未全部完成） | [链接](labs/2026-11-22-grafana-prometheus-dashboard.md) |
| W9 | 11-23 | Prometheus 告警规则：Inactive / Pending / Firing，未配通知 | [链接](labs/2026-11-23-prometheus-alert-rules.md) |
| W9 | 11-23 | Alertmanager 基础：本机接收，无对外通知 | [链接](labs/2026-11-23-alertmanager-basics.md) |
| W9 | 11-23 | Alertmanager 静默：匹配、提前结束、恢复采集器 | [链接](labs/2026-11-23-alertmanager-silence.md) |
| W9 | 11-23 | Alertmanager 分组：3 条测试告警分成 2 组，未测通知 | [链接](labs/2026-11-23-alertmanager-grouping.md) |
| W9 | 11-24 | Prometheus 跨机采集 node2：CRB/EPEL、富规则、SIGHUP 热重载、单节点告警 | [链接](labs/2026-11-24-prometheus-scrape-node2.md) |
| W9 | 11-25 | Alertmanager Webhook 真实通知（firing/resolved）与 inhibit_rules 抑制 | [链接](labs/2026-11-25-alertmanager-webhook-inhibit.md) |
| W9 | 11-26 | Nginx Exporter：stub_status（127.0.0.1:8008）、二进制托管（9113）、rate() QPS 与 up/nginx_up 边界 | [链接](labs/2026-11-26-nginx-prometheus-exporter.md) |
| W9 | 11-27 | MySQL Exporter：v0.21.0 二进制托管（9104）、最小权限与 0600 凭据隔离、rate() 与 up/mysql_up 边界 | [链接](labs/2026-11-27-mysql-prometheus-exporter.md) |
| W9 | 11-28 | W9 监控闭环收尾：Nginx/MySQL 双层告警、Grafana 四面板整合与整机重启持久性验收 | [链接](labs/2026-11-28-w9-monitoring-closure-alerts-grafana-reboot.md) |
| W8 | 11-29 | Docker 环境准备与基础实操（Rocky 10 原生 `nftables` 后端、Namespace/cgroup、生命周期与跨机 DNAT 映射） | [链接](labs/2026-11-29-docker-install-basics.md) |
| W8 | 11-30 | Dockerfile 分层缓存、Volume/Bind Mount 持久化对照与自定义网络 DNS（`127.0.0.11`） | [链接](labs/2026-11-30-dockerfile-volumes-networks.md) |
| W8 | 12-01 | Docker Compose 多容器编排：`compose.yaml`、`.env`、`healthcheck` 依赖就绪、`down` vs `down -v` | [链接](labs/2026-12-01-docker-compose.md) |
| W8 | 12-02 | Ansible（一）：架构、`ansible.cfg`、Inventory 分组、`Ad-Hoc` 与 Playbook / Handlers 实战 | [链接](labs/2026-12-02-ansible-inventory-playbook.md) |
| W8 | 12-03 | Ansible（二）：`group_vars`/`host_vars`、`-e` 优先级、`loop`/`register`/`when`、Vault/`no_log` 与 Roles | [链接](labs/2026-12-03-ansible-vars-flow-vault-roles.md) |
| W8 | 12-04 | W8 综合复盘验收：Ansible 联动 Compose 与 `node2` 整机重启持久性 | [链接](labs/2026-12-04-w8-closure-ansible-compose-reboot.md) |
| W10 | 12-05 | 轻量 K8s（k3s）（一）：核心架构、Rocky 10 适配安装、`KUBECONFIG` 隔离与首个 `Pod` 实战 | [链接](labs/2026-12-05-k3s-architecture-install-first-pod.md) |
| W10 | 12-06 | 轻量 K8s（k3s）（二）：`Deployment` 滚动更新/回滚与 `Service`（`ClusterIP` / `NodePort` / `CoreDNS`） | [链接](labs/2026-12-06-k3s-deployment-service.md) |
| W10 | 12-08 | 轻量 K8s（k3s）（三）：`ConfigMap` / `Secret`、就绪与存活探针及 Pod 典型故障排查 | [链接](labs/2026-12-08-k3s-configmap-secret-probes-troubleshoot.md) |
| W10 | 12-08 | 轻量 K8s（k3s）（四）：`Ingress` 七层路由、`Traefik` 避让宿主机端口与 `TLS` 终结 | [链接](labs/2026-12-08-k3s-ingress-traefik.md) |
| W10 | 12-09 | 轻量 K8s（k3s）（五）：存储持久化（`PV`/`PVC`/`StorageClass`/`local-path`）、`containerd` 代理排障与全链路重启验收 | [链接](labs/2026-12-09-k3s-pvc-storage-closure.md) |
| W11 | 12-10 | CI/CD 核心概念与流水线实战（一）：`CI`/`CD` 概念、GitHub Actions 门禁（`shellcheck` + 冒烟测试）、`Git SHA` 推 `GHCR` 与 `node2` 拉取验证 | [链接](labs/2026-12-10-cicd-github-actions-ghcr.md) |
| W11 | 12-11 | CI/CD 核心概念与流水线实战（二）：`Environment` 审批发版、`node1` Ansible Pull 联动 `node2` K3s、零中断自动回滚与 `git revert` | [链接](labs/2026-12-11-cicd-cd-ansible-k3s-rollback.md) |
| W11 | 12-12 | 补短板（一）：`Redis 8.12` 部署配置、持久化（`RDB`/`AOF`）、`maxmemory` 淘汰与大 Key/慢日志排障 | [链接](labs/2026-12-12-redis-config-persistence-troubleshoot.md) |
| W11 | 12-13 | 补短板（二）：`Python` 运维实用脚本（`HTTP API`、`JSON` 解析、三态退出码与 `Webhook` 推送） | [链接](labs/2026-12-13-python-ops-http-json-alert.md) |
| W11 | 12-15 | 补短板（三）：私有环境 ↔ 公有云组件对照（阿里云/`AWS`/腾讯云）& `ELK`/`Loki` 与 `MQ` 面试口径 | [链接](labs/2026-12-15-cloud-elk-mq-concepts.md) |
| W12 | 12-16 | W12 综合模拟面试 ①（40.0/50）：Linux 磁盘排障、Nginx 502、MySQL 主从/恢复、Prometheus 告警与真实项目深挖 | [链接](labs/2026-12-16-w12-mock-interview-1.md) |
| W12 | 12-17 | W12 综合模拟面试 ②（46.5/50）：Linux 性能/OOM、Docker/Compose、K8s 排障与 ConfigMap、Redis 与 CI/CD 回滚/云上选型 | [链接](labs/2026-12-17-w12-mock-interview-2.md) |
| W12 | 12-18 | W12 综合模拟面试 ③（38.0/40）：网络/HA/SELinux、LVM/救援/SSH、Shell/Ansible/Python | [链接](labs/2026-12-18-w12-mock-interview-3.md) |
| W12 | 12-19 | W12 纯技术拔高专题（一）：Linux `tcpdump` 抓包实战（`REJECT`/`RST`/`DROP`/`.pcap`）与 TCP 状态机（`TIME_WAIT`/`CLOSE_WAIT`）排障 | [链接](labs/2026-12-19-tcpdump-tcp-states.md) |
| W12 | 12-20 | W12 纯技术拔高专题（二）：`strace` 系统调用追踪与文件描述符上限（`EMFILE` / `ulimit` vs `systemd` `LimitNOFILE`） | [链接](labs/2026-12-20-strace-fd-limitnofile.md) |
| W12 | 12-21 | W12 纯技术拔高专题（三）：`systemd` 与 `cgroup v2` 资源硬隔离（`MemoryMax`/`CPUQuota`）、局部 `OOM`（`CONSTRAINT_MEMCG`）与重启限频熔断 | [链接](labs/2026-12-21-systemd-cgroupv2-oom-cpuquota.md) |
| W12 | 12-22 | W12 纯技术拔高专题（四）：Linux 内核参数调优（`sysctl`）与 `TCP` 全连接队列溢出排障（`ss -lnt`/`nstat -az`/`somaxconn` 截断与 `/etc/sysctl.d/`） | [链接](labs/2026-12-22-sysctl-tcp-listen-queue.md) |

## 后期课程路线调整（W8–W12）

> 结合宿主机 16GB 内存实验条件与实际运维重点，对原 W8–W12 模块做实战化重组，聚焦高频生产技能：

| 阶段 | 时间 | 核心模块与交付物 | 状态 |
|---|---|---|---|
| **W9 续** | 11-24 ~ 11-29 | 监控闭环：Prometheus 跨机采集 `node2`、Alertmanager 真实通知与抑制、Nginx/MySQL Exporter、业务告警与 Grafana/重启验收 | 已完成 |
| **W8 补齐** | 11-30 ~ 12-06 | Docker 容器实战（Dockerfile / 网络 / 卷 / Compose）+ Ansible Inventory 与 Playbook | 已完成（5 门核心课 + `12-04` 综合复盘实战与 `node2` 重启持久性验收全部通过） |
| **W10–W11** | 12-07 ~ 12-15 | 轻量 K8s（k3s，单/双节点各配 ≥2GB 内存，做 Deployment/Service/Ingress/Pod 排障）+ CI/CD 核心概念与流水线；补齐 Redis、Python 运维脚本与公有云/ELK/MQ 知识对照 | 已完成（W10 轻量 K8s 全部 5 课、W11 CI/CD 全部 2 课及 Redis/Python/云上对照全部 3 课已完成，`troubleshooting/l2-loop-remediation.md` 已沉淀） |
| **W12** | 12-16 ~ 12-22（新课暂停） | 综合技术模拟复盘、专项排障拔高与尾期 `D+1/D+3/D+7` 间隔复习清账 | 每日新课已暂停（12-23 起触发距合同到期 ≤ 30 天阶段熔断）：已完成三场全覆盖技术模拟复盘 ① `40.0/50`、② `46.5/50`、③ `38.0/40` 及 4 节专项排障拔高课（`12-19` ~ `12-22`）；常规 `D+1/D+3/D+7` 清账已于 `12-29` 全部走完（`12-22` `D+7` 得 `2.0/5`，3 处失分点转面前面向高频的轻量抽测） |

## 补缺口小课：RAID 与虚拟化

RHCSA 大纲不覆盖、但运维面试常问的两块，课外单独学习，下面是两次动手实验的完整报告。

| 日期 | 实验 | 报告 |
|---|---|---|
| 10-22 | mdadm 搭建 RAID 5 + 热备盘，模拟坏盘、自动重建、换盘 | [链接](labs/2026-10-22-raid5-mdadm-hotspare.md) |
| 11-04 | KVM/libvirt：嵌套虚拟化失败排查（Hyper-V 独占 AMD-V）与 TCG 方案 | [链接](labs/2026-11-04-kvm-libvirt-tcg.md) |

速查表：[W1 命令行与文本处理](cheatsheets/week1-cli-text.md) · [W2 系统管理](cheatsheets/week2-sysadmin.md) · [W3 存储](cheatsheets/week3-storage.md) · [W4 网络与安全](cheatsheets/week4-network-security.md) · [W5 脚本与计划任务](cheatsheets/week5-scripts-scheduling.md) · [W6 Nginx](cheatsheets/week6-nginx.md) · [W6 MySQL](cheatsheets/week6-mysql.md) · [W7 LNMP](cheatsheets/week7-lnmp.md) · [W8 Docker 与 Ansible](cheatsheets/week8-docker-ansible.md) · [W9 Prometheus](cheatsheets/week9-prometheus.md) · [W10 轻量 K8s（k3s）](cheatsheets/week10-k3s.md) · [W11 CI/CD](cheatsheets/week11-cicd.md) · [W12 专项排障深化](cheatsheets/week12-troubleshoot-deepdive.md)

## 日常用法

1. 做完实验 → 把终端记录交给 AI，按 `skills/lab-wrapup.md` 整理成笔记
2. 笔记里的面试题按 D+1 / D+3 / D+7 自测，在笔记底部的复习记录打勾
3. 同一件事做第二遍 → 考虑写成新的 Skill
