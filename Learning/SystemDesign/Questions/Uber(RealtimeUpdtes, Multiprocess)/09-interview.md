# 09　英文模拟面试｜Design a ride-sharing service like Uber

[目录](README.md) · [20 分钟速记](08-review.md) · [查看白板](07-whiteboard.md)

先读主线，第二遍只看问题，尽量每次用两三句回答。脑子里只放一位乘客、两位司机和一张十秒有效的邀请。

## Three-minute interview

**Interviewer**　Can you design a ride-sharing service like Uber?

**You**　Sure. I’d focus on fare estimates, ride requests, matching, and the driver’s decision. Can I assume one active offer per ride and per driver? How quickly should we return a result?

**Interviewer**　Yes. We want a match or a clear failure within a minute. A stadium could generate 100,000 requests at once.

**You**　I’ll start with a normal ride, then cover location updates, double booking, and peak traffic. I’ll keep ratings, scheduled rides, and payments out of scope for now.

**Interviewer**　How does a rider request a car?

**You**　The rider sends a pickup point and a destination. The ride service gets a route estimate, calculates the fare, and saves a quote. When the rider confirms, I validate the fare ID and create a ride. An idempotency key makes retries safe.

**Interviewer**　How do you find nearby drivers?

**You**　I’d keep recent driver locations in a regional geospatial index such as Redis GEO. I’d search around the pickup point, filter out stale locations and unavailable drivers, then rank a short list by pickup ETA. A driver across a river might be closer but take longer to arrive.

**Interviewer**　What if two riders want the same driver?

**You**　I’d reserve both the ride and the driver in a short transaction. The offer has a unique ID and expires in ten seconds. Only after that transaction commits do I notify the driver. I don’t hold a database lock while waiting for a person.

**Interviewer**　What if the driver accepts too late?

**You**　I check the driver’s identity, the current offer ID on both records, and the deadline. If the offer is still valid, I bind the driver and ride atomically. A late reply can’t override a newer offer.

**Interviewer**　What if nobody responds?

**You**　A durable timer wakes the matching workflow. It checks whether the same offer is still pending. If it has expired, we release that reservation and try the next candidate. We stop when we run out of candidates or time.

**Interviewer**　How do you handle a stadium emptying out?

**You**　I’d save the ride and a dispatch event together, then route the event to a regional queue. Workers can start matching workflows in parallel. I’d watch the oldest request and the remaining time budget. If we’re short on drivers, we should tell riders promptly.

**Interviewer**　Where do you need strong consistency?

**You**　A slightly stale location may give us a poor candidate. A stale assignment decision could promise the same driver to two riders. I can tolerate some lag in discovery, but I need an authoritative, atomic decision for assignment.

## Short follow-ups

| Interviewer | You |
| --- | --- |
| How much location traffic do you expect? | Ten million active drivers reporting every five seconds produce about two million updates per second. I’d adjust the interval based on speed and pickup proximity. |
| Why not just use a Redis lock? | A lease can expire while an old worker is still running. I’d use it to reduce contention and verify ownership again when committing the assignment. |
| Does a TTL trigger the next offer? | It makes the old reservation expire. A durable timer or a delayed task still has to move the workflow forward. |
| What if a worker crashes before acknowledging the queue? | The task may be delivered again. I’d use the ride ID to find the existing workflow and resume safely. |
| What happens at a shard boundary? | I’d query the intersecting shards in parallel, deduplicate by driver ID, and send the reservation to one authoritative owner. |
| What would you measure? | Time to match or fail, the age of the oldest queued request, location freshness, and any overlapping assignments. |

## Thirty-second closing answer

> I’d separate driver discovery from assignment. A geospatial index gives us nearby candidates. A short transaction reserves one driver for one ride, and a durable workflow handles timeouts and retries. Regional queues absorb bursts. The key guarantee is that an expired offer can never take a driver away from a newer assignment.

## 紧张时换成简单说法

| 关键词 | 可以直接说 |
| --- | --- |
| Proximity search 附近查询 | Who is close enough to pick up this rider? |
| Stale location 过期定位 | We haven’t heard from this driver in a while. |
| Atomic update 原子更新 | Both records change together, or neither changes. |
| Idempotency 幂等 | Retrying the same request won’t book another car. |
| Durable execution 持久化执行 | Another worker can pick up where the last one stopped. |
| Trade-off 权衡 | This saves work, but the map may be a little less accurate. |

[回到目录](README.md)
