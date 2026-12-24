# 09｜English Mock Interview · Design a Metrics Monitoring Platform

[学习地图](README.md) · [20 分钟复习](08-review.md)

第一遍只跟读 **Candidate**，约两到三分钟。第二遍看问题自己回答。卡住时先说清楚“哪里慢、为什么、怎么办”，再补英文术语。

## Main interview

**Interviewer** — Design a monitoring platform like Datadog. Where would you start?

**Candidate** — I’d focus on metrics, dashboards, alert rules, and notifications. I’ll leave logs and traces out of scope. How many hosts do we monitor, and when does the alert latency clock start?

**Interviewer** — We have 500,000 hosts. Each emits 100 points every ten seconds. Dashboards should load in seconds. Once a rule has enough evidence, it should fire within a minute.

**Candidate** — That’s five million points per second. At 100 to 200 bytes per point, we’re taking in about half a gigabyte to one gigabyte per second. I’d separate continuous ingestion, bursty dashboard reads, and alert evaluation.

**Interviewer** — Walk me through the write path.

**Candidate** — An agent on each host batches 100 points at a time. That brings us down to roughly 50,000 requests per second. The ingestion service validates the batch and enforces label limits. It then publishes to Kafka. Consumers write to a sharded time-series store and handle retries idempotently.

**Interviewer** — Why limit labels?

**Candidate** — A metric name and its full label set identify a series within a tenant. A unique request ID could create a new series for every request. I’d use route templates, cap active series per tenant, and keep request IDs in traces.

**Interviewer** — How would you serve a 30-day chart?

**Candidate** — At ten-second resolution, one series has 259,200 points over 30 days. If the user wants hourly trends, I only need 720 hourly summaries. I’d cache aligned historical chunks and query the recent tail directly.

**Interviewer** — What if the chart shows p99 latency?

**Candidate** — I’d merge compatible histograms before computing p99. Averaging host percentiles can hide a slow group of customers.

**Interviewer** — How would you handle alerts?

**Candidate** — I’d start with scheduled queries and reserve query capacity for alerting. With ten thousand rules evaluated every fifteen seconds, that’s about 667 evaluations per second. For critical rules that need faster detection, I’d run a separate stream processor off Kafka.

**Interviewer** — What happens when a hundred hosts fail together?

**Candidate** — I’d persist alert events, group related failures by service and region, and deduplicate retries. If delivery fails, I’d try a backup channel. If nobody acknowledges the incident, I’d escalate.

**Interviewer** — How do you know the platform itself is working?

**Candidate** — An independent watchdog expects a synthetic metric and a test notification. If either goes missing, it alerts the on-call engineer through a separate channel.

## Three follow-ups

**Interviewer** — Why can’t we just add more ingestion servers?

**Candidate** — The database still receives five million points per second. I’d measure the storage bottleneck and make sure consumers have enough spare capacity to drain a backlog.

**Interviewer** — Does a five-minute alert violate the one-minute target?

**Candidate** — The five minutes define how much evidence the rule needs. The one-minute target measures how quickly we detect the violation after that. I’d track notification delivery separately.

**Interviewer** — What if one minute of data goes missing?

**Candidate** — I’d mark that interval as unknown and report the data gap. I wouldn’t use it as evidence that the service recovered.

## 30-second answer

> I’d batch metrics at the edge, enforce cardinality limits, and use Kafka to buffer writes into a time-series database. Rollups and caching keep dashboards fast. Scheduled queries handle most alerts, and a streaming path handles urgent ones. I’d persist alert events, group related failures, and use an independent watchdog to catch failures in the monitoring platform itself.

## 说不出术语时，先用短句

| 想表达 | 可以先说 | 关键词 |
| --- | --- | --- |
| 不要每个点单独发请求 | Send a batch at a time. | batching |
| 这条线是新的吗？ | Have we seen this set of labels before? | series cardinality |
| 我们得比新数据进来的速度处理得更快 | We need spare capacity to catch up. | backlog recovery |
| 老数据先算好，需要时拿出来 | We can reuse hourly summaries. | rollups |
| 不能拿平均值还原分布 | We need to preserve the distribution. | histogram |
| 数据没来，不能当作零 | Missing data doesn’t mean zero. | data freshness |
| 同一件事别反复叫醒人 | Page once when the incident starts. | deduplication |

[回到首页](README.md)
