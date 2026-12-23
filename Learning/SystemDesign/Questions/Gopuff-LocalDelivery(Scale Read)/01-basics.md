# 01｜接到这道题，先问清楚哪三件事？

[学习地图](README.md) · 下一章 [哪些仓能送到](02-nearby.md)

想象一个连锁便利店，每个街区附近都有小仓库。顾客在同一个 App 里看到一张商品清单，背后可能有好几个仓在供货。这些靠近顾客的小仓叫 **前置仓（Distribution Center，DC）**。这里的 DC 指配送仓。

## 1 · 先做面试里的第一道选择题

面试官只说了一句 *“Design a local delivery service like Gopuff.”* 你会先画骑手地图吗？先找出用户在等系统回答的两句话。

```mermaid
flowchart TD
    U["顾客打开 App"] --> A["查一查，这个地址能买什么？"]
    U --> B["下一单，这几样一起买得到吗？"]
    A --> C{"主要担心什么？"}
    C --> D["能否一小时送到"]
    C --> E["页面能否快速打开"]
    B --> F{"最怕发生什么？"}
    F --> G["一件货卖给两个人"]
    F --> H["缺了面包，牛奶却单独成交"]
```

这张图就是需求白板。第一层是用户要做的事，叫 **Functional Requirements，功能需求**。下一层中，“一小时可达”定义了哪些货有资格展示，响应时间和正确性则是系统要守住的质量要求。

### 三个会改变方案的澄清问题

| 先问 | 主线约定 | 如果答案改变 |
| --- | --- | --- |
| *Does the hour cover driving or door-to-door delivery?* | 从仓到家的预计车程 ≤ 60 分钟，含正好 60 分钟 | 承诺到门就要减去排队、拣货、装车等时间 |
| *Can one order use multiple warehouses?* | 允许分仓供货，连同一商品也能分仓凑齐 | 只能单仓时，必须有同一个仓能满足整车商品 |
| *Should we reject the whole order if anything is missing?* | 是。所有商品一起成功或一起失败 | 若可部分成交，要先让顾客确认少了什么，重新定义成功结果 |

**分仓供货（split fulfillment）** 说的是谁出货。**整单原子性（all-or-nothing）** 说的是系统能否只卖给你一半。前者允许 B、C 仓一起来供货，后者要求这两笔库存变化与订单一起生效。货如何装车、是否分两趟送，是另一组问题。

### 把数字写在白板一角

| 要求 | 本题练习值 | 影响 |
| --- | --- | --- |
| 浏览延迟 Latency | 可售查询目标低于 **100 ms** | 不能串行查询一万家仓库。面试时再约定 p95、p99 和计时起点 |
| 库存新鲜度 Freshness | 浏览可短暂过时 | 可以用缓存和只读副本 |
| 下单一致性 Consistency | 不能超卖，也不能只扣一部分 | 库存和订单需要统一的提交边界 |
| 规模 Scale | 1 万个仓，10 万种商品，每天约 1,000 万单 | 先估算查库存的流量，再决定如何扩容 |

**两种时间千万别混。** 100 毫秒是 App 等待查询答案的时间。一小时是货物在路上允许花的时间。100 毫秒内可以回答“这趟车预计开 45 分钟”。

**本轮范围**包括按位置查可售库存和多商品下单。支付扣款、骑手调度、实际配送、完整搜索与商品目录、取消退货先留给后续。隐私、安全和灾备在生产中很重要，这一轮不展开。表里的量级用于练习推算，不代表公司的实际经营数据。

## 2 · 把小票拆成五个名词

每次不知道怎么建表，就拿一张真实小票，圈出名词，再问“什么变了，我要改哪一行？”

| 实体 | 生活含义 | 推荐的关键字段 |
| --- | --- | --- |
| **Item** 商品 | 这款 1 升全脂牛奶。换成 2 升，就换了规格 | `item_id`、`name`、`description` |
| **DistributionCenter** 仓 | 货物摆在哪个实体地点 | `dc_id`、`lat`、`long`、`region_id` |
| **Inventory** 库存 | B 仓这款奶还有 1 盒，C 仓有 2 盒 | `(dc_id, item_id)`、`available_qty` |
| **Order** 订单头 | 小票抬头，谁买、送哪儿、整单结果 | `order_id`、`user_id`、`destination`、`status` |
| **OrderItem** 订单明细 | 这张小票实际从哪个仓扣了哪件商品、多少件 | `(order_id, dc_id, item_id)`、`qty` |

```mermaid
erDiagram
    ITEM ||--o{ INVENTORY : "一种商品可放在多仓"
    DISTRIBUTION_CENTER ||--o{ INVENTORY : "一仓存多种货"
    INVENTORY ||--o{ ORDER_ITEM : "记录出货来源"
    ORDERS ||--|{ ORDER_ITEM : "一张单有多条明细"
```

**读图方法**　`||` 表示一个，带小圆圈的叉表示零到多个，带竖线的叉表示至少一个。把线从左到右读成完整的一句话即可。

### 为什么 Item 和 Inventory 不能揉成一个数字？

商品编号 **SKU（Stock Keeping Unit）** 区分具体售卖规格。你可以把同一款牛奶看成面向对象里的类（class），货架上每一盒奶是一个实例（instance）。如果只在商品上写 `stock = 12`，顾客会以为 12 盒都能送。隔河的 9 盒其实来不及。

对于同规格、可以互换的奶，用一行数量代表同仓的多件实物就够了。仓库 B 的 `(B, 101, 1)` 表示 B 仓里的 101 号奶可卖 1 盒。卖出去后这行保留，数量改成 0。对序列号必须逐件追踪的商品，才需要更细的实物标识。

**再问一个容易忽略的问题。** 顾客点了两种商品，小票后台为什么有三行？

| 订单 O17 | 商品 | 出货仓 | 数量 |
| --- | --- | --- | ---: |
| 明细 1 | 101 牛奶 | B | 1 |
| 明细 2 | 101 牛奶 | C | 1 |
| 明细 3 | 202 面包 | B | 1 |

这里把 **OrderItem** 定义到“订单 × 仓 × 商品”。给顾客展示时再把牛奶合成一行。若产品需要保留顾客原始行，另建 `Allocation` 表记录分仓也可以。**库存表保存现在剩多少，明细表保存当时拿走多少。**

## 3 · 两个动作，两个 API

```mermaid
flowchart TD
    G["API Gateway 网关"] -->|GET| A["Availability Service"]
    G -->|POST| O["Orders Service"]
    A --> N["Nearby Service 筛可送仓"]
    O --> N
    A --> R["查询并合计库存"]
    O --> W["事务扣货并建单"]
    N --> D["DC Table 仓库坐标"]
```

图里的服务先理解成代码里的三组职责。可以先部署在同一个程序里。网关负责把请求转给对应逻辑，Nearby 只回答“哪些仓能送”，余下两个模块分别负责“显示多少”和“这单能不能成交”。

### 浏览 · GET /v1/availability

```http
GET /v1/availability?lat=47.65&long=-122.13&page_size=20&page_num=1
```

```json
{
  "items": [
    {"item_id": 101, "name": "牛奶 1L", "quantity": 3},
    {"item_id": 202, "name": "面包", "quantity": 1}
  ],
  "page_num": 1,
  "page_size": 20
}
```

可选 `keyword` 做简单筛选。`page_size` 限制单页结果，`page_num` 选择页码。**先把同一商品在不同仓里的数量加完，再分页**。这里的 availability 意思是“可卖多少”，与“服务是否在线”用的 availability 同词不同义。

### 下单 · POST /v1/order

```http
POST /v1/order
Content-Type: application/json
Idempotency-Key: breakfast-7
```

```json
{
  "lat": 47.65,
  "long": -122.13,
  "items": [
    {"item_id": 101, "quantity": 2},
    {"item_id": 202, "quantity": 1}
  ]
}
```

示例省去街道、门牌等配送字段。身份由登录会话提供。文中的经纬度仅用于演示请求格式，仓库与路线使用虚构数据。服务端验证坐标、商品、正整数数量和购物车上限，把同一 SKU 的重复行相加后再校验总量。`Idempotency-Key` 标识这一回购买意图，网络重试沿用它。服务端自己决定出货仓，客户端不能通过篡改仓号拿到远处的货。

| 结果 | 示例 | 客户端怎么做 |
| --- | --- | --- |
| 创建成功 | `201 Created`，返回 `order_id=O17` 和 `CONFIRMED` | 展示同一张小票 |
| 缺货 | `409 Conflict`，返回 `OUT_OF_STOCK` 和 `item_id=202` | 提示缺面包，用户调整后再下单 |
| 数量无效 | `400 Bad Request` | 修改请求 |
| 关键依赖暂时不可用 | `503 Service Unavailable` | 告知暂时无法确认。结果不明时用原键核实 |

**为什么两个请求都带目的地？** 你可能在公司刷手机，到家才下单。就算地址没变，桥上也可能堵车。查的时候能送的仓，下单时得再确认。实际接口也可以传地址 ID，由服务端解析成坐标。

> **面试口述**　“An item identifies a product. Inventory tells me how many units are available at a specific warehouse. I need the destination on both requests because eligibility can change before checkout.”

**闭卷想一想**　两个接口之间隔了 15 分钟，哪两个东西都可能变？一个是仓到家的车程，另一个是仓里还剩的货。

[下一章 · 用一条河理解附近仓筛选 →](02-nearby.md)
