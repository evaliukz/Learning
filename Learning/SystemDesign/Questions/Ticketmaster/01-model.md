# 01｜同一把椅子，为什么可以卖很多次？

[目录](README.md) · [上一章](00-start.md) · [下一章 · 防止超卖](02-holds.md)

星期五和星期六，歌手都在同一个剧院演出。小林买了周五的 A12。你能不能买周六的 A12？当然能。那如果只在座位表上写一列「卖掉了」，周六的票就一起消失了。

**椅子属于场馆，票属于某一场演出，订单属于一次购买。** 这是整道题的数据模型。

## 1｜认清六个名词 Core entities

| 实体 | 生活里是什么 | 最值得写的字段 |
|---|---|---|
| Venue 场馆 | 剧院和它的平面图 | venueId、地址、容量、seatMap |
| Performer 演出者 | 歌手、剧团或球队 | performerId、名字、简介 |
| Event 场次 | 周五晚上八点的这一场 | eventId、时间、类型、venueId、演出者关联 |
| Ticket 票 | 周五这一场的 A12 的销售记录 | ticketId、eventId、seatId、价格、状态、bookingId |
| User 用户 | 买票的人 | userId |
| Booking 订单 | 一张收据，可以包含两张票 | bookingId、userId、总价、订单状态、支付关联 |

```mermaid
erDiagram
    VENUE ||--o{ EVENT : hosts
    PERFORMER }o--o{ EVENT : performs
    EVENT ||--o{ TICKET : offers
    USER ||--o{ BOOKING : places
    BOOKING |o--o{ TICKET : holds_or_owns
```

图里的小圆圈表示可以没有，分叉表示可以有很多。读一遍，场馆可以办很多场，一场可以有多位艺人。一张票在此刻最多关联一笔有效订单。过期订单曾经选过哪些票，另存订单明细或快照，避免后来换人预留就查不到历史。

**Seat map 怎么画？** 场馆平面图提供分区、排号、座号和屏幕坐标。创建场次时，按本场开放座位预先生成票记录。客户端把实时状态涂到底图上，空闲是绿、暂留是黄、售出是灰。换场次可以复用底图，状态要重查。

| 场次 | 座位 | 票编号 | 当前状态 | 当前关联 |
|---|---|---|---|---|
| 周五 E7 | A12 | T12 | RESERVED 暂留 | B81 |
| 周五 E7 | A13 | T13 | RESERVED 暂留 | B81 |
| 周六 E8 | A12 | T99 | AVAILABLE 可售 | 无 |

一笔 B81 把两张票、一个总价和一次付款串起来。数据库里给 `(event_id, seat_id)` 加唯一约束，前提是 seat_id 在场馆内唯一。它防止建出两行相同库存。**两个人同时改同一行**，还需要下一章的条件更新或行锁。

## 2｜先设计能走通的 API

GET 用来读，POST 用来发起一个会改变状态的操作。花括号里填实际编号。以下路径是一套可用的设计约定。

| 用户动作 | 请求 | 返回哪些东西 |
|---|---|---|
| 查周末的演出 | `GET /events/search?keyword=Taylor&city=Seattle&start=2027-05-01&end=2027-05-03&type=concert&page=1&pageSize=20` | 摘要列表和翻页信息，约定结束日期不含当天 |
| 点进某一场 | `GET /events/E7` | 场次、场馆、艺人、座位底图和票状态。高峰时拆开拿 |
| 最简单的买票版本 | `POST /bookings/E7` | 传 ticketIds 和支付凭证，成功返回 bookingId |
| 改进后先选座 | `POST /bookings` | 返回预留单号和截止时间 |
| 决定付款 | `POST /bookings/B81/confirm` | 支付处理中或下一步操作 |
| 付款后刷新 | `GET /bookings/B81` | 这笔订单的真实状态，只允许有权限的人查看 |

一次预留的请求体可以小到这样。

```json
{
  "eventId": "E7",
  "ticketIds": ["T12", "T13"]
}
```

服务端从已验证的登录凭证拿到用户身份，自己查票价、计算总价、校验这两张票属于同一场。成功后返回下面的示例。时间带时区，客户端按剩余秒数显示倒计时。

```json
{
  "bookingId": "B81",
  "status": "IN_PROGRESS",
  "expiresAt": "2027-04-01T20:10:00-07:00",
  "currency": "USD",
  "totalCents": 16000
}
```

两张各 80 美元，合计 160 美元，金额用整数美分。提交按钮连点两次，请求头里的 `Idempotency-Key` 要复用同一个值。服务器按用户和操作记录这个键、请求内容摘要和结果。同键同内容返回原结果，同键不同内容拒绝。座位已被占用可返回 `409 Conflict`，让用户换座。网络超时先查原订单。

## 3｜从一条路开始画 High-level design

### 第一步，查看场次 View event

```mermaid
sequenceDiagram
    participant C as 手机
    participant G as API Gateway
    participant E as Event Service
    participant D as PostgreSQL
    C->>G: 查看 E7
    G->>E: 限流后转发
    E->>D: 场次、场馆、艺人
    D-->>E: 基本资料和座位底图
    E->>D: 读取本场票状态
    D-->>E: 本场座位状态快照
    E-->>G: 组装详情
    G-->>C: 客户端给座位上色
```

API Gateway 像商场服务台，按路径指路，按需验身份、限流和记日志。Load Balancer 像门口分流员，在多个能做同一件事的实例里挑一个。两个职责可以由同一套设施承担。

### 第二步，增加搜索 Search

```mermaid
flowchart TD
    C["浏览器或 App"] --> L["负载均衡"]
    L --> G["API Gateway"]
    G -->|"关键词、地点、日期"| S["Search Service"]
    G -->|"场次编号"| E["Event Service"]
    S -->|"先按条件过滤"| D[("数据库")]
    E -->|"按编号查详情"| D
```

同一份数据有两种完全不同的问法。「请给我 E7」像拿书号取书。「西雅图下个月有哪些带 Taylor 的演出」像请店员翻遍目录。这就是以后要单独优化搜索的原因。

### 第三步，加下单 Booking

```mermaid
flowchart TD
    G["客户端经网关进入"] --> S["Search Service"]
    G --> E["Event Service"]
    G --> B["Booking Service"]
    S --> D[("共享 PostgreSQL")]
    E --> D
    B -->|"同一事务修改票和订单"| D
    B -->|"发起支付"| P["支付平台 Stripe"]
    P -.->|"支付通知"| B
```

画图时给线写上动词。三个服务可以先是一个应用里的三个模块。把票和订单放在同一个关系数据库里，最直接的好处是两处变更可以一起提交或一起撤销。代价是重搜索会拖慢下单，后来要隔离读流量。外部支付平台无法加入这笔普通数据库事务。

第一版等用户填完卡才争座。你花五分钟填好，小林十秒就填完，你可能最后才知道没票。下一步要把「能不能拿到座位」这个判断提前到选座时。

> I’ll start with a shared relational database so I can update tickets and bookings in one transaction. I’ll split reservation from payment so users know whether they have a seat before entering payment details.

**可迁移的心法**，先找那个可以被卖掉的最小单位。酒店是房间加入住日期，航班是具体航班班次加座位。住宿三晚还要把三晚看成同一组，一晚没抢到，另外两晚也不要扣。
