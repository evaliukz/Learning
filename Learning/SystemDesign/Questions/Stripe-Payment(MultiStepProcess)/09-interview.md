# 09　English mock interview｜Design a payment system

[目录](README.md)　·　[五分钟白板速记](08-recall.md)

主对话约三分钟。先读 Interviewer，自己回答两句。第二遍再按顺序连起来讲。

## 1　Scope

**Interviewer**　Design a payment platform like Stripe.

**Candidate**　Can I focus on one full card payment per order? Merchants should be able to create a payment, customers should be able to pay, and merchants should get status updates. I’ll leave refunds, subscriptions and payouts for later.

**Interviewer**　Yes. Assume ten thousand payments per second at peak.

**Candidate**　I’d prioritize preventing duplicate charges, protecting card data and keeping a durable history of every attempt.

## 2　Model and APIs

**Interviewer**　How would you represent a payment?

**Candidate**　A payment intent records what a merchant wants to collect. An attempt records one try. If a card is declined, the customer can try another card under the same intent. I’d expose endpoints to create the intent, submit an attempt and look up the current status.

## 3　Security

**Interviewer**　How do we keep card details safe?

**Candidate**　I’d use hosted payment fields. Card details go directly to the payment provider, and the merchant receives a payment method reference. On the server, I’d authenticate the merchant and check that the intent belongs to that merchant.

## 4　Concurrency

**Interviewer**　What if the customer clicks Pay twice?

**Candidate**　I’d store the merchant’s idempotency key with the request parameters. A retry returns the original operation. Two devices might send different keys, so I’d also use a conditional update to allow only one active attempt per intent.

## 5　The critical failure

**Interviewer**　The bank charged the customer, but your service timed out. What happens next?

**Candidate**　Before contacting the processor, I’d persist the attempt and a stable reference. On timeout, I’d mark the outcome as unknown and block a new charge. I’d check the original reference, handle verified callbacks and reconcile against processor files.

**Interviewer**　Would you retry through a second processor?

**Candidate**　Only if we’ve confirmed the first attempt didn’t charge the card and a new attempt is allowed. The second processor may not recognize the first charge.

## 6　Audit and notifications

**Interviewer**　How does the merchant know when to ship?

**Candidate**　Once capture is confirmed, I’d commit the payment state and an outbox event together. A webhook worker sends a signed notification. The merchant verifies and stores it before acknowledging receipt, then processes fulfillment once per order.

## 7　Scale and close

**Interviewer**　How would you scale this?

**Candidate**　I’d scale stateless services horizontally and measure how many writes and events each payment generates. I’d key the event stream by payment intent and consider merchant-based sharding if needed. I’d monitor unresolved payments, reconciliation discrepancies and webhook delays.

---

## Three follow-ups

**What if the processor doesn’t support idempotent retries?**

I’d avoid resubmitting an uncertain charge. I’d use a status inquiry, a settlement report or manual review to resolve it.

**What if the database commits but publishing the event fails?**

The event is still in the outbox. We can publish it again without repeating the charge. Consumers need to handle duplicates.

**What if two success notifications have different event IDs?**

I’d also enforce uniqueness on the fulfillment action. Two valid messages about the same order should produce one shipment.

## 卡住时可以直接用的句子

| 想表达什么 | 一句英文 |
|---|---|
| 先讲系统必须守住的底线 | “Let me start with what must remain true, even during a failure.” |
| 解释为什么要留参考号 | “I need a way to look up the operation even if I lose the response.” |
| 明确本地事务边界 | “Our database can roll back its own writes. It can’t roll back the bank.” |
| 说明安全重试的原则 | “Before retrying, I’d ask whether the first request could already have taken effect.” |

[回到学习目录](README.md)
