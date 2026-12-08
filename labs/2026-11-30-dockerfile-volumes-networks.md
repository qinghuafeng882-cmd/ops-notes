# Dockerfile 构建缓存、数据持久化（Volume / Bind Mount）与自定义网络

- 日期：2026-11-30（Asia/Shanghai）
- 考点：运维扩展 —— `Dockerfile` 分层与构建缓存、`.dockerignore`、命名卷（`Volume`）vs 绑定挂载（`Bind Mount`）、自定义桥接网络内嵌 DNS（`127.0.0.11`）。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox），`node2`（192.168.56.12，Docker CE 29.10.1 / `nftables` 后端），用户 `fqh`
- 状态：完成（基线持久化核验、`.dockerignore` 与 `my-web:v1`/`v2` 分层缓存验证、`web-vol` 命名卷初始化与持久化、`bind-site` 绑定挂载遮蔽对照、自定义网络 `app-net` 容器名 DNS 互通与默认网桥隔离验证并清理；未做 `docker-compose` 多容器编排）
- 来源：课堂终端记录。归档时没有重跑

## 目标

在 `node2` 上编写 `Dockerfile` 与 `.dockerignore` 构建自定义 Nginx 镜像并实证分层构建缓存，对照验证 `Volume`（命名卷）与 `Bind Mount`（绑定挂载）的数据持久化与目录遮蔽差异，以及自定义桥接网络通过内嵌 DNS `127.0.0.11` 实现容器名互通。

## 关键概念

- **构建上下文（Build Context）与 `.dockerignore`**：执行 `docker build .` 时客户端把 `.` 目录打包发给 `dockerd`；`.dockerignore` 在打包前排除不需要或敏感的文件（如 `*.log`），既减小传输体积又避免打入镜像。使用 `COPY .` 时若未把 `Dockerfile`、`.dockerignore` 本身写进 `.dockerignore`，它们也会被一并复制进镜像目录。
- **`Dockerfile` 分层与构建缓存（Build Cache）**：每条指令在 OverlayFS 上生成只读层。改动频率低的操作（如 `RUN`）放前面，改动频繁的业务文件 `COPY` 放后面；只要前面指令与文件未变就会命中 `CACHED`（0.0s），一旦中间某层变化，其后所有层缓存全部失效重建。
- **`EXPOSE` 只是文档声明**：`Dockerfile` 中的 `EXPOSE 80` 仅说明容器打算监听 80 端口，**不会**自动映射宿主机端口；对外暴露仍需 `docker run -p 宿主机端口:容器端口`。
- **Volume（命名卷） vs Bind Mount（绑定挂载）**：
  - `Volume` 由 Docker 托管，容器 `rm -f` 后数据保留；**首次挂载空卷时会自动将镜像目标目录已有文件初始化进卷内**，适合数据库等持久化数据。
  - `Bind Mount` 直接把宿主机指定目录挂进容器，**会直接覆盖遮蔽容器原目录内容**（宿主机空目录会让容器内目标目录变空，Nginx 找不到 `index.html` 报 `403 Forbidden`），宿主机改文件容器内即时生效无需重建，适合本地调试与配置挂载。
- **自定义桥接网络 vs 默认 `bridge`（`docker0`）**：自定义网络（如 `app-net`）自带**内嵌 DNS（Embedded DNS，`127.0.0.11`）**，同网络容器可直接通过容器名互通且与默认网桥隔离；默认 `docker0` 网桥直接沿用宿主机 DNS、**无 `127.0.0.11`**，不支持容器名解析。
- **辅助工具点明**：`alpine` 镜像中的 `BusyBox` 把常用 Linux 命令打包进单个极小二进制文件（参数比完整 GNU 版精简）；`wget -qO-` 表示安静模式将内容直接输出到标准输出。

## 关键步骤

```bash
# —— 检查 node2 开机持久化状态并建立实验目录 ——
systemctl is-active docker.service containerd.service   # active / active
sysctl net.ipv4.ip_forward                              # net.ipv4.ip_forward = 1
sudo docker ps -a                                       # 空
mkdir -p ~/docker-lab2 && cd ~/docker-lab2
```

```bash
# —— 准备静态页、敏感测试文件、.dockerignore 与 Dockerfile 并构建 v1 ——
cat << 'EOF' > index.html
<h1>Hello from my-web v1</h1>
EOF
echo "should-not-copy" > secret.log
cat << 'EOF' > .dockerignore
*.log
EOF

cat << 'EOF' > Dockerfile
FROM nginx:alpine
RUN echo "built-by-dockerfile" > /usr/share/nginx/html/build.txt
COPY . /usr/share/nginx/html/
EXPOSE 80
EOF

sudo docker build -t my-web:v1 .
# [2/3] RUN ... (2.1s) -> [3/3] COPY . /usr/share/nginx/html/ (0.3s)，总耗时 5.7s
```

```bash
# —— 验证 .dockerignore 排除生效，并修改 index.html 实证 Build Cache ——
sudo docker run -d --name web-v1 -p 8080:80 my-web:v1
curl -sS http://localhost:8080                          # <h1>Hello from my-web v1</h1>
curl -sS http://localhost:8080/build.txt                # built-by-dockerfile
sudo docker exec web-v1 ls -la /usr/share/nginx/html/   # 无 secret.log（已排除）；Dockerfile 与 .dockerignore 被 COPY . 带入
sudo docker rm -f web-v1

cat << 'EOF' > index.html
<h1>Hello from my-web v2</h1>
EOF
sudo docker build -t my-web:v2 .
# CACHED [2/3] RUN ... (0.0s) -> [3/3] COPY ... (0.1s)，总耗时降至 1.9s
```

```bash
# —— 实测 Volume（命名卷）首次初始化与删容器后持久化 ——
sudo docker volume create web-vol
sudo docker volume ls                                   # local / web-vol
sudo docker run -d --name web-vol-test -p 8080:80 -v web-vol:/usr/share/nginx/html my-web:v2
curl -sS http://localhost:8080                          # <h1>Hello from my-web v2</h1>（空卷自动初始化）
sudo docker exec web-vol-test sh -c 'echo "saved-in-volume" > /usr/share/nginx/html/persist.txt'
sudo docker rm -f web-vol-test

sudo docker run -d --name web-vol-test2 -p 8080:80 -v web-vol:/usr/share/nginx/html my-web:v2
curl -sS http://localhost:8080/persist.txt              # saved-in-volume
sudo docker rm -f web-vol-test2
```

```bash
# —— 对照实测 Bind Mount（绑定挂载）空目录遮蔽与宿主机实时同步 ——
mkdir -p ~/docker-lab2/bind-site
sudo docker run -d --name web-bind -p 8081:80 -v ~/docker-lab2/bind-site:/usr/share/nginx/html my-web:v2
curl -sS -I http://localhost:8081 | head -n 5           # HTTP/1.1 403 Forbidden
sudo docker exec web-bind ls -la /usr/share/nginx/html/ # total 0（原镜像文件被空目录遮蔽）

echo "<h1>From host bind mount</h1>" > ~/docker-lab2/bind-site/index.html
curl -sS http://localhost:8081                          # <h1>From host bind mount</h1>（即时生效）
sudo docker rm -f web-bind
```

```bash
# —— 自定义网络 app-net 容器名 DNS 互通、默认网桥对照与清理 ——
sudo docker network create app-net
sudo docker network ls                                  # app-net (bridge) / bridge / host / none
sudo docker run -d --name web-app --network app-net my-web:v2

sudo docker run --rm --network app-net alpine sh -c 'cat /etc/resolv.conf; wget -qO- http://web-app'
# nameserver 127.0.0.11 -> 返回 <h1>Hello from my-web v2</h1>

sudo docker run --rm alpine sh -c 'cat /etc/resolv.conf; wget -qO- --timeout=2 http://web-app' || echo "default-bridge-failed"
# 直接使用宿主机 DNS（无 127.0.0.11）-> Connection reset by peer / default-bridge-failed

sudo docker rm -f web-app
sudo docker network rm app-net
sudo docker volume rm web-vol
sudo docker ps -a                                       # 已清空
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `node2` 服务与内核转发 | `is-active docker/containerd`、`sysctl net.ipv4.ip_forward` | `active / active`、`1` | ✅ |
| `.dockerignore` 与构建缓存 | `exec ls -la`、`docker build -t my-web:v2 .` | `secret.log` 不在镜像内；`[2/3] RUN` 显示 `CACHED` | ✅ `5.7s → 1.9s` |
| `Volume` 初始化与持久 | 挂 `web-vol`、`rm -f` 后重建挂载查 `persist.txt` | 自动带出 `v2` 页面且 `saved-in-volume` 保留 | ✅ |
| `Bind Mount` 遮蔽与同步 | 挂空目录 `bind-site` 后 `curl`，再写 `index.html` | 空目录时 `403 Forbidden`，写入后即时生效 | ✅ |
| 自定义网络 DNS 与隔离 | `app-net` vs 默认 `bridge` 查 `/etc/resolv.conf` 与 `wget` | `app-net` 含 `127.0.0.11` 并返回正文；默认网桥失败 | ✅ |

## 踩坑

- 粘贴时把 `RUN echo "built-by-dockerfile" > /usr/share/nginx/html/build.txt` 当成普通命令直接敲进了宿主机 bash → `-bash: /usr/share/nginx/html/build.txt: Permission denied` → `RUN` 是 `Dockerfile` 语法，在宿主机上会触发本地 bash 重定向写宿主机路径；重新通过 `cat << 'EOF' > Dockerfile` 写入后构建成功。
- 验证 `curl -sS http://localhost:8080/bulit.txt` / `buitt.txt` → Nginx 返回 `404 Not Found` → 文件名拼写笔误 → 改查 `/build.txt` 返回 `built-by-dockerfile`。
- 使用 `COPY . /usr/share/nginx/html/` 时，因 `.dockerignore` 只写了 `*.log`，`Dockerfile` 与 `.dockerignore` 自身也被拷进了镜像网页目录（生产中建议只 `COPY` 明确文件或把它们加入 `.dockerignore`）。

## 卡点 / 没想明白的

- 课堂现场追问 `BusyBox` 与 `wget -qO-`，已按主次裁决一句话点明作用并回到主线。
- 课后第 2 题把「镜像层 / 构建缓存」口误说成「构建上下文」；第 4 题答出网络隔离但未补全「默认 `bridge` 无内嵌 DNS `127.0.0.11`」；第 5 题把 `403 Forbidden` 手误写成 `404 Forbidden`，核心机制均正确。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 `Dockerfile` 中写了 `EXPOSE 80` 之后，启动容器时如果不加 `-p` 参数，外部跨机能不能直接通过宿主机的 `80` 端口访问到容器？
<details><summary>批改要点</summary>

不能。`EXPOSE 80` 只是文档声明，真正暴露给外部访问必须在 `docker run` 时加 `-p` 参数做端口映射。1 分。
</details>

2. （解释原因）为什么写 `Dockerfile` 时，建议把改动频率低的操作（如 `RUN`）放在前面，把经常修改的业务代码 `COPY` 放在后面？
<details><summary>批改要点</summary>

Docker 构建按层复用构建缓存（Build Cache）；把改动频率低的操作放前面可以持续命中缓存，若把高频改动的层放前面，一旦变化会导致后面所有层缓存全部失效并重新构建（注：用户口误把镜像层/构建缓存说成「构建上下文」，核心机制完全正确）。1 分。
</details>

3. （应用新场景）部署一个 `mysql` 容器，希望容器删除重建后数据依然保留，且首次挂载空存储时能自动把镜像原本的 `/var/lib/mysql` 初始化内容保留进去，应该选用 `Volume（命名卷）` 还是 `Bind Mount（绑定挂载）`？
<details><summary>批改要点</summary>

选用 `Volume（命名卷）`，既能持久化数据，又会在首次挂载空卷时自动把镜像目标目录的初始化内容写入卷中。1 分。
</details>

4. （排障）容器 A 在自定义网络 `app-net` 中叫 `web-app`，容器 B 启动时没加 `--network` 参数（跑在默认 `bridge` 上），结果容器 B 访问 `http://web-app` 失败，且 `/etc/resolv.conf` 里看不到 `127.0.0.11`，原因是什么？
<details><summary>批改要点</summary>

用户答对自定义网络与默认 `bridge`（`docker0`）之间相互隔离；补充另一半关键机制：默认 `bridge` 本身不提供内嵌 DNS（`127.0.0.11`），不支持容器名解析。1 分。
</details>

5. （反事实）如果用 **Bind Mount** 把宿主机一个**空目录**挂载到 `my-web:v2` 容器的 `/usr/share/nginx/html`，为什么启动后 `curl` 访问 Nginx 会直接返回 `403 Forbidden`？
<details><summary>批改要点</summary>

`Bind Mount` 会用宿主机空目录直接覆盖遮蔽容器内的 `/usr/share/nginx/html`，导致目录变空、Nginx 找不到 `index.html` 而报 `403 Forbidden`（注：用户结尾手误写成 `404 Forbidden`，核心机制正确）。1 分。
</details>

作答结果：5/5。

## 复习记录

起算日是 11-30。

- [x] D+1（12-02，1/1（合并复习，六题合计 5.5/6，不是本篇单独 6 题）；答对 Bind Mount 空目录直接覆盖遮蔽容器目录致无 `index.html` 而报 `403 Forbidden`，已纠正课后手误写 `404`）
- [x] D+3（12-03，2/2（合并复习，六题合计 5.5/6，不是本篇单独 6 题）；答对自定义网络内嵌 DNS `127.0.0.11` 与默认 `bridge` 差异，以及空 `Volume` 首次挂载自动初始化镜像目录而 `Bind Mount` 直接覆盖遮蔽）
- [x] D+7（12-08，1/1（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；答对 `Dockerfile` 分层顺序依赖，靠前指令变化会导致后续层缓存全部失效重建）
