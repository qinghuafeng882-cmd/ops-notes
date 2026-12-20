# W11 补短板第二课：Python 运维实用脚本（HTTP API + JSON 解析 + 告警输出）

- 日期：2026-12-13（Asia/Shanghai）
- 考点：运维扩展 —— Python 标准库 `urllib.request` / `urllib.error` / `json` / `argparse` / `sys` 零依赖调监控 HTTP API、多层 JSON 安全解析、`HTTPError` vs `URLError` 异常分层、三态退出码（`0`/`1`/`2`）、`HTTP POST` Webhook 推送与本地 `http.server` 负向故障注入自测。不是 RHCSA EX200
- 环境：Rocky Linux 10.2（VirtualBox），`node1`（`192.168.56.11`，`Python 3.12.13`、`requests 2.32.4`，`prometheus` / `prometheus-node-exporter` / `prometheus-alertmanager` 均 `active`，测试脚本目录 `~/ops-scripts`），用户 `fqh`
- 状态：完成（Prometheus `/api/v1/targets?state=active` 探测、`prom_health_check.py` 标准库巡检与 `POST` Webhook 推送、本地 `mock_webhook.py` 五类正负向接口门禁、`nginx-prometheus-exporter` 停服触发真实 `exit 1` 告警推送及恢复清理全部通过）
- 来源：课堂终端记录。归档时没有重跑

## 目标

脱离单纯 Shell 文本拼接，在 `node1` 使用 Python 3 零依赖标准库编写结构化 Prometheus 巡检与 Webhook 告警脚本，掌握 HTTP `GET`/`POST`、JSON 序列化/反序列化、异常分层与三态退出码规范，并用本地 Mock 服务完成全边界故障注入验收。

## 关键概念

- **为什么运维要补 Python（vs Bash）**：Bash 擅长粘合本地命令与系统状态；面对多层嵌套 JSON、`4xx`/`5xx` 与超时异常区分、以及结构化告警推送时，Shell 依赖 `jq`（命令行 JSON 处理工具）且易脆弱，而 Python 原生 `dict`/`list` 与 `try/except` 清晰稳健。
- **零依赖标准库 vs `requests`**：
  - **标准库 `urllib.request` + `json`**：装好 `python3` 即可运行，无第三方依赖（受限离线/裸机环境最稳兜底）；
  - **第三方库 `requests`**（需通过包管理工具 `pip` 或系统 RPM 安装）：生产代码最常用，`requests.get/post(..., json=..., timeout=...)` + `resp.raise_for_status()` + `resp.json()` 更简洁，面试须同时说清两种路线取舍。
- **包、模块与 `.` 层级**：标准库按 `包(目录) -> 子模块(.py) -> 类/函数 -> 对象属性/方法` 逐层以 `.` 访问（如 `urllib.request.urlopen`、`json.loads`、`resp.status`）。
- **JSON 与 Python 类型及编码转换**：
  - 对象 `{...}` ↔ `dict`、数组 `[...]` ↔ `list`、`true`/`false` ↔ `True`/`False`、`null` ↔ `None`；
  - **反序列化**：`resp.read().decode("utf-8", errors="replace")` 转 `str` 后用 `json.loads(...)` 变字典；
  - **序列化**：`json.dumps(..., ensure_ascii=False)` 转 `str` 后必须 `.encode("utf-8")` 编成二进制字节（`bytes`），才能传入 `urllib.request.Request(..., data=..., method="POST")` 并配 `"Content-Type": "application/json; charset=utf-8"`。
- **异常分层与安全取值防线**：
  - **`HTTPError` 是 `URLError` 的子类**：`except urllib.error.HTTPError` 必须排在 `except urllib.error.URLError` 前面，否则 `4xx`/`5xx` 会被 `URLError` 提前吞掉而拿不到 `err.code`；Python 3.12 中超时可能直接抛 `TimeoutError` 或包装在 `URLError.reason` 内，两处均需覆盖；
  - **字典安全取值**：用 `字典.get("键", 默认值)` 配合 `isinstance(..., dict/list)` 校验外层结构，避免 `KeyError` 或 `null` 触发 `AttributeError` 导致脚本崩溃。
- **三态退出码与日志不丢行**：
  - `0` = 全健康、`1` = 业务目标异常告警、`2` = 脚本自身调用/超时/解析/推送异常（绝不把脚本超时混同为健康或业务告警）；
  - 后台重定向日志 `> mock_webhook.log 2>&1 &` 须配 `python3 -u`（无缓冲）或 `print(..., flush=True)` 立即刷盘，防止内存缓冲导致故障日志滞后空白。

## 关键步骤

```bash
# —— Step 1：node1 核查 Python 环境、监控服务基线与 Prometheus targets JSON 结构 ——
python3 --version                                          # Python 3.12.13
python3 -c "import requests; print(requests.__version__)" 2>&1 || echo "no-requests-installed"   # 2.32.4
systemctl is-active prometheus prometheus-node-exporter prometheus-alertmanager                  # 3 项均 active
curl -fsS --connect-timeout 3 --max-time 5 'http://localhost:9090/api/v1/targets?state=active' | python3 -m json.tool | head -n 45
# 返回 status: "success" -> data.activeTargets[] -> labels.{job, instance}, health: "up", lastError: ""
```

```bash
# —— Step 2 & Step 3：在 ~/ops-scripts 编写并升级 prom_health_check.py（标准库巡检 + POST Webhook 推送） ——
mkdir -p ~/ops-scripts && cd ~/ops-scripts
cat << 'EOF' > prom_health_check.py
#!/usr/bin/env python3
from datetime import datetime
import argparse
import json
import sys
import urllib.error
import urllib.request


def fetch_json(url, timeout):
    """发起 HTTP GET 请求并反序列化 JSON 响应。"""
    try:
        with urllib.request.urlopen(url, timeout=timeout) as resp:
            status_code = resp.status
            body = resp.read().decode("utf-8", errors="replace")
            data = json.loads(body)
            return True, status_code, data, ""
    except urllib.error.HTTPError as err:
        return False, err.code, None, f"HTTP 错误: {err.code} {err.reason}"
    except urllib.error.URLError as err:
        if isinstance(err.reason, TimeoutError):
            return False, 0, None, f"连接超时（超过 {timeout} 秒）"
        return False, 0, None, f"网络/连接错误: {err.reason}"
    except TimeoutError:
        return False, 0, None, f"读取响应超时（超过 {timeout} 秒）"
    except json.JSONDecodeError as err:
        return False, 0, None, f"JSON 解析失败: {err}"
    except Exception as err:
        return False, 0, None, f"未知异常: {err}"


def send_webhook(webhook_url, alert_payload, timeout):
    """以 HTTP POST 发送 JSON 告警载荷。"""
    body_bytes = json.dumps(alert_payload, ensure_ascii=False).encode("utf-8")
    req = urllib.request.Request(
        webhook_url,
        data=body_bytes,
        headers={"Content-Type": "application/json; charset=utf-8"},
        method="POST",
    )
    try:
        with urllib.request.urlopen(req, timeout=timeout) as resp:
            resp.read()
            return True, resp.status, ""
    except urllib.error.HTTPError as err:
        return False, err.code, f"Webhook HTTP 错误: {err.code} {err.reason}"
    except urllib.error.URLError as err:
        if isinstance(err.reason, TimeoutError):
            return False, 0, f"Webhook 连接超时（超过 {timeout} 秒）"
        return False, 0, f"Webhook 网络错误: {err.reason}"
    except TimeoutError:
        return False, 0, f"Webhook 读取超时（超过 {timeout} 秒）"
    except Exception as err:
        return False, 0, f"Webhook 未知异常: {err}"


def main():
    parser = argparse.ArgumentParser(description="检查 Prometheus 采集目标健康状态")
    parser.add_argument(
        "--url",
        default="http://localhost:9090/api/v1/targets?state=active",
        help="Prometheus targets API 地址",
    )
    parser.add_argument(
        "--timeout",
        type=float,
        default=3.0,
        help="请求超时时间（秒）",
    )
    parser.add_argument(
        "--webhook",
        default="",
        help="可选：发现异常目标时推送 JSON 告警的 Webhook URL",
    )
    args = parser.parse_args()

    ok, code, payload, err_msg = fetch_json(args.url, args.timeout)
    if not ok:
        print(f"[ERROR] 接口调用失败 (http_code={code}): {err_msg}", file=sys.stderr)
        sys.exit(2)

    if not isinstance(payload, dict) or payload.get("status") != "success":
        print(f"[ERROR] Prometheus 返回状态异常: {payload}", file=sys.stderr)
        sys.exit(2)

    data_obj = payload.get("data")
    if not isinstance(data_obj, dict):
        print("[ERROR] 返回数据缺少 data 对象", file=sys.stderr)
        sys.exit(2)

    targets = data_obj.get("activeTargets")
    if not isinstance(targets, list):
        print("[ERROR] 返回数据缺少 activeTargets 列表", file=sys.stderr)
        sys.exit(2)

    unhealthy = []
    for item in targets:
        if not isinstance(item, dict):
            continue
        health = item.get("health", "unknown")
        if health != "up":
            raw_labels = item.get("labels")
            labels = raw_labels if isinstance(raw_labels, dict) else {}
            unhealthy.append({
                "job": labels.get("job", "unknown"),
                "instance": labels.get("instance", "unknown"),
                "health": health,
                "lastError": item.get("lastError", ""),
            })

    summary = {
        "total": len(targets),
        "unhealthy_count": len(unhealthy),
        "unhealthy": unhealthy,
    }
    print(json.dumps(summary, ensure_ascii=False, indent=2))

    if unhealthy:
        if args.webhook:
            alert_payload = {
                "title": "Prometheus 采集目标异常告警",
                "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
                "unhealthy_count": len(unhealthy),
                "unhealthy": unhealthy,
            }
            sent_ok, push_code, push_err = send_webhook(
                args.webhook, alert_payload, args.timeout
            )
            if not sent_ok:
                print(
                    f"[ERROR] 告警推送失败 (http_code={push_code}): {push_err}",
                    file=sys.stderr,
                )
                sys.exit(2)
            print(f"[INFO] 告警已推送至 Webhook (http_code={push_code})")
        sys.exit(1)
    sys.exit(0)


if __name__ == "__main__":
    main()
EOF
chmod +x prom_health_check.py
python3 -m py_compile prom_health_check.py
./prom_health_check.py --help
./prom_health_check.py; echo "exit_code=$?"                # total: 5, unhealthy_count: 0, exit_code=0
```

```bash
# —— Step 4A：启动本地 mock_webhook.py 并执行正常不误报 / 401 / 坏 JSON / 死端口 / 超时 5 类自测 ——
cd ~/ops-scripts
cat << 'EOF' > mock_webhook.py
#!/usr/bin/env python3
from datetime import datetime
from http.server import BaseHTTPRequestHandler, HTTPServer
import json
import time


class MockHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/unauth":
            self.send_response(401)
            self.end_headers()
            self.wfile.write(b"unauthorized\n")
        elif self.path == "/slow":
            time.sleep(1.5)
            self.send_response(200)
            self.end_headers()
            try:
                self.wfile.write(b"{}\n")
            except OSError:
                pass
        elif self.path == "/bad-json":
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b"not-json\n")
        else:
            self.send_response(404)
            self.end_headers()
            self.wfile.write(b"not found\n")

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        body = self.rfile.read(length).decode("utf-8", errors="replace")
        now = datetime.now().strftime("%H:%M:%S")
        print(f"=== [{now}] POST {self.path} ===", flush=True)
        try:
            print(json.dumps(json.loads(body), ensure_ascii=False, indent=2), flush=True)
        except Exception as err:
            print(f"[RAW/ERR] {err}: {body}", flush=True)
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"ok\n")

    def log_message(self, format, *args):
        pass


if __name__ == "__main__":
    HTTPServer(("127.0.0.1", 19099), MockHandler).serve_forever()
EOF
python3 -m py_compile mock_webhook.py
python3 -u mock_webhook.py > mock_webhook.log 2>&1 &
sleep 1 && sudo ss -lntp 'sport = :19099'                   # LISTEN 127.0.0.1:19099 pid=551960

./prom_health_check.py --webhook http://127.0.0.1:19099/alert; echo "case1_healthy=$?"      # exit 0
./prom_health_check.py --url http://127.0.0.1:19099/unauth; echo "case2_401=$?"             # http_code=401 -> exit 2
./prom_health_check.py --url http://127.0.0.1:19099/bad-json; echo "case3_badjson=$?"       # JSON 解析失败 -> exit 2
./prom_health_check.py --url http://127.0.0.1:19999/api/v1/targets; echo "case4_deadport=$?" # Connection refused -> exit 2
./prom_health_check.py --url http://127.0.0.1:19099/slow --timeout 0.5; echo "case5_timeout=$?" # 读取响应超时 -> exit 2
sleep 2 && cat mock_webhook.log                            # 空（健康状态未误推告警）
```

```bash
# —— Step 4B：停用 nginx-prometheus-exporter 触发真实告警推送、核对日志、恢复与清理 Mock ——
sudo systemctl stop nginx-prometheus-exporter
sleep 18
./prom_health_check.py --webhook http://127.0.0.1:19099/alert; echo "case6_alert=$?"
# unhealthy_count: 1 (nginx 127.0.0.1:9113 health="down"); [INFO] 告警已推送至 Webhook (http_code=200); case6_alert=1
cat mock_webhook.log                                       # 收到 === [13:59:20] POST /alert === 与完整 JSON 载荷

sudo systemctl start nginx-prometheus-exporter
sleep 18
./prom_health_check.py --webhook http://127.0.0.1:19099/alert; echo "recover_exit=$?"       # unhealthy_count: 0; recover_exit=0

pkill -f 'mock_webhook.py'                                 # Terminated
sudo ss -lntp 'sport = :19099'                             # 端口监听已清空
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| `Prometheus` 接口全健康巡检 | `./prom_health_check.py --webhook ...` | `total: 5`、`unhealthy_count: 0`、无误推日志、`exit 0` | ✅ |
| 负向异常门禁（`401` / 坏 JSON / 死端口 / 超时） | 对 `mock_webhook.py` 与 `19999` 跑 `case2`–`case5` | 全由 `try/except` 接管输出可读报错，均返回 `exit 2` | ✅ |
| 目标掉线告警与 `Webhook POST` 推送 | 停 `nginx-prometheus-exporter` 后跑 `--webhook`、`cat mock_webhook.log` | 捕出 `health: "down"` 与 `lastError`，收到 `POST /alert` `200`、`exit 1` | ✅ |
| 服务恢复与测试进程清理 | 重启 `nginx-prometheus-exporter`、`pkill -f`、`ss` | 恢复 `exit 0`、`mock_webhook.py` 终止、`19099` 释放 | ✅ |
| 重启后仍生效 | — | 按需执行 CLI 脚本，未配 `cron`/`timer`，脚本已落盘 `~/ops-scripts/` | 未验证（未配常驻自启） |

## 踩坑

- **AI 跨天对话时间锚定口误与未拆解“曾作为黑盒贴过的 Python 语法”** → 本对话从 `12-12` 跨天延续至 `12-13`，AI 一度口误把今早 `Step 1` 查到的 `requests 2.32.4` 说成“昨天”；且给出 `mock_webhook.py` 时误以为 `11-25` 贴过 `/tmp/webhook_receiver.py` 就跳过拆解 `self.end_headers()`、`self.rfile`/`self.wfile`、`flush=True` 与 `serve_forever()` → 及时纠正并补讲全部语法，并将「严格禁止把黑盒测试脚本视为已学知识点」与「跨天长对话必须先核对时间戳再引用前事」两条防线写入全局规则 `GEMINI.md`。

## 卡点 / 没想明白的

- 课堂按主次裁决与逐项拆解理清：`jq`（命令行 JSON 解析工具，本课不深究）、`pip`（Python 包管理工具）、包（`Package`）与模块（`Module`）及 `.` 层级访问、`http.server` 读写流与协议头空行分隔 `end_headers()`、`Content-Length` 整型强转、`tuple` 元组、`flush=True` 与 `-u` 无缓冲、`-c` / `-m` 运行参数。
- 课后 5 题实测 `5/5` 全部答对；小幅术语打磨：Q2 精确表述为“`URLError` 会抢先拦截导致进不去 `HTTPError` 分支而拿不到 `err.code`”；Q3 在 Python 中规范称 `bytes` 为“字节类型/字节串”（区别于“字节码 bytecode”）并记住 `.encode("utf-8")`。

## 面试题（5 道，对话中作答后批改）

1. （复述）在今天编写的 `prom_health_check.py` 三态退出码约定里，退出码 **`2`** 代表什么情况？
<details><summary>批改要点</summary>

代表脚本自身请求或处理失败（如网络连接失败、超时、`4xx`/`5xx` HTTP 错误、JSON/结构解析失败或 Webhook 推送异常），用来与代表“监控目标异常告警”的退出码 `1` 区分开。1 分（已作答：准确写出抓取失败或解析失败；可补充 Webhook 推送异常同样归入 `2`）。
</details>

2. （解释原因）在 `fetch_json` 的 `try ... except` 异常捕获里，为什么必须把 `except urllib.error.HTTPError` 写在 `except urllib.error.URLError` 的前面？
<details><summary>批改要点</summary>

`HTTPError` 是 `URLError` 的子类；若把 `URLError` 写在前面，服务器返回的 `4xx`/`5xx` 错误会被 `URLError` 抢先捕获吞掉，进不到 `HTTPError` 分支，也就拿不到具体的 `err.code` 状态码。1 分（已作答：要点完整；表述可打磨为“被 `URLError` 抢先捕获而进不去 `HTTPError` 分支”）。
</details>

3. （应用新场景）把告警字典 `alert_payload` 通过标准库 `urllib.request.Request` 发 `HTTP POST` 推送给 Webhook 时，为什么在传给 `data=` 之前不能只写 `json.dumps(alert_payload)`，还必须再接 `.encode("utf-8")`？
<details><summary>批改要点</summary>

`json.dumps()` 返回的是文本字符串（`str`），而 `Request` 的 `data=` 参数只接收二进制字节（`bytes`），必须通过 `.encode("utf-8")` 把字符串编码为字节串后才能发送。1 分（已作答：要点准确；口述注意区分 Python `bytes`“字节串/字节类型”与“字节码”概念）。
</details>

4. （排障）在后台重定向运行 `mock_webhook.py > mock_webhook.log 2>&1 &` 时，如果代码里不写 `flush=True` 也不在启动时加 `python3 -u`，排查日志时会出现什么现象？
<details><summary>批改要点</summary>

`print()` 默认会先把输出留在内存缓冲区里攒够一块再写磁盘，导致请求明明已经发出，但立刻 `cat` 日志文件却出现输出延迟甚至暂时看不到最新告警的现象。1 分（已作答：准确）。
</details>

5. （反事实）在解析 Prometheus 返回的目标字典时，如果把安全的 `item.get("health", "unknown")` 改写成直接下标 `item["health"]`，当某次返回的一个目标字典里刚好缺少 `"health"` 键时，脚本会怎样？
<details><summary>批改要点</summary>

直接抛出 `KeyError` 异常并导致脚本报错中断退出（`.get()` 则会返回默认值 `"unknown"` 安全继续）。1 分（已作答：准确指出 `KeyError` 与脚本中断）。
</details>

作答结果：5/5。整体掌握扎实（标准库 HTTP `GET`/`POST`、JSON 安全解析与负向自测门禁均一次过关；口述留意 `HTTPError` 进不去分支与 `bytes` 字节串术语）。

## 复习记录

起算日是 12-13。

- [x] D+1（12-15 补测原 12-14 到期，1/1（合并复习，五篇六题合计 4.5/6，不是本篇单独 6 题）；精准答出 `401`/`404` 会被前置 `URLError` 抢先捕获导致拿不到状态码；口述可顺带补明 `HTTPError` 是 `URLError` 子类及 `err.code`）
- [x] D+3（12-16，2/2（合并复习，三篇六题合计 5.5/6，不是本篇单独 6 题）；精准答出退出码 `2` 与 `1` 分离避免监控链路自身故障误判为业务异常，及 `Request` `data=` 须传 `bytes` 字节串故需 `.encode("utf-8")`；口述可补全 `json.dumps()` 返回 `str`）
- [x] D+7（12-20，2/2（合并复习，六题合计 6.0/6，不是本篇单独 6 题）；答对 `flush=True`/`-u` 实时刷盘防日志滞后及字典直接下标缺失键报错中断，口述可顺带补全“默认内存缓冲攒块落盘”与 `KeyError` 异常名；`D+7` 正式毕业）
