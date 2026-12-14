# 04 Batching 与 Hierarchical Aggregation：少做重复工作

## 1. 先区别两个很像的词

你需要给 100 位同事送文件。

- Batching（批处理）：把 100 份文件装在同一个箱子里，一次运输。文件还是 100 份。
- Aggregation（聚合）：这 100 份文件都是销售小票，如果老板只关心销售额，就先汇总为一张报表再交给他。

| 方法 | 减少什么 | 是否保留每条原始信息 |
|---|---|---|
| Batch Insert | RPC、事务启动、提交次数等固定开销 | 可以全部保留 |
| Aggregation | 下游需要处理的记录或更新数量 | 聚合结果不包含所有细节；原始数据可另存 |
| Coalescing | 多次更新同一状态的重复工作 | 只保留符合语义的最新状态或合并结果 |

所以不能把 100 条记录放在一个批次，就宣称所有物理磁盘写入都减少 100 倍。

## 2. 为什么 Batching 能提高吞吐？

一次数据库写入有固定开销，例如网络往返、连接上的命令编码与解码、事务准备、日志刷盘；也有随记录条数增加的成本，例如真正修改数据、维护索引。

假设（教学数字）每个批次固定开销 4ms，每条数据额外花 0.1ms。

| 写入方式 | 计算 | 总时间（串行简化模型） |
|---|---|---:|
| 100 次单条操作 | 100 × (4 + 0.1)ms | 410ms |
| 一次写入 100 条 | 4 + 100 × 0.1ms | 14ms |

在这个模型中约快 29 倍，而不是固定快 100 倍。生产环境并发、数据库 group commit、锁、索引和网络都会改变收益。

大白话：每次去 Costco 买一盒牛奶，开车 20 分钟。如果一次买十盒，开车还是 20 分钟。省掉的是重复出门，不是牛奶本身的重量。

```mermaid
flowchart LR
    subgraph A[One by one]
        A1[Event 1] --> D1[(DB transaction 1)]
        A2[Event 2] --> D2[(DB transaction 2)]
        A3[Event 3] --> D3[(DB transaction 3)]
    end
    subgraph B[Batch]
        B1[Event 1] --> X[Batch buffer]
        B2[Event 2] --> X
        B3[Event 3] --> X
        X --> D4[(One batch transaction)]
    end
```

### 面试时该问什么？

> Can we batch these writes, or does each write need to be visible immediately?

这句话是为了确认 Freshness Requirement：用户是否允许你等一小会儿再保存/显示。

## 3. Batching 放在哪一层？

### 3.1 Application Layer：在应用或消费 Worker 中攒一批

```mermaid
flowchart LR
    K[(Kafka durable log)] --> W[Consumer]
    W --> B[Batch buffer]
    B -->|100 records or 100ms| D[(Database)]
    D -.->|Commit succeeds| O[Commit source offset]
```

每条 Kafka 事件都还在持久化日志中。Worker 攒到 100 条或等待 100ms，就把这一批写进 DB。成功后才确认已消费的连续 offset 范围。

如果 Worker 在攒到 99 条时崩溃，这 99 条尚未被成功确认消费，恢复后可重读。若 DB 成功但 offset 没提交，批次会重复；仍需 event_id 去重或幂等写。

错误设计：API 把事件放进自己内存中的 `list`，马上告诉用户成功，随后机器崩溃。这些已经承诺保存的事件没有任何可靠来源，无法重建。

### 3.2 Intermediate Processing：中间专门放一个 Batcher

例如用户点赞：

```text
User A liked Post 4
User B liked Post 5
User C liked Post 4
```

中间处理器将同一个窗口的计数汇总：

```text
Post 4: +2
Post 5: +1
```

```mermaid
flowchart LR
    K1[(Kafka Like Events)] --> B[Like Batcher]
    B -->|Post 4 +2 and Post 5 +1| K2[(Kafka Count Events)]
    K2 --> W[Idempotent sink]
    W --> D[(Likes DB)]
```

这里不是只把 3 条写装进 1 个请求，而是把 3 条原始事件变成 2 个下游计数更新。原始点赞关系、取消点赞和去重仍需按产品语义处理。

### 3.3 Database Layer：数据库内部合并提交

数据库也可能将多个事务的 WAL 一起 fsync（Group Commit），或者异步刷数据页。

大白话：不是每张小票都跑去保险柜放一次；攒一批，一次打开柜门。只要业务承诺的持久化边界不变，就能减少固定刷盘成本。

工程拓展：调整持久化策略可能牺牲故障后的数据完整性。Redis AOF 的策略可以是 `always`、`everysec` 或 `no`；常用的 `everysec` 不是固定 100ms。没有开启或正确配置持久化时，更不能把 Redis ACK 当作强持久化保证。实际使用哪一种，必须根据 RPO（Recovery Point Objective）与业务风险选择。

## 4. Batch Size 和 Flush Interval 是两回事

想象公交车：

- 满了 50 人就发车（max batch size）。
- 没坐满也最多等 5 分钟（max wait time）。

如果只设「必须满 50 人」，深夜只来 3 人，他们会等很久。如果只设每 5 分钟发车，高峰可能让一辆车挤进太多人。

```mermaid
flowchart TD
    A[New event] --> B[Append to buffer]
    B --> C{Size limit reached?}
    C -->|Yes| D[Flush batch]
    C -->|No| E{Max wait reached?}
    E -->|Yes| D
    E -->|No| F[Wait for event or timer]
    F --> B
```

实际系统会同时限制 records、bytes 与最长等待时间，还需要有限缓冲区、失败重试和关闭时的 flush/replay 策略。上图的等待表示事件循环或 timer 唤醒，并非忙等重复写入。

数字例子：输入稳定为 10K events/s，每条 1 KB。

```text
Batch size = 100
每批原始 payload = 100 KB
如果每批发一个 RPC：10K / 100 = 100 RPC/s
满批所需时间约 100 / 10K = 0.01s = 10ms
```

如果输入下降到 10 events/s，要攒满 100 条就需约 10 秒。所以必须设 timer。如果 timer 为 100ms，低流量下会频繁出现小批次，这是合理的延迟取舍。

**心法：满了就发，等久也发。**

## 5. 聚合究竟能省多少写？关键是每个 Key 在窗口内有多少重复事件

例子 A：同一个热门帖子一分钟收到 100 个赞。

```text
Without aggregation: 100 counter updates
With one-minute per-post aggregation: 1 counter update
```

如果允许一分钟延迟，计数更新减少 100 倍。

例子 B：100 个不同帖子，每个一分钟只得到 1 个赞。

```text
Without aggregation: 100 counter updates
With one-minute per-post aggregation: 100 counter updates
```

聚合没有减少计数更新数量，虽然仍可通过 batch RPC 节省网络与事务开销。

通用公式（同一窗口、同一业务指标）：

```text
E = total events in window
U = distinct keys touched in window
Aggregation reduction factor = E / U
```

例如 60K events/min、3K distinct post_ids/min，则计数器更新数从 60K 减少到约 3K（每个活跃 Key 输出一次时），20 倍。若增加 early trigger、多次输出或晚到修正，下游次数会更多。

窗口越长，重复 Key 被合并的机会越高，代价是数据延迟、状态占用和恢复成本。不要为了提高倍数就随意拉长窗口。

## 6. 计数正确性：`+100` 不是天然幂等

Worker 写入 `count += 100` 成功，但在确认消息前宕机。恢复后重新应用 `+100`，就会多计 100。

两种做法：

- 每个 batch 使用稳定唯一 `batch_id`，将「此 batch 已应用」和计数修改放在同一事务；重复批次不再加。
- 按 `(post_id, window_start, salt)` 存储绝对聚合值和单调版本，通过 UPSERT 替换旧版本。晚到事件修正使用新版本，重复旧版本不能覆盖新版本。

```mermaid
sequenceDiagram
    participant F as Aggregator
    participant D as DB
    F->>D: window W1 value 100 version 1
    D-->>F: Committed
    F->>D: Retry W1 value 100 version 1
    D-->>F: No change
    F->>D: W1 value 103 version 2
    D-->>F: Replace with 103
```

版本化 UPSERT 适用于同一聚合 Key 的绝对值；不能将不同 worker 的独立部分值互相覆盖。若数据需要精确去重，先定义有效事件的唯一性（例如一次点赞关系），再做聚合。

## 7. Hierarchical Aggregation：先小组统计，再交总部

想象学校一万名学生投票。校长亲自收每张票很慢，亲自向每个学生宣布结果也很慢。更聪明的方案：每个班主任先统计本班，校长合并班级统计，再把结果发给各班主任，由班主任通知班级。

- Fan-in：很多来源进入一个系统（收集）。
- Fan-out：一个结果送往很多目标（分发）。
- Hierarchical Aggregation：在中间节点先局部合并，根节点再全局合并，减少单点工作量。

### Step 1：直播间的原始问题（单个节点既收又发）

```mermaid
flowchart LR
    A[Viewer A like] --> R[Single app]
    B[Viewer B comment] --> R
    C[Viewer C like] --> R
    D[Viewer D comment] --> R
    R --> V1[Viewer A]
    R --> V2[Viewer B]
    R --> V3[Viewer C]
    R --> V4[Viewer D]
```

假设 1M 在线观众，每秒 10K 个事件。如果每个事件都单独广播给每位观众：

```text
10K events/sec × 1M viewers = 10B deliveries/sec
```

假设每个事件 100 B：总 payload 约 1 TB/s = 8 Tbps，未计协议开销。既有输入 Fan-in 压力，也有输出 Fan-out 压力。

### Step 2：先增加 Broadcast Nodes（只解决输出）

```mermaid
flowchart LR
    A[Viewer A events] --> R[Root processor]
    B[Viewer B events] --> R
    C[Other viewer events] --> R
    R -->|Shared update| B1[Broadcast node 1]
    R -->|Shared update| B2[Broadcast node 2]
    B1 --> V1[Viewer group A]
    B2 --> V2[Viewer group B]
```

假设有 100 个 broadcast nodes，每个管理 10K 连接。Root 只给 100 个节点发送共享更新，节点再分发给本地连接。Root 发送次数减少，但最终一百万用户仍要接收信息，最后一公里的总出站流量不会凭空消失。

连接可按 consistent hashing 分配，也可让 Gateway 通过 Pub/Sub 订阅直播间主题。长连接属于具体节点，节点迁移或重启需要重连、恢复游标与授权。

### Step 3：再增加 Write Processors（解决输入）

```mermaid
flowchart LR
    A[Viewer A] -->|Like comment 1| W1[Write processor 1]
    B[Viewer B] -->|Comment 2| W2[Write processor 2]
    C[Viewer C] -->|Like comment 1| W1
    D[Viewer D] -->|Comment 3| W3[Write processor 3]
    W1 -->|Partial aggregate| R[Root reducer]
    W2 -->|Partial aggregate| R
    W3 -->|Partial aggregate| R
    R --> B1[Broadcast node 1]
    R --> B2[Broadcast node 2]
    B1 --> V1[Viewer group A]
    B2 --> V2[Viewer group B]
```

写入处理器按 comment_id 分区，把同一评论的点赞在时间窗口里聚合，再向 Root 汇报局部结果。Root 只需合并部分结果并将共享更新发给广播节点。

假设 10K likes/sec，100 个写处理器，每秒各收到 100 个事件；如果每个 worker 每秒只输出一份可合并的局部汇总，Root 每秒接 100 份，而不是 10K 条单独消息。注意每份汇总可能有多个 Key，消息数减少不等于 bytes 同比例减少。

### 输出还需要产品层面的合并

对同一直播间点赞总数，只需每秒发布一次当前数字。如果每次更新 100 B，给 1M 用户每秒送一次：

```text
1M × 100 B/s = 100 MB/s ≈ 800 Mbps payload total
```

在 100 个广播节点间理想平均，每台约 1 MB/s（8 Mbps），不含连接开销和其他消息。这与之前每个事件全量广播的 1 TB/s 是不同业务语义：只传总数，而不是每个点赞事件。

评论文字是独立内容，通常不能用一个数字替代。可按批发送、分页、限制 UI 显示数量、按游标回补；是否抽样或丢弃必须由产品要求决定。

## 8. 什么指标能够做 Hierarchical Aggregation？

| 指标 | 局部结果怎么合并 |
|---|---|
| Count / Sum | 对局部结果求和（先去重） |
| Min / Max | 取局部最小/最大 |
| Average | 合并 sum 和 count，再除 |
| Unique users | 集合求并，或 HyperLogLog 近似合并 |
| P99 latency | 合并直方图或可合并 quantile sketch，再求分位数 |
| Top K | 候选集/全局计数需要正确合并；不能保证局部 Top K 并集就足够 |

为什么 Average 不能直接平均？

A 班 10 人平均 90 分，B 班 90 人平均 70 分。直接 `(90+70)/2=80` 错了。

```text
Total score = 10 × 90 + 90 × 70 = 7200
Total students = 100
Global average = 72
```

心法：**聚合之前先想合并规则；平均数背后有分子和分母。**

## 9. 工程拓展：分层不等于无限扩容

- Root 仍可能成为某个大直播间的热点。可按 room_id 分区，再对极热点进行进一步局部聚合。
- 多层窗口会增加延迟；要统一 window ID、事件时间和迟到处理策略，避免跨层重复计算。
- Slow Consumer 可能让广播节点内存增长，需要 bounded send buffer、断开慢连接或合并可替代状态。
- 需要准确记录的原始事件应先可靠保存，聚合视图可重建；不能用实时显示近似值作为最终计费依据。

英文面试表达：

> I would aggregate events close to their sources, merge partial aggregates at the root, and distribute shared updates through broadcast nodes. This reduces per-component fan-in and fan-out pressure at the cost of extra latency and coordination.

## 10. 本章速记

- Batching 省固定开销，Aggregation 省下游工作量。
- 满了就发，等久也发。
- 先局部统计，再全局合并。
- 分层减少单点压力，不会消除必须送达每个客户端的总成本。
- 计算可以重复，业务效果必须幂等。
