# 04 · Temporal 换台机器从头跑，为什么不会再扣一次钱？

[← 事件与幂等](03-Events.md) · [导读](README.md) · [下一篇 → 等待与升级](05-Long-Running.md)

假设你接手同事的出差安排。流程清单上写着“订机票、订酒店、订车”。旁边夹了机票和酒店的确认单，订车还没开始。

你从第一行读起。读到“订机票”，你拿出确认单，看航班几点落地。你不会因为从第一行读起，就再买一张机票。读到“订车”时，你才打开订车网站。

**重放（Replay）像重新读清单，重试（Retry）像再打一次订车电话。** 这两个动作的区别，就是持久化执行（Durable Execution）最值得弄懂的地方。

## 先认清谁在干什么

当一笔订单分支很多，集中编排（Orchestration）会把“下一步做什么”的规则写在一处。用 Temporal 为例，角色可以这样分。

```mermaid
flowchart TD
    C["Client"] -->|下单| A["Order API"]
    A -->|启动订单 123 的 Workflow| T
    subgraph Cluster["Temporal 服务端"]
        T["Temporal Server · 安排任务和计时"]
        H[("History DB · 保存事件历史")]
        T <-->|追加与读取| H
    end
    W["Workflow Worker · 运行决策代码"] <-->|领取任务，返回下一步指令| T
    V["Activity Worker · 执行具体动作"] <-->|领取任务，上报结果| T
    V <-->|真正发起调用| X["银行、仓库、物流等外部服务"]
```

| 英文词 | 你可以把它想成 | 订单里具体做什么 |
|---|---|---|
| Workflow | 一份会根据结果做选择的流程清单 | 付款成功才留货，确认缺货就退款 |
| Activity | 要和外界打交道的具体动作 | 调支付接口、查库存、发邮件 |
| Temporal Server | 调度和记账的人 | 记录历史、排任务、跟踪超时。业务代码在 Worker 上跑 |
| Workflow Worker | 读清单做判断的人 | 根据输入和已有历史决定接下来安排哪个任务 |
| Activity Worker | 拿着任务去办事的人 | 执行外部操作，再把结果报给服务端 |

History DB 保存的是按顺序追加的事件记录（Append-only History），包括任务安排、完成结果、信号和定时器事件。它记录足以重建决策的事实，无需每行代码都保存一次内存快照。

两种 Worker 可以由同一个进程承载，也可以分成独立的 Worker Pools，分别扩容、隔离故障。支付接口卡住时，其他订单的决策仍然有机会运行。

## 程序里的一行 await，背后有几趟交接？

```mermaid
sequenceDiagram
    participant W as Workflow Worker
    participant T as Temporal Server
    participant A as Activity Worker
    participant P as 支付服务
    T->>W: 交付工作流任务和历史
    W->>T: 请调度 charge，使用原扣款编号
    Note over T: 记录已安排，任务进入队列
    T->>A: 交付扣款任务
    A->>P: 请求扣款
    P-->>A: 成功，流水 pay_78
    A->>T: 上报成功和流水号
    Note over T: 成功结果写入历史
    T->>W: 交付新的工作流任务
    W->>T: 根据成功结果安排留货
```

读图时盯住最后两列。**只有 Activity Worker 真的联系了支付服务。** Workflow 代码看起来像在等函数返回，但它等的是一条可以恢复的结果记录。等待期间，Worker 可以去做别的事。

### 同一笔订单的简化写法

```python
# 教学伪代码。activity 表示让引擎安排外部动作
async def fulfill(order):
    payment = await activity("charge", order.charge_key)
    if payment.status == "DECLINED":
        return "PAYMENT_DECLINED"
    if payment.status != "CONFIRMED":
        return await resolve_unknown_payment(order)  # 查证后继续或转人工

    stock = await activity("reserve", order.reservation_key)
    if stock.status == "OUT_OF_STOCK":
        await activity("refund", payment.id, order.refund_key)
        return "REFUNDED"  # 这里约定 refund 确认成功才返回
    if stock.status != "RESERVED":
        return await resolve_unknown_reservation(order)

    await activity("ship", stock.id, order.shipment_key)
    await activity("notify", order.notification_key)
    return "FULFILLED"
```

这里仅展示主线和缺货分支。真实流程还要处理退款待核对、发货前确认无法履约，以及已发货却通知失败。不要写一个笼统的 `except`，让所有异常都触发退款。

## 在两个不同的瞬间拔掉电源

### 实验 A · 成功已经记进 History

| 从头读到哪一步 | 历史里有什么 | 新 Worker 做什么 |
|---|---|---|
| `charge` | 已确认，`pay_78` | 复用流水号，跳过银行调用 |
| `reserve` | 已确认，`res_09` | 复用预留号，跳过库存调用 |
| `ship` | 还没安排过 | 现在才调度发货 |

即使内存全没了，Workflow Worker 也可以用事件历史（Event History）重建变量和分支。恢复时可能从开头重新执行决策代码，恢复到已知进度后继续。如果发货已经排队但尚未完成，就按该任务原有的状态等待或处理超时，不能仅凭“没结果”又安排一笔新的发货。

### 实验 B · 银行成功了，History 还不知道

```mermaid
sequenceDiagram
    participant T as 引擎
    participant A as 执行机器 A
    participant P as 支付服务
    participant B as 接手机器 B
    T->>A: 安排扣款 K123
    A->>P: 按 K123 扣款
    P-->>A: 扣款成功 pay_78
    Note over A: 上报结果前宕机
    Note over T: 没有成功记录，任务超时
    T->>B: 重试同一笔扣款 K123
    B->>P: 沿用 K123
    P-->>B: 识别旧请求，返回原流水 pay_78
    B->>T: 上报成功，写入历史
```

图里假设支付服务能在重试窗口内按 K123 去重。要是它不支持，就得按商户交易号查账，必要时挂起转人工。**引擎能记住它收到的结果，无法猜出丢在半路上的结果。**

### 为什么 Workflow 要确定，Activity 要幂等？

| 约束 | 可以用一句话检查 | 违反了会怎样 |
|---|---|---|
| 确定性 Determinism | 给相同输入和相同历史，Workflow 会发出兼容的指令序列吗？ | 上次安排了留货，这次重放却跳去退款，无法接上旧记录 |
| 幂等性 Idempotency | 同一笔外部操作再试一次，业务结果会变吗？ | 银行扣两次、仓库寄两箱 |

假如你直接在 Workflow 里查“今天鞋子还打折吗”，周一查到打折，周二恢复时促销结束，代码就可能走到另一条路。把查询放进 Activity，记录当时的报价结果。重放复用这份结果。若业务要求付款前重新报价，就把它写成一个明确的新步骤。

普通系统时间、随机数也可能让分支改变。需要时使用工作流运行时提供的可重放时间与随机机制，或把外部结果记录下来。

### 重试策略也要讲明白

假设单次执行时间上限（Start-to-Close Timeout）设为 5 分钟，最多尝试（Maximum Attempts）设为 3。意思是一次开始后最多等 5 分钟，总共最多 3 次，包含第一次。排队和重试间隔也花时间，因此不能拿 15 分钟当端到端截止时间。

服务忙可以逐步拉长间隔（Backoff），必要时加随机抖动（Jitter），避免所有机器一起重试。明确拒付就走业务分支。超时并不能让对方正在运行的请求自动消失。

> **面试口述**  
> “Replay reconstructs workflow state from recorded history. A completed activity with a recorded result is skipped during replay. If an external effect happened before its result was recorded, a retry is possible, so the activity needs a stable idempotency key.”
