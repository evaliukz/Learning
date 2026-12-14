# 02 Sharding 与 Hot Key：把写入分开，但不要把问题藏起来

## 1. 为什么一台数据库不够时要分片？

想象学校只有一个办公室，所有学生都去登记成绩。办公室最多每秒处理 1,000 次登记，而全校每秒需要 10,000 次。我们开 10 个办公室，每个负责不同学生，理论上每个处理 1,000 次。

这就是 Horizontal Sharding（水平分片）：把同一类表的不同记录分给不同节点。每个分片是整体数据的一部分，不是完整副本。

```mermaid
flowchart LR
    A[Application] --> R[Shard router]
    R -->|Users 1 to 1000| S1[(Shard 1)]
    R -->|Users 1001 to 2000| S2[(Shard 2)]
    R -->|Users 2001 to 3000| S3[(Shard 3)]
```

| 技术 | 学校例子 | 作用 |
|---|---|---|
| Replication | 每个办公室都拥有全校学生成绩副本 | 读扩容、可用性、冗余 |
| Horizontal Sharding | 每个办公室负责不同学生 | 分散写入与存储 |
| Vertical Partitioning | 成绩和健康档案交给不同部门 | 分离字段及不同访问模式 |

实际中每个 Shard 还可能包含一个 Leader 和多个 Replica。10 个逻辑 Shard 不一定只需要 10 台物理机器。

## 2. Partition Key：按照什么规则分配？

例如写一个用户的帖子，选择 `user_id` 作为 Partition Key。哈希函数把 user_id 转成一个稳定的数字，Router 根据这个数字找到分片。

```python
# 教学示意：生产环境使用稳定哈希，不使用 Python 进程随机化的 hash()
import zlib

def shard_for(user_id, n):
    return zlib.crc32(str(user_id).encode()) % n
```

不要把这段代码直接用于需要平滑扩容的生产数据库：n 改变时大量 Key 的归属会改变。后面会学习 fixed slots 和 consistent hashing。

![好的分片键和不均匀的分片键对比](images/partition-key-load.png)

图中左边通过用户 ID 分散流量，右边按国家分片，一个国家超过机器容量，另一个国家大量空闲。问题不是服务器总容量不足，而是负载分布不均衡（Skew）。

### 一个简单数字例子

有 3 台机器，每台安全处理 2K writes/s。系统共 5K writes/s。

| 方案 | Shard A | Shard B | Shard C | 结果 |
|---|---:|---:|---:|---|
| 按用户哈希，理想均匀 | 1.7K | 1.7K | 1.6K | 都在安全容量内 |
| 按国家，流量偏斜 | 4K | 0.8K | 0.2K | A 超载 |

虽然总容量都是 6K，后一种方案仍然会失败。**平均数会掩盖热点。**

### 选择好 Key 的三条标准

1. High Cardinality（高基数）：有足够多不同值，例如数百万 user_id，而不是只有两个状态值。
2. Even Load Distribution：不仅数据条数均匀，还要看每个 Key 每秒的写入次数。
3. Data Locality：经常一起读取或需要原子更新的数据尽量位于同一分片。

例如用户订单系统：按 order_id 哈希能分散订单，但查一个用户所有订单可能访问很多分片；按 user_id 哈希能把同一用户订单集中起来，却可能遇到超大商户或用户热点。

```mermaid
flowchart LR
    A[Get orders for user 42] --> R[Router]
    R -->|user_id partition key| S[(One shard)]
    B[Query orders by status globally] --> G[Scatter gather]
    G --> S1[(Shard 1)]
    G --> S2[(Shard 2)]
    G --> S3[(Shard 3)]
```

Scatter-Gather：把一个查询发给多个分片，再合并结果。不是免费操作：网络往返、排序、聚合、最慢节点和部分失败都增加成本。需要全局查询时可构建专用读模型、搜索索引或 OLAP 表。

**心法：分得均匀，还要取得方便。**

## 3. Redis Cluster 怎样知道 Key 在哪台机器？

普通取余：`hash(key) % number_of_nodes`，机器数量改变，除数改变，大量数据要重新分配。

Redis Cluster 的思路：给世界上的 Key 先分配固定编号的储物柜（Hash Slot），再把柜子交给不同仓库（Redis Node）。

```text
slot = CRC16(key) % 16384
```

若使用合法 hash tag，例如 `order:{123}:info` 和 `order:{123}:items`，Redis 会针对花括号内的非空部分计算 slot，因此可把有关 Key 放在同一 slot。注意过度集中也会造成热点。

```mermaid
flowchart LR
    W[Write key X] --> H[CRC16 mod 16384]
    H --> M[Client slot map]
    M -->|slot 3| A[(Node A)]
    M -->|slot 10000| B[(Node B)]
    C[Redis cluster metadata] -.->|Refresh map| M
```

举例（简化）：Node A 管 0~5,000，Node B 管 5,001~10,000，Node C 管 10,001~16,383。新增 D 时，迁移一部分 slot 给 D，slot 总数保持不变。

Client 维护 Slot Map，通过集群元数据刷新。如果请求打到错误节点，可能收到 MOVED（较长期的路由变化）或 ASK（迁移中的临时重定向，按协议发送 ASKING 后重试）。

Consistent Hashing 是另一种减少扩容搬迁的方法，使用固定哈希空间与节点位置；Virtual Nodes 改善节点负载分布。Redis 的固定 slots 与经典 consistent hash ring 并不是同一个算法。

## 4. Vertical Partitioning：别让冷热字段绑在一起

一个帖子包含内容、图片地址、点赞数、评论数、浏览事件。正文很少更新，浏览和点赞却频繁发生。如果都挤在一个记录中，可能让热点计数、数据页、索引、内容读取相互干扰。

```sql
-- 简化的 schema：将不同访问模式分开
CREATE TABLE post_content (
    post_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    body TEXT,
    media_url TEXT,
    created_at TIMESTAMP
);

CREATE TABLE post_metrics (
    post_id BIGINT PRIMARY KEY,
    like_count BIGINT,
    view_count BIGINT
);

CREATE TABLE post_events (
    event_id VARCHAR(64) PRIMARY KEY,
    post_id BIGINT,
    event_type VARCHAR(32),
    event_time TIMESTAMP
);
```

```mermaid
flowchart TD
    A[Post API] --> C[(Content store)]
    B[Like and view updates] --> M[(Counter store)]
    B --> E[(Append-only event store)]
    E --> L[Analytics pipeline]
    L --> O[(OLAP store)]
```

- Content：传统数据库、索引与缓存，读多写少。
- Metrics：高频更新计数，可选择专门计数存储、批处理或拆分计数。
- Events：追加写，按时间保留，可进入 Kafka、时序库、列式分析库或对象存储。

逻辑拆表不等于立即部署三套数据库。可以先在同一数据库拆表，实际瓶颈出现再独立扩容。拆库会引入跨库查询、一致性和维护成本。

生活例子：病人的姓名、出生日期很少改；每天体温记录很多。把两者放在不同记录本，比每测一次体温就改整份档案更合理。

## 5. Deep Dive：Hot Key（热点键）为什么分片后仍然会出现？

你开了 100 个收银台，每个柜台负责一类商品。某个明星推出限量款，所有人都买这一件商品。其他 99 个柜台空着，只有一个柜台忙不过来。

普通 hash 分散的是不同 Key。一个 Key 无论被请求多少次，都映射到同一 slot/分片。即使使用 Consistent Hashing，也不能自动把一个 Key 的更新拆成很多份。

假设一个热门帖子有 100K likes/s，而一个 shard 安全处理 2K updates/s。即使所有其他帖子都很冷，这个 Key 也超过单 shard 能力。

### 方案 A：Split All Keys（固定拆分所有计数器）

```mermaid
flowchart TD
    P[post123 likes] -->|Split into 3 counters| A[(post123:0)]
    P --> B[(post123:1)]
    P --> C[(post123:2)]
    A --> S[Sum when reading]
    B --> S
    C --> S
```

将计数器拆成 k 个子 Key，写入根据事件 ID 或用户 ID 的稳定哈希分配。例如：

```text
post123:0 = 400
post123:1 = 350
post123:2 = 450
Total = 1,200
```

每次新的有效点赞只增加其中一个子计数；读总数时再 SUM。

```python
# 教学伪代码：inc_once 必须实现去重与计数的原子提交
from zlib import crc32

def count_like(post_id, event_id, k):
    salt = crc32(event_id.encode()) % k
    inc_once(key=f'{post_id}:{salt}', event_id=event_id, delta=1)
```

关键点：子 Key 必须实际分散到足够多的节点，不能因为 hash tag 等规则全部落在同一个 slot；重试同一事件必须路由到相同的子计数和去重边界。

100K/s 除以每子分片安全 2K/s = 理论至少 50 个子分片；如果选择 100 个均匀子分片，平均约 1K/s。但如果 100 个子 Key 落在 10 台机器上，每台仍平均 10K/s，因此还要算实际机器容量。

代价：原来读一个 counter，现在读 k 个，Read Amplification 上升；如果预创建全部子 Key，Key 和元数据数量增加。稀疏地创建实际用到的子 Key 可以降低存储，但不一定降低查询扇出。

### 方案 B：Split Hot Keys Dynamically（只拆热门 Key）

普通帖子只有一个 counter，检测到热点后才拆分。这样不必给每个冷门帖子都维护很多子 Key。

```mermaid
flowchart TD
    A[Monitor per-key write rate] --> B{Above threshold?}
    B -->|No| C[Keep original key]
    B -->|Yes| D[Publish split config with epoch]
    D --> E[Writers route to subkeys]
    D --> F[Readers include base and subkeys]
    E --> G[Aggregate current total]
    F --> G
```

有两种读法：

- 简单版：读时总查固定上限的子 Key（不存在算 0），也读旧 base。写端在热点出现时才开始使用子 Key。缺点是读放大仍存在。
- 复杂版：维护 Key 对应的 split_count/version，读写端依据配置查询或写入。必须处理配置传播慢、旧版本请求、切换期间重复或遗漏的问题。

工程拓展：假设原计数 500，切换后子计数总和 700。读端要读取 base + 子计数 = 1,200，直到有明确的迁移协议将 base 纳入新结构。不能切换后只读子 Key，也不能把 base 复制到每个子 Key，否则会多计。

对于不允许强一致性丢失的计数，跨分片读取不是天然的全局原子快照。如果业务只需要 eventual count 可以接受暂时不一致；严格计费、限量库存和余额校验需要额外协调或不同设计。

### 什么东西能拆，什么东西不能随意拆？

| 数据 | 能否用简单分片累加 | 原因 |
|---|---|---|
| 浏览次数、有效点赞计数 | 可以，先保证事件去重 | SUM 可合并 |
| 平均延迟 | 不直接平均 | 保存 sum 和 count |
| 用户姓名和地址 | 不适合 | 一个整体记录存在版本与并发约束 |
| 可用座位、库存余额 | 不能盲拆 | 必须保证总消费不超配额 |
| 银行余额 | 不能仅靠分散计数实现转账 | 账本可汇总，但扣款约束需要原子性和正确授权 |

**心法：能相加的答案可以拆，必须一起成立的约束不能随便拆。**

## 6. Deep Dive：Online Resharding（在线扩容）怎么搬家？

8 个 Shard 扩展为 16 个，不能关门几小时再搬数据。想象一家超市把部分货物搬到新店，同时还要营业。

```mermaid
flowchart TD
    A[Old shard is authoritative] --> B[Snapshot and copy data]
    B --> C[Capture ongoing changes via CDC or durable log]
    C --> D[Apply changes to destination]
    D --> E[Validate versions deletes and lag]
    E --> F[Switch routing with fencing epoch]
    F --> G[New shard becomes authoritative]
    G --> H[Retain old data for controlled rollback window]
    H --> I[Cleanup after verification]
```

- Snapshot：初始全量复制。
- CDC（Change Data Capture）：把搬家期间新增、更新、删除的记录继续补过去。
- Dual Write：另一种迁移手段，同时写旧和新。两个独立数据库写入不自动原子；需要可靠日志、重试、幂等、对账和明确权威端。
- Cutover：确认目标追平后切换读写路由，使用版本或 fencing 防止旧写者继续提交。

### 为什么直接读新库优先不一定正确？

假设旧库是 v3，新库还停在 v2，如果新库里已有记录就优先读取，会读到旧值；如果目标中一条数据被删除，而旧库仍有旧副本，盲目 fallback 可能让已删除数据复活。

因此需要明确迁移范围、版本、水位线、删除标记、权威读取策略。未验证完成前优先从旧权威读通常更简单；也可做版本化读但设计更复杂。不能声称 dual write 自身保证不丢数据。

### 英文面试回答

> I would use a high-cardinality partition key to spread writes while keeping common access patterns local. If a single key becomes hot, I would split an aggregatable counter into subkeys and merge the partial counts. During resharding, I would copy the existing data, replay changes, validate the destination, and switch routing only after it catches up.

## 7. 本章速记

- 数据多 → 分片；读多 → 读副本或缓存；同一个 Key 太热 → 拆 Key 或改变写入模型。
- 逻辑拆分字段与物理拆分数据库是两个决策。
- 写入分得越散，查询时可能越需要合并。
- 迁移不仅搬旧数据，也要追搬家期间的新数据。
