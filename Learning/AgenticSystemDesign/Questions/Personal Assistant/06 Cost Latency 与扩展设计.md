# 06 Latency、Cost 与扩展设计

本题的主要需求是安全、准确、响应和恢复，不要求一开始解决百万用户、成本优化、定时任务。下面的计算和架构属于工程拓展，面试官追问时使用，不需要每次全部讲出来。

## 1. 一次用户请求为什么可能调用模型很多次？

假设秘书每次动脑决定下一步之前，都要给顾问打一次电话。查日历、搜餐厅、读菜单、查看位置、询问确认、预订、写总结，都可能需要新的模型调用。模型看似只回答了用户一次，后台却运行了许多轮。

| 工作 | 示例 Model Calls |
|---|---:|
| Task routing | 1 |
| 决定查询日历 | 1 |
| 根据日历决定搜餐厅 | 1 |
| 浏览和选择 | 3 |
| 生成待审批提议 | 1 |
| 批准后续办及确认 | 2 |
| Memory extraction | 1 |
| 合计（教学假设） | 10 |

重要区别：Tool Call 和 Model Call 不必一一对应。一次模型调用可返回多个独立 tool calls，工具结果齐备后再调用模型。审批等待期间不必持续消耗模型计算。

## 2. 先建立 Token 数量直觉

Token 是 tokenizer 切分后的模型处理单位，不等于字节、英文单词或汉字。一句话会有若干 token，实际数量由模型和内容决定；JSON、代码、中文及图片输入也有不同计数方式。精确计算用对应 tokenizer 或实际 usage metadata。

假设一次模型调用平均 8K input tokens 和 1K output tokens，单次任务调用 10 次：

```text
累计 input = 10 × 8K = 80K tokens
累计 output = 10 × 1K = 10K tokens
```

假设教学价格：input $3 / 1M tokens，output $10 / 1M tokens。不是任何具体模型的实时价格。

```text
Input cost = 80K / 1M × $3 = $0.24
Output cost = 10K / 1M × $10 = $0.10
Model cost per task = $0.34
```

如果每天 100K tasks：$0.34 × 100K = $34K/day。30 天约 $1.02M。虽然每次只花几十美分，大规模时仍然可观。这里没计入浏览器 VM、应用 API、存储、网络、重试和缓存折扣，也没考虑实际 token 分布。成本不能只看一次成功的 LLM 请求。

英文模板：

> Assuming ten model calls per task, with eight thousand input tokens and one thousand output tokens each, I'd estimate the per-task model cost first and then add infrastructure and tool costs.

## 3. 从 User QPS 到 Model QPS

假设每天有 100K 个 task，一天约 100K 秒：

```text
Average task arrival rate ≈ 100K / 100K = 1 task/sec
Average model call rate ≈ 1 × 10 = 10 calls/sec
Peak multiplier assumed 5× → peak ≈ 50 model calls/sec
```

精确使用 86,400 秒则分别约 1.16 tasks/sec 和 11.57 model calls/sec。5× 峰值对应约 58 calls/sec。面试初算数量级即可，但生产容量规划需要真实分布和余量。

假设每次 8K input tokens、1K output tokens，按近似 peak 50 calls/sec：

```text
Input throughput ≈ 50 × 8K = 400K tokens/sec
Output throughput ≈ 50 × 1K = 50K tokens/sec
```

这些是聚合请求负荷，不是每个用户生成速度，也不是直接等于 GPU 所需数量。使用外部 Model API 时应检查 provider rate limits、TPM/RPM、并发和模型服务能力。TPM 是 tokens per minute，RPM 是 requests per minute。

## 4. Worker 并发：任务慢不代表 QPS 大

Little's Law（稳定系统内的平均关系）：L = λ × W。

餐厅每秒来 2 位客人，每位吃饭 60 秒，平均约 120 位客人同时在店。软件一样，任务持续较久，即使到达速率低，也可能有很多正在执行的任务。

教学假设：每秒 5 个任务、主动执行阶段平均 60 秒，持续稳定流量：

```text
平均活跃执行数 ≈ 5 × 60 = 300
若每台机器支持 10 个活跃执行槽，目标利用率 60%
机器数 ≈ ceil(300 / (10 × 0.6)) = 50
```

这里不包括等待审批数小时的暂停任务。等待是持久化状态，不必让一个 worker 或模型请求一直占着资源。实际模型调用可能是 I/O 等待，浏览器任务可能占用较多 CPU、RAM 和网络资源，因此执行槽数量需要 benchmark 验证。

### VM 数字直觉

若每个活跃用户 VM 假设需要 512 MB guest RAM，1,000 个同时活跃 VM 就约 512 GB RAM，未含 host overhead。这不是某个 VM 的固定规格。不要用 MAU 推导全部用户同时在线；真正需要测 peak active VMs、冷启动时间和每 VM 内的任务并发。安全边界不能为了降成本而随意去掉。

工程拓展：Idle VM suspension / on-demand VM provisioning，保留 persistent volume，恢复时重新挂载，减少空闲计算成本。必须确保待执行任务能够可靠唤醒、身份与卷严格匹配、旧实例不能同时写入。

## 5. Latency：先找 Critical Path

假设用户和家人都授权读取日历。两次读取各 2 秒，餐厅查询 3 秒，模型汇总 4 秒。

若串行执行：2 + 2 + 3 + 4 = 11 秒。

两个日历查询互相独立，可以并行：max(2, 2) + 3 + 4 = 9 秒。餐厅查询依赖共同空闲时间，不能假设所有操作都能并行。

```mermaid
flowchart LR
  A[Read user calendar: 2s] --> C[Find common availability]
  B[Read authorized partner calendar: 2s] --> C
  C --> D[Search restaurants: 3s]
  D --> E[Summarize: 4s]
```

并行降低 wall-clock time，但不一定降低总费用。共享 provider API 限流时，无界并行还可能导致大量 429、重试和拥塞。采用 bounded concurrency 与 timeout budget。

TTFT、First Progress Update、Completion Latency 分别测量；人工审批时间单独记录，区分系统执行耗时和用户等待时长。

## 6. 四种优化：节省次数、大小、价格和关键路径

| 优化 | 大白话 | 代价 |
|---|---|---|
| Prompt Caching | 反复读相同教材，复用前半部分计算 | 前缀变化可能失效；取决于 provider 契约 |
| Selective Retrieval | 只带本次考试需要的书 | 可能遗漏关键偏好 |
| Context Compaction | 把旧工作笔记缩为目录 | 可能丢失事实；需要原始记录回读 |
| Model Routing | 简单分拣用小模型，复杂任务用强模型 | 小模型误判可能增加重试或质量损失 |
| Parallel Calls | 两个人同时查不同日历 | 并发、依赖、共享限流 |
| Result Filtering | 只返回必要字段和摘要 | 必须说明截断并支持继续查 |

Prompt Caching 与 Context Compaction 不是同一个东西。前者复用稳定前缀的处理，后者缩短输入。若压缩导致 prefix cache miss，可能短期增加费用；实际依据缓存命中率和总 tokens 测量。

模型路由可以把 Task Router、Memory extraction、格式化消息等相对明确的工作交给轻量模型，但 Evals 必须验证端到端任务质量，尤其是错误路由和错误记忆更新。

## 7. Budget：不要让 Agent 无限做下去

设定 max steps、wall-clock deadline、max tool calls、max cost、max sandbox runtime。保存已花费预算，不能因为重启或切换模型就重置。

工程拓展：如果有硬成本上限，不能只在模型返回后统计费用。发出请求前预留最坏情况下的输入与允许的最大输出费用，考虑在途调用和工具成本。不足时拒绝开始新动作，保留当前任务状态；最终报告可使用已保存的状态模板。若提供方存在不可预知的计费或无法立即取消的在途工作，应明确硬上限保证的条件。

```mermaid
flowchart TD
  A[Next proposed step] --> B{Budget and authorization available?}
  B -->|Yes| C[Reserve budget and persist intent]
  C --> D[Execute bounded step]
  D --> E[Settle actual usage and save outcome]
  E --> A
  B -->|No| F[Pause or return incomplete report]
```

## 8. Scheduled / Proactive Tasks（可选扩展）

本题默认由用户发消息触发。但用户可能说：“每天早晨看看机票有没有降价。”

在现有 Task 系统增加 Scheduler、Trigger、持久化 schedule 与用户授权记录。每次触发创建独立运行，使用 schedule_id + scheduled_at 做去重。Event trigger（如收到邮件）可通过 webhook 进入相同任务入口。需要控制频率、权限、取消和重试。

```mermaid
flowchart LR
  S[Scheduler or app webhook] --> G[Validate trigger and scope]
  G --> Q[Durable task queue]
  Q --> W[Existing Agent Loop]
  W --> N[User notification]
  W --> P[Approval if side effect proposed]
```

授权每天查价格，不等于授权价格低于某值就付款。主动任务仍必须通过相同权限边界；取消 schedule 不会自动撤回已经执行的外部动作。时区、夏令时、missed runs 和重复触发也要设计（面试根据时间选择）。

## 9. 面试英文表达

> I'd measure end-to-end latency and cost per successful task, not just individual model calls.

> Independent tool calls can run in parallel, but dependent steps must remain sequential. I'll also bound concurrency to respect provider limits.

> I would reuse stable prompt prefixes and retrieve only relevant context. Any cost optimization should pass end-to-end quality and safety evaluations.

> Scheduled monitoring does not imply permission to take an irreversible action.

心法：**先量次数，再量大小；独立并行，依赖串行；等待存状态，不占执行槽；预算和授权都要在执行前检查。**
