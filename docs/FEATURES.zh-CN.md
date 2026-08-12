# Pathfinder UCD 特色功能与工作流

这份文档面向想快速理解项目、向教授或同学介绍项目、或者继续阅读源码的
读者。它解释的是当前公开代码中已经实现的行为，不是对未来功能的承诺。

> **项目边界：** Pathfinder UCD 是用于研究和教育的开源应用，用来探索真实
> 的学业规划问题。它不是 UC Davis 官方咨询系统，不替代学校最新信息，也不
> 把自己包装成商业化或经过 Benchmark 证明的决策系统。

## 1. 整体结构：一个产品、两条模型交互路径

Pathfinder 有两条相关但职责不同的对话路径。它们共享同一个只读校园工具
执行器，但编排方式不同。

```mermaid
flowchart LR
    U[学生问题] --> Q{使用哪条界面路径？}
    Q -->|桌面 Agent| A[Reasonix 控制器]
    Q -->|Campus UI| R[Campus RAG 服务]
    A --> AP[Pathfinder 学业提示词\n+临时进度快照]
    R --> RP[RAG 提示词\n+当前时间 + 最近历史]
    AP --> T[只读校园工具]
    RP --> T
    T --> D[(本地 SQLite\n+TXT / Markdown)]
    T --> B[可选 Schedule Bridge]
    B --> W[受支持的 UC Davis 页面]
    T --> E[有边界的证据结果]
    E --> A
    E --> R
    A --> M[用户配置的模型服务商]
    R --> M
```

### 桌面 Agent 路径

应用启动时会解析模型服务商，并检查外部学业数据目录或实时课程表桥接是否
可用。启用 Pathfinder 学业能力后，系统加入 Pathfinder 的学业提示词和校园
工具定义。对于多步骤问题，还会在发送给模型的当前请求中加入一个有长度上限
的 `<consultation-progress>` 临时快照，其中包括当前目标、可见待办、已经成功
得到的工具观察和下一步动作。这个快照是运行时上下文，不是隐藏聊天记录，也
不是打包进仓库的研究材料。

它适合比较专业、规划多个 Quarter、在多个限制下选择教授等有依赖关系的工作。
问候、能力介绍或一次明确查询则可以直接回答，不会为了显示流程而强行创建待办。

源码入口：[`internal/boot/boot.go`](../internal/boot/boot.go)、
[`internal/campus/native/tools.go`](../internal/campus/native/tools.go)、
[`internal/campus/progress/context.go`](../internal/campus/progress/context.go)。

### Campus UI 的 RAG 路径

Campus UI 使用 `internal/campus/rag` 里的工具调用循环：

1. 组合 Pathfinder RAG 提示词、Pacific 当前时间、最近八条用户/助手消息和新问题；
2. 让模型直接回答，或请求一个或多个有名字的校园工具；
3. 在本地执行工具，把有边界的 JSON 结果追加回模型上下文；
4. 最多进行八轮工具交互后生成答案，并把答案保存在本地。

这里的 RAG 指“由工具驱动的检索增强”，不是声称本版本实现了向量数据库或
Embedding 索引。检索过程是可检查的：每一段证据都有明确的来源工具，并来自
只读查询或有长度限制的文本搜索。

源码入口：[`internal/campus/rag/service.go`](../internal/campus/rag/service.go)、
[`internal/campus/rag/prompt.go`](../internal/campus/rag/prompt.go)、
[`desktop/campus_app.go`](../desktop/campus_app.go)。

## 1.5. DeepSeek-Reasonix 通用内核如何支撑教育咨询

Pathfinder 不是重新训练的模型，也不是一个完全独立的新数据库产品。它是在
可复用的 DeepSeek-Reasonix 桌面端和 Agent 内核之上，增加 Pathfinder 学业咨询
层。Reasonix 内核提供了几个对教育场景很有帮助的基础能力：

| 可复用的内核能力 | 对教育咨询的帮助 | 边界 |
| --- | --- | --- |
| Provider 抽象和流式响应 | 同一套学业工具可以连接用户自己配置的兼容服务商，界面还能逐步显示工具状态和答案。 | 仓库不包含服务商账号，也不承诺某个模型的回答质量。 |
| Session 与对话状态 | 学生可以继续多轮规划，不必每次重新输入所有限制条件。 | Session 文件和 Campus UI 消息属于私有运行时数据，不在 Release 中。 |
| 工具注册、Schema 和只读元数据 | 每个校园查询都有明确名称、参数和只读契约，便于检查和复现。 | 通用 Reasonix 的 Shell、文件写入、MCP、Bot、Server 等仍可能在代码树中，但不能自动算作学业证据。 |
| 事件驱动的进度界面 | 工具开始、工具结果、Todo 快照、错误和最终回答可以分开显示，长咨询更容易跟踪。 | 可见进度是可读性和审计辅助，不保证模型推理一定正确。 |
| 工作区和文档搜索基础设施 | 通用内核可以处理本地项目文件和受限文本；Pathfinder 将它收窄为通过 `search_txt_context` 搜索用户提供的政策说明。 | 个人工作区、附件和记忆目录必须留在公开 Release 之外。 |
| 规划与任务状态 | `todo_write`、完成检查和 Pathfinder 进度上下文，把有依赖关系的学业问题拆成可见结果。 | 待办记录工作状态，不是隐藏思维过程的逐字转录。 |
| 安全与权限边界 | 只读工具标记、路径解析、授权机制和失败时停止，为本地操作提供可复用的防护。 | 通用内核仍拥有更宽的能力；研究部署前应阅读 `docs/PRIVACY.md` 并审查源码。 |

换句话说，Reasonix 提供桌面壳、服务商/工具/Session/事件基础设施；Pathfinder
提供校园数据契约、学业提示词、证据规则、进度语义和 Schedule Builder 适配器。
这套组合对教育场景有价值，是因为学生看到的回答可以流式生成、跨轮次继续、
拆成待办，并关联到明确的本地或实时来源。但它不会因此变成学校官方咨询系统。

通用内核的主要源码区域包括 `internal/agent`、`internal/provider`、
`internal/session`、`internal/tool`、`internal/control` 和 Wails 桌面壳。这里
只在能力层面介绍它们；Pathfinder 本次公开 Release 的支持承诺仍然集中在学业
咨询功能。

## 2. RAG 搜索模式：模型按需取证，而不是上传整库

Pathfinder 不会把整个数据库上传给模型。模型收到的是对话上下文，以及它通过
具体工具请求得到的证据。工具执行器会先检查对应文件是否存在，再按受限查询
结构读取 SQLite，或者返回有边界的 TXT/Markdown 片段。

| 问题类型 | 工具族 | 本地来源 |
| --- | --- | --- |
| 查教授、课程授课教师和评价 | `search_professors`、`professors_for_course`、`professor_reviews`、`search_reviews_by_keywords`、`query_rmp_table` | `sqlite/rmp.db` |
| 查课程描述、先修课 | `query_course_db` | `sqlite/courses.db` |
| 查专业或比较转专业要求 | `query_major_catalog`、`query_change_major`、`compare_change_major_requirements` | `sqlite/majors.db`、`sqlite/changemajor.db` |
| 查学期日期和截止时间 | `query_ucdavis_calendar` | `sqlite/ucdavis_calendar.db` |
| 查本地政策说明 | `search_txt_context` | `txt/*.txt`、`txt/*.md` |
| 转换时间或读取实时课程表 | `convert_pacific_time`、`query_live_schedule` | 本地时区逻辑或浏览器桥接 |

一次检索的顺序可以概括为：

```mermaid
sequenceDiagram
    participant Model as 用户配置的模型
    participant Runner as 本地只读执行器
    participant Source as SQLite / TXT / 浏览器桥接
    Model->>Runner: 工具名称 + 有边界的参数
    Runner->>Runner: 检查来源文件和参数
    Runner->>Source: 查询或搜索
    Source-->>Runner: 行记录 / 文本片段 / 实时规范化证据
    Runner-->>Model: 有边界的 JSON 结果
    Model->>Model: 区分证据、缺口和下一步
```

桌面主路径可以在内存中复用参数完全相同且成功的查询，但空结果不等于“政策
不存在”。如果来源缺失或查询失败，助手应说明当前无法获得什么证据，并请求
最小的下一步，而不是编造教授、课程、日期或要求。

完整的数据目录、数据链路和服务商边界见
[`ARCHITECTURE.md`](ARCHITECTURE.md)、[`DATA_SOURCES.md`](DATA_SOURCES.md)、
[`PRIVACY.md`](PRIVACY.md)。

## 3. Known / Unknown / Todo：把咨询过程变得可检查

Pathfinder 不把长咨询压缩成一段看似完整但无法核对的答案，而是维护一个小型
的证据工作流。

| 状态 | 含义 | 可以由什么产生 |
| --- | --- | --- |
| **Known（已知）** | 与当前目标有关，并且来自学生明确回答或成功工具结果的事实。 | 学生给出的限制、成功返回的课程记录、日历查询结果等。 |
| **Unknown（未知）** | 仍然可能改变答案、但目前缺失的事实或访问条件。 | 未确认的先修课、没有说明的 Summer Session、需要登录/配对、缺少本地数据文件。 |
| **Todo（待办）** | 还没有完成的、面向学生表达的结果。 | “比较两个专业”“核实当前 Pass time”“确认先修课”。 |

核心规则是：失败查询、空结果和模型的一般经验都不能被写入 Known。登录或
配对阻塞会保留为 Unknown，直到用户完成访问步骤。只有成功工具结果支持某个
事实后，它才可以从 Unknown 移到 Known；不再影响答案的缺口应该被移除。

### 用户界面如何显示

React 桌面界面会读取最新一次成功的顶层 `todo_write` 完整快照，并显示实时
Todo 栏，包含：

- 类似 `2/4` 的完成数量；
- 待处理、进行中、已完成的任务；
- **已知内容**列表；
- **未知内容**列表。

新的未完成工作默认展开。所有任务完成后，Todo 栏会折叠成可复查的摘要，用户
可以重新展开或关闭。每次完整快照会替换之前的可见状态；它不是隐藏思维过程
的逐字流。

源码入口：[`TodoRail.tsx`](../desktop/frontend/src/components/TodoRail.tsx)、
[`TodoPanel.tsx`](../desktop/frontend/src/components/TodoPanel.tsx)、
[`todoSnapshot.ts`](../desktop/frontend/src/lib/todoSnapshot.ts)。

### 为什么这能减少“看起来很完整”的错误

在托管式咨询结束前，系统会检查当前目标是否仍然有效、校园相关结论是否有
成功证据、是否还有 `in_progress` 待办，以及学生必须补充的未知信息是否已经
明确写出。这并不等于保证答案绝对正确；它的价值是把证据、缺口和下一步公开
给学生检查和纠正。

## 4. 模糊信息和缺失信息如何处理

Pathfinder 区分两类不确定性：

1. **学生自己还没有提供必要事实。** 助手只问一个最小澄清问题，然后结束本轮，
   保留当前待办状态。它不会猜 GPA、已修课程、学分总数、偏好、日期或项目状态。
2. **来源或访问步骤暂时不可用。** 助手报告可恢复状态，并请求最小动作，例如
   打开 Schedule Builder、重新配对扩展，或补充缺少的本地数据文件。

有意保持狭窄的问题示例：

- “你说的 Summer 是 Session 1、Special Session、Session 2，还是 Summer Quarter？”
- “要把哪个目标专业和 Computer Science 做比较？”
- “这次要使用已注册课程、Waitlist，还是只看公开课程余量？”

这是提示词中明确规定的行为：简单问题可以直接回答；比较、转专业资格判断和
有依赖关系的规划进入托管式咨询，先创建 2–6 个简洁结果。工具调用不能只是
为了制造“正在工作”的视觉效果，成功且参数相同的查询也不应无意义重复。

## 5. Schedule Builder 如何与学校官方网页协同

Schedule Bridge 是一个由用户控制、只读的本地适配器，把桌面应用与受支持的
UC Davis Schedule Builder 页面连接起来。它不是学校官方 API，也不会修改选课。

```mermaid
sequenceDiagram
    participant UI as Pathfinder 桌面应用
    participant Bridge as 127.0.0.1 本地桥
    participant Ext as 已配对扩展
    participant Page as Schedule Builder 页面
    participant UCD as 学校同源接口 / 页面状态
    UI->>Bridge: query_live_schedule(term, courses, consent)
    Bridge->>Ext: 本机 WebSocket 请求
    Ext->>Page: 在 MAIN world 执行只读适配器
    Page->>UCD: 使用页面会话发出同源请求
    UCD-->>Page: 课程或个人课程表响应
    Page-->>Ext: 严格规范化的学业字段
    Ext-->>Bridge: 证据 + 来源 + 获取时间
    Bridge-->>UI: 工具结果和可见状态
```

### 公开课程查询

对于六位数字学期代码和课程编号，扩展会让已打开的 Schedule Builder 页面读取
当前课程段信息，然后规范化 CRN、Section、课程名、学分、教师、上课时间、余量/
Waitlist、先修课、通识教育说明、Drop 规则、期末考试日期、备注和来源时间等字段。
桌面应用可以把这些实时证据和本地稳定课程目录放在一起使用。

### 个人课程表与 Pass 1 / Pass 2

个人课程表、Waitlist 和注册时间是分开的数据类别。只有当前对话明确得到同意
时，Pathfinder 才会请求这些个人字段。页面适配器可以返回已注册课程、Waitlist
课程和两个 Schedule Builder Pass appointment。Pass 时间保留学校页面返回的
Pacific 时间，并明确标注 `PST` 或 `PDT`；它不会被悄悄描述成注册截止日期或开放
注册时段。

### 为什么要通过浏览器页面

用户已经登录的学校页面是当前会话的事实来源。适配器在页面的 `MAIN` world
运行，因此学校同源 Cookie 只由页面自己使用。扩展只返回严格限定的学业字段：
PIDM、Cookie、请求头、原始 HTML、浏览器 Profile 和 HAR/会话导出不会进入桌面
应用或模型服务商。

本地桥只监听 `127.0.0.1`，通过短期配对码建立连接，并把连接绑定到扩展 ID。
个人上下文在扩展中按会话管理，同意可以在桌面面板撤销。桥接始终只读，不提交
表单、不添加课程、不退课，也不改变注册状态。

### 失败时安全停止

以下状态是工作流提示，不是学业证据：

`BROWSER_REQUIRED`、`LOGIN_REQUIRED`、`PAIRING_REQUIRED`、`CONSENT_REQUIRED`、
`RATE_LIMITED`、`CANCELLED`、`SITE_VERSION_UNSUPPORTED`。

如果学校网页改变响应格式，适配器会停止并提示更新扩展，而不是猜测新的字段
位置。实现和测试位于 [`extensions/pathfinder-schedule-bridge`](../extensions/pathfinder-schedule-bridge)。

## 6. 一个代表性咨询示例

假设学生问：“我明年能不能从现在的专业转到 Psychology？下个 Quarter 应该
修什么？”

1. 这是比较加依赖规划，系统进入托管式咨询。
2. 可见待办可能是“比较转专业要求”“确认已修先修课”“提出下个 Quarter 课程”。
3. Pathfinder 先调用 `compare_change_major_requirements`，只在推荐依赖时再查询具体课程事实。
4. 如果学生没有提供已修课程，这一项保持 Unknown，助手会索要最小课程列表，
   而不是估算资格。
5. 如果答案需要当前开课情况或 Pass 时间，只有在扩展已配对且用户同意相关个人
   数据后才请求浏览器证据。
6. 最终回答会列出证据、剩余未知项和下一步，不把模型推测写成学校官方决定。

## 7. 源码与文档入口

- 提示词组成：[`PROMPTS.md`](PROMPTS.md)
- 完整架构和数据流：[`ARCHITECTURE.md`](ARCHITECTURE.md)
- 运行时数据放置：[`DATA_SOURCES.md`](DATA_SOURCES.md)
- 隐私、凭据、遥测和服务商边界：[`PRIVACY.md`](PRIVACY.md)
- 扩展安装和配对：[`EXTENSION.md`](EXTENSION.md)

公开快照仍然包含可复用的 DeepSeek-Reasonix 内核以及部分历史通用能力。本页
只描述 Pathfinder 已经公开说明的学业功能，不把继承的 CLI、Shell、MCP、Bot、
Serve 或 Updater 能力自动包装成学业证据能力。
