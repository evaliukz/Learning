# Cache & Distributed Cache — 深度学习笔记

学习顺序：基础使用 → 分布式缓存设计 → 工程拓展。前两部分保留已有笔记，第三部分补充工程边界和面试案例。所有数字为教学假设。

# 第一部分：Caching 基础

# Cache（缓存）系统设计笔记

## 一、为什么需要 Cache？

### 大白话理解

假设你家楼下有一家超市。

每次你想喝可乐，都要：

```mermaid
flowchart LR
    Home["家"] -->|开车 30 分钟| Store["超市"]
```

一天去几十次，非常浪费时间。

于是你决定：

```text
家里的冰箱
```

放几瓶可乐。

以后：

```mermaid
flowchart LR
    Want["想喝"] --> Fridge["打开冰箱"] --> Drink["拿出来"]
```

几秒钟就完成。

数据库就是：

```text
超市
```

Redis Cache 就是：

```text
家里的冰箱
```

冰箱放的是**最常用的东西**，不是所有东西。

所以：

> **Cache = 把最常访问的数据提前放到内存里，下次直接拿，不再访问数据库。**

---

## 二、系统里的 Cache

```text
            User
              │
              ▼
         API Server
          /      \
         /        \
 Redis Cache   PostgreSQL
```

例如：

用户访问：

```http
GET /users/123
```

流程：

```mermaid
flowchart TD
    Request["GET /users/123"] --> Redis{"查 Redis"}
    Redis -->|Hit| Return["直接返回（约 1ms）"]
    Redis -->|Miss| DB["查 PostgreSQL（20~50ms）"]
    DB --> Fill["写入 Redis"]
    Fill --> Return
```

后续访问通常命中 Redis 并直接返回，数据库压力因此下降。

---

## 三、Cache Architectures

### 1. Cache-Aside（旁路缓存，也叫 Lazy Loading／懒加载；默认答案）

系统设计面试如果没有特殊要求：

**默认回答 Cache Aside。**

Cache-Aside 的意思是应用（Application）自己先查 Cache（缓存）；没命中时再查 Database（数据库），并把查到的数据写回 Cache。它就像：**冰箱没有可乐，我才去超市买；买回来以后顺便放进冰箱。**

流程：

```mermaid
flowchart TD
    Client --> API --> Cache{"Redis"}
    Cache -->|Hit| Return["Return"]
    Cache -->|Miss| DB["PostgreSQL"]
    DB --> Set["Redis.set()"]
    Set --> Return
```

优点：

* 按需缓存，不浪费内存
* Redis 挂了还能访问数据库
* 实现简单，是互联网最常见方案

---

### 2. Write-Through Caching（写穿缓存）

Write-Through 的意思是：

应用只写 Cache，Cache 再同步写 Database。只有 Cache 和 Database 都写成功，写操作才算完成。



流程：

```mermaid
flowchart TD
    App["Application（应用）"] -->|写入| Cache["Cache（缓存）"]
    Cache -->|同步写入| DB["Database（数据库）"]
    DB -->|两边都成功| Success["Return success（返回成功）"]
```

也就是说：

Application 不直接写 Database

Application 只写 Cache

Cache 负责把数据写到 Database
大白话例子

你买了一瓶牛奶。

Write-Through 就像：

你先把牛奶放进冰箱

冰箱管理员立刻同步更新超市库存系统

冰箱和超市库存都更新成功以后

才告诉你：完成

所以它能让缓存和数据库在写入时一起更新，读到新数据的机会更高；但写请求要等待两边完成，因此通常更慢。它并不代表绝对安全，仍要考虑后面提到的 Dual-Write Problem（双写问题）。

优点：

1. 读数据比较新

因为写入时 Cache 和 Database 都更新了，所以之后读 Cache 通常能读到新数据。

适合：

写完马上读

需要较强一致性

2. 业务代码简单

理论上 Application 只需要写 Cache。

Database 写入逻辑由 Cache 层或 caching framework 处理。

缺点

1. 写入慢

因为写操作要等两件事都完成：

写 Cache

写 Database

所以 latency 更高。

2. 可能污染 Cache

有些数据写完后很少被读。

但 Write-Through 会把所有写入都放进 Cache。

这会浪费缓存空间。

大白话：

你把所有买回来的东西都塞进冰箱。
但有些东西你可能根本不会马上吃。
冰箱空间被不常用的东西占满了。

3. 仍然有 Dual-Write Problem（双写问题）

虽然听起来 Cache 帮你写 Database 很安全，但本质上仍然是两个系统写入：

Cache

Database

可能出现：

Cache 写成功，Database 写失败

或者

Database 写成功，Cache 写失败

这样两个系统就不一致。

需要处理失败和恢复，例如：

retry

error handling

rollback

eventual consistency

distributed transaction

但分布式事务通常很复杂，也很贵。

Redis 是否原生支持 Write-Through？通常不原生支持。

Redis 本身主要是一个 Cache / Data Structure Store。

如果要实现 Write-Through，通常需要：

Application code（应用代码）

Caching framework（缓存框架）

Cache library with datastore plugin（带数据存储插件的缓存库）

也就是说，不是简单地：

redis.set()

Redis 就自动帮你写数据库。

你需要额外代码或框架实现。

什么时候用 Write-Through？

适合：

读必须尽量新

写可以稍微慢一点

写完后很快会被读

例如：

用户 profile

配置数据

权限信息

某些业务状态

### 3. Write-Behind（Write-Back，写后缓存／回写缓存）

定义

Write-Behind，也叫 Write-Back。

意思是：

应用先写 Cache，Cache 立刻返回成功，然后后台异步写 Database。



流程：

```mermaid
flowchart TD
    App["Application（应用）"] -->|写入| Cache["Cache（缓存）"]
    Cache -->|先立即返回| Success["Return success immediately（立刻返回成功）"]
    Cache -.->|之后异步、批量写入| DB["Database（数据库）"]
```

大白话例子

你买了一瓶牛奶。

Write-Behind 就像：

你先把牛奶放进冰箱

马上告诉你：完成

至于超市库存系统

晚上再统一更新

所以它非常快，但有风险。

优点

1. 写入非常快

Application 不需要等 Database。

只要 Cache 写成功，就返回成功。

2. 可以批量写 Database

Cache 可以把很多写操作合并后再写数据库。

例如：

1000 次 counter update

合并成 1 次 database write

这对高写入系统非常有用。

缺点

1. 可能丢数据

如果数据还没写入 Database，Cache 就挂了：

Cache 中的新数据丢失

Database 还没来得及保存

这就是最大风险。

2. Cache 和 Database 会短暂不一致

因为 Database 是之后才更新的。

所以短时间内：

Cache = 新值

Database = 旧值

什么时候用 Write-Behind？

适合：

写入吞吐要求极高

可以接受 eventual consistency

少量数据丢失可以接受

例如：

metrics

logs

analytics pipeline

计数器

点击量

浏览量

不适合：

支付

订单

库存扣减

银行余额

大白话：

点击量丢几条可以接受。

银行转账丢一条绝对不行。

### 4. Read-Through Caching（读穿缓存）

Read-Through 的意思是：

Application 只和 Cache 交互。Cache Miss 时，由 Cache 自己去 Database 读取数据并回填。



流程：

```mermaid
flowchart TD
    App["Application（应用）"] --> Cache{"Cache（缓存）"}
    Cache -->|Hit（命中）| Return["Return（返回）"]
    Cache -->|Miss（未命中）| DB["Database（数据库）"]
    DB -->|回填缓存| Stored["Cache stores value（缓存保存数据）"]
    Stored --> Return
```

大白话例子：

你想喝可乐。

Read-Through 就像：

你只问冰箱管理员：有没有可乐？

如果冰箱有，管理员直接给你。

如果冰箱没有，管理员自己去超市买回来，放进冰箱，再给你。

你不需要知道超市在哪里。


## 四种 Cache Pattern 对比

| Pattern                            | Application 与谁交互？                     | Database 更新/读取方式                                                                           | 优点                                  | 缺点                                      | 适合场景                                  |
| ---------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------ | ----------------------------------- | --------------------------------------- | ------------------------------------- |
| **Cache-Aside（Lazy Loading）⭐ 最常见** | **Application 自己操作 Cache 和 Database** | **Cache Miss 时，Application 查询 Database，再写回 Cache；写数据时通常更新 Database 后删除 Cache（Invalidate）** | 实现简单、Redis 最常见、Cache 按需加载、不污染缓存     | 第一次访问会 Cache Miss；需要应用自己维护缓存逻辑          | **绝大多数互联网系统（默认方案）**                   |
| **Write-Through**                  | **Application 只写 Cache**              | **Cache 同步写 Database，只有两边都成功才返回**                                                          | Cache 和 Database 一致性较好；写完马上读基本都是新数据 | 写入慢；可能污染 Cache；仍有 Dual-Write 问题         | 用户资料、配置、权限等需要较新数据的场景                  |
| **Write-Behind（Write-Back）**       | **Application 只写 Cache**              | **Cache 异步批量写 Database**                                                                   | 写入速度最快；吞吐量高；可批量写数据库                 | Cache 挂掉可能丢数据；只能保证 Eventual Consistency | Metrics、Logs、Analytics、Counter 等高写入场景 |
| **Read-Through**                   | **Application 只读 Cache**              | **Cache Miss 时，Cache 自己查询 Database、写入 Cache，再返回**                                          | Application 代码最简单；缓存逻辑统一            | 实现复杂；需要专门的 Cache Framework；Redis 中较少使用  | CDN、Cache Proxy、专用缓存基础设施              |

---

## 大白话理解

### Cache-Aside（最常见）

> **自己去冰箱找，没有再自己去超市买，买回来顺手放进冰箱。**

---

### Write-Through

> **把东西放进冰箱，冰箱管理员立刻帮你登记超市库存，两边都成功才算完成。**

---

### Write-Behind

> **先放冰箱，马上告诉你完成，晚上再统一登记超市库存。**

---

### Read-Through

> **你只问冰箱管理员。没有的话，他自己去超市买回来，再放进冰箱给你。**


## 四、还有哪些 Cache？

### 1. External Cache（Redis）

```mermaid
flowchart LR
    Client["客户端"] --> App["Application Servers"]
    App -->|查询或回填| Cache[(External Cache：Redis)]
    App -->|Cache Miss 时读取| DB[(Database)]
    Cache -->|命中后返回| App
```



就是：

**公共冰箱。**

所有服务器都能访问。

适合：

* 用户信息
* 热门帖子
* Session
* 配置
* Feature Flags

---

### 2. CDN

![缓存架构示意图](images/06-caching-figure-04-1.png)



大白话：

假设微软总部在西雅图。

印度用户下载图片：

```mermaid
flowchart LR
    India["印度用户"] -->|300ms| Seattle["西雅图"]
```

300ms。

如果：

印度本地放一个图片副本：

```mermaid
flowchart LR
    India["印度用户"] -->|20ms| CDN["印度 CDN"]
```

20ms。

CDN就是：

> **把图片提前放到离用户最近的地方。**

主要缓存：

* 图片
* 视频
* CSS
* JS

---

### 3. Client Cache

就是：

**用户自己家里的冰箱。**

例如：

浏览器：

已经下载过Logo。

第二次打开：

不用联网。

直接：

```mermaid
flowchart LR
    Browser["浏览器"] --> Local["本地硬盘"]
```

手机App：

离线还能看昨天的数据。

---

### 4. In-Process Cache

这是：

**桌子上的水杯。**

桌子：

Redis：

```mermaid
flowchart LR
    Desk["桌子上的水杯"] -->|伸手拿：0.01ms| Local["本机内存"]
    Kitchen["厨房的冰箱"] -->|起身、走过去、拿回来：1ms| Redis["Redis"]
```

虽然Redis已经很快。

但：

本机内存：

更快。

适合：

* Config
* Feature Flag
* Hot Key
* 小型配置

缺点：

每台服务器都有自己的水杯。

彼此不知道对方改了什么。

如果服务反复读取相同的少量数据，可以把它们放进进程内缓存（In-Process Cache）。从本机内存读取通常比访问 Redis 更快，因为不需要经过网络调用（Network Call）。


## 五、Cache Eviction（缓存淘汰）

缓存不是无限大的。

冰箱满了。

必须扔东西。

### LRU（默认）

大白话：

冰箱：

```
牛奶（昨天喝）

可乐（刚喝）

酸奶（刚喝）

鸡蛋（半个月没碰）
```

先扔：

```
鸡蛋
```

因为：

最久没用。

---

### LFU

不是看多久没用。

而是：

看谁最少用。

例如：

```
可乐

100次

牛奶

80次

酸奶

2次
```

删：

```
酸奶
```

---

### TTL

例如：

牛奶。

保质期：

```
7天
```

到了：

自动扔掉。

Redis：

```
user:123

TTL=10min
```

10分钟后自动过期。

TTL通常配合LRU一起使用。

---

## 六、Cache常见问题

### ① Cache Consistency（缓存一致性）

数据库：

```
Eva
```

Redis：

```
Eva
```

用户改名字：

```
EvaL
```

数据库：

更新成功。

Redis：

还是：

```
Eva
```

别人看到旧名字。

解决方案：

更新数据库后：

```
DELETE Redis
```

下次访问：

重新加载。

---

### ② Cache Stampede（缓存雪崩）

```mermaid
flowchart LR
    Clients["很多并发请求"] --> App["Application Server"]
    App -->|缓存同时过期，全部 Miss| DB[(Database)]
    DB --> Overload["重复查询堆积<br/>Database Overload"]
```



大白话：

超市：

每天：

```
上午9点

发免费鸡蛋
```

结果：

9点整：

```
1000人

一起冲进去
```

超市瞬间瘫痪。

缓存也是一样。

例如：

```
热门首页

TTL=60秒
```

一分钟后：

同时失效。

1000个请求：

全部访问数据库。

数据库崩了。

解决方案：

让：

**第一个人去超市买鸡蛋。**

其他999个人：

站门口等。

等第一人回来：

大家一起拿。

这就是：

**Request Coalescing（Single Flight）**。

---

### ③ Hot Key（热点Key）

假设：

Taylor Swift发新歌。

所有人都访问：

```
user:taylorswift
```

Redis：

只有这一台机器负责。

结果：

这一台Redis被打爆。

解决：

* 多复制几个副本
* 本地缓存（In-Process Cache）
* Rate Limiting

---

## 七、什么时候主动提出 Cache？

看到下面情况，就应该想到 Cache：

✅ 数据库CPU很高

✅ 查询很多、更新很少（Read Heavy）

✅ 查询耗时30~50ms，需要<10ms

✅ 同样的数据被反复查询

例如：

```
用户资料

热门帖子

推荐列表

排行榜

首页Feed
```

---

## 八、系统设计回答模板

回答顺序：

```mermaid
flowchart TD
    A["1. 为什么需要 Cache（数据库瓶颈）"] --> B["2. Cache 什么（热点、读多写少）"]
    B --> C["3. Redis + Cache Aside"]
    C --> D["4. LRU + TTL"]
    D --> E["5. Cache Consistency"]
    E --> F["6. Cache Stampede"]
    F --> G["7. Hot Key"]
```

---

# 一句话总结

> **数据库像超市，Redis像家里的冰箱。**
>
> **先打开冰箱，没有再去超市；买回来顺便放进冰箱。**

这就是 **Cache Aside**，也是系统设计面试默认的缓存方案。


# 第二部分：Distributed Cache 设计

# Design a Distributed Cache（设计分布式缓存）

## 1. 为什么需要 Cache（缓存）？

一个最简单的系统通常由三部分组成：

```mermaid
flowchart TD
    Client["Client（客户端）"] --> Service["Service Host（应用服务）"] --> DB["Database（数据库）"]
```

流量不大时，应用服务直接查询数据库就可以。用户数量增加后，数据库收到的查询也会跟着增加：

```text
100 个用户：数据库通常还能轻松处理

100 万用户：数据库压力明显增加

1000 万用户：查询延迟可能升高，数据库甚至可能过载
```

常见做法是在应用服务和数据库之间增加 Cache。

可以把数据库想成超市，把 Cache 想成家里的冰箱：每次想喝可乐都去超市，路远又费时间；如果把常喝的可乐放进冰箱，下次就能很快拿到。Cache 保存的是**临时数据、热点数据和经常访问的数据**，通常放在 RAM（内存）中，因为内存读取速度通常远快于磁盘。

## 2. 什么是 Distributed Cache（分布式缓存）？

单台机器的缓存不够用时，可以把缓存放到多台 Cache Server（缓存服务器）上，组成 Distributed Cache（分布式缓存）。

为什么不只用一台服务器？

```text
1. 内存容量有限，单机装不下所有缓存数据。
2. 流量太大，单机可能处理不过来。
3. 机器宕机后缓存整体不可用，形成 Single Point of Failure（单点故障，SPOF）。
4. 服务器离用户或应用太远时，网络延迟会变高。
```

分布式缓存的主要目标是：**响应更快、承受更多流量、降低单点故障风险，并且可以通过增加机器进行水平扩展（horizontal scaling）**。


教学重绘（非原图）：

```mermaid
flowchart LR
 A[Application] --> C[Cache client]
 C --> S1[Shard A]
 C --> S2[Shard B]
 C --> S3[Shard C]
```


## 3. Distributed Cache 的好处

### 3.1 Reduced Latency（降低延迟）

热点数据可以直接从内存返回，不必每次都访问数据库：

```text
Redis cache hit（命中缓存）：约 1~5ms

Database query（数据库查询）：约 20~50ms 或更高
```

实际速度会受部署位置、网络和工作负载影响；这里的数字是帮助理解的示例。

### 3.2 Database Offloading（减轻数据库负载）

缓存能替数据库处理一部分读取请求。例如有 50M 次请求，其中 95% 能命中缓存，那么大约只有 2.5M 次请求需要访问数据库：

```text
50M requests × 5% cache misses = 2.5M database requests
```

### 3.3 Session Storage（会话存储）

缓存可以临时保存用户 session（会话）信息，例如：

```text
session:abc123 → userId=123
```

### 3.4 Availability（可用性）

缓存中已有的数据在数据库短暂不可用时，仍可能用于处理部分请求。不过缓存不是数据库的永久替代品；缓存没有的数据或已经失效的数据仍可能无法提供。

### 3.5 Scalability（可扩展性）

可以通过增加 Cache Server 扩大缓存容量和处理能力。

## 4. Cache 可以放在哪些层？

### Web Layer（Web 层）

常见技术：

```text
HTTP Cache Header（HTTP 缓存头）
CDN（内容分发网络）
Web Accelerator（Web 加速器）
Key-Value Store（键值存储）
```

常见用途：缓存图片、CSS / JS、静态网页，以及管理 session。

### Application Layer（应用层）

常见技术：

```text
Local Cache（本地缓存）
Redis
Memcached
```

常见用途：缓存应用计算结果、用户 profile（资料）、feature flag（功能开关）和热点数据。

### Database Layer（数据库层）

常见技术：

```text
Database buffer（数据库缓冲区）
Database cache（数据库缓存）
Key-value store（键值存储）
```

常见用途：减少数据库磁盘 I/O（输入 / 输出）并降低查询延迟。

## 5. Distributed Cache 的基本工作流程

一个常见的读取流程如下：

```text
1. Application（应用）请求某个 key 对应的数据。
2. 先查询 Distributed Cache。
3. 如果 Cache Hit（缓存命中），直接把缓存值返回。
4. 如果 Cache Miss（缓存未命中），再查询数据库。
5. 把数据库查到的数据写入 Cache。
6. 把结果返回给 Application。
```

设计时还要考虑以下事项：

- **Cache eviction（缓存淘汰）**：使用 LRU（最近最少使用）或 TTL（存活时间）等策略，避免缓存无限增长，并尽量保留有用、较新的数据。
- **Data consistency（数据一致性）**：特别是数据经常更新时，要考虑 Cache 与主数据源之间如何保持一致。
- **Monitoring（监控）**：持续观察 hit rate（命中率）、miss rate（未命中率）等指标，找出需要改进的地方。
- **Scalability（可扩展性）**：缓存基础设施应支持方便地增加节点，以适应应用增长。

## 6. Distributed Cache 的 Use Cases（使用场景）

### 6.1 Web Applications（Web 应用）

缓存网页、图片和其他静态资源。

### 6.2 E-commerce（电子商务）

缓存商品目录、购物车、用户信息和促销信息。

### 6.3 CDN（内容分发网络）

缓存图片、CSS、JavaScript 和视频。

### 6.4 Gaming（游戏）

缓存玩家状态、背包、地图数据和排行榜。

## 7. Popular Distributed Cache Solutions（常见分布式缓存方案）

### Redis

Redis 是内存型 key-value（键值）及 data structure store（数据结构存储）。它速度快，支持复杂数据结构、replication（复制）、persistence（持久化）和 cluster（集群）。

### Memcached

Memcached 简单、速度快，主要提供 string key-value（字符串键值）缓存，适合 read-heavy（读多）负载。

### Hazelcast

Hazelcast 是商业 distributed cache，支持 replication（复制）和 eventing（事件功能）。

### Apache Ignite

Apache Ignite 除了 distributed cache，还支持 distributed computing（分布式计算）、in-memory processing（内存处理）和 distributed SQL（分布式 SQL）。

# 8. 设计 Distributed Cache 前要理解的核心概念

后面的设计会依次讨论五件事：

```text
1. Writing Policies（写入策略）
2. Eviction Policies（缓存淘汰策略）
3. Cache Invalidation（缓存失效）
4. Storage Mechanism（数据存储机制）
5. Cache Client（缓存客户端）
```

## 9. Writing Policies（写入策略）

Writing Policy 决定写数据时 Cache 和 Database（数据库）的先后顺序。这会影响性能、一致性和数据丢失风险。

先记住三个关键词：

- **Write-Through（直写）**：同步写 Cache 和 Database。
- **Write-Back / Write-Behind（回写 / 延迟写）**：先写 Cache 并返回，之后由后台异步写入 Database。
- **Write-Around（绕写）**：写入时绕过 Cache，直接写 Database；等以后读取发生 Cache Miss 时再加载到 Cache。

| Writing Policy（写入策略） | 写入流程 | 优点 | 缺点 | 适合场景 |
| --- | --- | --- | --- | --- |
| **Write-Through（直写）** | Application → **Cache → Database（同步）**；两边都写成功后才返回 | Cache 和 Database 的数据较一致；写完后马上读取通常能拿到最新数据 | 写入延迟较高；每次写入都要更新 Cache，可能缓存之后不会再读的数据 | 用户信息、配置、权限等**需要较新数据**的场景 |
| **Write-Back / Write-Behind（回写 / 延迟写）** | Application → **Cache（立即返回）** → Database（异步写入） | 写入响应最快；可以批量写数据库，吞吐量高 | Cache 崩溃可能导致尚未落库的数据丢失；Cache 和 Database 会短暂不一致，即 Eventual Consistency（最终一致性） | Metrics（指标）、Logs（日志）、Analytics（分析）、Counter（计数器）等**高写入吞吐**场景 |
| **Write-Around（绕写）** | Application → **Database**（不写 Cache）；后续读取发生 Cache Miss 时再加载 | 不会把很少访问的数据写入 Cache，减少 Cache Pollution（缓存污染） | 刚写入的数据第一次读取一定 Cache Miss，读取会比较慢 | **写多读少**，或新数据不会马上被读取的场景 |

选择时要结合数据能否丢失、读取新鲜度要求和读写比例，而不是只看单次写入速度。

## 10. Cache Eviction Policies（缓存淘汰策略）

Cache 使用 RAM，空间有限。缓存满了以后，需要选择要删除的数据。不同策略适合不同访问规律：

| Policy（策略） | 删除什么？ | 大白话理解 | 优点 | 缺点 | 适合场景 |
| --- | --- | --- | --- | --- | --- |
| **LRU (Least Recently Used，最近最少使用)** ⭐ 最常见 | 最久没有被访问的数据 | 冰箱满了，把最久没吃的食物扔掉 | 利用时间局部性：最近访问过的数据可能很快再次被访问；实现简单，通常命中率较好 | 不考虑总访问频率 | 社交媒体 Feed、用户 Profile、热点内容；常作为默认选择 |
| **MRU (Most Recently Used，最近使用)** | 最近刚访问的数据 | 冰箱满了，把刚拿出来吃过的东西扔掉 | 适合“刚访问过后，短时间内不太会再访问”的模式 | 使用场景较少 | 顺序扫描、大文件遍历等特殊场景 |
| **LFU (Least Frequently Used，最不常使用)** | 访问次数最少的数据 | 把最不常吃的食物扔掉 | 能长期保留稳定热点数据 | 需要维护访问计数，机制更复杂 | 热门商品、热门视频、排行榜等长期热点 |
| **MFU (Most Frequently Used，最常使用)** | 访问次数最多的数据 | 把最常用的数据删掉 | 可用于少数反热点访问模式 | 非常少见 | 特殊算法或科研场景 |
| **FIFO (First In First Out，先进先出)** | 最早进入 Cache 的数据 | 冰箱满了，最早放进去的先扔 | 实现最简单 | 不考虑访问情况，可能删掉仍然很热门的数据 | 对缓存命中率要求不高的简单系统 |

**LRU** 是常见选择，但并非所有工作负载都适用；如果访问模式与“最近访问的数据更可能再次访问”不符，就要评估其他策略。

## 11. Cache Invalidation（缓存失效策略）

Cache Invalidation 指删除已经过期或变旧的数据。数据库内容可能已经更新，但 Cache 里仍保留旧值，因此必须决定何时让旧缓存失效。

| Strategy（策略） | 如何失效？ | 大白话理解 | 优点 | 缺点 | 适合场景 |
| --- | --- | --- | --- | --- | --- |
| **TTL (Time To Live，存活时间)** ⭐ 最常见 | 为每个 Key 设置过期时间，到时自动失效 | 牛奶有保质期，到期就扔 | 实现简单，避免数据永久留在缓存 | TTL 太长可能读到旧数据；TTL 太短会增加 Cache Miss | 大多数互联网系统，常用默认方案 |
| **Active Expiration（主动过期）** | 后台线程定期扫描并删除过期 Key | 冰箱管理员定期检查过期食品 | 能及时释放内存，减少过期数据长期滞留 | 周期扫描会消耗 CPU | Redis 等缓存系统的后台清理 |
| **Passive Expiration（被动过期）** | 只有访问某个 Key 时才检查它是否过期 | 只有拿牛奶时才检查保质期 | 不需要持续后台扫描 | 过期数据可能一直占内存，直到有人访问 | 常与 Active Expiration 配合 |
| **Explicit Delete / Cache Invalidation（显式删除 / 缓存失效）** | 数据库更新或删除时，主动删除对应的 Cache 项 | 超市库存改了，顺便把冰箱里的旧商品拿掉 | 下次读取会重新获取数据 | 业务代码需要负责维护删除逻辑 | 常见的 Cache-Aside（旁路缓存）模式 |

这些策略可以组合使用。显式删除能及时清理已知变更，但 TTL 也常用来限制旧数据最长保留时间。

## 12. Storage Mechanism（数据存储机制）

分布式缓存要回答两个问题：

```text
1. 这个 key 应该放在哪一台 Cache Server？
2. 在这台 Server 内部，如何快速找到这个 key？
```

| 组件 | 解决什么问题？ | 工作原理 | 时间复杂度 | 大白话理解 |
| --- | --- | --- | --- | --- |
| **Consistent Hashing（一致性哈希）** | 决定 Key 放到哪台 Cache Server | 把 Cache Server 和 Key 映射到 Hash Ring（哈希环）上，从 Key 的位置顺时针找到负责它的 Server；新增或删除节点时通常只需要迁移一部分 Key | 查找 Server：约 O(log N) | 普通 Hash 像全公司搬家；一致性哈希像只让受影响的邻居几户搬家 |
| **Hash Map（哈希表）** | 在单台 Cache Server 内快速找到 Key | 每台 Server 内维护 `key → value` 映射 | 平均 **O(1)** | 像通讯录，知道名字就能很快找到电话号码 |
| **Hash Map + Doubly Linked List（哈希表 + 双向链表）** | 实现 LRU Eviction | Hash Map 快速定位节点；双向链表维护访问顺序，最近访问的放在头部，最久未访问的放在尾部 | 查找、移动、删除均为 **O(1)** | 哈希表像通讯录；链表像排队队伍，最近访问的人站前面，最久未访问的人站最后 |
| **Bloom Filter（布隆过滤器）** | 快速判断 Key 是否肯定不存在 | 用多个 Hash Function（哈希函数）判断成员关系；判断“不存在”一定正确，判断“存在”只是“可能存在” | O(k)，k 为使用的 Hash 数量 | 像门口保安：他说“这个人肯定不在名单里”就不用再找；他说“可能在”，还要进去确认 |

Bloom Filter 可能出现 false positive（假阳性：说可能存在、实际不存在），但不会出现 false negative（假阴性：把实际存在说成不存在）。

## 13. Sharding in Cache Clusters（缓存集群分片与部署方式）

为了扩展容量并降低 SPOF 风险，可以把 Cache 数据分散到多台服务器，这叫 Sharding（分片）。

| 部署方式 | 架构 | 优点 | 缺点 | 大白话理解 | 适合场景 |
| --- | --- | --- | --- | --- | --- |
| **Dedicated Cache Servers（专用缓存服务器）** | Cache Server 与 Application Server 分开部署 | 应用和缓存可以独立扩容；可选择不同硬件；多个服务可以共享一个 Cache Cluster | 需要额外基础设施；多个服务共享时要用 Key Namespace（键命名空间），例如 `serviceA:user:1`，避免 Key 冲突 | 单独建一间冰箱房，全公司共用 | 大型互联网系统，例如 Redis Cluster、Memcached |
| **Co-located Cache（同机部署缓存）** | Cache 和 Application 部署在同一台机器 | 成本较低、本地访问更快；应用扩容时缓存容量也随机器增加 | Cache 和 Application 会竞争 CPU / Memory；机器宕机时两者一起失效 | 每个人办公桌旁放一个小冰箱 | 小型系统、边缘节点、本地缓存 |

## 14. Cache Client（缓存客户端）的职责

Cache Client 是应用访问缓存的入口，通常负责：

| 功能 | 作用 | 为什么重要？ |
| --- | --- | --- |
| **接收 Get / Put 请求** | 接收应用程序的缓存读取和写入请求 | 作为应用访问 Cache 的统一入口 |
| **计算目标 Cache Server** | 使用 **Consistent Hashing（一致性哈希）**，根据 Key 找到对应的 Cache Server | 保证相同 Key 通常路由到相同 Server |
| **维护 Cache Server 列表** | 保存所有 Cache Server 的地址和状态 | 新增、删除或故障时能更新路由信息 |
| **与 Cache Server 通信** | 通过 TCP / UDP 与 Cache Server 交换数据 | 完成实际读写 |

所有 Cache Client 必须使用相同的 Hashing Algorithm（一致的哈希算法）和相同的 Cache Server List（服务器列表）。否则可能出现：

```text
PUT user:123 → Server A

GET user:123 → Server B

结果：Cache Miss（缓存未命中），或者读不到刚写入的数据
```

## 15. High-Level Design Requirements（高层设计需求）

### Functional Requirements（功能需求）

系统必须支持基本的写入和读取操作：

```text
put(key, value)

get(key)
```

### Non-functional Requirements（非功能需求）

#### 15.1 High Performance（高性能）

读取和写入都要保持低延迟。

#### 15.2 Scalability（可扩展性）

系统可以通过增加 Cache Server 水平扩展。

#### 15.3 High Availability（高可用性）

Cache 故障可能让大量请求落到 Database 上，因此 Cache 本身也需要高可用设计。

#### 15.4 Consistency（一致性）

同一个 Key 从 Primary（主节点）或 Replica（副本）读取时，应尽量看到一致的数据。

#### 15.5 Affordability（成本可控）

使用 commodity hardware（通用硬件）来控制成本。

## 16. High-Level Design（高层设计）

核心组件如下：

```mermaid
flowchart TD
    Client --> LB["Load Balancer（负载均衡器）"]
    LB --> Service["Service Host（应用服务）"]
    Service --> CC["Cache Client"]
    CC --> Hash["Consistent Hashing（按 Key 路由）"]
    Hash --> Cache{"Cache Server"}
    Cache -->|Hit| Return["返回缓存值"]
    Cache -->|Miss| DB["Database"]
    DB --> Fill["写入 Cache"]
    Fill --> Return
```

## 17. High-Level Design 的三个待解决问题

初版设计还需要回答三个问题：

```text
1. Cache Client 如何知道 Cache Server 新增或故障？
2. 单个 shard（分片）故障时怎么办？Hot Key（热点键）压力过大时怎么办？
3. Cache Server 内部如何存储数据并执行 eviction（淘汰）？
```

## 18. Service Discovery（服务发现）：维护 Cache Server List

### Solution 1：Local Configuration（本地配置）

每台 Service Host 都保存一份配置文件。问题是：

```text
更新慢
需要较多人工操作
不同机器上的配置容易不一致
```


教学重绘（非原图）：

```mermaid
flowchart TD
 A[App A] --> F1[Local config v1]
 B[App B] --> F2[Local config v2]
 F1 --> S1[Old node list]
 F2 --> S2[New node list]
```


### Solution 2：Centralized Configuration（集中式配置）

所有客户端从中央配置读取 server list。相比每台机器各自维护配置更容易管理，但仍可能需要人工更新，也需要处理健康检查。


教学重绘（非原图）：

```mermaid
flowchart TD
 A[App A] --> C[Central config]
 B[App B] --> C
 C --> L[Node list]
```


### Solution 3：Configuration Service（配置服务）

由专门的配置服务负责：

```text
监控 Cache Server 的健康状态
发现新增节点
发现故障节点
通知 Cache Client 更新 server list
```

这种方式最复杂，但通常最可靠。可以把它想成实时地图服务：不用让每个人拿着旧地图，而由一个中心服务告诉客户端哪些缓存节点还正常、哪些坏了、哪些是新加入的。


教学重绘（非原图）：

```mermaid
flowchart TD
 S[Cache nodes] --> H[Health checks]
 H --> C[Configuration service]
 C -->|versioned update| A[Client A]
 C -->|versioned update| B[Client B]
```


## 19. Availability（可用性）：Primary + Replica（主节点 + 副本）

为了避免单点故障，一个 shard 通常可以有：

```text
1 Primary（主节点）
2 Replicas（副本）
```

写入数据时先写 Primary，再同步或异步复制到 Replicas。

这样做的好处：

```text
Primary 挂掉时，可以提升一个 Replica 接替。
读请求可以分散到多个节点。
多个节点分担读取后，可以减轻 Hot Shard（热点分片）的压力。
```

如果 Replicas 在同一个 data center（数据中心），可以采用同步写入来提高一致性。如果副本跨 data center，通常采用异步复制，因为跨地域同步会带来很高的延迟。

权衡点是：同步复制通常更利于读到较新的数据，但会增加写入等待时间；异步复制响应较快，但副本短时间内可能落后于 Primary。

## 20. Cache Server Internals（缓存服务器内部结构）


教学重绘（非原图）：

```mermaid
flowchart LR
 K[Key] --> H[Hash map]
 H --> N[Linked list node]
 N --> V[Value and expiry]
 Head[Most recent] <--> N
 N <--> Tail[Least recent]
```


每台 Cache Server 内部主要有：

```text
1. Hash Map（哈希表）
2. Doubly Linked List（双向链表）
3. Eviction Policy（缓存淘汰策略）
```

### Hash Map（哈希表）

用于快速查找数据，通常保存：

```text
key → value pointer（值的指针）
```

### Doubly Linked List（双向链表）

用于实现 LRU。最近访问的数据移动到链表头部；最久未访问的数据留在尾部。

### Eviction Policy（淘汰策略）

缓存空间用满后，按选定的策略删除数据。本设计默认使用：

```text
LRU（Least Recently Used，最近最少使用）
```

## 21. Detailed Design（详细设计）

最终设计如下：


教学重绘（非原图）：

```mermaid
flowchart TD
 A[Application] --> C[Cache client]
 M[Configuration service] --> C
 C --> P[Shard primary]
 P --> R1[Replica 1]
 P --> R2[Replica 2]
 P --> O[Monitoring]
 A --> D[Database]
```


```mermaid
flowchart TD
    CC["Cache Client"] --> Hash["Consistent Hashing"] --> Shard["Cache Shard"]
    subgraph Nodes["Shard nodes"]
        Primary
        Replica1["Replica 1"]
        Replica2["Replica 2"]
        Primary -.-> Replica1
        Primary -.-> Replica2
    end
    Shard --> Nodes
```

系统还包括两个辅助组件：

```text
Configuration Service（配置服务）

Monitoring Service（监控服务）
```

Configuration Service 确保 Cache Client 能看到最新的 server list。Monitoring Service 记录以下指标：

```text
hit rate（命中率）
miss rate（未命中率）
latency（延迟）
memory usage（内存使用量）
hot keys（热点键）
node health（节点健康状态）
```

## 22. Evaluation（方案评估）：High Performance（高性能）

这个设计通过以下方式提升性能：

```text
1. 使用 RAM 存储，降低读取延迟。
2. 使用 Consistent Hashing 定位 shard。
3. 使用 Server 内部 Hash Map，以平均 O(1) 查找数据。
4. 使用 LRU 结构，以 O(1) 更新访问顺序。
5. 使用 TCP / UDP 与 Cache Server 通信。
6. 使用 Replicas 分散读取流量。
```

整体工作方式是：客户端请求经 Load Balancer 到达 Service Host，Cache Client 用 Consistent Hashing 找到负责目标 shard 的 Cache Server，再由该服务器读取或写入缓存。各 Cache Server 使用相同的内部存储和淘汰机制。Configuration Service 让所有客户端获得最新且一致的服务器视图；Monitoring Service 记录并报告缓存服务的指标。

### Effective Access Time（平均有效访问时间，EAT）

可以用下面的公式估算平均访问时间：

```text
EAT = Hit Ratio × Hit Time + Miss Ratio × Miss Time
```

其中 Hit Ratio 是命中比例，Miss Ratio 是未命中比例。例如缓存命中耗时 5ms、未命中后查询数据库耗时 30ms：

**Miss Rate = 10%** 时：

```text
EAT = 0.9 × 5 + 0.1 × 30
    = 4.5 + 3
    = 7.5ms
```

**Miss Rate = 5%** 时：

```text
EAT = 0.95 × 5 + 0.05 × 30
    = 4.75 + 1.5
    = 6.25ms
```

因此 eviction algorithm（淘汰算法）很重要：更合适的策略可能提升 hit rate，从而降低整体延迟。

## 23. Evaluation（方案评估）：Scalability（可扩展性）

使用 sharding（分片）进行水平扩展。Consistent Hashing 在增加或删除节点时，通常只需要移动少量 Key。Replica 可以分担 hot shard 的读取流量。

但单个 Hot Key（热点键）仍可能成为瓶颈，因为大量请求都指向同一个 Key。可考虑：

```text
hot key replication（复制热点键）
client-side local cache（客户端本地缓存）
dynamic replication（动态增加副本）
rate limiting（限流）
```

## 24. Evaluation（方案评估）：High Availability（高可用性）

Primary + Replica 可以提高可用性。Primary 挂掉时：

```text
Replica 被提升为新的 Primary
```

这是故障切换（failover）的基本思路。它不能消除所有故障：如果所有 Replicas 都在同一个 data center，整个数据中心故障时，服务仍可能不可用。跨 data center replication（跨数据中心复制）可以提高可用性，但会带来一致性和复制延迟方面的权衡。

## 25. Evaluation（方案评估）：Consistency（一致性）

Primary（主节点）把写入复制到 Replica（副本）时，常见方式有两种：

- **Synchronous replication（同步复制）**：写入要等副本确认后才算完成。这样读副本时更可能看到最新数据，一致性较好；代价是写入延迟更高，而且副本暂时不可用时，写入可能要等待或失败。
- **Asynchronous replication（异步复制）**：主节点先确认写入，再在之后复制给副本。写入响应更快，但复制完成前副本可能落后，读到旧数据，即 stale read（陈旧读取）；这通常属于 Eventual Consistency（最终一致性）。

副本离线后重新加入时，也不能假设它的数据已经最新。它可能缺少离线期间的更新，因此是 stale replica（陈旧副本）。应先让副本从 Primary 或可靠的数据源完成 catch-up（追上最新变更 / 数据同步），确认数据已追平后，再将它加入服务并接收读流量；否则客户端可能读到旧值。

## 26. Evaluation（方案评估）：Affordability（成本可控）

可以使用普通的 **commodity hardware（通用硬件）** 构建 cache cluster（缓存集群）。与依赖专用高端硬件相比，这样成本更低；需要扩容时，也更容易通过增加普通服务器进行 horizontal scaling（水平扩展）。

## 27. Memcached vs Redis（Memcached 与 Redis 对比）

### Memcached

Memcached 是一种简单、高性能的分布式 key-value store（键值存储）。它主要支持 string key-value（字符串键值），本身不提供内置 replication（复制）或 persistence（持久化）。通常由 client（客户端）负责 routing / hashing（路由 / 哈希），由各 server（服务器）负责存储数据。

它采用 **shared-nothing architecture（无共享架构）**：服务器之间不互相同步，各自管理分配给自己的数据。

优点和适用点：

```text
简单、速度快
容易水平扩展
适合 read-heavy workload（读多型负载）
```

### Redis

Redis 不只是 cache（缓存），也可以用作 database（数据库）、message broker（消息代理）和 data structure store（数据结构存储）。它支持多种数据类型：

```text
strings（字符串）
lists（列表）
sets（集合）
sorted sets（有序集合）
hash maps（哈希表）
bitmaps（位图）
HyperLogLog（基数估算结构）
geospatial（地理空间数据）
```

Redis 还支持：

```text
replication（复制）
automatic failover（自动故障切换）
persistence（持久化）
cluster（集群）
Lua scripting（Lua 脚本）
transactions（事务）
```

相较于 Memcached，Redis 功能更多、配置和运维也更复杂。Redis replication 通常是 asynchronous（异步）的，因此副本可能短暂落后，不能据此假设强一致性。

### Redis Cluster（Redis 集群）

Redis Cluster 提供以下能力：

```text
automatic sharding（自动分片）
primary + replica（主节点 + 副本）
failure detection（故障检测）
automatic failover（自动故障切换）
```

### Redis Pipelining（Redis 管道）

普通请求通常是发一条命令、等待响应，再发下一条：

```text
send command 1 → wait response
send command 2 → wait response
send command 3 → wait response
```

使用 Pipelining 时，可以先连续发送多条命令，再一起等待响应：

```text
send command 1
send command 2
send command 3
wait for responses together（一起等待响应）
```

这样可以减少 RTT（Round-Trip Time，网络往返时间）和 socket I/O（套接字输入 / 输出），提高 throughput（吞吐量）。可以把它想成购物：不用每买一件东西就排队结账，而是把多件东西放进购物车，一次结账。

### Memcached vs Redis 总结

| Feature（特性） | Memcached | Redis |
| --- | --- | --- |
| **Low latency（低延迟）** | Yes（支持） | Yes（支持） |
| **Persistence（持久化）** | 依赖第三方工具 | 内置 AOF / RDB |
| **Data sharding（数据分片）** | 依赖客户端或第三方工具 | Redis Cluster |
| **Data types（数据类型）** | String object（字符串对象） | 多种数据结构 |
| **Multithreading（多线程）** | 支持 | 传统上以单线程处理命令为主 |
| **Replication（复制）** | 依赖第三方工具 | 内置 |
| **Transactions（事务）** | 不支持 | 支持 |
| **Eviction（淘汰）** | LRU | 多种策略 |
| **Lua scripting（Lua 脚本）** | 不支持 | 支持 |
| **Geospatial（地理空间功能）** | 不支持 | 支持 |

### 什么时候选 Memcached？

如果需求是简单的 read-heavy cache（读多缓存），只需要 string key-value，希望实现简单、吞吐量高，并且**不需要内置持久化、复制或复杂数据结构**，可以考虑 Memcached。

### 什么时候选 Redis？

如果需要复杂数据结构、persistence（持久化）、replication（复制）、cluster（集群）、sorted set / leaderboard（有序集合 / 排行榜）或 pub-sub / message broker（发布订阅 / 消息代理）等功能，可以考虑 Redis。功能更多也意味着需要接受相应的复杂度。

## 28. 面试回答模板

如果面试官要求设计一个 distributed cache（分布式缓存），可以用下面的英文回答框架，再根据题目补充细节：

```text
I will design a distributed in-memory key-value cache.
（我会设计一个分布式、基于内存的键值缓存。）

The cache supports get(key) and put(key, value).
（缓存支持按 Key 读取和写入。）

To scale horizontally, I will shard data across multiple cache servers using consistent hashing.
（为了水平扩展，我会用一致性哈希把数据分片到多台缓存服务器。）

Each shard has one primary and multiple replicas for high availability and read scalability.
（每个分片有一个主节点和多个副本，以提高可用性并分担读取流量。）

The cache client lives inside application servers. It maintains the cache server list and uses the same hashing algorithm to route each key to the correct shard.
（缓存客户端位于应用服务器内，维护缓存节点列表，并使用一致的哈希算法把每个 Key 路由到正确分片。）

A configuration service monitors cache servers and updates clients when nodes are added or removed.
（配置服务监控缓存节点，并在节点新增或移除时通知客户端更新。）

Inside each cache server, I will use a hash map for O(1) lookup and a doubly linked list for LRU eviction.
（每台缓存服务器用哈希表实现平均 O(1) 查找，并用双向链表实现 LRU 淘汰。）

For consistency, I will use TTL and explicit invalidation when database records are updated or deleted.
（为了管理数据新鲜度，我会设置 TTL，并在数据库记录更新或删除时主动让对应缓存失效。）

For high availability, replicas can be promoted if the primary fails.
（为了提高可用性，主节点故障时可以提升副本接替。）

We will monitor hit rate, miss rate, latency, memory usage, and hot keys.
（我们会监控命中率、未命中率、延迟、内存使用量和热点键。）
```

## 29. 一句话总结

> **Distributed Cache（分布式缓存）就像很多台共享的冰箱。**
>
> **Cache Client（缓存客户端）负责决定去哪个冰箱。**
>
> **Consistent Hashing（一致性哈希）让扩容或缩容时尽量少搬数据。**
>
> **Primary + Replica（主节点 + 副本）让一台冰箱坏了时还有备份可用。**
>
> **Hash Map + Doubly Linked List（哈希表 + 双向链表）让查找和 LRU 淘汰都很快。**
>
> **Redis 功能更丰富；Memcached 更简单、速度快。**

## 面试回顾：核心关键词与设计取舍

回答 Distributed Cache 设计题时，可以按以下顺序组织思路：

```text
Cache-Aside：先查缓存，未命中再查数据库并回填缓存。
Writing Policy：根据一致性、写入速度和数据丢失风险选择 Write-Through、Write-Back 或 Write-Around。
Eviction Policy：缓存空间有限，常用 LRU；也可根据访问模式考虑 LFU、FIFO 等。
Cache Invalidation：用 TTL、主动 / 被动过期或显式删除处理旧数据。
Sharding：用 Consistent Hashing 将 Key 分配到多个节点，支持水平扩展。
Availability：用 Primary + Replica 和故障切换降低单节点故障影响。
Service Discovery：通过 Configuration Service 更新节点列表和健康状态。
Monitoring：关注 hit / miss rate、latency、memory usage、hot keys 和 node health。
```

最重要的取舍是：**缓存提升读取性能并减轻数据库压力，但引入了数据一致性、过期失效、节点故障、热点分片和额外运维成本等问题。**设计时要依据业务对数据新鲜度、可用性、延迟和成本的要求选择策略。



# 第三部分：工程拓展 — 从会背概念到会设计系统

## 1. 先算账：缓存到底能救数据库多少？

假设商城每秒 20,000 次读取，数据库只能稳定处理 2,000 QPS。缓存命中率 95% 时，正常情况下 DB 约承受 1,000 QPS；命中率跌到 80% 就变成 4,000 QPS。缓存全部失效时则可能达到 20,000 QPS。就像超市原本每天只接待附近居民，突然全城冰箱坏了，所有人一起涌来。

注意：这是每次 miss 触发一次数据库查询的简化估算，不含重试、后台刷新和合并请求。若 cache lookup 1ms，miss 后 DB 30ms，则平均延迟约 1 + 0.05 × 30 = 2.5ms（不含回填）。原笔记 EAT 中 Miss Time 应理解为完整 miss 路径耗时。平均值很漂亮也不代表 p99 很低：最慢的 1% 仍可能走数据库。

容量也要算：500 万个热点对象，每个 2KB，裸数据约 10GB；一主一副本约 20GB，再加 key、对象元数据、碎片和扩容余量。不要把 Redis 的 maxmemory 当作机器全部 RAM。

## 2. Cache-Aside：最值得练熟的代码

```python
def get_user(user_id):
    key = f"user:{user_id}"
    cached = cache.get(key)
    if cached is not None:
        return decode(cached)
    user = db.get_user(user_id)
    if user is not None:
        cache.set(key, encode(user), ttl=300)
    return user
```

真实工程还要区分 miss、缓存连接失败、缓存中明确保存的 NOT_FOUND。不能把所有异常都当成普通 miss 后无限制访问 DB。Redis 挂了仍可回源只是能力，不是容量保证。

### 为什么先更新 DB 再删除 Cache？

如果先删除冰箱里的旧牛奶，再去超市修改库存，中间有人来买，可能把旧牛奶重新放回冰箱。先提交 DB 再删除能缩小这个窗口，但不是原子事务。

| 时间 | Reader | Writer |
|---|---|---|
| T1 | miss，读取 DB 旧值 v1 | |
| T2 | 暂停，尚未回填 | DB 提交 v2 |
| T3 | | 删除 cache |
| T4 | 回填 v1 | |

最后 cache 仍然是 v1。这就是 stale fill race。TTL 可以限制单次旧值回填的寿命，但不能证明从 DB 更新开始的绝对陈旧上限（例如落后副本反复回填）。

### 如何处理？

- 普通用户资料：DB commit → DEL，短 TTL，失败重试。
- 可靠失效：DB 同一事务写 outbox；worker 消费事件并重试 DEL。事件可能重复，删除应幂等；这解决事件丢失风险，不自动消除 stale fill。
- 版本控制：缓存记录带版本；原子比较版本后写入，并保留版本水位或 tombstone，避免删除后旧 reader 重新填入。单纯比较当前 cache value 不够，因为 key 可能已被删除。
- 严格正确性：余额、库存扣减、权限撤销等关键决策使用权威数据或明确的一致性协议，不依赖普通 TTL 缓存。

英文：Cache invalidation after a database commit is a reasonable default, but it is not atomic and does not eliminate stale-fill races.

## 3. 三种容易混淆的故障

| 场景 | 冰箱例子 | 处理 |
|---|---|---|
| Penetration（穿透） | 不存在的商品，每次都跑超市 | 短 TTL negative cache、参数验证、Bloom filter |
| Stampede（击穿/重建风暴） | 一瓶热门牛奶到期，千人同时去买 | Single Flight、锁、提前刷新 |
| Avalanche（雪崩） | 全城冰箱同时断电 | TTL jitter、分批预热、限流、隔离、降级 |

术语在不同资料里有交叉，面试时先描述实际故障，不必争论中文名称。

### Single Flight 详细推演

1000 个请求同时 miss，第一位成为 loader，其他请求等待同一个 future。loader 读取 DB 并回填后唤醒等待者。单进程合并只能保证每台应用服务器一个 loader；100 台应用仍可能产生 100 次 DB 查询。跨机器可用带超时的分布式锁，拿锁后再次查 cache；释放锁时验证 owner token，避免误删别人的锁。锁超时后旧 loader 仍可能继续执行，因此严格写入还需版本或 fencing 机制。

TTL jitter 示例：300 + random(0, 60) 秒，把大量 key 的过期时间分散开。它不能解决单个超级热门 key 的同时 miss。Stale-while-revalidate 则允许短时间返回旧值，同时后台刷新；只适用于允许陈旧的业务。

## 4. LRU 为什么要 Hash Map + Doubly Linked List？

冰箱只能放三个物品。按访问顺序（左边最新）：

| 操作 | 队列 | 淘汰 |
|---|---|---|
| put A | A | 无 |
| put B | B A | 无 |
| put C | C B A | 无 |
| get A | A C B | 无 |
| put D | D A C | B |

只用链表，找 A 可能需要从头走；只用哈希表，不知道谁最久没用。两者结合：map[key] 指向链表节点，找到后断开前后指针再插到头部，尾部就是淘汰对象。平均 O(1) 查找和移动。

```python
from collections import OrderedDict
class LRU:
    def __init__(self, capacity):
        assert capacity > 0
        self.capacity = capacity
        self.data = OrderedDict()
    def get(self, key):
        if key not in self.data:
            return None
        self.data.move_to_end(key)
        return self.data[key]
    def put(self, key, value):
        self.data[key] = value
        self.data.move_to_end(key)
        if len(self.data) > self.capacity:
            self.data.popitem(last=False)
```

这是按条数限制的教学实现，不含 TTL、并发锁、字节容量和网络。Redis 的 LRU/LFU 是近似策略，不等于严格维护一条全局链表。TTL 是数据何时不可再用；eviction 是空间不够时删谁。两者独立。

## 5. 分布式路由：为什么 Load Balancer 不够？

普通 LB 像随机分配收银员；cache client 像根据储物柜号码找指定柜子。PUT user:123 到 A 后，GET 若被随机发到 B 就 miss。必须使用稳定的 key routing。

通用设计可用 consistent hashing；Redis Cluster 实际使用 16384 个固定 hash slots，CRC16(key) % 16384（有 hash tag 时按规则使用 tag）。客户端维护 slot → node 映射。MOVED 表示应更新路由，ASK 表示迁移期间临时转发并发送 ASKING。新增节点不代表自动均匀搬迁所有 slots，需要协调迁移。

Hot shard 是很多 key 集中在一台；hot key 是单个 key 本身流量过大。增加分片能缓解前者，不一定缓解后者。比如明星资料 50,000 QPS，分成 100 个 shard 仍然只有一个负责该 key。可用短 TTL L1 cache、读副本、请求合并；热点写计数器则可分桶后聚合，但读取不再是一次简单 get。

## 6. 高可用：复制不等于分片，也不等于强一致

三个 shard 各一主一副本是六台节点：分片扩容量，复制保可用。主节点写入 v2 后立即 ACK，副本尚未收到 v2，主节点故障并切换，可能丢失刚确认的缓存写入。对于可重建缓存，回源重建通常可以接受；对于 write-behind 尚未落库的数据则可能是永久丢失。

同步复制也不自动保证所有读都是最新的：还要看确认条件、读取路由、故障切换协议。Redis WAIT 可以增加复制确认数量，但不是强一致事务保证。旧主重新上线应先重新同步并避免双主写入。

配置服务维护版本化节点列表，客户端 watch 或定期刷新。健康检查失败不等于机器一定死亡（也可能网络分区），不能仅凭一次超时就任意提升副本。控制面不可用时，可短期使用 last-known-good 路由并限制重试。

## 7. Write-Behind 的可靠性：为什么日志队列比普通缓存更重要？

浏览量可以将 1000 次 +1 聚合为一次 +1000；但如果业务要求每次都不能丢，先把事件写入持久化日志，再确认接收。消费者批量写 DB，使用 event ID 去重，提交成功后才确认消费。重试时不能重复加 1000。队列积压要监控，并有背压。普通 Redis eviction 不应删除尚未持久化的 dirty data。

Write-through 也不是 Redis SET 自动写 PostgreSQL；需要应用或缓存框架实现。Write-around 更新已存在的 key 时仍需失效旧缓存。Read-through 是读路径封装，可以和不同写策略组合，不是四种完全互斥的系统。

## 8. Redis 实战细节

- Pipeline：假设 RTT 1ms，100 条顺序命令约有 100ms 网络等待；一次 pipeline 可显著减少往返，但服务器仍需执行 100 条命令。Pipeline 不保证原子性。
- MULTI/EXEC：命令组顺序执行，不等于 SQL 的失败回滚；Lua 可原子执行短小逻辑，但长脚本会阻塞其他命令。
- RDB 是快照，AOF 是追加操作日志；持久化策略影响重启恢复与丢失窗口，不能替代业务数据库的事务保证。
- Bloom filter 的无假阴性结论要求正确维护、没有不安全删除且查询对应同一集合版本；过时的过滤器可能错误挡住新建记录。

## 9. 完整面试案例：商品详情页

GET /products/42 读取名称、描述、图片 URL、价格、库存。不要把所有字段用同一个 TTL：图片走 CDN，描述可缓存几分钟，价格按业务允许的新鲜度设置短 TTL 并主动失效，库存展示可近似但下单必须走权威库存事务。

```mermaid
flowchart TD
 U[Browser] --> CDN[CDN: images]
 U --> API[Product API]
 API --> L1[Local hot cache]
 L1 -->|miss| R[Redis cluster]
 R -->|miss| DB[Product database]
 W[Product update] --> DB
 DB --> O[Outbox event]
 O --> I[Invalidation worker]
 I --> R
 I --> L1
```

图中 L1 失效通知可能丢失，因此仍需短 TTL 或版本校验。多租户 key 包含 tenant ID；个性化响应不能只用 product ID 做共享 key。缓存前后都要保证授权语义，避免把 Alice 的私人数据返回给 Bob。

监控：hit rate 按 endpoint 分组、p95/p99 latency、evicted keys、expired keys、内存、DB QPS、连接数、复制 lag、回填失败、hot key、outbox lag。故障演练：关闭一个 cache node，观察 DB 是否过载；用限流、超时、熔断、分批预热控制恢复速度。

## 10. 面试自测

| 追问 | 答案核心 |
|---|---|
| 有索引还要 Redis 吗？ | 索引让 DB 找得快，缓存避免重复访问 DB；先测量瓶颈 |
| 为什么不缓存所有数据？ | 容量、命中率、污染、一致性成本 |
| TTL 和 LRU 区别？ | 保质期 vs 空间不足时淘汰谁 |
| 先删 cache 再写 DB 可以吗？ | 有旧值回填窗口；先 commit 再删也不是原子 |
| 100 台应用如何 single flight？ | 本地合并不跨进程；分布式协调或允许有限重复 |
| Redis 挂了直接查 DB？ | 先确认 DB 容量，限流与降级 |
| 分片能解决单 hot key 吗？ | 不一定，读复制或本地缓存；写热点分桶 |
| Pipeline 等于事务吗？ | 不等于，只减少网络往返 |
| Write-behind 可以用于支付吗？ | 普通易失缓存不适合；必须有可靠持久化和幂等协议 |

最终记忆：先问缓存什么、允许多旧、谁负责加载、谁负责失效；再问容量、路由、热点、故障和恢复。缓存的价值是减少重复工作，而不是把正确性问题藏起来。
