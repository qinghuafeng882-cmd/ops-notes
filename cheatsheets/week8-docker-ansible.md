# W8 速查：Docker 与 Ansible

## Docker 环境准备与基础实操（11-29，node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 添加 Docker 官方源（Rocky 10） | `sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo`（Rocky 10 仍用 DNF4 语法） |
| 安装引擎与插件 | `sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`（先用 `rpm -qa \| grep -E 'podman\|docker\|runc\|containerd'` 确认无冲突包） |
| Rocky 10 原生 `nftables` 适配 | `/etc/docker/daemon.json` 写 `{"firewall-backend": "nftables"}`，`/etc/sysctl.d/99-docker-ipforward.conf` 写 `net.ipv4.ip_forward = 1` 后 `sudo sysctl --system` |
| 报错 `INVALID_IPV: 'ipv4'` | `dockerd` 默认走 `iptables` 调 `firewalld`，而 Rocky 10 默认只跑 `nftables` 且未装 `iptables-nft`；改用原生 `nftables` 后记得 `sudo systemctl reset-failed docker.service` |
| Socket 权限与安全 | `/var/run/docker.sock` 为 `root:docker 0660`；加入 `docker` 组几乎等价宿主机 `root` 权限，生产/实验保持用 `sudo docker` |
| 运行与端口映射 | `sudo docker run -d --name web01 -p 8080:80 nginx:alpine`（`-p 宿主机:容器`；容器内有独立 `NET` 命名空间与私网 IP，多容器可同听 `80`，只需错开宿主机端口） |
| 只查运行 vs 查全部 | `sudo docker ps` vs `sudo docker ps -a`（`-a` 属于 `ps` 子命令，不能写成 `docker -a`）；主进程 `PID 1` 退出容器即变 `Exited` |
| 看日志 / 进容器 / 进程对比 | `sudo docker logs web01`、`sudo docker exec web01 <cmd>`、`sudo docker top web01`（宿主机视角 PID）vs `sudo docker exec web01 ps`（容器内 `PID 1`） |
| 启停与清理 | `sudo docker stop web01`、`sudo docker start web01`、`sudo docker rm -f web01`；一次性测试加 `--rm` |
| 查网桥与 `nftables` 规则 | `ip -br addr show docker0`（无运行容器时 `DOWN`）；`sudo nft list table ip docker-bridges`（可看到自动生成的 `DNAT` 与 `MASQUERADE`） |

- **底层三件套**：`Namespace` 隔离进程/网络等视野、`cgroup` 限制 CPU/内存资源、`OverlayFS` 分层复用只读镜像（`Already exists`）+ 顶部薄可写层；**容器共享宿主机 Linux 内核**，不各自运行独立内核。
- **关键细节**：`sysctl --system` 是从配置目录**加载应用进内核**再回显，纯读取用 `sysctl net.ipv4.ip_forward`；Alpine BusyBox `ip` 不支持 `-br`；Docker CE 默认未开 `"selinux-enabled": true` 时容器跑在 `spc_t` 域；`-p 8080:80` 在 `ip docker-bridges` 写规则直接放行外部访问，即使 `firewalld` 未放行 `8080/tcp` 也可跨机访问（仅本机用需写 `-p 127.0.0.1:8080:80`）。
- **未验证**：`node2` 整机重启后 `docker.service` 与 `ip_forward` 持久性尚未单独 `reboot` 验证（11-30 开机基线检查确认 `docker`/`containerd` 均为 `active` 且 `net.ipv4.ip_forward = 1`）。

## Dockerfile、数据卷与自定义网络（11-30，node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 构建镜像与缓存 | `sudo docker build -t my-web:v1 .`；变动低（`RUN`）放前、高频变动（`COPY`）放后可命中 `CACHED`；`EXPOSE 80` 仅声明不自动映射端口 |
| 排除打包文件 | `.dockerignore` 写 `*.log` 等（用 `COPY .` 时留意 `Dockerfile`/`.dockerignore` 自身也会被拷入，除非也排除） |
| 命名卷（`Volume`） | `sudo docker volume create web-vol`；`-v web-vol:/usr/share/nginx/html`；删容器后数据保留，**首次空卷自动初始化镜像原目录文件** |
| 绑定挂载（`Bind Mount`） | `-v ~/docker-lab2/bind-site:/usr/share/nginx/html`；**直接覆盖遮蔽容器原目录**（宿主机空目录会让容器内变空、Nginx 报 `403`），宿主机修改即时生效 |
| 自定义网络与 DNS | `sudo docker network create app-net`；`--network app-net` 下容器 `/etc/resolv.conf` 含 `nameserver 127.0.0.11`，可直接用容器名互通；默认 `docker0` 无 `127.0.0.11` 且与自定义网络隔离 |
| 清理卷与网络 | `sudo docker network rm app-net`、`sudo docker volume rm web-vol` |

## Docker Compose 多容器编排（12-01，node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 配置与变量校验 | `sudo docker compose config`（合并 `.env` 与 `compose.yaml` 并校验语法，类似 `nginx -t`；现代规范不写顶层 `version:`） |
| 强制重构建并后台启动 | `sudo docker compose up -d --build`（改了源码或 `Dockerfile` 后**必须**加 `--build`，否则本地已有镜像时直接复用旧镜像） |
| 仅查本项目容器 / 聚合日志 | `sudo docker compose ps`、`sudo docker compose ps -a`、`sudo docker compose logs --tail=10 [服务名]` |
| 按服务名进容器 | `sudo docker compose exec web getent hosts api redis`（无需记全名 `docker-lab3-web-1`） |
| 单服务启停（故障模拟） | `sudo docker compose stop redis` / `sudo docker compose start redis`（容器停止后内嵌 DNS `127.0.0.11` 会立刻注销其域名记录，报错 `Name does not resolve`） |
| 下线留卷 vs 连卷销毁 | `sudo docker compose down`（删容器与默认网络，**保留 Named Volume**）；`sudo docker compose down -v`（**连命名卷一起删**，高危） |

- **依赖就绪写法**：`depends_on` 长语法配 `condition: service_healthy`，配合被依赖方的 `healthcheck`（`test`、`interval`、`timeout`、`retries`、`start_period` 启动宽限期内失败不计入重试）。
- **YAML 与映射细节**：多行列表**每一项**都必须写 `- `（仅同一对象内对齐属性不写）；冒号左边永远是宿主机侧/卷名，右边是容器内部目录（如 `- redis-data:/data`）；命名卷必须在顶层 `volumes:` 声明，Bind Mount 单文件可加 `:ro` 只读；`ports` 建议加引号（`- "${WEB_PORT}:80"`），长格式中 `target` 为整数、`published` 为字符串。
- **信号与退出**：用 Exec 数组写 `command: ["redis-server", "--appendonly", "yes"]` 可让主进程直接当 `PID 1` 秒响应 `SIGTERM`；未响应 `SIGTERM` 的进程会等满 `10s` 宽限期再被 `SIGKILL`。
