# 01 · 为什么“每天十点”不能只存一行？

[目录](README.md) · [下一篇 · 两层调度](02-timing.md)

周一日报发成功了，周二还没到点。用户问“我的日报是什么状态？” 如果一行只有一个 `status`，写成功会把周二也算进去，改成等待又看不到周一的成绩。**长期规则和每次结果有不同的生命周期。**

## 1 · 先从一次性任务画起

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Scheduler Service
    participant D as Job Store
    C->>S: POST /jobs 提交时间与参数
    S->>S: 校验身份、任务类型与时间
    S->>D: 保存一次性任务 PENDING
    D-->>S: 持久化成功
    S-->>C: 201 Created 和 job_id
```

一张表记录 `job_id, user_id, task_id, scheduled_at, parameters, status`，足够说明一次性预约怎么存。先保存再告诉用户“已接单”，这样 API 机器重启也可以从数据库恢复。接单成功和发信成功分开显示。

## 2 · 三种时间怎么表达？

| 用户说 | 表示方式 | 生成执行的办法 |
|---|---|---|
| 现在发 | `NOW` | 用约定的接收时间创建一次执行 |
| 1 月 4 日十点发一次 | `DATE`，如 `2027-01-04T10:00:00Z` | 只创建指定那一次 |
| 每天十点发 | `CRON` 和 `timezone` | 依次算出实际发生时刻 |

常见五段 CRON 从左到右读 **分、时、日、月、星期**。星号表示该栏不再限制。`0 10 * * *` 是每天 10:00。`10 * * * *` 是每个小时的第 10 分钟。`*/5 * * * *` 在每小时的 00、05、10 等分钟触发。不同实现可能带秒字段，接口要明确采用哪一种。

**创建示例**　请求 `POST /jobs`，带 `Idempotency-Key: create-report-42` 防止客户端因超时重复创建。用户身份从认证信息取。为了算时间简单，后面例子统一用 UTC，结尾的 `Z` 就表示 UTC。

```json
{
  "task_id": "send_email",
  "schedule": {
    "type": "CRON",
    "expression": "0 10 * * *",
    "timezone": "UTC"
  },
  "parameters": {
    "to": "john@example.com",
    "subject": "Daily Report"
  }
}
```

成功后返回一个可供后续查询的标识。

```json
{
  "job_id": "J42",
  "next_scheduled_at": "2027-01-04T10:00:00Z"
}
```

同一用户用同一个创建键和相同参数重发，返回原来的 `J42`。同一个键换了参数应拒绝并解释冲突。这个键只管“别多建一份订阅”，每天的信还要有自己的编号。

## 3 · 日历上写规则，派工单上写日期

```mermaid
erDiagram
    USER ||--o{ JOB : owns
    TASK ||--o{ JOB : defines
    JOB ||--o{ EXECUTION : schedules
    EXECUTION ||--o{ ATTEMPT : records
    JOB {
        string job_id PK
        string user_id
        string task_id
        string schedule
        string parameters
    }
    EXECUTION {
        string execution_id PK
        string job_id
        datetime scheduled_at
        string status
        int attempt_count
    }
    ATTEMPT {
        string attempt_id PK
        datetime started_at
        string outcome
    }
```

这是逻辑关系图。先落地两张主表就够了。下方表格展示周一执行完、周二已排好时的快照。`Attempt` 明细可以写日志或单独建表，图里的唯一编号也可以用下面的组合键实现。

| Jobs 计划表 | 示例 | 为什么放在这里 |
|---|---|---|
| `job_id` | J42 | 给每份订阅一个稳定编号 |
| `user_id` / `task_id` | U7 / send_email | 谁的、做什么 |
| `schedule` / `parameters` | 每天 10 点 UTC、收件人和主题 | 多天复用 |
| `next_run_at` | 1 月 6 日 10 点 | 截至周二那轮已生成，下一轮待生成 |

| Executions 每次执行表 | 计划时间 UTC | 状态 | 已尝试次数 |
|---|---|---|---:|
| J42 周一这封 | 01-04 10:00 | COMPLETED | 2 |
| J42 周二这封 | 01-05 10:00 | PENDING | 0 |
| 另一份订阅 J99 | 01-05 10:00 | PENDING | 0 |

执行表还保存 `user_id`、首次启动时间、结束时间、错误摘要等。**假设同一 Job 同一时刻最多一轮**，给周一这次起名 `J42@2027-01-04T10:00:00Z`。即使 10:00:25 再试，名字仍用十点整。只用时间会把 J42 和 J99 搞混，只用 J42 又会把周一和周二搞混。

### 谁负责生成周二这条记录？

- **简单版**　周一跑完，再用规则算下一次。容易写，但周一如果卡了两天或者结尾崩溃，周二可能压根没有派工单。
- **可靠版**　创建时写首条，独立生成器按规则提前生成后续一小段。可按 `next_run_at` 建索引，逐批找需要向前推进的规则。用唯一键防重复，先确认记录已落库，再推进游标。重复跑同一段也安全。生成范围要覆盖预取窗口和恢复余量。

把最初的计划时间当锚点。如果今天 10:07 才完成，明天仍然是十点。每天本地十点要保存时区，按当地日历重新计算，再转 UTC。碰到夏令时少了一个小时或某个时间出现两次，和产品确认跳过、顺延或执行几次。

**两个独立问题**　昨天服务停机，漏掉的三封要全补（catch up）、只留最新（coalesce）还是跳过（skip）？今天上一轮还在跑，新一轮能否并行（overlap）？日报可能只要最新一份，按日归档往往每天都要补齐。这些规则会改变派工量。

## 4 · 10:58，怎样找到未来五分钟的任务？

一家诊所把全年预约按小时装进文件夹，每个夹子按分钟排好。现在打开 10 点和 11 点两个夹子就够了。数据库里对应 **Time Bucket 时间桶** 加 **Range Query 范围查询**。

| 字段 | 作用 | 示例 |
|---|---|---|
| Partition Key，PK | 先找哪个夹子 | `2027-01-04T10` |
| Sort Key，SK | 再找夹子里哪段 | `2027-01-04T10:59:20Z#J76` |
| status | 是否仍待派发 | PENDING |

若时刻是 Unix 秒数，`bucket = (seconds // 3600) * 3600`。一小时 3,600 秒，整除掉不足一小时的零头再乘回去。字符串排序要统一时区和长度，时间后拼上 Job ID，才能容纳同一秒的多封邮件。

```mermaid
flowchart TD
    W["查 10:58 到 11:03"] --> A["10 点桶"]
    W --> B["11 点桶"]
    A --> C["取 10:58 至 11:00 前"]
    B --> D["取 11:00 至 11:03 前"]
    C --> M["合并候选，检查派发状态"]
    D --> M
    M --> E["按 execution_id 认领"]
```

采用左闭右开区间 `[10:58, 11:03)`。10:58:00 算本批，11:02:59 也算，11:03:00 留给下一批。遇到跨天同样拆。**时间桶只帮你找到一段，桶不要求你等到整点才处理。** 加分片后的查询见 [03](03-scale.md)。

## 5 · 先把执行和查询接通

```mermaid
flowchart TD
    C["Client"] -->|提交| S["Scheduler"]
    S --> J[("Jobs · 定义")]
    S --> E[("Executions · 每一轮")]
    W["Task Executor"] -->|查询近期记录并认领| E
    W -->|按 job_id 取参数| J
    W -->|回写进度与结果| E
    C -->|看历史| Q["Query Service"]
    Q --> I[("用户时间索引 GSI")]
    E -.->|异步更新| I
```

基础版由执行器直接看表、认领、干活、写回。现在第二个需求来了。用户 U7 要查昨天的全部失败任务。按小时找所有人的记录再逐条挑 U7，代价很高。

**Global Secondary Index（GSI，全局二级索引）** 相当于给同一本预约册再做一份“按顾客名字翻”的目录。在 Executions 上用 `user_id` 为 PK，`scheduled_at#job_id` 为 SK。用户查自己的时间范围，Watcher 仍走原有时间桶。用存储和写入成本换更便宜的查询。索引可能短暂滞后。

| API 示例 | 返回内容 | 注意点 |
|---|---|---|
| `GET /jobs/J42` | 规则、参数和下次时间 | 校验调用者有权查看 |
| `GET /executions?status=FAILED&start_time=2027-01-04T00:00:00Z&end_time=2027-01-05T00:00:00Z` | 当前用户当天计划执行且已失败的记录 | 返回 `items` 和 `next_cursor` 继续翻页 |
| `GET /jobs/J42/executions` | 只看 J42 的历史 | 低频可在用户时间范围内过滤，高频加 `job_id + scheduled_at` 索引 |

状态过滤通常在读完候选后才生效，查稀少的失败项可能翻很多页。若这是主查询，考虑再建 `user_id#status` 加时间排序的索引，状态变更时也要维护它。需要立刻确认刚提交的结果时，可以用创建回执和主表按键读取。

**选库时这样讲**　起步可以用 PostgreSQL / MySQL，给到期查询建复合索引，利用事务和唯一约束。规模大且查询方式固定时，DynamoDB 或 Cassandra 也适合按键与时间区间读写。下面用 DynamoDB 的术语演示键设计。各数据库的索引与事务实现不同。

> I’d separate the recurring definition from individual runs. That gives each run its own status and lets us query a time range without evaluating every cron expression.

**心法**　先写出谁要按什么条件查，再定键。遇到重复发生的事，先拆“规则”和“某一次”，再给每一次稳定的名字。
