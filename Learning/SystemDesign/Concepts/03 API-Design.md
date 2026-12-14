# API Design：从零理解到 Senior SDE 面试

学习路线：先理解接口，再理解失败、状态、安全与性能。正文保留你的学习笔记，新增的深入讲解标为「工程拓展」。所有业务数字均为教学示例。

# 一、 以后看到任何系统设计题，先想：

1. API
2. Load Balancer
3. Service
4. Cache
5. Database
6. Message Queue
7. Storage
8. Monitoring

这八步基本覆盖了大多数System Design面试。

| 先看什么 | 要回答的问题 | 例子 |
| --- | --- | --- |
| API（接口） | 客户端如何表达需求？ | 手机 App 如何提交一笔订单？ |
| Load Balancer / Service | 请求由谁接收、处理？ | 哪台服务实例来处理这次下单？ |
| Cache / Database | 如何快速读取并可靠保存数据？ | 活动列表能否缓存？订单存在哪里？ |
| Queue / Storage / Monitoring | 如何处理异步任务、文件和运行状况？ | 付款后发邮件、存图片、监控错误率 |

这是一张讨论时的检查清单，不代表所有题目都必须照这个固定顺序实现。

# 二、什么是API？

API就是：

别人和你的程序交流的方法。

比如：

美团：

点击：

订餐

实际上后台发送：

POST /orders

服务器收到：

用户ID
餐馆ID
菜品
数量

然后创建订单。

API就是：

客户端和服务器说话的语言。

可以把 API 想成餐厅点餐窗口的菜单和点单规则：顾客按规则提交“我要两份套餐”，后厨才知道要做什么；调用方不需要知道服务器内部怎么处理。

## API 选型地图

这张图先问调用者是谁：内部服务可考虑 RPC；外部客户端如果需要灵活取字段，可考虑 GraphQL，否则 REST 是常见起点。图中跨页的分支在 PDF 打印时被截断，下面用完整逻辑补充：

```mermaid
flowchart TD
 A[谁调用 API] --> B[外部客户端]
 A --> C[内部服务]
 B --> D{是否需要灵活选择字段}
 D -->|是| E[GraphQL]
 D -->|否| F[REST]
 C --> G[gRPC 或 HTTP API]
```

如果需求是实时推送，还要单独考虑 SSE 或 WebSocket；这不是 REST 与 GraphQL 的二选一。

# 三、REST API（最常用）

面试：

多数普通资源型 API 面试可以先考虑 REST。

你可以直接说：

I'll use REST APIs.

但仍需要结合需求解释选择。

REST思想

不要想：

我要设计：

buyTicket()
cancelTicket()

而是想：

系统里面有什么东西（Resource）：

Event
Ticket
Booking
User

然后操作这些资源。

例如：

获取所有活动：

GET /events

获取某个活动：

GET /events/123

创建订单：

POST /events/123/bookings

查看订单：

GET /bookings/999

这就是REST。

# 四、HTTP Method（重点）

这个面试特别喜欢问。

记忆方法：HTTP Method（方法）说明“想对资源做什么”，Path（路径）说明“对哪个资源做”。例如 `DELETE /orders/100` 是删除 100 号订单。

GET

获取数据。

比如：

GET /users/123

意思：

把123用户信息给我。

不会修改数据库。

POST

创建数据。

比如：

POST /orders

创建一个订单。

如果发送两次：

可能生成两个订单。

所以：

POST 在 HTTP 方法语义上不保证幂等。

例如客户端下单后没收到响应而重试，服务器可能创建两笔订单。支付、预约等不能重复执行的场景，常用幂等键（Idempotency Key）让同一次逻辑请求的重试复用结果；它是实现层面的保护，不会让 POST 在协议定义上自动变成幂等。

PUT

整个替换。

例如：

原来：

{
name: Eva
age:31
}

PUT：

{
name: Eva
age:32
}

整个对象替换。

重复发100次：

结果还是：

age=32

所以PUT是idempotent。

PATCH

局部修改。

比如：

只改邮箱：

PATCH /users/123

{
email:"abc@gmail.com"
}

不用传整个User。

DELETE

删除。

`DELETE /orders/100` 第一次删除后，重复请求可能返回 404，但资源最终仍是已删除状态，因此 DELETE 是 idempotent。

| Method | 作用   |
| ------ | ---- |
| GET    | 查    |
| POST   | 创建   |
| PUT    | 整体更新 |
| PATCH  | 局部更新 |
| DELETE | 删除   |


### Idempotent（幂等性）= 一个操作执行1次和执行100次，最终结果一样。

幂等（Idempotent）表示一个操作执行多次，最终效果与执行一次相同。网络请求可能因超时而重试，因此幂等性很重要：它能避免重试意外造成重复副作用。

| HTTP Method | Idempotent? | 原因          |
| ----------- | ----------- | ----------- |
| GET         | ✅           | 只查询         |
| PUT         | ✅           | 重复覆盖结果一样    |
| DELETE      | ✅           | 删一次和删100次一样 |
| POST        | ❌           | 重复创建多个资源    |
| PATCH       | ⚠️          | 取决于实现       |

幂等关注的是“重复执行后的最终效果”，不保证每次响应内容相同。比如删除一个已删除的订单，第二次可能返回 404，但资源最终仍是已删除状态。GET 通常也应是安全的（safe），即读取数据而不改变业务状态。


## 工程拓展：幂等键不是一把万能锁

想象你在售票窗口交了钱，工作人员已经出票，但广播坏了，你没听见确认。你再次排队时，应该出示原来的业务流水号，而不是重新买票。

```http
POST /events/123/bookings
Idempotency-Key: booking-abc
Content-Type: application/json

{"seatId":"A12"}
```

第一次请求创建 booking 999，响应丢失。第二次带同一个 key，服务端返回 booking 999，而不是创建 1000。真正困难的是两次请求同时到达：如果两个服务都先查 key、发现不存在，再分别写订单，就仍然会重复。

解决：数据库对 `(tenant_id, user_id, operation, key)` 建唯一约束，原子地认领操作；记录请求摘要、状态和结果。同 key 不同请求内容应拒绝。订单和幂等记录尽可能在同一个事务中提交。若支付在外部服务，需把稳定的支付幂等键传下去，并通过状态查询或对账处理未知结果；本地事务不能覆盖外部支付。

| 情况 | 行为 |
|---|---|
| 新 key | 原子认领并执行 |
| 相同 key，处理中 | 返回处理中状态或等待已有操作 |
| 相同 key，已完成 | 返回原结果 |
| 相同 key，不同 payload | 拒绝冲突 |

幂等也不等于库存并发控制：两个人用不同 key 买同一张票，仍需要库存事务、条件更新或唯一约束。

> I would make retries safe with an idempotency key and enforce seat uniqueness separately.

# 五、Path Parameter 和 Query Parameter

这是很多人容易混。

Path Parameter

表示：

必须有。

比如：

GET /events/123

123必须有。

否则不知道查谁。

Query Parameter

表示：

可以有，可以没有。

例如：

GET /events?city=Seattle

或者：

GET /events?city=Seattle&type=music

或者：

GET /events

都可以。

所以：

Path：

指定资源或资源层级；已定义的路径参数通常必填。

Query：

常用于过滤、排序、分页和选项，也可能是必填参数。

一个经典例子：

POST /events/123/bookings?notify=true

Body：

{
  "tickets":2,
  "payment":"credit card"
}

这里：

Path：

123（必须）

Query：

是否通知（可选）

Body：

真正的数据

日常类比：Path 像收件地址中的门牌号（指定具体资源），Query 像搜索筛选条件（可以不填），Body 像要寄出的包裹内容（创建或修改所需的数据）。

# 六、Request Body

复杂数据放Body。

例如：

买票：

{
    "ticketType":"VIP",
    "count":2,
    "payment":"Visa"
}

不要写：

/book?ticket=vip&count=2&payment=visa

太乱。

# 七、返回值（Response）

两个部分：

Status Code

最常见：

200 OK

成功。

201 Created

创建成功。

400 Bad Request

用户参数错。

401 Unauthorized

没登录。

404 Not Found

找不到。

500 Internal Server Error

服务器炸了。

面试知道这些就够了。

常见补充：403 Forbidden 表示已识别调用者但没有权限；401 Unauthorized 通常表示身份凭证缺失或无效。设计接口时还要避免把内部错误细节直接放进响应。

# 八、为什么要分页（Pagination）

#### Offset Pagination

假设数据库：

1000万个视频。

不能：

GET /videos

全部返回。

手机直接卡死。

所以：

GET /videos?page=1&limit=20

第一页20个。

第二页：GET /videos?page=2&limit=20 这叫分页。

#### 更高级：Cursor Pagination：

第一次：`GET /videos?limit=20`，响应带 `next_cursor=abc123`；下一页请求 `GET /videos?cursor=abc123`，从上次的位置继续。

Offset Pagination：告诉数据库"跳过多少条"。Cursor Pagination：告诉数据库"从我上次看到的位置继续"。

Offset Pagination（偏移分页）实现简单，但数据量很大时可能变慢；如果分页过程中插入或删除记录，也可能出现数据不一致。Cursor Pagination（游标分页）使用稳定的引用（例如 ID 或时间戳）从上次看到的位置继续，通常更适合大数据集和实时信息流、无限滚动，也能减少重复或漏项。

日常例子：Offset 像说“从队伍第 100 位开始给我 20 个”；前面有人插队或离开时，下一页可能重复或漏掉。Cursor 像记下“我看到订单号 8”，下次从这个位置之后继续。Cursor 需要基于稳定排序键；如果业务要求整个分页过程看到同一时刻的数据，还需要额外的一致性或快照设计。

#### Cursor Pagination：Cursor 存储在哪里？

Cursor 通常由客户端保存并在下一页请求时带回，服务器不必为每个用户保存分页 Session。以按 ID 倒序的帖子为例：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as API 服务器
    participant DB as 数据库
    C->>S: GET /posts?limit=3
    S->>DB: 查询 ID 倒序的 3 条记录
    DB-->>S: [10, 9, 8]
    S-->>C: 返回帖子和 next_cursor=8
    Note over C: 保存 cursor=8
    C->>S: GET /posts?cursor=8&limit=3
    S->>DB: 查询 id 小于 8 的后续记录
    DB-->>S: [7, 6, 5]
    S-->>C: 返回帖子和 next_cursor=5
```

第二页可用 Keyset 查询：

```sql
SELECT *
FROM Posts
WHERE id < 8
ORDER BY id DESC
LIMIT 3;
```

这就是 Stateless（无状态设计）：客户端保存并带回 Cursor，服务器解析后查询并返回新的 Cursor，不必记住每个用户的进度。这有利于横向扩展；生产环境中 Cursor 也可以是不透明或签名过的字符串，避免客户端构造无效位置。

无状态的意思是服务器不需要记住“这个客户端上一次停在哪里”，不是说请求完全没有状态信息：客户端仍需保存并带回 Cursor。生产环境中 Cursor 也可以是不透明或签名过的字符串，避免客户端随意构造无效位置。


## 工程拓展：游标为什么需要复合排序键？

假设帖子按时间倒序，三条帖子恰好都在 10:00:00 创建。如果 cursor 只记录时间，下一页用 `created_at < cursor_time`，同一秒剩下的帖子就被跳过了。解决办法是用 `(created_at, id)` 作为稳定的排序位置。

```sql
SELECT * FROM posts
WHERE tenant_id = :tenant
  AND (created_at, id) < (:last_time, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

如果每页要 20 条，查 21 条即可判断是否还有下一页。索引可考虑 `(tenant_id, created_at DESC, id DESC)`。Cursor 可以编码最后一条记录的时间、ID、筛选条件摘要和版本，再签名防篡改。它不是数据库连接，也不是服务器内存中的指针。删除旧记录后仍可按排序位置继续。排序字段若会变化，仍可能出现漏项或重复；严格快照需要额外设计。

Offset 像从队伍头数到第 100 万个人；Keyset 像拿着上次的编号直接查目录。前者支持直接跳页，后者通常更适合无限滚动。限制 `limit`，避免客户端一次取百万条。

# 九、JWT（系统设计高频）

JWT = JSON Web Token。

你可以把它理解成：服务器发给用户的一张“临时通行证”。

用户登录成功后，服务器给他一张通行证。以后用户每次访问系统，都带着这张通行证。服务器看一眼，就知道：你是谁、你有没有权限、通行证有没有过期。

可以把它想成带防伪印章的临时门票：门票上的内容可读，印章用来验证内容没有被修改；它不是把信息锁起来的加密盒子。

### 1. JWT解决什么问题？

没有JWT时：

用户每次请求：

GET /orders/123

服务器都要去数据库查：

这个用户是谁？
他登录了吗？
他的角色是什么？
他能不能看这个订单？

如果流量很大，每次都查数据库，压力很大。

**JWT的思想是：登录时查一次，之后把用户身份信息放进一个签名过的token里。**

以后请求带token，服务器验证token就行。

### 2. JWT长什么样？

一个JWT通常长这样：xxxxx.yyyyy.zzzzz

它有三段，用点号分开：Header.Payload.Signature

也就是：头部.内容.签名

### 3. 第一段：Header

Header说明：这个token是什么类型，用什么算法签名。

例如：

{
  "alg": "HS256",
  "typ": "JWT"
}

意思：

我是JWT
我用HS256算法签名

### 4. 第二段：Payload

Payload是真正的信息。

例如你说的：

{
  "userId": 123,
  "role": "customer",
  "exp": 1893456000
}

这表示：

用户ID：123
角色：customer
过期时间：Unix 时间戳（以秒为单位）

这个payload会被编码进JWT里。

注意：

Payload只是编码，不是加密。

所以任何人拿到JWT，都可以解码看到里面内容。

因此JWT里不要放：

密码
SSN
银行卡号
敏感隐私

JWT 的 Signature（签名）验证完整性和来源，不会隐藏 Payload。使用 JWT 时还应校验允许的签名算法、过期时间以及系统要求的其他声明，不能只解码后就信任内容。

### 5. 第三段：Signature

这是最关键的。

Signature可以理解成：

服务器盖的防伪章。

服务器用一个secret key签名：

Header + Payload + Secret --> Signature

用户可以看到JWT内容，但没有secret key，不能伪造合法签名。

### 6. 为什么用户不能自己改role？

比如用户拿到JWT：

{
  "userId": 123,
  "role": "customer"
}

他想改成：

{
  "userId": 123,
  "role": "admin"
}

表面上可以改Payload。

但是一改，Signature就对不上了。

服务器验证时发现：

内容被篡改

直接拒绝。

所以JWT不是靠“别人看不懂”来安全，而是靠：

签名验证内容有没有被改过。

### 7. 请求时为什么写 Bearer？

用户以后请求API时：

Authorization: Bearer xxxxx.yyyyy.zzzzz

Bearer的意思是：

持有这个token的人，就是这个token代表的身份。

像拿着门禁卡刷门。

服务器收到请求后：

取出JWT
验证Signature
检查exp有没有过期
读取userId和role
判断有没有权限

### 8. 一个完整流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as Auth 服务
    participant API as Order API
    participant DB as 数据库
    C->>A: POST /login（email、password）
    A->>DB: 验证用户凭证
    DB-->>A: userId=123，role=customer
    A-->>C: 签发 JWT（userId、role、exp）
    C->>API: GET /orders/888 + Bearer Token
    API->>API: 验证签名和 exp，读取 claims
    API->>DB: 查询订单及其所属用户
    DB-->>API: 订单和 owner ID
    API->>API: 检查 owner ID 是否为 userId=123
    alt 有权访问
        API-->>C: 200 OK + 订单
    else 无权访问
        API-->>C: 403 Forbidden
    end
```

### 9. JWT不是完全不查数据库

你前面说：

不需要每次查数据库。

这句话大体对，但要稍微精确一点：

JWT让服务器不需要每次查数据库来确认“用户是谁、是否登录、角色是什么”。

但是有些业务还是要查数据库：

例如：

订单888是不是属于这个用户？
这个账号有没有被封？
权限刚刚有没有被管理员撤销？

这些可能仍然要查数据库或缓存。

### 10. JWT的优点
优点1：无状态

服务器不需要保存session。

持有可信验证密钥并检查必要 claims，就能验证 JWT；非对称签名通常使用公钥验签。

这对分布式系统很好。

例如：

API Server 1
API Server 2
API Server 3

用户请求打到任何一台机器，都能验证JWT。

优点2：适合微服务

例如，请求可从 API Gateway 转发到业务服务，再调用下游服务：

```mermaid
flowchart LR
    G[API Gateway] --> O[Order Service]
    O --> P[Payment Service]
```

每个服务都可以验证JWT，知道用户是谁。

不用都去查session数据库。

优点3：减少数据库压力

身份信息在token里。

不需要每次登录态验证都查DB。

### 11. JWT的缺点

最大缺点：

一旦发出去，在过期前很难主动作废。

例如用户被封号。

但他的JWT还有1小时才过期。

如果系统只看JWT，他这1小时还可能继续访问。

解决方法：

1. JWT设置短过期时间
2. Refresh Token续期
3. 黑名单/撤销列表放Redis
4. 关键操作重新查权限
12. Access Token 和 Refresh Token

真实系统通常同时使用短期 Access Token（例如 15 分钟）和较长期的 Refresh Token（例如 7 天或 30 天）；Access Token 过期后，用 Refresh Token 换取新的 Access Token：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as Auth 服务
    participant API as 业务 API
    C->>A: 登录
    A-->>C: Access Token + Refresh Token
    C->>API: 请求时携带 Access Token
    API-->>C: Token 过期
    C->>A: 使用 Refresh Token 续期
    A-->>C: 新的 Access Token
```

较短的 Access Token 有助于限制泄露后的风险窗口。

### 13. 和Session有什么区别？

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as API 服务器
    participant Store as Session Store
    alt Session
        C->>S: 请求 + Session ID
        S->>Store: 查询 sessionId 对应的用户
        Store-->>S: 返回用户状态
    else JWT
        C->>S: 请求 + Bearer Token
        S->>S: 验证签名和过期时间，读取 claims
    end
    S-->>C: 返回请求结果
```

Session 易于撤销，但服务端需要保存状态；JWT 便于分布式验证，但提前撤销更麻烦。

| 比较项 | Session | JWT |
| --- | --- | --- |
| 服务端保存什么 | `sessionId -> userId` 等会话状态 | 通常不保存每个 Token 的会话状态 |
| 客户端携带什么 | Session ID | 签名后的 Token |
| 撤销便利性 | 删除服务端 Session 通常就能撤销 | 已签发 Token 通常要等过期，或借助撤销列表等机制 |
| 常见权衡 | 需要共享/管理 Session Store | 便于分布式验证，但 Token 泄露和提前撤销要谨慎处理 |

### 14. 面试怎么说？

JWT（JSON Web Token）是用户登录后签发的带签名令牌，通常包含 `userId`、`role` 和过期时间等声明（claims）。客户端在 `Authorization` Header 中以 Bearer Token 的形式发送；服务器验证签名和有效期后，再使用这些声明进行身份认证（authentication）和权限判断（authorization）。JWT 的优点是无状态，通常不必为每个请求查询数据库；但它应设置较短的有效期，也不能存放敏感信息，因为 Payload 只是编码，并未加密。

中文就是：

JWT是登录后服务器发的一个带签名的token，里面有userId、role、过期时间。客户端每次请求放在Authorization Bearer里。服务器验证签名和过期时间后，就知道用户是谁、有没有权限。它的好处是无状态、适合分布式；缺点是过期前不好撤销，所以通常要短过期时间配refresh token。

### 所以很多现代互联网系统都遵循一个重要设计思想：能让客户端带状态，就不要让服务器保存状态（Stateless Design）。这也是微服务和云原生架构特别推崇的设计理念。

| JWT        | Cursor     |
| ---------- | ---------- |
| 服务器生成      | 服务器生成      |
| 客户端保存      | 客户端保存      |
| 客户端下次带回来   | 客户端下次带回来   |
| 服务器解析      | 服务器解析      |
| 服务器通常不保存状态 | 服务器通常不保存状态 |


## 工程拓展：JWT 的安全边界

认证（Authentication）像门卫检查你是谁；授权（Authorization）像老师检查你能不能进入某个教室。合法 JWT 只能证明可信签发者给出了这些声明，不能证明你有权访问任何订单。

例如 Alice 持有合法 token，请求 `GET /orders/888`，但订单属于 Bob。服务端必须检查订单 owner 或租户权限，不能相信 URL 或 body 里传来的 userId。这是常见的对象级授权漏洞（BOLA）。

验签时检查可信 issuer、目标 audience、过期时间、允许的算法及必要声明。HS256 使用共享秘密；RS256 等非对称方案由认证服务用私钥签发，业务服务用公钥验签，避免每个业务服务都持有签发能力。密钥轮换时可使用可信 JWKS 和 key ID。Bearer token 被盗后可能被冒用，因此需要 HTTPS、避免日志记录 token、合理存储与短有效期。Refresh Token 也需要安全保存、轮换及撤销策略。

**记住：签名不是加密；验签不是授权；无状态不是没有数据库。**

# 十、什么是 API Key？

API Key 是系统设计里面一个特别容易和 JWT 混淆的概念。其实你可以这样记：

JWT 常用来携带用户身份声明，也可以代表服务身份。

API Key 常用来识别应用或项目，像程序的工作证。

我用大白话给你讲。

API Key 本质上就是：

一串很长很随机的密码，用来证明"这个程序是谁"。

现实例子：自动售货机的补货程序调用仓库 API 时，可以出示 API Key 表明“我是某个合作应用”；它通常识别调用方或项目，不等于某个终端用户完成了登录。

例如：

sk_live_abc123def456xyz789

看到：

sk_live

很多人会想到Stripe。

Stripe、OpenAI、AWS 都大量使用 API Key。

### 为什么需要 API Key？

假设你开发了一个天气API。

别人可以调用：

GET /weather?city=Seattle

如果任何人都能调用：

可能一分钟打100万次。

服务器就崩了。

所以：

你要求：

Authorization: Bearer sk_live_abc123def456

服务器收到：

看看这个API Key是谁的。

如果合法：

允许访问。

### API Key 的完整工作流程
```mermaid
sequenceDiagram
    participant A as 管理员
    participant K as API Key 服务
    participant DB as 数据库
    participant C as 客户程序
    participant API as Weather API
    A->>K: 为 Company A 创建 Key
    K->>DB: 保存 Key、权限和 rate limit
    K-->>A: 返回 sk_live_abc123
    C->>API: GET /weather + Bearer Key
    API->>DB: 查找 Key 并检查权限、额度
    DB-->>API: Company A，1000/min
    alt Key 有效且未超额
        API-->>C: 允许访问
    else Key 无效或超额
        API-->>C: 拒绝请求
    end
```

服务器可通过数据库或缓存查找 Key：

```sql
SELECT *
FROM ApiKeys
WHERE key_digest = :digest;
```

### API Key一般存什么？

数据库通常保存 `id`、`key_digest`（密钥摘要）、`client_name`、`permissions`、`rate_limit`、`created_at` 和 `expired_at`。

例如：

API Key	权限
sk_123	只读
sk_456	读写
sk_789	管理员
五、为什么说API Key像程序的密码？

例如：

Google Maps API。

你的网站：

需要地图。

后台代码：

GoogleMapsAPI(
    api_key=
    "sk_live_abc123"
)

Google收到：

知道：

这是Eva的网站。

允许调用。

一天最多10000次。

不是人在登录。

而是程序在登录。

### 为什么适合Server-to-Server？

例如：

Ticketmaster 的 Booking Service 可携带 API Key 调用 Payment Service：

```mermaid
sequenceDiagram
    participant B as Booking Service
    participant P as Payment Service
    B->>P: POST /payment + Bearer API Key
    P-->>B: 验证调用方并返回结果
```

带：

Authorization:
Bearer sk_live_abc123

Payment Service：

知道：

这是Booking Service。

持有有效凭证，但凭证也可能被盗，所以仍需检查权限。

两个服务都是自己家的。

控制双方。

API Key特别简单。

### 第三方开发者为什么用API Key？

假设：

你开放平台。

别人开发App。

例如：

OpenAI。

开发者：

client = OpenAI(
    api_key=
    "sk-xxxxx"
)

以后：

client.chat.completions.create(...)

OpenAI知道：

哪个开发者

用了多少Token

该收费多少钱

都是根据API Key。

### 为什么API Key通常查数据库？

JWT 通常包含 `userId`、`role`、`exp` 等 claims，服务器验签即可读取；API Key（例如 `sk_live_abc123`）本身不说明调用方、权限或额度，因此通常要查数据库或 Redis。完整流程和查询示例见上文。

| 凭证 | 常见代表 | 典型验证方式 | 需要注意 |
| --- | --- | --- | --- |
| JWT（JSON Web Token） | 用户身份和声明 | 验证签名、有效期及必要声明 | Payload 可读；撤销需要额外机制 |
| API Key | 应用、项目或调用方 | 查数据库/缓存中的密钥记录、权限和额度 | 应视为秘密，设置权限范围、限流、轮换和过期策略 |


## 工程拓展：API Key 的生命周期

把 Key 想成仓库外包公司的门卡。每个合作伙伴有独立门卡，门卡只允许进入指定仓库。丢失时撤销旧卡，换新卡，而不是给所有合作伙伴同一张万能卡。

生产环境可保存 key ID 与高熵秘密的摘要，发放时只展示一次完整秘密；验证时按 ID 找记录并比较摘要。设置 scope、过期、额度、轮换和审计。不要把长期秘密放进公开前端代码、URL 或日志。公开客户端的标识型 key 不应被当成真正的秘密凭证。内部服务也可以使用短期 workload identity、OAuth client credentials 或 mTLS，而非长期共享 key。

# 十一、什么时候用GraphQL？

REST：

GET /user/123

固定返回：

name
age
email
address
phone
...

手机可能只要：

name
age

GraphQL：

客户端自己决定：

{
 user{
   name
   age
 }
}

服务器只返回：

name
age

优点：避免多拿数据。

但是复杂。

所以面试：默认REST。

除非面试官说：mobile和web需求不同， flexible fetching， over-fetching， 再提GraphQL。

日常例子：手机首页只需要用户头像和名字，REST 的固定响应可能还带回地址、电话等暂时用不到的字段（over-fetching）；GraphQL 可以由客户端只请求需要的字段。不过字段选择越灵活，服务端越要控制查询复杂度和访问成本。

### GraphQL的N+1查询问题

GraphQL 允许客户端自由遍历对象之间的关系，例如：

query {
  events {
    name
    venue {
      venue_name
    }
  }
}

许多 GraphQL 框架会为每个字段单独调用 Resolver。如果每个 Event 都单独查询对应的 Venue，就会出现 N+1 次数据库查询。

假设数据库：

Event Table
event_id	name	venue_id
1	Taylor Concert	10
2	NBA Game	20
3	Opera	30

Venue Table
venue_id	venue_name
10	Seattle Arena
20	Crypto Arena
30	Lincoln Center

```mermaid
sequenceDiagram
    participant G as GraphQL API
    participant DB as 数据库
    G->>DB: 查询 Events
    DB-->>G: 返回 N 个 Events
    alt 逐条查询（N+1）
        loop N 个 Event
            G->>DB: 按 venue_id 查询 Venue
            DB-->>G: 返回 Venue
        end
        Note over G,DB: 共 1+N 次查询
    else DataLoader 批处理
        G->>G: 收集 venue_id
        G->>DB: 批量查询 Venue
        DB-->>G: 返回匹配的 Venues
        G->>G: 将结果分发给各 Resolver
        Note over G,DB: 通常共 2 次查询
    end
```

若有 100 个 Event，朴素实现会执行 `1 + 100 = 101` 次查询。JOIN 或批量查询可减少数据库往返：

```sql
SELECT *
FROM Event
JOIN Venue
ON Event.venue_id = Venue.venue_id;
```

为什么固定 REST 接口更容易提前规划查询？REST 的 ORM 实现也可能出现 N+1。

REST API 通常由后端工程师提前设计。

开发者可以直接写：

```sql
SELECT
e.name,
v.venue_name
FROM Event e
JOIN Venue v
ON e.venue_id = v.venue_id;
```

GraphQL 字段选择更灵活，也更需要通过查询规划和 batching 控制数据库访问。

#### 为什么叫Traversal（遍历关系）？

GraphQL 查询可以沿嵌套字段逐层遍历对象关系，每层的 Resolver 都可能触发查询：

```mermaid
flowchart LR
    E[Event] --> V[Venue]
    V --> O[Owner]
    O --> C[Company]
    C --> CEO[CEO]
```

#### 什么是 Resolver？

GraphQL最核心概念。GraphQL 中，每个字段通常都有对应的 Resolver。

例如：

event{
    venue
}

后台：

def resolveVenue(event):
    return db.query(
        "select * from venue where id=?",
        event.venueId
    )

如果 100 个 Event 都需要场馆，这个 Resolver 可能调用 100 次，再加上查询 Events 的一次请求，形成 N+1。

#### 如何解决 N+1？

最常见的方法是 DataLoader（Batching）：先收集多个 `venue_id`，再批量查询并把结果交还给 Resolver。

```sql
SELECT *
FROM Venue
WHERE venue_id IN (10, 20, 30, 40);
```

例如 Agent Observability 平台查询 Agent 的租户信息时，也可先收集 tenant IDs，再批量读取：

```graphql
agents {
    name
    tenant {
        reputation
    }
}
```

## 工程拓展：DataLoader 到底怎么把 101 次查询变成 2 次？

想象 100 个学生都需要查自己的班主任。每人单独跑办公室一次很浪费；班长先收集班级编号，去办公室一次拿回所有班主任名单，再发给对应学生。

```python
# 教学伪代码：一个请求范围内的批量加载器
async def batch_load_venues(ids):
    rows = await db.fetch_venues(ids)
    by_id = {row.id: row for row in rows}
    return [by_id.get(i) for i in ids]
```

DataLoader 收集同一批 resolver 的 ID，去重、批量读取，并按原顺序返回结果。100 个 event 即使只有 3 个不同 venue，也只需查询这 3 个 ID。通常 loader 应限制在单次请求或正确的授权上下文内，不能把不同租户的结果混在一起。多层嵌套可能需要多轮 batching，并不保证所有查询永远只需两次。

客户端还可能请求 `events → venue → events → venue`，让查询规模爆炸。限制深度、字段成本、分页大小、超时和总查询预算。每个 resolver 都要遵守权限约束。REST 也可以有 N+1；GraphQL 的灵活性只是让这个问题更容易出现。

# 十一（续）、什么时候用 gRPC？

内部服务之间可以用 gRPC 调用：

```mermaid
sequenceDiagram
    participant B as Booking Service
    participant P as Payment Service
    participant I as Inventory Service
    B->>P: gRPC：处理付款
    P-->>B: 返回付款结果
    B->>I: gRPC：预留库存
    I-->>B: 返回预留结果
```

大家自己人。

要求：

快
高性能
类型安全

就用gRPC。

所以很多大厂：

外部：
REST

内部：
gRPC

这是非常经典的架构。

| 接口方式 | 常见用途 | 取舍 |
| --- | --- | --- |
| REST（通常使用 JSON/HTTP） | 面向浏览器、移动端或公开 API | 易理解、工具支持广；接口响应通常由服务端定义 |
| GraphQL | 客户端需要灵活选择字段或组合关系 | 减少多余字段请求；需防范复杂查询和 N+1 |
| gRPC | 内部服务间高性能、类型明确的通信 | 使用 Protocol Buffers 等契约；浏览器/普通 HTTP 调试体验与 REST 不同 |

## 工程拓展：gRPC 的契约和四种通信模式

Protobuf 像双方约定好的表格：字段 1 永远代表订单号，字段 2 代表金额。双方由同一份契约生成代码，不需要猜 JSON 中字段类型。

```proto
syntax = "proto3";
service BookingService {
  rpc GetBooking(GetBookingRequest) returns (Booking);
  rpc WatchBooking(GetBookingRequest) returns (stream Booking);
}
message GetBookingRequest { string booking_id = 1; }
message Booking { string id = 1; string status = 2; }
```

| 模式 | 例子 |
|---|---|
| Unary | 查询一次订单，返回一次结果 |
| Server streaming | 发送一次 prompt，持续收到 token |
| Client streaming | 分批上传数据，最后返回汇总 |
| Bidirectional streaming | 双方持续发送事件 |

远程调用不像本地函数：可能超时、部分成功或返回未知结果。设置 deadline，传播取消，只重试适合重试的操作。Protobuf 演进时不要重用已删除字段编号。gRPC 通常使用 HTTP/2 和紧凑编码，但不保证任何场景都比 REST 快。

# 十二、真正系统设计面试API部分怎么答？

例如：

设计Ticketmaster。

你可以30秒说：

REST API

GET /events
GET /events/{id}

POST /events/{id}/bookings

GET /bookings/{id}

JWT Authentication

Pagination for event listing

然后赶紧进入：

Load Balancer
Cache
Database
Sharding
Queue
Microservice

因为真正的大头在那里。

API 面试速记：先列核心资源和几个关键端点，再说明方法语义、分页、身份验证和错误响应；最后按客户端需求选择 REST、GraphQL 或 gRPC。细节以题目为准，不需要把 API 部分讲成整场设计的全部。

# 十三、工程拓展：生产 API 的其他重点

## 1. Filtering、Sorting 与查询成本

买票时用户可能只看 Seattle 的音乐活动，按日期升序排列：

```http
GET /events?city=Seattle&type=music&sort=start_time&limit=20
```

过滤是决定哪些记录符合要求，排序是决定先看哪条，分页是决定这次拿多少。服务端需要校验城市、类型、排序字段和 limit，使用参数化 SQL，避免把用户字符串直接拼入 SQL。常见查询可以建立匹配的复合索引；不应为了支持任意组合就无限增加索引，因为每个索引也增加写入成本。

## 2. 错误响应：让程序知道下一步怎么做

售票失败可能是没登录、没权限、票卖完了或服务器暂时不可用。不能都返回 200 加一句“失败”。

| 状态码 | 例子 | 客户端动作 |
|---|---|---|
| 400 | 数量为负数 | 修正输入 |
| 401 | Token 失效 | 重新认证或刷新 |
| 403 | 访问别人的订单 | 停止操作 |
| 404 | 资源不存在 | 提示找不到 |
| 409 | 座位已经售出 | 重新选座 |
| 429 | 请求太频繁 | 按 Retry-After 等待（若提供） |
| 503 | 服务暂时不可用 | 有限退避重试，确保操作安全 |

```json
{"error":{"code":"SEAT_UNAVAILABLE","message":"Please choose another seat","requestId":"req-123"}}
```

code 给程序判断，message 给人阅读，requestId 帮工程师查日志。不要返回数据库堆栈、秘密或其他用户资料。

## 3. Versioning：旧手机不升级怎么办？

假设 v1 返回 `price: 20`，旧客户端认为单位是美元。新版本直接改成 `price: 2000`（美分），旧客户端就显示 $2000。这是 breaking change。可以保留 `/v1/events`，新接口 `/v2/events` 明确金额单位。新增可选字段通常更容易兼容，但仍需检查客户端是否严格解析。版本也可以放 header；路径版本更直观。逐步迁移、监控旧版本流量、公布弃用计划。

## 4. RBAC 与租户隔离

RBAC（Role-Based Access Control）是把权限分给角色，再把角色分给用户。学校里学生能看自己的成绩，老师能改自己班的成绩，管理员能管理账号。角色不等于无限权限：老师也不能修改别的学校的成绩。

```text
User → Role → Permissions
                  + Resource ownership / tenant boundary
```

每次读取或修改都检查当前主体是否有权操作该对象。数据库查询可同时带 `tenant_id` 和资源 ID，缓存 key 也必须隔离租户。API Gateway 验证身份后，业务服务仍负责资源级授权。默认拒绝，明确开放公共接口。

## 5. Rate Limiting：为什么不能只检查登录？

一个合法用户也可能每秒请求一万次。像餐厅限制每个人一次最多订十份，防止一个人把所有资源占完。按 user、API key、IP 或 endpoint 限制；IP 可能被多人共享，所以不能只靠 IP。

Token Bucket 例子：桶容量 10，每秒补 2 个 token，每次请求花 1 个。用户可瞬间发 10 次，随后长期平均约 2 次/秒。没 token 返回 429。多台 Gateway 可用共享 Redis 原子更新计数，或分配本地额度；前者有网络成本，后者可能允许短时超额。限流不等于并发限制：一个请求占 GPU 30 秒，即使每秒只来一个，也可能堆积很多工作。

## 6. 九个 API 设计习惯

资源化命名、统一字段和响应格式、遵守 HTTP 语义、无状态请求、安全重试、分页与上限、默认安全、兼容演进、可操作错误。面试不需要背九条，要在设计中展示它们。

# 十四、完整练习：设计 Ticketmaster API

用户先浏览活动，再查看座位，提交预订，最后查询结果。可以用以下接口串起整个过程：

| Endpoint | 关键考虑 |
|---|---|
| GET /events?city=Seattle&limit=20 | 分页、过滤、缓存 |
| GET /events/123 | 活动详情 |
| GET /events/123/seats | 座位状态可能变化 |
| POST /events/123/bookings | JWT、幂等键、库存并发控制 |
| GET /bookings/999 | 验证所有权 |
| POST /bookings/999/cancellations | 取消业务记录、重复取消安全 |

```mermaid
sequenceDiagram
 participant C as App
 participant G as Gateway
 participant B as Booking Service
 participant D as DB
 C->>G: POST booking + JWT + Idempotency-Key
 G->>G: 验证凭证和限流
 G->>B: 转发请求
 B->>D: 原子认领 key 并预留座位
 D-->>B: Booking 999
 B-->>C: 201 Created 或 202 Accepted
```

如果付款需要异步完成，可以返回 202 和 booking ID，客户端之后查询状态。座位是否真的属于用户，要以库存事务结果为准，不能以缓存中的可用状态为准。

# 十五、面试自测与速记

| 追问 | 应该想到什么 |
|---|---|
| POST 超时能重试吗？ | 同一业务 key、原子去重、外部副作用对账 |
| 两人抢同一座位？ | 幂等键不够，需要库存并发控制 |
| Cursor 放在哪里？ | 客户端保存，服务端解析并校验 |
| JWT 能否被用户修改？ | 可以改字节，但合法签名验证会失败 |
| JWT 有效就能读任何订单？ | 不行，必须资源级授权 |
| GraphQL 查询 100 个 venue？ | N+1，批量读取，限制查询成本 |
| gRPC 调用超时？ | 不知道是否已执行，deadline 与安全重试 |
| 旧客户端不升级？ | 兼容演进或版本化 |

英文面试模板：

> I would start with resource-oriented REST APIs. Collection endpoints support cursor-based pagination and bounded page sizes. I would authenticate callers and enforce resource-level authorization. Booking requests carry an idempotency key so retries do not create duplicate bookings. Inventory concurrency is handled separately. Errors use consistent status codes and machine-readable error codes.

**最终心法：API 是契约；Method 表达动作，Path 定位资源，Query 控制查询，Body 携带数据，Header 携带凭证和控制信息。分页控制规模，幂等保护重试，授权保护数据，限流保护系统。**
