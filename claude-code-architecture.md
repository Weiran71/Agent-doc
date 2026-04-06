# Claude Code 架构深度解析

> **阅读指南**：本文基于 Claude Code v2.1.88 源码（512,000 行 TypeScript）的深度分析，结合官方文档、社区研究和完整源码审计，系统性地还原 Claude Code 的完整架构设计。目标是让读者透彻理解一个生产级 AI Agent 产品的工程全貌。

---

## 第一章：核心设计理念与 Agent 洞察

### 一个改变认知的公式

理解 Claude Code 的整体设计，只需要记住一个公式：

**Claude Code = 单循环（TAOR）+ Harness**

这个公式的含义是：Claude Code 自身**不是**智能体，它是为智能体（Claude 模型）提供的一套完整操作环境。这个区分至关重要。传统的 AI 编程工具试图在代码层面"编程智能"——用 if-else 决定模型何时该搜索文件、何时该写代码、何时该停下。Claude Code 反过来做：它构建一个功能完备的"世界"，然后把方向盘交给模型自己。模型决定何时思考、何时行动、何时停下。代码层只负责提供工具、保障安全、管理上下文，绝不干预模型的决策过程。

> 💡 这种设计哲学带来一个深刻的工程启示：**Agent 系统的能力上限由模型智能水平决定，而不是由 Harness 的编排逻辑决定**。当你把精力从"试图编程智能"转向"为智能构建世界"时，系统能力会随着底层模型升级自动提升，而不需要重写编排代码。

### 五大核心子系统

Harness 为模型提供的操作环境由五个核心子系统构成，每个都对应一种 Agent 能力：

**工具（Tools）** 是 Agent 的双手。60 多个独立工具让模型能够读写文件、执行命令、搜索代码、访问网络。每个工具只做一件事，工具之间通过输入输出自然串接——这不是为了模块化而模块化，而是因为模型需要"可预测的积木"来组合复杂行为。一个工具做太多事情，模型就难以预判它的副作用。

**知识（Knowledge）** 是 Agent 的记忆。三层记忆架构加上 System Prompt 的动态拼装，确保模型在任何时刻都拥有恰到好处的上下文——不多不少。太多信息模型会迷失，太少则无法做出正确判断。知识系统的核心挑战不是"如何存储"，而是"何时加载什么"。

**观察（Observe）** 是 Agent 的眼睛。流式响应处理、工具结果解析、上下文压缩——这些机制让模型能够持续"看到"自己行动的后果，并据此调整下一步策略。TAOR 循环中的"O"（Observe）环节是模型自我修正的关键：每次工具执行的结果都作为新的观察注入对话，让模型能够反思和迭代。

**行动（Act）** 是 Agent 的执行力。多 Agent 编排系统让一个主模型可以派生多个子 Agent 并行工作。这些机制把模型的决策意图高效地转化为真实世界的操作。

**权限（Permission）** 是 Agent 的道德边界。多层安全模型从文件系统沙箱到 AI 分类器，逐层过滤危险操作。最有趣的设计是"小 AI 管大 AI"——用一个更小、更便宜的模型来实时评估主模型的工具调用是否安全。这不是信任问题，而是工程上的深度防御：即使主模型被 prompt 注入攻击，安全分类器也能作为独立的第二道防线。

### 对 Agent 产品的核心洞察

**第一，上下文是经济学问题，不是技术问题。** Claude Code 的三层压缩体系是整个代码库中最复杂的部分之一。因为在 token 有限的世界里，"记住什么、忘记什么"直接决定了 Agent 的表现上限。Claude Code 把上下文管理当作经济优化问题来处理：每一层压缩都有明确的成本和收益，有 Circuit Breaker 防止过度压缩，有紧急降级路径兜底。

**第二，安全是架构，不是功能。** Claude Code 从第一天就把安全内置到架构中。文件系统沙箱、网络隔离、Hook 拦截、权限规则、只读白名单、AI 分类器、熔断降级——每一层都是独立的防御面，任何一层被突破都不会导致系统完全失控。

**第三，缓存是一等公民。** System Prompt 被刻意分为"静态段"和"动态段"，中间用边界标记隔开，让静态段跨 API 调用复用 KV Cache。工具描述按字母排序保证字符串一致性。这些在每天数千万次 API 调用的规模下，节省巨额计算成本。

**第四，护城河在细节的累积。** 没有单一的"黑科技"，护城河来自成百上千个工程决策的叠加：FileRead 的 maxResultSizeChars 设为 Infinity 避免循环依赖、工具结果超限自动持久化到磁盘、Microcompact 精确知道哪些工具的旧输出可以安全清除……每一个决策背后都有真实使用场景中踩过的坑。

**第五，为智能构建世界，而不是试图编程智能。** Harness 代码量超过 50 万行，但没有一行代码试图"教模型怎么做事"。它只做三件事：给模型提供工具、给模型提供上下文、约束模型的行动边界。剩下的全部决策交给模型自己判断。

---

## 第二章：整体架构

### 八层架构概览

Claude Code 采用八层架构设计，从上到下依次是交互入口层、多 Agent 编排层、单 Agent 引擎层、执行层、安全层、记忆层、扩展层和基础设施层。

**交互入口层** 是用户与系统交互的所有表面。终端 UI 基于 React + Ink 深度定制——完整 fork 重写了 Ink，自定义 React Reconciler、7 种 DOM 节点类型、移植 Facebook Yoga Flexbox 引擎到 TypeScript。Bridge 远程控制栈（bridgeMain.ts 达 115K 行）实现了完整的远程会话生命周期：环境注册、任务轮询、会话管理、权限代理、心跳续期，支持三种 Spawn 模式（single-session / worktree / same-dir）。命令系统管理 80+ 斜杠命令，分为 PromptCommand（发给模型）、LocalCommand（本地执行）、LocalJSXCommand（本地+渲染 UI）三种类型。Web UI 基于 Next.js 预留接口。

**多 Agent 编排层** 负责多个 Agent 之间的协调调度。Coordinator 模式通过 System Prompt 和工具权限控制实现任务分解与分发。AgentTool 和 SendMessage 实现 Fork-Join 并行与 Agent 间通信。四种 Agent 类型（Explore/Plan/Verification/General）各有专业分工。Task 系统是多 Agent 的基础单元，每个运行中的 Agent 是一个 LocalAgentTask。

**单 Agent 引擎层** 是单个 Agent 内部的 TAOR 循环引擎。QueryEngine（约 46,000 行）驱动 submitMessage() → processUserInput → query() 的核心循环。内部包含 Prompt 动态装配、三层压缩核心和上下文管理子模块。

**执行层** 包含 60+ 工具，按风险分为只读、修改、执行、交互四级。每个工具通过 buildTool 工厂创建，自包含 Zod Schema、执行逻辑、权限检查和 UI 渲染。

**安全层** 实现多层权限决策管道：工具自检 → 规则匹配 → Hook 拦截 → YOLO 分类器 → 用户确认。Hook 系统有 6 种能力。YOLO 分类器用更小的模型评估主模型的工具调用安全性，支持 Bash 工具的投机预检优化。

**记忆层** 管理跨会话持久化。三层架构（MEMORY.md 索引→主题文件→会话记录）、四种记忆类型（user/feedback/project/reference），支持团队记忆共享，autoDream 自动整理。

**扩展层** 提供三种扩展机制：Skill（知识封装）、Plugin（能力扩展）、MCP（外部桥接）。

**基础设施层** 包含 JSONL 持久化存储、分层配置系统、GrowthBook Feature Flags 和遥测监控。

### 数据流全链路

一次完整的对话从用户输入到最终输出，经过以下完整链路：

用户在终端（或 IDE Bridge、Web UI）输入消息后，首先经过命令系统解析。如果是斜杠命令，根据类型分流——PromptCommand 包装为消息发给模型，LocalCommand 直接本地执行，LocalJSXCommand 本地执行后渲染交互 UI。如果是普通对话消息，进入 QueryEngine 的 TAOR 循环。

进入循环后，第一步是 System Prompt 的动态装配：getSystemPrompt() 将 110+ 条指令按静态/动态分界拼装成完整的 prompt。静态段全局可缓存，动态段每次变化。装配完成后，消息经过三层压缩预处理（微压缩清除旧工具输出、宏压缩在 token 接近上限时生成摘要、会话内存压缩管理 session_memory.md），然后发起 Claude API 流式调用。

API 返回的流式响应中，text 类型的内容直接渲染到终端。遇到 tool_use 类型的内容，先过安全层的权限决策管道（工具自检→规则→Hook→分类器），通过后执行工具，结果作为 tool_result 追加到消息列表。循环继续，直到模型返回 end_turn 或触发退出条件。

回合结束后，系统汇总 token 计数和耗时，记忆系统在后台异步更新（如果有需要记住的信息）。整个过程中，遥测系统持续采集事件，每 30 秒或 100 条事件批量刷新到 BigQuery 和 Datadog。

### 启动流程

main.tsx 的启动经过精心的异步优化。profileCheckpoint 开始性能监测；startMdmRawRead 和 startKeychainPrefetch 并行启动，不阻塞主流程。init() 串行执行核心初始化：加载配置系统、环境变量、CA 证书、优雅关闭机制、分析系统。随后加载命令系统（按 cwd 缓存避免重复磁盘扫描）、MCP 服务和工具、Skills、Agent 定义。最后 launchRepl 启动交互界面。feature() 函数从 bun:bundle 读取编译时特性标志，用于死码消除。

---

## 第三章：TAOR 循环 — 引擎心脏

### Think-Act-Observe-Repeat 的本质

TAOR 循环与传统 Agent Loop 的本质区别在于"谁控制循环"。传统方式是"代码控制模型"——开发者用 if-else 决定模型何时搜索文件、何时写代码、何时停下来。TAOR 是"模型控制循环"——模型自己决定何时思考、何时行动、何时停下。代码层只提供工具和安全约束，绝不干预模型的决策逻辑。

queryLoop() 是一个 AsyncGenerator，携带跨迭代的可变状态对象。QueryEngine 类（1,295 行）管理会话生命周期，通过 submitMessage() 触发每一轮对话。核心配置包括：cwd（工作目录）、tools（可用工具集）、canUseTool（权限决策函数，关键回调）、getAppState/setAppState（全局状态访问器）、readFileCache（文件读取 LRU 缓存）、mcpClients（MCP 服务连接）、maxTurns 和 maxBudgetUsd（预算限制）。

内部可变状态包含 mutableMessages（对话唯一数据源）、permissionDenials（权限拒绝跟踪）、totalUsage（API 使用量累计）、discoveredSkillNames（发现的技能跟踪）。

### 核心循环流程

query.ts（1,729 行）实现了核心循环。流程是：API 流式调用 → 增量消息处理 → 工具使用块检测 → 权限决策 → 工具执行 → 结果回注 → 检查是否需要下一轮 → 自动压缩检查。

每轮循环中，query() 首先调用 callModel 发起流式 API 请求。收到的 assistant 消息被逐步 yield 给上层渲染。如果检测到 tool_use 块，设置 needsFollowUp 标志。API 调用结束后，对每个 tool_use 块依次执行权限检查（canUseTool）和工具调用（tool.call）。工具结果追加到消息列表后，循环继续回到 API 调用步骤。

当模型的 stop_reason 不是 tool_use 时（意味着模型认为任务完成），循环结束。Token 预算超限、手动中断、自动压缩失败也会触发退出。

### 异常处理与恢复：失败引擎的恢复

query.ts 中的异常处理设计了多层恢复路径。FallbackTriggeredError 触发时切换到备用模型重试。isPromptTooLongError 触发反应式压缩（Reactive Compact）或上下文折叠。max_output_tokens 达上限时先升至 64K，最多尝试 3 次恢复。Stop Hook 阻断时注入 blockingError 继续。

> **🌰 Stop Hook 的 blockingError 机制**
>
> Stop Hook 是用户配置的钩子脚本，在模型每轮回复结束后自动执行。比如你可以配一个 hook："每次模型说完话，跑一下 lint 检查"。
>
> **正常流程：**
> ```
> 模型回复完毕（没有 tool_use，准备结束）
>     ↓
> 执行 Stop Hook（比如跑 lint）
>     ↓
> Hook 返回成功 → 正常结束，循环退出
> ```
>
> **blockingError 流程：**
> ```
> 模型回复完毕
>     ↓
> 执行 Stop Hook（比如跑 lint）
>     ↓
> Hook 返回失败（exitCode ≠ 0）→ 产生 blockingError
>     ↓
> blockingError 被包装成一条 user message，追加到 messages 数组
>     ↓
> 循环不退出，而是 continue → 进入下一轮 while(true)
>     ↓
> 模型看到这条"错误消息"，理解发生了什么，自行修复
>     ↓
> 模型修复后再次回复完毕 → 再次执行 Stop Hook → 通过 → 循环退出
> ```
>
> **举例：** 假设你配了一个 Stop Hook：每次模型改完代码后自动跑 npm test。
> 1. 模型改了代码，回复"改好了"
> 2. Stop Hook 跑 npm test → 测试失败
> 3. 失败信息作为 blockingError 注入对话："测试失败：Expected 3 but got 5"
> 4. 循环继续，模型看到测试失败，自动修 bug
> 5. 模型再次回复"修好了"
> 6. Stop Hook 再跑 npm test → 通过
> 7. 循环正常退出
>
> **本质：结束有阻断，不直接告诉你失败，而是打回错误让模型理解、修复，然后继续执行直到成功**

退出原因共 10 种：completed（正常完成）、aborted_streaming（流式中断）、aborted_tools（工具中断）、hook_stopped（Hook 停止）、prompt_too_long（上下文过长）、image_error（图片错误）、model_error（模型错误）、blocking_limit（阻塞限制）、max_turns（最大轮数）、stop_hook_prevented（停止 Hook 阻止）。

---

## 第四章：工具系统 — Agent 的双手

### buildTool 工厂与自描述设计

每个工具通过 buildTool 工厂函数创建，包含完整的自描述定义。Tool 接口定义了三个泛型参数（Input, Output, Progress），核心属性包括：name（工具名）、inputSchema（Zod v4 类型定义）、call()（执行逻辑）、description()（权限提示用的描述）、renderToolUseMessage()（终端 UI 渲染）、checkPermissions()（工具特定权限逻辑）。

> **🚄 Skill 和 Tool 的区别：Tool 是手，做事的。Skill 是脑子里的方法论，教模型怎么用手。**
>
> **Tool（工具）**
>
> Tool 是一个 TypeScript 实现的可执行模块，通过 buildTool() 注册，有真实的代码在运行。每个 Tool 包含：
> - inputSchema — Zod 定义的参数格式
> - call() — 实际执行逻辑（读文件、跑命令、写文件）
> - checkPermissions() — 权限检查
> - isConcurrencySafe / isReadOnly — 安全属性
>
> 模型输出 tool_use block，Claude Code 的代码真的去执行一个操作，返回结果。比如 Bash 工具：模型说"执行 ls"，代码真的 spawn 了一个 shell 进程跑 ls，把 stdout 返回。
>
> **Skill（技能）**
>
> Skill 是一个 Markdown 文件，被注入对话后就没了，没有自己的运行时。模型调用 Skill 工具时，本质上只是把那个 markdown 的内容塞进当前对话的上下文里。之后模型按照 markdown 里写的指导，自己决定调哪些 Tool 来完成任务。
>
> 比如 research-skill：模型读到 SKILL.md 里的调研流程，然后自己决定用 WebSearch 搜索、用 WebFetch 抓取、用 Read 读文件。Skill 本身不执行任何操作。

两个关键的细节值得展开。maxResultSizeChars 定义了工具结果的字符数上限，超过时内容自动持久化到磁盘，模型收到的是文件路径加预览而非完整内容。FileRead 工具的 maxResultSizeChars 设为 Infinity——因为它自己有独立的文件大小限制，如果也走持久化路径会产生循环依赖：读文件的工具需要读持久化的文件，永远递归下去。

toAutoClassifierInput() 让每个工具自定义返回给 YOLO 安全分类器的紧凑表示。比如 Bash 工具返回命令字符串，FileEdit 返回"文件路径: 新内容片段"。分类器不需要看完整的工具输入就能做出安全判断，这大幅降低了分类器调用的 token 成本。

> **YOLO 分类器的名字由来**
>
> YOLO = "You Only Live Once"，就是"豁出去了"的意思。`--dangerously-skip-permissions` 模式本身就是一种"YOLO 式"的用法——跳过所有人工确认。分类器就是在这种"豁出去"模式下兜底的安全机制，所以叫 YOLO Classifier。
>
> ```
> 工具的 toAutoClassifierInput() 提取关键信息
>     → Bash 工具返回 "rm -rf /"
>     → Read 工具返回 "" (空字符串，跳过分类器)
>     │
>     ↓
> classifyYoloAction() — 发起一次旁路 Claude API 调用 (sideQuery)
>     │  输入：对话历史摘要 + 当前要执行的操作 + 安全规则
>     │  模型：默认用主循环同一个模型（可配置覆盖）
>     │
>     ↓
> 分类器返回判断
>     ├── shouldBlock: false → 放行，执行工具
>     └── shouldBlock: true  → 拦截，不执行
> ```

buildTool 的默认值设计遵循"保守假设"原则：isConcurrencySafe 默认 false（假设不安全）、isReadOnly 默认 false（假设可能写入）、toAutoClassifierInput 默认返回空字符串（安全相关工具必须覆盖）。这种 fail-closed 设计确保新工具即使忘记配置安全属性也不会产生安全漏洞。

> **🐵 安全优先的工具注册机制**
>
> 默认假设工具"不能并行、可能写入、不需要安全审查"。每个工具必须主动声明自己的安全属性，而不是依赖默认值给权限。忘了声明 → 功能受限但不会出安全事故。
>
> 先铺一层默认值，再用具体工具的定义覆盖。关键在于默认值的设计哲学是"fail-closed"（默认关闭/拒绝）：
> - 如果工具作者忘了声明，就不会被并行执行，避免并发写入导致竞态条件
> - 这个属性影响权限判断。默认 false，意味着：没显式声明的工具都被当作"可能修改系统"，需要更严格的权限检查
> - Claude Code 有一个 YOLO 安全分类器（yoloClassifier.ts），在 `--dangerously-skip-permissions` 模式下，会用一个旁路 Claude API 调用来判断工具操作是否安全
>
> 说白了就是，对于工具的使用，默认都是"危险的"

### 三大设计原则

工具系统的设计遵循一个核心约束：每个工具只做一件事，且做完后的输出天然就是下一个工具的输入。比如 GrepTool 在代码库中搜索到匹配行后，返回的文件路径和行号恰好就是 FileReadTool 需要的参数；FileReadTool 读到的代码内容又是 FileEditTool 需要的上下文。模型不需要做格式转换，工具链自然串接。这种"可组合性"不是刻意设计的接口协议，而是因为每个工具的输入输出都贴合开发者的自然思维——先搜、再看、再改。

自我描述性通过 Zod v4 Schema 实现。ToolSearchTool 实现了"延迟工具发现"——不是一开始就把 60+ 工具全塞进 prompt 浪费 token，而是默认只加载约 20 个常用工具，模型在需要时通过 ToolSearchTool 动态发现和注册新工具。

### 风险分级

工具按风险分为四个级别。只读工具（Read、Grep、Glob、LS、WebSearch、WebFetch）无风险，直接放行。修改工具（Write、Edit、NotebookEdit）中等风险。执行工具只有 Bash 一个，是唯一的高危工具。交互工具（AskUserQuestion、Task、TodoWrite）无风险。

disallowedTools 的硬约束设计值得注意：不是靠 prompt 告诉模型"你不能用这个工具"，而是在工具注册层面直接移除——模型根本看不到这个工具的存在。这比 prompt 级别的限制可靠得多，因为模型无法调用一个它不知道存在的工具。

> **权限决策流程：**
>
> ```
> 工具调用进来，本质是一串安全检查的流程
>     │
>     ├─ 1a. 整个工具被 deny 规则禁止？ → deny（比如用户配了"禁止用 Bash"）
>     │
>     ├─ 1b. 整个工具有 ask 规则？ → ask（除非是沙箱模式下的 Bash 可以跳过）
>     │
>     ├─ 1c. 工具自身的 checkPermissions() → 工具内部逻辑判断
>     │      比如 Bash 工具会检查具体命令是否匹配子命令规则
>     │
>     ├─ 1d. 工具自身返回 deny？ → deny
>     │
>     ├─ 1e. 工具需要用户交互？ → ask（即使在 bypass 模式）
>     │
>     ├─ 1f. 工具返回内容级 ask 规则？ → ask（即使在 bypass 模式）
>     │      比如用户配了 Bash(npm publish:*) 为 ask
>     │
>     ├─ 1g. 安全检查触发？ → ask（即使在 bypass 模式）
>     │      比如试图修改 .git/、.claude/、shell 配置文件
>     │
>     ├─ 2a. 当前是 bypassPermissions 模式？ → allow（直接放行）
>     │
>     ├─ 2b. 整个工具有 always-allow 规则？ → allow
>     │
>     └─ 3. 以上都不是？ → ask（默认弹窗让用户确认）
> ```

---

## 第五章：三层压缩核心 — 上下文经济学

### 上下文的本质

上下文不是简单的"聊天记录"，而是项目的工作记忆。它由三种记忆构成：长期记忆（项目架构决策、技术栈选型等不会轻易改变的信息）、短期记忆（当前任务的具体细节、刚读过的文件内容）和工作记忆（中间推理状态、尚未完成的思考链）。在 token 有限的世界里，"记住什么、忘记什么"直接决定了 Agent 的表现上限。Claude Code 把这个问题当作经济优化来处理——每一层压缩都有明确的成本和收益。

### 三层压缩详解

源码中 `src/services/compact/` 目录实现了三层核心压缩机制。

**宏压缩（compact.ts，60K 行）** 是最重量级的压缩方式。当 token 数接近上下文窗口上限时触发。它收集旧消息，去除图像节省 token，去除重注入附件（skill_discovery/skill_listing），然后调用模型生成整个对话的结构化摘要。摘要生成后，构建压缩边界消息（createCompactBoundaryMessage），并重新注入会话开始 hook 和计划。关键常数包括 POST_COMPACT_MAX_FILES_TO_RESTORE = 5（压缩后最多恢复 5 个最近读取的文件），POST_COMPACT_TOKEN_BUDGET = 50,000（压缩后预算上限）。摘要保留核心请求、关键概念、文件与代码、错误与修复、解决过程、全部用户消息（原文必保留）、待办任务、当前工作和下一步行动。内置 Circuit Breaker：如果连续 N 次压缩失败，断路器触发停止重试，防止无限消耗 API 调用。

**微压缩（microCompact.ts）** 在每次工具返回结果后执行，成本极低。它用 `[Old tool result content cleared]` 替换旧的工具结果内容——模型不需要看三轮前读过的文件完整内容，只需要知道"之前读过这个文件"。只压缩特定工具白名单中的结果：FILE_READ、BASH、GREP、GLOB、WEB_SEARCH、WEB_FETCH、FILE_EDIT、FILE_WRITE。还有一个"缓存微压缩"变体，使用 cache_edits 块与提示缓存集成，配置通过 timeBasedMCConfig.ts 控制。

**会话内存压缩（sessionMemoryCompact.ts）** 专门压缩 `~/.claude/projects/<slug>/session_memory.md`。这个文件在多次会话后会膨胀到很大，需要定期压缩。有明确的阈值配置：最小保留 10,000 token，最小文本块消息 5 条，最大硬上限 40,000 token，阈值通过 GrowthBook 配置化。

### 紧急降级路径

当 API 返回 413 错误（prompt too long）或媒体大小错误时，query.ts 的异常处理会触发反应式压缩作为最后防线。如果反应式压缩也失败，错误直接暴露给用户。这不是 compact 目录下的独立模块，而是 query.ts 循环中的异常处理逻辑。

---

## 第六章：安全层 — 深度防御

### 安全是架构，不是功能

Claude Code 的安全设计不是在产品做完后"加一层安全检查"，而是从架构第一天就内置的深度防御体系。核心原则是：任何一层被突破都不会导致系统完全失控。

### 权限决策管道

源码中的核心函数 hasPermissionsToUseTool()（permissions.ts）实现了完整的权限决策链。每次工具调用都经过以下流程：

首先是工具自身的权限检查（tool.checkPermissions()），每个工具可以定义自己的权限逻辑。比如 FileReadTool 通过 checkReadPermissionForTool() 检查文件路径是否在允许范围内，BashTool 通过 bashToolHasPermission() 对命令进行 AST 分析。

如果工具自检返回 allow，接下来匹配全局权限规则。规则来源包括 settings.json、CLI 参数、/permissions 命令设置和会话级动态规则，返回 allow、deny 或 ask 三种裁决。

对于 ask 裁决，**在 Auto 模式下会启动 YOLO 分类器进行自动评估**；在默认模式下，通过 Hook 系统或交互式提示让用户确认。

### Hook 系统

Hook 系统在工具调用的生命周期中提供拦截点：PreToolUse（调用前）、PostToolUse（调用后）、SessionStart（会话开始）、Stop（会话结束）。Hook 的优先级高于用户设置——即使用户设置"允许所有"，Hook 仍可拦截危险操作。

Hook 拥有 6 种能力：返回 message 给模型、生成 blockingError 阻止操作继续、通过 updatedInput 修正用户输入、给出 permissionBehavior 决策、preventContinuation 阻断流程、注入 additionalContexts 补充上下文。这些能力使 Hook 不仅是安全检查工具，还可以用于输入预处理和行为引导。

### YOLO 分类器

YOLO 分类器（yoloClassifier.ts，1,495 行）是 Auto 模式的核心安全机制，实现了"小 AI 管大 AI"的设计。它发起一个独立的 Claude API 调用（sideQuery），与主对话完全分离，用更小更便宜的模型来判断主模型的工具调用是否安全。

> **🏖️ sideQuery 是什么？**
>
> sideQuery 是 Claude Code 在主对话循环之外发起的独立 Claude API 调用，用来做各种辅助判断。
>
> | 用途 | 源文件 | 说明 |
> |------|--------|------|
> | YOLO 安全分类器 | yoloClassifier.ts | 判断自动模式下工具操作是否危险 |
> | 权限解释器 | permissionExplainer.ts | 给用户解释为什么需要这个权限 |
> | 模型验证 | validateModel.ts | 检测指定模型是否可用（发一条 "Hi" 看能不能返回） |
> | 会话搜索 | agenticSessionSearch.ts | 在历史会话中搜索相关内容 |
> | 记忆检索 | findRelevantMemories.ts | 从 memory 文件中找到与当前对话相关的记忆 |
> | Chrome MCP | mcpServer.ts | Chrome 扩展相关的辅助查询 |
> | 自动模式配置 | autoMode.ts | 自动模式的规则处理 |

分类器有双模式提示：EXTERNAL_PERMISSIONS_TEMPLATE 用于外部用户，ANTHROPIC_PERMISSIONS_TEMPLATE 用于 Anthropic 内部员工（更严格）。它集成了 CLAUDE.md 的用户配置作为分类依据。分类器的输入不是完整的工具参数，而是每个工具通过 toAutoClassifierInput() 返回的紧凑表示，大幅降低 token 成本。

分类结果通过 Zod Schema 校验，包含 thinking（推理过程）、shouldBlock（是否阻止）和 reason（解释）。DenialTrackingState 跟踪连续拒绝次数，超过阈值自动回退到提示模式——这就是熔断降级机制。

> Zod 是一个 TypeScript 的数据校验库。你可以把它理解成"数据的模具"——定义一个模具（schema），任何数据扔进去，要么合格出来，要么报错。

对于 Bash 工具，还有一个投机预检优化：当模型生成多个 bash 调用时，第一个进入权限检查的同时，后续的通过 startSpeculativeClassifierCheck() 投机地预启动分类，减少等待时间。

### 基础防护

文件系统沙箱硬编码了黑名单路径：~/.ssh/、~/.aws/、~/.config/gcloud/、~/.kube/、~/.docker/、/etc/passwd、/etc/shadow、/proc/、/sys/。这些路径的访问请求无条件拒绝（Default Deny），即使模型被完全 prompt injection 也无法读取 SSH 密钥或云服务凭证。网络隔离通过 SSRF 防护阻断 169.254.0.0/16 等私有 IP 段的访问，防止模型通过 WebFetch 探测内部网络或云元数据服务。

> **🎁 什么是 SSRF？**
>
> SSRF = Server-Side Request Forgery，服务端请求伪造。用大白话说：你让一个程序帮你访问一个 URL，但你故意给了一个内部网络的地址，让程序替你偷偷访问它本不该碰的东西。
>
> **169.254.169.254 是什么？** 这是云服务器的元数据服务地址——AWS、阿里云、GCP 的每台云服务器都能通过这个地址获取自己的身份凭证。如果 Claude Code 跑在云服务器上，这一个请求就能拿到整台机器的云权限密钥。
>
> Claude Code 在 ssrfGuard.ts 中的防护逻辑很直白——在发出 HTTP 请求前，先做 DNS 解析，拿到真实 IP，然后检查是不是私有地址段：
>
> | 被拦截的 IP 段 | 说明 |
> |---------------|------|
> | 0.0.0.0/8 | "本机"网络 |
> | 10.0.0.0/8 | 私有网络（公司内网常用） |
> | 100.64.0.0/10 | 运营商级 NAT（阿里云元数据 100.100.100.200 在这里） |
> | 169.254.0.0/16 | 链路本地（AWS/GCP 元数据 169.254.169.254 在这里） |
> | 172.16.0.0/12 | 私有网络 |
> | 192.168.0.0/16 | 私有网络（家里路由器常用） |

---

## 第七章：多 Agent 编排 — 专业分工

### 四种 Agent 类型

**Explore Agent（影像科）** 只读探索，绝不修改任何文件。专用 Glob、Grep、FileRead 快速扫描代码库，工具白名单严格限制为只读工具。当主 Agent 需要了解代码库结构、搜索函数定义、理解模块关系时，派 Explore Agent 去做，不会产生任何副作用。

**Plan Agent（主治医生）** 做方案不动刀。能看到所有代码但不能修改任何文件，输出 step-by-step 的实施计划传回主 Agent，主 Agent 再决定是否执行。

**Verification Agent（质控科）** 专门验证代码正确性——强制执行 build、跑完整测试套件、进行对抗性探测。这是质量保障的最后关口，独立于编写代码的 Agent。

**General Purpose Agent（全科医生）** 拥有完整的工具访问权限，处理不符合上述三种专业分工的一般性任务。

> **🎂 关于 Agent 定义**
>
> 这是一个配置对象，描述了"一种 Agent 长什么样"。定义包含：
> - agentType：类型名（如 general-purpose、Explore）
> - tools：能用哪些工具（`['*']` 表示全部，或指定白名单）
> - maxTurns：最大循环轮数
> - model：用什么模型
> - getSystemPrompt()：专属的系统提示词
> - permissionMode：权限模式
>
> 上边的一些 Agent 都是 subagent，常驻的，可以让你的主 Agent 派出去使用。
>
> **Fork Agent** 很特别——别的 subagent 派出去不继承父 Agent 的上下文，父 Agent 指派任务；但 Fork Agent 继承所有上下文，更适合于在复杂上下文、不需要说明背景的情况。Fork 的设计哲学是：你已经积累了大量上下文，不想让子任务的中间噪音污染它，但又想让子代理无缝继承这些上下文。

### Coordinator 模式的实现

源码验证了一个关键事实：Coordinator 使用和普通会话完全相同的 query() 函数。它不是一个独立的引擎——区别仅在 System Prompt 和工具权限。coordinatorMode.ts 中的 System Prompt 详细规定了 Coordinator 的行为：它应该分解任务和指挥 Workers，不应该逐字读取文件；Workers 可并行运行，应在单条消息中多次调用 Agent() 工具；Coordinator 必须理解 Worker 研究结果后写出具体执行提示（包含文件路径、行号等）。

### Fork-Join + KV Cache 继承

子 Agent 通过 AgentTool Fork 创建，继承父对话的完整 context。关键的性能优势在于 KV Cache 继承——子 Agent 不需要重新计算父对话的所有 token，直接复用已缓存的 KV Cache，使得并行几乎零额外成本。

子 Agent 在隔离上下文中运行。结束后通过 task-notification XML 格式将提炼的关键结论传回主 Agent。主 Agent 只收到精简摘要——"用完即毁，只留结论"，最大限度保护主 Agent 的上下文空间。

> **💡 KV Cache 如何节省 Fork Agent 的开销**
>
> ```
> Fork 子代理 A 的 prompt: [msg1, msg2, msg3, ..., "去查 API 用法"]
> Fork 子代理 B 的 prompt: [msg1, msg2, msg3, ..., "去重构这个模块"]
>                           ^^^^^^^^^^^^^^^^^^^^
>                           这部分完全相同 → KV Cache 命中
>
> 只有最后一句指令不同 → 只需增量计算几个 token 的 K/V
> 如果用普通 subagent，每个子代理的 prompt 完全不同，缓存全部 miss，每个都要从头算。
> ```

### Agent 间通信与 Task 系统

Agent 间通信通过 SendMessageTool 实现，支持点对点通信（to: "agent-name"）、广播（to: "*"）和结构化消息（shutdown_request、plan_approval_response）。通过 agentNameRegistry 按名字路由。

Task 系统是多 Agent 的基础单元。每个运行中的 Agent 是一个 LocalAgentTask，同一个 Agent 定义可以多次 fork 产生多个 Tasks。Task 类型还包括 RemoteAgentTask（远程 Agent）、InProcessTeammateTask（进程内 Teammate）、LocalShellTaskState（后台 Shell）、DreamTaskState（异步梦想执行）等。PromptCommand 支持 context: 'fork'，意味着 Skill 也可以在独立上下文中执行。

---

## 第八章：System Prompt 装配 — 动态拼装术

### 不是静态文本，而是动态装配的指令集

Claude Code 的 System Prompt 不是预先写好的固定字符串，而是由 getSystemPrompt() 函数在每次 API 调用前动态组装的，由 110+ 条独立指令根据当前用户的配置、环境、工具状态条件拼装而成。不同用户、不同项目、不同会话阶段需要的 prompt 内容完全不同。

### 静态段与动态段的分界

Prompt 被 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 分为两部分。

静态段包含不随会话变化的内容：getSimpleIntroSection()（身份定义）、getSimpleSystemSection()（系统规范）、getSimpleDoingTasksSection()（任务哲学）、getActionsSection()（行动规范）、getUsingYourToolsSection()（工具规范）、getSimpleToneAndStyleSection()（语气风格）、getOutputEfficiencySection()（输出效率）。这些可全局缓存，跨 API 调用复用 KV Cache。

动态段由 registry 管理按需注入：session_guidance（会话上下文）、memory（MEMORY.md 加载）、env_info（OS/Shell/Git 状态）、language（语言偏好）、mcp_instructions（MCP 服务器指令）、CLAUDE.md（项目级用户指令）、token_budget 等。

### 缓存优化的工程细节

工具描述按字母排序，保证每次生成的 prompt 字符串完全一致以命中 KV Cache。字母排序加状态外置减少了约 10.2% 的 Cache Creation Token 消耗。

mcp_instructions 被标记为 DANGEROUS_uncachedSystemPromptSection，因为 MCP 服务器可能在会话中途连接或断开。但有一个进化：当 isMcpInstructionsDeltaEnabled() 启用时，MCP 指令通过持久化附件发送而不是每轮重新计算，从而避免缓存破裂。

Beta Header 的粘性设计确保 header 在会话内保持稳定，避免因 header 变化导致 API 服务器无法复用 KV Cache。

---

## 第九章：记忆系统 — 跨会话的大脑

### "不记代码，只记人"

代码可以通过 git log 和 file read 随时获取，没有必要浪费记忆空间存储代码片段。但用户的偏好、行为反馈、项目上下文——这些只存在于对话历史中，如果不主动记忆就会永远丢失。

### 三层记忆架构

**第一层：MEMORY.md 索引**。记忆入口文件，不存储具体内容，只存储指向主题文件的链接和简短描述。每次会话开始时注入 System Prompt 动态段。有明确的大小限制：最多 200 行、最大 25,000 字节。

**第二层：主题文件**。按话题组织的独立 Markdown 文件。不默认全部加载——只有当模型判断某个主题与当前任务相关时才按需读取。findRelevantMemories.ts 实现了相关性搜索。

**第三层：会话记录**。完整的历史会话记录，支持全文搜索。访问成本最高但信息保真度也最高。

### 四种记忆类型与团队记忆

记忆分为四种类型，每种有不同的共享倾向：**user**（用户偏好，始终私有——一个人的偏好不应影响团队）、**feedback**（行为反馈，默认私有但可团队共享）、**project**（项目信息，强烈倾向团队共享——项目目标和约束是公共知识）、**reference**（外部资源，通常团队共享）。

团队记忆（TeamMem）通过 teamMemPaths.ts 管理，Feature Flag TEAMMEM 控制。它实现了私有加团队的双层记忆：个人偏好保持私有，项目级信息跨团队成员共享。

### autoDream 自动整理

记忆会随时间积累变得冗余和矛盾。autoDream 在满足条件（24 小时间隔或 5 个新会话）后自动触发，执行合并（同一件事的记忆合为一条）、去重（完全重复的删除）、**修剪（过时信息移除）、消除矛盾（保留更新的那条）。**

---

## 第十章：命令系统 — 用户指令入口

### 80+ 斜杠命令

Claude Code 支持 80 多个斜杠命令，是用户与系统交互的另一条通道——不经过模型，直接触发特定功能。命令的加载经过精心优化：静态注册约 100 个内置命令，动态加载来自 bundledSkills、内置插件、~/.claude/skills/ 目录、workflow 目录和用户插件的命令。最终通过 getCommands() 过滤可用性和启用状态。命令列表按 cwd 缓存避免重复磁盘扫描。

### 三种命令类型

**PromptCommand** 的内容最终发送给模型处理。用户输入 /help，系统把上下文包装成消息发给模型生成回复。支持 context: 'inline'（当前会话展开）和 context: 'fork'（启动独立子 Agent 执行），后者是命令系统和 Agent 系统的交汇点。

**LocalCommand** 纯本地执行，不涉及模型。/clear 清空消息、/model 修改配置、/login 触发认证。

**LocalJSXCommand** 本地执行但渲染自定义 React UI。/config 显示配置面板、/session 显示会话列表、/keybindings 显示快捷键编辑器。

### 命令与工具、Skill 的关系

命令是用户主动触发（/ 开头），工具是模型自主调用，Skill 是按需加载的知识包。Skill 实际上是 PromptCommand 的运行时载体——注册为斜杠命令后，用户输入 /skill-name 时内容被加载到 prompt，变成模型的"动态知识"。还有远程模式和 Bridge 模式的命令过滤：REMOTE_SAFE_COMMANDS 限制远程可用命令，isBridgeSafeCommand() 限制移动端可调用命令。

---

## 第十一章：终端渲染引擎 — 被低估的工程量

### 为什么完整 fork 重写 Ink

Ink 是基于 React 的终端 UI 框架。Claude Code 最初使用 Ink，但很快发现原版无法满足需求：不支持文本选择、不支持鼠标拖拽、布局引擎功能有限、渲染性能在大量输出时成为瓶颈。于是 Anthropic 完整 fork 重写了 Ink。

这个重写不是改几个 bug 的级别。src/ink/ 目录包含 50 多个文件，核心的 ink.tsx 达 251K 行。重写内容包括：重新设计 7 种 DOM 节点类型，实现自定义 React Reconciler（React 的底层渲染协调器，通常只有 React DOM 和 React Native 这种平台级项目才需要自定义），将 Facebook 的 Yoga Flexbox 引擎从 C++ 移植到 TypeScript（通过 WebAssembly 绑定）。

### 渲染管线

整个渲染管线的流程是：React Components → 自定义 React Reconciler → Virtual DOM Tree → Yoga Layout Engine → 终端字符输出。render-node-to-output.ts（63K 行）负责将虚拟 DOM 节点转换为 ANSI 转义序列。log-update.ts 实现增量更新优化，只重绘变化的部分。

### 终端级交互增强

基于这套渲染引擎，Claude Code 实现了几项在传统终端中罕见的交互能力：完整的文本选择（selection.ts）、鼠标拖拽、Vim 模式（src/vim/ 目录）、硬件滚动优化（使用 DECSTBM 终端控制序列）、双向文本支持（bidi.ts）、搜索高亮（searchHighlight.ts）。parse-keypress.ts（23K 行）实现了完整的终端键盘解析。

### 多交互表面

终端 UI 不是唯一的交互表面。Web UI 基于 Next.js 预留，Bridge 远程控制栈支持 IDE 和 Web 客户端连接。设计哲学是"同一个 Agent 运行时服务多个交互表面"——底层 QueryEngine、工具系统、安全模型完全共享，只有展示层根据平台适配。

---

## 第十二章：生态扩展 — Skill / Plugin / MCP

### 三种扩展机制的定位

**Skill 是知识封装**。一个 Skill 是一个"知识包"，通过 registerBundledSkill() 注册。BundledSkillDefinition 包含 name、description、aliases、allowedTools（允许的工具白名单）、model（可覆盖模型）、userInvocable（是否对用户可见）、context（inline 或 fork 执行模式）、files（要提取到磁盘的引用文件）和 getPromptForCommand()（返回 prompt 内容）。

Skill 的核心价值是"渐进式知识披露"——不预先灌入所有知识，而是根据用户请求动态加载。用户输入 /commit 时，commit skill 的内容被注入 prompt，模型立刻获得"如何规范创建 git commit"的完整知识。用户自定义 Skill 从 ~/.claude/skills/ 目录加载。

**Plugin 是能力扩展**。如果说 Skill 是"告诉模型怎么做"，Plugin 是"给模型新的能力"。BuiltinPluginDefinition 包含 skills（多个 Skill）、hooks（HooksSettings）、mcpServers（MCP 服务器定义）、defaultEnabled 和 isAvailable()。Plugin 是"子系统级"扩展，通过 marketplace 分发，支持内置和第三方两种。Plugin ID 格式为 `'{name}@builtin'` 或 `'{name}@marketplace'`。

**MCP 是外部桥接**。MCP 服务器提供三种资源：资源（数据源）、工具（操作）、提示词（使用说明）。MCP 的双重价值被很多人忽略：它不只是工具桥，还是行为说明注入通道——instructions 被拼接进 System Prompt 的 mcp_instructions 段，教模型如何正确使用这些工具。MCP 客户端实现在 src/services/mcp/client.ts（119K 行），包含完整的认证和配置管理。

### Skill 与 Plugin 的本质区别：内容 vs 容器

理解 Skill 和 Plugin 的关系，只需要一句话：**Skill 是内容，Plugin 是容器。**

**Skill 的本质是一个 Markdown 文件。** 它包含 frontmatter 元数据和提示词正文。当模型调用 Skill 工具时，这个 markdown 的内容被注入当前对话，指导模型完成某类任务。Skill 没有自己的运行时，它只是一段提示词。

Skill 可以来自多种来源：
- 本地项目目录 `.claude/skills/`（项目级）
- 用户全局目录 `~/.claude/skills/`（用户级）
- 内置打包（bundled）
- Plugin 内部
- MCP 服务器提供

**Plugin 的本质是一个可安装的包。** 它的目录结构可以包含多种组件：

```
my-plugin/
├── plugin.json      ← 包的元数据（名称、版本、描述）
├── skills/          ← 多个 Skill（SKILL.md 文件）
├── agents/          ← Agent 定义（markdown 文件）
├── hooks/           ← Hook 配置（hooks.json）
└── commands/        ← 斜杠命令
```

Plugin 通过 marketplace 安装、git 仓库安装、或本地目录加载。它有完整的生命周期管理：安装、更新、卸载、启用/禁用、版本控制、权限策略。

### 什么时候做 Skill，什么时候做 Plugin

**做 Skill：自己用，解决一个具体场景。** 比如定义"调研该怎么做"的 SOP，一个 markdown 文件搞定，随时修改，放到 `.claude/skills/` 目录就生效。

**做 Plugin：需要给别人用，或者需要 Skill 以外的能力。** 两个触发条件满足任一就该做 Plugin：
1. **要分发** — 让团队或社区能一键安装你的能力
2. **不只是提示词** — 还需要 Agent（子代理定义）、Hook（自动触发钩子）、多个 Skill 打包协同

### 实际案例

以 superpowers 插件为例，这是一个典型的 Plugin，来自官方 marketplace：

一个 Plugin 打包了 14 个 Skill（brainstorming、systematic-debugging、test-driven-development 等）+ 1 个 Agent（code-reviewer）+ Hook（会话启动时自动执行）+ 斜杠命令，一键安装就全部可用。用户在对话中使用时，名字带插件命名空间前缀如 `superpowers:brainstorming`。

而一个本地 Skill（如用户自定义的 research-skill），只有一个 `SKILL.md` 文件和参考资料，没有 plugin.json，没有安装流程，没有版本管理，放到目录里就生效，删掉就没了。

**模型永远不会"调用一个 Plugin"，它调用的是 Plugin 里的某个 Skill。** Plugin 是分发和组织的单位，Skill 是模型实际使用的单位。

---

### IDE Bridge

src/bridge/ 包含 33 个文件，bridgeMain.ts 达 115K 行。它实现了完整的远程控制栈：通过 BridgeApiClient 注册环境、轮询任务、管理会话。SessionHandle 管理每个会话的生命周期，支持 kill、forceKill、writeStdin 操作。协议使用 WorkSecret（base64url JSON）传递令牌和配置。三种 Spawn 模式：single-session（一次性会话）、worktree（每会话独立 git worktree）、same-dir（共享工作目录）。

---

## 第十三章：基础设施 — 看不见的底座

### JSONL 持久化存储

对话历史使用 JSONL 格式存储，每次工具调用的结果以一行 JSON 追加。选择 JSONL 而非数据库的原因是简单可靠——追加写入不会因程序崩溃导致数据损坏，纯文本可直接调试。工具结果超过 maxResultSizeChars 阈值时，完整内容写入临时文件，模型收到路径和预览。

### 分层配置系统

配置按三个层级叠加：全局配置（~/.claude/settings.json）、项目配置（CLAUDE.md 和 .claude/ 目录）、本地配置（当前会话临时设置）。层级越低优先级越高。同一用户在不同项目可以有完全不同的行为约束，项目级配置随代码仓库提交，团队成员共享规则。

### Feature Flags 与灰度发布

源码使用 GrowthBook 实现 Feature Flags，支持 A/B 测试、动态配置和灰度发布。有磁盘缓存（~/.claude/gb_cache.json）防止每轮 API 调用，启动时阻塞初始化，运行时缓存会过期。两个关键 API：checkGate_CACHED_OR_BLOCKING() 用于特性门控，getDynamicConfig_BLOCKS_ON_INIT() 用于动态配置。编译时通过 feature() 函数从 bun:bundle 读取特性标志，用于死码消除（COORDINATOR_MODE、KAIROS、BRIDGE_MODE 等）。

### 遥测与监控

遥测系统的接收端包括 GrowthBook（特性门控数据回流）、Datadog（实时指标）、FirstPartyEventLogger（Anthropic 内部日志）和 BigQuery（离线分析）。事件通过 sink.ts 路由，采集策略是每 30 秒或 100 条事件批量刷新。用户挫败感指标包括连续输入 "continue" 的频率（max_output_tokens 不足的信号）和终端中的粗口检测，这些指标直接驱动产品优化。

---

## 第十四章：工程启示录

### 从 Claude Code 源码中提炼的 AI 工程方法论

**护城河在细节的累积。** 没有单一技术创新构成竞争壁垒。护城河来自成百上千个工程决策的叠加——每一个都是在真实用户场景中踩过坑后的产物。这些经验无法通过阅读源码一次性复制，它们是上亿次真实对话的结晶。

- **把 AI 当作系统，而不是魔术。** AI 模型的输出是不确定的，但围绕它的工程系统应该是确定的。Claude Code 对模型的每一次调用都有明确的输入规范、输出解析、异常处理和性能监控。可观测、可调试、可优化。
  - TAOR 循环与对应的失败策略
  - 安全体系
    - 工具：默认不安全原则
    - 权限决策通道（规则）、Hook 特定节点、YOLO 分类、基础沙盒防护
  - Token 经济学
    - 压缩策略：工具压缩 + 常规 Compact 的压缩
    - Fork Agent + Cache 机制
  - 多 Agent 架构：Subagent、Fork Agent、Agent Teams、工作流编排
  - 记忆系统：
    - 分层记忆 + 渐进式检索、没上线的 Dream 自动记忆、团队记忆
    - 四层记忆：会话上下文、每日、主题记忆、索引记忆
  - 拓展层：Skill、插件、MCP
  - 命令系统：/ 命令特殊通道机制

- **上下文是 Token 经济学，不是技术。** 三层压缩体系是这个原则的体现。技术上可以实现很多种压缩方式，但关键是"在什么时机、用什么成本、保留什么信息"。微压缩成本为零但只清除工具输出；宏压缩保留结构化信息但消耗一次模型调用。每一层都是成本收益权衡。

- **安全是架构级决策，不能后加。** 多层安全模型之所以有效，是因为从架构设计之初就被考虑在内。如果安全是事后添加的，总有绕过的路径——因为系统的信息流不是按安全优先设计的。

- **扩展性来自协议，而非代码。** Skill、Plugin、MCP 的共同特点是定义"协议"而非"代码"。MCP 服务器可以用任何语言实现，只要遵守 JSON-RPC 协议；Skill 可以包含任何知识，只要符合 YAML 元数据规范。

- **失败是常态，不是异常。** API 调用有 fallback model；上下文超限有三层压缩递进；max_output_tokens 有 3 次恢复；Auto Compact 有 Circuit Breaker；所有恢复失败时有明确的错误暴露路径。假设每一步都可能失败，然后为每一步设计降级方案。

- **记忆系统：** 设计一个合理分层（索引/主题/永久等等）、面向合适对象的记忆系统（个人/团队），同时设定好怎么记、怎么取、怎么有效管理，像 Dream 很好的解决了怎么记、怎么有效管理（修剪/矛盾管理）。

> **💡 写在最后**：Claude Code 给整个 AI Agent 行业树立了一个参考标杆。它证明了一件事——构建一个真正好用的 AI 编程助手，90% 的工作不在模型本身，而在于为模型构建一个精心设计的操作环境。**当我们把精力从"让 AI 更聪明"转向"为 AI 构建更好的世界"时，Agent 产品的能力上限将由底层模型的智能水平决定，而不再被工程实现所限制。**
