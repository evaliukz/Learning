# 06　英文模拟面试 · Design a Distributed Cache

[目录](README.md) · [上一篇　完整架构](05-design.md) · [下一篇　面试前速记](07-review.md)

**练法**　先用两三分钟把主对话读一遍。第二次只看面试官的话，每次回答两三句。数字记不住时，先说要算什么。

## 第一轮　把题目问清楚

**Interviewer**　Design a distributed cache like Redis.

**You**　Should I cover the local data structures as well as the distributed design?

**Interviewer**　Briefly cover the local cache, then focus on scaling it.

**You**　Can we limit the API to GET, SET, and DELETE, with an optional TTL per key? Should we use LRU when memory fills up?

**Interviewer**　Yes.

**You**　Can the application rebuild lost data? Are brief stale reads acceptable?

**Interviewer**　Yes. We care more about availability and low latency.

**You**　How much data should fit in memory? What's the peak request rate, and what latency should we target?

**Interviewer**　About a terabyte, a hundred thousand requests per second at peak, and under ten milliseconds for reads and writes.

**You**　I'll treat that as client-side p99 within one region. I'll start with one node, then size the cluster and walk through a failure.

## 第二轮　边画边说

**You**　On each node, a hash table maps keys to linked-list nodes. On a hit, I check expiration and move the entry to the front. When we run out of space, I evict from the back. A background task also cleans up expired entries.

**Interviewer**　How many nodes would you need?

**You**　Suppose each primary handles twenty thousand requests per second and holds twenty-four gibibytes of data. We'd need five for throughput, but at least forty-three for memory. I'd start with fifty primaries for headroom.

**Interviewer**　How does a client find the right node?

**You**　The client keeps a local routing map and uses consistent hashing. When a node joins, only part of the key space moves. I'd reuse connections to avoid repeated handshakes.

**Interviewer**　What happens if a primary fails?

**You**　I'd keep two asynchronous replicas per primary, so that's a hundred and fifty instances in total. We'd fence off the old primary, promote a healthy replica, and refresh client routing. We could lose a recent write, which is acceptable for rebuildable data.

## 第三轮　接住热点追问

**Interviewer**　What if one key gets most of the traffic?

**You**　Is it getting a lot of reads, a lot of writes, or both?

**Interviewer**　Lots of reads. Think of a popular product.

**You**　I'd spread reads across healthy replicas. If only a few keys are hot, I'd copy just those keys and invalidate all copies when the value changes.

**Interviewer**　What if it's a view counter instead?

**You**　Can the displayed count lag a little? If so, I'd batch increments. If one node is still overloaded, I'd split the counter into buckets and sum them on reads.

**You**　To validate the design, I'd measure client-side p99, replication lag, and the load on the busiest shard during a failover.

## 三句帮你主动推进

| 场景 | 可以直接说 |
|---|---|
| 对方不给数字 | Let me make a working assumption, and we can adjust it as we go. |
| 算到一半卡住 | Let me check the units. I'm dividing total data by usable memory per node. |
| 讲完一层，不知道怎么转场 | That covers one node. Now let's look at what breaks when we add more machines. |

## 白板练习　先画主路径，再补失败路径

先遮住图，画一个 Client、两组分片，每组标上一主两副。然后在一组旁边写下 Hash Table、TTL 和 LRU。最后在客户端旁边补上本地路由和连接池。用手指沿图讲一次 GET，选一个主节点打叉，再讲一次接管。

```mermaid
flowchart TD
    A["Client · routing and connection pool"] --> Q{"Which shard owns the key?"}
    Q --> P1["Primary 1"]
    Q --> P2["Primary 2"]
    P1 -.->|async| R1["Replicas 1A and 1B"]
    P2 -.->|async| R2["Replicas 2A and 2B"]
    R1 -.->|on failure| F["Promote one replica"]
    F -.->|refresh routing| A
    style F fill:#fef3c7,stroke:#d97706,color:#78350f
```

<details>
<summary>可选练习 · 只看模糊轮廓，自己给架构框命名</summary>

这张练习底图本身就很模糊，无需辨认文字。把它当作没有标签的白板，试着讲出客户端、路由、数据节点分别承担什么工作。核对答案时用上面的清晰图即可。

![白板练习背景，模糊的系统组件轮廓](assets/whiteboard.png)

</details>
