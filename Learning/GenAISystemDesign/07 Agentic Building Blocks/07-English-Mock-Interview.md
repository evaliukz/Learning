# 07 ｜ 英文模拟面试 Design a Customer Support Agent

[学习地图](README.md) · [上一章　白板与故障演练](06-Design-Walkthrough.md)

**练习方式**　先朗读开场短答，再练下面的对话。第二遍只看面试官的句子，试着用自己的话答。卡住时就回到这一句。

> The model proposes the next step. The runtime enforces the rules. The business service confirms the outcome.

## 1. 约 45 秒的开场短答

I’d start with a workflow for handling refunds. The agent helps identify the order when the customer’s description is vague. Once we know the order, the order service checks eligibility and the refundable amount.

Before any write, a policy gate checks the caller’s permissions and decides whether a manager needs to approve it. I’d save the exact action and its approval status so the workflow can survive a restart.

The tricky case is a timeout after the refund has already gone through. I’d look up the original action ID, verify the receipt, and avoid issuing a second refund.

## 2. 约 3 分钟的模拟对话

### 开场，先确认边界

**Interviewer**

Design an AI support agent that can look up orders and issue refunds.

**Candidate**

Can it move money, or does it only recommend a refund? And can the refund service look up an operation by a stable ID?

**Interviewer**

It can issue refunds. Anything over 500 yuan needs manager approval. The service supports idempotency keys and status lookups.

**Candidate**

Great. I’ll assume customers can leave and check back later. I’ll treat the refund as complete once the service confirms the exact order and amount.

### 画主路径，解释为什么需要 Agent

**Interviewer**

Walk me through the design.

**Candidate**

The API creates a durable run and returns a run ID. The orchestrator loads the customer’s authorized context. If two orders match, the agent asks which one they meant. Once the customer confirms, the order service checks eligibility, and the policy gate evaluates the proposed refund.

**Interviewer**

Why not let the agent plan the whole thing?

**Candidate**

Finding the right order can take a few different paths. The refund rules are already well defined. I’d give the agent a small set of read tools and a time and step budget. If another search won’t narrow the results, I’d ask the customer.

### 追问记忆与审批

**Interviewer**

What if a previous conversation says the customer is approved?

**Candidate**

I’d use that as a clue to find the approval record. I’d verify the caller, the exact action, the order version, and the expiry against trusted services. Chat history can’t grant permission.

**Interviewer**

What if the order changes while the manager is reviewing it?

**Candidate**

I’d block the old request and recompute the refundable amount. If the amount changes, I’d confirm the new intent and run policy again. The order service also checks the expected version when it reserves the funds.

### 追问最难的故障点

**Interviewer**

The refund succeeds, but the worker crashes before saving the response. What happens next?

**Candidate**

We saved the action ID before dispatch. A new worker uses it to query the refund service. If the receipt matches, we record success without sending another refund. If the outcome is still unclear, we keep it pending and reconcile it. We only retry when it’s safe, using the same key.

**Interviewer**

Does that also prevent two different refunds from exceeding the balance?

**Candidate**

No. Idempotency handles repeated attempts for one action. For two distinct requests, the service that owns the balance has to check and reserve the amount atomically.

### 收尾，给出取舍和监控

**Interviewer**

What would you monitor, and when would you add more agents?

**Candidate**

I’d track verified completions, time spent waiting for approval, unresolved refunds, and cost per successful run. I’d start with one orchestrated workflow. I’d split out workers when tasks can run independently or need different permissions.

## 3. 面试官打断时，先给这一句

| 追问方向 | 可以直接说的短句 |
|---|---|
| 等人几个小时 | I persist the wait state and release the worker. |
| 工具很多 | I expose only the tools needed for the current task and check authorization again at execution time. |
| 生成代码 | I’d run it in an isolated environment with limited data access, network access, and runtime. |
| 下游不能去重，也查不到结果 | I can’t guarantee a single external effect in that case. I’d stop automatic retries and route it for review. |
| 迁移到多 Agent 调研 | I’d run independent research tasks in parallel, verify the combined report, and approve a specific version before publishing. |
| 模型调用成本上涨 | I’d break down token usage and retries by step to see where the extra work comes from. |

## 4. 最后一遍只看中文提示

**目标与凭证 → 模糊部分交给模型 → 程序检查权限与预算 → 人批具体动作 → 发出前记编号 → 超时先核实 → 用指标收尾。**

能把“服务已成功、本地没存回执”用自己的英文解释清楚，再把退款换成发邮件或发布报告讲一遍，这轮练习就完成了。

[回到 20 分钟复习路线](README.md)
