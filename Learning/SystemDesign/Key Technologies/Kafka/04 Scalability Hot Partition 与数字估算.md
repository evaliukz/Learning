# Scalability、Hot Partition 与数字估算

## 1. 先问什么，再算什么？

不要一上来背单 Broker 能处理多少消息。消息大小不同，结果差几千倍。先问：

> What's the expected peak event rate and the average payload size?
> How long do we need to retain the events?
> Do we require ordering across all events or only within a particular key?
> How many independent consumer groups will read this topic?

记住：一天约 100K 秒，1 KB = 1000 bytes，1 MB = 1000 KB，8 bits = 1 Byte。面试估算采用十进制；精确容量再用实际参数。

## 2. 从广告点击到磁盘和网络

假设 DAU=10M，每人每天点击10次（教学假设）。

第一步：10M × 10 = 100M events/day。

第二步：100M ÷ 100K ≈ 1K events/sec，精确除以86400约1157。

第三步：假设峰值5倍，约5K events/sec（精确约5787）。

第四步：每条1 KB，则峰值写入 5K × 1 KB = 5 MB/s = 40 Mbps。

第五步：每天 100M × 1 KB = 100 GB，保留7天为700 GB逻辑数据；RF=3 后为2.1 TB原始副本数据，不含索引、协议、压缩、磁盘余量。

第六步：如果3个 Group 全量读一次，峰值消费输出约15 MB/s；另外两份副本复制产生约10 MB/s网络数据（理想化，不含重试等）。不要把这几种流量混成单个网卡指标，实际取决于 Leader 分布和网络路径。

| 指标 | 估算 |
|---|---:|
| 平均事件速率 | 1K/s |
| 峰值事件速率 | 5K/s |
| 峰值 Producer payload | 5 MB/s |
| 每天逻辑存储 | 100 GB |
| 7天 RF3 存储 | 2.1 TB |

**日总量算存储，峰值算吞吐，副本乘空间，订阅组乘读流量。**

## 3. Partition 数与 Broker 数如何估算？

假设压测得到单 Partition 在目标延迟下能稳定承受 2K events/s，每个 Worker 能处理 1K events/s。峰值 5K/s。

- 写吞吐需要 ceil(5000/2000)=3 个 Partition。
- 消费需要 ceil(5000/1000)=5 个 Worker 槽；传统 Group 至少5个 Partition 才能用上五个 Worker。
- 预留故障和波动余量，可先选 8 或更多分区作为待验证方案；不是固定行业公式。

若每个 Broker 有 1 TB 可用物理空间，目标只用70%，2.1 TB ÷ 0.7 TB = 3 台是纯存储下限；RF3 也至少要求三台独立 Broker。若希望掉一台仍有恢复容量，则需要进一步增加容量并评估故障后的 Leader 负载、网络和重新复制。

单 Broker 1M messages/sec 或 1 TB 仅能作为非常粗略的假设，不能当作 Kafka 保证。若每条 1 KB，1M/s 就是 1 GB/s 或 8 Gbps 的原始输入，还没算复制与消费。消息大小、压缩、批量、磁盘、网卡、ACK、分区分布都会影响实际结果。

```mermaid
flowchart TD
 R[Peak rate and payload] --> W[Write throughput bound]
 R --> C[Consumer parallelism bound]
 W --> P[Partition count]
 C --> P
 D[Daily bytes retention replication] --> B[Broker storage bound]
 P --> B
 B --> V[Validate network CPU disk and failure headroom]
```

加 Broker 并不会自动把单个 Partition 拆开。需要足够多 Partition 和合理副本分配，才能利用新机器。迁移副本需要网络和磁盘资源；增加 Partition 可能改变 Key 路由，旧数据不会自动重新分区。

## 4. Hot Partition：开十个柜台，大家还是挤一个

Nike 广告突然火了，所有点击都以 ad_id=Nike 为 Key。即使 Topic 有十个 Partition，Nike 仍然只进入一个 Partition。

```mermaid
flowchart LR
 N[Hot ad: 9000 clicks/s] --> P0[P0 overloaded]
 A[Other ads] --> P1[P1]
 A --> P2[P2]
 A --> P3[P3]
```

High Cardinality（不同 Key 多）有帮助，但不能保证流量均匀。一个 Key 占九成流量，即使其余有一百万个 Key，也会出现热点。

四个解决策略：

| 策略 | 大白话 | 代价 |
|---|---|---|
| No key | 随手分给多个柜台 | 无同 Key 顺序保证 |
| Random salting | Nike 加上桶编号 | 下游需重新聚合 |
| Compound key | Nike + region 或 user bucket | 依赖第二字段分布，可能仍不均匀 |
| Backpressure | 限制进店人数 | 延迟增加，可能需拒绝请求 |

### Salt 数字练习

单 Partition 容量 3K/s，Nike 9K/s，理论至少3个独立负载桶；可以选择更多 Salt 留余量。假设6个 Salt，每桶约1.5K/s。不同 Salt 仍可能哈希碰撞到同一个 Partition，必须监测实际负载并配置足够分区。

```mermaid
flowchart LR
 N[Nike events] --> S[Salt by stable event hash]
 S --> A[Nike:0 partial count]
 S --> B[Nike:1 partial count]
 S --> C[Nike:2 partial count]
 A --> M[Merge by ad ID and window]
 B --> M
 C --> M
```

工程拓展：如果 Kafka 已经按 Salt 分流，但 Flink 第一件事就是 keyBy(ad_id)，流量又会聚在一个计算节点。需要先按 ad_id + salt 局部聚合，再按 ad_id 合并较低频的结果。Count/Sum 可合并；Average 要保留 sum 和 count；Distinct 和 P99 需要适当的数据结构，不能直接相加或平均。

如果是银行账户扣款，需要同账户严格顺序，就不能简单随机拆分 Key。应该先讨论缩短关键区、业务额度划分或单资源限流。

**心法：先定义顺序范围，再选分区键；可拆的是独立工作，不可拆的是必须串行的业务约束。**

## 5. Consumer Lag 与积压

假设每秒来10K条消息，消费者只能处理6K条，高峰持续60秒。每秒积压4K，总积压240K条，每条1KB约240MB。高峰后每秒只来2K，剩余处理能力4K/s，约60秒排空。

```mermaid
flowchart LR
 P[Arrival 10K/s] --> Q[Kafka backlog grows 4K/s]
 Q --> W[Workers 6K/s]
```

如果正常流量仍大于消费能力，积压不会排空。Queue 是蓄水池，不是水泵。监控每分区 lag、最老未处理消息年龄、消费速率、生产速率与预计排空时间。Lag 是 Offset 差，压缩日志或事务等情况下不必等于精确消息数；时间指标通常更直接对应业务 SLA。

英文：
> Based on the peak rate, I'd estimate the required partitions from both producer throughput and consumer parallelism. I'd also check for hot keys, retention storage, and replication traffic.
