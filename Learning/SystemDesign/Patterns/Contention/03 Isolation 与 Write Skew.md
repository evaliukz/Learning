# 03 — Transaction Isolation 与 Write Skew

## 1. 事务的重点不只是全部成功或全部失败

一家医院的值班表规定：至少一名医生必须在岗。Alice 和 Bob 都在岗，他们同时请假。Alice 看到 Bob 在岗，认为可以请假；Bob 看到 Alice 在岗，也认为自己可以请假。两人改的是不同的行，最后却没有医生值班。

这是 **Write Skew（写偏斜）**：两个事务各自的判断看起来合理，合在一起破坏了跨行不变量。

| Engineer | Initial state | Alice's write | Bob's write | Final state |
|---|---|---|---|---|
| Alice | ON | OFF | — | OFF |
| Bob | ON | — | OFF | OFF |

```mermaid
sequenceDiagram
    participant A as Alice transaction
    participant D as On-call DB
    participant B as Bob transaction
    A->>D: Read active engineers
    D-->>A: Alice and Bob
    B->>D: Read active engineers
    D-->>B: Alice and Bob
    A->>D: Set Alice OFF
    B->>D: Set Bob OFF
    Note over D: Under snapshot isolation both may commit
    Note over D: Invariant broken - no engineer on call
```

为什么之前的单行版本检查不起作用？因为 Alice 只改 Alice 的 version；Bob 只改 Bob 的 version。两个版本都正确，却没有任何共同的写入点。

显式锁也不是完全无能为力：如果两人都正确锁住完整的决策所依赖的数据，或锁住同一个 team guard 行，就可以阻止这类竞争。但只锁自己要改的那一行是不够的；动态集合（新增行、删除行、范围查询）还需考虑 predicate / phantom 等问题。

**重点：不仅要保护你写的东西，也要保护你做决定时依赖的事实。**

## 2. 四个隔离级别，用看账本来理解

Isolation Level 定义并发事务之间允许哪些可见性与行为。以下先介绍 SQL 标准的概念，再补充数据库实现差异。

| 隔离级别 | 大白话 | 你可能看到什么 |
|---|---|---|
| READ UNCOMMITTED | 别人没确认的草稿也能看 | Dirty Read 等 |
| READ COMMITTED | 只读已经确认的账本 | 两次查询结果可能不同 |
| REPEATABLE READ | 重读同一数据不被别人更新干扰 | 标准仍允许 phantom；具体实现不同 |
| SERIALIZABLE | 最终结果等价于某个串行执行顺序 | 不允许不可串行化的成功结果 |

常见实现中 PostgreSQL 默认 READ COMMITTED；MySQL InnoDB 通常默认 REPEATABLE READ。PostgreSQL 的 READ UNCOMMITTED 实际按 READ COMMITTED 处理，其 REPEATABLE READ 使用快照隔离并防止普通快照读的 phantom，但仍可能 Write Skew。MySQL 的锁定读和普通一致性读语义也有区别。不要将一张通用表当作所有数据库的行为合同。

### Dirty Read（脏读）

同事尚未完成报销登记，你看见他写的草稿「账户少了 $100」，但他后来取消了操作。你用一笔从未正式存在过的金额做了决定。

```mermaid
sequenceDiagram
    participant A as Writer
    participant D as DB
    participant B as Reader
    A->>D: Write tentative balance 900
    B->>D: Read uncommitted balance
    D-->>B: 900
    A->>D: ROLLBACK
    Note over D: Actual balance remains 1000
```

### Non-repeatable Read（不可重复读）

你两次查看同一本已确认的账本。第一次 $1,000；另一人提交扣款后，第二次 $900。都是真实的已提交数据，但同一事务内两次结果不同。

### Phantom Read（幻读）

你查「所有价格低于 $100 的商品」有 10 条，别人新插入符合条件的商品并提交，再查有 11 条。变化的不仅是某行内容，而是满足查询条件的集合。

### Write Skew（写偏斜）

医生值班问题不是读到脏数据，也不是一定要在事务内重复查询。两人各自读同一个一致快照，仍然可能做出相互冲突的决定。

## 3. Serializable 不是只能一次运行一个事务

下面用同一值班业务对照理解。普通隔离级别可能容许事务重叠并都提交；Serializable 可以并行执行无冲突事务，但不能让不等价于任何串行顺序的结果一起提交。

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant D as Serializable DB
    participant B as Transaction B
    A->>D: Read schedule, see 2
    B->>D: Read schedule, see 2
    A->>D: Set Alice OFF
    B->>D: Set Bob OFF
    A->>D: COMMIT
    B->>D: COMMIT
    D-->>A: Commit succeeds in this example
    D-->>B: Serialization failure
    B->>D: Retry entire transaction
    D-->>B: Only Bob remains active
    Note over B: Reject request to step down
```

思考如果顺序执行：Alice 先请假，那么 Bob 再检查时就知道自己不能请假。反过来也一样。没有任何合法串行顺序能让两人都请假。因此数据库必须阻止这一结果。具体实现可能让不同事务成为失败者，也可能在 COMMIT 之前报错。

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT COUNT(*) FROM on_call
WHERE team_id = 'payments' AND is_active = true;
-- 应用确认当前工程师在岗且 active_count > 1
UPDATE on_call SET is_active = false
WHERE team_id = 'payments' AND engineer_id = 'alice'
  AND is_active = true;
-- 检查受影响行数；不满足业务规则则 ROLLBACK
COMMIT;
```

应用应捕获 serialization failure（PostgreSQL 常见 SQLSTATE 40001），重新开始整个事务，而不是只重试 COMMIT 或使用之前查询的值。所有可能破坏不变量的操作（新增、移除、调整 team）都必须采用兼容的保护协议。

## 4. MVCC 和 Serializable（工程拓展）

MVCC = Multi-Version Concurrency Control，多版本并发控制。像图书馆保存不同修订版的账本，读者可以看某一时刻的稳定版本，写者不用总等读者看完。

Snapshot Isolation 可以让事务看到一致快照，避免一些读异常，但一致快照不自动等于可串行化。Serializable 可以用严格锁定，也可以通过追踪读写依赖并让危险事务中止实现（例如 PostgreSQL SSI）。

Serializable 的成本取决于工作负载：额外依赖追踪、锁等待、事务中止、重试；不能简单地说所有请求延迟固定增加多少。不要对所有系统路径都使用最高隔离级别作为默认答案。

## 5. 更便宜的方案：把跨行不变量变成一个共享行

把整个 team 想象成一个值班群，群管理员手里有一本「剩余人数」的权威账本。谁请假都先让管理员核对人数。

```mermaid
flowchart LR
    A[Alice leave] --> T[(Team guard row)]
    B[Bob leave] --> T
    T --> R1[Alice roster row]
    T --> R2[Bob roster row]
```

方案 A：每个修改值班状态的事务先锁 team 行，然后读取并判断 roster。这一行作为共同的 mutex。使用能保证锁后读到正确当前状态的事务语义，例如 PostgreSQL READ COMMITTED 下先锁后用下一条查询；不要盲目在旧快照中复用之前读的结果。

方案 B：维护 `active_count`，条件扣减时要求大于 1，并在同一事务中更新具体工程师行。如果工程师不在岗、重复请假、任一写入失败，都回滚。入职、离职、换班都必须同步维护计数，避免 derived count 漂移。

```sql
BEGIN;
UPDATE teams SET active_count = active_count - 1
WHERE team_id = 'payments' AND active_count > 1;
-- 必须检查 affected rows = 1，否则 ROLLBACK
UPDATE on_call SET is_active = false
WHERE team_id = 'payments' AND engineer_id = 'alice'
  AND is_active = true;
-- 必须检查 affected rows = 1，否则 ROLLBACK
COMMIT;
```

Trade-off：将复杂规则收敛到一个行简化了正确性证明，但该行可能成为热点。业务规则若天然跨很多独立资源，不一定能廉价物化。

## 6. 从面试角度区分两个词

| | Isolation | Distributed Consistency |
|---|---|---|
| 核心问题 | 并行事务产生的结果是否合法 | 不同节点读写如何呈现同一份数据 |
| 常见词 | Serializable, Snapshot Isolation | Linearizability, Eventual Consistency |
| 例子 | 两名医生同时离岗 | 主从副本能否马上读到新排班 |

Serializable 不自动等于所有跨节点读取都满足实时顺序；Strict Serializability 才额外包含相应的实时顺序保证。面试先说明具体需要什么，不必用一个 Strong Consistency 包打天下。

跨多个权威数据库的转账已经进入 Distributed Transaction 范围，需要另外分析 2PC、Saga、数据模型、补偿；多主可写的同一记录还涉及冲突解决。某些分布式数据库也支持强事务隔离，不能笼统说 NoSQL 或分布式存储都不支持 Serializable。

## 7. 面试英文模板

> This invariant spans multiple rows. A version check on each individual row is not enough to prevent write skew. I'd use serializable transactions with retry, or materialize the invariant on a shared guard row if that fits the data model.

口诀：**同一行守行，跨行守规则；没有共同冲突点，就创造一个，或者让数据库追踪依赖。**
