# W11 补短板第三课：私有环境 ↔ 公有云组件对照 & ELK/MQ 面试口径

- 日期：2026-12-15（Asia/Shanghai，课堂教学跨越 12-14 ~ 12-15 完成）
- 考点：运维扩展 —— 私有环境 ↔ 公有云组件对照（阿里云 / `AWS` / 腾讯云）、云上双层安全排障与托管 `RDS` 边界、`ELK`/`EFK` 集中式日志架构 vs `Grafana Loki`、主流 `MQ`（`RabbitMQ` / `Apache Kafka 4.0 KRaft` / `Apache RocketMQ`）选型与积压/防丢/幂等防重面试口径。不是 RHCSA EX200
- 环境：无实机实验（概念架构映射、对比取舍与面试场景演练；宿主机 16GB 内存与 `node2` `2.9Gi` 条件下不强行安装重型 `ELK`/`Kafka` 组件，亦未变更 `node1`/`node2` 运行态进程）
- 状态：完成（私有环境 ↔ 三大公有云映射与云上排障切换、集中式日志架构对比、三大 `MQ` 选型与高频故障口径、3 轮随堂场景演练全对与 5 道总检验题 `4.0/5` 全部完成）
- 来源：课堂对话与场景推演记录。无实机命令重跑

## 目标

将前 10 周在 `node1`/`node2` 亲手搭建过的私有环境组件系统映射为阿里云、`AWS` 与腾讯云等价云产品，厘清云上排障边界，并掌握大厂高频面试但受限于实验虚机内存无法本地全套部署的 `ELK` 日志栈与 `MQ` 消息队列核心原理与排障口径。

## 关键概念

- **私有环境 ↔ 公有云核心映射与责任共担边界**：
  - 区分 **`IaaS`（基础设施即服务）自管** vs **`PaaS`（平台即服务）全托管**：自建虚机运维内核、软件与高可用切换；上云后底层托管，重心转向 `VPC` 拓扑、安全组、白名单、`RAM`/`IAM`/`CAM` 最小权限与控制台监控慢日志。
  - **组件映射与同名撞车防坑**：
    - 计算与网络：虚机 → 阿里云 `ECS`（Elastic Compute Service）/ 腾讯云 `CVM` / `AWS EC2`（注意 `AWS ECS` 是弹性容器服务）；私网 → `VPC`；无公网业务机出网 → `NAT` 网关 + `EIP`；
    - 负载均衡：阿里云 `SLB` 家族下分七层 `ALB`（Application Load Balancer）、四层 `NLB`（Network Load Balancer）与传统型 `CLB`（Classic Load Balancer）；腾讯云负载均衡简称 `CLB`（Cloud Load Balancer）；`AWS` 为 `ELB`（`ALB`/`NLB`）；
    - 数据库与缓存：`RDS`（无宿主机 `SSH` 权限，改参数走参数模板、接入先查 **IP 白名单**）、缓存 → 阿里云 `Tair`（兼容 Redis） / `AWS ElastiCache`；
    - 存储、容器与安全：块存储云盘 → 阿里云 `EBS`（Elastic Block Storage，旗舰 `ESSD`）/ 腾讯云 `CBS` / `AWS EBS`（Elastic Block Store）；文件存储 `NAS`/`CFS`/`EFS`；对象存储 `OSS`/`COS`/`S3`；容器服务 `ACK`/`TKE`/`EKS` + 镜像仓 `ACR`/`TCR`/`ECR`；云监控与日志 `SLS`/`CLS`/`CloudWatch`；权限 `RAM`/`CAM`/`IAM`（`AK/SK`）；域名与入口 `DNS`（阿里云内网 `PrivateZone`）/`Route 53`、`CDN`、`WAF`。
  - **云上网络排障**：公网访问 `EIP` 报 `Connection timed out` 先排查**控制台安全组入方向规则**（有状态 `Stateful`）+ **机器内 `firewalld`**（`AWS` 加查无状态 `NACL`）；放通后若变 `Connection refused` 则用 `ss -lntp` 核对是否只监听了 `127.0.0.1`。
- **`ELK`/`EFK` 集中式日志 vs `Grafana Loki`**：
  - **为什么不用单机 `journalctl`/`grep`**：多节点分散难串联、`K8s` `Pod` 销毁导致现场日志消失、扫大文件拖垮业务磁盘读写。
  - **`ELK`/`EFK` 链路**：`Filebeat`（`Go` 编写、几十 MB 轻量边缘采集） → `[Kafka 削峰缓冲防故障刷屏写垮下游]` → `Logstash`（`JVM` 进程、`Grok` 正则解析，若应用直接输出 `JSON` 可省掉） → `Elasticsearch`（`Lucene` 倒排索引秒级全词检索，但堆内存与磁盘开销极高） → `Kibana`（`KQL` 查询界面）。
  - **协议现状**：2021 年 Elastic 改用 `SSPL` 后 `AWS` 分叉出 Apache 2.0 的 `OpenSearch`（2024-09 移交 Linux 基金会）；2024 年底 Elastic 8.16.0 起为免费核心源码重新新增 `AGPLv3` 开源选项。
  - **`Grafana Loki`（常配 `Promtail`/`Grafana Alloy`）**：**只索引元数据标签**（`namespace`/`pod`/`app`），正文压缩存廉价对象存储，内存与存储成本远低于 `ELK`，且 `LogQL` 与 `PromQL` 原生对齐，适合已用 `Prometheus + Grafana` 且预算/内存受限的团队。
- **`MQ`（消息队列）选型与面试三大故障口径**：
  - **价值与代价**：异步提速、应用解耦、削峰填谷；代价是链路变长、最终一致性延迟及额外运维成本。
  - **三大主流队列对比**：
    - `RabbitMQ`（`Erlang` / `AMQP`）：万级 `TPS`、极低延迟、路由灵活、带 Web `UI`，但消息海量堆积能力较弱；
    - `Apache Kafka`（`Scala`/`Java`）：十万～百万级 `TPS`、磁盘顺序写极强堆积、`ELK` 缓冲与大数据流首选；**`Kafka 4.0`（2025-03 发布）已彻底移除 `Apache ZooKeeper`，全面强制使用内置 `KRaft`（Kafka Raft 元数据模式）**（老版升级需先经 `3.9` 桥接）；
    - `Apache RocketMQ`（`Java`）：十万级 `TPS`、轻量无状态 `NameServer` 路由、`Broker` 主从，**原生支持定时/延时消息（如 30 分钟未付关单）与分布式事务消息**，电商/金融交易首选。
  - **高频故障口径**：
    1. **积压（`Lag`）**：先查上游暴涨、消费崩溃或下游慢查询/频繁 `Rebalance`；注意**同一消费者组内一个 `Partition` 同时只能被一个消费者占用**，消费者数已等于分区数时盲目扩容无效，须修慢查询或建更多分区的临时中转 `Topic` 搬运消化；
    2. **防丢消息三端协同**：发送端 `acks=all` + 重试、服务端多副本 `ISR` 与持久化、**消费端关掉自动提交改在业务写库成功后再手动提交 `Offset`**；
    3. **防重复消费**：分布式“至少一次”投递下靠消费端做**幂等性**（全局唯一业务 `ID` + 数据库唯一索引，或 `Redis SET ... NX` 防重锁）。

## 关键步骤

```bash
# 无实机命令操作（本课聚焦私有/公有云架构对照与 ELK/MQ 面试口径演练）
```

## 验证

| 检查项 | 命令 / 依据 | 预期结果 | 结果 |
|---|---|---|---|
| 阶段 1 场景：云上 `ECS` 访问 `EIP` `Connection timed out` | 口头场景演练 | 精准定位安全组 + 机器内 `firewalld` 双层丢包拦截 | ✅ |
| 阶段 2 场景：已有 `Prometheus + Grafana` 且内存吃紧日志选型 | 口头场景演练 | 选 `Grafana Loki`，准确说出按标签索引的底层差异 | ✅ |
| 阶段 3 场景：`3` 分区 `Kafka Topic` 从 `3` 扩到 `6` 消费者 | 口头场景演练 | 判断不能翻倍，精准说出单分区同组独占规则与多余实例闲置 | ✅ |
| 课后总检验（5 题分层闭环） | 对话作答批改 | 独立作答 `4.0/5`（Q4 `RDS` 白名单错误待 `D+1` 复测） | ✅ |
| 重启后仍生效 | — | 本课无实机配置或进程变更 | 未验证（无实机变更） |

## 踩坑

- **AI 首段对照表漏掉部分缩写全称且将缩写排在全称之前** → Turn 1 表格前两列提前写出 `ALB`/`NLB`/`CLB` 并遗漏 `EBS`/`CBS`/`ACR`/`TCR`/`ECR`/`CC` 英文全称，Turn 2 仍滑过 `GNU`/`SQL` → 立即补全全部缩写的英文全称、中文释义及同名撞车区分，并在每条输出前强制执行“全大写/混合大写缩略词扫描”防线（建议通过 `/learn` 固化至全局规则）。

## 卡点 / 没想明白的

- 课堂厘清：`ALB`/`NLB`/`CLB`（阿里云传统型 vs 腾讯云云负载均衡同名区分）、`EBS`/`ESSD`/`CBS`、`ACR`/`TCR`/`ECR`、`CC` 攻击、`GNU`、`SQL`、`KRaft`（`Kafka 4.0` 移除 `ZooKeeper`）、网络 `ACK`（`Acknowledgment`）与阿里云容器服务 `ACK` 区分。
- 课后 5 题实测 `4.0/5`：Q4 误把同 `VPC` 新扩容 `ECS` 连不上托管 `RDS` 应优先去控制台核查的选项答成 `firewalld`（漏掉 `RDS` **IP 白名单**，留待 `D+1（12-16）` 重点复测）；Q3 选对 `Apache RocketMQ` 但额外误称“只有它才支持定时延时消息”，已纠偏为“原生支持定时延时 + 分布式事务消息”双核心优势（`RabbitMQ` 亦可通过死信/插件实现）。

## 面试题（5 道，对话中作答后批改）

1. （复述）在阿里云的负载均衡 **`SLB`** 产品家族里，如果业务需要像 `Nginx` 或 `Traefik Ingress` 那样按域名和 `HTTP` 请求路径做**七层**路由分发，应该选用 **`ALB`** 还是 **`NLB`**？
<details><summary>批改要点</summary>

`ALB`（Application Load Balancer，应用型负载均衡）。1 分（已作答：准确）。
</details>

2. （解释原因）在日均日志量很大、容易遇上故障刷屏的 **`ELK`** 生产采集链路中，为什么很多团队会在 `Filebeat` 和 `Logstash`（或 `Elasticsearch`）之间加一层 `Kafka` 消息队列？
<details><summary>批改要点</summary>

用来**削峰填谷**——突发故障刷屏时日志量暴涨，先暂存在 `Kafka` 磁盘队列排队，防止瞬间写爆下游 `Logstash` 或 `Elasticsearch`（让后端按自身消化能力匀速消费）。1 分（已作答：准确）。
</details>

3. （应用新场景）电商平台需要同时支持“下单 30 分钟未支付自动关单”的定时延时消息，以及“交易订单创建与扣款强一致性”的分布式事务消息。在 **`RabbitMQ`**、**`Apache Kafka`**、**`Apache RocketMQ`** 这三款主流消息队列里，最适合优先选哪一款？
<details><summary>批改要点</summary>

`Apache RocketMQ`（核心依据是同时具备**原生定时/延时消息**与**分布式事务消息**能力）。1 分（已作答 `Apache RocketMQ` 选型正确；纠偏补充：并非“只有它才支持延时消息”，`RabbitMQ` 也可借助死信队列或插件实现，且面试口述须兼顾分布式事务消息优势）。
</details>

4. （排障）团队把自建 `MySQL` 迁移到了阿里云云数据库 **`RDS`**，紧接着在同一个专有网络 **`VPC`** 里新扩容了一台 **`ECS`** 业务机。结果发现这台新 `ECS` 连不上 `RDS`（原来的旧 `ECS` 却一切正常），且云上没有 `RDS` 宿主机的 **`SSH`** 登录权限。按照托管 `RDS` 的排障边界，最先应该去 `RDS` 控制台检查哪一项配置？
<details><summary>批改要点</summary>

检查 `RDS` 实例的 **IP 白名单（或关联安全组放行）**，确认新扩容 `ECS` 的内网 IP 是否已加入白名单（旧 `ECS` 正常而新 `ECS` 不通是最典型特征）。0 分（用户误答为 `firewalld`——混淆了普通 `ECS` 系统内防火墙与托管 `RDS` 控制台白名单配置，留待 `D+1（12-16）` 重点复测）。
</details>

5. （反事实）假如某业务为了省事，在 `Kafka` 消费端启用了**“一拉到消息就立刻自动提交 `Offset`（消费位移）”**，结果某天消费者刚把一条订单扣款消息从 `Broker` 拉进内存、数据库写入还没完成时，进程突然 **`OOM`** 崩溃重启了。从消息可靠性的角度看，这条消息后续会发生什么后果？
<details><summary>批改要点</summary>

**消息会永久丢失**：因为 `Offset` 已提前自动提交推进，进程 `OOM` 重启后再向 `Broker` 拉取消息时会从新位置继续往后读，跳过刚才那条未写完库的消息。1 分（已作答：结论正确，口述可补充重启后从已推进 `Offset` 往后读取而跳过的机制）。
</details>

作答结果：4.0/5。最薄弱点：Q4 混淆 `ECS` 本机 `firewalld` 与托管 `RDS` 控制台 **IP 白名单**（留待 `D+1（12-16）` 重点复测，并顺带巩固 `RocketMQ` 原生延时与分布式事务双优势口径）。

## 复习记录

起算日是 12-15。

- [ ] D+1（12-16）
- [ ] D+3（12-18）
- [ ] D+7（12-22）
