# 02｜十分钟留票，为什么数据库只需要忙一小会儿？

[目录](README.md) · [上一章](01-model.md) · [下一章 · Redis 和支付](03-payment.md)

**先记一句话，售票员用几秒钟在登记簿上写下「替 B81 留到 20:10」，写完就能服务下一位。** 不必一直把手按在登记簿上，等顾客找十分钟钱包。写字那一小会儿是数据库锁，纸上那句话是业务预留。

## 1｜把错误走一遍，才知道为什么要锁

两台售票机都连着同一个数据库。它们都按「先看空不空，空就下单」写了程序。

```mermaid
sequenceDiagram
    participant A as 你的售票机
    participant D as 票表
    participant B as 小林的售票机
    A->>D: 查 A12
    D-->>A: 可售
    B->>D: 查 A12
    D-->>B: 可售
    A->>D: 无条件写入 B81
    B->>D: 无条件写入 B92
    Note over A,B: 两边都报成功，后一笔覆盖了前一笔
```

你们在抢同一份资源，叫 **Contention 竞争**。程序的结果取决于两边操作的先后穿插，叫 **Race condition 竞态条件**。即使最后表里只剩一行，第一位顾客也可能已经拿到了成功通知。把两段普通读写分别包进默认隔离级别的事务，仍有可能出错。

真正要保护的是业务里绝对不能打破的规则，英文叫 **Invariant**。

> For each event and seat, at most one booking can be confirmed.

「最多一个」允许还没卖出。把同一个原则应用到临时预留，就得到「同一时刻至多一笔有效预留」。

## 2｜把「看」和「抢」合成一次 Conditional write

你可以对售票员说「帮我把 A12 写上 B81」。更稳妥的说法是「**只有现在还空着，或者上一位已经过期，才帮我写上 B81。写成了告诉我。**」

下面用 PostgreSQL 的单座例子读懂条件。假设本次预留单号已生成，订单创建与更新票记录在同一短事务内完成。`:booking_id` 等符号是待绑定的参数。

```sql
UPDATE ticket
SET status = 'RESERVED',
    booking_id = :booking_id,
    expires_at = clock_timestamp() + INTERVAL '10 minutes',
    version = version + 1
WHERE event_id = :event_id
  AND ticket_id = :ticket_id
  AND (status = 'AVAILABLE'
       OR (status = 'RESERVED' AND expires_at <= clock_timestamp()))
RETURNING ticket_id, expires_at, version;
```

只看最后几行就足够。`WHERE` 写的是这张票必须符合的条件。`RETURNING` 告诉服务实际改到了哪张票。返回一行并提交成功才算拿到。零行就回滚本次新订单，告诉用户换座。SOLD 永远过不了这道条件，即使票上还残留着一个昨天的时间戳。

以 PostgreSQL 的 Read Committed 为例，两个更新撞在同一行上，后来的更新可能先等前面那笔结束。如果 B81 提交了，第二个更新要对新行重新判断条件，看到 B81 仍有效就改不到。若 B81 回滚，第二个人还有机会。

```mermaid
flowchart TD
    T{"A12 当前记录"} -->|"AVAILABLE"| Y["可以尝试预留"]
    T -->|"RESERVED"| X{"截止时间已到？"}
    T -->|"SOLD"| N["拒绝并提示换座"]
    X -->|"已到"| Y
    X -->|"没到"| N
    Y --> W["条件更新并检查行数"]
    W -->|"抢到并提交"| H["返回订单号和截止时间"]
    W -->|"别人抢先"| N
    style H fill:#dcfce7,stroke:#15803d,color:#14532d
```

**图里的判断要在数据库写入时成立。** 在手机或服务内存里判断一次，然后无条件写，就又回到了开头的错误。

## 3｜十分钟倒计时有四种做法

| 做法 | 售票处的画面 | 代价与取舍 |
|---|---|---|
| Long-running transaction 长事务 | 店员按住登记簿等你掏钱 | 持有连接和行锁，别人等，多个座位还可能死锁。避免跨付款使用 |
| Status + Cron 状态配定时清理 | 钟响后等巡场人员撕纸条 | 简单，但清理晚到就白白空着。清理故障会积压 |
| Status + Expiration 查询时判断有效期 | 后来的人自己读纸条上的时刻 | 不等清理就能重新预留。读写两端必须用同一条规则 |
| Redis lock + TTL | 临时号牌到期自行失效 | 获取快，需解决锁丢失、展示、支付迟到和数据库之间的协调 |

**建议面试先讲第三种，再比较第四种。** 只用数据库也可以把这个问题做对。

举个很容易讲明白的时间差。20:00:10 留票，20:10:10 到期。定时任务每分钟整点执行一次，20:10:00 那次还没过期，下一轮到 20:11:00 才清掉。若只能等清理，就白等了 50 秒。按有效期判断，20:10:10 就可以重新争取。

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> RESERVED: 预留成功
    RESERVED --> AVAILABLE: 放弃或到期后逻辑可售
    RESERVED --> SOLD: 付款核验且归属有效
    SOLD --> [*]
```

这里画的是用户看到的**有效状态**。物理记录即使还写着 RESERVED，过期后仍可被新订单直接替换。定期清理只是让旧数据干净一些。清理也必须按仍为 RESERVED、已到期且匹配旧预留的条件更新，以免误删新主人的预留。

可以按场次、状态、过期时间建组合索引来辅助查询，再用执行计划验证。物化视图（Materialized view）像提前印好的统计表，适合读余票概况，但时间流逝本身不会自动重印统计表。最后一次判定仍回到票表。

## 4｜两张连座，只抢到一张怎么办？

你只想和朋友一起坐。单独抢到 A12 对你没有用。需要 **All or nothing**，这就是事务原子性（Atomicity）在生活里的含义。

```mermaid
sequenceDiagram
    participant C as 你
    participant B as Booking Service
    participant D as 主库
    C->>B: 一起要 A12 和 A13
    B->>D: 开始短事务，按固定顺序锁两行
    D-->>B: A12 空，A13 已售
    B->>D: 回滚，释放锁
    B-->>C: 没买到，A12 也没有被占用
    Note over B,D: 两张都可用时才一起写预留并提交
```

可直接用这份伪代码口述。前提是所有修改票的流程遵守一致的锁顺序。

```text
1. 校验身份、场次和数量，拒绝空列表与重复 ticketId
2. BEGIN
3. 按 ticket_id 排序，SELECT ... FOR UPDATE 锁住所选的票
4. 拿到全部锁后，取一次数据库当前时间 t
5. 缺票、已售或已有任何有效预留，整笔 ROLLBACK
6. 建 B81，保存票清单及金额，两行写相同的 B81 和 t 加十分钟
7. 实际更新行数必须等于所选票数，否则 ROLLBACK
8. COMMIT 成功后，才把 B81 和截止时间交给客户端
```

为什么排序？你先拿 A12 等 A13，小林先拿 A13 等 A12，两个人会互相等，叫 **Deadlock 死锁**。规定所有人先拿小号再拿大号，能减少这种循环等待。锁等待超时或死锁中止时，整笔回滚，必要时限次重试。`lock_timeout` 控制等待锁的时间，不能替代顾客的十分钟倒计时。

## 5｜面试官问悲观锁还是乐观锁

- **Pessimistic locking 悲观锁**。先用 `SELECT … FOR UPDATE` 把需要改的行短暂锁住，判断并更新后立即提交。多张连座时很容易推理。热点下等待会增加，绝不拿着锁调支付网络。
- **Optimistic concurrency control，OCC 乐观并发控制**。读到票的版本是 7，写回时要求版本仍为 7 且状态允许，成功就升到 8。别人抢先改成 8，你就写不到。冲突少时省事，热门场次别让几万人不停重试同一张票。
- **ACID 事务**。原子性保证两张一起改，一致性要求变更后仍满足约束，隔离性规定并发操作可以看到什么，持久性让已提交记录在故障恢复后仍有据可查。业务规则需要自己写进条件和约束。

> I’ll hold a database row lock only while checking and updating the tickets. The ten-minute hold is stored as data. When a new request arrives, it can reclaim an expired hold even if cleanup hasn’t run.

**自测**，手机调慢五分钟能不能延长预留？不能。手机的倒计时负责提醒，服务器以权威时间和当前归属判定。下一章看更难的情况，付款成功通知晚了一分钟。
