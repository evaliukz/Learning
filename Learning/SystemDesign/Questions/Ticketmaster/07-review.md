# 07｜上场前五分钟，闭眼讲出一张票的一生

[目录](README.md) · [完整白板与模拟面试](06-interview.md)

## 第一分钟，先说这四句

> Can we focus on event search, seat selection, and booking?
>
> Do multiple seats have to be reserved together?
>
> How many people might compete for a single event at peak time?
>
> Can the seat map lag slightly as long as we never sell the same seat twice?

**先问买什么，再问一起买吗。先问挤多少人，再问哪件事绝不能错。**

## 第二分钟，默画这张图

```mermaid
flowchart TD
    U["我要买周五 A12"] --> V["查场次和座位快照"]
    V --> H{"是否热门开售？"}
    H -->|"是"| Q["排队，拿入场资格"]
    H -->|"否"| B["申请限时预留"]
    Q --> B
    B -->|"抢输"| V
    B -->|"主库提交成功"| P["在期限内付款"]
    P --> W{"已扣款，仍归本单且有效？"}
    W -->|"是"| Y["整单确认并出票"]
    W -->|"超时或换人"| N["保留新预留，旧款退款"]
    style Q fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style P fill:#fef3c7,stroke:#ca8a04,color:#713f12
    style Y fill:#dcfce7,stroke:#16a34a,color:#14532d
    style N fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

**看见绿色，可以试。排到你了，可以选。预留成功，限时归你。确认成功，票才到手。**

上图只画已知扣款结果的主线。付款结果不明先查询和对账。没付款就走，预留到期可重抢。重复收到同一笔已确认付款，直接返回已有结果。

## 第三分钟，听到关键词就想起这个动作

| 面试官说 | 你脑子里的画面 | 英文关键词 |
|---|---|---|
| 两个人抢 A12 | 只有空的或过期的才改，检查改了几行 | Conditional write |
| 一次抢两张 | 按序锁两行，少一张整单撤销 | Atomicity |
| 要等十分钟 | 写下期限就松手 | Short transaction，expiresAt |
| 旧请求终于到了 | 对订单、版本和截止时间 | Ownership check，OCC |
| 支付重复通知 | 同一笔钱只做一次状态转换 | Idempotent webhook |
| 一千万人看同页 | 底图缓存，变化单发 | CDN，SSE |
| 座位瞬间抢光 | 选座前排队，服务端验资格 | Admission control |
| 搜错一个字母 | 容错、倒排索引、异步同步 | Fuzzy search，CDC |

## 第四分钟，数字只算这几步

假设刷新均匀分布、每次一次请求、有效载荷 50 KB。

- 1,000 万人 ÷ 5 秒，约 200 万请求每秒。同步刷新会更高。
- 99% 命中，剩百分之一，源站约 2 万请求每秒。
- 200 万 × 50 KB，合计 100 GB/s。大 B 换小 b 乘 8，约 800 Gbps。
- 可同时选座 6,000 人，平均停留 60 秒，稳定时约每秒补 100 人。下游变慢就降速。

**多少人 × 每人每秒几次 = 请求率。请求率 × 每次多大 = 流量。前面多少人 ÷ 每秒放几人 = 大致等待时间。**

## 第五分钟，说完这段就收尾

> I’d separate browsing from booking. Public event data can be cached, while the database enforces one confirmed booking per seat per event. I’ll reserve all requested seats in a short transaction and store a ten-minute deadline. Payment happens outside that transaction. On a successful callback, I’ll verify ownership and expiration before confirming the order. For a popular sale, I’ll limit entry to seat selection and keep users informed while they wait.

## 有时间再做六道口试

<details>
<summary>1．谁负责把请求分给多台应用服务器？副本、缓存、负载均衡还是消息队列？</summary>

Load Balancer 负载均衡。副本复制数据，缓存复用结果，队列安排等待或异步处理。回看 [04](04-traffic.md)。

</details>

<details>
<summary>2．周五 A12 售出，周六还能卖吗？唯一约束足够避免并发覆盖吗？</summary>

能。场次不同。场次和座位一起唯一，防止重复建票。并发修改同一张票仍要条件更新或短行锁。回看 [01](01-model.md)。

</details>

<details>
<summary>3．20:10 到期，20:10:01 清理没执行，还能抢吗？</summary>

按有效状态判断就能重新尝试。所有写入口都必须检查状态和期限。只靠定时任务改状态则要等清理。回看 [02](02-holds.md)。

</details>

<details>
<summary>4．我拿到 Redis 锁，为什么还要查主库？</summary>

已售的票可能本来就没有临时锁。缓存故障也可能让有效预留的锁消失。主库必须拒绝已售或仍属其他订单的票。回看 [03](03-payment.md)。

</details>

<details>
<summary>5．已经有 SSE，为什么还要排队？</summary>

SSE 减少看旧图的时间。排队减少同一时刻争抢的人。两者都不能代替正确的写入规则。回看 [04](04-traffic.md)。

</details>

<details>
<summary>6．新演出发布了，按新演出 ID 清缓存为什么可能没用？</summary>

旧结果里还没有它。按地区、日期等范围做失效或版本更新，并按容忍的过时窗口选择 TTL。回看 [05](05-search.md)。

</details>

明天先不看笔记，试着回答「两个人都看见绿点，为什么只有一个人能拿到票？」一周后换成酒店连住三晚，再用相同思路讲一次。
