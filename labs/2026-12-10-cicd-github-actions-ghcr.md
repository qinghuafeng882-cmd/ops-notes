# W11 第一课：CI/CD 核心概念与 GitHub Actions + GHCR 流水线实战

- 日期：2026-12-10（Asia/Shanghai）
- 考点：运维扩展 —— `CI`/`CD`（持续交付 vs 持续部署）、`Push` vs `Pull`（`GitOps`）、主流 CI/CD 工具对比、GitHub Actions 工作流语法（`on` / `permissions` / `concurrency` / `jobs` / `needs` / `if` / `uses` / `secrets`）、`shellcheck` 静态门禁、`metadata-action` 不可变 `Git SHA` 标签推入 `ghcr.io`，以及 `node2` K3s 拉取云端制品验证。不是 RHCSA EX200
- 环境：宿主机 Windows（PowerShell 5.1 初始化后切换 **Git Bash**，`git 2.52.0` + `gh` CLI）+ 云端 GitHub Actions（`ubuntu-latest`，`GHCR` `ghcr.io`）+ `node2`（`192.168.56.12`，Rocky Linux 10.2，K3s `v1.37.3+k3s1` / `containerd` 已配 `10.0.2.2:10808` 代理），独立实验仓库 `~/Documents/学习/cicd-demo`
- 状态：完成（基础 CI 门禁 `16s` 通过、`shellcheck SC2086` 故意破环 `6s` 快速拦截、多 Job 串联构建推入 `ghcr.io` `41s` 全绿、`node2` `crictl` + K3s `Pod` 拉取 `sha-d419b1c` 实测返回 `<h1>CI/CD Demo v1</h1>` 并清理）
- 来源：课堂终端记录。归档时没有重跑

## 目标

理解 CI/CD 解决的核心运维痛点与主流工具选型边界，掌握 Git 高频提交流程与 GitHub Actions 流水线核心语法，并在独立公开仓库跑通“静态门禁拦截 → 容器构建与冒烟测试 → `Git SHA` 镜像推入 `ghcr.io` → `node2` 拉取运行”的完整 CI 闭环。

## 关键概念

- **为什么需要 CI/CD**：消除手工 SSH 发版造成的环境漂移（不可复现）、无自动检查门禁、`:latest` 标签覆盖难回滚，以及高权限凭据散落无审计四大痛点，把构建测试流程沉淀为版本化的流水线代码（Pipeline as Code）。
- **`CI` vs `Continuous Delivery` vs `Continuous Deployment`**：
  - **`CI`（Continuous Integration，持续集成）**：每次 `git push` 或提 `PR`（Pull Request，拉取请求——开发把分支改好后**请求管理员拉取并合入**主干 `main`）时，自动在隔离 Runner 上拉代码、做 Lint 静态检查、跑测试并打包制品。
  - **`Continuous Delivery`（持续交付）**：在 CI 绿勾基础上把可发布版本备好，但**生产上线保留人工审批门禁**。
  - **`Continuous Deployment`（持续部署）**：全自动流水线，测试与门禁全通过后**无人值守直接发布上线**（要求极高的测试覆盖与可观测性）。
- **交付执行模式（`Push` vs `Pull`/`GitOps`）**：
  - **`Push` 模式**：CI 侧主动拿 `SSH` / `kubeconfig`（连接 K8s 集群的 API 地址、认证凭据与上下文 YAML 配置）往目标机推变更；简单直观，但高权限凭据需托管在 CI 平台且受内网可达性限制。
  - **`Pull` 模式 / `GitOps`**：集群或内网代理（如 `Argo CD` / 内网 `Self-hosted Runner`）主动向外拉取 Git 状态并在本地应用，凭据不出内网。
- **主流工具定位对比**：
  - **Jenkins**：老牌开源、Groovy `Jenkinsfile`、插件多、传统企业存量最高，但依赖 `JVM` 较吃内存且维护插件升级重；
  - **GitLab CI**：代码托管与 `.gitlab-ci.yml` + `GitLab Runner` 一体化，私有化部署极常见（服务端通常需 4GB+ 内存）；
  - **GitHub Actions**：`.github/workflows/*.yml` 声明式语法，公开仓库标准云端托管 Runner 免费不限时（私有仓库用月度免费额度），零本地虚机内存开销。
- **GitHub Actions 五层模型与安全/质量设计**：
  - 结构：`on`（`push` / `pull_request` / `workflow_dispatch`）→ `Workflow` → `jobs`（默认**并发独立执行**，须用 `needs:` 显式建立串行门禁依赖）→ `runs-on: ubuntu-latest`（托管 Runner）→ `steps`（`uses:` 复用官方组件如 `actions/checkout@v7`、`docker/login-action@v4`、`docker/setup-buildx-action@v4`、`docker/metadata-action@v6`、`docker/build-push-action@v7`；`run:` 执行默认带 `bash -e` 的 Shell 命令）。
  - **最小权限与防污染**：顶层 `permissions: { contents: read }`，仅在推镜像 Job 单独加 `packages: write`；配合 `if: github.event_name != 'pull_request'` 禁止未合入 PR 污染正式镜像库；`${{ secrets.GITHUB_TOKEN }}` 日志自动打码脱敏；`concurrency` 防同分支连推打架。
  - **不可变标签与快速失败（Fail Fast）**：廉价静态检查（`shellcheck`）前置在 `docker build` 之前秒级拦截错误；使用 `metadata-action` `type=sha` 生成 `sha-<短哈希>` 标签，避免 `:latest` 相互覆盖。

## 关键步骤

```bash
# —— Step 1：宿主机 PowerShell 核查 gh 登录态并初始化独立实验目录 ——
gh auth status                                             # Logged in (scopes: gist, read:org, repo, workflow)
New-Item -ItemType Directory -Force -Path "~/Documents/学习/cicd-demo" | Out-Null
Set-Location "~/Documents/学习/cicd-demo"
git init -b main
git status                                                 # On branch main, No commits yet
```

```bash
# —— Step 2：切换 Git Bash 创建应用与首版 CI 门禁流水线，建仓推送并观察首次运行 ——
cd "/c/Users/<win-user>/Documents/学习/cicd-demo"
mkdir -p .github/workflows scripts

cat << 'EOF' > index.html
<h1>CI/CD Demo v1</h1>
EOF

cat << 'EOF' > Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EOF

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
echo "Smoke test passed: $TARGET_URL"
EOF

cat << 'EOF' > .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source code
        uses: actions/checkout@v7

      - name: Run shellcheck on scripts
        run: shellcheck scripts/smoke-test.sh

      - name: Build image and run smoke test
        run: |
          docker build -t cicd-demo:${{ github.sha }} .
          docker run -d --rm --name test-web -p 18080:80 cicd-demo:${{ github.sha }}
          trap 'docker rm -f test-web >/dev/null 2>&1 || true' EXIT
          sleep 2
          bash scripts/smoke-test.sh http://127.0.0.1:18080
EOF

git add .
git commit -m "init: add static app and first CI workflow"   # 提交 4744f6c（4 files）
git log --oneline
gh repo create cicd-demo --public --source=. --remote=origin --push
sleep 3
gh run list                                                # Run 48435577902: ✓ (16s)
```

```bash
# —— Step 3：故意破坏引号触发 shellcheck 门禁拦截（Fail Fast）并查错日志 ——
sed -i 's/"$TARGET_URL"/$TARGET_URL/' scripts/smoke-test.sh
git diff                                                   # 第 10 行 "$TARGET_URL" 变为 $TARGET_URL
git add scripts/smoke-test.sh
git commit -m "test: trigger shellcheck gate failure"
git push
sleep 8
gh run list --limit 3                                      # Run 48447366138: X (6s)
gh run view 48447366138 --log-failed
# shell: /usr/bin/bash -e {0} -> scripts/smoke-test.sh line 10: SC2086 (Double quote...) -> exit code 1（未运行 docker build）
```

```bash
# —— Step 4：用上下文锚点修复第 10 行并升级为两段式流水线（门禁 + 推镜像至 GHCR） ——
sed -i 's/3 \$TARGET_URL)/3 "$TARGET_URL")/' scripts/smoke-test.sh

cat << 'EOF' > .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source code
        uses: actions/checkout@v7

      - name: Run shellcheck on scripts
        run: shellcheck scripts/smoke-test.sh

      - name: Build image and run smoke test
        run: |
          docker build -t cicd-demo:${{ github.sha }} .
          docker run -d --rm --name test-web -p 18080:80 cicd-demo:${{ github.sha }}
          trap 'docker rm -f test-web >/dev/null 2>&1 || true' EXIT
          sleep 2
          bash scripts/smoke-test.sh http://127.0.0.1:18080

  build-and-push:
    needs: lint-and-test
    if: github.event_name != 'pull_request'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - name: Checkout source code
        uses: actions/checkout@v7

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Extract image metadata and tags
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=sha
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push image to GHCR
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
EOF

git diff
git add .
git commit -m "ci: fix smoke-test quoting and push image to GHCR"   # 提交 d419b1c
git push
sleep 12
gh run list --limit 3                                      # Run 48454462280: ✓ (41s)
gh run view 48454462280                                    # lint-and-test 9s + build-and-push 25s 全绿
```

```bash
# —— Step 5：查证 sha-d419b1c 镜像标签并由 node2 拉取运行验证、清理 ——
# 宿主机 Git Bash：
git log -n 1 --oneline                                     # d419b1c (HEAD -> main, origin/main)
gh run view --job=148838822694 --log | grep -E "naming to|sha-"
# 生成 ghcr.io/<github-user>/cicd-demo:sha-d419b1c 与 :latest，且注入 org.opencontainers.image.source（包已为 Public）

# node2：
sudo /usr/local/bin/crictl pull ghcr.io/<github-user>/cicd-demo:sha-d419b1c
# Image is up to date for sha256:1892e766...
kubectl run cicd-verify --image=ghcr.io/<github-user>/cicd-demo:sha-d419b1c --port=80
kubectl wait --for=condition=Ready pod/cicd-verify --timeout=60s
kubectl get pod cicd-verify -o wide                        # 1/1 Running, 10.42.0.72, node2.lab.example
kubectl exec cicd-verify -- wget -qO- http://127.0.0.1/    # <h1>CI/CD Demo v1</h1>
kubectl delete pod cicd-verify                             # 已清理临时验证 Pod
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| 首次云端 CI 门禁与冒烟测试 | `gh run list`（Run `48435577902`） | `shellcheck` + `docker build` + 冒烟测试全部通过 | ✅（`16s`） |
| 缺陷拦截（Fail Fast） | 删掉引号提交后 `gh run view 48447366138 --log-failed` | `shellcheck` `SC2086` 拦截，不执行打包即终止 | ✅（`6s`） |
| 修复后多 Job 推入 `GHCR` | `gh run view 48454462280` + 日志查 `sha-d419b1c` | `lint-and-test` 后置 `build-and-push` 推送双标签 | ✅（`41s`） |
| `node2` 拉取云端 `SHA` 制品并运行 | `crictl pull`、`kubectl run`、`wget -qO-`、`delete pod` | Pod `Running` 并返回 `<h1>CI/CD Demo v1</h1>` | ✅ |
| 重启后仍生效 | — | 流水线按提交事件触发，`node2` 测试 Pod 已清理 | 未验证（非驻留服务） |

## 踩坑

- **宿主机终端选型与跨平台文件权限坑** → 初始在 Windows PowerShell 5.1 操作不仅语法繁琐，直接写文件还易带 `BOM` / 编码问题 → 切回系统自带 **Git Bash** 执行标准 Linux 命令，并在工作流内用 `bash scripts/smoke-test.sh` 调用脚本，规避 Windows Git 默认无可执行位导致报 `Permission denied`。
- **Step 2 首次 `git add .` 时尚未创建 `.github/workflows/ci.yml`** → 补写配置文件后及时重跑 `git add .` 再 `git commit`，全部 4 个文件一次性纳入首次提交 `4744f6c`。
- **关于 `ghcr.io` 首次推包的默认可见性预判偏差** → AI 预先按通用文档摘要提醒“即使源码仓库为公开，首次推上 `ghcr.io` 的容器包默认仍为 `Private`”，但学生实际打开网页核查时发现该包已直接呈 `Public` 状态（日志显示 `metadata-action` 自动打了 `org.opencontainers.image.source` 关联此公开仓库），`node2` 无需额外配拉取令牌即匿名拉通。此后遇到跨平台/版本默认行为需按“文档提示可能行为 + 实测为准”口径区分，不提前断定必失败。

## 卡点 / 没想明白的

- 课堂按主次裁决与基础补齐讲清：
  1. `PowerShell` 语法现阶段无需深究（直接切 Git Bash 用 Linux 语法），`BOM` 编码一句话定位为文件头隐形字节坑；
  2. 补齐并复习：`kubeconfig` 定位、Git 高频 5 条命令、`PR`（拉取请求：本人请求合入主干，而非别人拉代码要先请求）、冒烟测试（Smoke Test）、`set -euo pipefail`、`grep -q`/`grep -F`，以及 `sed` 用相邻字符 `3 $TARGET_URL)` 精准锚定第 10 行的技巧；
  3. 掌握终极 `gh run view` 失败日志“三段快读法”（忽略左侧时间戳前缀，直抓 `##[group]` 命令 → 行号与 `^---^` 错误提示 → `##[error]` 退出码；也可带 `-w` 跳网页看折叠树）。
- 课后 5 题实测 `5/5` 全部一次答对；细化打磨点：在 `metadata-action` 的 `tags:` 配置里完整配置值写作 `type=sha`（不只写 `sha`），后续在第二课继续巩固 Git 日常提交习惯。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 CI/CD 体系中，**`Continuous Delivery`（持续交付）** 和 **`Continuous Deployment`（持续部署）** 的核心区别是什么？
<details><summary>批改要点</summary>

持续交付在上线生产前保留人工审批/确认门禁；持续部署在全部自动化测试与门禁通过后无需人工干预直接上线（对自动化测试覆盖率与可观测性/自动回滚要求极高）。1 分（已作答：要点全对，口述可顺带补一句高测试/观测门槛）。
</details>

2. （解释原因）在今天升级后的 `.github/workflows/ci.yml` 中，为什么要在 `build-and-push` 这个推送镜像的作业里加上 `if: github.event_name != 'pull_request'`？
<details><summary>批改要点</summary>

`pull_request` 只是发起合并进主干的请求（代码尚未评审合入），此时只应跑 `lint-and-test` 质量门禁，不应该把未合入代码推送到正式镜像仓库（`GHCR`）污染制品库。1 分（已作答：方向与核心原因准确）。
</details>

3. （应用新场景）如果不想每次都把新镜像覆盖写成容易混淆的 `:latest`，而是要让 `node2` 能精准拉取某一次特定提交生成的制品镜像，我们在 `docker/metadata-action@v6` 中启用了哪一种标签策略？
<details><summary>批改要点</summary>

`type=sha`（自动生成如 `sha-d419b1c` 的不可变提交短哈希标签）。1 分（已作答：答出核心 `sha` 策略，留意 YAML 中完整配置写为 `type=sha`）。
</details>

4. （排障）Step 3 故意删掉 `$TARGET_URL` 的双引号并推送后，流水线（Run `48447366138`）只用了 `6 秒` 就在 `Run shellcheck on scripts` 这一步变红中断，后面的 `Build image and run smoke test` 完全没有执行。结合 GitHub Actions 的步骤运行机制，为什么它能立刻拦截后续步骤？
<details><summary>批改要点</summary>

步骤按顺序从上到下执行，且托管 Runner 默认对 `run:` 脚本使用 `bash -e`（遇非 0 退出码即停）；`shellcheck` 检测到 `SC2086` 后以 `exit code 1` 退出，立即熔断该 Job 不再往下执行 `docker build`。1 分（已作答：精准说出顺序执行与默认 `bash -e` 遇错终止机制）。
</details>

5. （反事实）假如把 `.github/workflows/ci.yml` 中 `build-and-push` 作业下的 `needs: lint-and-test` 这一行删掉，之后再向 `main` 分支推送一份包含 `shellcheck` 语法错误的代码，从作业调度执行机制来看会发生什么结果？
<details><summary>批改要点</summary>

GitHub Actions 同一个 Workflow 下的多个 `jobs` 默认并行独立调度；删掉 `needs:` 后，即使 `lint-and-test` 报错失败，`build-and-push` 依然会并行启动并将带隐患脚本的镜像照常构建推入 `ghcr.io`。1 分（已作答：准确答出默认并行机制及失控后果）。
</details>

作答结果：5/5。最薄弱点：无（注意 YAML 写法完整记为 `type=sha`，并用“三段快读法”和后续实战继续巩固 Git 提交与 `gh run` 查错）。

## 复习记录

起算日是 12-10。

- [x] D+1（12-11，1/1（合并复习，四篇六题合计 4.5/6，不是本篇单独 6 题）；精准答对 `docker/metadata-action@v6` 生成不可变提交标签的完整配置写法 `type=sha`）
- [x] D+3（12-13，1/2（合并复习，三篇六题合计 4.5/6，不是本篇单独 6 题）；答对 `if: github.event_name != 'pull_request'` 防未合入半成品污染 `GHCR`；扣分点（1 分）：遗忘用 `needs:`（`needs: lint-and-test`）打破多 `jobs` 默认并行以卡住串行门禁，留待 `D+7（12-17）` 重点复测）
- [x] D+7（12-17，2.5/3；攻克上次 D+3 扣分点，精准写出 `needs: lint-and-test` 打破多 `jobs` 默认并行；答清 `Pull` 模式高权限凭据不出内网的优势；扣分点（0.5 分）：Q3 只复述了“顺序执行且报错后不继续”，漏讲托管 Runner 按**非 0 退出码**及 `run:` 默认 **`bash -e`** 遇错熔断机制）
