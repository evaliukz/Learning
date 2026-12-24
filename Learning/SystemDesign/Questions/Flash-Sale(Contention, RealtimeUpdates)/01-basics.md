# 01｜把“我抢到了”拆成看、留、买

[学习地图](README.md) · [下一章](02-contention.md)

## 1 · 先看规模，为什么这题和普通网店不同？

中午十二点，一千万人争抢同一款限量运动鞋，只有一万双。假设每人最多买一双，即使每双都卖掉，最终也只能满足 **0.1%** 的参与者。系统还得照顾另外 99.9% 的人，给他们合理的排队体验和可信的结果。

![一千个小方格每格代表一万人，全部库存只能覆盖其中一格。示例每秒可处理一万次预留尝试，先放八千人留出余量。](images/scale.png)

图里恰好有两个“一万”。**一万双是总量，每秒一万次是处理速度。** 后一个数字是假设通过压测得到的安全处理能力。服务每秒能处理一万次尝试，也不代表每秒都能卖出一万双。

假设所有人集中在 5 秒内各点一次，平均 `10,000,000 ÷ 5 = 2,000,000` 次尝试/秒，是示例数据库安全速率的 200 倍。这个平均值还没有算一秒内的峰顶、刷新、重试和机器人。面试时说清楚假设，别把参与人数直接当成每秒请求数。

## 2 · 面试开场先问这几个问题

| 先问 | 本例采用的答案 | 换个答案，方案怎么变？ |
| --- | --- | --- |
| *Can a buyer take any available unit?* | 同一 SKU 内任意一双都可以 | 不同尺码分库存池。指定座位要锁定那一个座位 |
| *How long does a reservation last?* | 预留后 10 分钟内可发起支付 | 若必须在截止前完成扣款，需另定义判定时间和迟到成功的处理 |
| *What does fair access mean?* | 开售前已到的人随机排序，开售后加入的人排在后面 | 若要求严格按顺序拿到货，还要控制实际分配顺序 |
| *Can one person enter more than once?* | 同一场每账号一个排队位置，最多一双在手或成交 | 多件购买要在一个事务里检查数量、配额和是否允许部分成功 |

**功能需求 Functional Requirements** 有三项。顾客查看商品，活动期内为自己预留一件，在有效期内通过预留单发起购买。

**非功能需求 Non-functional Requirements** 也有三项。并发再高都不能超卖（Correctness under contention），应对开售瞬间的流量（Scalability），给按时到场的人合理机会（Fairness）。

本题先聚焦单次发售。商品搜索、全站目录、活动后台、配送、常规退换货和订单历史不展开。生产系统还要考虑合规、容灾和支付安全，这里讨论会直接影响抢购正确性的部分。

## 3 · 付款为什么不能和拿货塞进同一个事务？

想象柜台前有一千个人。第一个顾客翻钱包找卡，又拿手机做验证。收银员可以把鞋放到写着他名字的架子上，接待下一个人。如果让顾客一直攥着柜台钥匙，后面的人只能干等。

| 方法 | 可能发生什么 |
| --- | --- |
| 先收钱，再看有没有鞋 | 用户已被扣款，最后一双却给了别人 |
| 保持数据库事务不提交，等用户付完钱 | 锁和连接一直被占用，外部支付也无法随本地数据库一起回滚 |
| **先用短事务预留，再在事务外付款** | 鞋有明确的归属和到期时间，其他请求能继续，未完成的预留有办法回收 |

**Reservation（预留）就是那张有名字、有期限的纸条。** 锁只负责写好纸条时不让两个人同时写。写完交还钥匙，纸条本身还能继续生效十分钟。

```mermaid
sequenceDiagram
    actor U as 小林
    participant G as API Gateway
    participant S as Sale Service
    participant D as PostgreSQL
    U->>G: 查看限量鞋
    G->>S: GET 商品
    S->>D: 读商品、价格和开售时间
    D-->>S: 商品资料和库存提示
    S-->>U: 展示页面
    U->>G: 申请留货
    G->>S: 验证身份后转发
    S->>D: 短事务占一双并创建预留
    D-->>S: 提交成功
    S-->>U: R701，有效至 12:10
    Note over U,D: 用户填卡期间，数据库事务已经结束
```

为了便于读图，回包省略了网关中转。网关负责路由、验证登录状态和入口限流。Sale Service 负责判断业务规则。PostgreSQL 提供事务，让相关记录共同提交或回滚。稍后把等候室加到预留之前。

## 4 · 四个核心名词，外加一个可独立领取的单元

| 实体 | 可以拿在手上的东西 | 核心字段 |
| --- | --- | --- |
| Product 商品 | 商品海报，描述卖什么 | `product_id`、`price`、`sale_start`、`sale_end`，第一版还有 `inventory_count` |
| User 用户 | 会员卡，说明你是谁 | `user_id` |
| Reservation 预留 | 留货单，说明鞋暂时归谁 | `reservation_id`、`sale_id`、`unit_id`、`user_id`、`expires_at`、`status` |
| Purchase 购买记录 | 从待支付到成交的收银记录 | `purchase_id`、`reservation_id`、`amount`、`currency`、`payment_intent_id`、`status` |
| ReservationUnit 可领库存单元 | 架子上还能领的一个鞋盒编号 | `(sale_id, unit_id)`，领走后这行离开可用池 |

前四个名词足够讲通第一版。第五个是为了分散写入竞争。这里用 `sale_id=42` 唯一标识这场活动中的这一款规格，商品号 `shoe-123`。多尺码或多次开售时要进一步区分活动和 SKU，避免不同场次共用同一份配额。

```mermaid
erDiagram
    PRODUCT ||--o{ RESERVATION : "关联预留"
    CUSTOMER ||--o{ RESERVATION : "发起预留"
    RESERVATION ||--o{ PURCHASE : "记录购买尝试"
    PRODUCT ||--o{ RESERVATION_UNIT : "当前可领取的单元"
```

同一预留可以有多条历史购买尝试，最多一笔未决，最多一笔成功。可用池是会增删的表，预留用逻辑单元号追踪来源。若要用外键永久引用鞋盒，应另建不删除的单元主表，不能让历史预留依赖一条马上被删掉的可用池记录。

## 5 · 白板上写三个核心 API，再补一个查结果的入口

| 调用 | 用户想知道什么 | 服务端如何回答 |
| --- | --- | --- |
| `GET /products/shoe-123` | 卖什么、多少钱、几点开？ | 返回商品、开售区间和库存提示。静态图片和介绍可走 CDN |
| `POST /products/shoe-123/reservations` | 真能替我留一双吗？ | 通过准入后同步尝试，成功返回 R701、商品号和到期时刻 |
| `POST /reservations/R701/purchases` | 我要付钱 | 核实归属和有效期，返回购买号 P901 与支付所需信息 |
| `GET /purchases/P901` | 商家最终确认了吗？ | 返回 PENDING、COMPLETE 或 FAILED，仅允许本人查询 |

示例返回的时间统一使用 UTC，`Z` 代表 UTC。故事里的正午沿用同一时区。

```json
{
  "reservationId": "R701",
  "productId": "shoe-123",
  "saleId": 42,
  "status": "ACTIVE",
  "expiresAt": "2026-12-24T12:10:00Z"
}
```

```json
{
  "purchaseId": "P901",
  "reservationId": "R701",
  "amountMinor": 12900,
  "currency": "USD",
  "status": "PENDING"
}
```

金额 12,900 美分即 129 美元，服务端按活动价格确定。支付示例省略仅供该用户付款使用的 `client_secret`。身份由登录会话确定。两个 POST 都携带 `Idempotency-Key`，分别标记一次预留意图和一次支付意图，超时重试沿用原键。

**页面剩余量只用于展示。** 就算缓存里写着“还有一双”，也要以预留事务的结果为准。手里全是未付款的预留时，可以显示“暂时已被预留，可候补”。确认整批都成交后，才说“已售罄”。

> **面试口述**　“I’d split checkout into a short inventory reservation and a separate payment flow. That gives the buyer time to pay without holding a database lock.”

[下一章 · 一行 SQL 能防超卖，为什么还会堵？ →](02-contention.md)
