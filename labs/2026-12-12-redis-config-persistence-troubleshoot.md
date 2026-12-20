# W11 补短板第一课：Redis 部署配置、持久化与运维排障实战

- 日期：2026-12-12（Asia/Shanghai）
- 考点：运维扩展 —— `Redis 8.12.0` 部署与安全边界（`bind` / `protected-mode` / `requirepass` / `enable-protected-configs` / 宿主机 `127.0.0.1` 端口隔离）、`RDB` vs `AOF`（Redis `7/8` 多文件 `appendonlydir` 与混合持久化）及重建恢复、`maxmemory` 策略对比（`noeviction` vs `allkeys-lru`）、`SLOWLOG` / `SCAN` / `--bigkeys` 排查，以及 Rocky Linux 10 `Valkey` 发行版演进。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox），`node2`（`192.168.56.12`，`1 vCPU` / `2.9Gi` 内存 / `available 1.2Gi` / `2.0Gi` Swap，Docker CE + 本地缓存 `redis:alpine` `5af80107c1ee` 即 `Redis server v=8.12.0`，`SELinux Enforcing`）+ `node1`（`192.168.56.11`，端口隔离探测端），用户 `fqh`
- 状态：完成（容器化安全部署与认证拦截、`RDB`/`AOF` 写入与容器销毁重建恢复、`3mb` 压测 `OOM` 与 `allkeys-lru` 自动淘汰、`SLOWLOG`/`SCAN`/`--bigkeys` 定位、`node1` 跨机端口封锁验证与课末数据清理全部通过）
- 来源：课堂终端记录。归档时没有重跑

## 目标

围绕招聘高频要求，在 `node2` 通过 Docker Compose 离线拉起本地缓存的 `Redis 8.12.0` 容器，掌握安全暴露边界、`RDB`/`AOF` 持久化恢复、`maxmemory` 淘汰行为与 `SLOWLOG`/`--bigkeys` 线上卡顿排查手段。

## 关键概念

- **为什么有了 `MySQL` 还要用 `Redis`**：`MySQL` 落盘与行锁限制高并发吞吐；`Redis`（Remote Dictionary Server，远程字典服务）是纯内存（In-Memory）键值（Key-Value）存储，单机微秒级响应，常用于热点缓存、分布式会话 `Session`/`Token` 共享、计数器与分布式锁。
- **`RDB` vs `AOF` 持久化与混合持久化**：
  - **`RDB`（Redis Database，内存快照）**：`BGSAVE` 后台 `fork` 子进程把某一时刻全量内存写成二进制 `.rdb` 文件（体积小、恢复快，但快照间隔宕机会丢数据，大数据 `fork` 有内存峰值）；
  - **`AOF`（Append Only File，追加写日志）**：顺序追加写命令，默认 `appendfsync everysec` 最多丢 `1s` 数据（安全但体积大、恢复慢）；Redis `7/8` 改用 **`appendonlydir/` 多文件结构**（`.base.rdb` + `.incr.aof` + `.manifest`），开启 `aof-use-rdb-preamble yes` 后兼顾快照快恢复与低丢数。
- **安全四道门禁**：`bind 0.0.0.0`（容器内需监听虚拟网卡 `eth0` 以接收端口映射流量，不能写 `127.0.0.1`）+ 外层 `compose.yaml` `127.0.0.1:6379:6379` 仅限本机 + `requirepass` 密码 + `enable-protected-configs no`（Redis `7/8` 默认值，禁止运行时 `CONFIG SET dir` / `dbfilename` 改落盘路径写恶意文件，如写入 SSH 公钥或计划任务）。
- **内存防爆与淘汰策略**：不设 `maxmemory` 会持续膨胀触发宿主机 `OOM Killer`（Out of Memory Killer，内存溢出杀手）。默认 `noeviction` 写满即拒绝新写入保数据；纯缓存场景改用 `allkeys-lru` 淘汰最近最少使用的键；`evicted_keys` 归属 **`INFO stats`** 而非 `INFO memory`。
- **单线程阻塞与排查工具**：Redis 核心命令执行为单线程，生产禁用 `KEYS *` 全库扫描，改用游标分批 `SCAN`；**`Big Key`（大 Key）** 指“键背后的 Value 体积过大或元素过多”，排查用非阻塞的 `redis-cli --bigkeys`；耗时排查用 `SLOWLOG GET`（阈值 `slowlog-log-slower-than` 单位为微秒）。
- **缓存三大经典故障**：**缓存穿透**（查缓存和 DB 都不存在的假数据 → 缓存空值/布隆过滤器）、**缓存击穿**（单热点 Key 过期瞬间大量并发打穿 DB → 永不过期/互斥锁）、**缓存雪崩**（大批量 Key 集体过期或 Redis 整机宕机 → 随机过期抖动 + 主从/哨兵高可用）。
- **Rocky Linux 10 演进**：RHEL/Rocky 10 默认仓库用开源兼容分支 `Valkey` 替代原生 `redis` 包。

## 关键步骤

```bash
# —— Step 1 & 2A/2B：node2 基线核查与本地镜像版本确认 ——
free -h                                          # Mem 2.9Gi, available 1.2Gi, Swap 2.0Gi (0B used)
systemctl is-active docker k3s nginx             # 3 项均 active
sudo ss -lntp | grep 6379 || echo "port 6379 free"   # port 6379 free
dnf list --available valkey\* 2>/dev/null || true    # 无代理下 Docker CE 源超时 0.0 B/s，未拉出 valkey
sudo docker images                               # 本地已缓存 redis:alpine (5af80107c1ee, 174MB)
sudo ls -la /etc/systemd/system/docker.service.d 2>/dev/null || echo "no-docker-proxy-dir"
sudo timeout 30 docker pull redis:alpine || echo "pull-timeout-or-failed"   # 直连 registry-1.docker.io 被拒
sudo docker run --rm redis:alpine redis-server --version   # Redis server v=8.12.0 ...
getenforce                                       # Enforcing
```

```bash
# —— Step 2C：修正数据目录 UID 999 属主、写 redis.conf 与 compose.yaml 并离线拉起 ——
mkdir -p ~/redis-lab/data && cd ~/redis-lab
sudo chown -R 999:999 ~/redis-lab/data

cat << 'EOF' > redis.conf
bind 0.0.0.0
port 6379
protected-mode yes
requirepass '...'
enable-protected-configs no

dir /data
dbfilename dump.rdb
save 60 1

appendonly yes
appenddirname "appendonlydir"
appendfsync everysec
aof-use-rdb-preamble yes

maxmemory 64mb
maxmemory-policy noeviction

slowlog-log-slower-than 10000
slowlog-max-len 128
EOF

cat << 'EOF' > compose.yaml
services:
  redis:
    image: redis:alpine
    pull_policy: never
    container_name: lab-redis
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
    ports:
      - "127.0.0.1:6379:6379"
    volumes:
      - ./redis.conf:/usr/local/etc/redis/redis.conf:ro,Z
      - ./data:/data:Z
    healthcheck:
      test: ["CMD-SHELL", "REDISCLI_AUTH='...' redis-cli ping | grep -qx PONG"]
      interval: 10s
      timeout: 3s
      retries: 3
EOF

sudo docker compose up -d && sleep 5
sudo docker compose ps                           # Up 51 seconds (healthy), 127.0.0.1:6379->6379/tcp
sudo ss -lntp | grep 6379                        # LISTEN 127.0.0.1:6379 (docker-proxy)
ls -laZ ~/redis-lab ~/redis-lab/data             # 属主 UID 999 显示为 systemd-oom；user_home_t:s0；appendonlydir 0700
```

```bash
# —— Step 3：SELinux 域核对、密码拦截、持久化写入与容器重建恢复 ——
ps -efZ | grep '[r]edis-server'                  # system_u:system_r:spc_t:s0
sudo cat /etc/docker/daemon.json                 # {"firewall-backend": "nftables"}
sudo docker exec lab-redis redis-cli ping        # NOAUTH Authentication required.

sudo docker exec -e REDISCLI_AUTH='...' lab-redis sh -c '
  redis-cli set app:config "prod-v1"
  redis-cli set cache:session:1001 "user-fqh" EX 120
  redis-cli ttl cache:session:1001
  redis-cli bgsave
  sleep 1
  redis-cli info persistence | grep -E "rdb_last_bgsave_status|aof_enabled"
  redis-cli info memory | grep -E "used_memory_human|maxmemory_human|maxmemory_policy"
'
# OK; OK; 120; ERR Background save already in progress (已到点自动触发过 14:12 dump.rdb)
# rdb_last_bgsave_status:ok; aof_enabled:1; used_memory_human:1.57M; maxmemory_human:64.00M; maxmemory_policy:noeviction

sudo ls -lh ~/redis-lab/data ~/redis-lab/data/appendonlydir
# data: appendonlydir, dump.rdb (152B)
# appendonlydir: appendonly.aof.1.base.rdb (89B), appendonly.aof.1.incr.aof (186B), appendonly.aof.manifest (102B)

sudo docker compose down && sudo docker compose up -d && sleep 5
sudo docker exec -e REDISCLI_AUTH='...' lab-redis sh -c '
  redis-cli get app:config
  redis-cli get cache:session:1001
  redis-cli ttl cache:session:1001
'
# app:config 恢复为 prod-v1；cache:session:1001 已过 120s 自动失效，get 返回空、ttl 返回 -2
```

```bash
# —— Step 4：maxmemory 撞顶对比、SLOWLOG/SCAN/--bigkeys 排查与跨机端口隔离 ——
sudo -v
sudo docker exec -e REDISCLI_AUTH='...' lab-redis redis-cli config set maxmemory 3mb
head -c 524288 /dev/zero | tr '\0' 'a' | sudo docker exec -i -e REDISCLI_AUTH='...' lab-redis redis-cli -x set big:k1   # OK
head -c 524288 /dev/zero | tr '\0' 'b' | sudo docker exec -i -e REDISCLI_AUTH='...' lab-redis redis-cli -x set big:k2   # OK
head -c 524288 /dev/zero | tr '\0' 'c' | sudo docker exec -i -e REDISCLI_AUTH='...' lab-redis redis-cli -x set big:k3
# OOM command not allowed when used memory > 'maxmemory'.

sudo docker exec -e REDISCLI_AUTH='...' lab-redis redis-cli config set maxmemory-policy allkeys-lru
head -c 524288 /dev/zero | tr '\0' 'c' | sudo docker exec -i -e REDISCLI_AUTH='...' lab-redis redis-cli -x set big:k3   # OK
sudo docker exec -e REDISCLI_AUTH='...' lab-redis redis-cli info memory | grep -E "used_memory_human|maxmemory_human|maxmemory_policy|evicted_keys"
# used_memory_human:2.85M; maxmemory_human:3.00M; maxmemory_policy:allkeys-lru（evicted_keys 属 info stats 段故此处无输出）

sudo docker exec -e REDISCLI_AUTH='...' lab-redis sh -c '
  redis-cli config set slowlog-log-slower-than 0
  redis-cli keys "*"
  redis-cli scan 0 count 10
  redis-cli slowlog get 5
  redis-cli --bigkeys
  redis-cli config set slowlog-log-slower-than 10000
  redis-cli config set maxmemory 64mb
  redis-cli config set maxmemory-policy noeviction
'
# keys "*" -> big:k3, big:k2（app:config 与 big:k1 已被淘汰）
# slowlog get 5 显示自增 ID、时间戳、耗时(微秒)、命令数组与客户端 IP:port，AUTH 参数显示 (redacted)
# --bigkeys: Sampled 1 keys, Biggest string found "big:k3" has 524288 bytes

# node1 只读端口探测：
timeout 3 bash -c '</dev/tcp/192.168.56.12/6379' 2>/dev/null && echo "port-6379-open" || echo "port-6379-blocked"
# port-6379-blocked
```

```bash
# —— Step 5：查 evicted_keys 并清理容器与测试数据目录 ——
cd ~/redis-lab
sudo docker exec -e REDISCLI_AUTH='...' lab-redis redis-cli info stats | grep evicted_keys   # evicted_keys:3
sudo docker exec -e REDISCLI_AUTH='...' lab-redis redis-cli keys "*"                        # 仅剩 big:k3
sudo docker compose down
sudo rm -rf ~/redis-lab/data
ls -la ~/redis-lab                               # total 12；留存 compose.yaml (457B) 与 redis.conf (323B)
sudo ss -lntp | grep 6379 || echo "port 6379 free"   # port 6379 free
free -h                                          # available 1.2Gi
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| 本地离线部署与健康检查 | `docker compose up -d`、`docker compose ps` | 容器 `Up (healthy)`、`127.0.0.1:6379` 监听 | ✅ |
| 密码认证与跨机隔离 | 无密码 `redis-cli ping`、`node1` `/dev/tcp` 探测 | 无密码报 `NOAUTH`、`node1` 返回 `port-6379-blocked` | ✅ |
| 持久化与重建恢复 | `down`/`up` 后 `get app:config`、`ttl cache:session:1001` | 持久键恢复 `prod-v1`；过期键自动失效返回 `-2` | ✅ |
| 内存策略与大 Key 排查 | `maxmemory 3mb`、`noeviction` vs `allkeys-lru`、`info stats`、`--bigkeys` | 满后报错，切策略淘汰 `evicted_keys:3` 并扫描出 `big:k3` | ✅ |
| 课末环境清理 | `docker compose down`、`rm -rf ~/redis-lab/data`、`ss`、`free -h` | 容器与测试数据删除、`6379` 释放、`available 1.2Gi` | ✅ |
| 整机重启后仍生效 | — | 实验容器与数据目录已在课末清理，留存 `compose.yaml` 与 `redis.conf` 底稿 | 未验证（临时实验已清理） |

## 踩坑

- **Rocky 10 无代理下拉取 `valkey` / `docker pull` 失败** → `node2` 未配宿主机代理时直连外部仓库被拒 → 查 `sudo docker images` 发现本地已有缓存 `redis:alpine`（`8.12.0`），在 `compose.yaml` 配 `pull_policy: never` 离线拉起。
- **`compose.yaml` 写了 `:Z` 但宿主机仍显示 `user_home_t:s0`** → `/etc/docker/daemon.json` 未启用 `"selinux-enabled": true`，Docker 容器以 `spc_t` 运行故不执行 `:Z` 重打标签；同时官方 `redis` 镜像以 UID `999` 运行，须提前 `sudo chown -R 999:999 ~/redis-lab/data`（宿主机 `/etc/passwd` 把 `999` 映射显示为 `systemd-oom`）。
- **手动 `bgsave` 提示 `ERR Background save already in progress`** → `save 60 1` 触发的后台快照刚好正在或刚写完 `dump.rdb`（`14:12`），`sleep 1` 后查 `rdb_last_bgsave_status:ok` 正常。
- **`info memory | grep evicted_keys` 无输出** → 误把 `evicted_keys` 归进 `memory` 分段，实际该指标属于 **`INFO stats`**；改查 `info stats` 后顺利看到 `evicted_keys:3`。

## 卡点 / 没想明白的

- 课堂逐一厘清：`valkey\*` 反斜杠转义防通配符提前展开、`BGSAVE` 后台快照、`chown -R` 及宿主机 UID `999` 映射为 `systemd-oom`、`enable-protected-configs no` 语义、`grep -x`、`docker exec -e`、`set ... EX`、`ttl` 返回 `-1`/`-2`、`sudo -v`、`--bigkeys` 统计 Value 大小而非键名长度、`ls -la` `total 12` 磁盘块计量。
- 课后 5 题实测 `4.0/5`：Q3 将 `allkeys-lru` 误写成下划线 `allkeys_lru`，Q5 漏答具体利用的运行时命令 `CONFIG SET dir` / `CONFIG SET dbfilename`（均留待 `D+1（12-13）` 复测）。

## 面试题（5 道，对话中作答后批改）

1. （复述）在 Redis 的 `RDB` 与 `AOF` 两种持久化机制里，哪一种是把客户端执行的每一条写命令按顺序追加落盘、在默认 `appendfsync everysec` 下最多只丢约 1 秒数据的？
<details><summary>批改要点</summary>

`AOF`（Append Only File）。1 分（已作答：准确）。
</details>

2. （解释原因）今天在容器内的 `redis.conf` 中我们写了 `bind 0.0.0.0`，再到外层 `compose.yaml` 里把端口写成 `127.0.0.1:6379:6379`。为什么容器内的 `redis.conf` 不能直接写 `bind 127.0.0.1`？
<details><summary>批改要点</summary>

容器端口映射流量通过容器虚拟网卡 `eth0` 进入而非容器内回环 `127.0.0.1`；若容器内写死 `bind 127.0.0.1`，连宿主机端口映射也无法访问。1 分（已作答：结论正确；口述建议补明流量走容器虚拟网卡的机制）。
</details>

3. （应用新场景）如果线上要部署一台**纯业务热点缓存**（允许淘汰旧键、但绝不能把内存撑爆导致 `OOM`），除了配置 `maxmemory` 上限外，应该把 `maxmemory-policy` 从默认的 `noeviction` 改成今天实操过的哪个策略？
<details><summary>批改要点</summary>

`allkeys-lru`（注意严格使用连字符 `-` 而非下划线 `_`）。用户答 `allkeys_lru`，拼写连接符错误（Redis 配置不认下划线），扣 0.5 分。0.5 分。
</details>

4. （排障）在线上单线程事件循环出现卡顿怀疑有大 Key 阻塞时，应该用 `redis-cli` 的哪一个非阻塞命令行参数去安全扫描定位？
<details><summary>批改要点</summary>

`--bigkeys`（底层走 `SCAN` 分批扫描，不阻塞主线程）。1 分（已作答：准确）。
</details>

5. （反事实）假如在 `redis.conf` 里把 `enable-protected-configs` 从默认的 `no` 改成了 `yes`，且网络与密码未隔离，外部客户端就能利用什么运行时命令风险往宿主机磁盘任意路径写入恶意文件？
<details><summary>批改要点</summary>

可利用 `CONFIG SET dir` 与 `CONFIG SET dbfilename` 动态篡改落盘目录和文件名（如改成 `.ssh/authorized_keys`），再配合 `SAVE`/`BGSAVE` 往宿主机写后门文件。用户答出“运行时执行改配置命令留后门或勒索”，但漏掉具体的 `CONFIG SET dir` / `dbfilename` 机制，扣 0.5 分。0.5 分。
</details>

作答结果：4.0/5。最薄弱点：Q3 配置值连接符（`allkeys-lru` 非 `allkeys_lru`）与 Q5 运行时改路径攻击链（`CONFIG SET dir` / `dbfilename`），均留待 `D+1（12-13）` 复测。

## 复习记录

起算日是 12-12。

- [x] D+1（12-13，2/2（合并复习，三篇六题合计 4.5/6，不是本篇单独 6 题）；全部攻克课后两大薄弱点：准确写出 `allkeys-lru`（连字符）及 `CONFIG SET dir` 与 `CONFIG SET dbfilename` 运行时篡改落盘路径风险）
- [x] D+3（12-15，1/1（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；精准答出容器内 `bind 127.0.0.1` 只监听回环口、而宿主机端口映射走容器虚拟网口导致宿主机也无法访问）
- [x] D+7（12-19，1.5/3（合并复习，六题合计 4.0/6，不是本篇单独 6 题）；答对缓存雪崩；扣分点：Q1 将 `info stats` 误记为 `state`（扣 1 分）、Q3 将混合持久化增量 AOF 时间窗口误述为「恢复期间产生」，实为「`.base.rdb` 基线生成后至宕机前的增量写命令」（扣 0.5 分）；`D+7` 正式毕业，两处细节滚入后续技术抽查）
- [x] 扣分点回查（12-20，2/2（合并复习，六题合计 6.0/6，不是本篇单独 6 题）；全部攻克昨日 `D+7` 两处扣分点：精准答出 `info stats` 查 `evicted_keys`，以及混合持久化尾部增量 AOF 记录全量基线生成至宕机/重启间的写操作）
