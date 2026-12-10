# W11 速查：CI/CD 与 GitHub Actions

## CI/CD 核心概念与 GitHub Actions + GHCR 流水线（12-10，Git Bash + GitHub + node2）

| 做什么 | 命令 / 要点 |
|---|---|
| 核查 GitHub CLI 登录与工作流权限 | `gh auth status`（推送 `.github/workflows/*.yml` 需含 `workflow` scope） |
| Git 日常提交最小闭环 | `git status` → `git diff` → `git add .` → `git commit -m "..."` → `git push`（查短哈希 `git log -n 1 --oneline`） |
| 用当前目录建仓并首次推送 | `gh repo create cicd-demo --public --source=. --remote=origin --push` |
| 查看云端流水线列表与执行摘要 | `gh run list --limit 3`、`gh run view <run-id>`（加 `-w` 在浏览器打开折叠视图） |
| 只看失败步骤报错日志 | `gh run view <run-id> --log-failed`（抓三处：`##[group]` 命令、`line N`/`^---^` 提示、`##[error]` 退出码） |
| 过滤指定 Job 镜像推送摘要 | `gh run view --job=<job-id> --log \| grep -F "image.name"`（`-F` 按纯字面量匹配，不把 `.` 当正则） |
| 验证拉取云端 `GHCR` `SHA` 制品 | `sudo /usr/local/bin/crictl pull ghcr.io/<owner>/<repo>:sha-<短哈希>`、`kubectl run ... --image=...` |

- **`CI` vs `Continuous Delivery` vs `Continuous Deployment`**：`CI` 管代码检查、测试与出制品；**持续交付**留人工审批门禁后上线；**持续部署**全自动无人值守上线。
- **`PR`（Pull Request）方向与意义**：是开发者请求维护者把自己的功能分支**拉取合并**进 `main`（GitLab 叫 `MR`），配合 `on: pull_request:` 提前触发检查、不合入不推送制品。
- **`Push` vs `Pull`（`GitOps`）**：`Push` 由 CI 拿 `SSH`/`kubeconfig` 主动推变更；`Pull`/`GitOps`（如 `Argo CD` / 内网 `Self-hosted Runner`）由内网侧主动拉取变更，凭据不出内网。
- **GitHub Actions 核心写法边界**：
  - `.github/workflows/*.yml` 必须放在此固定目录；`jobs:` 下多作业**默认并行**，须写 **`needs: <job_id>`** 串行卡门禁；
  - `run:` 默认使用 **`bash -e`**（遇非 0 退出码立刻熔断，**Fail Fast** 把轻量 `shellcheck` 放 `docker build` 之前）；Windows 仓库调脚本宜写 `bash scripts/xxx.sh` 避开跨平台可执行位丢失；
  - **最小权限与防污染**：顶层 `permissions: { contents: read }`，仅推送镜像 Job 单加 `packages: write` 并配 `if: github.event_name != 'pull_request'`；凭据统一走 `${{ secrets.GITHUB_TOKEN }}`（日志自动打码）；
  - **不可变标签**：`docker/metadata-action@v6` `tags:` 配 `type=sha` 生成 `sha-<短哈希>` 精准溯源回滚，`type=raw,value=latest,enable={{is_default_branch}}` 仅默认分支挂 `latest`；配合 `org.opencontainers.image.source` 元数据将包自动关联到仓库。
- **跨宿主机编码提示**：Windows 尽量在 **Git Bash** 写 Shell/YAML，避免 PowerShell 默认输出带 `BOM`（文件头隐形字节）导致 Linux 解释器报错。
