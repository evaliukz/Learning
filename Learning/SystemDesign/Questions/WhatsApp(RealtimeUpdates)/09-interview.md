# 09　英文模拟面试｜Design a messaging app like WhatsApp

[目录](README.md) · [20 分钟复习](08-review.md) · [白板全景图](07-presence.md)

**练法**　先用三分钟把下面的对话念一遍。第二遍只看面试官的问题，尽量用两个短句答完。主线是一次发送，随时能画出接收人的手机和电脑。

## 1　Three-minute mock interview

**Interviewer**　Can you design a messaging app like WhatsApp?

**You**　Sure. I’d like to clarify the scope first. How large can a group be? Do messages need to reach every registered device, even if it’s offline? Are photos in scope?

**Interviewer**　Up to 100 people. Yes to photos and multiple devices. Support offline delivery for 30 days. Most chats are one-on-one.

**You**　I’ll treat a direct conversation as a group of two. For online users, I’ll aim for delivery in under 500 milliseconds under normal conditions. I’ll measure that from send to receipt on the target device, excluding the photo download.

**Interviewer**　What would you put on the whiteboard first?

**You**　I’d draw two chat servers behind a load balancer. Each device opens a WebSocket so it can send messages and receive updates on the same connection. Each server keeps a local map of the connections it owns.

**Interviewer**　Walk me through sending a message.

**You**　Alice sends a chat ID, a client-generated request ID, and the message. I check membership and resolve the recipients’ devices. For a small chat, I save the message and one pending inbox entry per target device in a single transaction. Once it commits, I tell Alice we’ve accepted it.

**Interviewer**　What if the recipient is connected to the other server?

**You**　That server subscribes to the recipient’s channel. I publish a notification through a sharded Redis Pub/Sub layer. The subscribed server finds the right local socket and pushes the message. If the notification is lost, the inbox still holds the pending delivery.

**Interviewer**　Bob’s phone is online but his laptop is off. What happens?

**You**　The phone saves the message locally and sends an acknowledgment. I remove only the phone’s entry. When the laptop reconnects, it restores its subscription and fetches its own pending messages. It can catch up within the retention window.

**Interviewer**　What if the acknowledgment gets lost?

**You**　We may send the same message again. The device recognizes the message ID, skips the duplicate, and acknowledges it again. If Alice retries the original send, her request ID lets us return the same message ID.

**Interviewer**　What if the connection is healthy but Redis drops the last notification?

**You**　A later message might never arrive to reveal the gap. I’d include the recipient’s latest committed sequence in an application heartbeat. If the device is behind, it syncs its inbox. The server needs an independent way to check that sequence.

**Interviewer**　And the photos?

**You**　I’d give Alice a short-lived upload URL. She uploads directly to object storage and sends a stable attachment ID in the message. After checking access, we issue a fresh download URL when Bob opens the photo.

**Interviewer**　What’s the main trade-off?

**You**　We spend extra writes to track delivery per device. In return, each device can recover independently, and we can keep the live notification path simple.

## 2　Five quick follow-ups

| Interviewer | A short answer you can say out loud |
| --- | --- |
| Why a channel per user? | Most chats are private. A user with 250 chats needs just one personal subscription. For busy large groups, I’d consider a shared group channel. |
| What if the group is too large for one transaction? | With 99 recipients and three devices each, that’s 297 inbox entries. I’d commit the message and a durable fan-out job together. Workers can then write smaller batches safely. |
| Why not route directly to the right server? | We could use consistent hashing and direct RPC. The tricky part is moving live connections safely when the server pool changes. |
| How do you handle out-of-order delivery? | For ordinary chat, I’d display messages by server receipt time and use the message ID to break ties. Strict ordering would require coordination within the chat. |
| How would you implement last seen? | I’d record disconnect times and check active connections on demand. A fresh online response takes priority over an old timestamp. A timeout leaves some uncertainty. |

## 3　Thirty-second closing answer

> I’d separate fast delivery from reliable recovery. WebSockets keep devices connected, and Pub/Sub routes notifications across servers. Before I confirm a send, I durably record the work needed to deliver it. Each device saves the message, deduplicates by ID, and acknowledges it independently. If a notification is lost, the device can catch up from its inbox.

## 4　想不起来术语时，直接说人话

| 关键词 | 最容易开口的表达 |
| --- | --- |
| Durability 持久性 | We can recover the message after a restart. |
| Idempotency 幂等 | Retrying the same request won’t create a second message. |
| Fan-out 扇出 | One send can turn into hundreds of device deliveries. |
| Connection ownership 连接归属 | Which server has Bob’s socket? |
| Contiguous sequence 连续进度 | I have everything up to 57. I’m still missing 58. |
| Backpressure 背压 | If a device can’t keep up, we limit its queue and let it catch up later. |

[回到目录](README.md) · [再练一次故障追问](06-recovery.md)
