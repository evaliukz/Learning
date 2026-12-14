# Job Scheduler System Design

> 核心心智模型：
> **DB 负责"别忘了未来有哪些活"，
> Watcher提前把快到点的活搬进 Queue，
> Queue 负责"到点叫 Worker"；
> Worker 挂了靠Visibility Timeout 重新派活；
> 因为可能重复执行，所以 Task 必须Idempotent。**

## 先看懂这道题：四个名词

| 名词 | 初学者可以这样理解 | 例子 |
|---|---|---|
| Task | 可执行的工作类型或处理逻辑 | `send_email` |
| Job | 用户保存的一条计划 | “每天上午 10 点发日报” |
| Execution | 某一次实际运行 | “周一上午 10 点的日报” |
| Run/attempt | 某次执行的尝试次数；失败重试时可能有多次 | 第一次 Worker 崩溃，第二次重新执行 |

本文按“先按时找到工作，再可靠地交给 Worker，最后处理失败和重复”这条因果链展开。面试回答时，先讲方案解决什么问题，再讲它的限制和补救方式。

## 1. Requirements

### Functional

-   Users should be able to schedule jobs to be executed immediately, at a future date, or on a recurring schedule (ie. "every day at 10:00 AM").
-   Users should be able monitor the status of their jobs.

### Non-functional

-   The system should be highly available (availability > consistency).
-   The system should execute jobs within 2s of their scheduled time.
-   The system should be scalable to support up to 10k jobs per second.
-   The system should ensure at-least-once execution of jobs.

------------------------------------------------------------------------

## 2. 要和Interviewer讨论definition是什么？ 

-   `Task` 是可复用的工作定义，例如 `send_email`
-   `Job` 是带 schedule 和parameters 的具体任务实例

为什么 Job Definition 和 Execution Instance 要分开？

Recurring job 例如"每天 10 点发报告"只有一个 Job definition，但每天都有一个具体 Execution：

```mermaid
flowchart TD
    A[Job definition: Daily Report at 10 AM] --> B[Mon 10:00 Execution]
    A --> C[Tue 10:00 Execution]
    A --> D[Wed 10:00 Execution]
```

所以：

``` text
Jobs table
- job_id
- user_id
- task_id
- schedule
- parameters

Executions table
- time_bucket
- execution_time + job_id
- job_id
- user_id
- status
- attempt
```

这样不需要不断扫描、计算数据库里所有 CRON expressions才知道"接下来谁该执行"。

------------------------------------------------------------------------

## 3. Time Bucket 与 Hot Partition

最重要的 access pattern 是：接下来几分钟有哪些 executions 要运行？

因此用 execution time 的 hour bucket 做 partition key：

``` python
time_bucket = (execution_time // 3600) * 3600
```

例如，若 execution time 是 `10:17:23`，按小时分桶后会落在 `10:00` 这个 bucket。Watcher 查询当前和下一个时间 bucket，就能找到近期任务，而不必扫描所有未来日期。

查询 upcoming jobs 只需 current/next bucket。

但 10K jobs/sec 时，当前小时的 writes 全打到同一个 bucket，会形成：

```mermaid
flowchart TD
    A[Current Hour] --> B[Same Partition] --> C[🔥 Hot Partition]
```

解决：**Write Sharding**

``` text
10AM#shard_0
10AM#shard_1
...
10AM#shard_N
```

写入随机分散；读取时并行 query 当前 bucket 的所有 shards，再 merge。

**记忆：Time bucket 优化读；Write sharding 解决它制造的写热点。**

具体来说，写入时可按 job ID 或随机数选择 `shard_0` 到 `shard_N`；查询一个小时的任务时，把这些 shard 并行读出，再按 `execution_time` 合并排序。分片数越多，写入越分散，但读取时需要 fan-out 到更多分片，二者需要权衡。

------------------------------------------------------------------------

## 4. 为什么不能每 2 秒 Poll DB？

为了 ±2 秒 precision，直觉方案是：

```mermaid
flowchart LR
    A[Every 2 seconds] --> B[Query DB for due jobs]
```

但 10K jobs/sec 意味着一次可能处理约 20K jobs，还包括 DB latency、network、serialization、dispatch 和 worker startup。

所以 DB polling frequency 会直接限制 scheduling precision，并给 DB 带来持续重负载。

因此引出这道题最关键的 Senior 设计：

# Two-Phase Scheduler

------------------------------------------------------------------------

## 5. Two-Phase / Two-Layer Scheduling

### Phase 1 --- Durable Long-Term Scheduling

DB 保存所有未来 Execution。

Watcher 周期性查询：

``` text
未来约 5 分钟要执行的 jobs
```

### Phase 2 --- Precise Near-Term Delivery

Watcher 把这些 executions 放进支持 delayed delivery 的 Queue：

```mermaid
flowchart TD
    A[Executions DB] --> B[Watcher]
    B --> C[Jobs due soon] --> D[Delayed Message Queue] --> E[Workers]
```

核心：

> **Database = durability + long-term scheduling**\
> **Queue = near-term precise delivery**

------------------------------------------------------------------------

## 6. 为什么 SQS 很适合？

假设现在 10:00，job 要 10:03 执行：

```mermaid
flowchart TD
    A[Send message with ~180 sec delay] --> B[Message exists but is invisible]
    B --> C[10:03: message becomes visible] --> D[Worker receives it]
```

材料中的设计提前约 5 分钟把 jobs 搬到 SQS，而 SQS Delivery Delay 最长 15
分钟，因此窗口足够。

注意：Delivery Delay 是 minimum delay，不是 hard real-time guarantee。

### 新建的近未来 Job

如果 Watcher 10:00 已扫完，而用户 10:01 新建一个 10:02 执行的
job，等下次 Watcher 就晚了。

所以：

```mermaid
flowchart TD
    A{scheduled_time < now + scheduling_window?}
    A -->|Yes| B[Enqueue directly to SQS with delay]
    A -->|No| C[Keep in DB until Watcher picks it up]
```

否则留在 DB，等 Watcher 搬运。

------------------------------------------------------------------------

## 7. Worker Execution

```mermaid
flowchart TD
    A[SQS] --> B[Worker receives message] --> C[Execute Task]
    C --> D[Update Execution Status]
    D -->|Success| E[Delete message]
```

常见 status：

``` text
PENDING
IN_PROGRESS
RETRYING
COMPLETED
FAILED
```

steady 10K jobs/sec + 2s precision 的 workload，材料偏向
containers：可以 pre-warm worker pool，并按 queue depth
autoscale。Lambda 更弹性，但 cold start 可能影响 precision，而且 steady
high-volume 下成本可能更高。

------------------------------------------------------------------------

# 8. Visible Failure vs Invisible Failure

## Visible Failure

Worker 还活着，并明确知道 task 报错：

```mermaid
flowchart TD
    A[Try execute] --> B[Exception] --> C[Log]
    C --> D[Update RETRYING] --> E[Retry with exponential backoff]
```

例如：

```mermaid
flowchart TD
    A[Retry 1 after 5s] --> B[Retry 2 after 25s] --> C[Retry 3 after 125s]
```

超过 retry limit：

``` text
FAILED / DLQ
```

## Invisible Failure

更难的是：

```mermaid
flowchart TD
    A[Worker receives Job] --> B[Starts processing] --> C[💥 Worker crashes]
```

Worker 已经死了，所以没机会报告 failure。

大白话：

> **活着的 worker 会说"我失败了"；死掉的 worker
> 不会说话，所以系统必须靠别的机制发现这份活没有完成。**

------------------------------------------------------------------------

# 9. Approach 1 --- Worker Health Checks

```mermaid
flowchart TD
    A[Monitoring Service] --> B[GET /health] --> C[Thousands of Workers]
```

连续几次 health check 不响应，就认为 worker failed 并重新分配 job。

问题： - thousands of workers → polling 很重； - network glitch 会造成
false positive； - health checker 和 scheduler 还要协调"哪些 jobs
属于这个 worker"； - monitoring service 自己也可能挂。

所以它能做，但为了 job ownership/failure recovery 会引入额外
infrastructure 和 coordination。

------------------------------------------------------------------------

# 10. Approach 2 --- Job Leasing

大白话：

> **Worker 不是永久拿走 Job，而是把 Job "租"一小段时间。**

``` text
Job 123
leased_to = Worker A
lease_until = 10:30:15
```

Worker 还在运行就不断续租：

```mermaid
flowchart LR
    A[10:30:00] --> B[Extend lease to 10:30:30]
```

Worker crash：

```mermaid
flowchart TD
    A[Heartbeat stops] --> B[Lease expires] --> C[Worker B can acquire Job]
```

这叫：

``` text
Temporary Ownership + Expiration
```

### Lease 的麻烦

1.  **大量 renewal writes**：高吞吐系统里 heartbeat 会制造大量 DB
    updates。
2.  **Clock synchronization**：不同 worker 时钟不一致可能导致误判 lease
    expiration。
3.  **Network partition**：

```mermaid
flowchart TD
    A[Worker A still executing but cannot reach DB to renew] --> B[Lease expires]
    B --> C[Worker B acquires job] --> D[A and B may both execute]
```

所以 lease 并不能神奇地提供 exactly-once。

------------------------------------------------------------------------

# 11. Approach 3 --- SQS Visibility Timeout

这是本题最漂亮的答案，因为：

> **SQS 已经替我们实现了类似 Job Lease 的机制。**

```mermaid
flowchart TD
    A[Message visible] --> B[Worker A receives it]
    B --> C[Message becomes invisible] --> D[Worker A owns processing window]
```

成功：

```mermaid
flowchart LR
    A[Execute successfully] --> B[Delete message]
```

Worker crash：

```mermaid
flowchart TD
    A[Message not deleted] --> B[Visibility timeout expires]
    B --> C[Message visible again] --> D[Worker B retries]
```

不用额外维护： - worker health polling - DB lease table - lease-expiry
scanner

------------------------------------------------------------------------

# 12. Long-Running Jobs：Heartbeat

假设：

``` text
Visibility Timeout = 30 sec
Job duration = 5 min
```

如果不续：

```mermaid
flowchart LR
    A[30 sec later] --> B[Message visible] --> C[Worker B may start same job]
```

所以 Worker A 定期：

```mermaid
flowchart LR
    A[Every ~15 sec] --> B[ChangeMessageVisibility()] --> C[Extend timeout]
```

这就是 **heartbeat**。

```mermaid
flowchart TD
    A{Worker state}
    A -->|Alive| B[Heartbeat] --> C[Keep extending lease]
    A -->|Crashes| D[Heartbeat stops] --> E[Timeout expires]
    E --> F[Another worker retries]
```

### 为什么不直接设 10 分钟 timeout？

如果 Worker 第 5 秒就挂：

``` text
10-minute timeout
→ recovery may wait almost 10 minutes
```

而：

``` text
30-sec timeout + heartbeat
```

可以兼顾：

-   long-running jobs
-   fast failure recovery

**记忆：Visibility Timeout = Lease；ChangeMessageVisibility = Heartbeat
/ Renew Lease。**

------------------------------------------------------------------------

# 13. Health Check vs DB Lease vs SQS

  --------------------------------------------------------------------------
  Approach                大白话                  主要问题
  ----------------------- ----------------------- --------------------------
  Health Check            不停问                  polling、false
                          Worker"你还活着吗？"    positives、额外协调

  DB Job Lease            Worker 定期给 Job       renewal
                          的租约续费              writes、clock、partition

  SQS Visibility Timeout  Queue 自带临时 Job      本题最简单，failure
                          ownership               recovery built in
  --------------------------------------------------------------------------

Senior 面试回答：

> **I would use SQS visibility timeout as a lease on the job, and extend
> it periodically for long-running tasks. If the worker crashes, the
> heartbeat stops and the message automatically becomes visible for
> another worker.**

------------------------------------------------------------------------

# 14. At-Least-Once 为什么意味着 Duplicate Execution？

考虑最关键的 failure window：

```mermaid
flowchart TD
    A[Worker A receives Job] --> B[Performs side effect successfully]
    B --> C[Crashes before deleting SQS message]
    C --> D[Visibility timeout expires]
    D --> E[Worker B receives same Job] --> F[Executes again]
```

Queue 无法知道 A 是：

``` text
crashed BEFORE side effect
```

还是：

``` text
completed side effect
but crashed BEFORE ACK
```

为了保证"不丢 Job"，系统必须 retry。

因此：

> **At-least-once = no lost jobs, but duplicate execution is possible.**

这会自然引出 **Idempotency**。

------------------------------------------------------------------------

# 15. Idempotency 大白话

> **同一个 operation 做一遍和重复做很多遍，最终业务结果一样。**

❌ 非 idempotent：

``` text
increment balance by $100
```

执行两遍：

``` text
+$200
```

✅ 更容易 idempotent：

``` text
set payment status = PAID
```

执行很多遍仍然：

``` text
PAID
```

------------------------------------------------------------------------

# 16. Idempotency Approaches

## A. 什么都不做

```mermaid
flowchart LR
    A[Receive duplicate] --> B[Execute again]
```

欢迎邮件会发多封，转账可能转多次。现实系统通常不可接受。

## B. Dedup Table

执行前：

```mermaid
flowchart TD
    A{Processed execution_id X?}
    A -->|Yes| B[Skip]
    A -->|No| C[Execute]
```

可以用：

``` text
execution_id = job_id + scheduled_execution_time
```

问题： - 每个 job 多 DB operations； - table 要 cleanup； - naive
`check → execute → insert` 仍存在 race window。

## C. Naturally Idempotent Operation + Idempotency Key

更 robust：

``` text
Every execution carries a unique idempotency_key
```

下游 service 使用这个 key 去重。

例如：

``` text
job123-20260913T100000
```

第一次：

```mermaid
flowchart LR
    A[Perform payment] --> B[Store result for key]
```

重试：

```mermaid
flowchart LR
    A[Same key] --> B[Return previous result] --> C[Do not charge again]
```

也尽量把：

``` text
increment counter
```

改造成类似：

``` text
set counter to X
```

或使用 conditional operations。

------------------------------------------------------------------------

# 17. Reliability 的完整推理链

Senior 面试最值得掌握的是这条链，而不是背 SQS API：

```mermaid
flowchart TD
    A[Worker can crash] --> B[Need retry]
    B --> C[Retry can duplicate execution]
    C --> D[At-least-once] --> E[Need idempotency]
```

也就是：

> **Failure recovery solves lost work, but creates duplicate-work risk;
> idempotency solves that new problem.**

------------------------------------------------------------------------

# 18. Final Architecture

```mermaid
flowchart TD
    A[Client] --> B[API Gateway] --> C[Scheduler Service]
    C --> D[(Job Store / DynamoDB<br/>Jobs + Executions<br/>time bucket + write shard)]
    D --> E[Watcher: polls executions due soon]
    E --> F[SQS<br/>Delivery Delay · Visibility · Retry/Backoff · DLQ]
    F --> G[Worker Pool]
    G --> H[Execute Task]
    H --> I[Downstream Service<br/>Idempotency Key]
    I --> J[Update Execution Status]
```

Query side：

```mermaid
flowchart TD
    A[Client] --> B[Query Service]
    B --> C[Executions GSI<br/>user_id + execution_time]
```

------------------------------------------------------------------------

# 19. End-to-End Lifecycle

```mermaid
flowchart TD
    A[User creates Job] --> B[Persist Job definition]
    B --> C[Create Execution instance]
    C --> D[Future execution remains durable in DB]
    D --> E[Watcher finds executions due within ~5 min]
    E --> F[Send to SQS with Delivery Delay]
    F --> G[At scheduled time, message becomes visible]
    G --> H[Worker receives it; Visibility Timeout starts]
    H --> I[Long job periodically heartbeats]
    I --> J[Execute with idempotency key]
    J -->|Success| K[Update COMPLETED; delete message]
    J -->|Visible failure| L[RETRYING → exponential backoff → FAILED / DLQ]
    H -->|Invisible failure| M[Heartbeat stops; visibility expires]
    M --> N[Message visible; another worker retries]
```

------------------------------------------------------------------------

# 20. Senior SDE 面试怎么主动 Drive Conversation

不要等 interviewer 问：

> "What happens if a worker goes down?"

你应该主动说：

> **We have an at-least-once requirement, so I'd like to consider both
> visible task failures and invisible worker failures.**

然后：

> **For invisible failures, instead of building a separate worker
> health-monitoring system, I can use SQS visibility timeout as a lease.
> For long-running jobs, workers periodically extend the timeout as a
> heartbeat.**

再主动指出新的问题：

> **This means duplicate execution is possible if a worker completes the
> side effect but crashes before deleting the message, so task handlers
> and downstream side effects must be idempotent.**

这体现 Senior-level 思路：

```mermaid
flowchart TD
    A[Requirement] --> B[Failure Mode]
    B --> C[Design Mechanism]
    C --> D[New Failure Mode introduced]
    D --> E[Mitigation]
```

------------------------------------------------------------------------

# 21. Senior Interview 主线

```mermaid
flowchart TD
    A[Requirements: 10K jobs/sec · 2-sec precision · at-least-once]
    A --> B[Separate Job definition from Execution]
    B --> C[Time Bucket]
    C --> D[Hot Partition → Write Sharding]
    D --> E[2-sec precision → Two-Phase Scheduler]
    E --> F[DB → Watcher → Delayed Queue]
    F --> G[Worker Failure]
    G --> H[Visibility Timeout + Heartbeat]
    H --> I[At-least-once]
    I --> J[Duplicate Execution]
    J --> K[Idempotency]
```

如果你能自己把这条因果链讲出来，比单纯画出 architecture diagram 更接近
Senior SDE bar。

------------------------------------------------------------------------

# 22. Interview Cheat Sheet

  -----------------------------------------------------------------------
  Interviewer asks...                 First thing to think
  ----------------------------------- -----------------------------------
  Recurring jobs?                     Job definition vs Execution
                                      instance

  Find upcoming jobs?                 Time bucket

  Bucket becomes hot?                 Write sharding

  Execute within 2 sec?               Two-phase scheduler

  Why two phases?                     DB durability + Queue precision

  New job due in \<5 min?             Direct delayed enqueue

  Why SQS?                            Delay + visibility timeout + DLQ

  Visible failure?                    Retry + exponential backoff

  Worker crashes?                     Visibility timeout

  Long-running job?                   Heartbeat / extend visibility

  Why not health checks?              polling + false positives +
                                      coordination

  Why not DB lease?                   renewal writes + clocks +
                                      partitions

  Can job execute twice?              Yes: at-least-once

  How prevent duplicate side effect?  Idempotency

  Best idempotency mechanism?         execution idempotency key +
                                      conditional downstream operation

  10K writes/sec?                     partition design + write sharding

  Scale workers?                      queue depth + autoscaling
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 23. 三句话一定要记住

### Two-Phase Scheduling

``` text
DB = durable long-term schedule
Queue = precise near-term delivery
```

### Invisible Failure

``` text
Visibility Timeout = temporary job lease
Heartbeat = renew the lease
```

### At-Least-Once

```mermaid
flowchart LR
    A[At-Least-Once] --> B[Duplicates possible] --> C[Idempotency required]
```

------------------------------------------------------------------------

# 24. 最终大白话总结

> **Job Scheduler 就是：DB 负责"别忘了未来有哪些活"，Watcher
> 提前把快到点的活搬进 Queue，Queue 负责"到点叫 Worker"；Visibility
> Timeout 负责"Worker
> 死了以后把活重新放出来"；因为重新派活可能让同一个任务做两遍，所以真正的业务操作必须
> Idempotent。**

------------------------------------------------------------------------

# 25. Senior Answer --- 可直接练习

> **I would use a two-phase scheduling architecture: a durable database
> stores long-term execution state, while a watcher moves near-term
> executions into a delayed queue for precise delivery. For worker
> failures, I would use the queue's visibility timeout as a lease and
> periodically extend it for long-running tasks. Since this gives us
> at-least-once rather than exactly-once execution, I would require task
> handlers and downstream side effects to be idempotent, typically using
> an execution-level idempotency key.**

## 26. 从零回答的顺序

如果面试时容易卡住，可以按下面顺序逐步画图，不必一开始就讲所有实现细节：

| 顺序 | 先回答的问题 | 对应设计 |
|---|---|---|
| 1 | 用户计划的工作和某一次运行分别是什么？ | Job definition 与 Execution 分开 |
| 2 | 如何快速找到近期到期的任务？ | Time bucket；写热点出现后加 write sharding |
| 3 | 如何兼顾长期可靠保存和准时触发？ | DB 持久化 + Watcher + delayed queue |
| 4 | Worker 崩溃后如何找回任务？ | Visibility timeout；长任务用 heartbeat 延长 |
| 5 | 重新派发导致副作用执行两次怎么办？ | At-least-once + idempotency key |

可以用一句话串起全程：**先保证任务不会忘，再保证到点能交付；失败时重新派发，因此业务操作要能安全重试。**
