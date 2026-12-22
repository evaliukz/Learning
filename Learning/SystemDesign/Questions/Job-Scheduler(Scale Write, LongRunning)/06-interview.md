# 06 · 把整道题讲给面试官听

[目录](README.md) · [下一篇 · 速记卡](07-review.md)

## 第一轮练习，空白板画六个东西

先不看答案。一个人订阅日报，十点发。画出谁接单、谁存约定、谁提前找单、谁负责到点放行、谁发信、用户从哪里看结果。再用另一种颜色补上“09:59 才刚创建”的路线。

<details>
<summary>可选的白板构图练习底图（文字本身模糊，只用来练习布局）</summary>

![白板布局练习，左侧放入口，中间画存储和调度，右侧放执行组件](assets/whiteboard.png)

试着把入口放在左边，状态放中间，执行放右边。具体连线看下方可编辑总图。

</details>

## 第二轮练习，沿三条路说出完整设计

```mermaid
flowchart TD
    C["用户 Client"] --> G["API Gateway"]
    G -->|创建| S["Scheduler Service"]
    G -->|查历史| R["Query Service"]
    S -->|保存定义与首轮| D[("Jobs 和 Executions")]
    N["周期生成器"] -->|提前生成后续执行| D
    D -.->|用户和时间| I[("GSI")]
    R --> I
    W["Watcher"] -->|按时间桶和分片查近期| D
    W -->|预取| O[("待派发记录 Outbox")]
    S -->|临近或立即| O
    O --> L["Relay 派发器"]
    L -->|设置剩余延迟| Q["SQS Standard"]
    Q -->|到期领取| P["预热 Worker 池"]
    P -->|记录认领与结果| D
    P -->|稳定幂等键| M["任务服务"]
    P -->|可重试时登记下一轮| O
    Q -.->|多次领取仍未处理| X["死信队列 DLQ"]
    classDef store fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef active fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    class D,I,O store
    class W,L,P active
    class X warn
```

蓝色是要记住的东西，绿色是持续做事的进程，橙色是失败隔离。Outbox 和执行记录放在同一个支持事务的数据库里，分开画是为了看清用途。箭头标出主要动作，回执与续期见下面的时序图。

1. **预约与派发**　网关把写请求交给 Scheduler。先保存规则和首个 Execution。生成器负责未来每一轮。Watcher 按分片检查窗口，近期插单直接进入待派发流程。Relay 负责发消息，发送前再算延迟。
2. **到点执行**　Worker 有空位才领消息，按执行编号核对计划时间、派发轮次和状态，认领后取参数。调用下游、记录结果，再确认。临时失败先持久化重试安排，失联则由超时和重投恢复。
3. **看历史**　查询服务按用户和时间范围查 GSI。刚创建时可回显创建回执，单次最新状态可按键查主记录。状态页故障不应阻塞正常派发。

白板时间有限，先画数据库、Watcher、延迟队列和 Worker。讲到“写完库就崩了”时再加发件箱，讲到查历史再加 GSI。每加一个框都能指明它解决的具体问题。

### 再追一遍正常执行的收尾

```mermaid
sequenceDiagram
    participant Q as 队列
    participant W as Worker
    participant D as 数据库
    participant M as 邮件服务
    Q-->>W: 领取一条已到期的消息
    W->>D: 检查执行，条件认领并读取参数
    alt 已完成的重复消息
        D-->>W: 已有成功结果
        W->>Q: 删除重复消息
    else 本次认领成功
        D-->>W: 返回当前版本与参数
        W->>M: 使用 execution_id 请求发信
        M-->>W: 受理回执
        W->>D: 按当前版本写成功与回执
        D-->>W: 提交成功
        W->>Q: 删除消息
    end
```

这里画的是可顺利收尾的两种情况。若持有者仍活跃、版本过期或下游结果不明，按 [04](04-recovery.md) 和 [05](05-idempotency.md) 的恢复规则处理。

## 第三轮练习，英文模拟面试

练法是遮住 Candidate 的段落，试着用一两句自己的英文说出来。卡住时先说每段第一句。

### 1 · 主动定范围

**Interviewer** — Design a distributed job scheduler like Airflow.

**Candidate** — I’ll use a daily report email as an example. Should users be able to run a job now, schedule it for later, and set up a recurring schedule? Should they be able to check the status of each run?

**Interviewer** — Yes. Assume independent jobs. We don’t need cancellation.

**Candidate** — What peak rate should we design for? Is that submissions or executions? And how late can a job start?

**Interviewer** — Ten thousand executions per second. Jobs should start within two seconds.

**Candidate** — I’ll measure that from the scheduled time to the first actual start. I’ll assume we should never start early. Can retries produce duplicate attempts if we make the business operation idempotent?

**Interviewer** — Yes. Availability matters, and the status page can lag a bit.

**中文提醒**　先复述一个具体故事，再把两秒和一万次的单位确认下来。你已经拿到了设计的验收标准。

### 2 · 主动提出数据模型和接口

**Candidate** — I’d separate the job definition from each scheduled execution. A daily report has one definition and a new execution every day. Each retry belongs to the same execution. I’d create a schedule with POST /jobs and expose run history through a paginated query.

**Interviewer** — Why not keep one cron expression per job and just scan the jobs?

**Candidate** — That would make each scan depend on the total number of schedules. I’d generate upcoming runs in advance, bucket them by hour, and sort by due time and job ID. A user-and-time index serves the history page.

**中文提醒**　讲清“以前要看所有规则，现在只看近期执行”。接下来自己切换到最难的问题。

### 3 · 主动深入准时性

**Candidate** — The first risk I’d like to address is scheduling precision. I’d move the expensive database work ahead of the deadline. A watcher stages upcoming runs in a delayed queue while warm workers poll for eligible messages.

**Interviewer** — What if I submit a job now that’s due in thirty seconds?

**Candidate** — The write path checks the look-ahead window. It saves the run and a dispatch record in one transaction. The relay sends it promptly with the remaining delay. The watcher uses the same dispatch key, so both paths can converge safely.

**Interviewer** — Can the queue guarantee two seconds?

**Candidate** — The timer only controls when a message becomes eligible. I’d measure the start lag under peak load, watch the oldest ready message, and reserve enough worker capacity before known spikes.

**中文提醒**　面试官没有给出排队时间和机器容量，就把它们说成需要验证的预算。

### 4 · 主动深入故障恢复

**Candidate** — The second risk is losing work when a worker crashes. I’d like to walk through the failure right after the email provider accepts a request.

**Interviewer** — The worker crashes before recording success. What happens?

**Candidate** — The message becomes eligible for redelivery after its visibility timeout. The next worker checks the execution record and reclaims it when the prior lease expires. It calls the provider with the original execution ID. If the provider supports idempotency, it can return the previous result.

**Interviewer** — What if the provider doesn’t support that?

**Candidate** — I’d look for a receipt or reconcile by a business reference. Without either mechanism, there’s an ambiguous outcome. I’d clarify whether a duplicate is acceptable or the run should go to manual review.

**中文提醒**　如果对方追问“你能保证 exactly once 吗”，把保证范围落到具体动作。你能控制数据库提交，外部服务还需要配合。

### 5 · 主动算一笔影响架构的账

**Candidate** — Can I assume an average runtime of two seconds for sizing? Also, is the peak sustained or concentrated at the top of the hour?

**Interviewer** — Use a steady ten thousand runs per second for now.

**Candidate** — Five minutes gives us three million messages. At two hundred bytes each, that’s around six hundred megabytes of payload. With the assumed runtime, we need about twenty thousand concurrent slots before headroom. I’d pre-warm the pool and shard the current hour’s writes across multiple keys.

**Interviewer** — How would you verify that design?

**Candidate** — I’d test a top-of-hour burst, stop a watcher, and kill a worker just after the downstream call. I’d check late and missing starts, duplicate effects, and how quickly the backlog drains.

## 第四轮练习，面试官改条件怎么办？

| 条件变化 | 先说什么 | 随后补一个代价 |
|---|---|---|
| 不让用 SQS | Could I use a Redis sorted set with due times as scores? | 取到期项和转入处理中集合要原子，自己做超时回收、复制和重试 |
| 长短任务混在一起 | I’d isolate long-running jobs so they can’t occupy every urgent slot. | 分池预留会降低部分利用率 |
| 整点都要启动 | I’d size the burst separately and confirm whether we can spread start times. | 未经同意不能偷偷加随机延迟来掩盖迟到 |
| 多个 Watcher 同时在线 | I’d assign shards to watchers and use conditional writes for dispatch. | 分片交接仍会重扫，要记录进度和去重 |
| 上游重复提交 | I’d scope the creation key to the user and check the request payload. | 创建幂等和执行幂等各管一层 |
| 要支持任务依赖 | I’d track each run’s prerequisites and release it when they’re satisfied. | 进一步要定义上游失败、补跑和依赖环的处理策略 |

## 上线前你会看哪几个数字？

| 指标 | 发现什么 | 下一步 |
|---|---|---|
| 首启延迟分位数、逾期未启动数、提前启动数 | 执行时间是否符合约定 | 按任务类型、分片、租户拆开看 |
| Watcher 水位和最老未发记录的年龄 | 预取或发件箱是否落后 | 查分片倾斜、分页重试和派发器错误 |
| 可执行消息最长等待、空闲槽位 | 队列已放行但没人接 | 加容量、隔离慢任务、限制过量提交 |
| 续约失败、重投次数、幂等命中 | 任务是否在反复接管 | 查超时配置、网络和下游耗时 |
| 最终失败、死信、结果不明、实际重复发信 | 用户是否真的受影响 | 对账、告警、修复后按原键重放 |

**自测标准**　基础要求是能从提交一直讲到查结果。Senior 练习目标是自己发起“准时”和“接管”两段讨论。再往深处，试着指出哪一个指标能证明你的假设错了，以及换一种技术后谁来承担原有工作。
