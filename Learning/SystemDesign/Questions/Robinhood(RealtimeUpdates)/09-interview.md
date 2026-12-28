# 09 ｜ Mock Interview · Design a Stock Trading Platform

主线用约 3 分钟练习。第一次照读，第二次只看 Interviewer，第三次边说边画。先讲「价格怎么送」，再讲「订单怎么查证」。

## Main flow

**Interviewer**  
Design a trading platform like Robinhood.

**Candidate**  
I’ll focus on the brokerage layer. Users can watch live prices, place market or limit orders, cancel open orders, and view their own orders. Does an external venue handle execution? Can we look up a submission by a client order ID?

**Interviewer**  
Yes. We have a market data feed, order APIs, and execution reports. We want low latency and few external connections.

**Candidate**  
I’d separate market data from order management. I’d target under 200 milliseconds for price updates and order acknowledgements. A limit order could take much longer to fill, or never fill at all.

**Interviewer**  
How would you deliver prices to millions of users?

**Candidate**  
A small set of feed handlers would update a latest-price cache and publish changes by symbol. Each client opens one SSE connection for its watchlist. Each server subscribes only to the symbols its local clients follow, then sends each update to the matching connections.

**Interviewer**  
What if a client connects just as the price changes?

**Candidate**  
I’d subscribe first, buffer updates, and read the snapshot. Then I’d send only updates newer than the snapshot. On reconnect, I’d refresh the latest price. That works because this screen only needs the current value.

**Interviewer**  
Walk me through an order.

**Candidate**  
I’d validate the request and save a pending order with an idempotency key and a stable client order ID. After committing locally, I’d submit it through a gateway with pooled connections. Once the venue accepts it, I’d store its external order ID. Acceptance is separate from execution.

**Interviewer**  
How do you apply a fill if the database is sharded by user?

**Candidate**  
A reverse index maps the venue’s order ID to our user ID and order ID. I’d use those to find the right shard. In one transaction, I’d record the unique execution and update the filled quantity. If the mapping isn’t ready, I’d keep the report for later processing.

**Interviewer**  
What happens if the venue accepts the order but its response gets lost?

**Candidate**  
I’d keep the result pending and query the venue using the original client order ID. I wouldn’t blindly submit a second order. A reconciliation worker would recover missing identifiers and executions.

**Interviewer**  
What if the customer cancels while an order is filling?

**Candidate**  
I’d record the cancellation request and keep processing fills. Suppose four of ten shares fill before the request, and another three fill while cancellation is pending. If the venue confirms cancellation of the remainder, I’d show seven filled and three cancelled.

## Short follow-ups

| Interviewer | Candidate |
|---|---|
| Why SSE over WebSockets? | Prices mostly flow from the server to the client. I’d consider WebSockets if clients frequently change subscriptions over the same connection. |
| Why avoid a queue before dispatch? | A backlog could delay a time-sensitive order or cancellation. I’d reserve capacity for dispatch and use durable messaging for downstream work. |
| Does a NAT gateway limit sessions? | It controls the source addresses seen by the venue. I’d use a bounded pool to control active sessions. |
| Can you drop updates? | I can coalesce display prices. I need a reliable record of each execution. |
| How do you prevent duplicate submissions? | A unique request key protects local creation. Safe external retries also depend on the venue’s deduplication contract. |
| What would you monitor? | Price freshness, acknowledgement latency, the oldest unresolved order, unmatched execution reports, and reconciliation discrepancies. |

## 30-second closing

“I’d separate a shared price feed from a private order workflow. The price path uses snapshots, per-symbol subscriptions, and SSE. The order path persists intent before dispatch, records executions idempotently, and reconciles uncertain outcomes with the venue. Users can see what was requested, what actually filled, and what remains open.”

---

[上一篇](08-review.md)　·　[返回目录](README.md)
