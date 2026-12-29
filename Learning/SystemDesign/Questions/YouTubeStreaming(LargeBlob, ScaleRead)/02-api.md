# 02 ｜ 从 API 反推数据应该放在哪

> 快递柜有柜门，也有一张取件记录。查「包裹在哪」只要看几行字，真正取包裹才需要开柜门。**查视频详情和读取视频字节，是两种访问。**

## 第一张选择表，什么进数据库

| 做法 | 好处 | 短板 | 判断 |
|---|---|---|---|
| 数据库同时保存视频字节、标题、作者 | 一处管理 | 大对象占用带宽，备份与复制成本高，轻量查询容易受拖累 | 小文件可评估，几十 GB 原片不优先 |
| 所有信息都放对象存储 | 文件存取直观 | 状态更新、并发修改、按业务条件查询不便 | 适合不可变产物 |
| **数据库存业务事实，对象存储存文件，清单组织文件** | 分别扩容，查询视频只取一条小记录 | 要处理对象与业务状态的同步和清理 | **推荐** |

### 三个基本实体，三个具体问题

| 实体 | 例子 | 解决什么 |
|---|---|---|
| User | U42 上传，U99 播放 | 谁可以修改或观看 |
| Video | V17 对应的原片、各档媒体段、音频和字幕 | 真正要保存和分发的媒体内容 |
| VideoMetadata | V17，作者 U42，标题「猫咪跳上桌」，时长 12 秒，状态 READY | 这条视频属于谁、能不能播、从哪里开始播 |

## 第二张选择表，元数据按什么访问

| 访问方式 | 组织方式 | 好处 | 代价与建议 |
|---|---|---|---|
| `GET /videos/V17` | **按 videoId 分区的 Cassandra 等分布式数据库** | 主路径一次按键定位，便于分散大量不同视频 | 同一个爆款仍可能热，配缓存。适合以单视频查询为主的假设 |
| 小规模或事务关联多 | 关系型数据库 + 索引，增长后按业务键拆分 | 约束和事务易表达 | 需要规划索引、复制与分片。合理替代方案 |
| 查某位作者的最近视频 | 额外维护 `(uploaderId, createdAt, videoId)` 索引或列表 | 读取作者页方便 | 多写一份索引，主问题没要求时先不做 |
| 查一次上传的各分块 | 按 uploadSessionId 分组，partNumber 排序 | 断线后只查这次上传 | 会话临时数据要过期清理，别让每个观众读它 |

**为什么按 videoId？** 用户拿着 V17 点进来，数据库凭这个号码就能定位。每天 100 万个新视频，一年约 3.65 亿条视频记录，这是考虑水平扩展的理由。按用户还是视频分片，需要看手里先拿到哪个 ID。

### 把一行很大的 JSON 拆成几种用途

| 逻辑数据 | 主键示例 | 一行重要内容 |
|---|---|---|
| VideoMetadata | `videoId=V17` | uploaderId、title、description、durationMs、visibility、status、sourceKey、activeVersion、manifestKey、transcriptKey |
| UploadSession | `sessionId=U8` | videoId、ownerId、storageUploadId、objectKey、expectedSize、partSize、state、expiresAt |
| UploadPart | `(U8, 2)` | 部件大小、校验信息、ETag、确认状态 |
| ProcessingTask | `(V17, v3, 720p, S2)` | 输入位置、尝试次数、状态、输出位置 |
| PlaybackProgress，选做 | `(viewerId, videoId)` | positionMs、sessionVersion、updatedAt |

初版可以把 `chunks[]` 放进元数据里。大文件有成百上千块，频繁更新整个列表会造成冲突和额外写入。**把低频更新的视频介绍、频繁变化的上传进度、数量庞大的片段索引分开**，分别放视频表、分块记录和清单文件。上表是逻辑结构，可以由同一套存储承担多项职责。

## API 从两句需求变成可落地的接口

第一版说 `POST /upload` 收视频，`GET /videos/{id}` 返回视频，很容易起步。画完数据路径后，改成业务 API 管理会话和播放入口，文件通过专门的数据通道传输。

| 接口示意 | 谁调用谁 | 关键返回或作用 |
|---|---|---|
| `POST /uploads` | 创作者 → Video Service | 登记元数据，创建 V17 和会话 U8，给出分块计划 |
| `POST /uploads/U8/parts/sign` | 创作者 → Video Service | 为指定编号签发短期上传 URL，可批量申请 |
| `PUT <part-url>` | 创作者 → 对象存储 | 上传该块，获得 ETag 等回执 |
| `PATCH /uploads/U8/parts` | 创作者 → Video Service | 上报已完成块的编号和回执 |
| `GET /uploads/U8` | 创作者 → Video Service | 恢复上传，核对当前会话与已确认块 |
| `POST /uploads/U8/complete` | 创作者 → Video Service | 服务端检查并调用对象存储完成合并 |
| `GET /videos/V17` | 观众 → Video Service | 返回可见元数据与可播放清单入口 |
| `GET <manifest-or-segment>` | 播放器 → CDN | 读清单或少量媒体内容，可命中边缘缓存 |

也可以将会话创建与首批签名合成 `POST /presigned_url`。接口名字可以按团队习惯调整。**客户端先拿到许可，再自己把大文件传给存储。**

### 上传会话最小示例

用户身份从已验证会话取得。`POST /uploads` 的请求体只需描述要上传的文件，26 MiB 在这里用字节表示。

```json
{
  "title": "猫咪跳上桌",
  "fileName": "cat.mov",
  "sizeBytes": 27262976,
  "contentType": "video/quicktime"
}
```

```json
{
  "videoId": "V17",
  "sessionId": "U8",
  "partSizeBytes": 8388608,
  "partCount": 4,
  "status": "UPLOADING"
}
```

### 可播放时的响应

```json
{
  "videoId": "V17",
  "title": "猫咪跳上桌",
  "durationMs": 12000,
  "status": "READY",
  "activeVersion": "v3",
  "manifestUrl": "/media/V17/v3/master.m3u8"
}
```

这里用相对路径表示经过 CDN 路由的媒体入口。库里宜保存稳定的对象键或版本路径，临时授权在访问时生成。上传用的预签名 URL 过期后，不会成为观众的播放地址。

## 一条记录的生命周期

```mermaid
flowchart TD
  A["UPLOADING 接收原片"] -->|"存储确认合并成功"| B["UPLOADED 原片已齐"]
  A -->|"放弃或会话过期"| X["ABORTED 清理未完成分块"]
  B -->|"创建处理工作流"| P["PROCESSING 后台加工"]
  P -->|"必要产物都已验证"| R["READY 发布清单入口"]
  P -->|"暂时故障"| T["只重试失败任务"]
  T --> P
  P -->|"源文件损坏或重试耗尽"| F["FAILED 显示原因"]
  F -->|"修复后重新处理"| P
```

**上传进度 100% 只说明原片可能传完。** 合并确认后才是 UPLOADED。切片、转码、清单和必要的音视频检查都完成，才是 READY。未就绪时给创作者明确的加工状态，别让观众拿到还不存在的文件地址。

## 高可用和正确性同时怎么讲

标题缓存晚几秒更新，一般尚可接受。跨版本乱写、把未处理完的文件发布出去、把私有视频暴露给别人，都不能靠「最终会一致」解释。发布时可以做条件更新，只允许当前有效版本把状态从 PROCESSING 推到 READY。涉及权限变化时要单独设计鉴权与撤销路径。

> **数据建模心法**　先写调用者知道什么 ID，再写要取几行、会多频繁地改。分片键跟着主要查询走，频繁变化的数据单独放，超大对象只传位置。

---

[上一篇](01-basics.md)　·　[返回目录](README.md)　·　[下一篇](03-upload.md)
