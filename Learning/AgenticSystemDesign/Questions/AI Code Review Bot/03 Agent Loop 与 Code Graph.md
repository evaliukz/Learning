# 03 Agent Loop、Context Engineering 与 Code Graph

> 本章最重要：不要说“把代码给 LLM 就好了”。你要能解释模型看到什么、缺什么、怎么主动找、程序如何执行工具、怎么知道何时停止。

## 1. 用一个完整跨文件 Bug 建立直觉

原有代码：

```typescript
// results.ts — base revision
export function getResults(rows: Result[]): Result[] {
  return [...rows].sort((a, b) => b.timestamp - a.timestamp);
}
```

PR 改成：

```typescript
// results.ts — head revision
export function getResults(rows: Result[]): Result[] {
  return [...rows]; // remove the sort
}
```

如果只看 Diff，可能是优化性能，也可能引入 Bug。看两个 Caller：

```typescript
// latest-result.ts
import { getResults } from './results';
export function latestResult(rows: Result[]) {
  return getResults(rows)[0];
}

// archive-view.ts
import { getResults } from './results';
export function archiveView(rows: Result[]) {
  return getResults(rows).sort((a, b) => b.timestamp - a.timestamp);
}
```

输入时间 `[1, 3, 2]`：旧函数返回 `[3, 2, 1]`，新函数返回 `[1, 3, 2]`。latestResult 以前返回 3，现在返回 1。archiveView 自己排序，结果仍然是 `[3, 2, 1]`。

这组代码是教学示例，省略了类型声明和空数组处理。是否确实为 Bug，还要核实调用契约、真实输入是否可能无序、预期行为等。代码审查不能仅凭函数名字 latestResult 判错。

```mermaid
flowchart TD
    D[Changed getResults removes sorting] --> L[latestResult uses first element]
    D --> A[archiveView sorts again]
    L --> B[Potential regression on unsorted input]
    A --> N[No sorting regression here]
```

大白话：工厂把装箱时的排序环节取消了，有的商店自己排序，有的商店直接把第一件货当新品。你要调查的是哪家商店依赖工厂的保证，而不是把所有商店都举报。

## 2. 从普通代码 Review 到 Agentic Review

最简单 Baseline：`diff -> LLM -> findings`。优点是便宜、延迟低；缺点是跨文件缺证据，模型可能凭空猜测。把整个仓库一次塞给模型也不合理，仓库可能数百万 Token；还可能有不相关信息、秘密和注入内容。

改成按需读取：提供三个只读工具。

| Tool | 参数 | 返回 | 生活类比 |
|---|---|---|---|
| `list_files(path)` | 目录路径 | 限量目录/文件列表 | 看图书馆目录 |
| `search_code(query, path_filter)` | 搜索内容与范围 | 匹配位置、片段、是否截断 | 根据关键词找书 |
| `read_file(path,start_line,end_line)` | 文件与行范围 | 指定代码和来源 | 翻到一本书的几页 |

工具定义描述名称、用途、参数 schema。模型只能提出结构化请求；它不会凭这些文字自动获得 filesystem 权限。实际工具必须由 Harness 注册、执行、校验。

```json
{
  "name": "read_file",
  "arguments": {
    "path": "src/latest-result.ts",
    "start_line": 1,
    "end_line": 30
  }
}
```

这是教学形式，不是特定模型 API 的 wire protocol。Harness 检查 path、行数、租户、版本、工具是否存在，再返回有限大小的结果：

```json
{
  "revision": "H1",
  "path": "src/latest-result.ts",
  "start_line": 1,
  "end_line": 4,
  "text": "import { getResults } from './results';\nexport function latestResult(rows: Result[]) {\n  return getResults(rows)[0];\n}",
  "truncated": false
}
```

不允许模型传入另一个 repo ID 来绕过当前授权上下文。Repo 和 SHA 来自可信 Review record，而不是模型的 JSON。

## 3. Agent Loop：逐轮发生了什么？

```mermaid
flowchart TD
    S[Build instructions + diff + tools + history] --> M[Call model]
    M --> R{Model response}
    R -->|Tool request| V[Validate request and budget]
    V -->|Allowed| T[Execute against pinned checkout]
    V -->|Invalid| E[Return bounded tool error]
    T --> H[Append request and tool result]
    E --> H
    H --> B{Continue within limits?}
    B -->|Yes| S
    B -->|No| I[Incomplete; keep verified results]
    R -->|Findings or no findings| F[Validate structured result]
    F --> C[Persist and verify]
```

### 每轮的输入输出

| Round | Context 中已有的资料 | 模型输出 | Harness 做什么 |
|---|---|---|---|
| 1 | 审查指令、Diff、工具 schema | `search_code("getResults")` | 搜索相关符号，返回路径和行 |
| 2 | 原始输入 + tool request + search results | `read_file(latest-result.ts,...)` | 读取调用者 |
| 3 | 前面所有有效信息 + caller | 再读 `archive-view.ts` 或函数契约 | 查可能反证 |
| 4 | 有限上下文内的证据 | 结构化 Finding 或无发现 | 校验、复核、保存 |

关键不是调用次数固定为 4，而是**后一步由前一步新证据决定**。模型从 search 才知道 caller 文件在哪里，这两步不能盲目并行。

```mermaid
sequenceDiagram
    participant W as Review Worker and Harness
    participant M as Model API
    participant C as Read-only Checkout
    W->>M: Instructions + diff + tool definitions
    M-->>W: Search callers of getResults
    W->>C: Search pinned code
    C-->>W: Caller locations
    W->>M: Prior context + request + search result
    M-->>W: Read latest-result.ts
    W->>C: Read selected lines
    C-->>W: Code and line numbers
    W->>M: Updated history and evidence
    M-->>W: Structured candidate finding
    W->>W: Validate and persist
```

### Harness 的四种职责

1. Context builder：把可信指令、diff、已知证据、schema 和历史装进模型输入。
2. Tool executor：受控执行模型请求，返回真实工具结果，不让模型访问任意系统。
3. State and budget manager：跟踪已调查位置、步数、deadline、token 和成本，保存 checkpoint。
4. Output gate：验证结构、位置、证据与策略；有必要时送 verifier；只有可信发布器能写评论。

> The model chooses what to investigate next. The worker executes the tool against a pinned checkout, appends the result, and calls the model again.

### 教学伪代码（不绑定模型 SDK）

```python
def review_loop(review, history, budget):
    while True:
        if not budget.can_start_model_call(history):
            return incomplete("budget exhausted")
        response = model_call(history, tools=READ_ONLY_TOOLS,
                              max_output=budget.output_limit)
        budget.record_usage(response.usage)
        if response.kind == "findings":
            candidates = validate_schema_and_locations(response.data)
            save_candidates(review.id, candidates)
            return candidates
        if response.kind != "tool_calls":
            return incomplete("invalid response")
        history.append(response.message)
        for call in response.tool_calls:
            if not budget.can_start_tool(call):
                return incomplete("tool budget exhausted")
            result = validate_and_execute(call, repo=review.repo,
                                          revision=review.head_sha)
            history.append(tool_result(call.id, result))
        save_checkpoint(review.id, history, budget)
```

实际要支持多个 tool call、timeout、provider 错误、结构验证失败有限重试、并发预算预留、checkpoint 原子性。`validate_and_execute` 不是随意 eval 模型返回的字符串。

## 4. Finding 应该长什么样？

结构化输出不是把任意文本贴到 PR。一个有价值的 Finding 至少包含改动位置、严重性、触发条件、错误结果和支撑证据。

```json
{
  "location": {"path": "src/results.ts", "line": 42},
  "severity": "medium",
  "explanation": "If input arrives out of timestamp order, latestResult now returns an older item because it takes the first element without sorting.",
  "evidence": [
    {"path": "src/latest-result.ts", "start_line": 18, "end_line": 22, "revision": "H1"}
  ]
}
```

示例行号仅为教学。程序需要对照实际 diff anchor 和 checkout。评论贴在引入问题的改动处，caller 是 supporting evidence，不一定是应发表评论的那一行。若平台不允许该 inline anchor，改用清楚的 summary 或不发布，不能随意造行号。

Schema validation 只能证明格式合法，不能证明结论正确。后面需要 Evidence validation 和 Semantic verification。

## 5. Baseline 为什么搜索不到正确代码？

假设一个大型项目里 100 个类都有 `getResults`。全文搜索会把它们全部找出来。你要的是 `results.ts` 中那个符号的真正 caller，而不是同名的每个函数。

大白话：找一个叫张伟的人，城市里有一百个张伟。名字匹配不够，还需要身份证、所属公司和家庭关系。

这就是 Lexical Search 和 Semantic Code Navigation 的区别。

| 方式 | 能回答什么 | 局限 |
|---|---|---|
| Grep / keyword search | 哪些文本含这个字符串 | 同名误匹配、动态别名、结果很多 |
| AST (Abstract Syntax Tree) | 代码句法结构，如函数调用、声明 | 仅语法树未必知道调用的是哪个定义 |
| Symbol resolution | 这个使用位置到底引用哪个符号 | 依赖语言、构建配置、类型分析 |
| Code Graph | 哪些文件导入、符号引用、调用或继承关系 | 构建维护成本，动态派发不一定精确 |
| Embedding retrieval（可选） | 哪些代码表达相近意图 | 相似不等于真实调用关系，不能替代符号解析 |

## 6. 工程拓展：在 Review 开始时准备 Code Navigation

Code Navigation 是 IDE 里常见的 Go to Definition 和 Find All References。这里不是让模型猜，而是让工具提供可靠的导航关系。

- `go_to_definition(path, line, column)`：从调用位置找到声明/定义。
- `find_references(symbol_id)`：查询引用这个符号的位置。
- 保留 `search_code` 和 `read_file` 兜底：不支持的语言、生成代码、动态派发、反射等情况，静态分析可能不完整。

实现可借助语言服务器（LSP 是 IDE 和 language server 的通信协议，本身不是分析算法）、语言编译器或专门 indexer；AST parser 也有用，但不能保证完整符号解析。

```mermaid
flowchart LR
    C[Pinned checkout] --> P[Parser and language analyzer]
    P --> S[Symbol index]
    P --> G[References and import graph]
    A[Review agent] --> T[Navigation tools]
    T --> S
    T --> G
    T --> R[Read exact source ranges]
    R --> C
```

假设 20 个文件，每个文件有多个符号。indexer 可以得到如下简化图：

```mermaid
flowchart TD
    L[latest-result.ts: latestResult] -->|calls| G[results.ts: getResults]
    A[archive-view.ts: archiveView] -->|calls| G
    G -->|uses| T[Result type]
    U[another module: getResults] -->|different symbol| V[Unrelated data source]
```

图节点不是简单函数名，可以用语言解析后的符号身份、模块、签名和版本定位。Edge 表示某种关系，如 imports、references、calls、extends。Call Graph 是 Code Graph 的一种，不能把所有引用当成运行时调用。

为什么减少成本？普通搜索返回 100 个候选，每个候选读 500 tokens，可能需要 50K tokens 才能排除大多数；符号导航若返回 4 个相关位置，每个 500 tokens，就是 2K tokens。教学例子说明方向，不保证每个仓库都如此。

### Code Graph 是否需要 Graph Database？

不一定。它是逻辑图结构，可以用关系数据库的 node/edge 表加索引、KV adjacency list、文件索引或图数据库存储。只有查询复杂图遍历、规模和性能需求支持时才引入 graph DB。

### 按次构建的 trade-off

如果仓库很小，直接 grep 足够。仓库很大，每个 review 都重新运行完整 indexer，可能耗时 60 秒，吃掉 3 分钟预算的三分之一。先测导航召回、平均构建时间和 tool calls，才决定是否预构建。

> I'd start with lexical search. If ambiguous symbols lead to repeated lookups, I'd add revision-aware code navigation rather than retrieving more unrelated text.

## 7. 工程拓展：提前构建共享 Base Graph，给 PR 单独 Overlay

想象出版社每次印书时都建立完整的索引。新版本只改了三页，却要每次从头索引整本书，太浪费。可以复用旧索引，并对变动的页与受影响的索引项做更新。

```mermaid
flowchart TD
    G[Repository connected or merged revision] --> I[Background indexer]
    I --> B[(Immutable base graph at B1)]
    P[PR B1 to H1] --> C[Pinned base and head checkout]
    B --> O[Create isolated PR graph view]
    C --> A[Identify changed symbols and affected relations]
    A --> O
    O --> T[Navigation tools for H1]
    T --> W[Review agent]
    I --> B2[(New base graph at B2)]
```

这是最终设计中共享 base graph 与 PR graph 的工程展开。共享图应标注 repo、base revision、语言构建配置和 indexer version。PR view 是隔离的，逻辑上可用 Copy-on-write/overlay：不改共享 base，只对 PR 变化加增量。

例子：Base 中 `A->B`、`C->B`。PR 删除 B、将它重命名成 D：不能只把 D 加进去；要删除/标记失效 B 和旧边，重新解析 A/C 的引用。改了一处接口可能影响未改动文件的符号解析，依赖闭包远比 diff 文件列表大。

伪过程：

```text
1. 查找与实际 base revision 兼容的 immutable graph。
2. 计算 head 相对于 base 的 changes。
3. 找受影响 symbol、imports、逆向依赖；保守扩大重建范围。
4. 重新分析这些文件，移除过时节点与边，写入 isolated overlay。
5. 只在完整构建/校验后发布可查询视图。
6. 如果图缺失、版本不对或分析失败，fallback 到按次构建/搜索。
```

不能把 main 分支最新图直接用于任何 PR。两个 PR 可能基于不同 base，背景 indexer 可能滞后。不可使用另一个 PR 的私有未合并内容补当前图。存储、租户 isolation、索引缓存失效、GC 都要明确。

| 策略 | 收益 | 代价 |
|---|---|---|
| Plain search | 最简单、无需准备 | 搜索歧义，tool calls 多 |
| Per-review index | 准确绑定当前版本 | 冷启动与重复计算 |
| Shared base + PR overlay | 重复 PR 可复用分析结果 | 版本兼容、失效传播、索引构建复杂 |

### Context Engineering：不仅要找到，还要放得下

Context Window 是模型一次请求能处理的 token 上限，不是仓库大小。把固定 instructions、tool schema、diff、必要证据和历史放入；保留证据的路径、行号、版本；限制单次搜索结果，按需读更多；在长 loop 中做 compaction，但不要丢掉影响结论的条件、反证或来源。

Token 是模型的计费/处理单位，不等于字符或 Byte。代码的标点、标识符、语言不同会改变 token 数。用 tokenizer 或 usage 测量，不把固定字符比例当成真实保证。

## 8. 本章面试高频追问

**Q: Why not send the entire repository to the LLM?**

> It would waste context and cost, and it may hide the relevant evidence in noise. I'd let the agent retrieve the code it needs through bounded, read-only tools.

**Q: How would you find callers in a large codebase?**

> Text search is a good baseline, but names can be ambiguous. I'd use symbol-aware navigation and optionally reuse an index for the exact base revision, with an isolated PR-specific view.

**Q: Does the model execute the tool?**

> No. It returns a structured tool request. The harness validates it, executes it within the repository boundary, and returns the result.

**Q: When would you use vector search?**

> I'd use it for semantic discovery, not as the source of truth for call relationships. Exact symbols, pinned source, and code evidence are more important for proving a bug.

心法：先少量读，再追踪缺失信息；找到相关资料不等于证明结论；复用不变的工作，隔离变化的工作；代码版本与索引版本必须对齐。
