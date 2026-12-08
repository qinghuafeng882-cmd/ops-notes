# Docker Compose 多容器声明式编排实战

- 日期：2026-12-01（Asia/Shanghai）
- 考点：运维扩展 —— Docker Compose 多容器编排（`compose.yaml`、`.env`、`healthcheck` + `depends_on` 就绪顺序、日志排障、`down` vs `down -v`）。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox），`node2`（192.168.56.12，Docker Compose v5.8.1，可用内存 1.0Gi / Swap 0B / `/` 剩 14G）、`node1`（192.168.56.11，跨机 `curl` 客户机），用户 `fqh`
- 状态：完成（`web` + `api` + `redis` 三容器栈编排构建、`healthcheck` 依赖时序、跨机端口隔离、主动停 `redis` 故障定位自愈、`down` 留卷与 `down -v` 删卷边界实测并清理；未单独执行 `node2` 整机 `reboot` 验收 `restart: unless-stopped`）
- 来源：课堂终端记录。归档时没有重跑

## 目标

在 `node2` 上使用现代 `compose.yaml`（Compose 规范）与 `.env` 编排 `nginx:alpine` 反代网关（`web`）+ 自定义 Flask 计数后端（`api`）+ `redis:alpine` 键值库（`redis`），实证 `healthcheck` 依赖启动顺序、内嵌 DNS 互通与注销行为、`--build` 缓存复用，以及 `down` 与 `down -v` 的数据留存边界。

## 关键概念

- **声明式编排与现代 `compose.yaml` 规范**：用 `docker compose`（空格分隔的内置插件子命令，取代旧 `docker-compose` V1）读取 `compose.yaml` 描述期望终态。现代 Compose 规范已废弃顶层 `version:` 字段（写了会被忽略并警告）。Compose 默认以目录名（`docker-lab3`）作项目名前缀，自动创建专用桥接网络（`docker-lab3_default`）并给命名卷加前缀（`docker-lab3_redis-data`）。
- **YAML 语法与类型细节**：
  - **列表（List）**：多行写法**每一项**前都必须带 `- `（或写成行内方括号 `[...]`）；仅当列表元素本身是包含多属性的对象时，同一对象的其余属性不加 `- ` 而与首行属性名对齐。
  - **Exec 数组 vs Shell 字符串**：`command: ["redis-server", "--appendonly", "yes"]` 不经 `/bin/sh -c` 直接拉起进程，使 `redis-server` 直接作为容器 `PID 1` 响应 `SIGTERM` 优雅退出；`--appendonly yes` 开启 Redis AOF（Append Only File，追加写日志）持久化。
  - **`ports` 字段类型与映射顺序**：所有冒号映射遵循 `宿主机侧/卷名:容器内部`（如 `- redis-data:/data` 中 `/data` 为容器目录）；短写法 `ports: - "${WEB_PORT}:80"` 需加引号防冒号解析歧义，展开成长格式后 `target: 80` 为整数、`published: "8080"` 为字符串（因宿主机端口需兼容 `"8080-8085"` 区间）。
- **`healthcheck` 与 `depends_on` 就绪顺序**：短语法 `depends_on` 仅等待容器启动（`service_started`），不等内部进程就绪；长语法配合 `condition: service_healthy` 后，依赖方会等待被依赖方的 `healthcheck`（`test` / `interval` / `timeout` / `retries` / `start_period` 启动宽限期）通过后才启动。`start_period` 内探测失败不计入 `retries`，但提前通过会立刻标为 `healthy`。
- **术语视角区分**：Nginx 与反向代理语境中 `upstream`（上游）指后端被调用方（如 `api`）；在 Compose 依赖编排中统一称**被依赖方（`redis`）**与**依赖方（`api`）**避免歧义。
- **`up` 带不带 `--build` 的区别**：本地尚无自建镜像时，不加 `--build` 也会首次自动构建；但镜像已在本地缓存后，若修改了 `app.py` 或 `Dockerfile`，不加 `--build` 会直接复用旧镜像而不触发重建。
- **优雅退出信号与 `down` vs `down -v`**：`down` 删除项目容器与默认网络，但**保留 Named Volume**（日常升级复用）；`down -v` 连同项目声明的 Named Volume 一并销毁（不影响 Bind Mount 宿主机目录）。`restart: unless-stopped` 在异常崩溃或整机重启后自动拉起容器，但人工 `stop`/`down` 后不会擅自重启。

## 关键步骤

```bash
# —— node2 检查 Compose 版本、资源余量与端口占用 ——
sudo docker compose version                      # Docker Compose version v5.8.1
free -h                                          # Mem available 1.0Gi, Swap 0B/2.0Gi
df -h / /var                                     # / 剩余 14G (18% used)
sudo docker ps -a                                # 空
sudo ss -lntp | grep -E ':(80|8080|8088)\b' || echo "8080-free"
# 宿主机 nginx 占用 80 与 8088，8080 空闲（grep 匹配 80/8088 退出码 0，故未触发 || echo）
```

```bash
# —— node2 创建实验目录、api 源码与 Dockerfile、nginx 反代配置 ——
mkdir -p ~/docker-lab3/api ~/docker-lab3/nginx && cd ~/docker-lab3

cat << 'EOF' > api/requirements.txt
flask
redis
EOF

cat << 'EOF' > api/app.py
import os
from flask import Flask
import redis

app = Flask(__name__)
r = redis.Redis(
    host=os.environ.get("REDIS_HOST", "redis"),
    port=int(os.environ.get("REDIS_PORT", 6379)),
    decode_responses=True,
)

@app.route("/")
def index():
    count = r.incr("hits")
    return f"Hello from Compose! Visit count: {count}\n"

@app.route("/health")
def health():
    r.ping()
    return "ok\n", 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF

cat << 'EOF' > api/Dockerfile
FROM python:3-alpine
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
EOF

cat << 'EOF' > nginx/default.conf
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://api:5000;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF

ls -la api nginx
```

```bash
# —— 编写 .env 与 compose.yaml 并用 config 校验渲染结果 ——
cat << 'EOF' > .env
WEB_PORT=8080
REDIS_PORT=6379
EOF

cat << 'EOF' > compose.yaml
services:
  redis:
    image: redis:alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 5s
    restart: unless-stopped

  api:
    build: ./api
    environment:
      REDIS_HOST: redis
      REDIS_PORT: ${REDIS_PORT}
    depends_on:
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health')"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 5s
    restart: unless-stopped

  web:
    image: nginx:alpine
    ports:
      - "${WEB_PORT}:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      api:
        condition: service_healthy
    restart: unless-stopped

volumes:
  redis-data:
EOF

sudo docker compose config
# 输出 name: docker-lab3；REDIS_PORT: "6379"；ports published: "8080" -> target: 80；
# networks: default (docker-lab3_default)；volumes: redis-data (docker-lab3_redis-data)
```

```bash
# —— 构建并启动编排栈，实测健康检查时序与本地计数 ——
sudo docker compose up -d --build
# redis:alpine Pulled (10.1s) -> docker-lab3-api Built (28.3s)
# redis-1 Healthy (6.5s) -> api-1 Healthy (11.6s) -> web-1 Started (12.1s)
sudo docker compose ps
# api-1 (healthy) 5000/tcp；redis-1 (healthy) 6379/tcp；web-1 0.0.0.0:8080->80/tcp
sudo docker network ls | grep docker-lab3              # docker-lab3_default (bridge)
sudo docker volume ls | grep docker-lab3               # local docker-lab3_redis-data
curl -sS http://localhost:8080                         # Hello from Compose! Visit count: 1
curl -sS http://localhost:8080                         # Hello from Compose! Visit count: 2
```

```bash
# —— node1 跨机隔离验证 & node2 多容器日志与内嵌 DNS 检查 ——
# node1:
curl -sS --connect-timeout 3 http://192.168.56.12:8080 # Hello from Compose! Visit count: 3
curl -sS --connect-timeout 3 http://192.168.56.12:5000 || echo "5000-not-exposed"
# curl: (7) Failed to connect ... after 3 ms: Could not connect to server -> 5000-not-exposed

# node2:
sudo docker compose logs --tail=5
# web-1 记录 172.19.0.1 与 192.168.56.11 的 200；redis-1 创建 AOF 文件；api-1 每 5s 收到 127.0.0.1 /health 200
sudo docker compose exec web getent hosts api redis
# 172.19.0.3 api / 172.19.0.2 redis
```

```bash
# —— 主动停掉 redis 演练故障定位与自愈 ——
sudo docker compose stop redis
curl -i -sS http://localhost:8080 | head -n 10
# HTTP/1.1 500 INTERNAL SERVER ERROR (Server: nginx/1.31.10)
sudo docker compose logs --tail=10 api
# redis.exceptions.ConnectionError: Error -2 connecting to redis:6379. Name does not resolve. + GET /health 500
sudo docker compose start redis
sleep 6
sudo docker compose ps                                 # redis-1 恢复 Up 23 seconds (healthy)
curl -sS http://localhost:8080                         # Hello from Compose! Visit count: 4
```

```bash
# —— 验证 down 留卷、无 --build 复用与 down -v 删卷，最后清理 ——
sudo docker compose down
# 4/4 Removed (web-1 0.5s / api-1 10.5s / redis-1 0.5s / docker-lab3_default 0.1s)
sudo docker compose ps -a                              # 空
sudo docker volume ls | grep docker-lab3               # local docker-lab3_redis-data 仍在
sudo docker compose up -d                              # 未加 --build，直接复用本地镜像，6.2s->11.4s->11.7s
curl -sS http://localhost:8080                         # Hello from Compose! Visit count: 5

sudo docker compose down -v                            # 5/5 Removed，包含 Volume docker-lab3_redis-data
sudo docker volume ls | grep docker-lab3 || echo "volume-removed"
sudo docker compose up -d
curl -sS http://localhost:8080                         # Hello from Compose! Visit count: 1
sudo docker compose down -v
sudo docker ps -a                                      # 已清空
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `compose.yaml` 与 `.env` 渲染 | `sudo docker compose config` | 校验通过，变量替换与默认网络/卷生成正确 | ✅ |
| 依赖健康启动顺序与访问 | `up -d --build`、`compose ps`、`curl localhost:8080` | `redis` → `api` → `web` 依次就绪，`web` 仅暴露 `8080` | ✅ 计数 `1 → 2` |
| 跨机访问与内部端口隔离 | `node1` `curl :8080` 与 `:5000` | `8080` 返回计数 `3`；`5000` 被拒 | ✅ |
| 日志汇总与内嵌 DNS | `logs --tail=5`、`exec web getent hosts api redis` | 聚合输出三服务日志；解析出 `172.19.0.3` / `172.19.0.2` | ✅ |
| 停库排障与自愈 | `stop redis` → `curl -i` / `logs api` → `start redis` | `500` + `Name does not resolve`，恢复后计数延续 | ✅ 恢复为 `4` |
| `down` vs `down -v` 与复用 | `down` → `up -d` → `down -v` → `up -d` → `down -v` | `down` 留卷延续计数 `5`；`down -v` 清卷归 `1` 并清理 | ✅ |
| `node2` 重启自启策略 | 重启 `node2` 验证 `restart: unless-stopped` | 开机自动拉起编排容器 | 未验证（已按实验流程 `down -v` 清理） |

## 踩坑

- 本次实验未发生命令拼写或操作失误；课堂演练和实测中出现两处值得留档的底层现象：
  1. `sudo docker compose stop redis` 后，前端报 `500` 而 `api` 日志报的是 `Name does not resolve` 而非 `Connection refused` → 容器停止后 Docker 内嵌 DNS（`127.0.0.11`）会立刻注销其服务名解析记录 → 重新 `start redis` 并等 `healthcheck` 恢复后自动复通。
  2. 执行 `down` / `down -v` 时 `web-1` 与 `redis-1` 在 `0.3s–0.5s` 内退出，而 `api-1` 每次耗时 `10.4s–10.5s` → Flask 开发服务器未及时响应 `SIGTERM` 优雅退出信号，Docker 等待默认 10 秒宽限期后改发 `SIGKILL` 强制结束。

## 卡点 / 没想明白的

- 课堂连续拆清了 6 个易混点：
  1. `upstream`（上游）术语视角差异（Nginx 语境指后端被调用方；Compose 中改用「依赖方 / 被依赖方」）；
  2. 业务源码 `app.py` 无需深究 Python 语法，运维只需看懂监听端口、环境变量与路由接口；
  3. YAML 多行列表**每一项**前都必须写短横线 `-`（曾误以为只有第一项写 `-`，其余同级缩进即可）；
  4. `- redis-data:/data` 中冒号左边是命名卷名、右边 `/data` 是容器内目录；
  5. `target: 80`（整数）与 `published: "8080"`（字符串，需兼容端口范围）的类型差异；
  6. 不加 `--build` 在本地已有镜像时不会触发重新构建。
- 针对「首次给出新配置文件未逐项讲解所有字段」的节奏问题，已同步加进全局规则与 `skills/new-lesson.md` / `.agents/skills/new-lesson/SKILL.md`。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 YAML 中书写包含多个元素的多行列表（例如给一个容器挂载两个 `volumes` 目录）时，是不是只需要第一行写短横线 `-`，后面几行对齐缩进就不必再写了？
<details><summary>批改要点</summary>

不是，多行列表里**每一个元素**前面都必须写短横线 `-`。1 分。
</details>

2. （解释原因）本地已经构建过 `docker-lab3-api` 镜像后，如果你修改了 `api/app.py` 源码，为什么只执行 `sudo docker compose up -d` 而不加 `--build` 参数会导致新代码不生效？
<details><summary>批改要点</summary>

本地已存在同名镜像时，不加 `--build` 会直接复用本地缓存的旧镜像启动容器，而不会重新执行 `build` 打包新代码。1 分。
</details>

3. （应用新场景）要确保依赖方 `api` 等到被依赖方 `redis` 的 `healthcheck` 通过（变为健康状态）后再启动，在 `compose.yaml` 的 `depends_on` 长语法下必须把 `condition` 设成什么？
<details><summary>批改要点</summary>

`service_healthy`。1 分。
</details>

4. （排障）在今天停掉 `redis` 容器的故障演练中，为什么 `api` 日志里报的是 `Error -2 connecting to redis:6379. Name does not resolve.`（域名解析失败），而不是「端口连接被拒」？
<details><summary>批改要点</summary>

容器停止后，Docker 内嵌 DNS 会立刻注销该容器（`redis`）的服务名解析记录，因此请求在 DNS 域名解析第一步就已失败，还未走到建立 TCP 连接阶段（可选优化：内嵌 DNS `127.0.0.11` 属于 Docker 网络而非 Redis 自身，且实验是主动 `stop` 而非进程崩溃）。1 分。
</details>

5. （反事实）在日常对编排服务做下线重建时，如果管理员误把 `sudo docker compose down` 敲成了 `sudo docker compose down -v`，会对服务原本存储在命名卷（Named Volume）里的业务数据造成什么直接后果？
<details><summary>批改要点</summary>

`-v` 会连同项目声明的命名卷（`Named Volume`）及其中的数据一起删除（补充说明：Bind Mount 挂载的宿主机原目录不会被 `-v` 删除）。1 分。
</details>

作答结果：5/5。最薄弱点：无（课中曾误判 YAML 多行列表仅首行写 `-`，课后已纠偏答对）。

## 复习记录

起算日是 12-01。

- [x] D+1（12-02，1/1（合并复习，六题合计 5.5/6，不是本篇单独 6 题）；完整答出容器停止后 Docker 内嵌 DNS 注销其记录，请求在解析阶段即失败而走不到 TCP 连接）
- [x] D+3（12-04，1/1（合并复习，三篇六题合计 5.5/6，不是本篇单独 6 题）；答对 `down` 保留项目命名卷而 `down -v` 会删除命名卷；顺带强化 Bind Mount 宿主机目录不受 `-v` 影响）
- [x] D+7（12-08，1/1（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；答对本地已有同名镜像时不加 `--build` 执行 `up -d` 会直接复用旧镜像而不重打包新代码）
