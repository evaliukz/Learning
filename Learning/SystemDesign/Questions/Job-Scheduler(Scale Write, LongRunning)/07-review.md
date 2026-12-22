# 分布式任务调度 · 面试前 5 分钟速记

[目录](README.md) · [完整英文模拟](06-interview.md)

## 第 1 分钟 · 先开口

> Should we support immediate, one-time, and recurring jobs? Do users need the status of each run?
>
> Is ten thousand per second the submission rate or the number of runs due? How long does each run take?
>
> Does the two-second target apply to the start time? Can downstream services handle duplicate attempts?

**一份订阅，每天一单，重送仍是同一单。** Task 是可复用程序，Job 规定做什么、何时做、给谁做，Execution 是某一天那一轮，Attempt 是实际试一次。

## 第 2 分钟 · 默画这张图

```mermaid
flowchart TD
    A["提交 Job"] --> D[("保存定义和每次执行")]
    D --> W["远期 · Watcher 提前查"]
    D --> F["临近 · 创建时直接安排"]
    W --> O["持久登记派发"]
    F --> O
    O --> Q["延迟队列 · 到点放行"]
    Q --> P["Worker 领取"]
    P -->|写结果| D
    P -->|同一轮用同一键| S["下游服务"]
    P -.->|失联后允许重投| Q
    classDef main fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef risk fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    class D,Q main
    class F risk
```

**库记日历，队列看钟，Worker 干活。** 09:55 已经扫完，09:56 新建 09:57 的任务怎么办？创建时马上登记派发，发消息时按剩余秒数延迟，不能等下一次扫描。

## 第 3 分钟 · 四个数

| 看到 | 脑中马上算 | 推出的决定 |
|---|---|---|
| 10K/s，提前 5 分钟 | 1 万 × 300 秒 = **300 万条** | 分页、批量、提前准备 |
| 每条 200 B | 300 万 × 200 B = **600 MB** | 队列只放编号和必要元数据 |
| 每秒 2 MB | 2 × 8 = **16 Mbps** | 只是单向正文，还要算协议和重试 |
| 平均每次跑 2 秒 | 1 万 × 2 = **2 万并发槽** | 预热、留容量、隔离长任务 |

**两个 2 秒别混。** 约定的 2 秒是到点后多快开始。估算中的 2 秒是假设每件活要做多久。

- 要查快到期的任务，用 `hour#shard` 加 `scheduled_at#job_id`，跨小时查两个桶的相应分片。
- 要查某个用户的历史，用 `user_id` 加 `scheduled_at#job_id` 的 GSI。
- `0 10 * * *` 先分后时，每天十点。以原规则算下一轮，避免完成时间越拖越晚。

## 第 4 分钟 · 一张表分清故障

| 题目 | 当场回答 |
|---|---|
| 还没到时间，谁负责藏？ | Delivery Delay。发消息时设，最早可领时间不等于真正开工时间 |
| 领了没做完，谁负责藏？ | Visibility Timeout。领取后暂时隐藏，活着且有进展就续期 |
| 第 15 秒续期 30 秒，第 18 秒死了？ | 第 45 秒起可再领，仍要检查状态和租约 |
| 明确的临时故障？ | 退避加抖动。先存下一次安排，再删旧消息。3 次重试最多 4 次尝试 |
| 数据库写了却没发消息？ | 同事务写 Outbox，派发器可补发，消费端防重复 |
| 邮件已发却没记成功？ | 用 `job_id + 原计划时刻` 查回执或让下游去重。结果不明时按业务风险核对 |
| 为什么还要 DLQ？ | 隔离反复失败的消息，告警并保留修复和重放线索 |

## 第 5 分钟 · 关掉图，讲一遍

> I’d separate each schedule from its individual runs. A watcher reads upcoming runs from time buckets and stages them in a delayed queue. New jobs due soon take a fast path. Warm workers pick up eligible runs and record the outcome before acknowledging the message. If a worker crashes, the message can be delivered again. I’d reuse the same execution ID so the downstream service can deduplicate retries. I’d verify the two-second target by measuring actual start times under peak load.

**最后自测**　如果所有任务都成功了，为什么用户还可能投诉？想三秒再看。

<details>
<summary>展开答案</summary>

可能全都迟到了，也可能收到两封。还可能有到期任务一次也没开始，根本没进成功率的分母。把“该发生多少次、实际何时开始、产生了几次效果”分开核对。

</details>
