# Docker 环境准备、Rocky 10 原生 nftables 适配与容器基础实操

- 日期：2026-11-29（Asia/Shanghai）
- 考点：运维扩展 —— Docker CE 安装、`nftables+firewalld` 后端适配、Namespace/cgroup 原理、容器生命周期与端口映射 DNAT 实测。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox），`node1`（192.168.56.11，可用内存 616Mi，作资源对照与跨机 `curl` 客户机）、`node2`（192.168.56.12，可用内存 862Mi / Swap 0B，Docker CE 29.10.1 / containerd.io 2.4.2 / docker-compose-plugin 5.8.1），用户 `fqh`
- 状态：完成（`node2` 完成 Docker CE 安装、`nftables` 原生后端启动、镜像拉取、`alpine`/`nginx:alpine` 生命周期、Namespace 隔离、SELinux `spc_t` 对照与 DNAT 规则验证并清理容器；未做 Dockerfile、自定义网络、数据卷、Compose 及 `node2` 整机重启持久性验收）
- 来源：课堂终端记录。归档时没有重跑

## 目标

对比 `node1`/`node2` 资源后在 `node2` 安装 Docker CE 29.10.1，解决 Rocky 10 默认移除 `iptables-nft` 导致的启动报错，并实证容器镜像分层、生命周期（`PID 1`）、Namespace 隔离与端口映射底层转发规则。

## 关键概念

- **选机与包名分工**：`node1` 跑着全套 LNMP 与监控栈（仅剩 `616Mi` 可用内存），`node2` 余量更足（`862Mi` 可用，Swap `0B`），两台均无预装 `podman`/`runc` 冲突包，因此将 Docker 装在 `node2`。`CE` 为 Community Edition（社区版）；核心包为 `docker-ce`（`dockerd` 守护进程）、`docker-ce-cli`（`docker` 客户端）、`containerd.io`（容器运行时与 `runc`）、`docker-buildx-plugin`、`docker-compose-plugin`；依赖自动拉入 `container-selinux` 与 `tar`，弱依赖 `docker-ce-rootless-extras`。
- **容器 vs 虚拟机与内核底座**：容器与宿主机**共享同一个 Linux 内核**（容器日志里 `OS: Linux 6.12.0-...el10_2` 读的是宿主机内核，镜像仅提供如 `Alpine Linux v3.24` 的用户态文件与库）。主要依靠：**Namespace**（进程 `PID`、网络 `NET` 等视野隔离）、**cgroup**（Control Group，CPU/内存资源限额）和 **OverlayFS**（多层只读镜像复用 + 顶部可写层）。
- **组件调用链与安全边界**：`docker` CLI → `/var/run/docker.sock`（`root:docker 0660`）→ `dockerd` → `containerd` → `containerd-shim-runc-v2`（垫片进程，`PPID=1`）→ `runc` 拉起容器 `PID 1`。把普通用户加入 `docker` 组在安全上几乎等价于给宿主机 `root` 权限，本课保留使用 `sudo docker`。
- **Rocky Linux 10 + Docker 29 `nftables` 后端**：Rocky 10 默认使用 `FirewallBackend=nftables` 且未安装 `iptables-nft`，`dockerd` 默认调 `firewalld` 建 `ipv4` 链会报错。在 `/etc/docker/daemon.json` 配 `"firewall-backend": "nftables"` 后需**显式**配置 `net.ipv4.ip_forward = 1`（`nftables` 后端不会自动打开内核转发）。
- **容器生命周期与 `PID 1`**：容器只绑定内部前台主进程 `PID 1`，主进程退出容器即停为 `Exited`；所以容器内 Nginx 必须带 `-g "daemon off;"` 留守前台。
- **端口映射与跨机暴露**：每个容器都有独立 `NET` 命名空间、私网 IP（如 `172.17.0.2/16`）和独立 `1～65535` 端口表，多容器内部可同时听 `80`，只需错开宿主机映射端口（`-p 宿主机端口:容器端口`）。Docker 会在 `table ip docker-bridges` 自动生成 DNAT（入站映射）与 MASQUERADE（出网伪装），即使 `firewalld` 未放行 `8080/tcp`，`-p 8080:80` 依然对外部开放。
- **SELinux 对照与基础命令区分**：Docker CE 默认未启用 `"selinux-enabled": true`，容器内 Nginx 运行在无限制的 `spc_t` 域（对比宿主机 Nginx 为 `httpd_t`）；`sysctl --system` 是把配置文件加载写入内核并回显，纯查看运行时值用 `sysctl net.ipv4.ip_forward`；`getent hosts` 按 NSS 配置链查库。

## 关键步骤

```bash
# —— node1 与 node2 并行体检资源与容器冲突包 ——
grep -E '^(PRETTY_NAME|VERSION_ID)=' /etc/os-release
free -h
df -h / /var
rpm -qa | grep -E 'podman|docker|runc|containerd|buildah' || echo "no-container-pkgs"
# node1: Rocky 10.2，available 616Mi，Swap 50Mi/4.0Gi，/ 剩 20G，no-container-pkgs
# node2: Rocky 10.2，available 862Mi，Swap 0B/2.0Gi，/ 剩 14G，no-container-pkgs
```

```bash
# —— node2 添加 Docker 官方 RHEL 10 仓库并安装 8 个包 ——
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
dnf repolist enabled
dnf list --available docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
# 8 包（含 container-selinux、tar 与弱依赖 docker-ce-rootless-extras），下载 104M / 安装 389M，导入 GPG 0x621E9F35
```

```bash
# —— 检查配置与单元、首次启动遇错并排查防火墙底座 ——
rpm -qc docker-ce containerd.io                 # /etc/containerd/config.toml
systemctl cat docker.service docker.socket
sudo systemctl enable --now docker.service     # 失败退出
systemctl is-active docker.service containerd.service   # failed / active
ls -l /var/run/docker.sock                     # srw-rw----. 1 root docker
docker ps                                      # permission denied
sudo journalctl -u docker.service -n 10 --no-pager
# failed to create NAT chain DOCKER: COMMAND_FAILED: INVALID_IPV: 'ipv4' is not a valid backend or is unavailable

rpm -qa | grep -E 'iptables|nftables|firewalld'         # 仅 iptables-libs，无 iptables-nft
sudo grep -E '^FirewallBackend' /etc/firewalld/firewalld.conf   # FirewallBackend=nftables
sysctl net.ipv4.ip_forward                     # net.ipv4.ip_forward = 0
dnf list --available 'iptables*' || true       # appstream 有 iptables-nft，系统默认未装
```

```bash
# —— 配置 Docker 29 原生 nftables 后端与内核转发，清锁后启动 ——
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json >/dev/null << 'EOF'
{
  "firewall-backend": "nftables"
}
EOF

echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-docker-ipforward.conf
sudo sysctl --system | grep ip_forward         # 写入并回显 net.ipv4.ip_forward = 1

sudo systemctl reset-failed docker.service
sudo systemctl start docker.service
systemctl is-active docker.service             # active
sudo docker info | grep -iE 'Server Version|Storage Driver|Cgroup Driver|Docker Root Dir|Firewall'
# Server Version: 29.10.1 / Storage Driver: overlayfs / Cgroup Driver: systemd
# Docker Root Dir: /var/lib/docker / Firewall Backend: nftables+firewalld
sudo nft list tables                           # inet firewalld、ip docker-bridges、ip6 docker-bridges
```

```bash
# —— 验证网桥、第一个测试容器与容器随 PID 1 退出 ——
sysctl net.ipv4.ip_forward                     # 1
ip -br addr show docker0                       # docker0 DOWN 172.17.0.1/16
sudo docker network ls                         # bridge / host / none
sudo docker run --rm hello-world               # 成功拉取并输出 Hello from Docker! 后自动删除容器

sudo docker images                             # hello-world:latest 仍保留在本地
sudo docker run --name test-exit alpine echo "hello container"
sudo docker ps                                 # 空
sudo docker ps -a                              # test-exit 状态 Exited (0)
sudo docker rm test-exit
sudo ss -lntp                                  # node2 的 80 与 8088 已被宿主机 nginx 占用，8080 空闲
```

```bash
# —— 后台运行 nginx:alpine，对比双视角 PID、SELinux 域、容器网络与跨机访问 ——
sudo docker run -d --name web01 -p 8080:80 nginx:alpine
# 拉取时出现 881fc932939e: Already exists（复用 alpine 已有只读层）
sudo docker ps                                 # 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
ip -br addr show docker0                       # 状态变为 UP
curl -sS -I http://localhost:8080 | head -n 5  # HTTP/1.1 200 OK (nginx/1.31.10)
sudo docker logs web01 | tail -n 10            # OS: Linux 6.12.0-211.16.1.el10_2.0.1.x86_64；来访 IP 172.17.0.1

sudo docker top web01                          # 宿主机 PID: master=8084(PPID 8060), workers=8142/8143
sudo docker exec web01 ps                      # 容器内 PID: master=1, workers=29/30
ps -fp 8060                                    # /usr/bin/containerd-shim-runc-v2 (PPID=1)
ps -efZ | grep -E '8084|1083'                  # 宿主机 nginx 为 httpd_t，容器 nginx 为 spc_t
sudo docker exec web01 sh -c 'grep PRETTY_NAME /etc/os-release; ip -br addr; getent hosts download.docker.com'
# PRETTY_NAME="Alpine Linux v3.24"；BusyBox ip 不支持 -br；DNS 返回 198.18.0.172

# node1 跨机直连测试：
curl -sS -I --connect-timeout 3 http://192.168.56.12:8080 | head -n 5   # HTTP/1.1 200 OK
```

```bash
# —— 查验容器私网 IP、nftables DNAT/MASQUERADE 规则与生命周期清理 ——
sudo docker exec web01 ip addr show eth0       # inet 172.17.0.2/16
sudo nft list table ip docker-bridges
# nat-prerouting-and-output: tcp dport 8080 ... dnat to 172.17.0.2:80 (packets 1 bytes 60)
# nat-postrouting-out__docker0: ip saddr 172.17.0.0/16 ... masquerade (packets 9 bytes 585)
# raw-PREROUTING: ip daddr 172.17.0.2 iifname != "docker0" drop

sudo docker stop web01
sudo docker ps -a                              # Exited (0)
sudo docker start web01
sudo docker rm -f web01
sudo docker ps -a                              # 已清空
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| Docker CE 安装与依赖 | `dnf install ...` | EL10 8 个包正常安装并验签 | ✅ `29.10.1` |
| 原生 `nftables` 后端启动 | `systemctl is-active docker`、`docker info`、`nft list tables` | `active`、`nftables+firewalld`、生成 `ip docker-bridges` | ✅ |
| 镜像与 `PID 1` 生命周期 | `hello-world`、`test-exit` `ps`/`ps -a`、`stop`/`start`/`rm -f` | 镜像留存，主进程退出即 `Exited (0)` | ✅ |
| Namespace 与 SELinux 对照 | `docker top` vs `docker exec ps`、`ps -fp 8060`、`ps -efZ` | 宿主机 `8084` / 容器内 `1`；垫片 `8060`；`spc_t` vs `httpd_t` | ✅ |
| 跨机端口映射与出网 | `node1` `curl :8080`、`exec ip addr`、`getent`、`nft list` | `200 OK`、`172.17.0.2/16`、DNAT `1` 包与 MASQUERADE `9` 包 | ✅ |
| `node2` 重启持久性 | 重启 `node2` 后检查 `docker.service` 与 `ip_forward` | 开机自动 `active` 且 `ip_forward=1` | 未验证 |

## 踩坑

- `sudo systemctl enable --now docker.service` 失败（含第一次误输 sudo 密码）→ `journalctl` 报 `COMMAND_FAILED: INVALID_IPV: 'ipv4' is not a valid backend or is unavailable` → Rocky 10 默认走 `FirewallBackend=nftables` 且未装 `iptables-nft`，`dockerd` 默认调旧 `iptables` 链被拒 → 配置 `/etc/docker/daemon.json`（`"firewall-backend": "nftables"`）+ `/etc/sysctl.d/99-docker-ipforward.conf`（`net.ipv4.ip_forward = 1` + `sysctl --system`）+ `systemctl reset-failed` 后正常启动。
- `fqh` 直接执行 `docker ps` → `permission denied ... /var/run/docker.sock` → socket 权限为 `root:docker 0660`，`fqh` 不在 `docker` 组 → 鉴于 `docker` 组安全上等价于宿主机 `root` 权限，统一使用 `sudo docker`。
- `sudo docker -a` → `unknown shorthand flag: 'a' in -a` → 把 `ps` 子命令参数写在了 `docker` 主命令后 → 改为 `sudo docker ps -a`。
- `sudo docker exec web01 sh -c '... ip -br addr ...'` → 打印 BusyBox `ip` Usage 报错 → Alpine 自带 `BusyBox v1.37.0` 精简 `ip` 不支持 `-br` → 改用 `ip addr show eth0` 成功查出 `172.17.0.2/16`。

## 卡点 / 没想明白的

- 课堂追问 `CE` 缩写、`sysctl --system` 是否只读查看运行时、宿主机 `ps aux` 与 `docker top` 区别、`-p 8080:80` 为什么不写容器 IP 及多容器同听 `80` 原理、`getent` 作用及重复域名格式，以及纠偏「容器不自己运行独立内核」的认识，均已现场拆清。
- 课后第 5 题仅答出「没法出网」，遗漏了 `net.ipv4.ip_forward = 0` 同时会阻断跨机 `-p` 端口映射入站转发（`enp0s8 -> docker0`）以及宿主机网桥与物理网卡间无法路由转发的机制。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 Linux 中，容器能够像「独立小系统」一样跑在宿主机上，底层主要依靠哪两个 Linux 内核机制分别实现进程视野隔离和 CPU/内存资源限制？
<details><summary>批改要点</summary>

`Namespace`（命名空间）实现进程视野隔离，`cgroup`（Control Group，控制组）实现资源限制。1 分。
</details>

2. （解释原因）在 Docker 容器里运行 Nginx 时，为什么启动命令必须带 `-g "daemon off;"` 让它留在前台，而不能像在传统宿主机上那样转入后台守护进程运行？
<details><summary>批改要点</summary>

容器生命周期绑定内部前台主进程 `PID 1`；若转入后台导致启动主进程退出，容器立刻判定任务结束而退出停止（可选优化：表述为「`PID 1` 退出使容器进入 `Exited`」更贴近底层）。1 分。
</details>

3. （应用新场景）现在 `node2` 宿主机自身的 Nginx 已经占用了 `80` 和 `8088` 端口，如果我们需要在 `node2` 上同时启动两个基于 `nginx:alpine` 的容器（`web01` 和 `web02`），它们容器内部都要监听 `80` 端口对外提供网页，在 `docker run` 的 `-p` 参数上应该怎么配置才能互不冲突？
<details><summary>批改要点</summary>

使用不同的宿主机空闲端口（避开宿主机已占用的 `80` / `8088`）分别映射到各自容器的 `80` 端口（面试作答建议直接举例如 `-p 8080:80` 与 `-p 8081:80`，记准「宿主机端口:容器端口」顺序）。1 分。
</details>

4. （排障）在 Rocky Linux 10.2 上首次启动 `docker.service` 时报错 `failed to create NAT chain DOCKER: COMMAND_FAILED: INVALID_IPV: 'ipv4' is not a valid backend or is unavailable`，导致这一报错的根本原因是什么？
<details><summary>批改要点</summary>

`dockerd` 默认使用 `iptables` 作为防火墙后端，而 Rocky 10 上的 `firewalld` 已使用原生 `nftables` 且系统默认未安装 `iptables-nft`（注：`appstream` 仓库中仍可选装 `iptables-nft`，并非软件源彻底移除），因此 `firewalld` 拒绝处理 `ipv4` 链调用。1 分。
</details>

5. （反事实）如果今天把 Docker 切到了原生 `"firewall-backend": "nftables"`，但忘了将宿主机的 `net.ipv4.ip_forward` 打开（一直保持为 `0`），这对运行中的容器会产生什么直接影响？
<details><summary>批改要点</summary>

用户仅答「没法出网」，遗漏了宿主机不在 `docker0` 网桥与物理网卡间转发数据包时，**外部跨机访问 `-p` 映射端口的入站转发也会一并失效**。0.5 分。
</details>

作答结果：4.5/5。最薄弱点：`net.ipv4.ip_forward = 0` 在 `nftables` 后端下对出网与跨机 `-p` 入站转发的双向影响未答全。

## 复习记录

起算日是 11-29。

- [x] D+1（11-30，2/2（合并复习，六题合计 6/6，不是本篇单独 6 题）；补齐 `net.ipv4.ip_forward=0` 同时阻断跨机 `-p` 入站转发，以及 `docker` 组等价 `root` 权限）
- [x] D+3（12-02，1/1（合并复习，六题合计 5.5/6，不是本篇单独 6 题）；答对 `-p` 由 Docker 在底层 `nftables` 自动写放行/映射规则，补充点明 `ip docker-bridges` DNAT 绕过 `firewalld` 及仅本机需写 `127.0.0.1:`）
- [x] D+7（12-06，1/1（合并复习，六题合计 5.5/6，不是本篇单独 6 题）；答对 Rocky 10 下 Docker 首次启动报 `INVALID_IPV: 'ipv4'` 的根因：`dockerd` 默认用 `iptables` 后端而 Rocky 10 默认用 `nftables`（可补充点明 `firewalld` 且默认未装 `iptables-nft`））
