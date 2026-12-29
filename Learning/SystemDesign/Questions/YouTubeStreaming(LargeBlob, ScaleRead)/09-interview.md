# 09 ｜ Mock Interview · Design YouTube

主线约 3 分钟。第一遍照读，第二遍只看 Interviewer，第三遍一边回答一边画图。卡住就顺着这五个词继续讲。

**Scope → Direct upload → Processing → Playback → Scale**

## Main conversation

**Interviewer**  
Design a video platform like YouTube.

**Candidate**  
I’ll focus on uploading prerecorded videos and watching them on demand. Can we leave live streaming, search, and recommendations out of scope? What file sizes and traffic should I plan for?

**Interviewer**  
Yes. Some files are tens of gigabytes. Assume one million uploads and a hundred million views per day. Uploads should resume after a disconnect.

**Candidate**  
I’d separate video metadata from media files. The video service would store the owner, title, processing status, and playback entry point, keyed by video ID. Object storage would hold the original and the processed files.

**Interviewer**  
How would you handle a large upload?

**Candidate**  
The client starts an upload session and gets presigned URLs for individual parts. It uploads directly to object storage with bounded parallelism. We track part numbers and ETags. After a disconnect, we verify the saved progress and retry only missing or invalid parts.

**Interviewer**  
Can viewers watch the video as soon as the upload finishes?

**Candidate**  
In my initial design, the complete object triggers an asynchronous workflow. Workers create multiple quality levels with aligned segment boundaries. We validate the outputs, generate media playlists and a primary playlist, and publish the playback URL only when the advertised versions are ready.

**Interviewer**  
How does the player handle a slow network?

**Candidate**  
It fetches the playlist through a CDN, picks a compatible rendition, and buffers a few seconds. For each next segment, it looks at recent throughput and buffer health. If the connection slows down, it requests a lower-bitrate segment at the next aligned boundary.

**Interviewer**  
Why do you split the video twice?

**Candidate**  
Upload parts are byte ranges for reliable transfer. Playback segments represent time intervals that the player can decode with the right initialization data. A random eight-megabyte block might start in the middle of a frame.

**Interviewer**  
What if a new video goes viral?

**Candidate**  
I’d cache its metadata to protect the hot database partition. The CDN would serve the playlists and media segments near viewers. I’d track startup time, rebuffering, cache hit rates, and origin bandwidth separately.

## Short follow-ups

| Interviewer | Candidate |
|---|---|
| What if the upload notification arrives twice? | I’d identify the workflow by video ID, source version, and processing profile. Repeated notifications should converge on the same work. |
| What if one segment fails? | I’d retry that task and check the set of required outputs before publishing. Duplicate successes can’t make up for a missing segment. |
| Could the video be available sooner? | We could publish a complete low-resolution version first, then add higher resolutions in a new playlist version. |
| Why not always serve the highest resolution? | A two-second segment at six megabits per second takes six seconds to download on a two-megabit connection. With four seconds buffered, playback stalls for two seconds. |
| How would you support resume watching? | I’d store a playback position per viewer and video, then map that timestamp to a segment on the next device. |

## 30-second closing

“The application handles permissions and metadata. Large files move directly through object storage and the CDN. An asynchronous pipeline prepares aligned quality levels, and the player adapts to the network as it goes. The main trade-off is extra processing and storage up front for faster startup and fewer interruptions across repeated views.”

---

[上一篇](08-review.md)　·　[返回目录](README.md)
