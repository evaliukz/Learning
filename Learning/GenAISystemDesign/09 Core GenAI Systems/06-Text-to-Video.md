# 06 ｜ 文生视频 Text-to-Video · 设计一个五秒短片生成服务

[总览与复习](00-Problem-Solving.md) · [对照阅读 · 文生图](02-Text-to-Image.md)

> **画一张猫下棋的图，重点是猫和棋盘。拍五秒猫下棋，重点还包括猫有没有换样、棋子有没有瞬移、动作是否真的发生。** 这三件事让时间维度成为系统设计的核心。

![两只猫在楼顶的棋盘前对坐，展示短片中的一个时刻](images/video-example.png)

用户输入“两只猫在楼顶下棋，橘猫推一颗白棋，镜头缓慢拉近”。单看这一帧能确认两只猫和部分场景，不能证明白棋移动或镜头推进。验收要把整个时间段看完。

## 1 ｜ 先限定产品，再选生成方式

第一版做单镜头、5 秒、无声短片，支持纯文字或结构化参数。明确宽高比、帧率 FPS、风格、输出格式、排队上限和失败后的费用。这里用 30 fps 计算交付帧数，具体模型可用不同的原生生成规格，再经后处理转换。

| 候选方案 | 实现直觉 | 优点 | 局限与建议 |
|---|---|---|---|
| 每帧独立文生图 | 同一要求交给 150 位画师 | 最容易拼出样片 | 帧间闪烁、主体漂移。仅作对照 |
| 条件 Video GAN | 生成片段，让鉴别器判断真假 | 固定场景推理可很快 | 训练难，复杂动作和多样性难兼顾 |
| 自回归视频 Transformer，如 VideoGPT 思路 | 把短片编码成一串视觉 token，逐个续写 | 可明确依赖过去内容 | 长序列串行生成慢，前面错了会传下去 |
| 时空潜变量 + 扩散 Transformer | 压缩后联合修改一段视频 | 同时考虑画面与运动，条件灵活 | 算力和显存高。本题优先选 |
| 关键帧 + 运动补间 | 先确定几个关键姿势，再补中间动作 | 易于编辑镜头、复用资产 | 首尾跨度大时可能变形，多镜头制作可加 |

**把模型拆成三个问题。** Transformer 是处理信息的网络结构，Diffusion 是学习和生成的一种方法，VAE 是压缩和还原视频的组件。三者可以一起用。Mochi 1 式系统就适合拿来理解这种组合。还会遇到 Open-Sora、Imagen Video、Lumiere、Sora 等项目名。面试中先问能否自托管、支持什么时长与分辨率、有没有条件控制接口，再按同一任务比较。

## 2 ｜ 推荐架构 · 先接任务，再生成，最后交片

```mermaid
flowchart TD
    A["文字或结构化请求"] --> B{"权限、规格和预算通过？"}
    B -->|否| C["拒绝或给出可选规格"]
    B -->|是| D["按幂等键创建任务和待发事件"]
    D --> E["立即返回任务编号"]
    D --> F["投递到相应 GPU 队列"]
    F --> G["规划镜头、准备条件并生成"]
    G --> H["保存中间产物与版本"]
    H --> I["合成、编码与质检"]
    I --> J{"可以发布？"}
    J -->|是| K["保存成片并更新状态"]
    J -->|否| L["按失败阶段处理"]
    E --> M["查询进度或订阅通知"]
    K --> M
    L --> M
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class B,J check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class C,M outcome
```

用户可以关掉页面，任务仍能继续。提交接口 `POST /videos`，同一用户的相同 `Idempotency-Key` 和相同请求返回原任务号，若同键内容不同则提示冲突。`GET /videos/{id}` 先确认归属，再返回状态与结果地址。需要取消时记录取消意图，工作进程在阶段边界或采样循环里响应。

```json
{
  "prompt": "Two cats play chess on a rooftop. The orange cat nudges a white piece.",
  "duration_seconds": 5,
  "fps": 30,
  "aspect_ratio": "16:9",
  "camera": "slow push-in",
  "format": "mp4",
  "seed": 42
}
```

### 一句话如何变成有动作的镜头

| 时间 | 画面和动作 | 需要保持的条件 |
|---|---|---|
| 0–1 秒 | 交代楼顶、两只猫和棋盘 | 左边橘猫，右边黑猫，光从右后方来 |
| 1–3 秒 | 橘猫抬爪，把白棋往前推 | 爪先接近再接触，棋子随后移动 |
| 3–5 秒 | 爪收回，镜头靠近 | 棋子留在新位置，两只猫的花纹不变 |

```mermaid
flowchart TD
    A["提示与输出参数"] --> B["识别语言并规范格式"]
    B --> C["提取角色、动作、场景"]
    B --> D["提取风格、光线、镜头"]
    C --> E["组合时序条件与文字向量"]
    D --> E
    F["允许使用的参考资产和偏好"] --> E
    E --> G["规划关键状态和运动轨迹"]
    G --> H["选取角色参考或生成关键帧"]
    H --> I["联合生成连续画面"]
    I --> J{"主体和动作连续？"}
    J -->|是| K["送去合成"]
    J -->|可修复且未超预算| G
    J -->|超预算| L["停止并报告失败原因"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class J check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K,L outcome
```

**内容规划 Content Planning** 把角色、位置和先后顺序写清。**素材 Asset** 是可复用的角色参考、背景和关键帧。**运动合成 Motion Synthesis** 让各时刻互相参考，约束物体持续存在与移动速度。这些是系统可以增加的控制步骤。单镜头模型可直接吃文字联合生成，未必有三个独立服务。做多镜头时，资产库按用户、版本和使用权隔离，重复引用同一角色能减轻风格漂移。

## 3 ｜ 模型里面 · Mochi 1 式时空生成

把视频想象成一本翻页画。每页有高和宽，整本多了“第几页”。如果画师能同时翻看前后页，就容易把每一页的白棋接到正确位置。**时空注意力 Spatiotemporal Attention** 做的就是让不同位置和时刻的特征互相参考。

```mermaid
flowchart TD
    A["训练用真实短片"] --> E["Video VAE 压缩时空"]
    E --> F["在随机时刻混入噪声"]
    F --> H["较宽的视觉特征流"]
    B["配对说明"] --> C["冻结的 T5-XXL 编码器"]
    C --> D["较窄的文字特征流"]
    H --> I["AsymmDiT 联合注意力"]
    D --> I
    I --> J["预测更新方向"]
    F --> K["构造学习目标"]
    J --> L["比较预测与目标"]
    K --> L
    L --> M["只更新训练中的生成主干"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class M outcome
```

**训练时有真实视频**，模型练习怎样从扰动后的表示恢复有意义的运动。文字编码器即使冻结也要做前向计算，稳定且可安全复用的文字特征可以缓存。

**纯文生视频推理时只有文字和随机起点**。注意下面的回路，每一轮修改的是整段视频的压缩表示，最后才解码为可播放的连续画面。

```mermaid
flowchart TD
    A["初始化一段随机潜变量"] --> B["读取当前时空特征"]
    C["用户的镜头描述"] --> D["编码成文字条件"]
    B --> E["联合注意力与更新预测"]
    D --> E
    E --> F["采样器更新整段潜变量"]
    F --> G{"达到采样步数？"}
    G -->|否| B
    G -->|是| H["Video VAE 解码连续帧"]
    H --> I["编码为 MP4 或 WebM"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class I outcome
```

| 名词 | 最少需要讲懂的意思 | 为什么这样设计 |
|---|---|---|
| Video VAE | 示意配置把宽、高各压约 8 倍，时间压约 6 倍，潜变量有 12 个通道 | 昂贵的多轮运算在压缩空间做 |
| AsymmDiT 非对称扩散 Transformer | 文字流较窄、视频流较宽，再通过多模态注意力交换信息 | 两类信息量不同，文字侧可少做一些运算 |
| 非方形 QKV 与输出投影 | 像不同规格的插头通过转接头接到同一排插座 | 两种宽度的向量能参与共同注意力并映回各自维度 |
| Full 3D Attention | 某个时刻的猫爪可以参考别的时刻和画面位置 | 帮助物体延续，但完整注意力代价高 |
| 3D RoPE | 用时间、纵向、横向三个坐标编码位置 | 区别“上一帧的同一处”和“同一帧的另一处” |
| QK Norm、Sandwich Norm、SwiGLU | 前两种控制数值尺度，最后一种用门控筛选特征 | 有助于深层网络稳定地处理复杂内容 |

### 手算一个小例子

假设输入 48 帧，每帧 384 × 640。为便于心算，忽略首帧特殊处理和取整，时间维压成 8，空间维压成 48 × 80。共约 `8 × 48 × 80 = 30,720` 个潜空间位置，每个位置有多个通道。实际进入 Transformer 的 token 数还受分块 Patch 和边界规则影响。

若某一配置处理 44,520 个视觉 token，完整注意力每个头的两两关系约有 19.82 亿对。若 token 数翻倍，关系数约变为四倍。优化实现可节省中间显存，但高分辨率和长时长仍然昂贵。**队列要按预估工作量分档**，否则一条超长高清视频会挡住许多短预览。

| 用户抱怨 | 优先试什么 | 代价与复测 |
|---|---|---|
| 等太久 | 先低分辨率预览，再确认生成高清 | 检查预览与成片是否改变主体 |
| 动作一顿一顿 | 检查原生运动建模与帧间间隔，再试插帧 | 插帧可能扭曲快速动作 |
| 秒数一长就变脸 | 固定角色参考、分段重叠并匹配边界 | 片段拼接处要看身份和光线 |
| 画得好却不听话 | 把动作拆成有时间顺序的约束，检查条件是否被支持 | 过多限制会压缩自然变化 |

## 4 ｜ 渲染、质检与失败恢复

```mermaid
flowchart TD
    A["生成帧与中间资产"] --> B["合成并校准时间线"]
    C["帧率、尺寸与编码配置"] --> D["后处理与文件编码"]
    B --> D
    D --> E["画质、动作与闪烁检测"]
    D --> F["指令符合度和内容检查"]
    E --> G{"通过交付标准？"}
    F --> G
    G -->|是| H["生成适配版本并验证可播放"]
    H --> I["对象存储与授权分发"]
    G -->|否| J["记录失败阶段和可重试原因"]
    I --> K["保存质量分数、版本与元数据"]
    J --> K
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class G check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class K outcome
```

**一次导出失败怎么救。** 想象蛋糕烤好了，装盒时盒子坏了。换个盒子就行。生成阶段若留下可复用的检查点或已解码帧，编码失败只重跑渲染。保存中间帧会占空间，按重算成本决定保留多久。

| 故障 | 处理 | 为什么 |
|---|---|---|
| 任务写入成功，入队超时 | 任务与 Outbox 事件同事务落库，Relay 补投 | 接受过的任务能被找回 |
| Worker 崩溃，旧进程稍后又返回 | 租约到期后接手，新尝试使用更高版本号，提交时做条件更新 | 过期尝试不能覆盖新结果 |
| 同一任务被投递两次 | 任务号与阶段做去重，发布结果和收费记录使用唯一键 | 即使算了两次，也只认一次成功 |
| 输出有安全问题 | 隔离结果，拒绝公开下载，记录原因 | 不能靠换个种子无限重试 |
| 请求积压 | 按时长和分辨率分队列，限制用户并发，及时返回等待估计 | 队列只能消化短时尖峰，长期过载要扩容或限流 |

## 5 ｜ 训练数据和计算量

![三组视频与文本配对示例，元数据包含分辨率、帧率和时长](images/video-pairs.png)

训练样本至少包含视频路径、文字描述、时长、帧率和分辨率。UCF101、Kinetics 可帮助理解动作类别，MSR-VTT 可用于理解短片描述。**动作类别和详细时间字幕的信息量不同。** “打球”没有告诉模型是先抛球再挥拍。使用数据前还要核实授权及图文匹配度。

```mermaid
flowchart TD
    A["授权视频和描述"] --> B["解码、去重、去坏帧"]
    B --> C["统一尺寸并按时间抽帧"]
    A --> D["清洗文字并核对动作顺序"]
    C --> E{"抽取片段仍符合描述？"}
    D --> E
    E -->|否| F["重标或剔除"]
    E -->|是| G["视频进对象存储，路径与元数据进表"]
    G --> H["按原视频分组切分并分配训练分片"]
    H --> I["多卡训练主干并同步梯度"]
    I --> J["保存版本并在固定镜头集验收"]
    classDef begin fill:#E7F0FF,stroke:#517BC2,color:#15375E
    class A begin
    classDef check fill:#FFF2D8,stroke:#C28223,color:#694008
    class E check
    classDef outcome fill:#DCF5EF,stroke:#168477,color:#104B43
    class F,J outcome
```

- **处理数据**　1,000 万段，每段 1.25 MB，原始文件约 12.5 TB。视频处理 200 ms、文字 1 ms、写入 2 ms，合计 `0.203 × 10,000,000 = 2,030,000` 秒，约 563.9 小时。8 个工人理想约 70.5 小时，另计共享存储瓶颈。
- **估算训练**　若全局一批 100 段，每轮 10 万次更新。整组机器若实测每步 2 秒，每轮约 55.6 小时。可记录生成目标误差，必要时补感知距离 LPIPS 和时间一致性检查。冻结文本编码器后仍要计算或读取文本特征。
- **避免误乘**　5 秒 × 30 fps = 150 帧。若采样器更新 50 轮，通常每轮会处理一段潜变量，不能直接认定有 7,500 次串行整模型调用。训练常抽取一个噪声时刻学习，和生成一条成片的采样轮数分开估。

## 6 ｜ 容量与验收 · 先检查吞吐假设

![文生视频容量练习，注意区分理论卡数、每日存储与传输带宽](images/video-load.png)

每天 10 亿个视频，日均约 11,574 次/秒。每个 5 秒、1.25 MB，相当于约 2 Mbps 的成片码率。只知道分辨率和帧数推不出压缩文件大小。

| 资源 | 算法 | 结论 |
|---|---|---|
| 权重 | 10B 主干 + 4.7B 文本编码器，按 2 字节 | 约 29.4 GB，另加约 0.3B 的 VAE 后约 30 GB，还要放激活 |
| 存储 | 10 亿 × 1.25 MB × 1.25 | 1,562.5 TB/天，30 天约 46.875 PB，未含中间帧 |
| 带宽 | 2 KB 进，1.25 MB 出 | 平均约 185 Mbps 入、116 Gbps 出 |
| 面板卡数 | 假设每卡每秒 1.41 个成片，11,574 ÷ 1.41 ≈ 8,208.5 | 图中为粗略值，向上取整至少 8,209 卡，吞吐前提必须实测 |

**面试更好算的版本。** 峰值每秒 2 个任务，实测每个任务独占 4 卡副本 20 秒。稳定时平均约 40 个任务正在计算，对应 160 张卡的理论满载需求。若目标利用率 80%，需 `2 × 20 ÷ 0.8 = 50` 个副本，合计 200 卡。若每条 5 秒，单条消耗 80 GPU 秒，每个成片秒消耗 16 GPU 秒。失败重算会提高每条可用成片的实际成本。

| 指标 | 测什么 | 反例 |
|---|---|---|
| 逐帧 CLIP 相似度 | 画面是否包含猫、棋盘和楼顶 | 150 帧完全静止也可能高分 |
| Temporal Coherence 时间连贯性 | 闪烁、主体漂移、运动是否平滑 | 完全不动也很稳定，另测动作完成 |
| FVD ↓ | 一批真实视频与生成视频的时空特征分布是否接近 | 无法单独证明这条提示被满足 |
| MOS 与动作核对 | 盲评自然度，核对猫爪先碰棋、随后棋子移动 | 需要统一量表和多人评分 |
| 线上运行 | 排队 P95、完成率、取消率、每个合格成片的 GPU 秒 | 仅统计成功样本会低估重算开销 |

> **速记 · 定镜头，保角色，连动作，分阶段，验成片。** 每帧都漂亮还不够。镜头要有变化，变化要连贯，昂贵步骤要能单独恢复。

## 7 ｜ English mock interview · Short video generation

**Interviewer** — Why can’t we generate each frame independently?  
**Candidate** — The cat may change color or the chess piece may jump between frames. I’d model a short clip jointly in a compressed space and check that the requested motion actually occurs.

**Interviewer** — What does the client receive first?  
**Candidate** — A job ID. I’d expose a status endpoint, let the user cancel, and return a signed download link after validation.

**Interviewer** — What if encoding fails after generation?  
**Candidate** — I’d retain intermediate assets for a limited time and retry encoding from the last completed stage. A conditional update would prevent an old worker from publishing a stale result.

**Interviewer** — How do you keep costs predictable?  
**Candidate** — I’d benchmark GPU-seconds by duration and resolution, separate preview jobs from long renders, and bound retries. I’d track cost per accepted clip alongside motion quality.
