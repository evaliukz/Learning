# Dealing with Contention（并发竞争）— System Design 面试笔记

> 适用场景：多个用户 / 多个服务实例同时竞争同一个“有限资源”，例如演唱会座位、库存、拍卖出价、银行余额、司机匹配、会议室、限量商品等。

## 零基础先建立一个画面

**Contention（竞争）**就是多个请求同时争用同一份可变状态；**Race condition（竞态条件）**是执行顺序不同会导致结果不同；**Coordination（协调）**则是让系统按规则决定谁成功、谁等待或重试。比如最后一张票只有一个，正确目标不是“让每个请求都成功”，而是保证最多一个请求真正得到这张票，并让其他请求得到明确结果。

遇到并发题，先按这个顺序思考：

1. **资源到底是什么？** 是某个 `seat_id`，还是库存计数、账户余额、司机状态？
2. **不协调会造成什么错误？** 超卖、重复预约、余额丢失，还是规则被跨行破坏？
3. **谁是权威数据源（source of truth）？** 正确性检查应落在最终写入该资源的权威存储上。
4. **冲突发生在哪个范围、持续多久？** 一行内的原子更新、跨多行事务，还是需要跨越用户 checkout 的临时 hold？
5. **选最简单够用的协调方式**，并说明失败、重试、超时和用户体验的取舍。

常见术语先记住：**Atomic（原子）**表示一个操作不会只完成一半；**Transaction（事务）**把多个数据库操作作为一个提交单元；**Lock（锁）**让冲突操作等待；**OCC（乐观并发控制）**先做、写入时检查版本；**TTL（生存时间）**让临时占用在期限后过期。

---

## 1. 为什么会有 Race Condition（竞态条件）？

### 经典例子：最后一张演唱会票

假设数据库里：

```text
available_seats = 1
```

Alice 和 Bob 同时点击购买。

最直觉的代码逻辑：

```sql
SELECT available_seats
FROM concerts
WHERE concert_id = 'weeknd_tour';

-- application checks available_seats > 0

UPDATE concerts
SET available_seats = available_seats - 1
WHERE concert_id = 'weeknd_tour';
```

问题在于：

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    participant DB
    A->>DB: Read available_seats = 1
    B->>DB: Read available_seats = 1
    A->>A: Thinks seat is available; pays
    B->>B: Thinks seat is available; pays
    A->>DB: Update 1 → 0
    B->>DB: Update 0 → -1
```

结果：

```text
两个人都付钱了
两个人都收到确认
同一个座位卖了两次
```

这就是 **Race Condition**。

<img width="682" height="177" alt="image" src="https://github.com/user-attachments/assets/5310c53c-f081-430a-8d1b-73b129b13517" />


### 根因

`read -> modify -> write` 不是一个原子操作（atomic operation）。

中间有一个时间窗口：

```mermaid
flowchart TD
    A[Read] --> B[Application decides] --> C[Write]
```

另一个请求可以在这个窗口里插进来。

这个经典问题也叫：

> **Lost Update（丢失更新）**

大白话：

> 两个人同时看冰箱，都看到“最后一瓶可乐”。  
> 两个人都决定拿，最后两个人都以为自己拿到了。

---

# 2. 第一优先方案：Conditional Write（条件写）

如果业务规则可以直接写成数据库的一条条件：

```text
“还有库存才扣减”
“状态仍然 available 才改成 sold”
“当前还没人占用才 claim”
```

优先使用 **Conditional Write**。

例如：

```sql
UPDATE concerts
SET available_seats = available_seats - 1
WHERE concert_id = 'weeknd_tour'
  AND available_seats > 0;
```

关键点：

> **检查 + 修改在同一个 atomic SQL statement 里完成。**

这里“同一个 statement”很关键：应用不能先 SELECT 判断库存有货、稍后再 UPDATE；这两个请求之间可能插入另一个购买。条件更新把判断放在数据库执行写入的位置，数据库会正确协调对同一行的并发写入。应用仍要检查 affected row count：`1` 表示本次抢到资源，`0` 表示条件不再成立。

Alice 先执行：

```text
1 -> 0
```

Bob 随后执行时：

```text
available_seats > 0
```

已经是 false。

所以 Bob 的 UPDATE：

```text
affected rows = 0
```

### 为什么它安全？

数据库会协调对同一行的并发更新，不会让两个 UPDATE 同时基于旧值修改同一行。

大白话：

> 不要先问“还有没有票？”再去买。  
> 直接告诉售票员：  
> **“如果还有票，就帮我扣一张。”**

售票员在同一个动作里检查并扣减。

---

# 3. Conditional Write + Transaction

真实购买通常不只是扣一个 counter，还需要：

```text
1. 减少 available_seats
2. 创建 ticket record
```

如果：

```text
seat count decrement 成功
ticket insert 失败
```

就会出现：

```text
票少了一张
但没有真正的 ticket
```

所以要用 Transaction：

```sql
BEGIN;

... decrement seat ...
... insert ticket ...

COMMIT;
```

目标：

> **要么两件事都成功，要么全部 rollback。**

但有一个坑：

### UPDATE 0 rows 不一定报错

例如 Bob 的条件 UPDATE 匹配 0 rows：

```text
这条 SQL 仍然可能被数据库认为“成功执行”
只是没有修改任何 row
```

所以不能无条件 INSERT ticket。

一种安全写法：

```sql
BEGIN TRANSACTION;

WITH reservation AS (
  UPDATE concerts
  SET available_seats = available_seats - 1
  WHERE concert_id = 'weeknd_tour'
    AND available_seats > 0
  RETURNING concert_id
)

INSERT INTO tickets (user_id, concert_id, seat_number, purchase_time)
SELECT 'user123', concert_id, 'A15', NOW()
FROM reservation;

COMMIT;
```

只有 UPDATE 成功修改 row 时，`RETURNING` 才有结果，后面的 INSERT 才会发生。

应用层也可以：

```text
check affected row count

if 0:
    rollback / fail
```

---

# 4. 一定要保护“真正被竞争的资源”

只保护：

```text
available_seats > 0
```

只能保证：

```text
总座位数量不会变成错误值
```

但不能保证：

```text
具体座位 A15 不被卖两次
```

假设还有 20 个座位：

Alice 和 Bob 都购买 A15。

两个 counter decrement 都可以成功：

```mermaid
flowchart LR
    A[20] --> B[19] --> C[18]
```

但两人可能都 INSERT：

```text
seat_number = A15
```

因此真正的竞争资源应该是：

```text
Seat A15
```

正确做法：

```sql
UPDATE tickets
SET status = 'sold',
    user_id = 'user123'
WHERE concert_id = 'weeknd_tour'
  AND seat_number = 'A15'
  AND status = 'available';
```

这样：

```mermaid
flowchart TD
    A[Seat available] -->|Alice conditional write succeeds| B[Seat sold]
    A -.->|Bob predicate no longer matches| C[No update]
```

### 面试核心原则

> **The guard must protect the resource being contended.**

大白话：

> “还有票”只能告诉你总库存。  
> “A15 还在不在”必须由 A15 自己那一行来回答。

因此，库存计数和具体座位通常是两个不同的 invariant（不变量）：库存计数要防止数量小于零；每个座位还要有唯一状态，确保同一个 seat 不会卖给两个人。可以用数据库唯一约束作为最后一道防线，但仍需把冲突转成正常的业务结果，而不是让用户看到未处理的数据库错误。

---

# 5. Compare-and-Set（CAS）的统一思想

Conditional Write 本质上是：

> **Compare-and-Set**

逻辑：

```text
如果当前值仍然符合我刚才看到/期望的条件
    才允许更新
否则
    失败
```

这个思想不只存在 SQL：

| 场景 | 类似机制 |
|---|---|
| SQL | `WHERE predicate` |
| DynamoDB | `ConditionExpression` |
| Redis | `SET NX` |
| Cassandra | Lightweight Transaction |
| HTTP | `If-Match` |

---

# 6. Pessimistic Locking（悲观锁）

什么时候 Conditional Write 不够？

当你必须：

```mermaid
flowchart TD
 A[Read] --> B[Make complex decision in application code] --> C[Write]
```

例如：

> 找连续的 4 个座位。

应用必须：

```text
1. 读取 seat map
2. 找到连续的 A15-A18
3. 再更新这 4 个座位
```

这个“找连续座位”的逻辑很难塞进一个简单 `WHERE` 条件。

这时使用：

> **Pessimistic Locking**

思想：

> **先锁住，再做决定。**

<img width="726" height="252" alt="image" src="https://github.com/user-attachments/assets/a37697ac-5acd-428d-85c7-9062ac9d431d" />


例如：

```sql
BEGIN TRANSACTION;

SELECT seat_number
FROM seats
WHERE concert_id = 'weeknd_tour'
  AND section = 'floor'
  AND status = 'available'
FOR UPDATE;

-- application finds A15-A18

UPDATE seats
SET status = 'sold',
    user_id = 'user123'
WHERE concert_id = 'weeknd_tour'
  AND seat_number IN ('A15', 'A16', 'A17', 'A18');

COMMIT;
```

`FOR UPDATE` 会锁住选中的 rows。

其他事务如果也想修改这些 rows：

```text
必须等待
```

直到当前事务 COMMIT / ROLLBACK。

### 大白话

> 悲观锁 = “我觉得别人很可能来抢，所以我先把门锁上，再慢慢决定。”

---

# 7. Pessimistic Locking 的问题

## 7.1 Locking too much, for too long

锁的范围越大、时间越长，并发能力越差。

错误：

```text
锁整张表
锁很多无关 rows
锁住以后调用第三方 payment API
```

如果 payment API 慢 5 秒：

```text
其他请求全部等 5 秒
```

因此：

> **锁尽量少的 rows，持有尽量短的时间。**

不要在锁里做慢 I/O。

---

## 7.2 Preventing Deadlocks with Ordered Locking

### Deadlock 为什么发生？

当多个 transaction **以不同顺序获取同一组 locks** 时，可能产生 Deadlock。

例如 Alice 和 Bob 互相转账：

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant B as Transaction B
    participant DB
    par Transaction A
        A->>DB: Lock Alice
        A->>DB: Request Bob; waits
    and Transaction B
        B->>DB: Lock Bob
        B->>DB: Request Alice; waits
    end
    Note over A,B: DEADLOCK: circular waiting
```
两边都拿着对方需要的 lock，同时又等待对方释放，因此形成 circular waiting（循环等待）。

### 标准解决方法是 Ordered Locking：

所有 transaction 都必须按照一个全局一致、确定性的顺序获取 locks，而不是按照 business logic 的顺序获取。

例如规定：

Always lock by user_id from small → large

如果涉及：

User 123
User 456

无论谁给谁转账，都必须：

```mermaid
flowchart TD
    A[Lock user 123] --> B[Lock user 456]
```

而不是：

lock initiator first

例如：

Alice ID = 456
Bob   ID = 123

```mermaid
flowchart LR
    A[Alice → Bob] --> L1[Lock Bob 123] --> L2[Lock Alice 456]
    B[Bob → Alice] --> L1
```

虽然业务处理方向完全相反，但是 lock acquisition order 永远相同。

这样就破坏了 deadlock 所需要的 circular waiting：

Transaction A: lock 123 → lock 456
Transaction B: lock 123 → lock 456

如果 A 已经拿到 123：

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant B as Transaction B
    participant DB
    A->>DB: Lock 123
    B->>DB: Wait for 123
    A->>DB: Lock 456, finish, release
    DB-->>B: Lock 123 granted
    B->>DB: Lock 456
```

B 只是等待，不会形成：

A waits for B
B waits for A

因此不会形成这个 deadlock cycle。

### Ordering Rule 本身是什么并不重要

可以按照：

user_id ascending
primary_key ascending
account_id ascending
resource_id ascending

关键不是选择哪一种，而是：

所有 transaction 必须 globally consistent。

例如：

```mermaid
flowchart LR
    A[Sort resources] --> B[Acquire locks in sorted order]
```

千万不要使用：

lock initiator first

因为不同 transaction 的 initiator 不同，就又可能产生不同的 lock order。

### Ordered Locking ≠ Deadlock 永远不会发生

即使设计了 ordered locking，系统仍然应该：

把 deadlock 当成需要处理的正常 retryable failure，而不是认为它绝对不会发生。

数据库通常有 Deadlock Detection。

如果数据库发现：

Transaction A waits for B
Transaction B waits for A

形成 cycle，它会：

```mermaid
flowchart TD
    A[Detect deadlock] --> B[Abort one transaction]
    B --> C[Allow the other transaction to continue]
```

被 abort 的 transaction：

```mermaid
flowchart TD
    A[Catch deadlock error] --> B[Retry transaction]
```

所以应用层需要有：

Deadlock Error → Retry

的处理逻辑。

| Mechanism              | 解决什么？                                               |
| ---------------------- | --------------------------------------------------- |
| **Ordered Locking**    | 主动预防 circular waiting / deadlock                    |
| **Deadlock Detection** | DB 检测已经形成的 deadlock cycle，并 abort 一个 transaction    |
| **Lock-Wait Timeout**  | 某个 transaction 等一个 lock 太久，即使不一定形成 deadlock，也停止继续等待 |


# 8. Optimistic Concurrency Control（OCC，乐观并发控制）

OCC 与 Pessimistic Locking 相反。

悲观锁：

> “我觉得冲突很多，所以先锁。”

OCC：

> “我觉得冲突很少，大家先做，最后写的时候检查有没有撞车。”

适合：

```text
low contention
high read/write ratio
conflict rare
```

---

## 8.1 Version Column

给 row 增加：

```text
version
```

例如：

```text
available_seats = 1
version = 42
```

Alice 和 Bob 都读到：

```text
version = 42
```

Alice：

```sql
UPDATE concerts
SET available_seats = available_seats - 1,
    version = version + 1
WHERE concert_id = 'weeknd_tour'
  AND version = 42;
```

成功：

```text
version 42 -> 43
```

Bob 随后：

```sql
WHERE version = 42
```

已经不匹配。

所以：

```text
affected rows = 0
```

Bob 必须：

```text
re-read
retry
or tell user sold out
```

### 大白话

> 每份文件都有版本号。  
> 你读的是 v42。  
> 保存时发现别人已经改成 v43，说明你的副本过期了，不能直接覆盖。

失败重试时要重新读取最新状态并重新做业务判断，不能只把同一条旧 UPDATE 无限重放。若库存已售完，正确结果是告知用户失败；只有在新状态仍满足购买条件时才应该 retry。冲突率很高时，大量请求反复重试会造成 **retry storm（重试风暴）**，这时可能更适合使用锁、排队或限流。

---

# 9. OCC 的 version 用什么？

可以是：

```text
dedicated version integer
timestamp
business value
```

最安全：

> **Dedicated monotonically increasing version counter**

例如：

```text
42 -> 43 -> 44 -> 45
```

---

# 10. ABA Problem

为什么不推荐随便用 business value 做 version？

例如银行余额：

```text
你读到 $100
```

然后期间：

```text
$100 -> $50 -> $100
```

最后你再检查：

```text
balance still $100
```

你可能错误地以为：

```text
“没人改过”
```

但其实发生过重要变化。

这就是：

> **ABA Problem**

解决：

```text
dedicated version column
```

因为：

```text
version 42 -> 43 -> 44
```

不会回到 42。

如果没有 version column，也可以把所有读过的字段放进 `WHERE`，但更笨重。

---

# 11. Pessimistic vs Optimistic

| | Pessimistic Locking | Optimistic Concurrency |
|---|---|---|
| 核心假设 | 冲突很常见 | 冲突很少 |
| 方法 | 先锁再操作 | 先操作，写时检查 |
| Blocking | Yes | No |
| Conflict 时 | 等待 | Retry |
| Low contention | 浪费 lock 成本 | 很适合 |
| High contention | 更稳定 | Retry storm |
| 常见机制 | `SELECT ... FOR UPDATE` | version + conditional UPDATE |

一句话：

> **冲突多 → 悲观锁。**  
> **冲突少 → OCC。**

---

# 12. Isolation Levels（隔离级别）

前面的工具都有一个盲点：

> 两个 transaction 可能修改不同 rows，所以它们根本不会直接撞到同一个 row。

但它们读取的数据组合可能违反一个跨 row 的规则。

这个问题叫：

> **Write Skew**

<img width="721" height="275" alt="image" src="https://github.com/user-attachments/assets/98ebcd6c-1a53-4fd0-a3cd-dda7d84e1849" />

---

## 12.1 Write Skew 例子：On-call

规则：

```text
至少一个 engineer 必须 on call
```

当前：

```text
Alice = on call
Bob   = on call
```

Alice：

```text
看到 Bob still on call
所以自己下线
```

Bob 同时：

```text
看到 Alice still on call
所以自己下线
```

两个人改的是：

```text
不同 rows
```

所以：

```text
row lock
version check
conditional write
```

都可能看不出来。

最终：

```text
Alice off
Bob off
```

违反：

```text
至少一个人 on call
```

这个例子说明：每个 transaction 单独看都满足自己的检查，但两个 transaction 组合起来违反了全局规则。普通 row lock 只有在两个事务锁到同一行时才能互相阻塞；仅给各自修改的行加 version 也看不到对方的写入。需要 Serializable 检测读写依赖，或显式把“至少一人值班”转换成共同更新的计数/团队行。

---

# 13. 四种 Isolation Levels

| Level | 含义 |
|---|---|
| READ UNCOMMITTED | 可以看到别人未提交的数据 |
| READ COMMITTED | 只能看到已经 commit 的数据；PostgreSQL 常见默认 |
| REPEATABLE READ | 同一 transaction 多次读取同一数据保持一致；MySQL 常见默认 |
| SERIALIZABLE | 最强；结果看起来像 transaction 一个一个顺序执行 |

对于 Write Skew：

> **SERIALIZABLE 才能真正捕获。**

例如：

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT count(*)
FROM on_call
WHERE team_id = 'payments'
  AND is_active = true;

UPDATE on_call
SET is_active = false
WHERE engineer_id = 'alice';

COMMIT;
```

如果 Alice 和 Bob 同时做：

```text
其中一个 transaction 会 abort
```

应用：

```text
retry
```

---

# 14. SERIALIZABLE 的代价

SERIALIZABLE 不是免费的。

数据库必须：

```text
track reads
track writes
detect dependencies
abort conflicting transactions
```

导致：

```text
CPU / coordination cost ↑
abort / retry ↑
latency ↑
```

因此：

> **如果单 row conditional write / lock / OCC 已经能解决，就不要直接上 SERIALIZABLE。**

---

# 15. Materialize the Conflict（把冲突集中到一个 row）

系统设计非常重要的思想：

> **数据库只能保护它“看得到”的冲突。**

如果跨 row invariant 很难保护，可以把它 materialize 成一个共享 row。

例如：

```text
team_on_call_count
```

所有人下线前都更新同一个 team row。

于是原本：

```text
跨多 rows 的 invariant
```

变成：

```text
同一个 row 上的 contention
```

这样就能使用：

```text
conditional update
row lock
OCC
```

---

# 16. Distributed Lock（分布式锁）

数据库 row lock 有一个重要限制：

> **只活在一个 database transaction 里。**

不能：

```text
锁 10 分钟
等用户输入信用卡
调用 payment service
再回来
```

因为这样会：

```text
占数据库 connection
长时间 block others
stateless web servers 也无法共享这个 transaction lock
```

Ticketmaster 典型场景：

```text
用户选择 A15
系统帮他 hold 10 minutes
用户填写付款信息
```

这种 lock 必须：

```text
outlive one transaction
```

所以需要：

> **Distributed Lock / Lease**

它更像：

```text
一条可过期的数据记录
```

而不是 transaction lock。

---

# 17. Distributed Lock 方案一：Redis + TTL

例如：

```text
SET seat:A15 user123 NX EX 600
```

意思：

```text
NX = only set if not exists
EX 600 = 600 seconds TTL
```

如果 key 不存在：

```text
成功拿 lock
```

如果已经存在：

```text
失败
```

TTL 到期：

```text
Redis 自动释放
```

优点：

```text
快
简单
自动 expiration
所有 web server 都能看到
```

缺点：

> plain TTL lock 不是绝对强一致的 exclusivity guarantee。

例如 holder 因为：

```text
GC pause
network stall
```

停顿超过 TTL：

```text
lock expires
第二个 client 得到 lock
第一个 client 又恢复
```

瞬间可能出现：

```text
两个人都以为自己持有 lock
```

所以适合：

```text
soft reservation
UX seat hold
```

不适合：

```text
double-grant 会破坏核心数据
```

若租约（lease）过期后，旧持有者仍可能继续写入，就不能只依靠“我曾经拿到 Redis lock”来保护权威数据。对于高正确性要求的写入，常见增强方式是使用递增的 **fencing token（栅栏令牌）**：每次取得租约都得到更大的 token，权威存储拒绝比已见 token 更旧的写入。即便采用这种方式，最终仍应让权威数据库验证写入条件。

---

# 18. Distributed Lock 方案二：Database Columns

直接在 seat row 中：

```text
reserved_by
reserved_until
```

例如：

```sql
UPDATE seats
SET reserved_by = 'user123',
    reserved_until = NOW() + INTERVAL '10 minutes'
WHERE seat_id = 'A15'
  AND (
      reserved_until IS NULL
      OR reserved_until < NOW()
  );
```

结果：

```text
1 row updated → lock acquired
0 rows updated → someone else holds it
```

优点：

```text
不需要新基础设施
和数据 source of truth 一致
强一致更容易
```

缺点：

```text
数据库写比 cache 慢
hot seat row 会成为 contention point
```

---

# 19. Distributed Lock 方案三：ZooKeeper / etcd

这些是专门的：

> **Distributed Coordination Service**

特点：

```text
strong consistency
leader failure handling
network partition handling
lease / ephemeral node
consensus
```

etcd：

```text
Raft
```

ZooKeeper：

```text
ZAB
```

ZooKeeper 的 ephemeral node：

```text
client session 消失
lock 自动消失
```

优点：

```text
robust
处理复杂 failure scenario
```

缺点：

```text
需要额外 coordination cluster
部署维护复杂
```

---

# 20. SQL 技术与其他系统中的对应关系

| Technique | SQL | 其他系统 |
|---|---|---|
| Conditional Write | `WHERE predicate` | DynamoDB ConditionExpression, Redis SET NX, Cassandra LWT, HTTP If-Match |
| Optimistic Concurrency | `version` + `WHERE version=...` | HTTP ETag, etcd revision, DynamoDB version attribute |
| Pessimistic Locking | `SELECT ... FOR UPDATE` | mutex / distributed lock |
| Serializable Isolation | `ISOLATION LEVEL SERIALIZABLE` | 多数主要是 relational DB 能提供 |
| Distributed Lock | reservation row + TTL | Redis `SET NX EX`, ZooKeeper / etcd lease |

---

# 21. Single Source of Truth 原则

如果多个请求竞争同一个资源：

> **尽量让这个资源存在一个 authoritative store。**

Whenever possible, keep the contended resource in one authoritative store. Every technique here depends on it. If you need strong consistency under high contention, do everything you can to keep the relevant data in a single database first. Nine times out of ten that's possible. Two situations break the single-home assumption, and both live outside this pattern. If one operation must atomically span multiple services or shards (like a transfer between two sharded accounts), that's a distributed transaction, covered in Multi-step Processes. And if the same record is writable in multiple places at once (multi-leader or leaderless replication), there's no single home to defend, and you're into conflict resolution like last-write-wins, vector clocks, or CRDTs, which is a replication topic beyond our scope here.

换句话说，所有购买请求都应针对同一处权威状态做最终判断，而不能让缓存、数据库和另一个可写副本各自做决定。若业务必须同时改多个 shard/service，那已经是分布式事务或多步骤流程；若同一条记录在多个 leader 上都能写，则需要处理复制冲突（replication conflict），而不只是加锁。

例如：

```mermaid
flowchart LR
    A[Seat A15 authoritative state] --> B[PostgreSQL row]
```

所有 correctness enforcement：

```text
conditional write
lock
version
serialization
```

都发生在这个 source of truth。

不要让：

```text
Redis 说 available
DB 说 sold
另一个 service 又有另一份 writable copy
```

否则问题从 contention 变成更复杂的 replication / distributed transaction。

---

# 22. Contention vs Distributed Transaction

如果：

```text
一个 operation
必须 atomically 修改多个 services / shards
```

例如：

```text
从 shard A account 转钱到 shard B account
```

这已经不是简单 contention。

这是：

> **Distributed Transaction**

另外，如果同一份 record 可以同时在多个地方写：

```text
multi-leader
leaderless
```

就要进入：

```text
conflict resolution
last-write-wins
vector clocks
CRDT
```

这是 replication 的问题。

---

# 23. 如何选择正确方案 ⭐ 面试最重要

按下面顺序选择：

## Case 1：条件可以写进当前 row 的 WHERE

Your check is a predicate on the row you're writing: Use a conditional UPDATE and gate any follow-up work on the affected row count, whether that's a counter decrement, a status flip, or claiming a row. No explicit lock needed since the write is atomic on its own. It's the simplest thing that works, so reach for it first.

简单说：如果规则能直接写成“当前这一行仍满足什么条件”，就让数据库在同一条写入里检查并更新；后续动作必须以 affected row count 为准。这样通常比额外引入锁服务更容易维护。

例如：

```text
库存 > 0
status = available
owner IS NULL
```

使用：

> **Conditional Write**

优先级最高，最简单。

---

## Case 2：必须 read → application decide → write，而且 contention 高

You have to read, decide in application code, then write: The check isn't something a WHERE clause can express, like finding an open block of seats or checking a value on another row. Pessimistic locking with FOR UPDATE holds the rows you read across the gap, and it's predictable and easy to reason about. A good default when contention is high.

简单说：应用确实需要先读多行、计算复杂结果，再写回，而且同一资源经常被争抢时，可以在一个短事务里锁住所需的行。不要持锁调用慢的外部服务，也要准备处理死锁和锁等待超时。

例如：

```text
找连续 4 个座位
检查多个字段后决定
```

使用：

> **Pessimistic Locking**

---

## Case 3：同样是 read-decide-write，但冲突很少

Same read-decide-write, but collisions are rare: Optimistic concurrency. Tag the row with a value that changes on every write, a version counter, a timestamp, or a business value that only moves one way, and retry when your write finds it already moved. Better performance and no blocking when conflicts are infrequent.

简单说：冲突不常发生时，让请求先并行处理，提交时用版本号判断自己读到的状态是否仍然有效；若版本变化，重新读取、重新判断后再决定重试或返回失败。

使用：

> **Optimistic Concurrency Control**

version + retry。

---

## Case 4：Invariant 跨多个 rows，而且它们不会直接修改同一个 row

Your invariant spans rows that never collide: This is write skew, and the simpler tools miss it because there's no shared row to lock or guard. Reach for SERIALIZABLE isolation so the database catches the conflict, or materialize the invariant onto a single row you can lock.

简单说：若规则依赖多行组合，而并发事务各自写不同的行，单行条件写或单行 version 可能不够；可以使用 SERIALIZABLE，或把全局约束汇总到一个共同更新的行上。

例如：

```text
至少一个 engineer on-call
```

使用：

> **SERIALIZABLE**

或者：

> 把 invariant materialize 到一个共享 row。

---

## Case 5：Exclusive hold 必须跨 transaction / wait / external call

The hold has to outlive a single transaction: A distributed lock, for when exclusivity has to span a wait, a call to another service, or several steps, like reserving a seat during checkout. It's also the move for user-facing competitive flows, where a short reservation is as much about UX as correctness.

简单说：用户选择座位后要填几分钟资料，数据库事务不应一直开着；改用有明确过期时间的 reservation/lease。TTL 解决“持有者离开后资源能释放”，但核心写入仍需由权威数据源做条件校验。

例如：

```text
hold seat for 10 minutes
```

使用：

> **Distributed Lock / Lease**

---

# 24. 五种方案对比表

| Approach | Use When | Avoid When | Latency / Cost | Complexity |
|---|---|---|---|---|
| **Conditional Write** ⭐ | 条件能写进当前 row 的 predicate | decision 需要 app logic / 跨 rows | 最低，一条 atomic write | Low |
| **Pessimistic Locking** | read-decide-write；高 contention | 冲突少；conditional write 已足够 | 会 blocking | Low |
| **Optimistic Concurrency** | read-decide-write；冲突少 | 高 contention，retry 很多 | 无冲突时很低，冲突时有 retry | Medium |
| **SERIALIZABLE** | write skew / cross-row invariant | hot high-contention path | 更高；tracking + abort/retry | Medium |
| **Distributed Lock** | exclusivity 跨 wait / service call / 多步骤 | 单 transaction 内能解决 | 取决于实现 | Medium |

---

# 25. 面试 Recognition Signals

看到这些题，要主动想到 contention：

### 多人竞争有限资源

```text
concert ticket
auction
flash sale
driver matching
```

### 防止 double-booking / double-charging

```text
seat reservation
payment
meeting room
```

### 高并发下保持 correctness

```text
bank balance
inventory
collaborative editing
```

### 同一 operation 可能被多个 server 同时执行

```text
distributed race condition
```

面试时最好主动说：

> “This resource has contention because multiple users may update the same state concurrently, so I need a coordination mechanism.”

---

# 26. 常见面试场景怎么选

## Online Auction

适合：

> **Optimistic Concurrency**

可以把：

```text
current high bid
```

作为 monotonic business value / version。

因为 bid：

```text
只会上升
```

没有 ABA 风险。

---

## Ticketmaster

重点不只是 row lock。

更好的 UX：

> **10-minute temporary reservation**

用户一选座：

```text
立刻 hold
```

避免填完 payment 才发现座位没了。

使用：

```text
distributed lock / reservation + TTL
```

---

## Banking / Payment

同一个 DB 内：

```text
Pessimistic Locking
or
OCC
```

如果跨 shard / service：

```text
Distributed Transaction
```

---

## Ride Sharing

司机收到 ride request：
## Common Interview Scenarios — Contention

| System | 大家在竞争什么？ | 主要问题 | 推荐方案 | 为什么？ | 面试一句话 |
|---|---|---|---|---|---|
| **Online Auction** | 同一个 item 的 `current_high_bid` | 多个人同时出价，可能基于相同旧价格更新 | **Optimistic Concurrency Control (OCC)** | Bid 冲突通常在 write 时检测即可；可以把 `current_high_bid` 当作 version，因为 bid 只会上升，不会有 ABA 问题 | Multiple bidders may update the same item concurrently, so I would use OCC and condition the update on the expected current high bid. |
| **Ticketmaster / Event Booking** | 同一个 `seat` | 两个人同时选 A15；用户付款过程中座位可能被别人抢走 | **Temporary Reservation + Distributed Lock + TTL** | 用户选座后立即 hold，例如 10 分钟，让用户有时间完成 checkout；TTL 到期自动释放 | I would temporarily reserve the selected seat with a 10-minute TTL so the user doesn't lose it during checkout. |
| **Banking / Payment** | 同一个 account / balance | 多个 transaction 同时修改余额，可能 lost update / overdraft | **Pessimistic Locking or OCC**（单 DB） | 钱必须保证 correctness；同一 DB 内可以通过 row locking 或 version check 协调并发修改 | If the accounts live in one database, I would use row locking or OCC to protect concurrent balance updates. |
| **Banking 跨 Service / Shard** | 多个 source of truth | 一次转账必须同时修改不同 service / shard | **Distributed Transaction / Multi-step Process** | 这已经不只是“大家抢一个 row”，而是一次 operation 要跨多个 source of truth | Once the transfer spans multiple services or shards, this becomes a distributed transaction problem rather than simple contention. |
| **Ride Sharing Dispatch** | 同一个 `driver` | 多个 ride request 同时分配给同一个司机 | **Temporary Status Reservation + TTL** | 把司机设成 `pending_request`；例如 10 秒没人响应就自动过期，重新变成可分配 | I would temporarily mark the driver as `pending_request` with an expiration time to prevent multiple simultaneous assignments. |
| **Flash Sale / Inventory** | 同一个商品的 `inventory` | 大量用户同时抢有限库存，可能 oversell | **OCC + Temporary Cart Hold** | 用 version 控制库存更新；加入购物车后用 TTL 临时 hold，降低 checkout 阶段竞争 | I would use OCC for inventory updates and temporary TTL-based cart holds during checkout. |
| **Yelp / Review System** | 同一个 business 的 `avg_rating` / `review_count` | 多个 review 同时更新 aggregate，可能互相覆盖 | **Optimistic Concurrency Control** | 使用 dedicated `version`；只有 version 仍等于读取时的值才更新，否则 retry | I would use a version column when updating aggregate ratings so concurrent reviews don't overwrite each other's updates. |



# 27. 不要过度设计

常见错误：

> 一看到并发就上 Redis Distributed Lock。

如果：

```text
single DB transaction
row lock
OCC
conditional update
```

已经能解决：

不要增加新的 distributed component。

原因：

```text
更多 infrastructure
更多 failure modes
更多 operational complexity
```

---

## Low Contention

例如：

```text
管理员偶尔修改 product description
```

使用：

```text
OCC + retry
```

足够。

---

## Single-user operation

例如：

```text
private todo list
user preferences
private personal document
```

没有 contention：

```text
不需要 coordination
```

---

## Read-heavy, write-rare

通常：

```text
simple OCC
```

即可。

---

# 28. Hot Resource / Celebrity Problem

如果：

```text
所有人都写同一个 row
```

普通 scaling 技术会失效。

例如：

```text
Taylor Swift concert
rare eBay collectible
celebrity follower count
```

为什么？

### Sharding 不行

因为：

```text
所有人还是写同一个 key / row
```

### Load Balancer 不行

只是把请求分到不同 app server：

```text
最终还是打同一个 DB row
```

### Read Replica 不行

因为：

```text
这里是 write contention
```

---

# 29. Queue-Based Serialization

如果 hot resource 必须 strong consistency：

可以：

```text
```mermaid
flowchart TD
    A[Requests] --> B[Queue partition for this resource]
    B --> C[Single Worker] --> D[DB]
```
```

让所有该资源的 writes：

```text
按顺序处理
```

这样：

```text
```mermaid
flowchart LR
    A[Concurrent contention] --> B[Serial execution]
```
```

Queue 还能：

```text
吸收突发流量
```

### Trade-off

缺点不是只有 latency：

> **Throughput 也被单 worker 上限限制。**

需要：

```text
standby / failover
```

但对于极端 hot key：

```text
串行可能比大家互相锁死更稳定
```

---

# 30. 面试决策口诀 ⭐

```mermaid
flowchart TD
    A{Predicate fits in WHERE?}
    A -->|Yes| B[Conditional Write]
    A -->|No: read / decide / write; high conflict| C[Pessimistic Lock]
    A -->|No: read / decide / write; rare conflict| D[Optimistic Concurrency]
    A -->|Cross-row invariant / Write Skew| E[SERIALIZABLE or materialize conflict on one row]
    A -->|Hold spans transaction, wait, or external call| F[Distributed Lock / Lease]
    A -->|One extremely hot resource needs ordering| G[Queue-Based Serialization]
```

---

# 31. 一句话总纲

> **处理 contention 的核心不是“上锁”，而是先找出真正被竞争的资源，把 correctness 放在它的 single source of truth 上，然后选择最简单、最匹配冲突形状的协调机制。**

---

# 32. 面试英文模板

> This resource is highly contended because multiple users may update the same state concurrently. I would first keep the authoritative state in a single datastore. If the rule can be expressed as a predicate on the row being updated, I would use an atomic conditional write. If the application needs to read, make a decision, and then write, I would use pessimistic locking under high contention or optimistic concurrency with version checks when conflicts are rare. For invariants that span multiple rows, I would consider SERIALIZABLE isolation or materialize the invariant onto a single row. If exclusivity must outlive a single database transaction, such as holding a ticket for ten minutes, I would use a distributed lease with TTL. For an extremely hot resource that requires strict ordering, I may serialize writes through a queue.

---

# 33. 最终记忆图

```mermaid
flowchart TD
    A{Contention: can the rule fit in one WHERE predicate?}
    A -->|Yes| B[Conditional Write]
    A -->|No: complex read / decide / write; high conflict| C[Pessimistic Lock]
    A -->|No: complex read / decide / write; rare conflict| D[Optimistic Concurrency Control]
    A -->|Cross-row invariant / write skew| E[SERIALIZABLE]
    A -->|Hold beyond one transaction| F[Distributed Lock]
    A -->|Single extremely hot resource; strict ordering| G[Queue-Based Serialization]
```
