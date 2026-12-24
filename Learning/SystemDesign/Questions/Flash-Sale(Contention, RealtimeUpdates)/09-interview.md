# 09｜English Mock Interview · Design a Flash Sale System

[学习地图](README.md) · [20 分钟复习](08-review.md)

先跟读 Candidate，约两到三分钟。再遮住回答，按提问顺序自己讲。重点练习解释“为什么换方案”。

## Main interview

**Interviewer** — Ten million people want ten thousand pairs of limited-edition shoes at noon. How would you design the sale?

**Candidate** — Can buyers take any pair within the same size? Is there a one-pair limit per account? And does the buyer need to start payment or finish payment before the reservation expires?

**Interviewer** — Assume one size and one pair per account. They have ten minutes to start payment. Give everyone who arrives on time a fair chance.

**Candidate** — Buyers can view the product, reserve a pair, and complete payment. My key invariant is that every pair is either available, held by one buyer, or sold. A pair can never belong to two buyers at once.

**Interviewer** — How would you reserve a pair?

**Candidate** — I’d start with a conditional update that decrements inventory only if stock is positive. I’d create the reservation in the same transaction and return its ID and expiration time. The transaction ends before the buyer enters payment details.

**Interviewer** — What breaks under heavy traffic?

**Candidate** — The counter becomes a hot row. Redis could make each update faster, but all buyers would still compete for one key. With only ten thousand pairs, I’d create one available row per pair. Each transaction locks one free row with FOR UPDATE SKIP LOCKED, removes it from the pool, and creates the reservation.

**Interviewer** — Do you let all ten million users try that?

**Candidate** — I’d put a virtual waiting room in front of the reservation endpoint. If load tests show ten thousand safe transactions per second, I might start at eight thousand admissions per second. I’d adjust for retries, database latency, and remaining stock.

**Interviewer** — What makes that fair?

**Candidate** — I’d randomize the people already waiting at noon, then append later arrivals in FIFO order. Each account gets one queue entry. A short-lived signed token lets the buyer attempt a reservation. The database still has to grant it.

**Interviewer** — What if payment starts just before expiration?

**Candidate** — I’d atomically mark the reservation as payment in progress, then call the provider outside the transaction. A verified webhook completes the purchase. If the outcome is unclear, I’d check with the provider before releasing the pair.

**Interviewer** — How do abandoned pairs get back into circulation?

**Candidate** — When the pool looks empty, one admitted request can reclaim a batch of expired, unpaid reservations. It keeps one pair and returns the rest in the same transaction. A background check also wakes the waiting room when stock becomes available.

## Four pressure questions

**Interviewer** — Does an empty SKIP LOCKED result mean you’re sold out?

**Candidate** — Some rows may be temporarily locked. I’d check for reclaimable stock and distinguish temporary unavailability from a final sellout.

**Interviewer** — What if the client retries after the response gets lost?

**Candidate** — I’d look up the original request by its idempotency key. A database constraint also prevents the same account from holding two pairs.

**Interviewer** — How do you preserve ordering across Redis shards?

**Candidate** — Each entry gets a globally comparable ordering key. The controller merges the shard heads under a single admission budget. That preserves admission order. Network delays can still affect who completes the reservation first.

**Interviewer** — What if the payment provider sends the same webhook twice?

**Candidate** — I’d deduplicate event IDs and guard the purchase state transition. A completed purchase can’t trigger a second fulfillment.

## 30-second answer

> I’d use a waiting room to control access, then reserve one inventory unit in a short database transaction. Buyers have ten minutes to start payment. I’d protect in-flight payments, reclaim abandoned reservations, and use idempotency keys for retries. For fairness, I’d randomize the pre-sale group and admit later arrivals in order.

## 想不起术语，先用短句

| 中文想法 | 一句就能讲明白 | 关键词 |
| --- | --- | --- |
| 都抢同一行，谁也快不了 | Every buyer is waiting on the same row. | hot-row contention |
| 鞋可以等人，数据库锁不能一直等 | I hold the item for the buyer and release the database lock. | short transaction |
| 这双忙，就拿旁边那双 | If one unit is locked, I try the next one. | SKIP LOCKED |
| 放人速度要看后端能力 | I admit buyers at a rate the database can sustain. | admission control |
| 消息超时，可能已经扣了钱 | A timeout leaves the payment outcome unknown. | reconciliation |
| 旧任务不能拿走新买家的鞋 | I check the reservation ID and its current state before release. | ownership check |

[回到首页](README.md)
