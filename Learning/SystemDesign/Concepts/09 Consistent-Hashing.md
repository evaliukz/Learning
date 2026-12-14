# Consistent Hashing 深入讲解与面试笔记

---

# 1. Consistent Hashing 要解决什么问题？

假设我们正在设计一个类似 Ticketmaster 的票务系统。

最开始只有一台数据库：

```mermaid
flowchart TD
    Client --> ApplicationServer["Application Server"]
    ApplicationServer --> Database
```

数据库中保存：

```text
Event information
Ticket inventory
Venue information
Pricing
```

用户和活动越来越多以后，单台数据库可能无法承受：

* 数据量
* 读取流量
* 写入流量
* 网络连接
* CPU 和内存压力

于是我们需要把活动数据分布到多个数据库：

```text
Database 1
Database 2
Database 3
```

```mermaid
flowchart LR
    App["Application Server"] --> DB1[(Database 1)]
    App --> DB2[(Database 2)]
    App --> DB3[(Database 3)]
```

这就是：

```text
Sharding
```

现在需要解决的问题是：

> 给定一个 Event ID，系统怎么知道它应该存在哪个数据库？

随着数据和流量增长，需要把 Event 数据分散到多个数据库，并决定每个 Event 应该属于哪个数据库。

---

# 2. 第一种尝试：Modulo Hashing

最简单的方法是：

```text
database_id = hash(event_id) % number_of_databases
```

假设有三台数据库：

```text
DB 0
DB 1
DB 2
```

对于 Event 1234：

```text
hash(1234) = 某个数字

这个数字 % 3 = 1

所以：
Event 1234 -> DB 1
```

其他 Event 同理：

```text
Event 5678 -> DB 0
Event 9012 -> DB 2
```

---

## 2.1 Hash Function 在做什么？

```mermaid
flowchart LR
    Event["Event ID"] --> Hash["hash(event_id)"]
    Hash --> Mod["取模：% 3"]
    Mod --> DB0[(Database 0)]
    Mod --> DB1[(Database 1)]
    Mod --> DB2[(Database 2)]
```

Hash Function 像一个固定的“号码转换器”。

输入：

```text
Event ID = 1234
```

输出：

```text
一个看起来随机的大整数
```

它有一个重要特点：

```text
同一个 Event ID
每次都会得到相同的 Hash
```

所以系统不需要保存：

```text
Event 1234 在 DB 1
```

只要重新算一遍，就能找到数据库。

---

## 2.2 `% 3` 在做什么？

对 3 取余数，结果只可能是：

```text
0
1
2
```

刚好对应三台数据库：

```text
0 -> DB 0
1 -> DB 1
2 -> DB 2
```

这种方式简单，而且通常可以把大量不同 Event 比较均匀地分散到数据库中。

---

# 3. Modulo Hashing 最大的问题：N 不能轻易变化

```mermaid
flowchart LR
    Key["同一个 Event ID"] --> Hash["hash(event_id)"]
    Hash --> Old["% 3：旧数据库映射"]
    Hash --> New["% 4：新增数据库后的映射"]
    Old --> Change["许多 Key 会被分配到不同数据库"]
    New --> Change
```

问题出现在：

```text
number_of_databases
```

发生变化时。

假设原来有三台数据库：

```text
database_id = hash(event_id) % 3
```

现在业务增长，需要增加第四台数据库：

```text
database_id = hash(event_id) % 4
```

看起来只是把 3 改成 4，但很多 Event 的计算结果都会发生变化。

---

## 3.1 具体例子

假设：

```text
hash(Event A) = 10
```

原来：

```text
10 % 3 = 1
-> DB 1
```

增加数据库以后：

```text
10 % 4 = 2
-> DB 2
```

所以 Event A 必须从：

```text
DB 1 搬到 DB 2
```

再假设：

```text
hash(Event B) = 15
```

原来：

```text
15 % 3 = 0
```

现在：

```text
15 % 4 = 3
```

Event B 也要搬家。

---

## 3.2 为什么不是只有一部分数据去新数据库？

我们的理想想法是：

```text
新增 DB 3
-> 从现有数据库各拿一点数据
```

但是 `% N` 的计算规则本身变了。

原来计算：

```text
hash % 3
```

现在计算：

```text
hash % 4
```

绝大多数 Hash Value 的余数都会改变。

所以不只是新数据库获得数据，而是：

```text
DB 0 的数据去 DB 1
DB 1 的数据去 DB 2
DB 2 的数据去 DB 0
一些数据去 DB 3
```

几乎所有数据库都在互相搬数据。

把数据库数量从 3 改成 4 会改变几乎所有 Event 的映射，造成大规模数据重分布和数据库负载飙升。

---

# 4. 删除节点也有相同问题

```mermaid
flowchart LR
    Key["同一个 Event ID"] --> Hash["hash(event_id)"]
    Hash --> Before["3 个节点：% 3"]
    Hash --> After["节点故障后：% 2"]
    Before --> Remap["映射规则改变，许多 Key 需要重新分配"]
    After --> Remap
```


假设有一台数据库挂了。

原来：

```text
hash(event_id) % 3
```

现在剩两台：

```text
hash(event_id) % 2
```

映射规则再次整体改变。

因此：

```text
增加节点
删除节点
```

都会导致大量数据重新分布。

---

## 大白话

公司原来有三间办公室，按照下面的规则分员工：

```text
工号 % 办公室数量
```

现在只增加一间办公室，却发现几乎所有员工都要重新换座位。

如果其中一间办公室关闭，也几乎是全公司重新搬家。

Consistent Hashing 的目标就是：

> 增减办公室时，只搬少量员工。

---

# 5. Consistent Hashing：把 Hash Space 变成环

Consistent Hashing 不再直接计算：

```text
hash(key) % number_of_nodes
```

它首先建立一个固定的 Hash Space。

为了方便理解，假设 Hash Space 是：

```text
0–99
```

然后首尾连接起来，变成：

```text
Hash Ring
```

可以想象成钟表：

```text
                 0
           90         10

       75                 25

           60         40
                 50
```

真实系统可能使用：

```text
0 到 2^32 - 1
```

但原理完全一样。

Consistent Hashing 的核心是把数据和数据库节点同时映射到一个固定环上，Key 沿顺时针方向寻找负责它的第一个节点。

---

# 6. 把数据库节点放到环上

假设有四台数据库，为了方便演示，均匀放在：

```text
DB 1 -> 0
DB 2 -> 25
DB 3 -> 50
DB 4 -> 75
```

环可以展开写成：

```text
DB1(0) ---- DB2(25) ---- DB3(50) ---- DB4(75) ---- 回到 DB1
```

真实系统不一定手动指定位置，而可能对节点标识做 Hash：

```text
hash("DB1")
hash("DB2")
hash("DB3")
```

---

# 7. 把 Event 也放到环上

收到 Event 时，计算：

```text
hash(event_id)
```

假设：

```text
Event A -> 10
Event B -> 30
Event C -> 72
Event D -> 90
```

然后使用规则：从 Event 的位置开始，沿顺时针方向找到第一台数据库。

所以，沿顺时针方向选择遇到的第一个节点：

```mermaid
flowchart LR
    A["Event A @ 10"] --> A2["DB2 @ 25"]
    B["Event B @ 30"] --> B2["DB3 @ 50"]
    C["Event C @ 72"] --> C2["DB4 @ 75"]
    D["Event D @ 90"] --> D2["绕过环尾，回到 DB1 @ 0"]
```

---

# 8. 每台数据库实际负责哪个区间？

根据“顺时针第一台节点”的规则，各节点负责其与前一个节点之间的 Key：

```mermaid
flowchart LR
    R1["(0, 25]"] --> DB2["DB2 @ 25"]
    R2["(25, 50]"] --> DB3["DB3 @ 50"]
    R3["(50, 75]"] --> DB4["DB4 @ 75"]
    R4["(75, 99] + 0"] --> DB1["DB1 @ 0"]
```

环上的范围按顺时针方向解释。

---

# 9. 增加数据库时为什么只移动少量数据？

![架构示意图](images/09-consistent-hashing-figure-09-1.png)

现在增加：DB5 at 90

加入前，DB1 负责：(75, 99] + 0

加入后，只有原来由 DB1 负责的相邻区间被拆分：

```mermaid
flowchart LR
    Before["加入前：DB1 负责 (75, 99] + 0"] -->|DB5 at 90 加入| DB5["DB5 负责 (75, 90]"]
    Before -->|其余范围不变| DB1["DB1 负责 (90, 99] + 0"]
```

增加位于 90 的 DB5 时，只有 Hash 到 75–90 范围的数据需要移动，其他 Event 的位置保持不变。

---

## 9.1 和 `% N` 的本质区别

Modulo Hashing：节点数量 N 是公式的一部分

节点数量变化：整个公式变化

Consistent Hashing：

```text
Hash Ring 的范围固定
Key 的位置固定
```

增加节点只是：在环上增加一个位置，因此只有相邻区间的所有权改变。

---

## 大白话

Modulo Hashing：新开一家学校，全市所有孩子重新摇号分学校。

Consistent Hashing：新开一家学校，只把它附近的一部分学生转过去。

---

# 10. 删除节点时发生什么？

假设：DB2 at 25发生故障。

DB2 原来负责 `(0, 25]`。它被移除后，这些 Key 沿顺时针寻找下一台节点：

![架构示意图](images/09-consistent-hashing-figure-11-1.png)

```mermaid
flowchart LR
    Range["原 DB2 的范围 (0, 25]"] -->|顺时针下一节点| DB3["DB3 @ 50"]
```

删除 DB2 时，只有原本属于 DB2 的 Event 需要重新映射给下一个顺时针节点，其他数据保持原位。

---

# 11. 基础 Hash Ring 的新问题：一个邻居可能被压垮

刚才 DB2 挂了以后，它的全部数据都交给：DB3

假设原来每台数据库承担 25% 数据：

```text
DB1 = 25%
DB2 = 25%
DB3 = 25%
DB4 = 25%
```

DB2 挂掉以后：

```text
DB1 = 25%
DB3 = 50%
DB4 = 25%
```

DB3 突然承担双倍数据和流量。

所以虽然 Consistent Hashing 避免了全局搬迁，但如果每台物理机器在环上只出现一次，仍然可能造成Load Imbalance

---

# 12. Virtual Nodes 是什么？

Virtual Node，简称：VNode

核心思想是：不要让一台物理数据库在环上只出现一次，而是让它拥有很多个虚拟位置。

![架构示意图](images/09-consistent-hashing-figure-13-1.png)

例如物理数据库 DB1 可以对应：

```text
DB1-vn1
DB1-vn2
DB1-vn3
DB1-vn4
```

对这些名字分别做 Hash：

```text
hash("DB1-vn1") -> 20
hash("DB1-vn2") -> 35
hash("DB1-vn3") -> 65
hash("DB1-vn4") -> 92
```

这些 Virtual Nodes 实际都指向：Physical DB1

---

# 13. 使用 Virtual Nodes 后的 Hash Ring

假设每台数据库有多个 Virtual Nodes：

```text
DB1-v1
DB2-v1
DB3-v1
DB4-v1
DB1-v2
DB3-v2
DB2-v2
DB4-v2
...
```

它们会交错分布在整个环上：

```text
DB1-v1 -> DB3-v2 -> DB2-v1 -> DB4-v3
-> DB1-v2 -> DB2-v4 -> DB3-v1 ...
```

每台物理机器不再负责一个连续的大区间。

而是负责：

```text
很多分散的小区间
```

---

## 大白话

没有 Virtual Nodes：四个人分一张大饼，每个人拿连续的一大块。如果一个人走了，他的整块饼只能交给旁边一个人。

有 Virtual Nodes：先把饼切成 100 小块，再把小块交错分给四个人。如果一个人走了，他的很多小块会分别交给不同的人。

---

# 14. Virtual Nodes 如何改善节点故障？

假设 DB2 有三个 Virtual Nodes：

```text
DB2-vn1
DB2-vn2
DB2-vn3
```

DB2 故障以后，各个范围分别交给顺时针遇到的下一个 Virtual Node：

```mermaid
flowchart LR
    V1["DB2-vn1 的范围"] --> DB1["DB1 的下一个 VNode"]
    V2["DB2-vn2 的范围"] --> DB3["DB3 的下一个 VNode"]
    V3["DB2-vn3 的范围"] --> DB4["DB4 的下一个 VNode"]
```

所以 DB2 原来的负载会分散到多台剩余数据库，而不是全部压给一个邻居。

Virtual Nodes 将同一物理数据库映射到环上的多个位置，使故障节点的数据能够被多个剩余节点分担；VNode 越多，通常分布越均匀。

---

# 15. Virtual Nodes 如何改善新增节点？

没有 Virtual Nodes 时：新增 DB5

DB5 只会从顺时针的一个邻居那里接管一个连续区间。

这可能只减轻一台机器的压力。

有 Virtual Nodes 后，DB5 会拥有多个位置：

```text
DB5-v1
DB5-v2
DB5-v3
DB5-v4
```

这些位置散落在整个环上。

因此 DB5 会分别从：

```text
DB1 拿一小段
DB2 拿一小段
DB3 拿一小段
DB4 拿一小段
```

这样扩容后负载更均匀。

---

# 16. Virtual Nodes 解决的是 Structural Imbalance

这句话非常重要： Virtual Nodes 解决的是 Key 分布结构上的不均匀，不是热门 Key 带来的流量不均匀。

假设有 100 万个 Event。Virtual Nodes 可以让这些不同 Event 尽量均匀地分散到机器上：

```text
DB1 -> 约 25 万
DB2 -> 约 25 万
DB3 -> 约 25 万
DB4 -> 约 25 万
```

这叫：Structural Balance

但是：不同 Event 的访问量不一定相同

---

# 17. Hot Spot 是什么？

假设大部分演唱会每天只有：1,000 次查询

但 Taylor Swift 的演唱会有：100,000 次查询

虽然 Key 数量分布均匀，但 Taylor Swift Event 所在的数据库会收到非常高的请求量。

例如：

DB1：25 万个普通 Event

DB2: 24.9999 万个普通 Event + 1 个 Taylor Swift Event

从数据条数上看，两台数据库差不多。

从流量上看，DB2 可能高出很多倍。

这就是：

```text
Hot Key
Hot Spot
Workload Imbalance
```

---

# 18. 为什么 Consistent Hashing 解决不了 Hot Key？

Consistent Hashing 解决的是：大量不同 Key 如何均匀分配

但同一个 Key 通常仍然只映射到同一个位置：Taylor Swift Event-> DB2

用户查询一百万次，它还是：

```text
DB2
DB2
DB2
DB2
```

增加 Virtual Nodes 也不会自动把同一个 Key 的请求拆开。

Consistent Hashing 和 Virtual Nodes 可以均匀分配 Key，但无法单独解决某个热门 Key 带来的流量倾斜。

---

# 19. Hot Spot 解决方案一：Read Replicas

对于读多写少的热门 Event，可以复制到多个节点：

```mermaid
flowchart LR
    Primary["Primary: DB2"] -->|replicate| R1["Replica: DB1"]
    Primary -->|replicate| R2["Replica: DB3"]
    Primary -->|replicate| R3["Replica: DB4"]
    Request["Read requests"] --> Router["Replica-aware routing"]
    Router --> R1
    Router --> Primary
    Router --> R2
    Router --> R3
```

这样读取压力被分散。这是热门读取数据最常见的处理方式。

---

# 20. Hot Spot 解决方案二：Key Salting

给热门 Key 添加后缀：

```text
taylor-swift-0
taylor-swift-1
taylor-swift-2
...
taylor-swift-9
```

这些 Key Hash 到不同节点。

写入或计数时选择一个后缀；读取总数时查询并合并所有子 Key：

```mermaid
flowchart LR
    Write["写入 / 更新"] --> Choose["选择 salt 0–9"]
    Choose --> Shards["分散到 count-0 … count-9"]
    Shards --> Sum["读取时查询并汇总所有子 Key"]
```

---

## 20.1 Salting 的代价

它把一次单 Key 查询变成：Scatter-Gather，读取需要访问多个节点再合并。

所以 Salting 是用：更复杂的读取换更均匀的写入或流量

---

# 21. Hot Spot 解决方案三：Adaptive Rebalancing

系统持续监控：

* QPS
* CPU
* Network
* Latency
* Key popularity

发现某些节点太热后，动态移动：Key或Key Range，到其他节点。这种方法比较灵活，但实现和运维复杂。

---

# 22. 面试中必须说清的区别

```text
Virtual Nodes
-> 防止 Key 数量分布不均
```

```text
Replication
-> 分散热门 Key 的读流量
```

```text
Key Salting
-> 把一个热门逻辑 Key 拆成多个物理 Key
```

最简单的记忆：

> Virtual Nodes 解决“蛋糕切得不均匀”；Replication 和 Salting 解决“某一块蛋糕被大家疯狂抢”。

---

# 23. Consistent Hashing 不会自动搬数据

Consistent Hashing 只是计算：

```text
某个 Key 理论上应该属于哪个节点
```

它不会真的把磁盘上的数据瞬间搬过去。

例如 DB2 挂了，Consistent Hashing 可以告诉我们：

```text
DB2 的 Key 现在应该由 DB3 负责
```

但如果 DB3 根本没有这些数据，也无法立即提供服务。

所以真实系统通常还需要：

```text
Replication
```

---

# 24. Consistent Hashing + Replication

假设一个 Key 的 Primary Node 是：

```text
DB2
```

系统还把它复制到环上的后续节点：

```text
Primary: DB2
Replica 1: DB3
Replica 2: DB4
```

如果 DB2 挂了：

```text
DB3 已经有数据副本
```

系统可以把 DB3 提升为 Primary。

不需要等到把几 TB 数据从别处搬过来才能恢复服务。

---

# 25. 节点故障和数据搬迁不是一回事

真实系统中需要区分：

```mermaid
flowchart TD
    Event["Membership / capacity change"] --> Kind{"Change type"}
    Kind -->|Temporary failure| Replica["Replica takes over; defer bulk migration"]
    Kind -->|Permanent removal| Restore["Re-replicate affected data; restore Replication Factor"]
    Kind -->|Planned scaling| Move["Add node; move a limited set of Keys by ring ownership"]
```

## Temporary Failure

节点暂时掉线：

通常由已有 Replica 接管，不立即大规模搬数据。

因为节点可能几分钟后就恢复。

---

## Permanent Replacement

节点永久损坏或正式移除：

重新复制相关数据并恢复 Replication Factor。

这时才进行后台数据迁移。

---

## Planned Scaling

真实系统通常将 Replication 与 Consistent Hashing 一起使用；临时节点故障时由已有副本接管，而实际数据迁移更多发生在计划扩容或永久替换节点时。

---

# 26. Consistent Hashing 与 Replication 各自负责什么？

| Mechanism          | 负责的问题              |
| ------------------ | ------------------ |
| Consistent Hashing | Key 应该属于哪个节点       |
| Virtual Nodes      | Key Range 如何更均匀地分布 |
| Replication        | 节点挂了以后数据还能不能读取     |
| Consensus          | 哪个副本成为新的 Primary   |
| Rebalancing        | 节点变化后如何迁移或复制数据     |

---

# 27. Consistent Hashing 可以用在哪里？

它不只用于数据库。凡是需要把 Key 稳定地分配到多个节点，都可能使用。

## 27.1 Distributed Database

user_id -> 某个 database shard

## 27.2 Distributed Cache

cache_key -> 某个 cache server， 增加 Cache Server 时，希望不要让全部缓存失效。这是 Consistent Hashing 非常经典的使用场景。

## 27.3 Message Broker

message_key -> 某个 broker 或 partition

## 27.4 CDN

content URL -> 某个 edge server， 让相同内容稳定地落到某个边缘缓存节点。

## 27.5 Load Balancer

user_id 或 session_id -> 某个 application server，实现一定程度的 Sticky Routing。

---

# 28. Redis Cluster 为什么不是经典 Hash Ring？

Redis Cluster 使用：16,384 Hash Slots

先计算：slot = CRC16(key) % 16384

然后把 Slot Range 分配给不同节点：

```text
Node A -> Slot 0–5000
Node B -> Slot 5001–10000
Node C -> Slot 10001–16383
```

增加节点时，不是改变 `% node_count`。

而是把一部分固定 Slot 从旧节点迁移到新节点。

所以它仍然实现了：节点变化时只移动部分 Key

但实现方式不是经典的：Hash Ring + 顺时针找节点

---

# 29. 核心原则比具体实现更重要

现实中的“Consistent Hashing”可能指：

* 经典 Hash Ring
* Virtual Nodes
* Fixed Hash Slots
* Token Ranges
* 其他减少数据迁移的 Hash Partitioning

面试中真正重要的是理解：当集群成员变化时，不要让几乎所有 Key 都重新映射。

现实系统可能采用固定 Slot 或其他变体；关键不是一定画经典圆环，而是节点变化时尽量减少数据迁移。

---

# 30. 普通系统设计面试需要讲多深？

如果使用成熟数据库：

```text
DynamoDB
Cassandra
MongoDB
Redis Cluster
```

通常不需要从头设计 Consistent Hashing。

可以说： The database handles partition placement and rebalancing internally. I would choose a high-cardinality partition key that aligns with our access pattern.

重点放在：

* Partition Key
* Hot Partition
* Query Pattern
* Capacity
* Replication
* Consistency

---

# 31. 什么面试需要深入讲？

如果题目是：

```text
Design a distributed database
Design a distributed cache
Design a distributed message broker
```

就应该能详细解释：

1. 为什么 `% N` 不好。
2. Hash Ring 如何工作。
3. 节点增加和删除时哪些数据移动。
4. 为什么需要 Virtual Nodes。
5. 如何处理 Hot Key。
6. Consistent Hashing 如何与 Replication 配合。

普通系统设计中通常只需说明底层系统负责分片与重平衡；在数据库、缓存或消息代理等基础设施面试中才需要深入解释算法。

---

# 32. 面试完整回答模板

> I would not use simple `hash(key) % N` because changing the number of nodes changes the modulo and remaps most keys, causing a large amount of data movement.
>
> Instead, I would use consistent hashing. Both nodes and keys are placed in a fixed hash space represented as a ring. Each key is assigned to the first node clockwise from its hash position.
>
> When a node is added, it only takes ownership of the range between itself and its previous node, so only a fraction of the data moves. When a node is removed, only the ranges owned by that node are reassigned.
>
> In practice, I would use virtual nodes so each physical server owns many smaller ranges distributed around the ring. This improves balance and spreads the load of a failed node across multiple remaining servers.
>
> Consistent hashing balances keys, not necessarily request traffic. A single popular key can still create a hot spot, so I would use read replicas, caching, or key salting for hot keys.
>
> I would also use replication for fault tolerance. If a node temporarily fails, an existing replica can serve the traffic immediately, while consistent hashing guides rebalancing during permanent membership changes.

**中文解释：** 我不会直接采用 `hash(key) % N`，因为节点数量一变，取模规则就会改变，大多数 Key 可能重新映射，带来大量数据迁移。

我会使用一致性哈希（Consistent Hashing）：把节点和 Key 都放到一个固定的 Hash Space（哈希空间）构成的环上，每个 Key 归顺时针方向遇到的第一个节点。增加节点时，它只接管自己与前一个节点之间的一段范围；删除节点时，也只重新分配原来由它负责的范围，因此通常只需移动部分数据。

实际系统中可以使用 Virtual Nodes，让每台物理服务器负责环上许多较小、分散的范围，以改善负载均衡，并把故障节点的负载分给多个剩余节点。但 Consistent Hashing 平衡的是 Key 的分布，不一定能平衡请求流量：单个热门 Key 仍可能形成 Hot Spot，需要 Read Replica、缓存或 Key Salting 等额外措施。

还需要 Replication（副本复制）来提高故障容忍度。节点只是暂时故障时，可由已有副本立即接管；节点永久变更时，再由 Consistent Hashing 帮助指导 Rebalancing（重新平衡）。

---

# 33. 对比总结

| 问题                | 解决方案                   |
| ----------------- | ---------------------- |
| 多个 Key 如何分配到节点    | Hashing                |
| 节点变化导致大量 Key 搬家   | Consistent Hashing     |
| 物理节点负责的 Range 不均匀 | Virtual Nodes          |
| 某一个 Key 流量特别大     | Replicas、Cache、Salting |
| 节点挂了但数据要继续访问      | Replication            |
| 新增或永久替换节点         | Rebalancing            |
| 查找新 Primary       | Consensus / Failover   |

---

# 34. 最容易考的几个问题

## Q1：为什么不能直接 `hash(key) % N`？

因为：

```text
N 变化
-> 大多数 Key 映射改变
-> 大量数据搬迁
```

---

## Q2：Consistent Hashing 为什么减少搬迁？

因为 Hash Space 固定。

新增节点只会接管：

```text
它与前一个节点之间的 Key Range
```

其他 Key 映射不变。

---

## Q3：为什么需要 Virtual Nodes？

因为物理节点在环上的位置可能不均匀。

VNode 让一台物理机器负责很多分散的小 Range，从而：

* 数据分布更均匀
* 新节点从多台机器接管数据
* 故障节点的压力分散给多台机器

---

## Q4：VNode 能解决 Hot Key 吗？

不能。

VNode 平衡：

```text
Key 数量
```

Hot Key 问题是：

```text
单个 Key 的访问量过大
```

需要 Replication、Cache 或 Salting。

---

## Q5：节点挂了以后是不是马上搬数据？Failover!!!!

通常不是。

临时故障：Replica 接管

永久移除或计划扩容：后台 Rebalance / Re-replicate

---

# 35. 最简单记忆版

```text
Modulo Hashing
=
工号 % 办公室数量
办公室数量一变，全公司搬家
```

```text
Consistent Hashing
=
所有办公室和员工都放到环形公路上
员工顺时针找最近的办公室
新增办公室只影响邻近员工
```

```text
Virtual Nodes
=
一间办公室在城市里设很多小服务点
办公室关闭时，客户分散给多个邻居
```

```text
Hot Key
=
某一位明星客户特别热门
服务点分布均匀也解决不了
需要副本或把流量拆开
```

```text
Replication
=
数据提前在多个地方存副本
节点挂了直接由副本接管
```

---

# 36. 一句话总结

> **Consistent Hashing 负责“节点变化时少搬数据”，Virtual Nodes 负责“搬得更均匀”，Replication 负责“节点挂了还能服务”，而 Hot Key 需要额外的副本、缓存或 Salting。**

最核心的流程：

```mermaid
flowchart TD
    Key["Key"] --> Hash["Hash Key"]
    Hash --> Position["Locate position on Hash Ring"]
    Position --> VNode["Find first clockwise Virtual Node"]
    VNode --> Server["Resolve to Physical Server"]
```

最核心的边界：

```text
Consistent Hashing
≠ Strong Consistency

Consistent Hashing
≠ Replication

Consistent Hashing
≠ Hot Key Solution
```

# Hash 为什么经常是 2ⁿ？

Hash uses a 2ⁿ-sized space because an n-bit binary number naturally has 2ⁿ possible values. This provides a fixed-size, uniformly distributed key space with a very low collision probability. Faster modulo operations on powers of two are only a secondary benefit, not the primary reason.

中文解释：n 个 bit 有 `2ⁿ` 种组合，所以 n-bit Hash 的结果可以落在固定范围 `0` 到 `2ⁿ - 1`。足够大的 Hash Space 有助于降低不同输入撞到同一结果的概率（Hash Collision），而良好的 Hash Function 也会尽量让结果分布均匀。对 2 的幂取模可以用位运算加速，但这只是附带好处，不是 Hash Space 采用 `2ⁿ` 的主要原因。

因为计算机底层就是二进制，n 个 bit 天然就有 2ⁿ 种组合，所以一个 n-bit Hash 的取值范围自然就是：0 ~ 2ⁿ - 1

例如：

MD5：128 bits → 2¹²⁸ 个可能值
SHA-256：256 bits → 2²⁵⁶ 个可能值

主要目的不是为了 mod 更快。

真正的目的有三个：

固定长度输出（Fixed-size output） —— 无论输入多长，Hash 长度固定。
超大的 Hash Space —— 大幅降低 Hash Collision（碰撞）的概率。
均匀分布（Uniform Distribution） —— 更容易均匀地分配到 Hash Table、Hash Ring 或 Shards 上。

mod 是 2 的幂确实可以用位运算优化（例如 x % 8 可以变成 x & 7），但这只是一个额外的优化，并不是 Hash 使用 2ⁿ 的主要原因。

# 面试Code

## 极简版核心逻辑没有vNode
<pre>
import bisect
import hashlib


class HashRing:
    def __init__(self):
        self.ring = []
        self.nodes = {}

    def hash(self, value):
        return int(hashlib.md5(value.encode()).hexdigest(), 16)

    def add_node(self, node):
        position = self.hash(node)
        bisect.insort(self.ring, position)
        self.nodes[position] = node

    def get_node(self, key):
        if not self.ring:
            return None

        position = self.hash(key)

        # 顺时针寻找第一个 node
        index = bisect.bisect_left(self.ring, position)

        # 超过末尾后绕回环的起点
        if index == len(self.ring):
            index = 0

        return self.nodes[self.ring[index]]
</pre>

## 详细版本
下面这个版本适合系统设计面试：代码足够简洁，同时包含 Hash Ring、添加节点、删除节点、Virtual Nodes 和查找节点。
<pre>
from __future__ import annotations

import bisect
import hashlib
from collections import defaultdict


class ConsistentHashRing:
    def __init__(self, virtual_nodes: int = 3):
        """
        virtual_nodes:
            每台物理服务器在 Hash Ring 上放多少个虚拟节点。
            虚拟节点越多，数据分布通常越均匀。
        """
        self.virtual_nodes = virtual_nodes

        # 有序保存所有虚拟节点的 hash 值
        self.ring: list[int] = []

        # virtual node hash -> physical node name
        self.hash_to_node: dict[int, str] = {}

        # physical node -> its virtual node hashes
        # 方便删除物理节点
        self.node_to_hashes: dict[str, list[int]] = defaultdict(list)

    @staticmethod
    def _hash(value: str) -> int:
        """
        把字符串稳定地转换成整数。

        不使用 Python 内置 hash()，
        因为 Python 的 hash 结果可能在不同进程间变化。
        """
        digest = hashlib.md5(value.encode("utf-8")).hexdigest()
        return int(digest, 16)

    def add_node(self, node: str) -> None:
        """把一个物理节点及其虚拟节点加入 Hash Ring。"""
        if node in self.node_to_hashes:
            return

        for index in range(self.virtual_nodes):
            virtual_node = f"{node}#{index}"
            position = self._hash(virtual_node)

            # 保持 ring 有序，方便之后二分查找
            bisect.insort(self.ring, position)

            self.hash_to_node[position] = node
            self.node_to_hashes[node].append(position)

    def remove_node(self, node: str) -> None:
        """删除一个物理节点及其所有虚拟节点。"""
        positions = self.node_to_hashes.pop(node, [])

        for position in positions:
            index = bisect.bisect_left(self.ring, position)

            if index < len(self.ring) and self.ring[index] == position:
                self.ring.pop(index)

            self.hash_to_node.pop(position, None)

    def get_node(self, key: str) -> str | None:
        """
        找到一个 key 对应的物理节点。

        规则：
        1. 对 key 做 hash
        2. 在环上顺时针找到第一个虚拟节点
        3. 返回该虚拟节点对应的物理服务器
        """
        if not self.ring:
            return None

        key_position = self._hash(key)

        # 找到第一个 >= key_position 的虚拟节点
        index = bisect.bisect_left(self.ring, key_position)

        # 如果超过环的末尾，就绕回第一个节点
        if index == len(self.ring):
            index = 0

        virtual_node_position = self.ring[index]
        return self.hash_to_node[virtual_node_position]


# Example
ring = ConsistentHashRing(virtual_nodes=10)

ring.add_node("db-1")
ring.add_node("db-2")
ring.add_node("db-3")

for event_id in ["event-123", "event-456", "event-789"]:
    print(event_id, "->", ring.get_node(event_id))

# 增加节点时，只有一部分 key 会重新映射
ring.add_node("db-4")

print("After adding db-4:")
for event_id in ["event-123", "event-456", "event-789"]:
    print(event_id, "->", ring.get_node(event_id))
</pre>

# 代码详解：`hashlib.md5(value.encode("utf-8")).hexdigest()`

```python
digest = hashlib.md5(value.encode("utf-8")).hexdigest()
```

这一行代码的作用是：

> **把一个字符串稳定地转换成一个固定长度（128-bit）的 Hash 值，并以十六进制字符串表示。**

整个过程可以拆成三步：

```mermaid
flowchart LR
    String --> Bytes["UTF-8 Bytes"]
    Bytes --> Hash["MD5 Hash (128 bits)"]
    Hash --> Hex["Hex String (32 characters)"]
    Hex --> Integer["Integer (optional)"]
```

---

# Step 1：`value.encode("utf-8")`

```python
value.encode("utf-8")
```

作用：

> 把 Python 字符串转换成 **UTF-8 字节（bytes）**。

例如：

```python
value = "event-123"

print(value)
```

输出：

```text
event-123
```

编码后：

```python
print(value.encode("utf-8"))
```

输出：

```python
b'event-123'
```

为什么需要这一步？

因为 Hash Function（例如 MD5、SHA-256）处理的是：

```text
Binary Data（Bytes）
```

而不是 Python 的字符串对象。

---

# Step 2：`hashlib.md5(...)`

```python
hashlib.md5(value.encode("utf-8"))
```

作用：

> 使用 MD5 算法计算 Hash。

MD5 有两个特点：

- 输入长度不限
- 输出永远固定为 **128 bits（16 Bytes）**

例如：

```python
hashlib.md5(b"hello")
```

得到的是一个：

```text
MD5 Hash Object
```

此时还不是最终可读的 Hash 值。

---

# Step 3：`.hexdigest()`

```python
.hexdigest()
```

作用：

> 把 128-bit 的 Hash 转换成 **十六进制字符串（Hex String）**。

例如：

```python
import hashlib

digest = hashlib.md5("hello".encode()).hexdigest()

print(digest)
```

输出：

```text
5d41402abc4b2a76b9719d911017c592
```

为什么是 32 个字符？

因为：

```text
MD5 输出：
128 bits
```

而：

```text
1 个 Hex 字符
=
4 bits
```

所以：

```text
128 ÷ 4 = 32
```

因此：

```text
MD5 Hex String
永远都是 32 个字符
```

---

# 为什么使用 Hex（十六进制）？

如果直接输出二进制：

```text
010010101101001011001...
```

会非常长，也不方便阅读。

使用十六进制以后：

```text
5d41402abc4b2a76...
```

长度缩短了 4 倍。

因此：

> Hex 是计算机中最常见的二进制表示方式。

---

# 为什么还要转成 Integer？

在 Consistent Hashing 中，我们通常还会继续写：

```python
position = int(
    hashlib.md5(value.encode()).hexdigest(),
    16
)
```

原因是：

Hash Ring 需要比较：

```text
哪个 Hash 更大？

哪个更小？

哪个节点离它最近？
```

所以需要把：

```text
Hex String
```

转换成：

```text
Integer
```

方便：

- 排序
- 二分查找（Binary Search）
- 放到 Hash Ring 上

---

# 数据流总结

转换得到的 Integer 用于：

- Hash Ring
- Binary Search
- Node Lookup

---

# 面试回答（英文）

> We first encode the string into UTF-8 bytes because hash functions operate on binary data rather than Python strings. MD5 then generates a deterministic 128-bit hash. Calling `hexdigest()` converts that binary hash into a human-readable hexadecimal string. In consistent hashing, we usually convert the hex string into an integer so it can be placed on the hash ring and efficiently compared or searched.

**中文解释：** 先把字符串编码成 UTF-8 字节（Bytes），因为 Hash Function 处理的是二进制数据，而不是 Python 字符串对象。MD5 会确定性地生成 128-bit Hash；调用 `hexdigest()` 后，可把它表示成人类较容易阅读的十六进制字符串（Hex String）。在 Consistent Hashing 中，通常还会把这个十六进制字符串转成整数，方便将它放到 Hash Ring 上排序、比较和查找。


---

# 第二部分：Redis Cluster 固定哈希槽

# 面试题：为什么 Redis Cluster（Fixed Hash Slots，固定哈希槽）在 Rebalancing（重新分片）时，比 Consistent Hashing（一致性哈希）需要更多 Coordination（协调）？

## 30 秒回答

Redis Cluster 把 Key Space（键空间）分成固定数量的 Hash Slots（哈希槽）。整个集群需要知道每个 Slot 当前归哪台 Node（节点）负责。扩容、缩容或节点故障时，集群既要搬迁数据，也要更新 Slot Ownership（槽所有权）并让相关节点和 Client（客户端）拿到新的路由信息，所以需要更多协调。

Consistent Hashing 则通过 Hash Ring（一致性哈希环）计算 Key 应该落在哪个节点，不需要维护一张逐个列出 Slot 归属的全局表。增删节点时，通常只影响环上的一部分 Key，因此需要同步的映射信息较少。

简单记：Redis Cluster 是“固定槽位，再记录每个槽由谁负责”；Consistent Hashing 是“根据哈希环计算节点”。

---

## Redis Cluster：Fixed Hash Slots（固定哈希槽）

Redis Cluster 把整个 Key Space 固定分成：

```text
16384 个 Hash Slots
```

每个 Key 会通过 CRC16 算法得到一个槽编号：

```python
slot = CRC16(key) % 16384
```

例如：

```mermaid
flowchart LR
    Key["user:123"] --> CRC["CRC16(key)"]
    CRC --> Slot["Slot 1000"]
    Slot --> Owner["查 Slot Mapping"]
    Owner --> Node["Node A"]
```

Cluster（集群）需要维护 Slot 到 Node 的映射，例如：

```text
Slot 0-5000       -> Node A
Slot 5001-9000    -> Node B
Slot 9001-16383   -> Node C
```

这些范围只是示意，实际槽位分配不一定连续或均匀。

---

## Rebalancing（重新平衡）时会发生什么？

假设加入新节点 `Node D`。加入前的示意分配是：

```text
A : 0-5000
B : 5001-9000
C : 9001-16383
```

扩容后，槽位可能重新分配为：

```text
A : 0-4000
B : 4001-8000
C : 8001-12000
D : 12001-16383
```

槽位重新分配时，需要协调所有权、数据和路由状态：

```mermaid
flowchart TD
    Change["Rebalancing"] --> Ownership["更新 Slot Ownership"]
    Ownership --> Migration["迁移槽中的 Keys 和 Values"]
    Migration --> Routing["向 Cluster 节点和 Clients 发布新的 Slot Mapping"]
```

示意范围只是为了说明过程，不代表 Redis Cluster 一定按这种方式分配槽。

---

## 为什么 Redis Cluster 需要更多 Coordination？

### 1. 必须维护全局 Slot Mapping（槽位映射）

集群需要对下面这个问题有一致的答案：

```text
Slot 5000 现在属于哪台机器？
```

也就是说，`Slot → Node` 的映射是需要维护和同步的元数据（Metadata）。槽位所有权发生变化后，相关节点必须逐步获知新状态。

### 2. 槽位迁移需要协调状态变化

迁移期间还要正确处理对这些 Key 的读写请求，避免请求按旧路由访问或数据状态不一致。因此，不只是移动数据，也要协调路由和迁移状态。

### 3. Client（客户端）也要更新路由

Client 通常会缓存 `Slot → Node` 的路由表（Slot Cache）。如果 Client 仍然把请求发到旧节点，Redis 可能返回：

```text
MOVED
```

表示这个槽已经由别的节点负责，Client 应更新路由后重试。

迁移过程中也可能返回：

```text
ASK
```

表示这次请求需要临时转到目标节点处理；它和永久更新槽位路由的 `MOVED` 含义不同。Client 必须按响应处理请求，并在需要时刷新自己的 Slot Cache。

```mermaid
flowchart TD
    Request["Client request during / after migration"] --> Response{"Redis response"}
    Response -->|ASK: temporary redirect| Target["Send this request to target node"]
    Response -->|MOVED: ownership changed| Refresh["Refresh Slot Cache and retry"]
```

因此，协调不只发生在 Redis Server（服务器）之间，也涉及 Client 与 Server。

---

## 为什么 Consistent Hashing 通常需要较少协调？

Consistent Hashing 不用逐个维护固定槽位的全局表，而是维护一组节点在 Hash Ring（哈希环）上的位置。给定 Key 后，Client 或路由层可以：

```mermaid
flowchart TD
    Key["Key"] --> Hash["计算 hash(key)"]
    Hash --> Ring["在 Hash Ring 上定位"]
    Ring --> Node["选择顺时针方向的第一个节点"]
```

如果环上的节点位置按顺序保存，路由层可以用 Binary Search（二分查找）快速定位顺时针方向的第一个节点。

例如，原来有 `DB1`、`DB2`、`DB3`，加入 `DB4` 后，环上的节点集合发生变化。通常只需要重新映射受影响区间中的一部分 Key，而不是同步一张包含所有固定槽位归属的表。

所以，Consistent Hashing 的路由元数据可以更少，重新平衡时通常也只涉及环上的局部范围。不过，“协调较少”不代表完全不需要协调：各个参与者仍需使用一致的 Hash Ring 和节点视图，数据迁移及客户端路由更新也仍要处理。

---

## 两种方式对比

| Fixed Hash Slots（Redis Cluster） | Consistent Hashing（一致性哈希） |
|---|---|
| 维护 `Slot → Node` 映射 | 维护节点在 Hash Ring 上的位置 |
| 需要同步槽位归属等全局元数据 | 不需要逐个维护固定槽位的全局表 |
| Rebalancing 时要更新 Slot Ownership 并迁移对应数据 | 增删节点通常只影响 Hash Ring 上的一部分 Key |
| Client 通常缓存 Slot Mapping | Client 或路由层可根据 Hash Ring 用 Binary Search（二分查找）计算节点 |
| Client 需要处理 `MOVED`、`ASK` 等重定向 | 通常根据 Ring 重新计算路由；具体行为取决于客户端实现 |
| 槽位与迁移状态需要协调 | 一般需要同步的映射元数据较少，但仍需一致的 Ring 视图和数据迁移 |

---

## 面试回答示例

> Redis Cluster uses fixed hash slots, so the cluster must maintain an explicit mapping from each slot to its owner. During rebalancing, it has to coordinate slot ownership changes, migrate the corresponding keys, and update clients' routing information. In contrast, consistent hashing derives key placement from a hash ring. Adding or removing a node usually affects only part of the ring, so it requires less global mapping metadata to synchronize. It still needs a consistent view of the ring and coordination for data migration.

中文理解：

> Redis Cluster 使用固定的哈希槽，因此集群需要明确记录每个槽由哪个节点负责。重新平衡时，要协调槽位所有权变化、迁移对应的 Key，并更新客户端路由。Consistent Hashing 根据哈希环计算 Key 的位置；增删节点通常只影响环上的一部分 Key，因此需要同步的全局映射元数据较少。不过，它仍需要各方看到一致的哈希环，也仍需协调数据迁移。

---

## 一句话总结

> **Fixed Hash Slots 需要更多协调，是因为 Rebalancing 时必须维护并同步全局的 `Slot → Node` 映射，还要迁移数据、更新客户端路由。Consistent Hashing 根据 Hash Ring 计算 Key 的归属，增删节点通常只影响一部分 Key，所以需要同步的全局映射元数据较少。**

# 工程拓展：把哈希环真正算一遍

## ⭐ 为什么取模扩容搬 75%，而理想哈希环只搬 25%？

假设哈希值均匀落在 0–11。三台机器扩到四台：

| hash | %3 | %4 | 搬家？ |
|---:|---:|---:|---|
| 0 | 0 | 0 | 否 |
| 1 | 1 | 1 | 否 |
| 2 | 2 | 2 | 否 |
| 3 | 0 | 3 | 是 |
| 4 | 1 | 0 | 是 |
| 5 | 2 | 1 | 是 |
| 6 | 0 | 2 | 是 |
| 7 | 1 | 3 | 是 |
| 8 | 2 | 0 | 是 |
| 9 | 0 | 1 | 是 |
| 10 | 1 | 2 | 是 |
| 11 | 2 | 3 | 是 |

9/12 改变归属。对于均匀哈希，N 到 N+1 的直接取模约有 N/(N+1) 改变；理想均匀哈希环新增节点平均接管约 1/(N+1)。注意实际环区间大小不一定均匀，数据字节数和访问量也不一定均匀。

## ⭐ 二分查找到底在找什么？

把环展开为排序数组 `[0,25,50,75]`。key=30 时，找第一个大于等于 30 的位置，即 50；key=90 时找不到，绕回 0。Python 的 `bisect_left` 就是做这件事。若有 M 个虚拟节点，查找复杂度 O(log M)。生产环境还要处理空环、哈希碰撞、节点版本、并发更新和稳定哈希算法。

```python
from bisect import bisect_left
positions = [0, 25, 50, 75]
owners = ['A', 'B', 'C', 'D']
def route(h):
    if not positions:
        raise RuntimeError('empty ring')
    return owners[bisect_left(positions, h) % len(positions)]
```

## ⭐ Fixed Slots 与 Hash Ring：谁来决定搬哪一段？

固定槽像 16384 个编号储物柜，每个柜子的归属由管理表决定；哈希环像沿街的快递站，由位置决定归属。Redis 加入节点并不会自动因为节点数量变化而改变 key 的 slot。管理员或自动化工具选择迁移哪些槽，迁移过程中 ASK 是临时转向，客户端向目标发送 ASKING 再发送命令；MOVED 表示应更新路由。

固定槽并非必然比所有哈希环实现需要更多协调：环也要同步成员、所有权、迁移进度和故障状态。固定槽的优势是可以精确挑选搬迁单元；环的优势是可根据节点位置计算归属。两者都不能凭空恢复丢失的数据。

## ⭐ 真实系统：节点挂了先找副本，不是先搬家

假设 A 存主数据，B、C 存副本。A 短暂故障时，按系统的复制和故障转移协议由存活副本接管；永久故障才需要重建副本。若没有副本或备份，重新计算哈希只能告诉你新的目标位置，不能恢复原数据。多个 vnode 属于同一物理机器，不能算成多个独立副本。

## 自测

1. 为什么 Python 内置字符串 hash 不适合跨进程持久路由？（进程间可能随机化。）
2. 为什么 vnode 无法解决单个热门 key？（同一个 key 仍映射到一个主归属。）
3. 为什么不能在新节点加入后立即切换全部请求？（数据尚未复制完成。）
4. Redis ASK 与 MOVED 的区别？（临时重定向与路由所有权更新。）
5. 一致性哈希的 consistency 是不是 CAP 的 C？（不是，前者强调映射稳定性。）
