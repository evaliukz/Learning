# 01　先把用户的一次操作讲完整

[目录](README.md)　·　下一篇 [02 平均分与并发](02-reviews.md)

> **目标**　拿到「Design Yelp」这句话，能在白板上画出一个可用的版本，知道哪一块最值得深入。

## 1　先停十秒，问对问题

假设你在做一个本地生活点评网站。有人打开它找附近的咖啡店，有人点进店铺翻评价，少数人喝完会回来打分。第一步是和面试官约定这次做哪些事。

**先自己答一遍**　如果只能问三个关于系统质量的问题，你会问什么？想完再看图。

```mermaid
flowchart TD
    S["一次搜店要达到什么体验"] --> T{"用户最怕什么"}
    T --> A["等得太久"]
    T --> B["整个页面打不开"]
    T --> C["午饭时间大家一起搜"]
    A --> D["Latency 搜索用多久"]
    B --> E["Availability 哪些信息可以稍旧"]
    C --> F["Scale 用户有多少、店有多少"]
    D --> G["明确测量口径和目标"]
    E --> G
    F --> G
```

### 白板上写这两列就够了

| Functional requirements · 要能做什么 | Non-functional requirements · 要做到什么程度 |
|---|---|
| 用店名或关键词、位置、类别组合搜店 | 搜索用时目标低于 **500 ms** |
| 看商户详情，分页看评价 | 优先保持搜索可用，允许搜索结果短暂落后 |
| 提交一条评价，必填 1～5 星，文字可选 | **100M DAU**，即每天一亿活跃用户。**10M businesses**，即一千万家店 |

**专门圈出一条规则**　同一个用户对同一家店最多发一条评价，英文是 *at most one review per user per business*。同一个人可以评价很多家店，一家店也可以有很多人评价。

这一轮先不展开商户后台、地图展示、个性化推荐、复杂反作弊、隐私合规细则与完整容灾方案。商户资料视为已经存在。先确认评价是否允许修改或删除，下文主流程按**只新增**来设计，修改是追问。

**可以这样开口**

> Can users search by any combination of text, location and category? Can they edit a review, or should I assume one review per user per business with no edits for now?

再追问 500 ms 的口径。是服务器收到请求到返回第一页，还是连手机网络和页面绘制都算进去？看平均值还是看 p95？下文用「服务端第一页搜索的 p95 低于 500 ms」作为演练假设。p95 的直觉是把 100 次耗时从快到慢排好，看第 95 次大约花了多久。

### 为什么搜索能稍旧，评价却不能重复

你刚打完五星，朋友的搜索列表晚几秒才出现新分数，多半还能接受。你点了一次却被记成两票，过十分钟仍是两票，就属于数据错误。

| 用户正在做什么 | 可以承诺什么 | 由谁实现 |
|---|---|---|
| 搜附近咖啡店 | 副本或索引有短暂延迟仍可返回，之后应追上 | 搜索读路径，**eventual consistency** |
| 提交评价 | 成功时评价和分数在主库一起生效，相同用户不能再插入一条 | **transaction** 与 **unique constraint** |
| 刚发完想看到自己的评价 | 直接用写入返回的结果，必要时短时间读主库 | **read-your-writes**，读到自己刚写的内容 |

数据库不能安全提交时，写接口可以明确报错或提示稍后确认。不能为了「高可用」让客户端误以为已经保存。

## 2　算规模时，先把「人」换成「次」

**DAU** 是一天来了多少个不同的人。**QPS** 是平均每秒收到多少次请求。一个人可能只打开一次，也可能连续搜十次。二者中间缺一个「每人每天做几次」。

先做一个便于口算的假设，每个日活用户每天贡献一次读请求，读写比 **read-to-write ratio** 为 1,000∶1。读包括搜店和看详情，写指新评价。一天有 86,400 秒。

| 估算项目 | 计算 | 得到什么 |
|---|---|---|
| 每日读 | 1 亿人 × 每人 1 次 | 1 亿次 |
| 平均读 QPS | 100,000,000 ÷ 86,400 | 约 1,157 次/秒 |
| 每日写 | 100,000,000 ÷ 1,000 | 10 万条新评价 |
| 平均写 QPS | 100,000 ÷ 86,400 | 约 1.16 次/秒 |
| 假设峰值是平均的 10 倍 | 各自乘 10 | 约 11,574 读/秒、11.6 写/秒 |

如果面试官说「每人每天读 5 次」，在读写比不变时，两边都乘 5。平均读约 5,787 次/秒，平均写约 5.79 次/秒。如果写入量另有独立统计，就按那份统计重算。**不要把一亿用户直接说成一亿 QPS，也不要把平均每秒一条当作峰值。**

### 存多少，和每秒查多少，是两个问题

假设每家店约 1 KB，平均 100 条评价，每条也约 1 KB。按十进制单位粗估，不计图片。

| 数据 | 条数 | 原始大小 |
|---|---:|---:|
| 商户 Business | 1,000 万 | 约 10 GB |
| 评价 Review | 1,000 万 × 100 ＝ 10 亿 | 约 1 TB |

可以想成图书馆有两个预算。书架装得下多少书取决于容量，午休时能服务多少人取决于窗口和查书效率。加索引、保留副本、日志、备份还会占更多空间。十亿行的索引、维护和恢复也有成本。

这组数支持先验证一套关系库能否承载，优先优化读。它**不能证明**一台机器一定够用。面试时把决定说完整。

> The workload looks read-heavy. I’d benchmark indexed reads at peak traffic before committing to sharding.

## 3　先找名词，再找关系

把一句话写下来，「用户给商户写评价」。用户、商户、评价，就是三个核心实体 **core entities**。评价本身记录了「谁给哪家店打了几星」，所以它同时连接另外两张表。

```mermaid
erDiagram
    USERS ||--o{ REVIEWS : writes
    BUSINESSES ||--o{ REVIEWS : receives
    USERS {
        bigint id PK
        string display_name
    }
    BUSINESSES {
        bigint id PK
        string name
        string description
        string address
        string category
        point location
        bigint rating_sum
        bigint review_count
        bigint version
    }
    REVIEWS {
        bigint id PK
        bigint user_id FK
        bigint business_id FK
        int rating
        string body
        timestamp created_at
    }
```

- **PK · Primary key** 是自己的编号，比如店号 42。**FK · Foreign key** 是记着别人的编号，比如评价里记着店号 42。
- 两条竖线表示「恰好一个」，另一端的小圈加分叉表示「零到多个」。一条评价指向一家店，一家店可以还没有评价。
- `location` 是能计算距离的坐标，`address` 是给人看的街道地址。二者都保留。
- `rating_sum` 和 `review_count` 是为了读得快而保存的汇总。`version` 留给使用乐观锁的方案。只做原子累加时，计算均分不依赖它。
- 图上两条一对多关系还表达不了「同一对人和店只能出现一次」。要额外加 `UNIQUE (user_id, business_id)`。

## 4　一个用户动作，对应一个清楚的接口

示例中的地点和店铺均为演练数据。这里约定半径使用米，坐标按参数名传，列表每页最多返回约定数量。

| 用户动作 | HTTP 请求示例 | 返回什么 |
|---|---|---|
| 搜店 | `GET /businesses?query=coffee&lat=47.67&lon=-122.12&radius_m=2000&category=cafe&limit=20` | 商户卡片列表、下一页游标 |
| 打开店铺 | `GET /businesses/42` | 店名、地址、描述、分类、位置、均分和条数 |
| 继续看评价 | `GET /businesses/42/reviews?limit=20&cursor=abc` | 一页评价与下一页游标 |
| 给店铺打分 | `POST /businesses/42/reviews` | 成功返回新评价，也可以附上最新汇总 |

搜索参数可以组合。没指定分类，就别加分类条件。指定半径时需要中心坐标。服务端校验经纬度和半径范围，并限制单次最多返回多少条。

提交评价的请求体可以很短。

```json
{
  "rating": 5,
  "text": "窗边安静，适合看书。"
}
```

**用户 ID 去哪里了？** 从已验证的登录身份取得。商户 ID 从路径取得。客户端只提交星级和可选文字。数据库里用 `body` 存放这个 `text` 字段。

**为什么要分页（pagination）？** 想象一家网红店有五万条评价。用户只想看看前几条，手机没必要先把全部下载完。详情可以附带第一小页评价，后续单独翻页。最简单可用 `page=2`。新增评价频繁时，用 `(created_at, id)` 作为游标，从上一页最后一条继续，时间相同也有唯一的先后次序。搜索列表的游标则要跟搜索排序键匹配。

## 5　沿着动作画图，逐次加东西

### 第一次画，搜索一批店

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant B as Business Service
    participant D as Database
    C->>G: GET /businesses 加筛选条件
    G->>B: 限流并转发请求
    B->>D: 按条件查商户和评分摘要
    D-->>B: 第一页候选商户
    B-->>G: 商户卡片和下一页游标
    G-->>C: 展示结果
```

**Gateway** 像商场服务台，负责路由、限流和需要时的身份验证。**Business Service** 懂业务规则，决定查什么、怎么排序、哪些字段应该返回。先把数据库当成能正确回答问题的盒子，性能留到 [03](03-search.md) 再拆。

### 第二次画，点进一家店

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant B as Business Service
    participant D as Database
    C->>G: GET /businesses/42
    G->>B: 请求详情和首屏评价
    B->>D: 按主键查 42 号店
    D-->>B: 地址、描述、评分摘要
    B->>D: 按店号取最新 20 条评价
    D-->>B: 一页评价
    B-->>G: 组装首屏
    G-->>C: 返回详情页
```

搜索和详情都读商户，先放在同一个服务里。图中演示详情附带首屏评价的版本。也可以把评价接口独立请求。两张表在同一库时可用 `JOIN`，也可分两次查。特别注意先限制评价条数，避免一口气把五万条拼回去。

### 第三次画，允许写评价

```mermaid
flowchart TD
    C["Client 手机或网页"] --> G["API Gateway 认证、限流、路由"]
    G -->|"搜店、看详情"| B["Business Service"]
    G -->|"登录后提交评价"| R["Review Service"]
    B -->|"读商户和一页评价"| D[("同一套关系数据库")]
    R -->|"写评价并更新汇总"| D
    D --- T["Businesses · Reviews · Users"]
    classDef write fill:#FFF0DC,stroke:#B45309,color:#78350F
    class R write
```

为什么单独画 **Review Service**？写入有校验、唯一性和事务，流量也比搜索低很多。逻辑边界很清楚。早期可以是同一个程序里的两个模块，等负载、团队职责或发布节奏确实不同，再拆成两个部署单元。

为什么还共用数据库？写一条评价和修改一家店的汇总需要一起成功。先放在一个事务里，详情也容易读取。代价是共享表结构、资源和故障范围，需要约定谁能改哪些字段。**服务边界和数据库边界是两个独立决定。**

## 6　合上笔记，做一个小测试

如果面试官只说「有一亿 DAU，所以要不要立刻分库」，你可以这样答。

> How many searches and reviews does each user generate per day? I’d separate storage needs from peak query load, then check which resource is actually saturated.

这句话做了三件事。先补缺失的假设，再分清容量和吞吐，最后让瓶颈决定技术选择。

[下一篇 · 为什么评了两次，分母只加了一](02-reviews.md)
