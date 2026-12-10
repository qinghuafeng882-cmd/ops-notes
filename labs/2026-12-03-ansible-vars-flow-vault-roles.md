# Ansible 进阶：变量分层、流程控制、Vault 与 Roles 模块化

- 日期：2026-12-03（Asia/Shanghai）
- 考点：运维扩展 —— Ansible `group_vars` / `host_vars` 与 `-e` 优先级、`loop` / `register` / `when`、`changed_when` / `failed_when`、`Ansible Vault`（`AES-256`）+ `no_log: true`、`Roles` 目录结构（`defaults` vs `vars`）。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox），`node1`（控制节点，`~/ansible-lab`，`ansible-core 2.16.19` / `Python 3.12.13`）、`node2`（受管节点，已装 `docker-ce`），用户 `fqh`
- 状态：完成（双机 `ping` 基线核对、拆分 `group_vars`/`host_vars` 并实证 `-e` 最高优先级、`flow_demo.yml` 双节点 `loop`/`register`/`when` 分流、`ansible-vault` 加密 `secrets.yml` 并验证无密码拦截与 `-v` + `no_log: true` 屏蔽为 `censored`、初始化并跑通 `motd_banner` Role 及二次重跑幂等、声明式清理双节点 `/tmp/ansible-flow`；未单独执行整机重启验收）
- 来源：课堂终端记录。归档时没有重跑

## 目标

在 `node1` 的 `~/ansible-lab` 项目基础上，脱离单文件硬编码：使用 `group_vars/` 与 `host_vars/` 分层管理变量、用 `loop`/`register`/`when` 在 `node1` 与 `node2` 异构节点上实现条件分支、用 `Ansible Vault` 与 `no_log: true` 保护静态及运行期机密，并重构为标准 `Roles` 目录结构运行与清理。

## 关键概念

- **变量分层与覆盖优先级（由低到高）**：
  1. `roles/<角色>/defaults/main.yml`：最低优先级，专供外部覆盖的默认值；
  2. `inventory` 组变量 < `group_vars/all.yml` < `group_vars/<组名>.yml`（同级 Playbook 目录高于清单目录）；
  3. `inventory` 主机变量 < `host_vars/<主机名>.yml`；
  4. `ansible_facts` < Play `vars:` < `vars_files:` < `roles/<角色>/vars/main.yml`（高优先级内部常量，会反过来盖住 `group_vars`/`host_vars`）；
  5. **Extra Vars（`-e` / `--extra-vars`）**：命令行传入，优先级最高，强制覆盖上述所有来源。
- **流程控制与状态修正**：
  - `loop:` 配合 `{{ item }}` 批量执行重复任务；`register:` 将任务结果对象（含 `rc`、`stdout` 等）存入变量。
  - `when:` 后直接写表达式（**不加 `{{ }}`**）；写成多行 YAML 列表时多项为**逻辑与（AND）**；不满足时输出蓝色 `skipping`（`PLAY RECAP` 中 `ok` 不包含 `skipped`）。
  - `changed_when: false` 让只读 `command`/`shell` 探测不再保守报 `CHANGED`；`failed_when: false` 防止预期内的非零返回码（如未装包返回 `rc=1`）直接判 `FAILED` 中止后续任务。
- **机密双层防护（`Ansible Vault` + `no_log: true`）**：
  - `ansible-vault` 使用 `AES-256` 对文件做**静态加密**（文件头 `$ANSIBLE_VAULT;1.1;AES256`），未给密码直接运行会报 `Attempting to decrypt but no vault secrets found`，需传 `--ask-vault-pass`（人工交互）或 `--vault-password-file`（自动化流水线）。
  - `Vault` 不保护运行期内存传参；加上任务级 `no_log: true` 后，即使在 `-v` 详细模式下也会屏蔽参数与返回值，输出 `"censored"`。
- **标准化 `Roles` 目录**：`ansible-galaxy role init roles/<角色名>` 生成固定目录结构（`roles/` 下每个直接子目录即为一个独立 Role，如 `motd_banner` 整块是角色名，其中 `motd` 指 Message Of The Day 登录横幅）。Role 内的 `tasks/main.yml` 和 `handlers/main.yml` 直接以 `- name:` 列表开头（不套 `hosts:`/`tasks:`/`handlers:` 外层键），模板写 `src: banner.j2` 自动从本 Role 的 `templates/` 目录查找。

## 关键步骤

```bash
# —— node1 核对现有 ~/ansible-lab、Vault/Galaxy 工具版本与双机基线连通 ——
cd ~/ansible-lab && pwd && ls -la
# 包含 ansible.cfg, cleanup.yml, inventory.ini, site.yml, templates/
ansible-vault --version | head -n 2 && ansible-galaxy --version | head -n 2 && ansible lab -m ansible.builtin.ping -o
# ansible-vault/ansible-galaxy [core 2.16.19], config=/home/fqh/ansible-lab/ansible.cfg
# node1 | SUCCESS => ... "ping": "pong"；node2 | SUCCESS => ... "ping": "pong"
```

```bash
# —— 精简 inventory.ini 拓扑，拆分 group_vars/ 与 host_vars/ 并验证 -e 最高优先级 ——
cd ~/ansible-lab
mkdir -p group_vars host_vars

cat << 'EOF' > inventory.ini
[control]
node1 ansible_connection=local

[web]
node2

[lab:children]
control
web
EOF

cat << 'EOF' > group_vars/all.yml
---
env_name: dev
ops_banner: "Managed by Ansible Lab"
node_role: generic
EOF

cat << 'EOF' > group_vars/web.yml
---
env_name: staging
node_role: web-server
EOF

cat << 'EOF' > host_vars/node2.yml
---
node_role: web-docker-host
EOF

cat << 'EOF' > vars_demo.yml
---
- name: Verify variable precedence across lab hosts
  hosts: lab
  gather_facts: false

  tasks:
    - name: Print resolved host variables
      ansible.builtin.debug:
        msg: "env={{ env_name }}, role={{ node_role }}, banner={{ ops_banner }}"
EOF

ansible-inventory --graph --vars
ansible-playbook vars_demo.yml
# node1: env=dev, role=generic, banner=Managed by Ansible Lab
# node2: env=staging, role=web-docker-host, banner=Managed by Ansible Lab
ansible-playbook vars_demo.yml -e "env_name=prod node_role=cli-override"
# node1 与 node2 的 env 与 role 均被强制覆盖为 prod / cli-override；banner 保持不变
```

```bash
# —— flow_demo.yml：在双节点演练 loop 建目录、register 探测 Docker 与 when 条件分流 ——
cat << 'EOF' > flow_demo.yml
---
- name: Demonstrate loop, register, and when across lab hosts
  hosts: lab

  tasks:
    - name: Create baseline directories in /tmp/ansible-flow
      ansible.builtin.file:
        path: "/tmp/ansible-flow/{{ item }}"
        state: directory
        mode: "0755"
      loop:
        - logs
        - conf

    - name: Check whether docker-ce RPM is installed
      ansible.builtin.command: rpm -q docker-ce
      register: docker_pkg
      changed_when: false
      failed_when: false

    - name: Drop Docker marker file only on RedHat hosts with docker-ce
      ansible.builtin.copy:
        dest: /tmp/ansible-flow/conf/docker-host.flag
        mode: "0644"
        content: |
          host={{ ansible_facts['hostname'] }}
          package={{ docker_pkg.stdout }}
      when:
        - docker_pkg.rc == 0
        - ansible_facts['os_family'] == "RedHat"

    - name: Report hosts without docker-ce
      ansible.builtin.debug:
        msg: "Host {{ ansible_facts['hostname'] }} has no docker-ce (rc={{ docker_pkg.rc }})"
      when: docker_pkg.rc != 0
EOF

ansible-playbook --syntax-check flow_demo.yml && ansible-playbook flow_demo.yml
# node1: ok=4 changed=1 skipped=1（跳过写入标记文件，打印 has no docker-ce (rc=1)）
# node2: ok=4 changed=2 skipped=1（写入 docker-host.flag，跳过无 Docker 提示）
```

```bash
# —— Ansible Vault 静态加密 secrets.yml，验证无密码拦截、--ask-vault-pass -v 屏蔽与 0600 权限 ——
cat << 'EOF' > secrets.yml
---
vault_app_token: "LabDemoToken-2026"
EOF

cat << 'EOF' > vault_demo.yml
---
- name: Deploy vault-protected secret file to web servers
  hosts: web
  gather_facts: false

  vars_files:
    - secrets.yml

  tasks:
    - name: Write application token with mode 0600 and no_log
      ansible.builtin.copy:
        dest: /tmp/ansible-flow/conf/app.secret
        mode: "0600"
        content: "token={{ vault_app_token }}\n"
      no_log: true
EOF

ansible-vault encrypt secrets.yml                  # 交互设置临时 Vault 密码（...）-> Encryption successful
head -n 3 secrets.yml                              # $ANSIBLE_VAULT;1.1;AES256 + 十六进制密文
ansible-playbook vault_demo.yml                    # ERROR! Invalid vars_file ... Attempting to decrypt but no vault secrets found
ansible-playbook --ask-vault-pass -v vault_demo.yml
# changed: [node2] => {"censored": "the output has been hidden due to the fact that 'no_log: true' was specified for this result", "changed": true}
ansible web -m ansible.builtin.command -a 'ls -l /tmp/ansible-flow/conf/app.secret'
# -rw-------. 1 fqh fqh 24 ... /tmp/ansible-flow/conf/app.secret
```

```bash
# —— 初始化 motd_banner Role、串联变量覆盖与 Handler，重跑验证幂等并清理双节点临时目录 ——
mkdir -p roles && ansible-galaxy role init roles/motd_banner && find roles/motd_banner | sort

cat << 'EOF' > roles/motd_banner/defaults/main.yml
---
env_name: "default-env"
node_role: "default-role"
banner_dir: "/tmp/ansible-flow/conf"
banner_dest: "{{ banner_dir }}/role-banner.txt"
EOF

cat << 'EOF' > roles/motd_banner/templates/banner.j2
Host: {{ ansible_facts['hostname'] }}
Env: {{ env_name }}
Role: {{ node_role }}
EOF

cat << 'EOF' > roles/motd_banner/tasks/main.yml
---
- name: Ensure banner directory exists
  ansible.builtin.file:
    path: "{{ banner_dir }}"
    state: directory
    mode: "0755"

- name: Render host banner from role template
  ansible.builtin.template:
    src: banner.j2
    dest: "{{ banner_dest }}"
    mode: "0644"
  notify: Log banner update
EOF

cat << 'EOF' > roles/motd_banner/handlers/main.yml
---
- name: Log banner update
  ansible.builtin.debug:
    msg: "Role handler triggered on {{ ansible_facts['hostname'] }}"
EOF

cat << 'EOF' > role_demo.yml
---
- name: Apply motd_banner role across lab hosts
  hosts: lab

  roles:
    - motd_banner
EOF

ansible-playbook --syntax-check role_demo.yml && ansible-playbook role_demo.yml
# node1/node2: ok=4 changed=1，各自触发 motd_banner : Log banner update
ansible lab -m ansible.builtin.command -a 'cat /tmp/ansible-flow/conf/role-banner.txt'
# node1 -> Env: dev / Role: generic；node2 -> Env: staging / Role: web-docker-host

ansible-playbook role_demo.yml
# 二次重跑：node1 与 node2 均 ok=3 changed=0（幂等，未触发 Handler）

ansible lab -m ansible.builtin.file -a 'path=/tmp/ansible-flow state=absent'
ansible lab -m ansible.builtin.shell -a 'test ! -e /tmp/ansible-flow && echo cleaned'
# node1 与 node2 均返回 cleaned（保留控制节点 ~/ansible-lab）
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `group_vars` / `host_vars` 与 `-e` | `ansible-inventory --graph --vars`、`vars_demo.yml`、`vars_demo.yml -e ...` | `node2` 依次按 `all` < `web` < `host_vars` < `-e` 解析 | ✅ |
| `loop` / `register` / `when` 分流 | `ansible-playbook flow_demo.yml` | 双机均 `ok=4 skipped=1`，`node2` 写标记文件，`node1` 打印提示 | ✅ |
| `Vault` 拦截与 `no_log` 屏蔽 | `head -n 3 secrets.yml`、无密码与 `--ask-vault-pass -v` 对照、`ls -l` | 磁盘为 `AES256` 密文；无密码报错；`-v` 输出 `censored` 且权限 `0600` | ✅ |
| `Role` 结构、覆盖与重跑幂等 | `role_demo.yml` 跑两遍、`cat role-banner.txt` | `defaults` 被 `group_vars`/`host_vars` 覆盖；二次重跑 `changed=0` | ✅ |
| 双节点演练残留清理 | `ansible lab -m ansible.builtin.file ... state=absent`、`test ! -e` | `node1` 与 `node2` `/tmp/ansible-flow` 均删除 | ✅ `cleaned` |
| 整机重启后控制机工作区与持久性 | 重启后核查 | 控制机 `~/ansible-lab` 留存 | 未验证（临时路径已清理） |

## 踩坑

- 全程实操未出现意外命令报错或拼写失误；故意不传密码运行 `ansible-playbook vault_demo.yml` 触发 `Attempting to decrypt but no vault secrets found` 为预期安全拦截。

## 卡点 / 没想明白的

- 课堂现场追问了两个核心细节：
  1. `censored` 的含义（`no_log: true` 将任务参数与返回值替换为屏蔽提示，防敏感信息在终端/日志外泄）；
  2. `motd_banner` 中的 `motd`（Message Of The Day，登录欢迎横幅）与角色命名边界（整块 `motd_banner` 是单个 Role 名称，并非按 `_` 切分）。
- 课后 5 题实测 `3.5/5`，暴露 2 个记忆/拼写卡点：
  1. 第 3 题遗忘了通过命令行最高优先级覆盖变量的 `-e` / `--extra-vars` 参数；
  2. 第 4 题将 `--ask-vault-pass` 误拼为 `--ask-valut-pass`（`v-a-u-l-t`）。

## 面试题（5 道，对话中作答后批改）

1. （复述）在标准 `Role` 目录中，`defaults/main.yml` 和 `vars/main.yml` 都可以写变量。如果想让某个默认变量能被外部 `group_vars/` 或 `host_vars/` 轻松覆盖，应该放进哪一个文件里？
<details><summary>批改要点</summary>

`defaults/main.yml`。它在 Ansible 变量优先级中最低，专为外部覆盖设计；而 `vars/main.yml` 优先级高于 `group_vars`/`host_vars`。1 分。
</details>

2. （解释原因）已经用 `ansible-vault encrypt` 把 `secrets.yml` 加密存在磁盘上了，为什么在 `vault_demo.yml` 下发密钥的任务里还要额外加上 `no_log: true`？
<details><summary>批改要点</summary>

`ansible-vault` 只保护磁盘上的静态密文；执行剧本时控制机会先解密并把明文参数传给模块，加上 `no_log: true` 可防止在 `-v` 详细模式或报错时把参数与返回值泄露到终端或日志（输出替换成 `censored`）。1 分。
</details>

3. （应用新场景）今天 `host_vars/node2.yml` 已经把 `node2` 的 `node_role` 定义成了 `web-docker-host`。如果临时执行剧本想在不改任何 YAML 文件的前提下，通过命令行强行把这次的 `node_role` 覆盖成 `canary`，应该在 `ansible-playbook` 命令里加上什么参数（写出参数标志与用法即可）？
<details><summary>批改要点</summary>

使用 `-e`（或 `--extra-vars`），如 `ansible-playbook role_demo.yml -e "node_role=canary"`；Extra Vars 优先级最高。0 分（作答遗忘）。
</details>

4. （排障）执行用到 Vault 加密文件 `secrets.yml` 的剧本时，控制节点报错 `Attempting to decrypt but no vault secrets found`，如果想在命令行交互式输入解密密码再运行，应该加上哪个选项？
<details><summary>批改要点</summary>

`--ask-vault-pass`。0.5 分（概念准确但误拼为 `--ask-valut-pass`，正确拼写为 `vault`）。
</details>

5. （反事实）在今天的 `flow_demo.yml` 中，假如把检查 `rpm -q docker-ce` 任务里的 `failed_when: false` 删掉再跑一遍，没有装 Docker 的 `node1` 执行到这一步及后续任务时会发生什么？
<details><summary>批改要点</summary>

未装 `docker-ce` 的 `node1` 执行 `rpm -q docker-ce` 返回非零退出码（`rc=1`），Ansible 会直接将该任务判定为 `FAILED` 并中止 `node1` 后续所有任务（不会再往下走到 `when` 分支）。1 分。
</details>

作答结果：3.5/5。最薄弱点：命令行最高优先级传参 `-e` / `--extra-vars` 遗忘，以及 `--ask-vault-pass` 拼写失误（`vault` 错写为 `valut`）。

## 复习记录

起算日是 12-03。

- [x] D+1（12-04，3/3（合并复习，三篇六题合计 5.5/6，不是本篇单独 6 题）；复测攻克昨日卡点：准确写出命令行覆盖 `-e "node_role=canary"` 与 `--ask-vault-pass` 正确拼写，并答对 `when` 多行列表为逻辑与（AND））
- [x] D+3（12-06，2/2（合并复习，六题合计 5.5/6，不是本篇单独 6 题）；答对 `roles/*/vars/main.yml` 优先级高于 `group_vars/web.yml`（`internal` 覆盖 `staging`），以及只读 `command` 模块默认保守记 `changed` 需加 `changed_when: false`）
- [x] D+7（12-10，2/2（合并复习，两篇六题合计 5.5/6，不是本篇单独 6 题）；巩固攻克 `--ask-vault-pass` 准确拼写及 `failed_when: false` 防止非零退出码中断后续任务，顺带厘清 Ansible 失败仅中止当前失败主机的后续任务而非全Playbook全部主机）
