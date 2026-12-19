整个 Distributed System Design 归纳成六大核心矛盾，作为长期学习的分类框架:
| 核心矛盾 | 对应心法 |
|---|---|
| **机器会坏** | 可靠恢复、故障隔离 |
| **数据会多** | 水平扩展、读写权衡 |
| **请求会挤** | 流量控制、减少重复工作 |
| **资源会抢** | 并发竞争、分布式协调 |
| **副本会不同步** | 数据一致性、分布式事务 |
| **消息会乱、会丢、会找不到人** | 事件顺序、可靠恢复、数据路由 |


值得掌握的 12 个底层心法

| # | 底层心法 | 核心口诀 | 典型技术 |
|---|---|---|---|
| 01 ✅ | **可靠性与恢复 Reliability & Recovery** | 存、编、记、补、缓、去 | Outbox、Relay、Replay、Idempotency |
| 02 | **并发竞争 Concurrency Control** | 多人抢一个，要么排队，要么抢锁，要么比较版本 | Lock、CAS、OCC、Atomic Operation |
| 03 | **数据一致性 Data Consistency** | 确定谁说了算，其他副本负责追赶 | Source of Truth、Replication、Reconciliation |
| 04 | **水平扩展 Horizontal Scaling** | 单机扛不住，拆分、分配、路由 | Sharding、Partitioning、Consistent Hashing |
| 05 | **读写权衡 Read-Write Tradeoff** | 读得多就提前算，写得多就延后算 | Cache、Index、Denormalization、Materialized View |
| 06 | **流量与过载 Overload Protection** | 能挡就挡，能缓就缓，扛不住就降级 | Rate Limiting、Queue、Backpressure、Load Shedding |
| 07 | **故障隔离 Fault Isolation** | 局部故障，局部消化，避免全局崩溃 | Timeout、Circuit Breaker、Bulkhead |
| 08 | **分布式协调 Distributed Coordination** | 明确谁负责、负责多久、过期后谁接手 | Leader Election、Lease、Fencing Token |
| 09 | **分布式事务 Distributed Transactions** | 能一起提交就一起提交，否则分步推进、失败补偿 | Local Transaction、Saga、2PC |
| 10 | **事件顺序与时间 Ordering & Time** | 区分先后、因果和版本，尽量缩小保序范围 | Sequence Number、Logical Clock、Versioning |
| 11 | **数据分发与路由 Routing & Fan-out** | 找到目标、建立映射、按需分发 | Pub/Sub、Registry、Fan-out on Read/Write |
| 12 | **减少重复工作 Work Reduction** | 能复用就复用，能合并就合并，能跳过就跳过 | Caching、Batching、Coalescing、Bloom Filter |

这些心法如何跨题应用, 你会发现，看起来完全不同的系统设计题，底层经常在解决同一种矛盾。
| 底层心法 | 场景 A | 场景 B | 场景 C |
|---|---|---|---|
| 可靠性与恢复 | Worker 宕机 | 聊天断线重连 | AI Agent 中断恢复 |
| 并发竞争 | Ticketmaster 抢票 | 电商扣库存 | 多 Worker 抢任务 |
| 数据一致性 | Cache 和 DB | 搜索索引和 DB | 读写副本同步 |
| 水平扩展 | 分布式 Cache | Kafka Partition | 向量数据库分片 |
| 读写权衡 | Twitter Feed | 商品搜索 | Dashboard 预聚合 |
| 流量与过载 | 秒杀系统 | API Gateway | LLM 请求排队 |
| 故障隔离 | 微服务调用 | 第三方支付 | Agent Tool Calling |
| 分布式协调 | 定时任务调度 | Worker 接管 | 分布式锁 |
| 分布式事务 | 订机票酒店 | 支付与发货 | 多步骤工作流 |
| 事件顺序 | 微信消息 | 协同编辑 | 数据库复制 |
| 数据分发 | 聊天消息 | 直播弹幕 | 股票价格推送 |
| 减少重复工作 | CDN | Web Crawler | LLM Prefix Cache |
