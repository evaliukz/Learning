# 03 Second Hop：如何把事件送到正确的服务器？

## 1. 为什么有 WebSocket 还不够？

假设你打电话到一家医院，接电话的是护士 A。化验结果由护士 B 拿到。护士 B 必须先找到 A，才能通过 A 手里的电话告诉你结果。WebSocket 只是 A 手中的电话，不能自动把 B 手中的化验单送到 A。

```mermaid
flowchart LR
    U1[User A] <--> E1[Endpoint 1]
    U2[User B] <--> E1
    U3[User C] <--> E2[Endpoint 2]
    S[Update Service] --> Q{C 在哪台服务器？}
    Q --> E2
```

一个连接建立在哪台机器，就由哪台机器负责发送数据。即使所有业务服务都知道 User C 的 ID，也不代表它们知道连接的归属。核心问题是 Routing（路由）与 Trigger（触发）。

三种基本思路：

| 方案 | 谁触发读取/转发 | 如何找到目标 |
|---|---|---|
| Pull via Polling | 客户端定期请求 | 查询共享数据库 |
| Push via Consistent Hashing | 更新生产者主动通知 | 根据 user_id 或 document_id 计算归属节点 |
| Push via Pub/Sub | 发布者发消息到 topic | Broker 通知所有订阅该 topic 的服务器 |

## 2. Pull：把更新先写进数据库，让客户端来查

如果你可以接受 2–5 秒的延迟，最简单的做法是让更新来源把消息写入数据库，客户端定期请求，任何 API Server 都可以读取。

```mermaid
flowchart LR
    S[Update Source] -->|写入事件| D[(DB)]
    C[Client] -->|GET after cursor| E[任意 API Server]
    E -->|查询新增事件| D
    D --> E
    E -->|返回更新| C
```

这像学校把通知贴在公告栏，学生自己来看。老师无需知道学生在哪里，也不必给每个学生打电话。DB 是解耦更新生产者与消费者的共享地点。

### 2.1 数据如何存，查询才不会越来越慢？

例如聊天室消息：

```sql
CREATE TABLE messages (
    room_id BIGINT NOT NULL,
    seq BIGINT NOT NULL,
    sender_id BIGINT NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (room_id, seq)
);
```

在一个 room 内由权威写入路径分配严格递增的 seq，并保证已发布 cursor 对应的消息是可查询的。查询 Bob 上次收到的序列号 104 之后的消息：

```sql
SELECT seq, sender_id, content, created_at
FROM messages
WHERE room_id = 42 AND seq > 104
ORDER BY seq ASC
LIMIT 100;
```

复合索引 `(room_id, seq)` 让 DB 直接找到目标房间内的范围。不必扫描所有房间，也不用每次把全部聊天历史传回来。若用 timestamp，两个消息可能时间相同，应至少使用稳定的复合 cursor `(timestamp, message_id)`；还要考虑迟到写入，避免已推进 cursor 后漏掉新提交的旧时间戳记录。

### 2.2 为什么有时不能用 Pull？

100 万用户每 10 秒查询一次，就是 100K read requests/s。如果每次 API 请求都访问数据库，DB 同样承受约 100K queries/s（没有缓存或合并时）。大量查询可能只是为了确认什么也没发生。

工程拓展：可结合缓存、只查询最新版本号、条件请求、自适应轮询等优化。但这些不是毫秒级推送的替代。DB 查询还应限制分页大小，区分在线轮询与断线历史补偿。

**心法：能让接收方主动取，就不必记住接收方的位置。代价是等待与空查询。**

## 3. Push：用普通 Hash 找到连接归属

### 3.1 为什么不是随便把更新发给一台服务器？

A、B、C 三个连接服务器，每个只有自己建立的 socket。消息发给没有目标 socket 的服务器，无法发送。我们可以建立一个稳定的规则：同一个用户的所有连接应该去同一逻辑 owner。

```text
owner = hash(user_id) % N
```

假设 N=3，hash(Alice)=17，那么 17%3=2，所以 Alice 去编号 2 的服务器。如果她的手机、电脑都遵守这一规则，更新生产者不需要逐个找 socket，只要算出 owner。

### 3.2 ZooKeeper / etcd 到底负责什么？

它们可以作为协调服务（Coordination Service），维护健康的节点列表、编号、地址、拓扑版本等元数据。不是每条消息都需要问一次 ZooKeeper；连接服务和更新服务可以缓存成员表并监听变化。

```mermaid
flowchart TD
    Z[Coordination Service：成员列表 v7] --> E1[Endpoint 1]
    Z --> E2[Endpoint 2]
    Z --> P[Update Service]
    C[Client] --> L[入口或随机 Endpoint]
    L --> H[计算 user_id 对应 owner]
    H --> E2
```

客户端首次连接有两种典型办法：

1. 客户端预先知道路由和节点地址，直接连接目标服务器。这样减少转发，但暴露拓扑、客户端更新复杂。
2. 客户端先连接公共入口，入口计算 owner，返回正确 endpoint 或通过内部代理将连接转到 owner。浏览器 WebSocket 重定向行为存在实现限制，可先用 HTTP discovery API 获得目标连接 URL；不要假设任意升级请求都会自动重定向。

```mermaid
sequenceDiagram
    participant C as Client A
    participant E1 as Entry Server
    participant E2 as Owner Server 2
    participant Z as Coordination metadata
    C->>E1: 请求建立 A 的连接
    E1->>Z: 读取或使用已缓存的成员表
    Z-->>E1: A 映射到 Server 2
    E1-->>C: 目标 endpoint
    C->>E2: connect + authenticate
    E2->>E2: register A -> socket 432
```

更新发送路径：

```mermaid
sequenceDiagram
    participant U as Update Service
    participant E as Owner Server 2
    participant C as User A
    U->>U: hash(A) -> Server 2
    U->>E: deliver event to A
    E->>E: lookup A -> socket 432
    E-->>C: write event to socket
```

本地映射一般是 `user_id -> set of sockets`，而不是永远一用户一连接。一个账号可能手机和电脑同时在线。若用户没有活跃连接，实时推送可以跳过，但可靠消息仍由 DB/日志保存。

### 3.3 `% N` 最大的问题：增加一台服务器，很多用户都得重新连接

假设现在有四台节点，hash=17 的 Alice 属于 1（17%4）；增加第五台后属于 2（17%5）。hash=26 的 Bob 原来属于 2，现在属于 1。改变 N 会改变绝大部分映射。

在理想均匀哈希、编号保留、从 N 增到 N+1 时，普通取模预计约 N/(N+1) 的 key 变化。4→5 约 80%。如果有 100 万连接，约 80 万需要迁移归属。即使消息数据本身没搬家，连接重建、重新订阅、房间加载与历史回放也可能拖垮系统。

**心法：扩容不只看新增容量，还要看迁移旧状态的代价。**

## 4. Consistent Hashing（一致性哈希）：扩容时尽量少搬家

把哈希空间想成一条环形公路。每台连接服务器是一个快递站，每个用户也被映射到公路上的某个位置。用户归属于从自己位置顺时针遇到的第一台服务器。

![一致性哈希环](images/hash-ring.png)

用简化的 0–99 空间计算（实际哈希空间通常更大）：

```text
A = 10, B = 40, C = 80
User 5  -> A
User 20 -> B
User 70 -> C
User 95 -> A（绕过 99 回到 0）
```

新节点 D 加入位置 60。原来 (40,80] 都属于 C，现在 (40,60] 属于 D，(60,80] 仍属于 C。只有 40 到 60 这一段的用户需要改变归属。

```mermaid
flowchart TD
    A[旧 ring：A10 B40 C80] --> B[加入 D60]
    B --> C[原 C 的区间 41 到 60 迁给 D]
    B --> D[其他区间保持原归属]
```

![移除节点时的哈希环变化](images/hash-ring-removal.png)

删除节点时，原节点负责的区间交给顺时针的下一个节点。图中的 Server 8 被移除，受影响的是它负责的区间，其余映射不需要全部重算。真正的连接仍需重建，不能凭哈希函数自动搬迁 TCP socket。

在节点分布理想均匀的情况下，N→N+1 预计约 1/(N+1) 的 key 改变归属。4→5 约 20%，比普通取模的 80% 小得多。实际移动比例取决于环上的区间分布、虚拟节点和连接负载。

### 4.1 Virtual Nodes（虚拟节点）——工程拓展

每台物理服务器在 ring 上拥有多个虚拟位置，使其负责的区间更均匀，也可以给大容量节点更多位置。通过排序后的 hash positions 加二分查找，定位第一个大于等于 key hash 的节点，复杂度约 O(log V)，V 是虚拟节点数。

```python
from bisect import bisect_left

# 教学示例：positions 已排序，owners 与 positions 一一对应
# 生产实现需要稳定 hash、碰撞处理、成员版本和线程安全更新

def locate(key_hash, positions, owners):
    if not positions:
        raise RuntimeError('no available endpoints')
    i = bisect_left(positions, key_hash) % len(positions)
    return owners[i]
```

虚拟节点只改善 key/连接数量分布，不保证流量均匀。一个极热门 document_id 还是会集中到一个 owner。不要把普通哈希环与 Redis Cluster 的固定 Hash Slots 混为一谈：二者都能稳定映射、减少搬迁，但具体路由机制不同。

### 4.2 为什么协作文档特别适合这种方式？

假设一个 Google Docs 类系统，每个文档的 owner 要加载文档、尚未提交的操作、协作人员、光标、OT/CRDT 状态。若每次请求换一个节点，就需要重复加载甚至分布式协调这些状态。选择 `document_id` 作为路由 key，可以将同一文档的协作状态集中在一个 owner 上，扩容时只移动受影响的文档会话。

注意：同一用户可能打开多个文档，这时归属 key 是文档而不是用户。若客户端用一条统一 WebSocket 订阅多个 owner，需要额外的 gateway 到 document owner 路由。不能同时假设一个用户只连唯一 owner 且每个文档都由该 owner 持有。

**选择路由 key 的心法：谁共享昂贵的业务状态，谁就应该尽量靠在一起。**

### 4.3 Rebalancing：如何一边营业一边搬家？

如果拓扑从 v1 变成 v2，但有些 Alice 连接还在旧 owner A，新更新已经按 v2 发往 B，就会漏推。这是分布式系统典型的 stale routing（陈旧路由）问题。

```mermaid
flowchart TD
    A[准备 v2，保存旧新映射] --> B[新连接按迁移策略接入]
    B --> C[受影响客户端逐步重连]
    C --> D[迁移期间向旧新 owner 都发送事件]
    D --> E[客户端用 event_id 去重与补历史]
    E --> F[确认迁移完成，发布最终映射]
    F --> G[下线旧节点]
```

工程拓展：这个流程需要成员 epoch/version、readiness 状态、超时处理和监控。Dual routing（双路由）可能造成重复投递，故客户端必须能去重。对协作文档的权威写入，不能简单让两个 owner 同时修改同一文档；应该使用单写者、版本/CAS、lease/fencing 或其他明确的 ownership 协议。这里双送的是通知，不是允许两个节点任意重复提交业务写入。

如果旧节点直接崩溃，无法优雅迁移，客户端需要重新计算路由，连接新节点并从持久状态恢复。协调服务不可用时可以暂用最后已知配置，但要定义过期和失效策略，不能无限相信旧成员表。

**心法：路由变化时允许一段过渡期；通知可以重复，权威写入不能分裂。**

## 5. Pub/Sub：让广播站负责找到订阅者

想象医院每个护士都能接电话。护士 A 接到你后，在广播站登记“我负责病人 123”。检验科拿到病人 123 的结果时，不需要知道具体是哪位护士，只要发到 `patient:123` 频道。广播站通知订阅此频道的护士。护士再用手上的电话送给你。

Publisher（发布者）只知道 topic；Subscriber（订阅者）只关心自己订阅的消息；Broker（消息代理）负责分发。

### 5.1 建立连接和订阅

```mermaid
flowchart LR
    A[User A 手机] --> E1[Endpoint 1]
    B[User B] --> E1
    C[User A 电脑] --> E2[Endpoint 2]
    E1 -->|SUBSCRIBE user:A 和 user:B| R[Pub/Sub Broker]
    E2 -->|SUBSCRIBE user:A| R
```

任何 Endpoint 都能接入用户。收到新连接后，认证身份，检查授权，维护本地映射并订阅对应 topic。如果一个节点有 10 条属于 Alice 的 socket，只需要对 `user:A` 建立一份 broker subscription，然后在本机 fan-out 到 10 条连接。最后一条本地连接断开时再取消订阅。需要正确处理订阅/取消订阅竞争。

```text
Endpoint 1 local map
user:A -> socket 12, socket 29
user:B -> socket 77
```

### 5.2 发送更新

```mermaid
flowchart LR
    P[Update Service] -->|PUBLISH user:A event 101| R[Pub/Sub]
    R --> E1[Endpoint 1]
    R --> E2[Endpoint 2]
    E1 --> A[User A 手机]
    E2 --> B[User A 电脑]
```

Update Service 不必知道用户在哪，也不必知道用户有几台设备。不同 Endpoint 接到消息后找到本地 socket 并发送。Endpoint Server 仍然有连接状态，但业务路由与大型状态不必固定在某个节点上。


### 5.3 Pub/Sub 如何在十亿用户中找到目标用户？

Pub/Sub 本质上可以理解为一个巨大的订阅通讯录（Subscription Registry）。

即使有十亿用户，也不需要遍历所有用户。核心思想是**提前登记，按需查表，精准转发**。

假设 David 给 Eva 发一条消息。

#### 5.3.1. Subscribe：用户上线时提前登记

Eva 的手机通过 WebSocket 连接到 Gateway 2。

Gateway 2 做两件事：

1. 在本地内存记录 Eva 的 WebSocket Connection。
2. 向 Pub/Sub 订阅 `user:eva` 这个 Channel。

**Pub/Sub 内部的 Subscription Map：**

| Channel | Subscribers |
|---|---|
| user:david | Gateway 1 |
| user:eva | Gateway 2 |
| user:alice | Gateway 3 |
| user:bob | Gateway 1 |

**Gateway 2 本地的 Connection Map：**

| User ID | WebSocket Connection |
|---|---|
| eva | socket_123 |
| jack | socket_456 |
| mary | socket_789 |

#### 5.3.2. Publish：有消息时查表转发

David 给 Eva 发送消息，Backend 执行：

```python
publish("user:eva", "Hello Eva!")
```

```mermaid
flowchart TD
    A[David] --> B[Chat Backend]
    B -->|Publish user:eva| C[Pub/Sub]
    C -->|Subscription Map Lookup| D[Gateway 2]
    D -->|Connection Map Lookup| E[socket_123]
    E -->|WebSocket| F[Eva 手机]
```

Pub/Sub 只需要通知订阅了这个 Channel 的 Gateway 2。

本质上可以理解为两次 HashMap Lookup：

```python
gateway = subscription_map["user:eva"]
socket = gateway.connection_map["eva"]
socket.send("Hello Eva!")
```

#### 5.3.3. Sharding：如何支持十亿用户？

Pub/Sub 自己也可以进行分片（Sharding），让每个 Broker 只管理一部分 Channel。

```mermaid
flowchart TD
    A[Backend] --> B[Hash Channel ID]
    B --> C[Broker 1]
    B --> D[Broker 2]
    B --> E[Broker 3]
    D -->|user:eva| F[Gateway 2]
    F -->|WebSocket| G[Eva]
```

例如，假设有 100 个 Broker，简化的路由逻辑：

```python
shard = hash("user:eva") % 100
```

Publish 和 Subscribe 使用相同的路由规则，就能找到对应的 Broker。

实际系统可以使用 Consistent Hashing 或 Hash Slots，减少扩容时的数据迁移和重新订阅。

#### 5.3.4. Multi-device：用户同时登录多个设备

如果 Eva 同时登录手机和电脑：

| Channel | Subscribers |
|---|---|
| user:eva | Gateway 2, Gateway 5 |

```mermaid
flowchart TD
    A[Backend] -->|Publish user:eva| B[Pub/Sub]
    B --> C[Gateway 2]
    B --> D[Gateway 5]
    C -->|WebSocket| E[Eva 手机]
    D -->|WebSocket| F[Eva 电脑]
```

Pub/Sub 会通知所有订阅该 Channel 的 Gateway，各自推送到对应设备。

这就是 Fan-out（一对多分发）。

#### 5.3.5. Offline：用户离线怎么办？

普通 Redis Pub/Sub 不提供持久化（Persistence），用户离线期间可能错过消息。

解决方案：

- Online：通过 Pub/Sub 实时推送。
- Offline：通过 DB 持久化消息。
- Reconnect：通过 Last Message ID / Cursor 补读遗漏消息。
- Reliability：通过 Transactional Outbox 保证消息保存后有可靠的发布记录。

#### 5.3.6. 最终架构（End-to-End Flow）

```mermaid
flowchart TD
    A[Sender] --> B[Chat Backend]
    B -->|Transaction| C[(DB + Outbox)]
    C --> D[Relay]
    D -->|Publish| E[Pub/Sub Broker]
    E -->|Subscribe| F[Gateway A]
    E -->|Subscribe| G[Gateway B]
    F -->|WebSocket| H[Receiver 手机]
    G -->|WebSocket| I[Receiver 电脑]
    H -.->|Reconnect with Cursor| B
    B -.->|Fetch History| C
```

#### 5.3.7. 面试速记心法

| Component | Mapping | 大白话 |
|---|---|---|
| Sharding | Channel → Broker | 找到哪个分片 |
| Pub/Sub | Channel → Gateways | 找到哪些服务器 |
| Gateway | User ID → Sockets | 找到哪些连接 |
| WebSocket | Socket → Client | 发送给客户端 |
| Database | Cursor → History | 补回遗漏消息 |

**上线时登记，下线时取消订阅，发消息时查表，断线后补读。**

- DB 负责留底。
- Outbox 负责防漏发。
- Relay 负责转发。
- Pub/Sub 负责找服务器。
- Gateway 负责找连接。
- WebSocket 负责实时传输。

> Pub/Sub 不需要知道用户在哪里，它只需要知道哪些服务器订阅了这个用户。

### 5.3 Topic 如何选？

| 场景 | Topic 例子 | 取舍 |
|---|---|---|
| 私信通知 | `user:123` | 精准给该用户的多个设备 |
| 群聊 | `room:42` | 一次发布，订阅该房间的 endpoint 分发 |
| 文档协作 | `doc:789` | 订阅文档的客户端收到操作 |
| 股票行情 | `symbol:XYZ` | 同一价格变化通知订阅者 |

群聊可以每条消息给所有用户各发一个 topic，也可以发一次 room topic，由各 endpoint 送给本地成员。后者更适合大房间，但加入/离开、权限和断线补偿必须另外处理。Topic 命名要包括 tenant 或资源范围，防止串租户。不允许客户端任意订阅别人的 user topic。

### 5.4 Pub/Sub 为什么容易扩容？

Endpoint 可以采用 Least Connections 负载均衡，新连接分到任意健康节点。加节点不会因为 hash ring 变化而强制大量旧连接迁移。节点故障后客户端可连接别的 endpoint、重新订阅并补消息。更新服务不需要跟踪每一个客户端的实时地址。

代价是额外一跳、Broker 成为吞吐和可用性的关键依赖，以及 broker 与 endpoint 可能形成 many-to-many connections。假设 100 个 endpoint，每个连 10 个 broker，最多约 1000 条连接（每一对只用一条的简化估算）。通过 topic 分区、复用连接、区域 broker、分层分发来限制开销。

### 5.5 Redis Pub/Sub、Redis Streams、Kafka 是同一个东西吗？

工程拓展：Pub/Sub 是一种消息分发模式，不是一种固定持久性保证。最重要的区别是：接收方不在线时，是否能补回消息？

| 技术 | 核心模型 | 消费者不在线 | 适合 |
|---|---|---|---|
| Redis Pub/Sub | 即时发布与广播 | 通常错过即丢，不提供 replay | 在线通知、typing、状态变化提示 |
| Redis Streams | 有 ID 的日志，按保留策略存储 | 可按 ID 或消费进度回读 | 短期恢复、任务/事件流 |
| Kafka | 按 partition 的持久日志 | 保留期内可从 offset replay | 大规模事件处理、可靠消息流 |

Redis Pub/Sub 的低延迟不等于 durable。对于聊天，可以先把消息持久化到 DB，然后用 Redis Pub/Sub 推送一个带 message_id 的通知；若在线推送丢了，重连从 DB 取回。需要解决 DB commit 后 publish 失败的问题（见第 04 章 Outbox）。

Kafka consumer group 的成员会分担 partition，而不是每个成员都收到所有消息。若所有 endpoint 共享一个 consumer group，同一条消息可能被没有目标连接的实例消费，不能直接当作广播使用。可以有专门的 dispatcher 消费 Kafka，再根据订阅关系或 Redis Pub/Sub 转发。Redis Cluster 中普通 Pub/Sub 和 sharded Pub/Sub 的传播方式也不同，部署时要选正确模式，而非认为所有频道自然按槽分片。

```mermaid
flowchart LR
    W[Message write] --> D[(Durable DB / Outbox)]
    D --> K[Kafka 或 Outbox Relay]
    K --> R[Redis Pub/Sub]
    R --> E[Endpoint Servers]
    E --> C[Online Clients]
    C -->|reconnect after cursor| D
```

**心法：消息可靠保存和在线及时通知是两件事。日志负责留底，Pub/Sub 负责喊一声。**

## 6. Pub/Sub 是一个 Scalable Solution 吗？

Pub/Sub 是一种可以水平扩展（Horizontally Scalable）的架构模式，但单机 Pub/Sub Broker 本身有性能上限。

随着系统规模扩大，我们可以逐步演进架构。

### 6.1. Single Server + 1v1：Local HashMap

David 和 Eva 连接在同一台服务器上，不需要 Pub/Sub。

```mermaid
flowchart LR
    A[David] -->|WebSocket| B[Server]
    B -->|WebSocket| C[Eva]
```

直接查询服务器本地的 Connection Map 即可。

```python
connections["eva"].send(message)
```

- 优点：简单、低延迟、没有额外网络调用。
- 缺点：受限于单机容量。

### 6.2. Multiple Servers + 1v1：Pub/Sub

David 和 Eva 连接在不同的服务器上。

Server A 不知道 Eva 连接在哪台服务器，因此引入 Pub/Sub。

```mermaid
flowchart LR
    A[David] -->|WebSocket| B[Server A]
    B -->|Publish: user_eva| C[Pub/Sub Broker]
    C -->|Notify| D[Server B]
    D -->|WebSocket| E[Eva]
```

- Server B 提前 Subscribe Eva 的 Channel。
- Server A 向 Eva 的 Channel Publish 消息。
- Broker 查找订阅关系，转发给 Server B。
- Server B 查找本地 Connection Map，发送给 Eva。

**Pub/Sub 解决 Cross-server Routing（跨服务器路由）问题。**

但是随着用户数量增加，单个 Broker 会成为 Bottleneck。

### 6.3. Billion Users：Pub/Sub + Sharding

按照 Channel ID 进行分片，让不同的 Broker 管理不同的 Channel。

```mermaid
flowchart TD
    A[Backend] --> B[Hash Channel ID]

    B --> C[Broker 1]
    B --> D[Broker 2]
    B --> E[Broker 3]

    C --> F[Gateway A]
    C --> G[Gateway B]
    D --> G
    D --> H[Gateway C]
    E --> H

    F --> I[Clients]
    G --> J[Clients]
    H --> K[Clients]
```

简化的路由逻辑：

```python
broker_id = hash(channel_id) % number_of_brokers
```

实际系统可以使用 Consistent Hashing 或 Hash Slots，减少扩容时的迁移成本。

- 不同 Channel 分布在不同 Broker。
- Publish 和 Subscribe 使用相同的路由规则。
- 一个 Gateway 可以订阅多个 Broker。
- 一个 Broker 可以服务多个 Gateway。

**Sharding 解决单个 Broker 的容量和吞吐量瓶颈。**

### 6.4. Hot Channel：Hierarchical Fan-out

假设一个直播间有 1,000 万在线用户。

即使我们有 100 个 Broker，如果按照 Channel ID 分片，这个直播间仍然可能集中在一个 Broker 上。

这就是 Hot Key / Hot Channel 问题。

解决方案是分层分发（Hierarchical Fan-out）。

```mermaid
flowchart TD
    A[Publisher] --> B[Root Broker]

    B --> C[Regional Broker 1]
    B --> D[Regional Broker 2]
    B --> E[Regional Broker 3]

    C --> F[Gateway Group A]
    D --> G[Gateway Group B]
    E --> H[Gateway Group C]

    F --> I[Millions of Clients]
    G --> J[Millions of Clients]
    H --> K[Millions of Clients]
```

大白话理解：

校长要通知全校一万名学生，不需要自己打一万个电话。

- 校长通知年级主任。
- 年级主任通知班主任。
- 班主任通知自己班里的学生。

每一层只负责有限数量的下游节点，分散消息复制和网络传输压力。

### 6.5. 不同场景的 Scalability

| 场景 | 主要挑战 | Solution |
|---|---|---|
| 单机 1v1 | 找到连接 | Local HashMap |
| 多机 1v1 | 跨服务器路由 | Pub/Sub |
| 十亿用户私聊 | Broker 容量 | Sharding |
| 普通群聊 | 一对多分发 | Pub/Sub Fan-out |
| 千万人直播间 | Hot Channel | Hierarchical Fan-out |
| Broker 宕机 | Availability | Replication + Failover |
| 用户离线 | Message Loss | Persistent Storage + Cursor |

**一个重要的直觉：**

一亿个不同的 Channel，可能比一个拥有一亿订阅者的 Channel 更容易扩展。

- Many Channels：可以通过 Sharding 分散负载。
- Hot Channel：需要通过 Hierarchical Fan-out 分散分发压力。

### 6.6. 面试速记心法

| Problem | Solution | 大白话 |
|---|---|---|
| Connection Lookup | HashMap | 找连接 |
| Cross-server Routing | Pub/Sub | 找服务器 |
| Broker Overload | Sharding | 分摊工作 |
| Hot Channel | Hierarchical Fan-out | 分层通知 |
| High Availability | Replication | 准备替补 |
| Message Durability | Persistent Storage | 消息留底 |

### 7. General Applicable Decision Tree

```mermaid
flowchart TD
    A[Real-Time Messaging] --> B{Single Server?}

    B -->|Yes| C[Local HashMap]
    B -->|No| D[Pub/Sub]

    D --> E{Broker Overloaded?}

    E -->|No| F[Standard Pub/Sub]
    E -->|Yes| G{Traffic Distribution?}

    G -->|Many Channels| H[Sharding]
    G -->|Hot Channel| I[Hierarchical Fan-out]
    G -->|Both| J[Sharding + Hierarchical Fan-out]
```

### 8. Interview Answer

> Pub/Sub is a scalable messaging pattern, but a single broker has limited capacity.
> We can horizontally scale brokers by partitioning channels using consistent hashing.
> However, sharding alone cannot solve the hot channel problem.
> For high fan-out scenarios, we can introduce hierarchical fan-out to distribute message delivery across multiple layers.
> Replication and persistent storage can further improve availability and durability.

**永久记忆口诀：**

- 单机找连接，用 HashMap。
- 跨机找用户，用 Pub/Sub。
- 用户太多，用 Sharding。
- 频道太热，用 Hierarchical Fan-out。
- 害怕宕机，用 Replication。
- 害怕丢消息，用 Persistent Storage。

## 7. Consistent Hashing vs Pub/Sub 如何取舍

| 比较 | Consistent Hashing | Pub/Sub |
|---|---|---|
| Client 可以连任意服务器吗 | 通常需到逻辑 owner | 可以任意接入 |
| 更新方如何路由 | 算 owner，依赖拓扑 | 发布 topic |
| 扩容 | 受影响连接需要调整 | 新连接可进新节点 |
| 大量昂贵业务状态 | 容易集中在 owner | 需要其他业务状态服务 |
| 风险 | 路由版本、热点 owner、迁移 | Broker 瓶颈、订阅丢失、额外一跳 |
| 常用场景 | 协作文档 owner、游戏房间 | 聊天通知、直播评论、仪表盘 |

最常见的方案并非二选一：文档的权威处理可采用 document owner，客户端接入使用任意 WebSocket Gateway，文档更新通过 Pub/Sub 送给所有有该文档订阅的网关。这样昂贵状态集中，而连接分布灵活。

面试英文：

> For simple real-time notifications, I would let clients connect to any gateway and subscribe the gateway to the appropriate user or room topics. For workloads with expensive per-document state, I would consider consistent hashing to assign a document owner, and explicitly handle membership changes and reconnection. In either case, durable messages are stored separately so a lost live notification can be recovered.
