# W8 综合复盘验收：Ansible 联动 Compose 与 node2 整机重启持久性

- 日期：2026-12-04（Asia/Shanghai）
- 考点：运维扩展 —— Ansible 声明式下发 Compose 栈（`become`、`cmd`/`chdir`、`stat`、`changed_when`/`when` 幂等）、`node2` 整机重启持久性（`docker`/`containerd`、`net.ipv4.ip_forward`、`nftables`、`restart: unless-stopped`、`firewalld` 富规则）与声明式清理。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox），`node1`（控制节点 `192.168.56.11`，`~/ansible-lab`，`ansible-core 2.16.19` / Prometheus）、`node2`（受管与容器节点 `192.168.56.12`，Docker CE 29.10.1 / Docker Compose v5.8.1 / 原有 Nginx `80`/`8088` / `node_exporter` `9100`），用户 `fqh`
- 状态：W8 全部收尾验收完成（Ansible 双机基线与跨机 `w8_verify.yml` 二次重跑幂等 `changed=0`、`node2` 整机 `sudo reboot` 后 4 项核心服务/`ip_forward=1`/`nftables` `ip docker-bridges`/容器 `(healthy)`/命名卷/`node1` 访问 `8080`/`80`/`8088` 与 Prometheus `node2:9100` `up="1"` 全部自愈、声明式 `w8_cleanup.yml` 清空 `/opt/w8-verify` 并保留控制机 `~/ansible-lab` 及 `node2` 原有服务）
- 来源：课堂终端记录。归档时没有重跑

## 目标

通过 `node1` 的 Ansible 剧本将含变量渲染、`Bind Mount` 只读挂载、`Named Volume`、`healthcheck` 与 `restart: unless-stopped` 的 Compose 验收栈部署至 `node2`，并在 `node2` 整机重启后实证 W8 Docker/Compose 与 W9 `node_exporter` 持久自愈能力，最后声明式清理临时验收栈。

## 关键概念

- **`docker.service` 与 `containerd.service` 的开机依赖**：在 `node2` 基线检查时，`docker.service` 为 `enabled` 而 `containerd.service` 为 `disabled`（但处于 `active`）。整机 `reboot` 实测证明，`docker.service` 开机自启时会自动通过 systemd 依赖将 `containerd.service` 一并拉起为 `active`。
- **Ansible 联动 Compose 的幂等控制**：
  - `ansible.builtin.command` 使用 `cmd:` 与 `chdir:` 显式切目录执行（替代不生效的 `cd &&`）；探测性命令 `docker compose ps -q` 配合 `register` 与 `changed_when: false` 避免只读误报黄，再由 `when: stack_ps.stdout == ""` 控制仅在未运行时 `up -d`。
  - `ansible.builtin.stat` 专门用于只读探测文件/目录元数据（输出 `.stat.exists`），模块本身不会改动目标状态、直接返回 `ok`（无需额外写 `changed_when: false`，有别于执行自由命令的 `command`/`shell`）。
- **Docker Compose 与跨机链路核心要点**：
  - `healthcheck` 的 `start_period` 为容器刚启动时的宽限期，期内探测失败不计入 `retries`，提前通过则立刻标记为 `healthy`。
  - `Bind Mount`（如 `./html:/usr/share/nginx/html:ro`）直接将宿主机真实目录挂载进容器（绕过镜像层与容器 `OverlayFS` 顶部可写层），宿主机修改文件即刻生效、无需重建镜像。
  - Rocky 10 原生 `nftables` 后端重启后自动重建 `table ip docker-bridges`（包含 `docker0` 与 Compose 自定义桥接网口）；配合 `/etc/sysctl.d/99-docker-ipforward.conf` 维持 `net.ipv4.ip_forward = 1`，保障物理网卡与 Docker 网桥之间的 L3 IP 数据包跨机转发。
- **跨周持久性联动补齐**：本次 `node2` 单独 `sudo reboot` 一并补全了 `11-28` W9 收尾记录中未单测的 `node2` 重启复验——重启后 `prometheus-node-exporter` 与 `firewalld` 富规则（仅放行 `192.168.56.11` 访问 `9100/tcp`）无需人工干预即恢复被 `node1` 正常抓取（`up="1"`）。

## 关键步骤

```bash
# —— Step 1：node1 与 node2 双机基线核查 ——
# node1:
cd ~/ansible-lab && ls -la && ansible lab -m ansible.builtin.ping -o
# 保留 ansible.cfg, cleanup.yml, flow_demo.yml, group_vars/, host_vars/, inventory.ini, role_demo.yml, roles/, secrets.yml, site.yml, templates/, vars_demo.yml, vault_demo.yml
# node1 | SUCCESS ... "ping": "pong"；node2 | SUCCESS ... "ping": "pong"
curl -fsS --get 'http://localhost:9090/api/v1/query' --data-urlencode 'query=up{instance="192.168.56.12:9100"}' -w '\n'
# "1"

# node2:
systemctl is-enabled docker containerd nginx prometheus-node-exporter   # enabled / disabled / enabled / enabled
systemctl is-active docker containerd nginx prometheus-node-exporter    # 4 行均 active
sysctl net.ipv4.ip_forward                                              # net.ipv4.ip_forward = 1
sudo docker ps -a && sudo docker volume ls                              # 空
ls -ld ~/docker-lab* 2>/dev/null || echo "no-docker-lab-dirs"           # 保留历史目录 docker-lab2, docker-lab3
sudo ss -lntp | grep -E ':(80|8080|8088|9100)\b'                        # nginx 占 80/8088，node_exporter 占 9100，8080 空闲
```

```bash
# —— Step 2：node1 编写 w8_verify.yml 联动部署 node2 容器验证栈并验幂等 ——
cd ~/ansible-lab
cat << 'EOF' > w8_verify.yml
---
- name: W8 acceptance - deploy Docker Compose verification stack on node2
  hosts: web
  become: true

  tasks:
    - name: Ensure /opt/w8-verify/html directory exists
      ansible.builtin.file:
        path: /opt/w8-verify/html
        state: directory
        mode: "0755"

    - name: Render host and Ansible variables into index.html
      ansible.builtin.copy:
        dest: /opt/w8-verify/html/index.html
        mode: "0644"
        content: |
          W8 Acceptance OK
          Host: {{ ansible_facts['hostname'] }}
          Env: {{ env_name }}
          Role: {{ node_role }}

    - name: Deploy compose.yaml with restart policy and volume
      ansible.builtin.copy:
        dest: /opt/w8-verify/compose.yaml
        mode: "0644"
        content: |
          services:
            web:
              image: nginx:alpine
              ports:
                - "8080:80"
              volumes:
                - ./html:/usr/share/nginx/html:ro
                - w8-data:/var/log/nginx
              healthcheck:
                test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1/"]
                interval: 5s
                timeout: 3s
                retries: 3
                start_period: 3s
              restart: unless-stopped

          volumes:
            w8-data:

    - name: Check whether w8-verify compose stack is already running
      ansible.builtin.command:
        cmd: docker compose ps -q
        chdir: /opt/w8-verify
      register: stack_ps
      changed_when: false

    - name: Start w8-verify compose stack if not running
      ansible.builtin.command:
        cmd: docker compose up -d
        chdir: /opt/w8-verify
      when: stack_ps.stdout == ""
EOF

ansible-playbook --syntax-check w8_verify.yml
ansible-playbook -K w8_verify.yml                   # node2: ok=6 changed=4 failed=0
ansible-playbook -K w8_verify.yml                   # 二次重跑：node2 ok=5 changed=0 skipped=1
sleep 6 && curl -sS http://192.168.56.12:8080
# W8 Acceptance OK / Host: node2 / Env: staging / Role: web-docker-host
```

```bash
# —— Step 3：node2 整机重启与跨机持久性实测 ——
# 重启前（node2）：
sudo docker compose -f /opt/w8-verify/compose.yaml ps   # w8-verify-web-1 Up 11 minutes (healthy)
sudo docker volume ls                                   # local w8-verify_w8-data
sudo reboot

# 重连后（node2）：
uptime                                                  # 07:58:57 up 1 min
systemctl is-active docker containerd nginx prometheus-node-exporter   # 4 行均 active
sysctl net.ipv4.ip_forward                              # net.ipv4.ip_forward = 1
sudo docker compose -f /opt/w8-verify/compose.yaml ps   # CREATED 15 minutes ago, Up 2 minutes (healthy)
sudo docker volume ls                                   # local w8-verify_w8-data 留存
sudo nft list table ip docker-bridges | head -n 20      # 重建 br-9d12530faa2b 与 docker0 jump 映射

# 跨机核查（node1）：
curl -sS http://192.168.56.12:8080                      # W8 Acceptance OK / Host: node2 / Env: staging / Role: web-docker-host
curl -sS -o /dev/null -w 'port80=%{http_code}\n' http://192.168.56.12:80       # port80=200
curl -sS -o /dev/null -w 'port8088=%{http_code}\n' http://192.168.56.12:8088   # port8088=200
sleep 20 && curl -fsS --get 'http://localhost:9090/api/v1/query' --data-urlencode 'query=up{instance="192.168.56.12:9100"}' -w '\n'
# "1"
```

```bash
# —— Step 4：声明式清理临时验收栈并核对双机终态 ——
# node1:
cd ~/ansible-lab
cat << 'EOF' > w8_cleanup.yml
---
- name: W8 acceptance cleanup - tear down verification stack on node2
  hosts: web
  become: true

  tasks:
    - name: Check whether /opt/w8-verify/compose.yaml exists
      ansible.builtin.stat:
        path: /opt/w8-verify/compose.yaml
      register: compose_file

    - name: Tear down w8-verify compose stack and its named volume
      ansible.builtin.command:
        cmd: docker compose down -v
        chdir: /opt/w8-verify
      when: compose_file.stat.exists

    - name: Remove /opt/w8-verify directory
      ansible.builtin.file:
        path: /opt/w8-verify
        state: absent
EOF

ansible-playbook --syntax-check w8_cleanup.yml
ansible-playbook -K w8_cleanup.yml                 # node2: ok=4 changed=2 failed=0
curl -sS --connect-timeout 3 http://192.168.56.12:8080 || echo "8080-cleaned"   # Connection refused -> 8080-cleaned
curl -sS -o /dev/null -w 'port80=%{http_code}\n' http://192.168.56.12:80       # port80=200

# node2:
sudo docker ps -a && sudo docker volume ls && ls -ld /opt/w8-verify 2>/dev/null || echo "opt-w8-verify-removed"
# 容器空、卷空、opt-w8-verify-removed
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| 双机基线与 `~/ansible-lab` | `ansible lab -m ansible.builtin.ping -o`、服务与端口检查 | 双机 `pong`，原有 `80`/`8088`/`9100` 正常、`8080` 空闲 | ✅ |
| `w8_verify.yml` 部署与幂等 | 跑两遍 `ansible-playbook -K w8_verify.yml`、`curl :8080` | 首跑 `changed=4`、次跑 `changed=0 skipped=1`、跨机返回渲染变量 | ✅ |
| `node2` 重启服务与内核持久性 | `sudo reboot` 后查 `is-active`、`sysctl net.ipv4.ip_forward`、`nft` | 4 服务均 `active`（含 `disabled` 的 `containerd`）、`ip_forward=1`、`nft` 表重建 | ✅ |
| 容器自启、卷保留与跨机复通 | `compose ps`、`volume ls`、`node1` `curl :8080/:80/:8088` 与 `up` | 容器 `Up (healthy)`、卷留存、`200 OK`、Prometheus `node2:9100` `up="1"` | ✅ |
| `w8_cleanup.yml` 声明式清理 | `ansible-playbook -K w8_cleanup.yml`、双机终端复检 | `8080` 释放、`80` 保留、容器/卷/目录清空（保留 `~/ansible-lab`） | ✅ |

## 踩坑

- 全程实操未发生命令报错或配置失误；在 `node2` 基线检查时观察到 `containerd.service` 为 `disabled` 但运行态为 `active`，后续经 `sudo reboot` 实证了 `docker.service` 会在开机时自动依赖拉起 `containerd.service`。

## 卡点 / 没想明白的

- 实操过程中按主次裁决快速明确了 `-o`（`--one-line`）、`wget -O /dev/null`、`docker compose ps -q`、`compose -f` 与 `healthcheck` `start_period`（启动宽限期）的含义。
- 结课 5 题实测暴露两处底层原理理解偏差，及一处出题超纲提示：
  1. 第 2 题拿刚引入的 `ansible.builtin.stat` 与 `command` 对比 `changed_when: false`，因 Step 4 未先对比讲解 `stat` 天生返回 `ok` 的原因，按 `review-quiz` 规则不予扣分、移出计分基数；
  2. 第 3 题误把 `Bind Mount` 说成「容器最顶层的可写层」（实际它是直接把宿主机真实目录挂载进容器、绕过镜像层与 `OverlayFS` 可写层，且本例还设为 `:ro` 只读）；
  3. 第 4 题把 `net.ipv4.ip_forward = 0` 笼统说成「内核不进行端口转发」（实际 `ip_forward` 控制的是跨物理网卡与 Docker 网桥之间的 L3 IP 数据包路由转发，端口映射 DNAT 由 `nftables` 完成）。

## 面试题（5 道，对话中作答后批改）

1. （复述）今天重启前我们查到 `node2` 上的 `containerd.service` 是 `disabled`，但整机 `sudo reboot` 之后它依然自动恢复成 `active` 了。这是通过哪一个服务单元的依赖被一并拉起来的？
<details><summary>批改要点</summary>

`docker.service`（开机自启 `enabled`，通过 systemd 依赖自动拉起 `containerd.service`）。1 分。
</details>

2. （解释原因）在今天写的 `w8_verify.yml` 和 `w8_cleanup.yml` 里，为什么同样是做只读检查，`ansible.builtin.stat` 不需要写 `changed_when: false`，而探测 `docker compose ps -q` 的 `ansible.builtin.command` 却需要加 `changed_when: false`？
<details><summary>批改要点</summary>

`stat` 是专用只读元数据探测模块，不修改目标系统，默认返回 `ok`；`command` 模块原样执行自由命令字符串，Ansible 无法判定命令是否改了状态而保守报 `CHANGED`，因此需加 `changed_when: false`。**计分说明：因 Step 4 初次引入 `stat` 时未展开此对比，按规则本题不扣分、不计入总分基数。**
</details>

3. （应用新场景）今天 `compose.yaml` 把宿主机 `./html` 通过 `Bind Mount` 挂载到了容器 `/usr/share/nginx/html:ro`。如果后续要更新展示的网页内容，只需改宿主机的 `index.html` 文件就生效，还是必须重新构建镜像？为什么？
<details><summary>批改要点</summary>

只需修改宿主机上的 `index.html` 即刻生效，无需重建镜像；因为 `Bind Mount` 直接将宿主机真实目录映射进容器目录，宿主机文件变更会实时透传给容器。用户结论正确，但错误地把 `Bind Mount` 解释为「位于最顶层的可写层」（`OverlayFS` 可写层属容器内部且随容器销毁，而此处 `:ro` 挂载更是只读）。0.5 分。
</details>

4. （排障）假设今天 `node2` 重启后容器本身 `Up (healthy)`，但从 `node1` 执行 `curl http://192.168.56.12:8080` 却连不通，检查发现 `node2` 的 `sysctl net.ipv4.ip_forward` 变成了 `0`。为什么内核转发开关为 `0` 会导致跨机 `-p 8080:80` 端口映射失败？
<details><summary>批改要点</summary>

`net.ipv4.ip_forward = 0` 会禁止宿主机内核在不同网络接口与网桥之间转发 IP 数据包，即使 `nftables` 完成 DNAT 改写目的地址后，流量也无法从宿主机物理网卡跨网桥转发进 `docker0`/Compose 网桥到达容器。用户答出「内核转发开关为 0」，但将其笼统称为「不进行端口转发」、未点明跨物理网卡与 Docker 网桥的 IP 转发机制。0.5 分。
</details>

5. （反事实）如果 `host_vars/node2.yml` 里已经定义了 `node_role: web-docker-host`，同时有人把 `node_role: role-fixed` 写进了某个 Role 的 `vars/main.yml`（注意不是 `defaults/main.yml`）中，当对 `node2` 运行这个 Role 时，最终生效的 `node_role` 会是哪一个？
<details><summary>批改要点</summary>

`role-fixed`（来自 Role 的 `vars/main.yml`）。在 Ansible 变量优先级中，Role 的 `vars/main.yml` 高于 `host_vars/`（只有 `defaults/main.yml` 低于 `group_vars`/`host_vars`）。1 分。
</details>

作答结果：3/4（第 2 题因未在课中展开 `stat` 对比按超纲移除计分）。最薄弱点：混淆 `Bind Mount` 与容器 `OverlayFS` 顶部可写层的底层概念；对 `net.ipv4.ip_forward` 的「跨网卡/网桥 L3 IP 数据包路由转发」机制表述不精准。

## 复习记录

起算日是 12-04。

- [x] D+1（12-05，3/3（合并复习，另含 `11-27` D+7 弱项回看 `1/1` 共六题合计 `6/6`，不是本篇单独 `6` 题）；攻克昨日薄弱点：`Bind Mount` 直接映射宿主机目录而非容器 `OverlayFS` 可写层、`net.ipv4.ip_forward = 0` 阻断宿主机与 Docker 网桥间的转发使 `nftables` DNAT 流量无法进入网桥，并答对 `stat` 只读元数据模块无需 `changed_when: false`；顺带攻克 `ExecStart` 明文密码通过 `ps` 进程列表与 unit 文件对普通用户可读的两处暴露面）
- [x] D+3（12-08，0/1（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；扣分点：将 `ansible.builtin.command` 指定工作目录的参数误答为 `path`，实际应为 `chdir`（`path` 属于 `file`/`stat` 模块），需在 `D+7（12-11）` 复测）
- [x] D+7（12-11，1/1（合并复习，四篇六题合计 4.5/6，不是本篇单独 6 题）；攻克 `D+3` 扣分点，精准答出 `ansible.builtin.command` 指定工作目录的参数为 `chdir`，`D+7` 正式毕业）
