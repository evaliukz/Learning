# 00 · 每天早上 10 点，谁替你点发送？

[目录](README.md) · [下一篇 · 两张表](01-model.md)

你写了一段能发邮件的代码。现在用户说，“从明天开始，每天早上十点把销售日报发给我，发没发也得让我查得到。” 如果只在一台机器上设个闹钟，机器重启时谁记得闹钟？如果在十台机器上都设闹钟，明天会收到几封？

**分布式调度器（Distributed Job Scheduler）要记住约定、按时分工，还要在某个执行者失联后把事情接回来。**

## 先把这六个词拆开

| 英文 | 放到早餐店里 | 放到日报系统里 |
|---|---|---|
| User | 谁订早餐 | 谁创建并有权查看任务 |
| Task | 菜单上有“做三明治” | 已注册的可复用程序 `send_email` |
| Schedule | 每天早上十点 | 时间规则和时区 |
| Job | 小李的长期订餐单，写着口味、时间、地址 | `J42`，指定程序、参数和规则 |
| Execution / Run | 周一这份早餐 | `J42` 周一十点应发的那一封 |
| Attempt | 第一次没送成，换人再送 | 这一次执行的第 1、2 次尝试 |

**自己数一下。** 同一用户订了两份日报，分别发给销售和财务，各运行三天。只有一次超时后重试成功。共用 1 种 Task，2 个 Job，6 个 Execution，7 个 Attempt。这个算式也解释了为什么“每秒创建几个计划”和“每秒要开工几次”差很远。

## 拿到题，第一分钟这样问

先讲一个你理解的例子，给面试官一个容易纠正的起点。下面的问题按对方回答选着问。

> I’ll use a daily report email as a running example. A user schedules it once and can check each run later. Does that capture the main use case?

| 主动问什么 | 直接说的英文 | 回答会改变哪部分设计 |
|---|---|---|
| 哪几种时间？ | Should we support immediate, one-time, and recurring jobs? | 立即任务需要快速入口，周期任务要生成下一次 |
| 每个任务能独立运行吗？ | Can jobs run independently, or do we need dependencies between them? | 有依赖才需讨论 DAG，即任务间的先后关系图 |
| 用户要看什么？ | Do users need the status of each run or just the latest result? | 历史查询需要保留多条记录和用户索引 |
| 2 秒算到哪？ | Does the two-second target apply to when a job starts or when it finishes? | 启动延迟主要看调度和排队，完成时间还取决于业务 |
| 10K 是哪一段？ | Is that ten thousand submissions or ten thousand runs due per second? How bursty is the traffic? | 决定要重点扩容写入口还是执行端 |
| 大家要忙多久？ | How long does a typical run take? What about the slowest jobs? | 决定多少并发、是否分队、多久续期 |
| 允许重复吗？ | If a worker crashes, can we retry the job? Can the downstream service deduplicate requests? | 决定重试和外部副作用的边界 |

如果对方说 “You decide”，就把假设说出来。

> I’ll assume independent jobs, up to ten thousand runs due per second, and a two-second start-time target. I’ll allow retries and make duplicate attempts safe. I’ll cover scheduling and status queries first.

## 白板上只需先写下这些

| 类别 | 这次的约定 | 如何验证 |
|---|---|---|
| Functional requirements 功能需求 | 立即执行、未来一次、周期执行，能按用户查每次状态 | 提交后拿到编号，能看到哪次成功、哪次失败 |
| Availability 高可用 | 单个服务实例故障仍能继续接手，历史列表允许短暂滞后 | 停一台调度器或 Worker，观察接管和积压 |
| Precision 准时性 | 正常约定负载内不提前，目标在计划时刻后 2 秒内启动 | 记录计划时刻和真正开始业务的时刻 |
| Throughput 吞吐量 | 每秒最多 10,000 次到期执行作为设计基线 | 分开测试平稳流量和整点突发 |
| At-least-once 至少一次 | 持久接收的有效任务到期要得到执行尝试，故障允许重试 | 检查漏跑、重复、最终失败和告警 |

**边界要说清。** 本轮先讨论已注册的任务类型。取消、改期、任意代码沙箱、完整安全策略、CI/CD 和多步骤编排留作扩展。基本身份验证和用户间数据隔离依然要做。可以接受列表慢半拍，抢同一次执行时仍需要原子判断，避免两个执行者都以为自己拿到了独占资格。

### 一张时间表，理解 2 秒

| 发生什么 | 时刻 | 到这一步花了多久 |
|---|---|---|
| 用户前一晚提交 | 昨天 21:00 | 提交后即可返回编号 |
| 调度器把提醒放进队列 | 今天 09:56:00 | 提前准备，不能发信 |
| 约定开工 | 10:00:00.000 | 从这里起计时 |
| Worker 拿到消息 | 10:00:00.350 | 350 毫秒 |
| 真正调用任务代码 | 10:00:01.200 | 启动延迟 1.2 秒，达标 |
| 任务完成 | 10:03:01.200 | 业务跑了 3 分钟 |

`start_lag = first_started_at − scheduled_at`。这里用首次启动判断，重试另看恢复耗时。负数说明提前了。立即任务没有未来约定，需约好从接收还是持久化成功开始计时。

**追问一个容易漏掉的细节。** “每次都必须做到，还是绝大多数做到？” 可以提议用 SLO（Service Level Objective，服务目标），如正常负载下 99% 的到期执行在 0–2 秒内启动。分母要含到期却没启动的执行，不能只统计成功开工的任务。另报提前启动和漏跑。99% 是面试假设，要先确认。

## 面试如何自然往下走

```mermaid
flowchart TD
    R["需求与约束"] --> E["核心实体"]
    E --> A["提交与查询 API"]
    E --> F["一次执行的数据流"]
    A --> H["基础架构"]
    F --> H
    H --> T["深入一 · 怎么按时开始"]
    H --> C["深入二 · 故障后怎么接手"]
    T --> V["用容量和故障例子验证"]
    C --> V
```

> I’ll walk through one run from submission to completion. Then I’d like to focus on two risks, late starts and worker failures.

**可以迁移的两种设计模式**　用户提交后只等到系统记住请求，实际业务由后台执行，叫后台长任务处理（Managing Long-Running Tasks）。把集中写入一处的流量分散到多个键，属于写扩展（Scaling Writes）。换成视频转码、批量生成账单，也可以先问这两件事。

**通用心法**　听见“快”，问从哪一刻算到哪一刻。听见“多”，问每秒发生的究竟是哪一个动作。听见“可靠”，问失败后漏一次和重复一次分别有什么后果。
