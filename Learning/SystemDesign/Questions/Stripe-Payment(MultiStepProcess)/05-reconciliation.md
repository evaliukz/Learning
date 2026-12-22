# 05　自动对账｜两边都是 108.99 美元，为什么还有四处差异？

[目录](README.md)　·　[上一篇](04-audit.md)　·　[下一篇](06-webhooks.md)

> **Reconciliation，对账**，拿两份相对独立的记录，按同一笔业务逐条核对。总数和总额只是第一关。

## 1　回到那条丢失的回包

假设现在是当地时间 12:00（UTC−8）。小林换了第二张卡，平台已经把 A2 和 R2 写进数据库，向通道发出请求。12:00:30 还没有响应。前端不能一直转圈，也不能鼓励顾客再付一次。

可以显示「支付结果正在核实，请勿重复付款。可以稍后回到订单页查看。」平台内部把 A2 标为待确认，记录何时应该再次核查。商家拿到 PI42，可以继续查进度。

**一个简单版本**是专门保存未决表，定时查单，剩余差异每天交给人工。这比把超时当拒绝安全。流量上来以后，人工反复查相同的事情太慢，因此把确定性强的工作交给自动流程，留下真正矛盾的案例。

## 2　不能只等一种消息

| 证据来源 | 通俗解释 | 适合做什么 |
|---|---|---|
| **Callback / notification 通道回调** | 对方主动把结果告诉平台 | 较快解开未决状态，必须验证来源并处理重复 |
| **Status inquiry 主动查单** | 拿着原来的号码去服务台问 | 快速核实一笔超时、进程崩溃或回调迟到的尝试 |
| **Reconciliation / settlement file 批次文件** | 收到对方这一批实际处理或结算的明细 | 系统性找漏单、金额差异、重复记录和外部多出来的款项 |
| **Manual review 人工核查** | 两份证据互相冲突时，由有权限的人调查 | 缺失参考号、长期不明、需要经济调整的高风险情形 |

不同通道可提供的接口、文件和时效不同。先明确每份证据代表授权、请款还是结算。**一张授权批准记录不能直接当成成功请款记录。** 今天的付款还没到结算批次，也不能因为文件里没有它就断言它失败。

```mermaid
flowchart TD
    A["A2 超时事件"] --> Q["对账 Worker"]
    B["定时扫描卡住的尝试"] --> Q
    C["可信通道回调或批次文件"] --> Q
    Q --> R["按通道与参考号关联尝试"]
    R --> X{"证据支持什么结论"}
    X -->|"足额收款且完全匹配"| S["按版本条件推进成功"]
    X -->|"确定未收且允许再试"| F["关闭本次尝试，允许下一次"]
    X -->|"结果暂时不明"| W["退避后查原单"]
    W -->|"到期仍不明"| M["人工差异工单"]
    X -->|"金额或事实冲突"| M
    S --> D["写审计依据与成功事件"]
    F --> D2["写拒绝依据与尝试结果"]
    classDef hold fill:#FFF0D9,stroke:#B45309,color:#78350F
    class W,M hold
```

为什么事件流以外再加一次扫描？假如应用发完 R2 就崩溃，甚至来不及写 timeout 事件。只订阅超时消息，可能永远找不到这条卡住的记录。可以给未解决尝试建立按 `status + next_check_at` 查询的索引，定时取到期小批次，靠条件领取避免多台 Worker 重复处理。

## 3　用几十秒走完一次恢复

```mermaid
sequenceDiagram
    participant M as 商家
    participant D as 支付平台与数据库
    participant K as CDC 与事件流
    participant R as 对账 Worker
    participant X as 外部通道
    D->>D: 12点00分30秒，记录 v5 待核实
    D-->>M: PI42 仍在处理中
    D-->>K: 产生待核实事件
    K-->>R: 请核实 A2
    R->>X: 按 R2 查询原交易
    X-->>R: 暂无最终结果
    R->>X: 退避后再次查询 R2
    X-->>R: 已足额收取 2499 美分
    R->>D: 核对归属与金额，按旧版本提交结果
    D->>D: 12点01分10秒，v6 成功并登记 E6
    D-->>K: 发布成功事件
    M->>D: GET PI42
    D-->>M: SUCCEEDED
```

这是主动查单能证明结果时的一条路径。若等待期间可信回调先完成 v6，第二个结果要重新读当前版本。事实相同可以记为重复证据，事实不同就开工单。不要让最后到达的消息无条件覆盖前面的结论。

## 4　练习，先遮住最后一列

下面把时间退回到一份尚未修复的快照，用 R2 和另外几笔一起练习。为方便检查，只比较同一商户、同一通道、同一完整窗口里的**美元成功请款毛额**。不混手续费、退款、汇兑和商户打款净额。通道明细在此练习中代表确认的成功请款。

| 通道参考号 | 平台当时认定 | 通道确认毛额 | 检查结果 |
|---|---:|---:|---|
| R2 | 待核实，未计入成功额 | $24.99 | 已有本地尝试，需用外部证据补结果 |
| R3 | $24.99 | — | 本地成功，通道文件未匹配 |
| R4 | $40.00 | $42.00 | 通道多 $2.00 |
| R5 | $32.00 | $30.00 | 通道少 $2.00 |
| R6 | $12.00 | $12.00 | 金额与参考号一致 |
| 合计 | **$108.99** | **$108.99** | 两边各有 4 条成功记录，仍有 4 个参考号需要调查 |

R2 和 R3 刚好一正一负，R4 和 R5 又互相抵消。只对成功总笔数和总金额，两项都会通过。**知道钱的总数对了，还得知道钱算在了谁的订单上。**

### 三种长得相似的差异

1. **R2 有本地尝试，缺结果。** 先确认确实是 A2、交易阶段相同、商户与币种一致，金额等于应收，且没有已生效的冲突记录。才可以用条件更新补回这笔结果。
2. **只有外部记录，连本地尝试都找不到。** 这是另一类问题。不能给刚好同价的订单随便配上。先找历史归档、备用参考号或渠道凭据，再转人工。
3. **R3 本地成功，文件没有。** 先检查日期、时区、文件完整性和参考号映射，再向通道核查。不能静默把成功改失败，更不能为了补齐文件再扣一次。

### 把这张表翻译成数据工程语言

先把金额标准化到相同币种的整数最小单位。按 `processor + merchant + reference + operation` 等能够唯一关联业务动作的字段匹配，金额、币种、状态和业务时间用于核对。不要先用金额做连接键，否则金额错了会被误分成两笔缺失。

**Full outer join，全外连接** 很适合找差异。只做 inner join 会悄悄丢掉只有一边存在的记录。连接之前还要按事件、行号、通道交易号和业务规则识别重复或一对多，避免多对多连接把金额乘大。

## 5　可运行的 Python 小实验

不用安装额外包。这个例子限定一个商户、一个通道、一种币种和一个阶段。先保留重复行，报告冲突。它只生成核查清单，不执行任何扣款或账务调整。

```python
from collections import defaultdict

local = {
    "R2": ("PENDING_VERIFICATION", 2499),
    "R3": ("SUCCEEDED", 2499),
    "R4": ("SUCCEEDED", 4000),
    "R5": ("SUCCEEDED", 3200),
    "R6": ("SUCCEEDED", 1200),
}
remote = [("R2", 2499), ("R4", 4200), ("R5", 3000), ("R6", 1200)]

def reconcile(local, remote):
    by_ref = defaultdict(list)
    for ref, cents in remote:
        by_ref[ref].append(cents)

    result = {}
    for ref in sorted(set(local) | set(by_ref)):
        amounts = by_ref.get(ref, [])
        if len(amounts) > 1:
            result[ref] = "CHECK_MULTIPLE_ROWS"
        elif ref not in local:
            result[ref] = "EXTERNAL_ONLY"
        elif not amounts:
            result[ref] = "MISSING_IN_FILE"
        else:
            status, expected = local[ref]
            if expected != amounts[0]:
                result[ref] = "AMOUNT_MISMATCH"
            elif status == "PENDING_VERIFICATION":
                result[ref] = "VERIFY_AND_RESOLVE"
            elif status == "SUCCEEDED":
                result[ref] = "MATCHED"
            else:
                result[ref] = "STATUS_CONFLICT"
    return result

local_total = sum(v for s, v in local.values() if s == "SUCCEEDED")
remote_total = sum(v for _, v in remote)
assert local_total == remote_total == 10899
report = reconcile(local, remote)
assert sum(v != "MATCHED" for v in report.values()) == 4
print(report)
```

运行后，R2 需要核实并补状态，R3 需要找缺失原因，R4、R5 标为金额差异，R6 匹配。再试着加入一行 `("R6", 1200)`，程序会提示多行。要先分清是文件重复导入，还是实际出现第二次扣款。

## 6　如果面试官问「这份文件每天来一次，怎么保证可重跑」

```mermaid
flowchart TD
    A["收到通道文件"] --> B["登记文件 ID、版本和业务日期"]
    B --> C{"是否已经完整处理这一版"}
    C -->|"是"| D["复用已有报告"]
    C -->|"否"| E["核对文件完整性、总额和记录数"]
    E --> F["分批导入暂存区并标准化"]
    F --> G["识别重复，再双向匹配"]
    G --> H["生成差异清单和证据"]
    H --> I["确定性修复或转人工"]
    I --> J["再次核对并保留处理历史"]
```

- **文件级**，区分同一文件重复到达和通道发来的修订版。保留来源、版本、时间和导入进度。
- **记录级**，使用稳定的行标识与业务参考号，出错后从检查点继续。重复读取不应重复记账。
- **动作级**，修复时再核对付款单版本和当前尝试。若已由回调修复，只追加处理证据，不能重复发起成功事件。
- **运营级**，按未决年龄、未决金额、最长等待、匹配失败率、超时文件和人工积压告警。对账任务没有运行时，零差异没有任何说服力。

## 7　通用心法

| 当你不知道结果时 | 先问自己 |
|---|---|
| 能主动查吗？ | 有没有对方认可、在提交前就保存的参考号？ |
| 查不到怎么办？ | 是明确未执行，还是数据尚未到达？ |
| 一直不明确怎么办？ | 有没有下一份外部证据、下一次核查时间、最后接手的人？ |
| 确认以后怎样修？ | 只补缺失的状态或记录，能否阻止同一副作用重复发生？ |

> I’d use status inquiries for fast recovery and batch files to catch discrepancies we didn’t know about. Matching totals are useful control checks, but I’d still reconcile individual transactions.

[下一篇 · 付款只成功一次，为什么商家会收到三次通知](06-webhooks.md)
