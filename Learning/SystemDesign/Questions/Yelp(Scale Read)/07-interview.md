# 07　English mock interview · Design Yelp

[目录](README.md)　·　[五分钟速记](06-recall.md)

**练法**　先只看 Interviewer，自己用一两句话回答。卡住时再读 Candidate。主对话约三分钟，可以直接朗读。

## 1　Scope

**Interviewer**　How would you design a local business review site like Yelp?

**Candidate**　I’d focus on three actions. Users can search by name, location and category, open a business page with reviews, and leave a one-to-five-star rating with optional text. Can a user review the same business twice?

**Interviewer**　No. Assume one review per user per business. Search should take under 500 milliseconds, and slightly stale results are fine.

**Candidate**　Great. I’ll treat that as a p95 target for the first page. I’ll keep search available even if the displayed rating is a little behind.

## 2　Scale

**Interviewer**　We have 100 million daily active users and 10 million businesses. Where would you expect pressure?

**Candidate**　On reads. If each user makes one read a day and the read-to-write ratio is a thousand to one, that’s about 1,200 reads and one new review per second on average. I’d measure peak traffic separately.

## 3　API and high-level design

**Interviewer**　Walk me through the main requests.

**Candidate**　The gateway routes searches and business details to a Business Service. Both are GET requests, and I’d paginate the results and reviews. A Review Service handles POST requests and takes the user ID from the authenticated session. I’d start with one Postgres database so a review and its rating update can commit together.

## 4　Search

**Interviewer**　Find coffee shops within two kilometers that have “coffee” in the name.

**Candidate**　I’d use an inverted index for the name, an exact filter for the category, and a spatial index for nearby businesses. The spatial index narrows the candidates. I’d check the actual distance and sort eligible shops by distance, with business ID as a tie-breaker.

**Interviewer**　Why check distance again?

**Candidate**　A shop in the corner of a bounding box can be outside the circle. With PostGIS, I can use ST_DWithin to handle that radius check.

## 5　Correctness

**Interviewer**　How do you keep the rating accurate if two reviews arrive together?

**Candidate**　I’d store the rating sum and review count. A unique constraint on user ID and business ID prevents duplicate reviews. Only a successful insert triggers an atomic increment of both counters in the same transaction. That way two different reviewers both count, and a double tap counts once.

## 6　Trade-offs

**Interviewer**　Would you introduce Elasticsearch?

**Candidate**　I’d first benchmark Postgres with PostGIS and full-text search. If we need independent search capacity or richer ranking, I’d add Elasticsearch. Postgres stays the source of truth. Change data capture keeps the search index up to date, and I’d monitor how far it falls behind.

## 7　Follow-up and close

**Interviewer**　What if I want coffee shops in a specific neighborhood?

**Candidate**　I’d resolve the neighborhood name to a polygon and check which stores fall inside it. For popular areas, I’d precompute membership and index the area IDs. I’d refresh them when a business moves or a boundary changes.

**Candidate**　To wrap up, I’d validate peak search latency, test concurrent reviews, and check that the search index can recover after an outage.

---

## 三个备用追问

**Why not put every review on a queue?**

The expected write rate is low. A short transaction gives us an immediate result. I’d revisit asynchronous aggregation if lock contention became a bottleneck and a delay was acceptable.

**What if the update depends on a value you read earlier?**

I’d include the version in the update condition. If another writer changed it, I’d roll back, reread the row and retry with a limit.

**What if the same change reaches the search index twice?**

I’d write the latest business summary by ID and reject older versions. Replaying an event should never add the same rating twice.

## 临场只记这四句

| 卡在哪里 | 用这句开始 |
|---|---|
| 需要补假设 | “Let me make one assumption so we can estimate the load.” |
| 准备画图 | “Let me walk through one search and one review.” |
| 想解释取舍 | “The trade-off is faster reads at the cost of a slightly stale index.” |
| 不确定要不要加组件 | “Before adding another system, I’d measure where the time goes.” |

[回到目录](README.md)
