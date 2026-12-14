# 01 — Conditional Write 与 Transaction：最简单的并发控制

## 1. 把检查和修改交给同一个裁判

小朋友排队领最后一个玩具。如果老师只负责在纸上写「还有一个」，却让孩子自己判断能不能拿，就会有人抢到同一个玩具。如果老师亲自同时检查和交付，就不会重复分配。

SQL 的 `WHERE` 可以成为这个裁判。

```sql
UPDATE concerts
SET available_seats = available_seats - 1
WHERE concert_id = 'concert123'
  AND available_seats > 0;
```

逐行解释：

- `UPDATE concerts`：修改演唱会记录。
- `SET available_seats = available_seats - 1`：基于数据库当前的值扣减，不是应用早先读到的值。
- `WHERE concert_id = ...`：找对演唱会。
- `AND available_seats > 0`：只有当前有库存才能更新。

在 PostgreSQL 常见 READ COMMITTED 场景，两个并发更新同一行时，数据库会协调写入；后来的事务等先前写入完成后重新检查条件。更严格隔离级别下可能报 serialization failure，需要重试事务。具体取决于数据库实现。

```mermaid
sequenceDiagram
    participant A as Alice
    participant D as Primary DB
    participant B as Bob
    A->>D: UPDATE if stock > 0
    B->>D: UPDATE if stock > 0
    Note over D: Serialize conflicting row updates
    D-->>A: 1 affected row, stock 0
    D-->>B: 0 affected rows
    Note over B: Sold out, no ticket created
```

`UPDATE` 返回 0 rows affected 不是 SQL error！它表示语句成功执行，但条件没有满足。程序必须检查结果。

```python
# 教学伪代码
changed = db.execute(conditional_update)
if changed != 1:
    return "SOLD_OUT"
```

**没有改到行，就没有抢到资源。**

## 2. CAS：Compare-And-Set 到底是什么？

你和朋友约定：只有冰箱里的牛奶仍然是昨天那瓶，才能把它换成新牛奶。不是先看再随便换，而是换的同时做比较。

经典 CAS 通常比较 expected value；更广义的 conditional write 可以检查任意受存储支持的条件，如 `stock > 0`。

| 技术 | 条件写法 | 含义 |
|---|---|---|
| SQL | UPDATE ... WHERE stock > 0 | 有货才能扣 |
| DynamoDB | ConditionExpression | 条件满足才能写 |
| Cassandra | Lightweight Transaction (LWT), IF ... | 使用协调机制执行条件写 |
| Redis | SET key value NX | Key 不存在才能创建 |
| HTTP | If-Match: ETag | 当前版本仍匹配才允许更新 |

这些接口不完全等价。Redis SET NX 只解决不存在时创建，不是任意数值条件；需要数值判断与更新时可用 Lua 或适合的原子操作。HTTP If-Match 也要求服务端原子地执行检查和更新。

## 3. Transaction 为什么仍然必要？

抢到库存只是买票的一部分。还必须创建订单/票据。

假设扣库存成功后，进程宕机，票据没写进去。现在只有 0 张票可卖，却没有人持票。这是部分成功（Partial Failure）。

```mermaid
flowchart TD
    A[BEGIN] --> B[Conditional inventory decrement]
    B --> C{Affected rows = 1?}
    C -->|No| R[ROLLBACK and sold out]
    C -->|Yes| D[INSERT reservation]
    D --> E{Insert successful?}
    E -->|No| R
    E -->|Yes| F[COMMIT]
```

同一个数据库中的事务可以让这两次写入一起成功或回滚。

```sql
BEGIN;
WITH claimed AS (
    UPDATE concerts
    SET available_seats = available_seats - 1
    WHERE concert_id = 'concert123' AND available_seats > 0
    RETURNING concert_id
)
INSERT INTO reservations (reservation_id, concert_id, user_id)
SELECT 'r1', concert_id, 'alice' FROM claimed
RETURNING reservation_id;
COMMIT;
```

如果 `claimed` 返回空集合，INSERT 也不会插入任何行。调用方仍须检查返回结果，确认自己确实创建了预约。以上是未指定座位的通用库存例子，不涉及外部支付。

### 一个很常见的错误

```sql
-- 错误：没有检查 UPDATE 改了几行
BEGIN;
UPDATE concerts SET available_seats = available_seats - 1
WHERE concert_id = 'concert123' AND available_seats > 0;
INSERT INTO reservations VALUES ('r2', 'concert123', 'bob');
COMMIT;
```

假如库存已经为 0，UPDATE 什么都没做，但 INSERT 仍然成功。事务保证了你要求的两步原子提交，不保证你写的业务逻辑正确。

## 4. 库存 20 张，为什么两个人仍可能买到 A15？

有 20 个停车位，停车场管理员知道总共还能放 20 辆车，但两辆车都要停 A15。总数正确并不能证明某个车位唯一。

如果座位是指定的，应该把每个座位建模为单独的资源。

| concert_id | seat_number | status | owner |
|---|---|---|---|
| C1 | A15 | AVAILABLE | NULL |
| C1 | A16 | AVAILABLE | NULL |
| C1 | A17 | SOLD | Charlie |

```sql
CREATE TABLE seats (
    concert_id TEXT NOT NULL,
    seat_number TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('AVAILABLE','HELD','SOLD')),
    owner_id TEXT,
    PRIMARY KEY (concert_id, seat_number)
);
```

```sql
-- 简化示例：只展示无外部付款的原子认领
UPDATE seats
SET status = 'SOLD', owner_id = 'alice'
WHERE concert_id = 'C1'
  AND seat_number = 'A15'
  AND status = 'AVAILABLE'
RETURNING seat_number;
```

这个条件才保护了真正被争抢的东西。A15 与 A16 可以分别更新，不需要为了每张票都去争同一条全局库存记录。

如果票据另建表，可增加 `UNIQUE(concert_id, seat_number)`（仅适用于永久唯一售票记录的模型），让数据库作为最后防线。若允许取消后再出售，可用当前有效占用的唯一约束，例如适当的 partial unique index，或直接以 seat 行作为权威状态。

总剩余库存可以从 seats 聚合得到，或者用缓存/派生计数显示。如果派生计数需要严格实时，可以在同一事务维护，但它会重新成为热点。

**锁什么由业务资源决定，不是由方便写哪个数字决定。**

## 5. 工程拓展：库存与支付是两个系统

数据库事务不能自动回滚信用卡扣款。不要在长事务里边锁座位边等待银行。

```mermaid
flowchart LR
    A[Reserve seat in short DB transaction] --> B[Payment outside transaction]
    B --> C{Payment result}
    C -->|Confirmed| D[Finalize reservation conditionally]
    C -->|Failed| E[Release owned hold]
    C -->|Unknown| F[Query payment and reconcile]
```

先可靠保留，完成支付，再验证自己仍持有该保留并提交售票。支付成功但保留已经过期，要有明确的补偿（例如退款）或预先设计的支付授权/确认策略。详细状态机见 04。

## 6. 更多能直接迁移的例子

### 秒杀库存

```sql
UPDATE inventory SET stock = stock - :qty
WHERE sku = :sku AND :qty > 0 AND stock >= :qty;
```

单个 SKU 的库存不会被无条件扣成负数。订单创建还要事务、幂等键和数量校验。

### 订单发货

```sql
UPDATE orders SET status = 'SHIPPED'
WHERE order_id = :id AND status = 'PAID';
```

发货和取消争抢同一状态：任何状态转换都必须定义合法前置状态。物流 API 等外部副作用需要额外的可靠执行机制。

### 拍卖

```sql
UPDATE auctions SET highest_bid = :bid, winner_id = :user
WHERE auction_id = :id AND state = 'OPEN'
  AND highest_bid < :bid AND ends_at > statement_timestamp();
```

这是简单的单行条件判断；如果竞价逻辑要读旧状态并做复杂计算，可使用 OCC。拍卖结束边界、时钟、公平性、同价规则要由需求定义。

## 7. 面试表达

> I'd start with an atomic conditional update at the source of truth. If the update affects zero rows, the reservation failed. I'll create the reservation record only if the claim succeeds, within the same transaction.

追问：为什么不用 Redis lock？

> The database already owns the resource and can enforce this invariant atomically. An external lock would add another failure mode without improving correctness here.

口诀：**先写条件，再看行数；多个本地写一起提交；真正的资源必须有自己的行。**
