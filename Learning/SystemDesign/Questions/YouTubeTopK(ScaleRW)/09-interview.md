# 09 ｜ Mock Interview · YouTube Top K Videos

**练法**　主线约三分钟。第一遍照读 Candidate，第二遍只看 Interviewer，第三遍一边说一边画图。说到第 4 轮时，主动给出证明。

## Main conversation

**Interviewer**  
Design a service that returns the most viewed videos on YouTube.

**Candidate**  
I’d like to clarify the time window first. At 10:06, does “last hour” mean nine to ten, or the trailing sixty minutes? Do we need exact counts?

**Interviewer**  
Use the last completed hour, day, and calendar month, plus all time. Counts must be exact. K is at most one thousand.

**Candidate**  
I’ll use UTC and count valid views by event time. I’ll break ties by video ID. I’ll aim for a one-minute counting delay and reads in tens of milliseconds. Can we revise a published result if a view arrives late?

**Interviewer**  
Yes. Assume we already have a Kafka stream with seventy billion views a day.

**Candidate**  
That’s roughly eight hundred thousand events per second on average. I’d partition by video ID and combine repeated views in short batches. Each shard would maintain a score per video for each supported window. I’d index those scores by window, descending view count, and video ID.

**Interviewer**  
How do you get the global result without reading every video?

**Candidate**  
Each shard sends its top thousand for the same cutoff. If a video misses that list, a thousand videos on its own shard already outrank it. It can’t make the global list. This works because each video has one complete score. I’d merge the sorted lists with a heap.

**Interviewer**  
Can we merge the hourly winners to get the daily winner?

**Candidate**  
No. A video could finish second every hour and still win the day. I’d add up each video’s views across hours before ranking, or maintain daily totals as the events arrive.

**Interviewer**  
What happens when a user opens the page?

**Candidate**  
A background job publishes a complete, versioned snapshot to Redis. The API reads the requested window and returns the first K entries. If a shard falls behind, I won’t publish a partial result. If stale reads are allowed, I’ll return the last complete snapshot with its actual cutoff.

**Interviewer**  
What if a consumer crashes after writing to the database?

**Candidate**  
I’d commit the increments and the partition’s next offset in the same shard transaction. On restart, I’d resume from that stored position. Duplicate events at different offsets require a separate event ID or an upstream uniqueness guarantee.

## Optional follow-ups

| Interviewer | Candidate |
|---|---|
| What if we need the trailing hour? | I’d keep minute buckets, add the newest minute, and subtract the expired minute. I’d keep scores outside the top K because today’s leader can lose views as they expire. |
| What if one video goes viral? | I’d split its traffic before the bottleneck, count each subkey locally, and recombine the partial counts before ranking. |
| Could you do this with Flink? | Yes. I’d keep keyed counts and local rankings in Flink, merge candidates per window, and publish snapshots through an idempotent sink. I’d recover state and source positions from a checkpoint. |
| Can we trade accuracy for memory? | If approximate rankings are acceptable, I’d use a Count-Min Sketch and a separate candidate set. I’d measure how often we miss videos near the cutoff. |

## 30-second closing

“I’d separate counting from serving. The write path groups views by video and maintains complete window scores. Each shard sends a small ranked list, and a background job merges those lists at a common cutoff. The read path just returns the requested prefix of a published snapshot. The key trade-off is extra work on writes in exchange for fast, predictable reads.”

---

[上一篇](08-review.md)　·　[返回目录](README.md)
