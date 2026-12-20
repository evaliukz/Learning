我觉得你现在学习 System Design，最值得突破的一个地方，就是把**技术名词之间的层级关系**理清楚。

你之所以觉得 Contention 难以掌握，是因为乐观锁、悲观锁、ABA、Reservation、Serializable 这些概念，实际上分属于不同层次。把它们当成并列的解决方案去记忆，很容易混乱。

我也把下面的心法、14 种面试题型、技术组合和反例整理成了笔记。

📥 [Contention-Playbook.md](https://chatgpt.com/library?file_id=libfile_866ae913151c8191b696ea5577fd24b8&account_id=personal)

---

# 一、Contention 的本质

你的理解已经很接近了。

**Concurrency 是多人同时做事，Contention 是多人争抢同一份有限资源，Concurrency Control 是协调这些操作，保证业务规则不被破坏。**

| 场景 | Concurrency | Contention |
|---|---|---|
| 两个人同时买不同座位 | ✅ | 通常没有 |
| 两个人同时买同一个座位 | ✅ | ✅ |
| 两个线程同时修改一个变量 | ✅ | ✅ |
| 两个 Worker 同时领取一个 Job | ✅ | ✅ |
| 十个 AI Agent 抢最后一块 GPU | ✅ | ✅ |

所以它可以发生在任何层面。

| 层面 | 共享资源 |
|---|---|
| Single Process | 内存变量 |
| Multi-thread | Shared Memory |
| Multi-process | 文件、数据库记录 |
| Distributed System | 数据库、分布式锁、共享资源 |
| AI Infrastructure | GPU、KV Cache、计算额度 |

在 System Design 面试中，你最常遇到的确实是**多个 Server、Worker、Process 操作同一份数据库状态**。

```mermaid
flowchart LR
    A["Server A"] --> D["Concurrency Control"]
    B["Server B"] --> D
    C["Server C"] --> D
    D --> E[("Shared State")]
    classDef core fill:#dbeafe,stroke:#2563eb,color:#173e70
    class D core
```

至于需要多少个 Process、多少张 Flowchart，其实并不重要。

一个包含十个步骤的 Workflow，可能只有其中一步存在 Contention。一个只有两行代码的程序，也可能存在严重的并发问题。

**以后看到架构图，重点找多个操作汇聚到同一个共享资源的地方。**

---

# 二、所有并发问题，都可以从一个动作开始理解

几乎所有典型的业务并发问题，都可以先抽象成三个步骤。

**Read → Decide → Write**

例如买票。

1. Read，看到还有一张票。
2. Decide，判断自己可以买。
3. Write，扣库存，创建订单。

最大的危险就发生在 Read 和 Write 之间。

```mermaid
sequenceDiagram
    participant A as Alice
    participant DB as Database
    participant B as Bob
    A->>DB: Read 库存
    DB-->>A: 1
    B->>DB: Read 库存
    DB-->>B: 1
    Note over A,B: 两个人都认为自己可以买
    A->>DB: Write 库存为 0 并出票
    B->>DB: Write 库存为 0 并出票
    Note over DB: 库存虽然是 0 却卖出了两张票
```

所以，整个并发控制的底层心法可以浓缩成一句话。

> **在决定真正生效的那一刻，做这个决定所依赖的条件，必须仍然成立。**

接下来所有技术，都可以围绕这句话理解。

---

# 三、这些概念到底是什么关系？

这是整篇最重要的一张表。

| 层次 | 技术名词 | 大白话 |
|---|---|---|
| 🎯 保护目标 | Invariant | 永远不能违反的业务规则 |
| 🔴 错误现象 | Race Condition | 执行顺序不同导致错误 |
| 🔴 错误现象 | ABA | 变过又变回来，骗过了检查 |
| 🔴 错误现象 | Write Skew | 各自修改不同数据，合起来却错了 |
| 🔵 基础工具 | Conditional Write | 满足条件才能修改 |
| 🔵 基础工具 | CAS | 等于预期值才能替换 |
| 🔵 基础工具 | Transaction | 多个操作一起成功或失败 |
| 🟢 协调策略 | Pessimistic Lock | 先锁，再判断 |
| 🟢 协调策略 | Optimistic Lock | 先判断，最后验证 |
| 🟢 调度策略 | Queue Serialization | 大家排队，一个一个处理 |
| 🟣 正确性保证 | Serializable | 最终效果等价于某种串行执行 |
| 🟠 业务机制 | Reservation | 给用户暂时保留资源 |
| 🟠 协调机制 | Lease | 有期限的使用权 |
| 🟠 保护机制 | Fencing Token | 防止过期持有者继续乱写 |
| 🟠 重试机制 | Idempotency | 同一件事重复执行不会重复生效 |

所以，**ABA 和 Write Skew 是疾病，Locking 是治疗手段，Serializable 是疗效标准。**

它们当然可以组合使用。

---

# 四、真正需要掌握的四种基础策略

我建议你先把以下四种思路练成本能。

## Strategy 1：合起来做

**Conditional Write / Atomic Operation**

把检查和修改合成一个原子操作。

```sql
UPDATE inventory
SET stock = stock - 1
WHERE product_id = 123
AND stock > 0;
```

数据库在修改时判断条件。

- 更新一行，成功。
- 更新零行，没有抢到。

生活例子就是售货机。有货才允许出货。

**适合简单、明确、能够一次判断的条件。**

---

## Strategy 2：先锁住

**Pessimistic Locking**

```sql
BEGIN;

SELECT *
FROM seats
WHERE seat_id = 15
FOR UPDATE;

-- 检查并完成业务修改

COMMIT;
```

生活例子就是试衣服时，先让店员把衣服留在柜台后面，别人暂时买不走。

适合需要读取、计算、再修改，而且冲突较频繁的短事务。

代价是等待、阻塞、死锁。

---

## Strategy 3：最后再验

**Optimistic Concurrency Control**

先读取数据。

```text
stock = 10
version = 7
```

计算完成后再提交。

```sql
UPDATE inventory
SET stock = 9,
    version = version + 1
WHERE product_id = 123
AND version = 7;
```

别人如果已经修改过，版本变成了 8，你的修改就会失败。

生活例子就是编辑共享文档，保存时发现同事已经修改了它，需要重新加载。

**乐观锁常见实现 = Version Number + Conditional Write。**

它们本身就存在组合关系。

---

## Strategy 4：排队做

**Queue-based Serialization**

```mermaid
flowchart LR
    A["Request A"] --> Q["按资源排队"]
    B["Request B"] --> Q
    C["Request C"] --> Q
    Q --> W["单个顺序执行者"]
    W --> DB[("Database")]
```

同一个资源的请求依次执行。

适合大量请求集中争抢同一资源，或者业务明确要求按顺序处理。

代价是排队延迟和单个热点的吞吐限制。

队列仍然需要考虑重复投递、Worker 接管和绕过队列的写操作。

---

## 四种策略极简记忆表

| 策略 | 心法 | 代价 |
|---|---|---|
| Conditional Write | 合起来做 | 受限于可表达的条件 |
| Pessimistic Lock | 做之前锁 | 等待 |
| Optimistic Lock | 做之后验 | 重做 |
| Serialization | 排着队做 | 延迟 |

**合、锁、验、排。**

这四个字可以作为你并发控制的第一层记忆。

---

# 五、ABA、Write Skew、Serializable 如何融入这套心法？

它们分别暴露了两种容易忽略的错误，以及一个更完整的正确性标准。

## 1. ABA：检查的内容不够

你预约了一张票。

| 时间 | 状态 | Version |
|---|---|---|
| T1 | Available | 1 |
| T2 | Reserved | 2 |
| T3 | Available | 3 |

状态又变回 Available，但已经经历了一次新的变化。

如果业务要求中间没有发生过修改，只比较状态就不够，需要比较 Version。

如果业务要求必须是同一次预约，就需要比较 Reservation ID。

**ABA 的心法是，值相同不代表历史相同，也不代表还是同一次操作。**

当然，如果只关心现在有没有空座，中间发生过什么并不影响决定，就无须专门防 ABA。

## 2. Write Skew：保护的范围不够

假设你和同事同时 On-call。

公司的规定是至少一个人值班。

- 你看到同事在岗，决定下班。
- 同事看到你在岗，也决定下班。
- 你们分别修改自己的记录。
- 最后没有人值班。

两个人甚至没有修改同一条记录。

所以，只锁自己的记录或者只检查自己的 Version，都可能失败。

解决方式包括：

- 锁住判断所依赖的完整记录集合。
- 建立一条 Team 共享记录，原子维护剩余值班人数。
- 使用 Serializable Transaction。

**Write Skew 的心法是，保护做决定所依赖的数据，范围可能大于实际修改的数据。**

## 3. Serialization 与 Serializable

| | Serialization | Serializable |
|---|---|---|
| 中文 | 串行执行 | 可串行化 |
| 本质 | 执行方式 | 正确性保证 |
| 是否允许并发 | 同一队列中的操作依次执行 | 可以 |
| 实现 | Queue、Single Writer | 锁、冲突检测等 |
| 记忆 | 真的一个一个办 | 效果等同于一个一个办 |

在 Serializable 隔离级别下，数据库可以允许事务并发运行，但不能让无法等价于任何串行顺序的结果一起成功提交。发生冲突时，可能需要重新执行整个事务。[PostgreSQL · Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

---

# 六、万能模板与面试题型对应表

这张表建议你重点反复看。

| 面试官提到的要求 | 立即联想到的方案 | 典型题目 |
|---|---|---|
| Only one winner | Conditional Write / Unique Constraint | 抢票、抢用户名 |
| Never go negative | Atomic Conditional Update | 库存、余额 |
| All or nothing | Transaction + 条件检查 | 转账、四张连座 |
| Concurrent editing | OCC + Version | 文档编辑 |
| Reject stale updates | Version + CAS | 配置更新 |
| Frequent conflicts | 短事务 + Pessimistic Lock | 热点库存 |
| Hold for 10 minutes | Reservation + Expiration | Ticketmaster |
| Prevent stale cancellation | Reservation ID + Conditional Write | ABA |
| Cross-row constraints | Guard Row / Serializable | 医生值班 |
| No overlapping bookings | 区间约束 / 统一锁资源 | 酒店、会议室 |
| Strict per-key ordering | Queue + Serialization | 拍卖、账户操作 |
| High contention | Rate Limiting + Queue + Atomic Write | 秒杀 |
| Worker crash recovery | Lease + Fencing Token | Job Scheduler |
| Duplicate requests | Idempotency Key | 支付 |
| Reliable handoff | Transactional Outbox + Relay + Idempotency | Multi-step Job |

---

# 七、哪几种组合最值得当成万能模板？

## 模板 A：最基础、覆盖面最广

**Conditional Write + Transaction**

适用于大量单数据库业务竞争。

例如：

- 抢票
- 扣库存
- 扣余额
- 领取任务
- 使用优惠券

能在数据库里一次解决的业务竞争，优先考虑这个模板。

## 模板 B：防止旧数据覆盖

**Version + Conditional Write + Retry**

适用于：

- 文档编辑
- 商品价格更新
- 用户配置
- Workflow 状态更新

这就是乐观并发控制的常见实现。

## 模板 C：长时间资源占用

**Reservation + Expiration + Ownership Check + Conditional Write**

适用于：

- Ticketmaster
- 酒店预订
- 租车
- 临时占用资源

不要为了用户十分钟的付款时间，持有十分钟的数据库事务锁。[PostgreSQL · Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)

## 模板 D：分布式任务执行

**Lease + Fencing Token + Idempotency**

适用于：

- Distributed Job Scheduler
- Multi-worker Processing
- Web Crawler
- AI Agent Tool Execution
- Leader Failover

## 模板 E：超级热点

**Rate Limiting + Queue + Serialization + Conditional Write**

适用于：

- 秒杀
- 抢演唱会票
- 超热门商品
- 热点资源分配

这里每一层都有独立的作用。限流保护系统，队列吸收高峰，串行减少冲突，条件写入守住最终正确性。

---

# 八、Lease + Fencing Token + Idempotency 是万能的吗？

你的这个联想很有价值。它确实是一套非常强的**分布式任务接管与防重复执行模板**。

但它无法覆盖所有并发问题。

| 技术 | 防止什么 | 大白话 |
|---|---|---|
| Lease | Worker 死亡后永久占用资源 | 使用权有期限 |
| Fencing Token | 旧 Worker 恢复后覆盖新结果 | 新工作证生效后拒绝旧工作证 |
| Idempotency | 同一操作重复生效 | 同一张单只做一次 |
| Conditional Write | 不同请求争抢同一资源 | 有资格才能拿 |
| Serializable | 多个事务共同破坏业务规则 | 整体结果必须合理 |

Fencing Token 必须由实际接受写入的资源端检查。Idempotency 则需要覆盖真正产生业务效果的操作。[Martin Kleppmann · How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) · [AWS · Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

你可以通过三个反例彻底理解它们的区别。

### 反例一：有 Idempotency，仍然超卖

Alice 和 Bob 都买最后一张票。

两人的 Idempotency Key 不同。

每个人都只成功一次，最后还是卖出了两张票。

需要 Conditional Write。

### 反例二：有 Lock，仍然重复扣款

Alice 的支付请求成功了，但网络超时，又发送一次。

两个请求严格排队拿锁。

第一次扣 $100，释放锁，第二次再扣 $100。

需要 Idempotency。

### 反例三：有 Lease，仍然发生错误写入

Worker A 获得十秒租约，执行时卡住。

Worker B 接管并写入新结果。

Worker A 恢复，又把旧结果写回去。

需要 Fencing Token 或等价的当前所有权校验。

所以，请记住这张极简表。

| 情况 | 对策 |
|---|---|
| 不同人抢同一个东西 | Concurrency Control |
| 同一件事来了很多次 | Idempotency |
| 旧负责人回来继续操作 | Fencing Token |
| 负责人消失了 | Lease |
| 不同操作合起来违反规则 | Serializable / 共同判断点 |

---

# 九、最终万能选型 Flowchart

```mermaid
flowchart TD
    A["发现共享资源"] --> B["确定业务不变量"]
    B --> C{"单次原子操作能守住规则？"}
    C -->|能| D["Conditional Write"]
    C -->|不能| E{"规则涉及多个记录？"}
    E -->|是| F["共同判断点或 Serializable"]
    E -->|否| G{"冲突是否频繁？"}
    G -->|低| H["Optimistic Lock"]
    G -->|高| I["Pessimistic Lock"]
    D --> J["按业务要求增加保护"]
    F --> J
    H --> J
    I --> J
    J --> K["高峰争抢：限流与排队"]
    J --> L["长期占用：Reservation"]
    J --> M["任务接管：Lease 与 Fencing"]
    J --> N["请求重试：Idempotency"]

    classDef core fill:#dbeafe,stroke:#2563eb,color:#173e70
    classDef extra fill:#dcfce7,stroke:#16a34a,color:#14532d
    class D,F,H,I core
    class K,L,M,N extra
```

这是面试时的起手思路。实际题目可以同时命中多个分支。

---

# 十、怎样把并发真正内化成自己的认知？

我建议你以后每遇到一道 System Design 题，就在脑子里做以下四次模拟。

| 模拟动作 | 暴露的问题 | 对应技术 |
|---|---|---|
| **暂停**：我读完，别人先改完 | Race Condition | Lock、Conditional Write |
| **还原**：别人改掉，又改回来 | ABA | Version、Reservation ID |
| **分开**：两个人分别改不同的记录 | Write Skew | Serializable、Guard Row |
| **重复**：执行完没收到回执，再执行一次 | Duplicate Execution | Idempotency |

你之前学 Reliable Processing 时，我给你的心法是：

> 假如此刻机器突然断电，系统如何继续？

今天学习 Concurrency Control，我建议你建立另一个同样重要的思维习惯：

> **假如此刻我暂停执行，让另一个人先做完，再回来继续执行，我之前的判断还成立吗？**

这两个思维模型，可以贯穿非常多的分布式系统设计题。

- **断电思维**，训练 Reliability。
- **插队思维**，训练 Concurrency。
- **重复思维**，训练 Idempotency。

以后看到新题，先在脑子里模拟断电、插队、重复。很多技术方案就能够自己推导出来了。
