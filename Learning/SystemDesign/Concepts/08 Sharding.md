# System Design：Sharding 与 Consistent Hashing 大白话笔记

---

# 1. 为什么需要 Sharding？

假设我们的应用越来越火：

```text
用户越来越多
订单越来越多
数据库越来越大
请求越来越多
```

刚开始可以升级数据库机器：

```text
更多 CPU
更多内存
更大的磁盘
```

这叫：

```text
Vertical Scaling
纵向扩容
```

大白话：

> 原来是一台普通电脑，现在换一台更贵、更强的电脑。

但单台机器总有极限。

例如可能遇到：

```text
磁盘快满了
写入速度达到极限
CPU 一直 100%
查询越来越慢
连接数不够
```

这时候就需要：

```text
Horizontal Scaling
横向扩容
```

也就是：

> 不再只依赖一台超级机器，而是让多台机器一起工作。

Sharding 就是数据库的横向扩容方法。

---

# 2. Partitioning 和 Sharding 有什么区别？

```mermaid
flowchart LR
    Original[(单个已接近容量上限的数据库)] --> S1["Shard 1：一部分数据"]
    Original --> S2["Shard 2：一部分数据"]
    Original --> S3["Shard 3：一部分数据"]
```


这两个词经常混用，但严格来说不完全一样。

---

## 2.1 Partitioning

Partitioning 是：

> 在同一台数据库机器内部，把一张大表拆成多个小块。

例如有一张订单表：

```text
Orders Table
500 million rows
```

可以按照年份拆分：

```text
Orders_2024
Orders_2025
Orders_2026
```

但它们仍然在：

```text
同一台数据库机器
```

结构：

```text
Database Server 1
    |
    +-- Orders_2024
    +-- Orders_2025
    +-- Orders_2026
```

这样查询 2026 年的数据时，只需要扫描：

```text
Orders_2026
```

而不是扫描所有年份。

---

## 2.2 Sharding

Sharding 是：

> 把数据拆到多台独立数据库机器上。

结构：

```text
Shard 1 Database
    -> 一部分用户

Shard 2 Database
    -> 一部分用户

Shard 3 Database
    -> 一部分用户
```

每台机器都有自己的：

```text
CPU
Memory
Disk
Database connections
```

这样加入更多机器，就能增加：

* 总存储容量
* 总写入能力
* 总读取能力

---

## 2.3 大白话区别

Partitioning 像：

> 一个大衣柜里，用隔板分成几个格子。

Sharding 像：

> 一个衣柜装不下了，于是买了三个衣柜，分别放在不同房间。

---

# 3. Sharding 需要决定两件事

做 Sharding 时，需要回答两个问题：

```text
1. 按什么字段拆？

2. 如何决定一条数据去哪台机器？
```

对应：

```text
Shard Key
+
Distribution Strategy
```

---

# 4. 什么是 Shard Key？

Shard Key 是：

> 用来决定数据如何分组的字段。

例如用户系统可以选择：

```text
user_id
```

订单系统可以选择：

```text
order_id
```

广告系统可以选择：

```text
advertiser_id
或者
ad_id
```

---

## 4.1 示例

假设按 `user_id` Sharding：

```text
User 100 -> Shard 1
User 200 -> Shard 2
User 300 -> Shard 3
```

以后查询 User 100 的信息时，系统知道应该去：

```text
Shard 1
```

---

# 5. 好的 Shard Key 有什么特点？

一个好的 Shard Key 通常需要满足三个条件。

---

## 5.1 High Cardinality

也就是：

```text
有很多不同的值
```

例如：

```text
user_id
```

可能有几百万个不同值，适合分散到很多 Shard。

不好的例子：

```text
is_premium = true / false
```

总共只有两个值。

最多只能自然地拆成两组：

```text
Premium users
Free users
```

而且免费用户可能远多于付费用户，分布非常不均匀。

---

## 5.2 Even Distribution

数据和流量最好能够分布均匀。

不好的例子：

```text
country
```

假设：

```text
90% users are in the US
```

那么美国所在的 Shard 会特别忙，其他 Shard 很空。

好的 Shard Key 应该尽量让：

```text
Shard 1: 25%
Shard 2: 25%
Shard 3: 25%
Shard 4: 25%
```

而不是：

```text
Shard 1: 90%
Shard 2: 4%
Shard 3: 3%
Shard 4: 3%
```

---

## 5.3 Align with Query Patterns

这是最重要的一点：

> 最常见的查询，最好只需要访问一个 Shard。

例如按 `user_id` Sharding 时，个人资料、订单和设置可以用同一个 `user_id` 定位；全局 Top 10 则可能需要查所有 Shard：

```mermaid
flowchart TD
    Q[查询] --> T{范围}
    T -->|指定 user_id| S[路由到单个 Shard]
    T -->|全局 Top 10| F[并行查询各 Shard] --> M[合并本地结果]
```

第一种是 **single-shard query（单分片查询）**；第二种是 **Scatter-Gather Query（分散收集查询）**，会带来更多网络请求和更高延迟。常见解决方法是 Cache、Background Pre-computation、Denormalization 或单独的 Analytics System；如果查询很少，也可以接受它比较慢。

因此，好的 **Shard Key（分片键）**应有较高基数（High Cardinality）、分布尽量均匀，并让常见查询能定位到单个 Shard。

---

# 6. 三种常见 Sharding Strategy

---

# 6.1 Range-Based Sharding

Range Sharding 是按照连续范围分配。

例如：

```text
Shard 1 -> User ID 1–1,000,000
Shard 2 -> User ID 1,000,001–2,000,000
Shard 3 -> User ID 2,000,001–3,000,000
```

---

## 优点

非常直观。

系统看到：

```text
User ID = 1,500,000
```

马上知道应该去：

```text
Shard 2
```

而且适合 Range Query：

```text
查 User ID 500,000–600,000
```

只需要访问一个 Shard。

---

## 缺点

很容易产生 Hot Shard。

例如按照创建时间拆订单：

```text
Shard 1 -> 2024
Shard 2 -> 2025
Shard 3 -> 2026
```

现在所有新订单都写入：

```text
2026 Shard
```

因此：

```text
2024 Shard 很闲
2025 Shard 很闲
2026 Shard 爆满
```

大白话：

> 虽然开了三个收银台，但所有新顾客都只能去第三个收银台。

---

# 6.2 Hash-Based Sharding

Hash Sharding 是最常见的默认方式。

基本公式：

```text
shard = hash(shard_key) % number_of_shards
```

例如有四个 Shard：

```text
shard = hash(user_id) % 4
```

可能得到：

```text
User 42  -> Shard 2
User 99  -> Shard 3
User 123 -> Shard 1
```

Hash Function 会把看起来有顺序的 User ID 打乱。

例如原始 User ID：

```text
1
2
3
4
5
6
```

经过 Hash 后可能变成：

```text
728391
102934
991203
441920
...
```

然后再 `% 4`，就比较均匀地分散到四个 Shard。

---

## 大白话

Hash 就像一个“打乱器”。

它不会让：

```text
User 1–1000 全去 Shard 1
```

而是把不同用户随机但稳定地分散到不同 Shard。

这里的“随机但稳定”很重要：

```text
同一个 user_id
每次 Hash 结果都一样
```

因此系统永远知道它在哪个 Shard。

---

## Hash Sharding 的问题

假设原来有四个 Shard：

```text
hash(user_id) % 4
```

后来系统需要加一台机器，变成五个 Shard：

```text
hash(user_id) % 5
```

虽然只加了一台机器，但很多数据的计算结果都会改变。

例如：hash(User A) = 17

原来：17 % 4 = 1 -> Shard 1

现在：17 % 5 = 2 -> Shard 2

再例如：hash(User B) = 26

原来：26 % 4 = 2

现在：26 % 5 = 1

大量用户都需要换 Shard。

普通 Hash Sharding 分布均匀，但从 4 个 Shard 增加到 5 个时，取模规则变化，几乎所有记录都可能重新映射。

---

# 7. 为什么普通 `% N` 加机器时问题这么严重？

假设我们有 100 million 用户。

原来的规则：

```text
hash(user_id) % 4
```

现在增加一个 Shard：

```text
hash(user_id) % 5
```

因为除数从 4 变成 5，绝大部分用户算出的余数都会改变。

结果可能是：

```text
70%–80% 甚至更多数据需要搬家
```

这意味着：

```text
从旧 Shard 读取数据
通过网络传输
写入新 Shard
更新路由
校验数据
删除旧副本
```

不仅耗时，而且搬迁期间系统还要继续处理线上请求。

可能造成：

* 网络流量暴增
* 数据库 CPU 飙升
* 查询延迟上升
* 数据暂时不一致
* 搬迁失败
* 服务中断风险

---

## 大白话

假设公司原来有四个办公室。

规定员工办公室的方法是：

```text
工号 % 4
```

后来只是新增第五个办公室，却发现几乎所有员工都需要重新搬办公室。

这明显不合理。

我们希望：

> 新增办公室时，只让少部分员工搬过去，而不是全公司大搬家。

这就是 Consistent Hashing 要解决的问题。

---

# 8. Consistent Hashing 是什么？

Consistent Hashing 的核心目标是：

> 增加或删除一台机器时，只移动一小部分数据。

它不再直接使用：

```text
hash(key) % N
```

因为 `N` 一变，所有计算都可能变化。

它改用一个：

```text
Hash Ring
哈希环
```

---

# 9. 第一步：把 Hash Space 画成一个圆环

假设 Hash Function 的结果范围是：

```text
0 到 359
```

我们把它画成一个圆：

```text
                  0
                  |
          300 ----+---- 60
         /               \
      240                 120
         \               /
          180 -----------
```

真正的 Hash Space 可能是：

```text
0 到 2^32 - 1
```

这里只用 0–359 方便理解。

圆环的重点是：

```text
最大值后面又回到 0
```

类似钟表：

```text
11 点后面是 12 点
12 点后面又回到 1 点
```

---

# 10. 第二步：把服务器放到环上

假设有三台数据库服务器：

```text
Shard A
Shard B
Shard C
```

分别对服务器名字做 Hash：

```text
hash("Shard A") = 30
hash("Shard B") = 150
hash("Shard C") = 270
```

于是它们被放到环上：

```text
                 0
                 |
       C 270     |     A 30
          \      |      /
           \     |     /
            \    |    /
             \   |   /
              B 150
```

更简单地写：

```text
0 ---- A(30) ---- B(150) ---- C(270) ---- 359
|                                             |
+---------------------------------------------+
```

---

# 11. 第三步：把数据 Key 也放到环上

例如有三个用户：

```text
User 1
User 2
User 3
```

计算 Hash：

```text
hash(User 1) = 20
hash(User 2) = 100
hash(User 3) = 220
```

它们也放到环上：

```text
0
|
User1(20)
|
A(30)
|
User2(100)
|
B(150)
|
User3(220)
|
C(270)
|
359
```

---

# 12. 数据到底属于哪台服务器？

规则是：

> 从 Key 所在的位置开始，沿顺时针方向走，遇到的第一台服务器，就是它所属的服务器。

因此：

```text
User 1 at 20
顺时针第一台服务器是 A at 30
-> User 1 belongs to A
```

```text
User 2 at 100
顺时针第一台服务器是 B at 150
-> User 2 belongs to B
```

```text
User 3 at 220
顺时针第一台服务器是 C at 270
-> User 3 belongs to C
```

如果一个 Key Hash 到 320：

```text
Key at 320
```

顺时针走到 359 后回到 0，再遇到：

```text
A at 30
```

所以它属于 A。

---

## 大白话

你可以把服务器想成环形公路上的几个快递站。

每个包裹也会被放到公路上的某个位置。

包裹沿顺时针方向走，遇到的第一个快递站负责它。

---

# 13. 为什么加一台服务器时只移动少量数据？

现在加入：

```text
Shard D
```

假设：

```text
hash("Shard D") = 200
```

它会被放在 B 和 C 之间：

```text
B(150) ---- D(200) ---- C(270)
```

加入 D 之前：

```text
150 到 270 之间的所有 Key
顺时针第一台服务器是 C
所以都属于 C
```

加入 D 之后：

```text
150 到 200 之间的 Key
现在顺时针第一台服务器变成 D
```

只有这一小段数据需要从 C 搬到 D：

```text
(B, D] 区间的数据
```

其他区间完全不受影响：

```text
A 上的数据不动
B 上的数据不动
C 的大部分数据也不动
```

---

## 具体例子

加入 D 前：

```text
Key 170 -> C
Key 190 -> C
Key 220 -> C
Key 250 -> C
```

加入 D 后：

```text
Key 170 -> D
Key 190 -> D
Key 220 -> C
Key 250 -> C
```

只移动：

```text
170
190
```

而不是所有数据重新计算后大搬家。

---

# 14. 删除服务器时发生什么？

假设 Shard B 挂了。

原来 B 负责：

```text
A 到 B 之间的 Hash Range
```

B 删除后，这一小段 Key 会顺时针交给下一台服务器：

```text
Shard D
```

其他 Shard 的数据不需要移动。

---

## 大白话

环形公路上一个快递站关门了。

原来应该送到这个站的包裹，继续往前走，交给下一个站。

其他区域的包裹路线不变。

---

# 15. Consistent 的含义是什么？

这里的 Consistent 不是指：

```text
Strong Consistency
强一致性
```

它的意思更接近：

> 当服务器集合变化时，大部分 Key 的映射结果仍然保持稳定。

也就是：

```text
服务器增加或删除
只有邻近的一部分 Key 改变归属
```

所以叫：

```text
Consistent Hashing
```

---

# 16. Consistent Hashing 的一个问题：分布可能不均匀

假设只有三台物理服务器，它们恰好 Hash 到：

```text
A = 10
B = 20
C = 300
```

那么：

```text
A 负责 300 -> 10
B 负责 10 -> 20
C 负责 20 -> 300
```

C 负责的范围特别大。

结果：

```text
C 数据特别多
A 和 B 数据很少
```

原因是：

> 物理服务器在环上的位置可能不够均匀。

---

# 17. Virtual Nodes 是什么？

解决方法是：

```text
Virtual Nodes
简称 VNodes
```

不再让每台物理服务器只在环上出现一次。

而是让它出现很多次。

例如：

```text
Physical Server A
-> A1, A2, A3, A4

Physical Server B
-> B1, B2, B3, B4

Physical Server C
-> C1, C2, C3, C4
```

这些 Virtual Nodes 分散在环上：

```text
A1 -> 20
B1 -> 50
C1 -> 80
A2 -> 110
B2 -> 140
C2 -> 170
A3 -> 200
...
```

虽然环上看起来有很多 Node，但它们背后实际只对应三台机器。

---

## 为什么 VNodes 能让分布更均匀？

如果每台机器只负责一个连续的大区间，运气不好时可能严重不均匀。

如果每台机器负责很多分散的小区间：

```text
A 负责很多小段
B 负责很多小段
C 负责很多小段
```

不同小段加起来，整体会更均匀。

---

## 大白话

假设三个人分一块蛋糕。

错误做法：

```text
每个人切一大块
```

切歪了就有人拿特别多。

Virtual Node 做法：

```text
把蛋糕切成 100 小块
每个人拿很多分散的小块
```

这样三个人总量更容易接近。

---

# 18. VNodes 还有什么好处？

---

## 18.1 新机器加入时更容易均匀接管数据

新机器可以获得很多分散的小 Range。

而不是只从某一台机器拿一整块数据。

---

## 18.2 机器性能不同也可以分配不同数量的 VNodes

例如：

```text
Server A: 32 GB RAM
Server B: 64 GB RAM
```

可以让 B 拥有更多 Virtual Nodes。

例如：

```text
A -> 100 VNodes
B -> 200 VNodes
```

让更强的机器承担更多数据。

---

## 18.3 机器故障时，数据分散给多个节点

如果一台物理服务器挂了，它拥有的多个小 Range 可以被分散交给多台机器。

不会让一个邻居突然接管全部数据。

---

# 19. Consistent Hashing 完整过程

假设有一个请求：

```text
Get user 123
```

系统执行：

```mermaid
flowchart LR
    A[Get user 123] --> B[hash(user_id) = 135]
    B --> C[顺时针查找第一个 Virtual Node]
    C --> D[B2 at 140]
    D --> E[路由到 Physical Server B]
```

---

# 20. Consistent Hashing 解决了什么？

它主要解决：

```text
Resharding
Rebalancing
```

也就是：

> 加减服务器时，如何避免几乎全部数据搬家。

普通 Hash Mod：

```text
hash(key) % N
```

当 N 改变时：

```text
大量数据重映射
```

Consistent Hashing：

```text
服务器加减时
只影响环上相邻的一小部分数据
```

原文也将 Consistent Hashing 的核心总结为：当增加或删除 Shard 时，尽量减少需要移动的数据。

---

# 21. Consistent Hashing 没有解决什么？

Consistent Hashing 不是万能的。

---

## 21.1 不能解决 Hot Key

```mermaid
flowchart LR
    Requests["Taylor Swift 的大量请求"] --> Key["同一个热门 User ID"]
    Key -->|Hash 后仍是同一个分片键| ShardA["Shard A：约 1M rps"]
    Other1["其他 Key 的请求"] -->|Hash 路由| ShardB["Shard B：约 1k rps"]
    Other2["其他 Key 的请求"] -->|Hash 路由| ShardC["Shard C：约 1k rps"]
```


假设 Taylor Swift 的 User ID Hash 到 Shard A。

即使整个用户分布很均匀，所有访问 Taylor Swift 的请求还是都会打到：

```text
Shard A
```

因为问题不是数据数量不均匀，而是：

```text
一个 Key 本身特别热门
```

这叫：

```text
Celebrity Problem
Hot Key
```

Hash Function 只能决定这个 Key 去哪台机器，不能把一个 Key 自动拆成很多份。

即使 Hash 分布均匀，热门用户依然可能让所在 Shard 承担远高于其他 Shard 的流量。

解决方案可能包括：

* 给热门 Key 单独 Shard
* 加 Cache
* Read Replica
* 给 Key 加后缀分片
* Directory Mapping
* 对热门数据做特殊处理

---

## 21.2 不能自动解决 Cross-Shard Query

```mermaid
flowchart LR
    App["查询全局 Top 10"] --> S1["Shard 1：取本地 Top 10"]
    App --> S2["Shard 2：取本地 Top 10"]
    App --> S3["Shard 3：取本地 Top 10"]
    S1 --> Merge["合并最多 30 条候选"]
    S2 --> Merge
    S3 --> Merge
    Merge --> Rank["全局排序并返回 Top 10"]
```


例如按 `user_id` Sharding：

```text
Get User 123
```

很简单，只查一个 Shard。

但：

```text
Get global top 10 users
```

可能需要查询所有 Shard：

```text
Shard 1 returns local top 10
Shard 2 returns local top 10
Shard 3 returns local top 10
...
```

然后再合并得到全局 Top 10。

这种查询称为：

```text
Scatter-Gather Query
```

会带来更多网络请求和更高延迟。

常见解决方法：

* Cache
* Background pre-computation
* Denormalization
* 单独的 Analytics System
* 接受罕见查询较慢

对于常见的跨 Shard 查询，应优先考虑缓存、预计算或冗余存储，而不是每次都扫描所有 Shard。

---

## 21.3 不能解决 Cross-Shard Transaction

假设：

```text
User A account -> Shard 1
User B account -> Shard 2
```

现在 User A 转账给 User B：

```text
Shard 1 deduct $100
Shard 2 add $100
```

两个操作不在同一个数据库事务中。

可能出现：

```text
Shard 1 成功扣款
Shard 2 加款失败
```

解决思路：

* 尽量把需要一起事务处理的数据放在同一 Shard
* Saga
* Compensating Transaction
* Eventual Consistency
* 尽量避免 2PC

有重点讲解consistency的问题。


# 22. Consistent Hashing 和 Replication 的关系

Consistent Hashing 决定：

```text
数据主要属于哪台机器
```

Replication 决定：

```text
数据还要复制到哪些机器
```

例如某个 Key 顺时针属于 Node A。

为了容错，可以把副本放到环上的后续节点：

```text
Primary -> A
Replica 1 -> B
Replica 2 -> C
```

这样 A 挂了，B 或 C 仍然有数据。

---

# 23. Consistent Hashing 和 Kafka Partition 有什么区别？

两者都涉及分区，但概念不完全一样。

---

## Kafka

通常先固定：

```text
Partition 0
Partition 1
Partition 2
```

Producer 根据 Key 把消息发送到某个 Partition。

Broker 再负责保存 Partition。

---

## Consistent Hashing

更关注：

```text
Key 或 Partition 如何映射到物理节点
```

增加或删除物理节点时，希望尽量少搬数据。

---

# 24. 在 Ad Click Aggregator 中如何使用？

对于广告点击流：

```text
Partition key = AdId
```

可以让同一个 Ad 的事件进入相同 Partition，方便聚合。

但热门广告可能产生 Hot Partition：

```text
Nike LeBron Ad
-> 8,000 clicks/sec
-> One partition overloaded
```

可以使用：

```text
AdId + random suffix
```

例如：

```text
NikeAd:0
NikeAd:1
NikeAd:2
...
NikeAd:9
```

把一个热门 Key 主动拆成多个子 Key。

注意：

> 这解决的是 Hot Key；Consistent Hashing 本身主要解决加减机器时的数据搬迁问题。

---

# 25. Consistent Hashing 最容易混淆的三个点

---

## 误区一

```text
Consistent Hashing 能保证强一致性
```

错误。

它解决的是：

```text
稳定映射和减少数据搬迁
```

不是数据库读写一致性。

---

## 误区二

```text
Consistent Hashing 能解决所有 Hot Shard
```

错误。

它可以让大量不同 Key 分布更均匀。

但一个超级热门 Key 仍然只会映射到一个位置。

---

## 误区三

```text
服务器直接均匀摆在环上就够了
```

实际通常需要：

```text
Virtual Nodes
```

否则服务器负责的 Hash Range 可能不均匀。

---

# 26. 三种 Sharding Strategy 对比

| Strategy           | 怎么分                 | 优点                | 缺点                     |
| ------------------ | ------------------- | ----------------- | ---------------------- |
| Range Sharding     | 按连续范围               | 简单，Range Query 快  | 容易 Hot Shard           |
| Hash Sharding      | `hash(key) % N`     | 分布通常均匀            | 加减 Shard 时大量搬迁         |
| Consistent Hashing | Key 和节点放到 Hash Ring | 加减节点只移动少量数据       | 实现复杂，需要 VNodes         |
| Directory Sharding | 查映射表                | 灵活，可以手动移动 Hot Key | 多一次查询，Directory 成为关键依赖 |

---

# 27. Directory-Based Sharding

Directory Sharding 不使用公式。

而是维护一个表：

```text
User 100 -> Shard 2
User 200 -> Shard 5
User 300 -> Shard 1
```

每次查询之前先问：

```text
User 100 在哪台机器？
```

---

## 优点

非常灵活。

例如 Taylor Swift 太热门，可以直接修改：

```text
Taylor Swift -> Dedicated Shard
```

---

## 缺点

每次请求多一次 Directory Lookup。

而且 Directory Service 如果挂了：

```text
所有请求都不知道去哪台 Shard
```

所以 Directory 本身必须：

* 高可用
* 多副本
* 有 Cache
* 低延迟

---

# 28. 面试中如何讲 Sharding？

推荐按照以下顺序。

---

## Step 1：先证明为什么需要 Sharding

不要一上来就说：

```text
I will shard the database.
```

意思是“我会把数据库分片”，但面试时先说明单库为什么会成为瓶颈：例如预计的存储量、QPS、写入量，或单机资源的限制。

先说：

```text
单库预计达到多少存储
多少 QPS
多少写入
为什么单机不够
```

例如：

> We expect 50K writes per second, and a single relational database may become the write bottleneck, so I would horizontally shard the data.

---

## Step 2：选择 Shard Key

说明为什么：

```text
High cardinality
Even distribution
Matches query pattern
```

例如：

> Most queries are scoped by user, so I would shard by user_id.

---

## Step 3：选择 Distribution Strategy

例如：

> I would hash the user ID and use consistent hashing with virtual nodes so that adding shards requires moving only a fraction of the data.

---

## Step 4：主动说 Trade-Off

例如：

> Global queries such as trending content will require querying multiple shards, so I would precompute and cache those results.

---

## Step 5：提 Hot Key

例如：

> Consistent hashing distributes different keys evenly, but it does not solve a single hot key. Celebrity accounts may require dedicated shards or additional key salting.

---

# 29. Interview Answer

> Sharding means horizontally partitioning data across multiple database machines. I would first choose a shard key based on the access pattern. For a user-centric system, `user_id` is a good candidate because it has high cardinality and most requests can be routed to a single shard.
>
> A simple implementation is `hash(user_id) % N`, which distributes users evenly. However, when the number of shards changes, the modulo changes and most keys are remapped, causing a large data migration.
>
> To reduce this movement, I would use consistent hashing. Both shards and shard keys are placed on a hash ring. A key belongs to the first shard encountered clockwise. When a new shard is added, it only takes ownership of the neighboring range, so only a fraction of the data moves.
>
> In practice I would use virtual nodes, where each physical shard owns multiple positions on the ring. This improves load balance and allows data from a failed or newly added node to be distributed across multiple machines.
>
> Consistent hashing does not solve hot keys or cross-shard queries. Popular entities may need special sharding or caching, while global queries should be cached or precomputed.

**中文解释：** Sharding（分片）是把数据横向拆到多台数据库机器上。先根据访问方式选择 Shard Key；以用户为中心的系统常可按 `user_id` 分片，因为它有很多不同取值（High Cardinality），而且多数请求可以路由到单个 Shard。

简单做法是 `hash(user_id) % N`，通常能把用户分散开；但 Shard 数量变化时，取模结果会变化，很多 Key 都会重新映射，造成大量数据迁移。为减少搬迁，可以用 Consistent Hashing：把 Shard 和 Key 都放到 Hash Ring 上，Key 顺时针遇到的第一个 Shard 负责它。新增 Shard 时，它只接管邻近的一段，因此通常只迁移一部分数据。

实际系统还可以使用 Virtual Nodes，让每台物理 Shard 在环上占多个位置，以改善负载分布，也让新增或故障节点对应的数据更容易分散到多台机器。要注意，Consistent Hashing 不会自动解决 Hot Key 或 Cross-Shard Query：热门实体可能需要特殊分片或缓存；全局查询则可缓存或预先计算。

---

# 30. 最简单记忆版

```text
Sharding
=
一台数据库不够，把数据拆到多台机器
```

```text
Shard Key
=
按照哪个字段拆
```

```text
Hash Sharding
=
用 Hash 把不同 Key 均匀打散
```

```text
普通 hash % N
=
机器数量一变，大部分数据都要搬家
```

```text
Consistent Hashing
=
把 Key 和机器放到一个环上
Key 顺时针找到第一台机器
增加机器时只搬邻近的一小段数据
```

```text
Virtual Nodes
=
一台物理机器在环上占多个位置
让数据分布更均匀
```

---

# 31. 一句话总结

> **普通 Hash 像增加一个办公室后让全公司重新分座位；Consistent Hashing 像只把新办公室附近的一小部分员工搬过去。**

最重要的区别：

```text
hash(key) % N
-> N 改变，几乎全公司搬家

Consistent Hashing
-> 加一台机器，只有相邻区域的数据搬家
```


---

# 第二部分：跨分片一致性

# System Design：Sharding 之后如何保持 Consistency

---

# 1. 先理解单数据库为什么简单

假设用户下单时要完成两件事：

```text
1. 库存减 1
2. 创建订单
```

如果库存和订单都在同一个数据库里，可以放进一个 Transaction：

```sql
BEGIN;

UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 123;

INSERT INTO orders (...);

COMMIT;
```

数据库能够保证：两件事都成功或者两件事都失败

不会出现：库存减了，但订单没有创建

也不会出现：订单创建了，但库存没有减少

这叫：Atomicity原子性

大白话：两个操作被绑在一起，要做就一起做，不做就一起不做。

---

# 2. Sharding 为什么让事情变复杂？

Sharding 以后，数据分散在不同数据库机器上。

例如：

```text
User Account
-> Shard 1

Transaction Record
-> Shard 2
```

现在一次操作可能需要：

```text
在 Shard 1 扣钱
在 Shard 2 创建交易记录
```

问题是：Shard 1 和 Shard 2 是两个独立数据库

它们各自有自己的：

* Transaction
* Lock
* Log
* Failure state

Shard 1 不知道 Shard 2 是否成功。

Shard 2 也不知道 Shard 1 是否成功。

因此不能再简单地使用一个普通数据库事务。

Sharding 后如果相关数据落在两个独立数据库中，就无法再依靠单库事务协调所有写入。

---

# 3. 一个具体失败例子

假设 User A 向 User B 转账 100 美元。

User A -> Shard 1

User B -> Shard 2


操作流程及失败结果：

```mermaid
sequenceDiagram
    participant A as Shard 1 (User A)
    participant B as Shard 2 (User B)
    A->>A: 扣除 $100
    A->>B: 请求增加 $100
    alt 增加成功
        B->>B: 增加 $100
    else 增加失败
        Note over A,B: User A 少了 $100，User B 没收到 $100
    end
```

钱像“消失”了。反过来也可能发生。这就是：Cross-Shard Consistency Problem

---

# 4. Textbook Solution：Two-Phase Commit

教科书式解决方案是：Two-Phase Commit， 2PC， 两阶段提交

它需要一个：Coordinator协调者

由 Coordinator 负责询问所有数据库：你们准备好一起提交了吗？


## 2PC 第一阶段：Prepare

Coordinator 先给所有 Shard 发请求：

```text
请准备执行这个 Transaction
但先不要正式 Commit
```

Shard 会检查：

* 数据是否存在
* 条件是否满足
* 是否能获得锁
* 是否可以写入

如果可以，就回复：

```text
YES, I am prepared.
```

同时暂时锁定相关资源。

---

## 大白话

像婚礼主持人先问：

```text
新郎，你准备好了吗？
新娘，你准备好了吗？
```

两个人都回答准备好了，但还没有正式宣布结婚。

---

## 2PC 第二阶段：Commit

如果所有 Shard 都回复：Prepared

Coordinator 再发送：Commit

于是：

```text
Shard 1 正式扣款
Shard 2 正式加款
```

如果有任意一个 Shard 回答：No

Coordinator 就通知所有人：Abort， Rollback

---

## 流程图

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant S1 as Shard 1
    participant S2 as Shard 2
    C->>S1: Prepare: deduct $100?
    C->>S2: Prepare: add $100?
    S1-->>C: YES / NO
    S2-->>C: YES / NO
    alt All shards prepared
        C->>S1: Commit
        C->>S2: Commit
    else Any shard says No
        C->>S1: Abort / Rollback
        C->>S2: Abort / Rollback
    end
```

---

## 2PC 为什么能保证一致性？

因为任何一个 Shard 没准备好，大家都不 Commit。

所以理论上可以保证：

```text
所有 Shard 一起提交
或者
所有 Shard 一起回滚
```

这相当于把多个数据库包装成一个大事务。

---

## 2PC 为什么慢？

原来单数据库 Transaction 可能只需要：一次数据库内部协调

2PC 至少需要：

```text
第一轮网络请求：Prepare
第二轮网络请求：Commit
```

而且 Coordinator 必须等：最慢的那个 Shard

假设：

```text
Shard 1: 5 ms
Shard 2: 8 ms
Shard 3: 200 ms
```

整个 Transaction 至少要等 Shard 3。

因此：一个慢 Shard 会拖慢整个分布式事务。

---

## 2PC 为什么脆弱？

最麻烦的是在中间出现故障。

例如，Shard 1 和 Shard 2 都回复 Prepared 后，Coordinator 挂了。

这时两个 Shard 不知道：

```text
到底应该 Commit
还是应该 Rollback
```

它们可能只能继续锁着资源等待。

这叫：

```text
Blocking
```

---

## 大白话

主持人问完新郎新娘：

```text
你们都准备好了吗？
```

两个人都回答准备好了。

但主持人突然昏倒了。

现在大家不知道：

```text
婚礼到底算完成了
还是应该取消
```

所有人只能站着等。

---

## 2PC 的主要问题总结

```text
多两轮网络通信
等待最慢节点
锁持有时间更长
Coordinator 可能成为单点
节点故障后可能卡住
复杂度和运维成本高
```

所以很多生产系统不会轻易使用 2PC。

不是说 2PC 永远不能用，而是：它用强一致性换来了较高的延迟、可用性风险和系统复杂度。

2PC 虽然能够提供一致性，但速度慢、容易因节点或 Coordinator 故障而阻塞，因此很多生产系统会尽量避免。

---

# 9. 最好的解决方案：避免 Cross-Shard Transaction

最好的方法不是想办法让跨 Shard Transaction 变快。

而是：从数据设计上，让经常一起修改的数据落在同一个 Shard。

这叫：Data Locality数据局部性

---

## 例子：按 UserId Sharding

假设按：user_id进行 Sharding。

那么可以把同一个用户的相关数据都放在同一个 Shard：

```text
User profile
Account balance
Transaction history
User settings
User orders
```

例如：

```text
User 123
    |
    v
Shard 5
    |
    +-- Profile
    +-- Balance
    +-- Orders
    +-- Transactions
```

这样修改用户余额并创建用户自己的交易记录时，可以继续使用：

```text
Single-Shard Transaction
```

---

## 大白话

不要把一个家庭的：

```text
存折放在银行 A
账单放在银行 B
订单放在银行 C
```

最好把经常一起使用的东西放进同一个柜子。

这样一次操作只打开一个柜子。

---

# 13. Shard Key 不只是为了均匀分布

选择 Shard Key 时，不能只考虑：数据能不能平均分散

还要考虑：

```text
哪些数据经常一起读取？
哪些数据经常一起修改？
哪些数据需要一个 Transaction？
```

好的 Shard Key 应该尽量保证：Common operation-> Single shard

如果一个系统经常需要跨 Shard Transaction，通常说明：

```text
Shard Key 可能选错了
或者
Shard Boundary 设计得不好
```

---

# 14. 什么时候无法避免跨 Shard 操作？

有些业务天生涉及多个实体。

例如：

```text
User A 给 User B 转账
```

即使按 `user_id` 分片：

```text
User A -> Shard 1
User B -> Shard 2
```

也无法把所有用户放进同一个 Shard。

这时可以使用：

```text
Saga Pattern
```

---

# Saga 是什么？

Saga 的核心思想是：不把整个业务当成一个巨大的数据库事务，而是拆成多个可以独立提交的小事务。

每一步都有一个对应的：Compensating Action 补偿操作

如果后面的步骤失败，就执行补偿操作，撤销前面已经完成的业务效果。


## Saga 转账例子User A 向 User B 转账 100 美元。

不能使用普通 Rollback，因为前一步已经在另一个数据库正式提交。转账步骤和补偿流程如下：

```mermaid
sequenceDiagram
    participant S1 as Shard 1 (User A)
    participant S2 as Shard 2 (User B)
    S1->>S1: Deduct $100 and commit
    S1->>S2: Add $100
    alt Credit succeeds
        S2->>S2: Commit credit
    else Credit fails
        S1->>S1: Compensate: Refund $100
    end
```

---

## 大白话

Saga 不像“一次刷卡全部完成”。

更像旅行订票：

先订机票、酒店，再租车；如果租车失败，可以取消酒店和机票。

这些取消操作就是：Compensating Actions

---

## 补偿不等于数据库 Rollback

这是一个非常重要的区别。

数据库 Rollback 是：Transaction 从来没有正式发生

Saga Compensation 是：前面的操作已经发生， 现在再执行一个相反的业务操作


例如：

```text
原操作：
Deduct $100

补偿操作：
Refund $100
```

系统历史里可能同时保留：

```text
-100 Transfer debit
+100 Transfer refund
```

而不是把原来的记录直接抹掉。

---

## 为什么 Saga 是 Eventual Consistency？

在 Saga 执行过程中，系统可能暂时不一致。

例如：

```text
12:00:00
User A 已扣 $100

12:00:01
User B 还没有加 $100
```

在这一秒钟里，系统不是完全一致的。

但之后：

```text
成功给 User B 加钱
```

或者：

```text
失败后给 User A 退款
```

系统最终会进入一个正确状态。

这叫：Eventual Consistency最终一致性

---

## Saga 的两种实现方式

## 1 Orchestration

使用一个中央 Saga Coordinator，明确告诉每个服务下一步做什么。

```mermaid
sequenceDiagram
    participant C as Saga Coordinator
    participant D as Deduct Service
    participant R as Credit Service
    participant F as Refund Service
    C->>D: Deduct
    C->>R: Credit
    opt Credit fails
        C->>F: Refund
    end
```

优点：

* 流程清晰
* 容易理解
* 容易知道当前进行到哪一步

缺点：

* Coordinator 逻辑可能越来越复杂
* 它成为重要组件

---

## 2 Choreography

不使用中央 Coordinator，而是通过事件驱动。

例如：

```mermaid
sequenceDiagram
    participant A as Account A
    participant B as Account B
    A-->>B: MoneyDeducted
    B->>B: Add money
    B-->>A: MoneyCredited
    opt Credit fails
        B-->>A: CreditFailed
        A->>A: Refund
    end
```

优点：

* 服务松耦合
* 没有一个中央流程控制器

缺点：

* 整体流程更难理解
* Debug 困难
* 事件链可能很复杂

---

## Saga 本身也有挑战

Saga 不是免费解决方案。

需要考虑：

* 每一步必须 Idempotent
* 消息可能重复
* 消息可能延迟
* 消息可能乱序
* Compensation 可能失败
* Saga 可能长时间处于 Pending
* 需要保存 Saga State
* 需要 Retry 和 Dead Letter Queue
* 用户可能看到中间状态

---

## 为什么每一步必须 Idempotent？

假设网络超时，系统不知道：

```text
给 User B 加钱是否成功
```

于是重试。

如果操作不具备 Idempotency：

```text
第一次加 $100
第二次又加 $100
```

User B 会收到 $200。

所以每个操作通常需要：

```text
transaction_id
```

例如：

```text
Transfer ID = tx-123
```

Shard 2 检查：

```text
tx-123 是否已经处理？
```

已经处理就不再重复加钱。

---

## Accept Eventual Consistency

并不是所有数据都值得使用强一致性。

例如社交平台的：

```text
Follower Count
Like Count
View Count
```

假设用户刚多了一个粉丝。

一个页面显示：

```text
1,001 followers
```

另一个缓存节点暂时显示：

```text
1,000 followers
```

几秒以后全部更新成：

```text
1,001
```

通常完全可以接受。

---

## 大白话

银行余额不能随便错。

但社交媒体点赞数短暂差一个，通常没有关系。

所以一致性要求应该根据业务决定。

---

## 哪些业务通常需要强一致性？

通常包括：

* 银行余额
* 支付结果
* 库存扣减
* 唯一用户名注册
* 优惠券只能使用一次
* 票务座位预订
* 权限和安全策略

这些业务如果数据不一致，可能直接造成：

```text
钱的损失
超卖
安全问题
```

---

## 哪些业务通常可以接受最终一致性？

通常包括：

* Like Count
* Follower Count
* View Count
* Trending Ranking
* Analytics Dashboard
* Search Index
* Recommendation Features
* Notification State

这些数据短暂不同步，一般不会造成严重后果。

---

## Strong Consistency 和 Eventual Consistency 对比

| 对比项   | Strong Consistency | Eventual Consistency |
| ----- | ------------------ | -------------------- |
| 读到的数据 | 立即是最新值             | 可能短暂是旧值              |
| 实现复杂度 | 较高                 | 相对较低                 |
| 延迟    | 通常较高               | 通常较低                 |
| 可用性   | 故障时可能下降            | 通常更高                 |
| 典型场景  | 钱、库存、权限            | 点赞、粉丝、分析指标           |
| 分布式实现 | Lock、Consensus、2PC | Event、Retry、Saga     |

---

## 不要把所有不一致都交给 Saga

Saga 适合：

```text
业务流程可以拆成多个独立步骤
每一步都可以设计补偿操作
```

但有些操作很难补偿。

例如：发送了一封包含敏感信息的邮件，邮件发出去后，很难真正“撤销”。

再例如：向外部银行发起付款。可能需要新的退款交易，而不是简单 Rollback。

因此设计 Saga 前要问：

```text
每一步真的有合理的补偿操作吗？
补偿失败怎么办？
用户能否接受中间状态？
```

---

## Maintaining Consistency 的推荐优先级

设计时可以按这个顺序考虑：

```mermaid
flowchart TD
    A[相关数据能否放在同一个 Shard？] -- 是 --> B[使用 Single-Shard Transaction]
    A -- 否 --> C[业务是否需要 Strong Consistency？]
    C -- 否 --> D[接受 Eventual Consistency]
    C -- 是 --> E[跨 Shard 时能否使用 Saga？]
    E -- 是 --> F[使用 Saga]
    E -- 否 --> G[仅特殊场景考虑 2PC]
```

---

## 一个订单系统例子

假设需要：

```text
创建订单
扣减库存
收取付款
```

可以设计成以下 Saga：

```mermaid
sequenceDiagram
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    O->>O: Create order as PENDING
    O->>I: Reserve inventory
    alt Inventory reservation fails
        O->>O: Cancel order
    else Inventory reserved
        O->>P: Charge payment
        alt Payment succeeds
            O->>O: Mark order as CONFIRMED
        else Payment fails
            O->>I: Release inventory
            O->>O: Cancel order
        end
    end
```

这就是 Saga。

状态可能是：

```text
PENDING
INVENTORY_RESERVED
PAYMENT_PROCESSING
CONFIRMED
CANCELLED
REFUND_PENDING
```

系统不假装整个过程瞬间完成，而是明确记录每一步状态。

---

## 为什么状态机很重要？

分布式业务不会总是只有：

```text
Success
Failure
```

还可能有：

```text
Pending
Retrying
Compensating
Cancelled
Manual Review
```

因此 Saga 通常需要明确的状态机：

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> DEBITED
    DEBITED --> CREDITED: credit succeeds
    DEBITED --> REFUNDING: credit fails
    REFUNDING --> REFUNDED
    CREDITED --> [*]
    REFUNDED --> [*]
```

这样系统崩溃重启后，可以根据状态继续处理。

---

## 面试中最成熟的回答方式

不要直接回答：I will use two-phase commit.

更成熟的思路是：First, I would design the shard boundaries so that data participating in the same transaction is colocated on one shard. Cross-shard transactions should be the exception rather than the default.

然后再说：For unavoidable cross-shard workflows, I would use a Saga with idempotent steps, durable events, retries, and compensating actions.

最后说明：For noncritical derived data such as counters, I would accept eventual consistency rather than paying the latency and availability cost of distributed transactions.

---

# Interview Answer

> Sharding makes transaction consistency harder because a normal database transaction cannot span independent shards.
>
> My first choice would be to avoid cross-shard transactions through data locality. For example, if we shard by `user_id`, I would keep the user's balance, profile, and transaction history on the same shard so common operations remain single-shard transactions.
>
> For workflows that must span shards, I would generally avoid two-phase commit because it requires multiple network rounds, holds locks, and can block if the coordinator or a participant fails.
>
> Instead, I would use a Saga. The operation is split into independently committed steps, each with an idempotent compensating action. For a transfer, we deduct from User A, credit User B, and refund User A if the credit fails.
>
> This provides eventual rather than immediate consistency, so I would use it only where the business can tolerate temporary intermediate states. For derived data such as follower counts, eventual consistency is usually acceptable.

**中文解释：** Sharding 会让事务一致性更难处理，因为普通数据库事务不能跨越彼此独立的 Shard。我的首选是通过数据局部性（Data Locality）避免跨 Shard 事务：例如按 `user_id` 分片时，把用户余额、Profile 和交易记录放在同一个 Shard，让常见操作仍可使用单 Shard Transaction。

如果业务流程确实必须跨 Shard，我通常会避免 Two-Phase Commit（2PC，两阶段提交），因为它需要多轮网络通信、会长时间持有锁，而且 Coordinator 或参与节点发生故障时可能阻塞。此时可以用 Saga：把流程拆成各自提交的小步骤，并为每一步设计幂等（Idempotent）的补偿操作。例如先从 User A 扣款，再给 User B 入账；入账失败时执行退款。

Saga 提供的是最终一致性（Eventual Consistency），而不是立即一致。只有在业务可以接受短暂中间状态时才适用。像 Follower Count 这样的派生数据，通常可以接受最终一致性。
---

# 32. 一句话总结

> **Sharding 之后保持一致性的最佳办法，不是到处使用分布式事务，而是尽量让需要一起修改的数据住在同一个 Shard。**

最简单记忆：

```text
Single database
-> 一个 Transaction 就够了

Multiple shards
-> 普通 Transaction 管不了

2PC
-> 强一致，但慢且容易卡住

Best solution
-> 相关数据放在同一个 Shard

Unavoidable cross-shard workflow
-> Saga + Compensation

Noncritical counters
-> Accept eventual consistency
```

---

# 工程拓展：从零设计一个电商数据库

假设一个网店有 1 亿订单，每条平均 2 KB，原始数据约 200 GB（不含索引和副本）。峰值每秒 20,000 次写入。假设压测发现一台数据库在目标延迟下只能处理 5,000 次写入，那么理论至少需要四个写入分片；实际要留故障和热点余量，例如先评估八片。这里的数字是教学假设，不是数据库固定上限。

## ⭐ 分片键决定了你每天要付多少网络成本

假设 Eva 有 100 个订单。按 order_id 哈希，订单可能散在八个仓库。每次打开「我的订单」，服务员要跑八个仓库。按 user_id 哈希，Eva 的订单都在一个仓库，查询只需要一次路由。

```sql
SELECT * FROM orders WHERE user_id = 123 ORDER BY created_at DESC LIMIT 20;
CREATE INDEX orders_user_time ON orders(user_id, created_at DESC);
```

分片负责找到仓库，索引负责在仓库里找到书。两者不能互相替代。若客服只知道 order_id，可以维护 order_id → user_id 的全局查询索引；索引更新需要考虑一致性和失败重试。

## ⭐ 热点：分片数量均匀不代表流量均匀

八个分片各有 1250 万订单，但一个大商户占了 40% 写入。即使新增机器，只要商户仍然是不可拆分的单个 key，热点仍在。对计数业务可以按 `(merchant_id, bucket)` 拆成 16 个桶；每个请求按 event_id 的稳定哈希选择桶，读总数时把 16 个桶相加。库存不能直接照搬：必须先分配各桶库存额度，否则会超卖。

## ⭐ 在线迁移：搬家期间顾客仍然要买东西

想象超市搬家，旧店仍在营业。先复制货架，再把搬家期间的每笔销售记到小本子上，新店追平账本后才正式营业。

```mermaid
flowchart TD
 A[旧分片仍负责写入] --> B[复制一致性快照并记录日志位置]
 B --> C[CDC 重放增量变更]
 C --> D[校验记录与版本]
 D --> E[短暂写入屏障与追平]
 E --> F[切换路由版本及写入所有权]
 F --> G[观察后清理旧数据]
```

CDC 是 Change Data Capture，读取数据库变更日志。不能只复制快照：复制过程中新增订单会丢失。也不能让两个分片随意同时接受写入：旧路由可能产生分叉。使用 epoch（所有权版本）拒绝过期写入，重试需要幂等。切换后的回滚也需要同步新写入，不能直接指回旧库。

## ⭐ 跨片事务：超时不等于失败

转账请求超时可能是对方已经入账但回复丢了。不能立刻退款，否则钱可能多出一份。先用 transfer_id 查询持久化状态，确认结果或执行安全重试。Saga 每一步的业务修改与去重记录必须原子提交；Outbox 将业务变更与待发送事件写入同一事务，后台可靠投递，消费者仍需去重。补偿可能失败，需要重试、告警和人工对账。

2PC 保证原子提交决定，并不单独保证所有读取都是线性一致的；隔离级别、复制协议和读取路径仍然重要。准备完成后协调者故障可能阻塞，持久化决定日志和恢复协议是关键。

## 面试最后一分钟

先说明单库瓶颈和压测假设，再给出 shard key、路由、索引、热点处理、跨片操作和迁移方案。不要因为用户多就立刻分片；读副本、索引、缓存可能已经足够。
