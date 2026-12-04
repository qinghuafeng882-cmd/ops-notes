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
- **重启持久性（已于 `12-04` W8 收尾验收实证）**：`node2` 整机 `sudo reboot` 后，`docker.service`（`enabled`）自动依赖拉起 `containerd.service`（虽为 `disabled` 仍变为 `active`），`/etc/sysctl.d/99-docker-ipforward.conf` 维持 `net.ipv4.ip_forward = 1`，原生 `nftables` 自动重建 `table ip docker-bridges`。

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

## Ansible 基础、Inventory 与 Playbook（12-02，node1 → node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 安装核心引擎（Rocky 10） | `sudo dnf install ansible-core`（AppStream 自带 `2.16.19`，含 `python3-jinja2`；EPEL 拆出 `ansible-collection-ansible-posix` 等独立集合包） |
| 检查生效配置 / 改过项 | `ansible --version`、`ansible-config dump --only-changed`（优先级：`ANSIBLE_CONFIG` > `./ansible.cfg` > `~/.ansible.cfg` > `/etc/ansible/ansible.cfg`） |
| 检查清单树与变量 | `ansible-inventory --graph --vars` |
| `Ad-Hoc` 探测与模块对照 | `ansible lab -m ansible.builtin.ping`（走 SSH+Python，非 ICMP）；省略 `-m` 默认 `command`（不经 Shell、不支持 `\|` / `>`）；`ansible web -m ansible.builtin.shell -a '...'`（走 `/bin/sh -c`；`command`/`shell` 即使只读也报 `CHANGED`） |
| 校验、预演与提权执行 | `ansible-playbook --syntax-check site.yml`、`ansible-playbook --check --diff -K site.yml`、`ansible-playbook -K site.yml`（`-K` 交互输 `sudo` 密码） |

- **无代理与 Python 依赖**：Push 模型无需在受管机装守护进程，但常规 Linux 模块需受管机有 Python；`ansible.builtin.raw` 与网络设备模块除外。
- **INI 清单常用写法**：`node1 ansible_connection=local`（本地进程执行，不走 SSH）；`[lab:children]` 合并子组；`[web:vars]` 用 `key=value` 写组变量。
- **Playbook 避坑**：模块推荐写 FQCN（如 `ansible.builtin.dnf`）；YAML 值以 `{{` 开头或为 Unix 权限（`"0755"` / `"0644"`）必须加引号，布尔值（`true`）与端口数字不加引号；`content: |` 保留多行换行；`state: present` 装包不乱升级、`state: absent` 声明式删除。
- **Handlers 与 Recap**：`notify: Reload nginx` 须与 `handlers` 名完全一致，仅当配置任务为 `changed` 时才触发；`PLAY RECAP` 的 `ok` 包含 `changed` 步数；`--check` 前提是父目录已存在（否则首次新建目录内的 `template` 预演会报错）。

## Ansible 进阶：变量、流程控制、Vault 与 Roles（12-03，node1 → node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 验证变量解析树 | `ansible-inventory --graph --vars`（同级目录下加载 `group_vars/all.yml`、`group_vars/<组>.yml`、`host_vars/<主机>.yml`） |
| 命令行最高优先级传参 | `ansible-playbook role_demo.yml -e "node_role=canary"`（`-e` / `--extra-vars` 覆盖一切清单/Play/Role 变量） |
| 静态加密与查看密文 | `ansible-vault encrypt secrets.yml`、`ansible-vault view secrets.yml`（`AES-256`，密文头 `$ANSIBLE_VAULT;1.1;AES256`） |
| 交互式输入 Vault 密码执行 | `ansible-playbook --ask-vault-pass secrets_play.yml`（自动化用 `--vault-password-file <0600文件>`；拼写注意 `vault` 不是 `valut`） |
| 初始化标准 Role 骨架 | `ansible-galaxy role init roles/<角色名>`（`roles/` 下每个直接子目录即一个 Role） |

- **变量优先级简序（由低到高）**：`roles/*/defaults/main.yml` < `inventory` 组变量 < `group_vars/all` < `group_vars/<组>` < `host_vars/<主机>` < `ansible_facts` < Play `vars:` / `vars_files:` < `roles/*/vars/main.yml` < 命令行 **`-e`**。
- **流程控制（`loop` / `register` / `when`）**：`loop` 配合 `{{ item }}` 批量循环；`register` 捕获输出与 `rc`；`when:` 后直接写表达式**不加 `{{ }}`**，多行列表为逻辑与（AND），不满足报蓝色 `skipping`（不计入 `PLAY RECAP` 的 `ok`）；只读 `command`/`shell` 配 `changed_when: false` 避免误报黄，预期非零退出配 `failed_when: false` 防中断。
- **Vault + `no_log: true` 双层保护**：Vault 只保磁盘静态密文，运行期需在关键任务加 `no_log: true`，避免 `-v` 或报错泄露明文参数（屏蔽输出为 `censored`）。
- **Roles 目录写法**：`tasks/main.yml` 与 `handlers/main.yml` 直接以 `- name:` 列表开头（不写 `hosts:`/`tasks:`/`handlers:`）；`template` 写 `src: banner.j2` 自动从本 Role 的 `templates/` 读取；`defaults/main.yml` 留给外部覆盖，`vars/main.yml` 为高优先级常量。

## W8 综合复盘与 `node2` 重启持久性验收（12-04，node1 → node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 切目录执行命令（不走 Shell） | `ansible.builtin.command` 用 `cmd:` 配合 `chdir: /opt/w8-verify`（不写 `cd &&`） |
| 只读检测文件是否存在 | `ansible.builtin.stat` + `register: compose_file` + `when: compose_file.stat.exists`（`stat` 天生返回 `ok`，无需 `changed_when: false`） |
| 跨目录操作 Compose 栈 | `sudo docker compose -f /opt/w8-verify/compose.yaml ps`（`-f` / `--file` 指定配置路径） |
| 精简输出容器 ID 判空 | `docker compose ps -q` 配合 `changed_when: false` 与 `when: stack_ps.stdout == ""` 保持重跑幂等 |

- **整机重启持久性结论（`node2` `sudo reboot` 实证）**：`docker.service`（`enabled`）开机后自动依赖拉起 `containerd.service`（即使其为 `disabled`）；`net.ipv4.ip_forward = 1` 与原生 `nftables`（`table ip docker-bridges`）自动恢复；`restart: unless-stopped` 容器自愈恢复 `healthy` 且命名卷留存；原有 `80`/`8088` Nginx 与 `9100` `node_exporter`（及 `firewalld` 富规则）全自动恢复被 `node1` 采集。
