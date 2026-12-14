# 一、为什么要设计数据库？

```mermaid
flowchart LR
    DB[(PostgreSQL)]
```


先记住这章的设计顺序：先找实体（Entity）和它们的关系，再用主键/外键表达关系；默认规范化（Normalization），按实际查询建立索引（Index），最后根据规模与性能需要考虑反规范化（Denormalization）和分片（Sharding）。

| 术语 | 解决的问题 | 日常类比 |
| --- | --- | --- |
| Primary Key（主键） | 唯一标识一条记录 | 每位顾客唯一的会员编号 |
| Foreign Key（外键） | 指向另一张表中的记录 | 订单上记录对应的顾客编号 |
| Normalization（规范化） | 减少重复信息和更新不一致 | 顾客地址只在通讯录保存一份 |
| Index（索引） | 更快找到符合条件的记录 | 书后目录，不必逐页翻找 |
| Sharding（分片/分库） | 把数据分散到多台机器 | 按会员编号把档案分到不同柜子 |

假设我们设计微博。

最简单想到：

用户Eva发了Hello World，那数据库怎么存？

最傻的方法：

Eva
eva@gmail.com
Hello World
2026-06-13

如果又发一个：I love AI

数据库：

Eva
eva@gmail.com
Hello World

Eva
eva@gmail.com
I love AI

问题来了。

如果Eva改用户名：

需要修改10000条记录。

如果漏改了一条：

数据库就乱了。

所以需要设计数据结构。


# 二、系统设计为什么默认SQL？

这一章最重要的一句话：除非有特殊原因，默认用 SQL（最好 PostgreSQL）。这是一条面试起点，不是“任何场景都必须用 SQL”的绝对规则。

很多新人觉得：面试我要高级一点：

MongoDB
Graph Database
Cassandra
Neo4j

其实很多时候反而扣分。

因为大多数业务：

电商
社交网络
Ticketmaster
银行
支付

本质都是：人与人、人与订单、人与商品之间的关系。SQL最适合。

例如电商订单要关联顾客、商品、付款记录，而且付款与订单状态通常需要事务保证；关系型数据库能直接表达这些关系并支持事务。只有当访问模式、规模或数据形态确实需要时，再说明为什么选 NoSQL 或图数据库。

# 三、什么叫关系型数据库？

比如：

微博。

有：

User表
id	username	email
1	Eva	eva@gmail
2	Tom	tom@gmail
Post表
id	user_id	content
1	1	Hello
2	1	AI
3	2	Good morning

注意：

Post没有存用户名。

只存：

user_id=1

这样：

如果Eva改名字：

只改User表。

所有帖子自动对应。

这就是关系型数据库。

实际查询时，通常通过 `Posts.user_id = Users.id` 做 JOIN（连接），把帖子和作者信息组合起来，而不是把作者资料重复写进每一条帖子。

# 四、什么是Primary Key（主键）

可以理解成：

身份证。

例如：

User：

id=1

永远唯一。

不能：

两个用户：

id=1

否则数据库不知道是谁。

所以：

users

id (PK)
name
email

PK：

Primary Key。

主键不仅要唯一，也不能为 NULL。它可以由一列组成，也可以由多列组成（composite/复合主键）；在系统设计中常用稳定且唯一的 ID。

# 五、什么是Foreign Key（外键）

比如：

帖子属于谁？

posts

id
user_id
content

其中：

user_id

指向：

users.id

例如：

users

1 Eva
2 Tom

帖子：

1 1 Hello
2 1 AI
3 2 Good morning

数据库知道：

帖子1属于Eva。

帖子2属于Eva。

帖子3属于Tom。

这个就是Foreign Key。

### 为什么需要Foreign key？

Primary Key = 身份证号

Foreign Key = 引用别人的身份证号

Primary Key 必须：唯一（Unique）+ 非空（Not Null）

帖子表：

| post_id | user_id | content      |
| ------- | ------- | ------------ |
| 101     | 1       | Hello World  |
| 102     | 1       | AI is cool   |
| 103     | 2       | Good morning |


这里：Posts.user_id

引用：Users.user_id

这就是：Foreign Key。

为什么需要Foreign Key？

如果没有Foreign Key。

可能：帖子：

post_id	user_id
101	99999

但是：Users根本没有：99999这个用户。数据库就坏了。

Foreign Key 会保证：Posts.user_id 必须存在于 Users.user_id

否则：拒绝插入。

银行的transaction table要有transaction id，但是sender和receiver的id也一定要有，就是FK.

注意：具体数据库是否强制执行外键约束、跨分片是否支持外键，取决于数据库和架构。即使应用层承担完整性检查，面试时仍应说明 `sender_id`、`receiver_id` 分别关联用户记录。

# 六、实体(Entity)

系统设计最开始：先找系统有什么东西。

例如微博有：

User
Post
Comment
Like

这叫Entity。

以后设计数据库：

就是把Entity变成Table。

例如：

Users

Posts

Comments

Likes

# 七、Entity之间关系

**工程拓展：关系不只是画箭头，还要决定约束。**

例如学校选课：学生可以选多门课，课程可以有多个学生。不能把所有学生姓名塞进课程的一列，否则退课、查课、避免重复选课都很麻烦。建立 Enrollment(student_id, course_id, enrolled_at)，用两个 ID 组成复合主键。每一行代表一次选课关系。

```sql
CREATE TABLE likes (
  user_id bigint REFERENCES users(id),
  post_id bigint REFERENCES posts(id),
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, post_id)
);
```

两次点赞同时到达时，数据库唯一约束可以阻止重复记录。应用先 SELECT 再 INSERT 并不足够，因为两个请求可能同时看到不存在。取消点赞则删除对应关系。外键保证引用存在，唯一约束保证关系不重复，两者职责不同。


最喜欢考。

```mermaid
flowchart LR
    U[User] -->|1:N| P[Posts]
    U -->|1:N| L[Likes]
    P -->|1:N| L
    U -->|1:1| Passport[Passport]
```

一个用户可以发多篇帖子；多个用户也可以点赞多篇帖子，因此用 `Likes(user_id, post_id)` 中间表表达 N:M。1:1（例如 User 和 Passport）较少见。

建模时也要明确关系的基数（cardinality）：例如一个用户可以有多个订单（1:N），而一个订单可以包含多种商品、同一种商品也能出现在多个订单中（N:M），通常需要 `OrderItems` 这样的中间表，并保存数量、成交价格等关系属性。

# 八、Normalization（规范化）

**工程拓展：1NF、2NF、3NF 用订单理解。**

- 1NF：一个格子不要塞进难以独立查询的商品列表。订单 101 买了苹果和牛奶，拆成两条 OrderItems。
- 2NF：复合键 (order_id, product_id) 下，商品名称只依赖 product_id，应放 Products；数量依赖整个复合键，留在 OrderItems。
- 3NF：订单中的 customer_id 决定客户地址，不应把客户当前地址当作订单自身的普通属性反复维护。

但是成交价格、收货地址快照是例外：客户后来搬家，不应该改掉去年订单的收货地址。这不是无意义重复，而是不同时间点的业务事实。规范化并不是机械地删除所有重复字段。


这是数据库最经典概念。

大白话：一份数据只保存一次。

例如：

正确：

Users：

1 Eva

Posts：

1 user=1 Hello

2 user=1 AI

用户名只有一份。

错误：

Post1

Eva
eva@gmail
Hello

Post2

Eva
eva@gmail
AI

重复很多遍。

以后改邮箱：

全部都得改。

容易出Bug。

所以系统设计默认：Normalize。

# 九、什么时候Denormalize？

有时候为了速度。

比如微博首页。

如果每次：

查：

帖子

再查：

作者

再查：

点赞

再查：

评论

太慢。

可以提前存：

Post

content

username

like_count

comment_count

虽然重复。

但是快。

这叫：Denormalization。

| post_id | user_id | username | content     |
| ------- | ------- | -------- | ----------- |
| 1       | 1       | Eva      | Hello World |
| 2       | 1       | Eva      | I love AI   |


口诀：默认Normalize，性能不够再Denormalize

### 二者对比：

Normalization（规范化） = 不重复存数据

Denormalization（反规范化） = 故意重复存数据，换取速度，读取速度比一致性重要时

反规范化后要想清楚谁是权威数据，以及数据变更时如何同步副本。例如作者改名后，帖子表中复制的 `username` 可能短时间还没更新；常见做法包括应用双写、异步事件更新或定期重建，并接受相应的一致性权衡。

# 十、Index（索引）

这是数据库最重要概念之一。

假设：

1000万用户。

查：

Eva

```mermaid
flowchart LR
    Q[查询 Eva] -->|无索引：逐条检查| F[全表扫描，可能检查很多行]
    Q -->|有索引：查找键| I[索引定位到对应记录]
```

没有 Index（索引）时，数据库可能需要检查大量记录；索引像书本目录，可快速定位候选记录。

索引不是免费的：它会占用额外存储空间，并增加插入、更新和删除时维护索引的成本。因此应围绕实际查询建立索引，而不是给每一列都加索引。

面试最常说：

例如：

GET /users/{id}

需要：

index(user_id)

例如：

查最近帖子：

GET /posts

需要：

index(created_at)

# 十一、Composite Index（联合索引）

比如：

微博：

查：

Eva最近帖子

不是：

只按user查。

也不是：

只按时间查。

而是：

(user_id, created_at)

一起建索引。

查询特别快。

联合索引的列顺序很重要。`(user_id, created_at)` 通常适合先按 `user_id` 过滤、再按时间排序的查询；它不一定能同样高效地支持只按 `created_at` 查询。最终应根据常见查询条件、排序和数据库的执行计划选择顺序。

# 十二、Sharding（分库）

```mermaid
flowchart LR
    DB[(Original Database：容量已满)] --> S1["Shard 1：一段 key 范围"]
    DB --> S2["Shard 2：另一段 key 范围"]
    DB --> S3["Shard 3：另一段 key 范围"]
```


假设：

数据库：

10TB。

一台机器放不下。

怎么办？

切开。

例如：

用户：

1-100万

Database A

100万-200万

Database B

200万-300万

Database C

这叫：

Sharding。

最经典：

按user_id切。

因为：

一个用户的大部分数据都在一起。

例如：

Eva：

所有帖子：

都在一个数据库。

不用跨机器查询。

这一章特别强调：

不要轻易按时间切。

例如：

2026数据

DB1

2027数据

DB2

所有新数据都写最新数据库。

容易热点（Hot Shard）。

分片可以减少单机存储和查询压力，但会增加路由、跨分片查询、重分片和运维复杂度。按 `user_id` 分片时，也要留意少数超活跃用户造成的 Hot Shard（热点分片），并设计好分片键和扩容方案。


# 十五、系统设计面试数据库怎么答？

例如：

设计Twitter。

你可以说：

Database:
PostgreSQL

Tables:

Users
- user_id (PK)
- username
- email

Posts
- post_id (PK)
- user_id (FK)
- content
- created_at

Comments
- comment_id (PK)
- post_id (FK)
- user_id (FK)

Likes
- user_id
- post_id

Indexes:
- user_id
- created_at
- (user_id, created_at)

Normalized initially

Denormalize hot data if needed

Shard by user_id

这已经是一个很标准的大厂System Design回答。

面试总结：先用关系和约束保证数据容易理解、更新正确；再用索引满足热点查询；只有测量或容量需求说明有必要时，才引入反规范化和分片，并讲清楚它们带来的同步与运维代价。


# 工程拓展：SQL 与 NoSQL 如何选择？

## 1. PostgreSQL：像有规则的学校档案室

学生、班级、课程各有表。需要查某个学生的课程，就 JOIN 选课表和课程表。事务可以把扣库存与创建订单绑在一起。ACID 中 Atomicity 是全做或全不做，Consistency 是事务遵守业务约束，Isolation 是并发事务互不产生不允许的干扰，Durability 是提交后在配置承诺的故障范围内不丢失。ACID 的 C 与 CAP 的 C 不是同一概念。

## 2. Document Store：像每个家庭一个档案袋

MongoDB 可以将订单与有限数量的商品明细放在一个文档内，一次读取拿齐。但不要把用户无限增长的所有帖子塞进一个文档。文档越来越大、更新冲突、分页困难都会成为问题。是否嵌入取决于生命周期、大小上限和访问模式。

## 3. Key-value Store：像凭号码取快递

```mermaid
flowchart LR
    App["Application"] -->|按 key 查询| KV[(Key-value store)]
    KV -->|命中| App
    KV -->|未命中| DB[(PostgreSQL：权威数据)]
    DB -->|返回并回填| KV
```

Redis 用 user:123 找到对应 value 很方便，却不天然适合任意字段关联查询。作为缓存时，PostgreSQL 仍是权威来源；缓存丢失可以重建。作为主存储则必须明确持久化和故障恢复要求。

## 4. Wide-column Store：像按用户整理的时间账本

![架构示意图](images/04-data-modeling-figure-09-1.png)

Cassandra 可以用 user_id 作为 partition key，created_at 与 post_id 作为 clustering columns，让某个用户最近帖子顺序读取。它强调按查询建模，不是把 SQL 表原样搬过去。超活跃用户可能需要时间桶；跨桶查询需要合并。

## 5. Graph Database：像一张朋友圈关系网

```mermaid
flowchart LR
    U1((User 1)) -->|Posted| P1((My first post))
    U1 -->|Posted| P2((Hello world!))
    U1 -->|Liked| P3((Another post))
    U2((User 2)) -->|Posted| P3
```

找朋友的朋友、权限继承路径时，节点和边是自然表达。普通关系库也能通过 JOIN 或递归查询实现，但多跳遍历可能更复杂。图数据库不是所有社交系统的默认选择。

# 工程拓展：从 API 反推 Schema（面试重点）

假设设计 Twitter，先列出访问模式，再建表，而不是先选数据库品牌。

| API | 查询 | 设计 |
|---|---|---|
| GET /users/123 | 按用户 ID | users 主键 |
| GET /users/123/posts | 按作者查最近帖子 | (user_id, created_at DESC, post_id DESC) |
| GET /posts/456/comments | 按帖子查评论 | (post_id, created_at, comment_id) |
| POST /posts/456/likes | 不允许重复点赞 | UNIQUE(user_id, post_id) |

```sql
CREATE TABLE posts (
  post_id bigint PRIMARY KEY,
  user_id bigint NOT NULL REFERENCES users(id),
  content text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX posts_author_time ON posts(user_id, created_at DESC, post_id DESC);
```

为什么最后还加 post_id？两个帖子可能同一毫秒创建，用它打破平局，让 cursor pagination 有稳定顺序。索引与 API 是一套设计，不是两项独立任务。

## 反规范化的失败场景

作者改名后，更新 Users 成功，但更新 Feed 失败。不要假装两次独立写入具有原子性。可以在同一数据库事务写 Users 和 Outbox，后台 worker 发布事件，消费者按 event_id 去重并按版本更新 Feed。若旧事件迟到，不能覆盖新名字。点赞数是可重建的派生数据，Likes 才是权威关系；定期对账修复计数。

## 分片之后的关系

按 user_id 分片，用户自己的帖子容易定位，但某篇帖子下的所有评论可能来自不同用户。若评论按 post_id 分片，则查帖子评论很方便，却不方便查某个用户的全部评论。选择主要访问模式，必要时维护第二份查询视图。跨分片外键和事务不能想当然地依赖单机数据库机制。

# 面试最后一分钟

```mermaid
flowchart LR
    Access["先看 Access Patterns（访问模式）"] --> Model["建模 Entities、Relationships 和约束"]
    Model --> Normalize["默认先规范化"]
    Normalize --> Index["为关键查询建立 Index"]
    Index --> Bottleneck{"测量后仍有瓶颈？"}
    Bottleneck -->|否| Keep["保持简单"]
    Bottleneck -->|是| Scale["按需要反规范化或 Sharding"]
```

> I would start with the access patterns and model entities, relationships, and invariants in PostgreSQL. I would add indexes for the critical queries, then denormalize or shard only when the workload justifies the additional complexity.

自测：为什么订单价格要保留快照？为什么 Likes 需要复合唯一约束？为什么按 user_id 分片不能自动优化所有查询？答案分别是历史事实、并发正确性、访问模式不同。
