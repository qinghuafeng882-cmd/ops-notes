# W11 第二课：CD 自动化交付联动 node1/node2 与零中断回滚

- 日期：2026-12-11（Asia/Shanghai）
- 考点：运维扩展 —— `Continuous Delivery`（`GitHub Environment` `production` 人工审批门禁 + `gh release create`）、`node1` 内网 `Pull` 驱动 Ansible 滚动交付 `node2` K3s（`RollingUpdate` `maxUnavailable: 0` / `maxSurge: 1` / `progressDeadlineSeconds`、`KUBECONFIG` 非交互环境变量注入、`block/rescue` 自动 `kubectl rollout undo`）、配置漂移与 `git revert` 持久回滚，以及 CI `/healthz` 门禁补漏。不是 RHCSA EX200
- 环境：宿主机 Windows（Git Bash + `gh` CLI，独立仓库 `~/Documents/学习/cicd-demo`）+ 云端 GitHub Actions / Releases / `GHCR`（`ghcr.io`）+ `node1`（`192.168.56.11`，Rocky Linux 10.2，`~/ansible-lab` 控制端、`Mem 1.9Gi`/`available 774Mi`）+ `node2`（`192.168.56.12`，Rocky Linux 10.2，K3s `v1.37.3+k3s1` + Traefik `NodePort 30080/30443`，`Mem 2.9Gi`/`available 1.4Gi`）
- 状态：完成（`production` 审批发布 `sha-40c7047`、`Dockerfile` 漏改排障与 `sha-fe889c4` 健康上线、二次运行 `changed=0` 幂等验收、`v3-bad` `sha-316106b` 不断流自动 `rollout undo` 回滚、`git revert` + `/healthz` CI 门禁补全并升级至 `sha-af4ac5b` 及课末集群清理全部通过）
- 来源：课堂终端记录。归档时没有重跑

## 目标

打通「云端 CI 过门禁与审批发版 → 内网 `node1` 拉取已审批不可变 `SHA` 版本经 Ansible 滚动交付至 `node2` K3s → 故障不断流自动回滚与 `git revert` 消除配置漂移」的完整 CD 自动化交付闭环。

## 关键概念

- **内网 CD 架构选型取舍**：
  - **云端直接 `Push`（SSH/`kubeconfig`）**：`192.168.56.11/12` 位于私有局域网不可达，且集群高权限凭据不宜托管至外部公网 CI；
  - **公开库装 `Self-hosted Runner`**：GitHub 官方明确不建议在公开仓库使用自托管运行器——任意外部人员均可通过 Fork 提 `PR` 在内网宿主机直接执行恶意代码并横向渗透；
  - **集群内部署 `Argo CD` 全套 GitOps 控制器**：生产大型集群主流 `Pull` 方案，但全套常驻组件内存占用高，`node2` 仅有 `2.9Gi` 总内存，不适合硬塞；
  - **本课方案（云端 `Environment` 审批发布 + 内网 `node1` `Pull` + Ansible 编排 `node2`）**：凭据不出内网、零重型常驻组件，并串联 GitHub Release + Ansible + K3s + Traefik 全链路。
- **GitHub `Environment` 审批门禁与跨 Job 传递**：
  - 文档提示（已在公开仓实测验证）：GitHub 免费版在**公开仓库**支持 `Environment` 与 `Required reviewers` 人工审批（私有仓免费版不支持）；需**先**在网页配置好 `production` 审批人再推代码，否则首次执行会自动新建无审批保护的空环境。
  - 流水线 `build-and-push` 通过步骤输出 `$GITHUB_OUTPUT` 与作业 `outputs:` 暴露精准短哈希 `image_tag`；`release` 作业配 `needs: build-and-push`、`environment: name: production` 与局部 `permissions: contents: write`，用 `gh release create ... --repo ... --target ...` 发布 `sha-<短哈希>` Release。
- **`RollingUpdate` 防断流与推进超时**：
  - `maxUnavailable: 0`：更新期间禁止减少可用旧副本数，必须先等新 Pod 通过 `readinessProbe` 就绪接流再销毁旧 Pod，保证升级与失败回滚全程不断流；
  - `maxSurge: 1`：更新期间允许比期望副本数临时多起 `1` 个 Pod；
  - `progressDeadlineSeconds: 30`：推进停滞超过 `30s` 即判定失败（K8s 默认 `600s`），但控制器**不会自行回滚**，需由 CD 剧本捕捉 `kubectl rollout status` 非 0 退出码去执行 `rollout undo`。
- **Ansible 非交互式 `KUBECONFIG` 与 `block/rescue`**：
  - K3s 的 `kubectl` 包装器未设 `KUBECONFIG` 时默认读取 `0600 root:root` 的 `/etc/rancher/k3s/k3s.yaml`，Ansible 非交互 SSH 不加载 `~/.bashrc`，因此必须在 `block` 级显式注入 `environment: { KUBECONFIG: /home/fqh/.kube/config }`（无需提权 `become: false`）；
  - `block` 内任一步失败立即跳进 `rescue`：先查 `kubectl get rs` 确认存在 `>= 2` 个版本再跑 `kubectl rollout undo` 与等待恢复，最后用 `ansible.builtin.fail` 显式红字终止（防止掩盖发布失败事实）。
- **双层回滚配合（运行态止血 + 源码态消漂移）**：
  - `kubectl rollout undo` 只把集群拉回旧 `ReplicaSet`（会留下一份与 Git 主干不一致的**配置漂移**，且复用旧 `ReplicaSet` 并生成更高编号如 `REVISION 4`）；
  - 事后必须回到 Git 仓库用 **`git revert`** 生成反向提交修复主干并重新走完发布流程（共享主干禁止用 `git reset` 强推抹除历史），同时补全 CI 门禁堵住漏洞。
- **`kubectl get all` 与脚本/变量常识**：
  - `kubectl get all` 只查询 K8s API 划分的 `all` 类别（常用工作负载与 `Service`），**不包含** `Ingress`、`PVC`/`PV`、`ConfigMap`/`Secret` 与 `CRD`；清理复核必须显式加 `,ingress,pvc`；
  - 变量引用区分：Shell 脚本用 `"$VAR"`、Ansible 模板用 `{{ var }}`、GitHub Actions 表达式用 `${{ expr }}`；脚本首行写 `#!/usr/bin/env bash` 从 `$PATH` 动态寻址，比写死 `/bin/bash` 更具跨平台可移植性。

## 关键步骤

```bash
# —— Step 1：三端基线摸底（node1 / node2 / 宿主机 Git Bash） ——
# node1：
cd ~/ansible-lab
free -h                                                    # Mem 1.9Gi, available 774Mi
ansible lab -m ansible.builtin.ping -o                     # node1/node2 pong
curl -sS -o /dev/null -w "direct_status=%{http_code}\n" --connect-timeout 5 --max-time 8 https://api.github.com/zen   # direct_status=200
curl -sS -o /dev/null -w "proxy_status=%{http_code}\n" --connect-timeout 5 --max-time 8 -x http://10.0.2.2:10808 https://api.github.com/zen   # proxy_status=200

# node2：
free -h                                                    # Mem 2.9Gi, available 1.4Gi
systemctl is-active k3s nginx prometheus-node-exporter docker   # 4 项均 active
kubectl get all,ingress,pvc                                # 仅 service/kubernetes
kubectl -n kube-system get pods,svc                        # 4 系统组件 Running，traefik NodePort 30080/30443

# 宿主机 Git Bash：
cd ~/Documents/学习/cicd-demo
git status && git log -n 3 --oneline && gh auth status     # 工作树干净，停在 d419b1c，gh 登录正常（含 repo, workflow）
```

```bash
# —— Step 2：GitHub 配好 production Required reviewers 后，升级应用与工作流（经历 Dockerfile 漏改排障后修补上线 v2） ——
# 宿主机 Git Bash（首次提交 40c7047 写入 default.conf、index.html v2、.github/workflows/ci.yml，因长代码块遗漏 Dockerfile）：
# Run 48680556075：lint-and-test (13s) -> build-and-push (23s) -> release 停在 waiting 等待审批 -> 网页 Approve 后产出 Release sha-40c7047

# 修补 Dockerfile 后提交推送（fe889c4）：
cd ~/Documents/学习/cicd-demo
cat << 'EOF' > Dockerfile
FROM nginx:alpine
COPY default.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
EOF
git diff && git add Dockerfile && git commit -m "fix: copy default.conf into image for healthz probe" && git push
# Run 48702598413（1m33s）+ 网页 Approve 产出 Release sha-fe889c4
```

```yaml
# —— 附：Step 2 关键新增片段（default.conf 与 .github/workflows/ci.yml 新增部分） ——
# default.conf:
server {
    listen 80;
    default_type text/plain;
    location = /healthz { access_log off; return 200 "healthy\n"; }
    location / { root /usr/share/nginx/html; index index.html; }
}

# .github/workflows/ci.yml（在 build-and-push 增加 outputs 与 extract_sha，并新增 release 作业）：
  build-and-push:
    outputs:
      image_tag: ${{ steps.extract_sha.outputs.image_tag }}
    steps:
      - name: Export immutable SHA tag
        id: extract_sha
        env:
          META_TAGS: ${{ steps.meta.outputs.tags }}
        run: |
          SHA_TAG=$(printf '%s\n' "$META_TAGS" | grep -m1 -oE 'sha-[0-9a-f]+')
          [ -n "$SHA_TAG" ]
          echo "image_tag=$SHA_TAG" >> "$GITHUB_OUTPUT"

  release:
    needs: build-and-push
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://github.com/${{ github.repository }}/releases/tag/${{ needs.build-and-push.outputs.image_tag }}
    permissions:
      contents: write
    steps:
      - name: Publish approved release tag
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          REPO_NAME: ${{ github.repository }}
          RELEASE_TAG: ${{ needs.build-and-push.outputs.image_tag }}
          IMAGE_REF: ghcr.io/${{ github.repository }}:${{ needs.build-and-push.outputs.image_tag }}
          TARGET_SHA: ${{ github.sha }}
        run: |
          if gh release view "$RELEASE_TAG" --repo "$REPO_NAME" >/dev/null 2>&1; then
            echo "Release $RELEASE_TAG already exists, skipping."
          else
            gh release create "$RELEASE_TAG" --repo "$REPO_NAME" --target "$TARGET_SHA" \
              --title "Release $RELEASE_TAG" --notes "Approved image: $IMAGE_REF"
          fi
```

```bash
# —— Step 3：node1 编写 cd_deploy.yml 联动 node2 部署、排障与二次幂等验收 ——
# 首次拉取 sha-40c7047 时因 Dockerfile 漏拷贝 default.conf，node1 rollout status 27.7s 超时失败（冷启动无历史报 no rollout history found）；
# 在 node2 查 events：Pulled in 4.189s -> Readiness probe failed: HTTP probe failed with statuscode: 404，确认根因。
# 修补 fe889c4 发布后再次在 node1 执行交付并在 node2 验收：
# node2：
kubectl get deploy,rs,pods,svc,ingress -o wide                # cicd-web 2/2 (sha-fe889c4), 2 Pod 1/1 Running (10.42.0.79/80)
kubectl rollout history deployment/cicd-web                  # REVISION 1, 2

# node1 跨机访问与加固 rescue 冷启动边界后再次幂等验证：
curl -sS --connect-timeout 3 --resolve cicd.lab.example:30080:192.168.56.12 http://cicd.lab.example:30080/          # <h1>CI/CD Demo v2</h1>
curl -sS --connect-timeout 3 --resolve cicd.lab.example:30080:192.168.56.12 http://cicd.lab.example:30080/healthz   # healthy
ansible-playbook --syntax-check cd_deploy.yml
ansible-playbook cd_deploy.yml                               # ok=8 changed=0 failed=0（真幂等）
```

```yaml
# —— 附：node1 ~/ansible-lab/cd_deploy.yml 最终核心结构（精简摘要） ——
- name: W11 CD - Pull approved release and rolling deploy to node2 K3s
  hosts: web
  gather_facts: false
  become: false
  vars:
    github_repo: "<github-user>/cicd-demo"
    deploy_dir: "/home/fqh/k3s-lab/cicd-demo"
    target_tag: ""
  tasks:
    - ansible.builtin.uri: { url: "https://api.github.com/repos/{{ github_repo }}/releases/latest", method: GET, headers: { Accept: "application/vnd.github+json" }, return_content: true }
      register: gh_release
      when: target_tag == ""
      delegate_to: localhost
    - ansible.builtin.set_fact:
        effective_tag: "{{ target_tag if target_tag != '' else gh_release.json.tag_name }}"
        target_image: "ghcr.io/{{ github_repo }}:{{ target_tag if target_tag != '' else gh_release.json.tag_name }}"
    # 创建 deploy_dir 并 copy 写入 cicd-app.yaml（Deployment replicas: 2, progressDeadlineSeconds: 30, RollingUpdate maxUnavailable: 0 / maxSurge: 1, readinessProbe /healthz, livenessProbe /, Service ClusterIP 80, Ingress traefik cicd.lab.example）
    - environment: { KUBECONFIG: /home/fqh/.kube/config }
      block:
        - ansible.builtin.command: { cmd: "kubectl apply -f cicd-app.yaml", chdir: "{{ deploy_dir }}" }
          register: apply_res
          changed_when: "'created' in apply_res.stdout or 'configured' in apply_res.stdout"
        - ansible.builtin.command: { cmd: "kubectl rollout status deployment/cicd-web --timeout=40s" }
          changed_when: false
        - ansible.builtin.uri: { url: "http://192.168.56.12:30080/", headers: { Host: "cicd.lab.example" }, return_content: true }
          register: smoke_res
          failed_when: "'CI/CD Demo' not in smoke_res.content"
          delegate_to: localhost
      rescue:
        - ansible.builtin.command: { cmd: "kubectl get rs -l app=cicd-web -o name" }
          register: rs_res
          changed_when: false
          failed_when: false
        - ansible.builtin.command: { cmd: "kubectl rollout undo deployment/cicd-web" }
          when: "(rs_res.stdout_lines | default([]) | length) >= 2"
        - ansible.builtin.command: { cmd: "kubectl rollout status deployment/cicd-web --timeout=45s" }
          changed_when: false
          when: "(rs_res.stdout_lines | default([]) | length) >= 2"
        - ansible.builtin.fail:
            msg: "Deployment failed! {{ 'Automatically rolled back to previous healthy ReplicaSet.' if (rs_res.stdout_lines | default([]) | length) >= 2 else 'No previous ReplicaSet exists (initial deploy); check kubectl describe/events.' }}"
```

```bash
# —— Step 4：故障发布 sha-316106b 不断流自动回滚 + git revert 消漂移 + CI 补全 /healthz 门禁 ——
# 4A/4B) 宿主机 Git Bash 故意破坏 /healthz（return 200 -> return 500）并改首页为 v3，提交 316106b（Run 48709333563, 2m7s）审批发布：
sed -i 's/Demo v2/Demo v3/' index.html && sed -i 's/return 200/return 500/' default.conf
git status -s && git diff && git add index.html default.conf && git commit -m "feat: bump demo to v3 (broken healthz probe)" && git push
gh release list --limit 3                                    # Latest: Release sha-316106b

# node1 执行部署：27.47s 超时触发 rescue 自动 rollout undo 并红字中止（ok=9 changed=3 rescued=1 failed=1）
ansible-playbook cd_deploy.yml
curl -sS --connect-timeout 3 --resolve cicd.lab.example:30080:192.168.56.12 http://cicd.lab.example:30080/          # <h1>CI/CD Demo v2</h1>
curl -sS --connect-timeout 3 --resolve cicd.lab.example:30080:192.168.56.12 http://cicd.lab.example:30080/healthz   # healthy
# node2 验证：cicd-web-7995ff5fb7 两 Pod 仍为 84m / 10.42.0.79-80 未重启；b4f64bb4c (sha-316106b) 缩容至 0；history 为 1, 3, 4

# 4C) 宿主机 Git Bash 执行 git revert 并加固 scripts/smoke-test.sh 检查 /healthz：
git revert --no-edit HEAD                                    # 提交 bf72a58
cat << 'EOF' > scripts/smoke-test.sh
#!/usr/bin/env bash
set -euo pipefail

if [ $# -lt 1 ]; then
  echo "Usage: $0 <url>" >&2
  exit 1
fi

TARGET_URL="$1"
BODY=$(curl -fsS --connect-timeout 3 "$TARGET_URL")
echo "$BODY" | grep -q "CI/CD Demo"

HEALTH_BODY=$(curl -fsS --connect-timeout 3 "${TARGET_URL}/healthz")
echo "$HEALTH_BODY" | grep -q "healthy"

echo "Smoke test passed: $TARGET_URL"
EOF
git log -n 2 --stat && git status -s && git diff
git add scripts/smoke-test.sh && git commit -m "ci: verify /healthz endpoint in smoke test" && git push   # 提交 af4ac5b, Run 48725662635 (1m28s)

# 审批发布 sha-af4ac5b 后，node1 重新执行 cd_deploy.yml，node2 确认升级为 REVISION 5：
kubectl get deploy,rs,pods -o wide                           # cicd-web 2/2 Running (sha-af4ac5b), 4 个 RS 历史留痕
kubectl rollout history deployment/cicd-web                  # REVISION 1, 3, 4, 5
```

```bash
# —— Step 5：课末清理演示资源并核对双机终态 ——
# node2：
kubectl delete -f ~/k3s-lab/cicd-demo/cicd-app.yaml          # 删除 deployment/service/ingress
kubectl get all,ingress,pvc                                  # 仅剩 service/kubernetes
free -h                                                      # Mem 2.9Gi, available 1.2Gi, Swap 0B used

# node1：
curl -sS -o /dev/null -w "traefik_30080=%{http_code}\n" --connect-timeout 3 --resolve cicd.lab.example:30080:192.168.56.12 http://cicd.lab.example:30080/   # 404
curl -sS -o /dev/null -w "host_nginx_80=%{http_code}\n" --connect-timeout 3 http://192.168.56.12:80/                                                               # 200
ls -la ~/ansible-lab/cd_deploy.yml                           # 5928 bytes 保留

# 宿主机 Git Bash：
gh run list --limit 3                                        # 48725662635, 48709333563, 48702598413 全绿
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `production` 环境审批门禁与 Release 发布 | Run `48680556075` 停在 `waiting` → 网页 Approve → `gh release list` | 未审批前卡在 `release` 门禁，批准后生成 `sha-...` Release | ✅ |
| 健康版 `sha-fe889c4` 滚动上线与跨机访问 | `kubectl get deploy,rs,pods`、`kubectl rollout history`、`node1` `curl` | `2/2 Running`，`/` 返回 `v2`，`/healthz` 返回 `healthy` | ✅ |
| CD 剧本二次执行幂等性 | `ansible-playbook cd_deploy.yml` 二次重跑 | 无变动时仅查证不重建，汇报 `changed=0` | ✅ |
| 坏版本 `sha-316106b` 不断流自动回滚 | `node1` 跑 `cd_deploy.yml`、查 `node2` `pods`/`rs` 与 `node1` `curl` | `27.47s` 超时触发 `rescue` 自动 `undo`；原 Pod `84m` 不断流、`v2` 无感续命 | ✅ |
| `git revert` 消漂移与 CI 门禁补漏 | `git revert --no-edit HEAD` + `smoke-test.sh` 加 `/healthz` + `af4ac5b` 上线 | 消除 Git 漂移，升级为 `REVISION 5`（`2/2 Running`） | ✅ |
| 课末清理与节点余量 | `kubectl delete -f`、`get all,ingress,pvc`、`free -h`、`node1` `curl` | 演示资源清空、`available 1.2Gi`、宿主 `80` 返回 `200`、剧本留存 | ✅ |
| 重启后仍生效 | — | 演示业务资源已在课末清理，`cd_deploy.yml` 与 `cicd-app.yaml` 已落盘 | 未验证（测试资源已清理） |

## 踩坑

- **多文件长代码块粘贴遗漏 `Dockerfile` 导致 `/healthz` 404（且 CI 浅层检查漏放）** → Step 2 将 4 个文件写入与提交全写在一个超长代码块里，提交 `40c7047` 时漏掉了 `Dockerfile` 的 `COPY default.conf`；且 `scripts/smoke-test.sh` 只测了 `/` 导致镜像照常推入 `GHCR`，直到部署到 `node2` 才被 `readinessProbe` 404 拦在 `progressDeadlineSeconds: 30` → 补齐 `Dockerfile` 并重推 `fe889c4` 恢复；在 Step 4C 把 `/healthz` 检查补进 `smoke-test.sh`；并将「多文件修改与 Git 提交拆步、提交前必须 `git status`/`git diff` 核对」写入全局规则 [GEMINI.md](file:///C:/Users/28452/.gemini/GEMINI.md#L53-L54)。
- **首次冷部署失败时 `rescue` 未校验历史版本数引起二次报错** → 第 1 版（`sha-40c7047`）超时后进入 `rescue` 直接执行 `kubectl rollout undo`，报 `error: no rollout history found for deployment "cicd-web"` → 在 `rescue` 增设前置判断 `kubectl get rs -l app=cicd-web -o name` 统计行数 `>= 2` 才执行 `undo`，冷启动失败时优雅跳过并直接报错提示原因。

## 卡点 / 没想明白的

- 课堂按主次裁决与基础补齐讲清：`ansible -o`（单行输出）、`kubectl get all` 仅查 `all` 类别而不含 `Ingress`/`PVC`/`ConfigMap`/`Secret`、`trap '...' EXIT` 退出清理、`docker/metadata-action` 自动生成 `labels` 与 `OCI` 关联、`gh ... --json/-q` 与 `jq`、`Accept` 头、`register`、`debug.msg`、`environment`、三套变量引用边界（`"$VAR"` vs `{{ }}` vs `${{ }}`）、`inventory_hostname` 魔法变量、`via` 词义、`kubectl -o`、`git status -s`、`#!/usr/bin/env bash` 跨平台寻址以及 `git --stat`。
- 课后 5 题实测 `4.5/5`：第 5 题误认为公开库挂 `Self-hosted Runner` 的风险是“坏代码会直接部署到生产环境”，核心漏洞在于**PR 阶段（未合入、未到发布环节）恶意代码就会直接在内网 `node1` 运行器宿主机本地执行**，造成内网凭据泄露与横向渗透 `node2`；第 4 题注意拼写 `/healthz` 并补充 `Dockerfile` 漏加 `COPY default.conf` 根因。

## 面试题（5 道，对话中作答后批改）

1. （复述）在今天的 `Deployment` 清单中，我们配置了 `rollingUpdate.maxUnavailable: 0` 和 `maxSurge: 1`，其中 `maxUnavailable: 0` 在滚动更新过程中起到的核心保护作用是什么？
<details><summary>批改要点</summary>

更新期间禁止减少可用旧副本数（`0` 个不可用），必须先等新启动的 Pod 通过 `readinessProbe` 就绪接流后才销毁旧 Pod，保障升级或失败回滚全程不断流。1 分（已作答：要点完整）。
</details>

2. （解释原因）在 `node1` 编写 `cd_deploy.yml` 时，为什么要在执行 `kubectl` 的 `block` 上显式配置环境变量 `KUBECONFIG: /home/fqh/.kube/config`（而不是像平日在 `node2` 终端那样直接敲 `kubectl`）？
<details><summary>批改要点</summary>

K3s 的 `kubectl` 包装器未设 `KUBECONFIG` 时默认读 `0600 root:root` 的 `/etc/rancher/k3s/k3s.yaml`，而 Ansible 非交互式 SSH 不会加载 `~/.bashrc` 里的 `export KUBECONFIG`，导致普通用户报 `permission denied`。1 分（已作答：完整答出非交互式 SSH 不读 `~/.bashrc` 致权限被拒的链路；口述注意写明环境变量名 `KUBECONFIG`）。
</details>

3. （应用新场景）今天推送破坏了 `/healthz` 的 `v3-bad`（`sha-316106b`）后，`node1` 的 `cd_deploy.yml` 已经触发 `rescue` 自动执行 `kubectl rollout undo` 把 `node2` 恢复到了 `v2`，为什么随后我们依然必须回到宿主机 `Git Bash` 执行一次 `git revert`？
<details><summary>批改要点</summary>

仅集群内回滚会留下「配置漂移」——GitHub 主干与 `Latest Release` 仍停在坏版本 `sha-316106b`，若不通过 `git revert` 反向修复主干并发出新版本，下次自动或手动重跑交付剧本会重新把坏版本推上线。1 分（已作答：准确答出消除配置漂移、防止重跑再拉坏版本）。
</details>

4. （排障）今天第一次运行 `cd_deploy.yml` 超时失败时，我们查 `node2` 的 `kubectl get events` 看到 `Pulled ... in 4.189s` 以及 `Readiness probe failed: HTTP probe failed with statuscode: 404`。这组事件直接说明当时打出来的镜像内部出了什么问题？
<details><summary>批改要点</summary>

镜像拉取与启动正常，但镜像内缺少 `/healthz` 路由（根因是 `Dockerfile` 漏加 `COPY default.conf /etc/nginx/conf.d/default.conf`，容器运行的仍是默认 Nginx 配置）。1 分（已作答：直接指出缺少 `/healthz` 端点致探针失败；注意拼写为 `/healthz`，面试可追到底层 `Dockerfile` 漏拷贝配置）。
</details>

5. （反事实）假如今天为了省去 `node1` 主动拉取 Release 这一步，直接把 GitHub Actions **Self-hosted Runner（自托管运行器）**装在内网 `node1` 上并挂在 `cicd-demo` 公开仓库的 `pull_request` 工作流里，从安全角度看会引发什么重大风险？
<details><summary>批改要点</summary>

在公开仓库上任何外部陌生人都可以通过 Fork 提 PR 触发工作流，导致不受信任的恶意代码**在 PR 检查阶段（无需合入或发版）就直接在内网 `node1` 宿主机上本地执行**，造成 SSH/kubeconfig 凭据窃取、持久后门及向内网 `node2` 横向移动。0.5 分（已作答出公开库 PR 可触发恶意代码，但错把后果说成“会直接部署到生产环境”，漏掉“PR 本地任意代码执行与内网横向渗透”本质）。
</details>

作答结果：4.5/5。最薄弱点：Q5 混淆“公开库 `Self-hosted Runner` 在 PR 阶段即造成内网宿主机任意命令执行与横向渗透”与“正常走发布流程上线”（留待 `D+1（12-12）` 重点复测，顺带强化 `/healthz` 拼写）。

## 复习记录

起算日是 12-11。

- [x] D+1（12-12，2/2（合并复习，三篇六题合计 6/6，不是本篇单独 6 题）；攻克上次 Q5 盲区与拼写点：准确指出公开库 `pull_request` 工作流挂 `Self-hosted Runner` 会导致外部人员直接在内网 `node1` 宿主机执行命令，并准确写出 `/healthz` 拼写；口述建议补充窃取凭据与向 `node2` 横向渗透后果）
- [x] D+3（12-15 补测原 12-14 到期，1/1（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；精准答出公开库 `pull_request` 阶段即可在 `node1` 执行任意命令并向 `node2` 横向渗透）
- [x] D+7（12-18，2.5/3（合并复习，两篇五题合计 4.5/5，不是本篇单独 5 题）；答对 `progressDeadlineSeconds` 超时不自动回滚及 `kubectl get all` 不含 `Ingress`/`PVC`；扣分点（0.5 分）：Q1 答出回退 `root` 私有默认文件致 `Permission denied`，但漏答「非交互式 SSH 不加载 `~/.bashrc`」且误将默认文件说成 `/etc/kubectl/config.json`（实际为 K3s `0600` 的 `/etc/rancher/k3s/k3s.yaml`），`D+7` 正式毕业）
