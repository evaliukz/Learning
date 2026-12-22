# 01　收银台、刷卡机和银行各自知道什么？

[目录](README.md)　·　[下一篇 · 安全边界](02-security.md)

> **先记一个生活画面。** 收银员开一张 24.99 美元的单子。刷卡机吐出两张小票，第一张写着拒绝，第二张最后查明成功。店里只卖了一条背带，也只该收一笔钱。

## 1　面试开场，先把题目缩到能讲完

你要设计的是供很多商户接入的**支付平台**。相机店有商品、订单和仓库。支付平台提供收款能力，并把结果可靠地告诉相机店。银行和外部支付通道在平台控制范围之外。

> Are we building a payment platform for merchants? Can I focus on one full card payment per order, with status queries and merchant notifications?

| 功能需求 Functional requirements | 用户具体想做什么 |
|---|---|
| 创建收款请求 | 商家告诉平台，哪张订单要收多少钱、什么币种 |
| 用卡支付 | 顾客用信用卡或借记卡付款，必要时按提示完成验证 |
| 获得结果 | 商家能查询状态或接收通知，决定等待、换卡还是发货 |

先不展开保存银行卡、部分支付、退款、争议处理、商户打款、报表、订阅和其他支付方式。后面会用其中几项解释数据模型的扩展性。具体地区的法规和完整合规评估也单独处理。

### 非功能需求，先想「出哪种错最贵」

```mermaid
flowchart TD
    A{"哪种错误会伤害顾客或商户"}
    A --> B["钱收了两次"]
    A --> C["卡号流入普通业务系统"]
    A --> D["事后查不到一笔交易"]
    A --> E["促销时交易堆积"]
    B --> F["资金正确性与幂等"]
    C --> G["身份验证与数据隔离"]
    D --> H["持久性与可审计性"]
    E --> I["承受峰值一万 TPS"]
```

本题给定 **10,000+ TPS** 的峰值压力。优先守住资金正确性 financial integrity、安全 security、持久性 durability 和可审计性 auditability。某些结果允许晚一点确认。没有可靠证据时，宁可清楚地显示正在处理，也不能随便宣布成功或失败。

## 2　谁在和谁说话

| 角色 | 英文 | 通俗职责 |
|---|---|---|
| 小林 | Customer / cardholder | 决定买东西，选择支付方式 |
| 相机店 M7 | Merchant | 管商品、订单、金额和履约 |
| 我们设计的平台 | Payment service provider，PSP | 记录付款、联系外部通道、处理结果、通知商家 |
| 商家侧的收单机构 | Acquirer | 帮商户受理卡交易，接入相关支付网络 |
| 卡组织网络 | Card network | 按网络规则传递交易消息 |
| 给小林发卡的银行 | Issuer | 对这张卡的交易请求作授权决定 |

实际接入中，处理商、收单机构和平台可能承担多种角色。面试可以把收单侧、卡网络和发卡行合起来画成一个 **external processor / payment network**。下面画开一次，让你知道外部框里有什么。

```mermaid
sequenceDiagram
    participant M as 相机店
    participant P as 支付平台
    participant A as 收单侧
    participant N as 卡组织网络
    participant I as 发卡行
    M->>P: 提交付款请求与支付方式引用
    P->>A: 发起授权
    A->>N: 转交交易消息
    N->>I: 请求发卡行判断
    I-->>N: 批准或拒绝
    N-->>A: 传回授权结果
    A-->>P: 返回通道结果
    P-->>M: 告知当前状态
```

这张图画的是**消息传递**。批准的消息回来时，商家的银行账户不一定已经收到现金。

## 3　四个常见英文词，像酒店退房一样记

酒店入住时先在信用卡上预留额度，退房时根据实际费用确认收取。商店结账通常把前两步接得很近，顾客只感觉自己点了一次。

| 阶段 | 大白话 | 能下什么结论 |
|---|---|---|
| **Authorization 授权** | 发卡行批准这笔交易，可能先占用可用额度 | 尚不能据此认定已完成请款。授权可能到期或被撤销 |
| **Capture 请款** | 基于授权确认要收取的金额 | 本题约定通道确认足额 capture 成功，才把付款标为成功 |
| **Clearing / Settlement 清分与结算** | 各方核算应收应付，完成相关资金结算 | 可以用后续资金明细核对早先记录。可能晚于用户看到付款成功 |
| **Payout 商户打款** | 将商家可提取的资金按安排转到商家银行账户 | 可能汇总多笔交易，还涉及费用等调整 |

**本题的发货线**是可信渠道确认足额收款、金额币种和订单匹配，且通过商户自己的履约检查。只收到授权批准、前端跳转成功、银行短信或 HTTP 200，都不单独作为发货依据。不同产品可另定规则。

授权和请款可以分开调用，也可以向通道提交一笔自动请款的请求。贯穿示例采用后一种。若分开调用，要分别记录两步的操作、参考号和结果。请款超时，先查请款这一环，别从头重新授权扣款。

## 4　最关键的数据模型，一张应收单可以有多次尝试

**PaymentIntent** 承载「要收的这笔钱」。**Transaction / Payment attempt** 记录「为了收它，具体做了哪一次尝试」。**Database transaction** 则表示数据库里一组同成同败的操作。后两者英文都叫 transaction，含义不同。

```mermaid
erDiagram
    MERCHANT ||--o{ PAYMENT_INTENT : creates
    PAYMENT_INTENT ||--o{ PAYMENT_ATTEMPT : has
    MERCHANT {
        string merchantId PK
        string displayName
        string credentialRef
        string webhookConfigRef
    }
    PAYMENT_INTENT {
        string intentId PK
        string merchantId FK
        string orderId
        int amountMinor
        string currency
        string status
        int version
    }
    PAYMENT_ATTEMPT {
        string attemptId PK
        string intentId FK
        string operation
        string processor
        string requestRef
        string externalRef
        string status
        datetime createdAt
    }
```

**一对多**很好推导。还没刷卡时，一张付款单有零条尝试。第一张卡被明确拒绝，留下 A1。换卡后多一条 A2。系统保留两次记录，不能用第二次覆盖第一次。

| 对象 | 对应记录 | 它能回答什么 |
|---|---|---|
| Merchant | M7，相机店 | 谁在使用平台？能访问哪些付款单？ |
| PaymentIntent | PI42，O1234，2,499 美分 | 这张订单总体还需不需要收钱？ |
| PaymentAttempt | A1，明确拒绝 | 第一次为什么没收成？ |
| PaymentAttempt | A2，先超时，后核实已收 | 最终哪个动作产生了经济结果？ |

`2499` 对美元是 2,499 美分。用整数最小货币单位 **minor units**，避免二进制浮点金额误差。每笔必须带币种，其他币种的最小单位规则可能不同。不要把所有币种都当成乘 100。

**延伸。** 课堂上可以用一个带类型的 Transaction 统称 Charge、Refund、Dispute 等记录。工程上常把收款尝试、后续退款与争议、商户汇总打款、会计分录分开。退款有自己的记录并引用原交易，保留原来的成功事实。商户打款也可能对应多张订单。

## 5　三条主接口，三张白板图

### A　商户建付款单

商户后端从自己的订单系统核定金额，然后向平台发请求。例子使用自定义教学接口，路径、状态和幂等返回约定均服务于这道面试题。

```http
POST /payment-intents
Idempotency-Key: K-create-1234
Content-Type: application/json

{"orderId":"O1234","amountMinor":2499,"currency":"USD"}
```

```mermaid
sequenceDiagram
    participant M as 商户后端
    participant G as API Gateway
    participant P as Payment Service
    participant D as 数据库
    M->>G: 创建付款单，订单 O1234
    G->>P: 验证身份、限流，传入可信商户 M7
    P->>D: 按商户和订单建立或找回 PI42
    D-->>P: PI42 已持久保存
    P-->>G: 状态 CREATED
    G-->>M: 返回 PI42
```

**这时没有扣款。** 小林直接关掉浏览器，也只是留下了一张尚未付款的单子。商户把 PI42 和自己的订单关联起来，重新打开结账页可以找回它。

### B　顾客提交支付方式，平台执行一次尝试

卡号在平台托管的输入组件中采集，商户业务接口只携带支付方式引用。第二次换卡后的请求可以写成下面这样。

```http
POST /payment-intents/PI42/transactions
Idempotency-Key: K2
Content-Type: application/json

{"type":"charge","paymentMethodRef":"PM2"}
```

```mermaid
sequenceDiagram
    participant C as 顾客与托管支付组件
    participant M as 商户后端
    participant T as Transaction Service
    participant D as 平台数据库
    participant X as 外部通道
    C-->>M: 支付方式引用 PM2
    M->>T: 经网关提交 PI42 和 K2
    T->>D: 验证归属并登记 A2、参考号 R2
    D-->>T: 提交成功
    T->>X: 按 R2 提交收款
    alt 通道给出确定结果
        X-->>T: 收款成功或明确拒绝
        T->>D: 同步更新尝试和付款单
    else 等待超时
        T->>D: 标记待核实，保留 R2
    end
    T-->>M: 返回当前已知状态
```

Payment Service 负责付款单和查询，Transaction Service 负责尝试和外部通道适配。可以先在同一个支付应用里分模块，关键写入使用一个本地事务边界。远程调用发生在数据库事务提交之后，不长时间占着行锁等银行。

### C　商户查询状态

```http
GET /payment-intents/PI42
```

```json
{
  "intentId": "PI42",
  "orderId": "O1234",
  "amountMinor": 2499,
  "currency": "USD",
  "status": "PENDING_VERIFICATION",
  "latestAttemptId": "A2",
  "version": 5
}
```

```mermaid
flowchart TD
    A["商家查询 PI42"] --> B["网关确认商户身份"]
    B --> C["Payment Service 按商户与单号查"]
    C --> D{"读到什么状态"}
    D -->|"成功"| E["核对金额与订单，进入履约流程"]
    D -->|"明确拒绝且允许再试"| F["请顾客更换支付方式"]
    D -->|"结果未定"| G["显示处理中，稍后再查"]
    G -->|"退避并限制频率"| A
```

查状态是 **polling 轮询**。商户也可以订阅 **webhook**，等系统有结果时主动通知它。两者可以共存，详见 [06](06-webhooks.md)。

## 6　把小林的整段经历写成状态机

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PROCESSING : 接受一次尝试
    PROCESSING --> REQUIRES_PAYMENT_METHOD : 明确拒绝且允许换卡
    REQUIRES_PAYMENT_METHOD --> PROCESSING : 顾客换卡重新确认
    PROCESSING --> PENDING_VERIFICATION : 未知结果
    PENDING_VERIFICATION --> REQUIRES_PAYMENT_METHOD : 核实未收款且允许重试
    PENDING_VERIFICATION --> SUCCEEDED : 核实足额收款
    PROCESSING --> SUCCEEDED : 直接确认足额收款
    PROCESSING --> FAILED : 确定未收款且流程终止
    CREATED --> CANCELED : 尚未付款就取消
    SUCCEEDED --> [*]
    FAILED --> [*]
    CANCELED --> [*]
```

这是自动请款主流程的简化状态机。分离授权时，可增加 `AUTHORIZED / REQUIRES_CAPTURE`。需要持卡人额外验证时，可增加 `REQUIRES_ACTION`。结果未明时，取消请求也要经过通道确认，不能在本地直接划掉。

| 付款单版本 | 这一刻发生什么 | 付款单状态 | 小林应该看到什么 |
|---|---|---|---|
| v1 | 商家创建 PI42 | CREATED | 请付款 |
| v2 | 接受 A1 | PROCESSING | 正在支付 |
| v3 | A1 明确拒绝 | REQUIRES_PAYMENT_METHOD | 请换一张卡 |
| v4 | 接受 A2 | PROCESSING | 正在支付 |
| v5 | R2 的回包没到 | PENDING_VERIFICATION | 正在核实，请勿重复付款 |
| v6 | 按 R2 查明已收 2499 美分 | SUCCEEDED | 支付成功 |

**A1 失败，PI42 仍可继续。A2 超时，PI42 暂时不能再收。** 读懂这两句，就能解释为什么付款意图和刷卡尝试要分开。

> A payment intent tracks what the merchant wants to collect. Each attempt records what we actually tried. A declined attempt can lead to a new attempt, but an unknown outcome needs verification first.

[下一篇 · 为什么商家网站上的卡号不需要交给商家后台](02-security.md)
