# Ansible 架构、Inventory 清单与 Playbook 实战

- 日期：2026-12-02（Asia/Shanghai）
- 考点：运维扩展 —— Ansible 无代理架构、`ansible.cfg` 优先级、`inventory.ini` 分组与变量、`Ad-Hoc`（`ping`、`command` vs `shell`）、`Playbook`（`dnf`、`file`、`template`、`copy`、`service`）、`Handlers` 与 `--check --diff`。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox），`node1`（控制节点，`available 798Mi` / `Swap 4.0Gi` / `Python 3.12.13` / `ansible-core 2.16.19-2.el10`）、`node2`（受管节点，`node2.lab.example` / `Python 3.12.13`，已有宿主机 Nginx 占 `80` 与 `8088`），用户 `fqh`
- 状态：完成（`node1` 安装 `ansible-core`、项目级 `ansible.cfg` 与 `inventory.ini`、双机 `ping` 与 `command`/`shell` 对照、`site.yml` 部署 `tree` + Jinja2 模板 + `127.0.0.1:8008` 虚拟主机、二次重跑幂等 `changed=0`、`--check --diff` 预演追加响应头并触发 `Reload nginx`、最后用 `cleanup.yml` `state: absent` 清理 `node2` 并保留 `~/ansible-lab`；未做 `node2` 整机重启持久性验收）
- 来源：课堂终端记录。归档时没有重跑

## 目标

在控制节点 `node1` 安装 `ansible-core`，建立独立的 `~/ansible-lab` 配置与主机清单管理本地 `node1` 及免密连通的 `node2`，通过 `Ad-Hoc` 与声明式 `Playbook` 在 `node2` 上完成自动化装包、Jinja2 模板渲染、Nginx `127.0.0.1:8008` 站点配置、幂等性重跑与 `Handlers` 触发热重载，最后用 `state: absent` 清理演示站点。

## 关键概念

- **无代理（Agentless）Push 模型与 Python 依赖**：控制节点只需安装 `ansible-core`，受管机无需装常驻守护进程；常规 Linux 模块由控制节点通过 SSH 推送 Python 脚本到受管机临时目录（`~/.ansible/tmp/`）运行完即删，因此大多数模块要求受管机有 Python（Rocky 10 自带 `Python 3.12.13`）。例外：`ansible.builtin.raw` 直接发裸 SSH 命令（可给极简系统装 Python）、网络设备模块在控制机本地运行。
- **`ansible-core` vs `ansible` 与 FQCN**：Rocky 10 `AppStream` 自带轻量 `ansible-core`（含 `ansible.builtin.*` 内置模块与 `python3-jinja2`）；EPEL 拆出了独立集合包（如 `ansible-collection-ansible-posix`）。编写模块名推荐使用 **FQCN（Fully Qualified Collection Name，完全限定集合名）**如 `ansible.builtin.dnf` 防止重名冲突。
- **`ansible.cfg` 查找优先级与安全边界**：`ANSIBLE_CONFIG` 环境变量 > 当前工作目录 `./ansible.cfg` > `~/.ansible.cfg` > `/etc/ansible/ansible.cfg`。在 `~/ansible-lab` 放项目级 `ansible.cfg` 可隔离全局配置；若放在 `/tmp` 等全局可写（world-writable）目录会被 Ansible 出于安全原因忽略。
- **Inventory（主机清单）INI 语法**：`[组名]` 分组；`node1 ansible_connection=local` 声明本地进程执行不走 SSH；`[lab:children]` 合并子组；`[web:vars]` 用 `key=value`（非 YAML 冒号）定义组变量。
- **`ansible.builtin.ping` 与 `command` vs `shell`**：
  - `ping` 不是 ICMP，而是走通 SSH（或本地）连接 + Python 执行返回 `{"ping": "pong"}`（`"changed": false`）。
  - `command`（省略 `-m` 的默认模块）不经远程 Shell，不支持 `|`、`>`、`$VAR`、`;`；`shell` 经 `/bin/sh -c` 解析支持管道重定向。**`command` 和 `shell` 无法判断命令是否修改系统，即使只读也会保守报 `CHANGED`**，因此优先用声明式模块。
- **YAML 引号规则与 `--check --diff`**：
  - YAML 默认自动推断类型，普通字符串可不加引号，布尔值（`true`）与整数（`8008`）不加引号；但**值以 `{` / `[` 开头**（如 `"{{ site_root }}"`）、**权限数字**（如 `"0755"` / `"0644"` 防止八进制/十进制错乱）以及含 `": "` 或 `#` 时**必须加引号**。
  - `content: |` 保留多行块内换行符；`state: present` 只确保安装不随意升级版本；`state: absent` 声明式删除文件或递归删除目录。
  - `--syntax-check` 查语法；`--check` 模拟演练不改机器、`--diff` 打印行级变更对比（注：若父目录尚未真实创建，首次对新建目录内的 `template` 跑 `--check` 会因目录未实际落盘而报错）。
- **`Handlers` 与 `PLAY RECAP` 计数**：挂了 `notify: <精确同名Handler>` 的任务仅在状态为 `changed` 时才会在全部 `tasks` 跑完后触发对应 Handler 执行一次（重跑报 `ok` 时不触发）。`PLAY RECAP` 里的 `ok` 计数代表「未报错成功执行的总步数」（包含 `changed` 的步数）。

## 关键步骤

```bash
# —— node1 检查内存、Python 环境、到 node2 免密 SSH 及仓库 Ansible 包 ——
free -h                                          # Mem available 798Mi, Swap 4.0Gi (0B used)
python3 --version                                # Python 3.12.13
ssh -o BatchMode=yes -o ConnectTimeout=3 fqh@node2 'hostname; python3 --version'
# node2.lab.example / Python 3.12.13
dnf list --available 'ansible*' | head -n 20
# appstream: ansible-core 1:2.16.19-2.el10；epel: ansible-collection-ansible-posix 等
```

```bash
# —— node1 安装 ansible-core 并查看版本与系统默认配置 ——
sudo dnf install ansible-core
# 从 appstream 安装 ansible-core 及 git-core、python3-jinja2 等 6 包（8.2 M / 37 M）
ansible --version                                # ansible [core 2.16.19], config=/etc/ansible/ansible.cfg, jinja 3.1.6, libyaml=True
ls -la /etc/ansible                              # 默认 ansible.cfg (614B), hosts (1175B), roles/
```

```bash
# —— 建立独立项目目录，配置项目级 ansible.cfg 与 inventory.ini 并校验 ——
mkdir -p ~/ansible-lab && cd ~/ansible-lab

cat << 'EOF' > ansible.cfg
[defaults]
inventory = ./inventory.ini
remote_user = fqh
forks = 5

[privilege_escalation]
become_method = sudo
become_user = root
EOF

cat << 'EOF' > inventory.ini
[control]
node1 ansible_connection=local

[web]
node2

[lab:children]
control
web

[web:vars]
env_name=staging
EOF

ansible --version | head -n 4                      # config file = /home/fqh/ansible-lab/ansible.cfg
ansible-config dump --only-changed               # 5 项均来自 /home/fqh/ansible-lab/ansible.cfg
ansible-inventory --graph --vars                 # @lab 包含 @control (node1 local) 与 @web (node2, env_name=staging)
```

```bash
# —— Ad-Hoc 临时命令：双机 ping、command vs shell 管道对照、探测 node2 端口现状 ——
ansible lab -m ansible.builtin.ping              # node1 与 node2 均 SUCCESS, changed=false, ping=pong
ansible web -a 'echo hello | wc -c'              # node2 | CHANGED | rc=0 -> 输出原文 hello | wc -c（未走 Shell）
ansible web -m ansible.builtin.shell -a 'echo hello | wc -c'
# node2 | CHANGED | rc=0 -> 6（管道生效；注意 command/shell 只读也报 CHANGED）
ansible web -m ansible.builtin.shell -a 'ls -la /etc/nginx/conf.d; ss -lnt | grep -E ":(80|8008|8088)\b"'
# 仅 ha-test.conf，监听 80 与 8088，8008 空闲
```

```bash
# —— 创建 Jinja2 模板与 Playbook site.yml（先误建在 ~ 触发警告，移回 ~/ansible-lab 后复验通过） ——
# 误在 ~ 执行后移回：
mv ~/templates ~/site.yml ~/ansible-lab/
cd ~/ansible-lab

# templates/index.html.j2 内容：
# <h1>Managed by Ansible</h1>
# <p>Host: {{ ansible_facts['hostname'] }}</p>
# <p>Environment: {{ env_name }}</p>

cat << 'EOF' > site.yml
---
- name: Deploy ansible demo site on web servers
  hosts: web
  become: true

  vars:
    site_port: 8008
    site_root: /var/www/ansible-demo

  tasks:
    - name: Ensure tree utility is installed
      ansible.builtin.dnf:
        name: tree
        state: present

    - name: Ensure site root directory exists
      ansible.builtin.file:
        path: "{{ site_root }}"
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Deploy index page from Jinja2 template
      ansible.builtin.template:
        src: templates/index.html.j2
        dest: "{{ site_root }}/index.html"
        owner: root
        group: root
        mode: "0644"

    - name: Configure Nginx virtual host on port 8008
      ansible.builtin.copy:
        dest: /etc/nginx/conf.d/ansible-demo.conf
        owner: root
        group: root
        mode: "0644"
        content: |
          server {
              listen 127.0.0.1:{{ site_port }};
              server_name _;
              root {{ site_root }};
              index index.html;
          }
      notify: Reload nginx

    - name: Ensure nginx service is started and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
EOF

ansible-playbook --syntax-check site.yml && ansible-playbook -K site.yml
# 首次下发：Gathering Facts ok；dnf/file/template/copy changed；service ok；HANDLER Reload nginx changed
# PLAY RECAP: node2 ok=7 changed=5 unreachable=0 failed=0
```

```bash
# —— 验证渲染页面、SELinux 上下文、tree 命令，并二次重跑实证幂等性 ——
ansible web -m ansible.builtin.shell -a 'curl -sS http://127.0.0.1:8008; ls -Z /var/www/ansible-demo/index.html; tree /var/www/ansible-demo'
# Host: node2 / Environment: staging；httpd_sys_content_t；tree 输出 1 directory, 1 file
ansible-playbook -K site.yml
# PLAY RECAP: node2 ok=6 changed=0（全部绿色 ok，Handler 未触发）
```

```bash
# —— 追加响应头：先 --check --diff 预演差异，再正式下发触发热重载并验证 ——
sed -i 's|index index.html;|index index.html;\n              add_header X-Managed-By Ansible;|' site.yml
ansible-playbook --check --diff -K site.yml
# 打印 diff：+    add_header X-Managed-By Ansible;，预测 ok=7 changed=2（含模拟 Handler）
ansible-playbook -K site.yml
# PLAY RECAP: node2 ok=7 changed=2（仅配置任务 + Reload nginx 变更）
ansible web -m ansible.builtin.shell -a 'curl -i -sS http://127.0.0.1:8008 | head -n 10'
# HTTP/1.1 200 OK，含响应头 X-Managed-By: Ansible
```

```bash
# —— 编写 cleanup.yml 声明式清理演示站点，核对 8008 端口释放 ——
cat << 'EOF' > cleanup.yml
---
- name: Remove ansible demo site from web servers
  hosts: web
  become: true

  tasks:
    - name: Remove Nginx demo config
      ansible.builtin.file:
        path: /etc/nginx/conf.d/ansible-demo.conf
        state: absent
      notify: Reload nginx

    - name: Remove demo web root
      ansible.builtin.file:
        path: /var/www/ansible-demo
        state: absent

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
EOF

ansible-playbook -K cleanup.yml
# PLAY RECAP: node2 ok=4 changed=3（两项删除 + Reload nginx）
ansible web -m ansible.builtin.shell -a 'ls -la /etc/nginx/conf.d; ss -lnt | grep -E ":(80|8008|8088)\b"'
# 仅剩 ha-test.conf，仅监听 80 与 8088（8008 已释放）
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `ansible.cfg` 接管与清单解析 | `ansible --version`、`ansible-config dump --only-changed`、`ansible-inventory --graph --vars` | 读 `./ansible.cfg`，解析 `@lab`/`@control`/`@web` 与 `env_name=staging` | ✅ |
| `Ad-Hoc` 连通性与模块对照 | `ansible lab -m ansible.builtin.ping`、`command` vs `shell` | 双机 `pong`；`command` 不解析管道，`shell` 算出 `6` | ✅ |
| 首次 Playbook 部署与渲染 | `ansible-playbook -K site.yml`、`curl :8008`、`ls -Z`、`tree` | 渲染出 `node2`/`staging`、保留 `httpd_sys_content_t`、`ok=7 changed=5` | ✅ |
| 二次重跑幂等性 | 不改配置重跑 `ansible-playbook -K site.yml` | 全部任务绿色且不触发 Handler | ✅ `ok=6 changed=0` |
| `--check --diff` 预演与 Handler | 追加 `add_header` 后 `--check --diff`、再执行并 `curl -i` | 先打印行级 diff，正式下发触发重载并返回 `X-Managed-By: Ansible` | ✅ `ok=7 changed=2` |
| `cleanup.yml` 声明式清理 | `ansible-playbook -K cleanup.yml`、查 `conf.d` 与 `ss -lnt` | 删配置与站点目录、重载 Nginx、释放 `8008` | ✅ `ok=4 changed=3` |
| `node2` 整机重启后持久性 | 重启 `node2` 后复验 | 服务自启持久 | 未验证（临时演示站点已清理，保留 `tree` 与 `node1` `~/ansible-lab`） |

## 踩坑

- 在家目录 `~`（而非 `~/ansible-lab`）下建了 `templates/` 和 `site.yml` 并执行 `ansible-playbook --syntax-check site.yml` → 报 `[WARNING]: provided hosts list is empty` 与 `Could not match supplied host pattern, ignoring: web` → 当前工作目录无 `ansible.cfg`，Ansible 回退读取全局 `/etc/ansible/ansible.cfg` 与空的 `/etc/ansible/hosts` → `mv ~/templates ~/site.yml ~/ansible-lab/` 并 `cd ~/ansible-lab` 后复验无警告通过。

## 卡点 / 没想明白的

- 课堂现场追问了 5 个细节并逐一拆清：`ssh -o`（临时传 SSH 选项，主次裁决不展开）、受管机 Python 依赖与 `raw` 例外、`wc -c` 作用（辅助统计字节验证管道，不深究）、YAML 为什么多数纯文本不加引号而 `"0644"` 与 `"{{"` 必须加引号，以及 Nginx `add_header` 自定义响应头用法。

## 面试题（5 道，对话中作答后批改）

1. （复述）系统里原本就有 `/etc/ansible/ansible.cfg`，而我们在 `~/ansible-lab/` 里又新建了一个 `ansible.cfg`。当你在 `~/ansible-lab/` 目录下执行 `ansible` 时，Ansible 最终会优先加载哪一个配置文件？
<details><summary>批改要点</summary>

优先加载当前工作目录 `~/ansible-lab/` 下的 `./ansible.cfg`（完整优先级：`ANSIBLE_CONFIG` 环境变量 > `./ansible.cfg` > `~/.ansible.cfg` > `/etc/ansible/ansible.cfg`）。1 分。
</details>

2. （解释原因）为什么今天跑 `ansible web -m ansible.builtin.shell -a 'ls -la ...'` 这种只读查看命令时，输出状态依然显示黄色的 `CHANGED`，而不是绿色的 `ok`？
<details><summary>批改要点</summary>

`shell`（和 `command`）模块只原样传递自由命令字符串执行，Ansible 引擎无法判断该命令是否修改了目标系统状态，因此保守地一律报 `CHANGED`。1 分。
</details>

3. （应用新场景）如果现在要把写好的 `site.yml` 部署到线上服务器，为了在不真正改动线上机器的前提下，提前看清楚到底会修改哪个文件的哪几行，应该在 `ansible-playbook -K site.yml` 中加上哪两个关键命令行选项？
<details><summary>批改要点</summary>

`--check`（Dry Run 演练不真改）和 `--diff`（打印行级变更差异）。1 分。
</details>

4. （排障）今天你把 `templates/` 和 `site.yml` 建在 `~`（家目录）下并运行 `ansible-playbook --syntax-check site.yml` 时，终端突然报出 `provided hosts list is empty` 和 `Could not match supplied host pattern, ignoring: web`，为什么会找不到明明已经写好的 `web` 组？
<details><summary>批改要点</summary>

当前目录 `~` 下没有 `./ansible.cfg`，Ansible 回退读取全局 `/etc/ansible/ansible.cfg`（指向空的 `/etc/ansible/hosts`），因此找不到建在 `~/ansible-lab/inventory.ini` 里的 `web` 主机组。1 分。
</details>

5. （反事实）在 `site.yml` 中，假如没有把平滑重载 Nginx 的动作放进 `handlers:` 里用 `notify` 触发，而是直接作为普通任务写进 `tasks:` 列表，那么每次重跑一遍 Playbook 会对线上 Nginx 造成什么影响？
<details><summary>批改要点</summary>

即使配置没有任何改动，每次重跑 Playbook 也都会无条件执行一次 Nginx 重载（多余操作，若为 `restarted` 还会导致业务闪断）；放入 `handlers:` 配合 `notify` 仅在配置真正 `changed` 时才触发。1 分。
</details>

作答结果：5/5。最薄弱点：无（注意记住第 4 题中真正未定义 `web` 组的是全局默认清单 `/etc/ansible/hosts`）。

## 复习记录

起算日是 12-02。

- [x] D+1（12-03，2/2（合并复习，六题合计 5.5/6，不是本篇单独 6 题）；答对 `~` 无 `ansible.cfg` 回退读 `/etc/ansible/ansible.cfg` 致找不到 `web` 组（已顺带厘清定义主机组的是其默认指向的 `/etc/ansible/hosts`），以及省略 `-m` 默认 `command` 不经 Shell 解析管道 `|`）
- [x] D+3（12-05，1/1（合并复习，六题合计 6/6，不是本篇单独 6 题）；答对 `ansible.builtin.ping` 底层验证 SSH（或本地）连接与受管机 Python 执行环境）
- [x] D+7（12-09，0.5/1（合并复习，四篇六题合计 4.0/6，不是本篇单独 6 题）；答出 `mode` 为字符串防误解及 `site_port` 为整数，但漏答 `0644` 不加引号会触发 YAML 八进制/十进制数字解析错乱的具体原因）
