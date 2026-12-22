# 08　English mock interview｜Design Instagram

[目录](README.md)　·　[五分钟速记](07-recall.md)

主对话约三分钟。第一遍读全程，第二遍只看 **Interviewer**，合上答案自己讲。卡住时先说用户遇到了什么问题，再说你会怎么解决。

## 1　Clarify the scope

**Interviewer**　How would you design Instagram?

**Candidate**　Can we focus on posting a photo or video with a caption, following other users, and viewing their posts newest first? I’ll leave recommendations, comments and live streaming out of scope.

**Interviewer**　Yes. Assume 500 million daily active users, 100 million posts a day, and a 500-millisecond feed target. New posts can take up to two minutes to reach followers.

**Candidate**　I’ll measure feed response time and media startup separately. If users refresh five times a day, that’s about 29,000 feed requests per second on average. I’d look at peak traffic as well.

## 2　Start with the data and APIs

**Interviewer**　What would you store?

**Candidate**　I’d store users, posts and follow relationships in a database. Media bytes go into object storage. A post holds the author, caption, media reference and publication time. The main endpoints are POST /posts, POST /follows and GET /feed with a cursor.

**Interviewer**　How would you model a follow?

**Candidate**　I’d index by follower ID to find the people I follow. I’d also keep a reverse index by author ID so I can find the people who follow that author.

## 3　Build the feed

**Interviewer**　What happens when I open the app?

**Candidate**　The simplest approach is to fetch recent posts from each account you follow and merge them by time. If you follow a thousand accounts, even fast lookups can add up. That’s read amplification.

**Interviewer**　How would you improve it?

**Candidate**　For most authors, background workers add each new post ID to their followers’ inboxes. On a feed request, I can read one ordered list and batch-fetch the post details.

## 4　Handle a celebrity

**Interviewer**　What if someone has ten million followers?

**Candidate**　One post could trigger ten million writes. I’d keep that author’s recent posts in a shared timeline and pull them when a follower opens the feed. I’d merge them with the inbox, remove duplicates and paginate by publication time and post ID.

**Interviewer**　How would you choose the cutoff?

**Candidate**　I’d measure delivery lag and feed latency. Posting frequency and the number of active followers matter too.

## 5　Upload and deliver media

**Interviewer**　How do you handle a four-gigabyte video on an unreliable connection?

**Candidate**　I’d create a pending post and issue presigned URLs for multipart upload. The phone uploads directly to object storage and retries failed parts. Once the upload is complete, a worker prepares a playable version. Only then do we publish the post.

**Interviewer**　How do you make playback feel fast?

**Candidate**　I’d serve thumbnails and video segments through a CDN. The player can start at a lower bitrate and switch up when the connection improves.

## 6　Close

**Interviewer**　What would you monitor first?

**Candidate**　Feed latency, time from publication to visibility, and time to first frame. Those tell me whether users are waiting for the list, a new post, or the media itself.

---

## Three quick follow-ups

**What if a worker processes the same post twice?**

I’d use the post ID as the sorted-set member and the original publication time as its score. Retrying the same delivery won’t create a duplicate or move the post to the top.

**What if Redis goes down?**

I’d fail over to a replica if possible. For missing inboxes, I’d rebuild recent entries from follow relationships and author timelines, with rate limits to protect the database.

**Why doesn’t a queue solve the celebrity problem?**

A queue lets the author return sooner. We still owe ten million deliveries. Pulling a shared timeline on demand can eliminate that burst of writes.

## 临场卡住时，记住这四个开头

| 想表达什么 | 可以直接说 |
|---|---|
| 先给一个简单版本 | “Let me start with the simplest version and show where it breaks.” |
| 解释瓶颈 | “The expensive part is how many accounts we touch per request.” |
| 说明权衡 | “We’re trading extra writes and storage for faster reads.” |
| 回到用户体验 | “Can we separate time to fetch the feed from time to see the first frame?” |

[回到学习目录](README.md)
