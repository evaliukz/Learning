# 02　两个人一起打分，为什么只多了一条？

[目录](README.md)　·　[上一篇](01-foundations.md)　·　[下一篇](03-search.md)

> **先记住三种失败**　同一个人被算两票，用唯一约束。两个人只算了一票，用原子累加或版本检查。评价写了但汇总没改，用事务。

## 1　为什么不在用户每次搜索时算平均分

Pine Coffee 每天只收到几张新评分卡，可是路过的人不断问「你家几分」。如果店员每次都把抽屉里的所有评分卡翻出来重算，他大部分时间都在重复同一件事。

给店员一张小纸条，只记**总分**和**票数**。新卡到了，改两个数。有人问，除一下就行。这叫 **precomputation**，提前做好会被重复使用的计算。每次只处理新增的变化，叫 **incremental update**。

### 路线 A　读的时候现场算 · On-demand aggregation

```sql
SELECT b.id, b.name, AVG(r.rating) AS avg_rating
FROM businesses AS b
LEFT JOIN reviews AS r ON r.business_id = b.id
WHERE b.id IN (42, 43, 44)
GROUP BY b.id, b.name;
```

`LEFT JOIN` 让零评价的新店也能出现，平均分是空值。如果只取 20 家店，每家有 100 条评价，现场算一次就要处理约 2,000 条评分。下一毫秒又来了一个人，期间没人打分，这些工作还得再做一次。

这里只是在估算需要聚合多少条记录，实际用时还取决于索引、缓存和执行计划。小规模报表和偶尔对账可以这样做。

### 路线 B　每小时统一算 · Cron job

```mermaid
flowchart TD
    R["Review Service 收到新评价"] --> T[("Reviews 评价明细")]
    H["定时器 每小时触发"] --> J["Cron job 批量汇总"]
    T -->|"按店分组统计"| J
    J -->|"更新评分摘要"| B[("Businesses 商户表")]
    S["Business Service 搜店"] -->|"只查摘要"| B
    B --> V["页面展示上次汇总值"]
```

这就像每小时才换一次门口的评分牌。12 点整刚算完，12 点 01 分来了一条五星，顾客可能要等到 13 点才看到变化。刚开业只有一条一星的店，第二条五星本应让均分变成 3，用户却一直看到 1，落差特别明显。

批处理适合允许延迟的榜单，或者作为检查和修复汇总的后台机制。若每轮耗时很长，还得防止旧批次覆盖较新的结果。

### 路线 C　收到评价就顺手更新 · Synchronous update

```mermaid
flowchart TD
    A["Review Service 收到五星"] --> B["开启数据库事务"]
    B --> C{"成功插入新评价吗"}
    C -->|"重复"| D["结束事务，不增加总分和票数"]
    C -->|"新增成功"| E["更新该店的总分和票数"]
    E --> F{"更新成功吗"}
    F -->|"是"| G["提交后再确认成功"]
    F -->|"否"| H["整笔回滚"]
    H -->|"可重试错误且未超限"| B
    G --> I["主库可读到新评分"]
    classDef good fill:#DDF5EE,stroke:#13796A,color:#0C493F
    class G,I good
```

这里选路线 C。评价本来就写得少，顺手再改一行即可。同步指的是**主库成功提交后再返回**。缓存、只读副本或独立搜索索引仍可能稍后才追上。

## 2　先手算一遍，才知道数据库要存什么

Pine Coffee 原来有 100 条评价，平均 4.0 分，所以原始总分是 400。有两个不同的人先后给了 5 星和 3 星。

| 时刻 | 总分 rating_sum | 票数 review_count | 实际均分 | 显示两位 |
|---|---:|---:|---:|---:|
| 一开始 | 400 | 100 | 400 ÷ 100 | 4.00 |
| 收到 5 星 | 405 | 101 | 405 ÷ 101 | 4.01 |
| 再收到 3 星 | 408 | 102 | 408 ÷ 102 | 4.00 |

如果只有旧均分和票数，换算公式是 **新均分 =（旧均分 × 旧票数 + 新星级）÷（旧票数 + 1）**。它成立的前提是旧均分足够精确。

更稳妥的做法是长期存整数总分和票数，读取时再做一次除法。不要反复拿页面上已经四舍五入的 4.01 去倒推总分，因为 4.01 × 101 = 405.01，凭空多了 0.01 分。

```sql
SELECT rating_sum::numeric / NULLIF(review_count, 0) AS avg_rating
FROM businesses
WHERE id = 42;
```

`::numeric` 让除法保留小数。`NULLIF` 在票数为零时让结果为空，页面写「暂无评分」。没有人评价和被打了低分，是两种不同状态。

**容易忽略的自测**　两条新评价一高一低，最后均分仍是 4.00。你只看均分，能判断两条都写进去了吗？不能。还得看票数是不是 102、总分是不是 408。

## 3　不同的人同时打分，怎么丢了一票

假设应用先读出两个数，在自己内存里算完，再把整组新数字写回去。小王和小李同时打开账本，各自抄到同一份旧数据。

```mermaid
sequenceDiagram
    participant A as 小王给 5 星
    participant D as 商户汇总
    participant B as 小李给 3 星
    A->>D: 读取
    D-->>A: 总分 400 票数 100
    B->>D: 读取
    D-->>B: 总分 400 票数 100
    A->>D: 写回 405 和 101
    B->>D: 写回 403 和 101
    Note over A,B: 后写的覆盖前写的，少记了 5 星
```

小李的算术没错，他用的**起点过期了**。数据库最后剩 403 ÷ 101 ≈ 3.99，明细里却有 102 条。这个问题叫 **lost update**。唯一约束救不了它，因为两位用户确实不同。

### 解法一　能表达成「加多少」，优先让数据库直接加

假设两个计数列都是 `NOT NULL DEFAULT 0`。在同一个数据库事务内，插入成功后再执行以下更新。

```sql
UPDATE businesses
SET rating_sum   = rating_sum + :stars,
    review_count = review_count + 1
WHERE id = :business_id;
```

重点在等号右边。应用发给数据库的是「请加 3」，而非「请把总分改成 403」。在 PostgreSQL 常见的 Read Committed 隔离级别下，两次对同一行的更新会排队。先加 5 得到 405，下一次在 405 上加 3，得到 408。

这是 **atomic increment**。它省掉应用先读旧值再算的往返。代价是写同一行仍会互相等待。高冲突时需要观察行锁等待时间。

### 解法二　必须读旧状态才能决定新状态时，用乐观锁

想象一张打印出来的账单右上角写着第 7 版。你拿它去改，柜台只有在当前仍是第 7 版时才接受你的修改。别人已经换成第 8 版，你就得拿新账单重算。

这叫 **optimistic locking** 或 **optimistic concurrency control, OCC**。它乐观地假设冲突比较少，直到写入才验证。

```sql
UPDATE businesses
SET rating_sum   = :new_sum,
    review_count = :new_count,
    version      = version + 1
WHERE id = :business_id AND version = :old_version;
```

```mermaid
sequenceDiagram
    participant A as 小王
    participant D as 数据库
    participant B as 小李
    D-->>A: 读到 400 和 100，版本 7
    D-->>B: 读到 400 和 100，版本 7
    A->>D: 若仍为 7 就写 405 和 101
    D-->>A: 成功，版本变为 8
    B->>D: 若仍为 7 就写 403 和 101
    D-->>B: 更新 0 行
    B->>D: 回滚本次尝试并重新读取
    D-->>B: 现在是 405 和 101，版本 8
    B->>D: 若仍为 8 就写 408 和 102
    D-->>B: 成功，版本变为 9
```

- **更新 1 行**，说明旧版本仍然有效，可以提交该事务。
- **更新 0 行**，先区分店不存在和版本过期。版本过期时，把同一事务里插入的评价也回滚，再重读、重算、有限次重试。不能反复写已经算错的 403。
- **什么时候能借用票数当版本号？** 只允许新增，而且每次影响汇总的更新必然使票数加一时可以。若允许把 3 星改成 5 星，票数没变，总分却变了。此时用独立 `version`，所有相关写入都必须推进版本。

**选择心法**　能说「再加一个」就用原子累加。必须说「我看过这一版，所以要改成这样」就用版本条件。即使包了普通事务，把应用里算出的旧值无条件覆盖回去，仍然可能漏票。

## 4　同一个人点了两下，怎么多了一票

这次换成同一个用户 7，对同一家店 42，两个请求同时到达。下面是很自然、也很危险的写法。

```mermaid
sequenceDiagram
    participant A as 请求 A
    participant D as Reviews
    participant B as 请求 B
    A->>D: 用户 7 评过店 42 吗
    D-->>A: 没有
    B->>D: 用户 7 评过店 42 吗
    D-->>B: 没有
    A->>D: 插入评价
    B->>D: 插入评价
    Note over A,B: 如果没有唯一约束，两条都可能成功
```

这叫 **check-then-act race**。先检查与真正插入之间，别人能插队。以后还有管理后台、导入脚本、数据回填，未必都经过这个应用检查。

把它想成剧院座位。一场演出的 8 排 6 座只能卖一次，但明天同一个座位能再卖。限制的是「场次和座位的组合」。点评里限制的是「用户和商户的组合」。

| 组合 | 是否允许 | 原因 |
|---|---|---|
| 用户 7，店 42 | 允许 | 第一次 |
| 用户 7，店 43 | 允许 | 同一个人换一家店 |
| 用户 8，店 42 | 允许 | 同一家店换一个人 |
| 用户 7，店 42，再来一次 | 拒绝新增 | 组合重复 |

```sql
ALTER TABLE reviews
    ALTER COLUMN user_id SET NOT NULL,
    ALTER COLUMN business_id SET NOT NULL,
    ALTER COLUMN rating SET NOT NULL,
    ADD CONSTRAINT one_review_per_user_business
        UNIQUE (user_id, business_id),
    ADD CONSTRAINT valid_stars CHECK (rating BETWEEN 1 AND 5);
```

这里假设 `rating` 是整数，两列 ID 已设外键。`UNIQUE` 是**一条联合唯一约束**。如果分别给两列加唯一约束，就会变成一个人一辈子只能评一家店、一家店一辈子只能被评一次。

## 5　拼起来，完成一次可靠的提交

下面的 PostgreSQL 示例把两张表放在同一库。`:name` 表示由应用绑定的参数，评价 ID 和创建时间由表默认值生成。使用上面的唯一约束，以及默认值为 0 的总分和票数。

```sql
BEGIN;

WITH inserted AS (
    INSERT INTO reviews (user_id, business_id, rating, body)
    VALUES (:user_id, :business_id, :stars, :text)
    ON CONFLICT (user_id, business_id) DO NOTHING
    RETURNING id, business_id, rating
)
UPDATE businesses AS b
SET rating_sum   = b.rating_sum + i.rating,
    review_count = b.review_count + 1
FROM inserted AS i
WHERE b.id = i.business_id
RETURNING i.id AS review_id, b.rating_sum, b.review_count;

COMMIT;
```

把 `inserted` 想成一张当场打印的收据。

1. 数据库真的插入了评价，才打印一行收据。
2. 后面的更新必须拿到这行收据才能加分。重复插入时没有收据，所以不加分。
3. 任何一步出错都要回滚。应用要等提交成功才返回成功。在外键有效、商户存在的前提下，返回一行代表新增成功，零行代表本次没有新增。

这三个机制各管一件事。**唯一约束**挡住同一个人的第二票。**原子累加**保护不同人的两票。**事务**让评价与汇总同进同退。

### 面试官可能再追问三步

| 场景 | 应对 |
|---|---|
| 提交成功，手机没收到回包，又发了一次 | 联合唯一约束保证不会重复加分。若要让重试得到同一个成功响应，保存 `Idempotency-Key`、请求摘要和结果，同一操作重放原结果。不同操作撞上已有评价可以返回 `409 Conflict` |
| 能否把 3 星改成 5 星 | 锁住原评价或验证版本，确认旧分为 3。在同一事务改明细，总分加 2，票数不变。若删除，减旧分、减一票。最后一票删除后返回暂无评分 |
| 某家店突然爆红 | 先分清是大家都在看，还是都在写。读热用缓存。写热看同一行的锁等待，若成为瓶颈，可按桶累加再汇总，或接受短暂延迟后异步聚合 |

### 为什么第一版不把打分扔进消息队列

按当前假设，全站平均每秒约 1.16 条新评价。先做一次很短的本地事务，容易解释也容易验证。一旦改成异步，消费者可能重复处理、积压或失败，还得回答「明细和事件如何保证一起留下」「如何防止同一票加两次」。

如果实测写入尖峰让同步更新排队，且产品容忍汇总落后，再考虑 **queue + consumer**。可以在主库事务里同时写明细和待发送事件，消费者按事件 ID 去重。这个用途与 [04 中把已提交的数据复制给搜索引擎](04-architecture.md) 是两件事。

## 6　记忆卡

| 听见这句话 | 想到这个机制 | 换一道题 |
|---|---|---|
| 「同一对只能有一次」 | Composite unique constraint | 同一用户给同一帖子点赞一次 |
| 「两件事必须一起成功」 | Transaction | 订单和订单明细一起写 |
| 「很多人都在加一」 | Atomic increment | 每条内容的评论数 |
| 「只能基于我刚看到的版本改」 | Version + conditional write + retry | 文档编辑，冲突时重读并合并 |
| 「同一结果被反复计算」 | Precompute + incremental update | 商品评分、文章收藏数 |

> I’d enforce one review per user and business in the database. Only a successful insert updates the sum and count, and both changes commit in one transaction.

[下一篇 · 六家店，为什么最后只剩两家](03-search.md)
