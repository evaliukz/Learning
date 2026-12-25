# 09　英文模拟面试｜Design live comments for a video stream

[目录](README.md) · [20 分钟复习](08-review.md) · [白板图](07-architecture.md)

用三分钟练主线。第一遍读完整对话，第二遍遮住回答，只看问题。先把小安发的一条评论送到小北屏幕上，再处理断线和爆红。

## Three-minute interview

**Interviewer**　Can you design a live commenting system for a video platform?

**You**　Sure. I’ll focus on posting comments, seeing new ones while watching, and scrolling back through earlier comments. How many viewers might join the hottest stream? Do we need to show every comment?

**Interviewer**　We could have a million viewers on one stream and thousands of comments per second. We want low latency. For huge events, a sample is fine.

**You**　I’ll target under 200 milliseconds from posting to display under normal network conditions. I’ll keep a complete history and allow a short delay between viewers. For a viral event, I’ll treat highlights as a separate delivery mode.

**Interviewer**　How does someone post a comment?

**You**　A viewer sends an HTTP POST with the video ID and the comment text. I get the author from the authenticated session. I save the comment and a pending publish event together. A request ID makes retries safe.

**Interviewer**　How would you show older comments?

**You**　I’d partition by video ID and sort by a stable position within each video. The first request returns the latest page. To scroll back, we ask for comments older than the last item on that page. New arrivals won’t shift the cursor.

**Interviewer**　Why would you choose SSE?

**You**　Most people watch and rarely post. Server-Sent Events let us push new comments over an open HTTP response. An occasional POST handles the other direction. If users needed frequent two-way interaction, I’d consider WebSockets.

**Interviewer**　What happens when viewers are on different servers?

**You**　I’d separate comment writes from live delivery. After a write commits, a relay publishes the event to a channel based on the video ID. Each subscribed server forwards the comment to its local viewers of that video.

**Interviewer**　Would every server need to process every comment?

**You**　That’s the problem with one global channel. I’d partition the traffic and route viewers of the same video to a small pool of servers. Each server subscribes only to the channels it needs. A busy video can use more than one server.

**Interviewer**　A viewer loses connectivity for five seconds. What happens next?

**You**　On reconnect, we can use Last-Event-ID or a saved client cursor. I’d subscribe and buffer new events first, replay the missing range from shared history, then merge by comment ID. For a long gap, I’d offer a way to jump to live.

**Interviewer**　What if one video gets 5,000 comments per second?

**You**　At that rate, a comment stays on a twenty-line screen for just four milliseconds. Since sampling is acceptable, I’d publish a shared snapshot through a CDN about once a second. Clients would display selected comments gradually. We trade some freshness and completeness in the live view for much lower origin load.

**Interviewer**　What would you monitor?

**You**　I’d track end-to-end latency, delivery backlog, reconnect rates, and outgoing bandwidth per server. For the CDN path, I’d also measure the age of the snapshot viewers actually see.

## Five short follow-ups

| Interviewer | You |
| --- | --- |
| Why is polling okay now? | Normal polling asks for different data per viewer. Here, many viewers fetch the same cached snapshot. The edge can reuse it. |
| What if Redis drops the last event? | A healthy SSE connection won’t reveal that. Each delivery server can periodically compare its room cursor with the committed position and fetch missing events. |
| Could we skip Pub/Sub? | Yes. A dispatcher could track which servers have viewers for each video and forward events directly. Keeping that map fresh is the hard part. |
| How do you avoid switching back and forth? | I’d use different thresholds for entering and leaving snapshot mode, and require the change to last for a while. |
| What if every comment must arrive within 200 milliseconds? | I’d keep full streaming, split the audience across servers, and quantify the required bandwidth. I’d flag any capacity gap before promising that target. |

## Thirty-second closing answer

> I’d use HTTP for writes and history, and SSE for live updates. A partitioned Pub/Sub layer routes each comment to the servers that need it. A shared history lets viewers catch up after a disconnect. For extreme traffic, if the product allows a sampled view, I’d move shared snapshots to the CDN and keep the full history available separately.

## 卡壳时可以直接换成这些短句

| 术语 | 更容易说出口的英文 |
| --- | --- |
| Fan-out 扇出 | One comment can turn into a million deliveries. |
| Viewer co-location 观众集中路由 | I’d group viewers of the same video on fewer servers. |
| Cursor 游标 | I’ll remember the last item I saw. |
| Bounded replay 有界重放 | I’ll limit how much we replay after a disconnect. |
| Hysteresis 滞回 | I’ll use one threshold to switch on and a lower one to switch back. |
| Trade-off 权衡 | We save work at the origin, but viewers may see comments a little later. |

[返回目录](README.md)
