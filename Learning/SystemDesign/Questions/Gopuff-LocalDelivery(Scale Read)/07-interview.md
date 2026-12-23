# 07｜English Mock Interview · Local Delivery

[学习地图](README.md) · [20 分钟复习](06-review.md)

**练法**　第一遍只读 Candidate，约两到三分钟。第二遍只看 Interviewer 的问题，自己答。想不起术语时，先说早餐订单里具体发生了什么。

## Main conversation

**Interviewer** — Design a local delivery service like Gopuff.

**Candidate** — I’d like to clarify the delivery promise first. Does one hour mean driving time or total time to the door? Can several warehouses fill one order? And if one item is missing, should we reject the whole order?

**Interviewer** — Use driving time. We can split fulfillment, but the order has to succeed or fail as a whole. Focus on browsing and checkout.

**Candidate** — Great. I’ll keep payments and driver dispatch out of scope. I’ll target under 100 milliseconds for availability. Browsing can be slightly stale, but we can’t sell the last item twice.

**Interviewer** — What would the API and data model look like?

**Candidate** — I’d expose a GET endpoint for availability and a POST endpoint for orders. Both need the destination. An item describes a product. Inventory tracks the quantity of that product at each warehouse. An order has line items that record which warehouse supplied each unit.

**Interviewer** — How do you decide what the customer can buy?

**Candidate** — I’d shortlist warehouses by distance, then batch travel-time estimates from each warehouse to the customer. A nearby warehouse might be across a river. I’d keep the ones within an hour, sum their stock by SKU, and paginate the results.

**Interviewer** — Suppose we process ten million orders a day. What would you scale first?

**Candidate** — With ten page views per session and five percent conversion, that’s about two hundred availability reads per order. I’d expect roughly twenty-three thousand reads per second on average. I’d cache popular results, serve misses from read replicas, and partition inventory by region.

**Interviewer** — Two customers want the last loaf of bread. What happens?

**Candidate** — At checkout, I’d recheck delivery eligibility and use a short transaction on the primary. Each update checks that enough stock remains. If I can’t fill the whole basket, I roll everything back, including any milk I’ve already deducted. I only confirm the order after commit.

**Interviewer** — What if the response gets lost?

**Candidate** — The client retries with the same idempotency key. I enforce uniqueness per customer and key. If the original order committed and the request matches, I return that order without deducting stock again.

**Interviewer** — What would you monitor?

**Candidate** — End-to-end read latency, replica lag, and how often checkout rejects an item we just showed as available. That last metric tells me when stale reads are hurting customers.

## Three follow-ups

**Interviewer** — What changes if a single warehouse has to fill the basket?

**Candidate** — I’d find the warehouses that can fill each requested quantity and intersect those sets. One warehouse has to satisfy every line.

**Interviewer** — What if PostgreSQL aborts a serializable transaction?

**Candidate** — I’d retry the whole transaction with a fresh inventory read and bounded backoff. If we’re genuinely out of stock, I’d tell the customer.

**Interviewer** — Can you still make the order atomic across independent shards?

**Candidate** — A local transaction can’t cover independent databases. I’d first try to keep related inventory and orders together. If we must span shards and need strict atomicity, I’d use a distributed transaction protocol.

## 卡住时，先说左边这句

| 朴素英文 | 面试关键词 |
| --- | --- |
| Which warehouses can get here in time? | delivery eligibility |
| Add up the stock for each product. | aggregate inventory by SKU |
| The number on the screen may be a little old. | stale read |
| Only take the item if it’s still there. | conditional update |
| Either we sell the whole basket or we sell nothing. | atomic checkout |
| We’ve seen this request before. Return the same order. | idempotent retry |

## 30-second version

> I’d split the system into browsing and checkout. For browsing, I’d filter warehouses by travel time and sum inventory by product. Caches and read replicas keep that fast. At checkout, I’d recheck eligibility and deduct stock in one database transaction. If any item is missing, the whole order rolls back. A unique request key makes retries safe.

[回到首页](README.md)
