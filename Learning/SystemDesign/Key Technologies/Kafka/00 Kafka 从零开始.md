# Kafka 从零开始：先理解为什么，再理解怎么做

## 1. 为什么需要 Kafka？

想象一家咖啡店。顾客说要拿铁，前台把小票交给咖啡师。如果前台必须等咖啡师做完才能接下一单，整个店就会很慢。于是前台把小票放在一个架子上，立刻接下一单，咖啡师按自己的速度取票。

这个架子就是 Message Queue 的直觉。Producer（生产者）负责写入事件，Consumer（消费者）负责处理事件。两者不必同时在线，也不必以相同速度工作。

Kafka 更像一排可以保留七天小票的档案架。咖啡师看完小票不扔掉，而是在自己的记账本上标记读到哪里。财务部门也可以独立查看同一批小票。

```mermaid
flowchart LR
 P[Producer 前台] --> K[Kafka 持久日志]
 K --> C[Consumer 咖啡师]
 K --> F[Finance 财务]
```

事件（Event）是已经发生的事实，例如订单创建、广告点击、文件上传完成。消息（Message / Record）是承载这个事实的数据。命令（Command）则是要求执行某件事，例如请转码视频。Kafka 两种都可以承载，但业务含义不同。

### 足球比赛的例子：为什么不能随便分队列？

假设网站需要实时显示多场比赛的进球、黄牌和换人。最初所有事件在一条队列里，一个消费者处理即可。比赛越来越多，单队列和单消费者都忙不过来。

```mermaid
flowchart LR
 P[比赛事件] --> Q[单个日志: 进球 换人 黄牌]
 Q --> C[单个消费者]
```

如果随便把同一场比赛的消息分到多个队列，后发生的换人可能先处理，先发生的进球反而迟到。正确思路是按 match_id 分区：同场比赛进入同一条日志，不同比赛可以并行。

```mermaid
flowchart LR
 P[Producer] --> R{按 match_id 路由}
 R --> A[Partition 0: 比赛 A 进球后换人]
 R --> B[Partition 1: 比赛 B 黄牌]
 A --> C[Consumer 1]
 B --> D[Consumer 2]
```

注意：Kafka 保证的是同分区追加顺序，不保证真实世界事件发生时间顺序。如果现场网络延迟导致进球事件晚到，还需要事件序号或 Event Time 逻辑。

## 2. 五个必懂名词

| 名词 | 咖啡店比喻 | 真正含义 |
|---|---|---|
| Cluster | 整个仓库系统 | 一组 Kafka 节点 |
| Broker | 一座仓库 | 保存分区副本并提供读写服务的服务器 |
| Topic | 小票类别 | 一类事件的逻辑集合 |
| Partition | 某类别的一条档案架 | 有序、追加式日志，也是并行单位 |
| Offset | 小票在架子上的编号 | 分区内记录的位置 |
| Producer | 前台 | 发送 Record 的客户端 |
| Consumer | 咖啡师 | 拉取并处理 Record 的客户端 |
| Consumer Group | 一个部门 | 多消费者协作完成一份逻辑订阅 |

Topic 不是一台机器；Broker 也不是 Topic 的子目录。一个 Topic 的不同 Partition 可以分布在不同 Broker；一台 Broker 可以同时保存多个 Topic 的分区副本。

```mermaid
flowchart LR
 subgraph T[Topic: soccer]
 P0[Partition 0]
 P1[Partition 1]
 end
 subgraph B1[Broker 1]
 L0[P0 Leader]
 F1[P1 Follower]
 end
 subgraph B2[Broker 2]
 F0[P0 Follower]
 L1[P1 Leader]
 end
 P0 --- L0
 P0 --- F0
 P1 --- L1
 P1 --- F1
```

如果增加篮球业务，就再创建 basketball Topic，不需要把篮球消息交给足球消费者。

```mermaid
flowchart LR
 S[足球 Producer] --> T1[Soccer Topic]
 B[篮球 Producer] --> T2[Basketball Topic]
 T1 --> G1[足球网站 Group]
 T2 --> G2[篮球网站 Group]
```

**心法：Topic 分业务，Partition 分流量，Broker 放数据，Group 分工作。**

## 3. Kafka 是 Queue 还是 Stream？

同一个 Kafka Topic 可以同时服务两种消费模式。并不是选 Queue 模式后消息就会物理删除。

- 一个 Consumer Group 内分工处理任务：像工作队列（Work Queue）。
- 多个 Consumer Group 各自读取同一份日志：像发布订阅（Pub/Sub）和事件流（Event Stream）。
- 消息按 Retention Policy 保留，不因某个消费者完成而立即删除。
- Consumer 可以重新定位 Offset，重放尚未过期的历史（Replay）。

例子：一笔订单创建后，库存组负责扣库存，邮件组负责通知用户，分析组负责统计销售额。每个组都需要看到订单事件。如果三种业务错误地使用同一个 Group ID，一条消息只会由其中一个组员处理，另外两项业务就可能漏做。

```mermaid
flowchart LR
 K[orders Topic] --> I[Inventory Group]
 K --> E[Email Group]
 K --> A[Analytics Group]
```

### 什么时候用 Kafka？

视频转码：异步处理，上传 API 和转码 Worker 独立扩容。
广告点击：连续事件流，可重放，可供多个下游统计。
直播评论：多个独立订阅需要读同一事件，但注意网关连接路由不能靠 Kafka 自动完成。
虚拟排队：同一活动可按 event_id 分区维持追加顺序；真正的公平入场还需要可靠的序号、串行决策和业务约束。

如果只是少量独立后台任务，且需要原生延迟重试、Visibility Timeout 和 DLQ，可以优先考虑 SQS 等任务队列。Kafka 不是所有异步问题的标准答案。

面试句型：
> I would introduce Kafka to decouple producers from consumers and retain events for replay. I would use separate consumer groups for independent downstream workflows.

## 4. 学习路线

01 学会消息如何路由、Offset 和 Consumer Group；02 学会副本、ACK 与故障恢复；03 学会幂等与 Exactly-once；04 学会数字估算、热点和扩容；05 学会重试、性能和选型；06 是速记与英文面试练习。
