# Claude Code 项目核心流程梳理

本文聚焦这个仓库的“主路径”。

目标不是覆盖所有目录，而是回答这几个最关键的问题：

- 这个项目从哪里启动
- 启动后如何进入 REPL / Headless 模式
- 用户发出一条消息后，系统如何完成一轮 agentic loop
- Tool、MCP、上下文、Feature Flag 分别插在什么位置
- 阅读源码时，应该优先看哪些文件

---

## 1. 项目定位

这个项目本质上是一个基于 **Bun + TypeScript + React/Ink** 的终端 AI coding assistant。

从代码结构上看，它不是“单纯的命令行包装器”，而是一个完整的运行时：

- 启动层：解析 CLI 参数、初始化配置、加载环境与策略
- 交互层：用 Ink 渲染终端 UI，管理 REPL 生命周期
- 编排层：维护会话状态、上下文、消息流、工具调用和 transcript
- 模型层：对接 Anthropic，并兼容 OpenAI / Gemini / Grok 等 provider
- 工具层：文件、命令、搜索、MCP、Agent、Plan、Todo 等能力都以 Tool 形式注入模型
- 扩展层：MCP、Bridge、Daemon、Voice、Computer Use、Feature Flags

一句话理解：

> `src/entrypoints/cli.tsx` 决定走哪条启动路径，`src/main.tsx` 负责组装完整运行时，`src/query.ts` 负责单轮智能体循环，`src/screens/REPL.tsx` 负责交互界面。

---

## 2. 目录速览

最值得优先理解的目录：

- `src/entrypoints/`
  - 真正的入口层
- `src/main.tsx`
  - CLI 主编排器，负责把配置、工具、命令、MCP、REPL 串起来
- `src/screens/REPL.tsx`
  - 交互式终端界面
- `src/query.ts`
  - 一轮请求内的模型调用与工具循环
- `src/QueryEngine.ts`
  - 更高层的会话级封装，负责跨轮状态维护和 transcript 管理
- `src/services/api/`
  - 模型请求、Provider 适配、流式事件处理
- `src/tools/`
  - 系统能力集合，决定模型“能做什么”
- `src/context.ts`
  - 上下文构建，包括 git 状态、CLAUDE.md、日期等
- `src/bridge/`
  - 远程控制 / Bridge 模式
- `packages/@ant/`
  - Computer Use / Chrome MCP 等扩展能力

---

## 3. 启动总流程

主启动链路可以概括成：

```text
src/entrypoints/cli.tsx
  -> 快速路径判断
  -> 默认进入 src/main.tsx
  -> main.tsx 完成初始化
  -> 根据参数进入 REPL / print / remote / daemon / bridge 等模式
```

### 3.1 第一入口：`src/entrypoints/cli.tsx`

这个文件的职责是“轻量分流”。

它尽量在少加载模块的前提下做几件事：

- 处理 `--version`
- 处理 `--dump-system-prompt`
- 处理 `--claude-in-chrome-mcp`
- 处理 `--computer-use-mcp`
- 处理 `daemon worker`
- 处理 `remote-control / rc / bridge`
- 处理 `daemon`
- 处理后台 session 管理命令
- 最后再进入完整 CLI

也就是说，`cli.tsx` 的重点不是业务逻辑，而是：

- 尽快识别“快速路径”
- 避免不必要的模块加载
- 把重型初始化推迟到真正需要的时候

### 3.2 完整入口：`src/main.tsx`

`main.tsx` 是整个项目最核心的编排文件。

它负责：

- 初始化启动 profiling
- 预读 MDM / keychain / settings
- 调用 `init()` 做运行时初始化
- 构建 Commander CLI
- 加载 commands / agents / skills / plugins
- 加载工具集与权限上下文
- 建立 MCP 连接
- 决定进入 REPL、resume、remote、SSH、assistant、headless 等模式

可以把它理解成：

> 一个“大型装配厂”，把 UI、模型、工具、配置、权限、插件、远程能力装成一个可运行会话。

---

## 4. 开发与构建流程

### 4.1 开发模式：`scripts/dev.ts`

开发命令 `bun run dev` 实际不是直接跑 `src/main.tsx`，而是：

- 读取 `scripts/defines.ts` 里的宏定义
- 用 Bun `-d` 注入 `MACRO.*`
- 追加默认 feature flags
- 最终运行 `src/entrypoints/cli.tsx`

所以开发模式的关键特点是：

- 入口还是 `cli.tsx`
- 但会显式打开一批默认功能
- `FEATURE_<NAME>=1` 环境变量会继续叠加

### 4.2 构建模式：`build.ts`

构建时，项目会：

1. 清空 `dist/`
2. 以 `src/entrypoints/cli.tsx` 为入口执行 `Bun.build`
3. 开启 `splitting: true`
4. 注入宏定义和 features
5. 对输出做一次后处理，把 `import.meta.require` 替换成 Node 兼容写法
6. 拷贝 native vendor 文件
7. 额外打包 `scripts/download-ripgrep.ts`

这说明构建目标不是纯 Bun 专用产物，而是希望：

- 开发时以 Bun 运行
- 发布后的产物尽量兼容 Node 启动

---

## 5. 运行模式分流

`main.tsx` 虽然很大，但主分流逻辑可以归为几类：

### 5.1 交互模式

默认模式，最终会调用：

- `launchRepl(...)`
- UI 由 `src/screens/REPL.tsx` 承载

这是最核心、最常走的路径。

### 5.2 Headless / Print 模式

适合脚本化执行、SDK 场景、非 TTY 输出。

这条路径通常不会走完整 Ink 交互，而是直接进入更轻的消息处理和查询编排。

### 5.3 Resume / Remote / SSH / Assistant

这些模式本质上仍然复用主会话框架，但启动前会多做一层：

- 加载已有 transcript
- 建远程会话
- 建 SSH 会话
- 建 assistant session

之后仍会接到 `launchRepl(...)`，只是初始状态不同。

### 5.4 Bridge / Daemon / BG Session

这几类更像“旁路运行时”：

- `bridge`：把本机作为远程控制环境
- `daemon`：长生命周期 supervisor / worker
- `ps/logs/attach/kill`：操作后台 session

它们很多在 `cli.tsx` 就被快速分流掉了，不一定进入完整的交互式主路径。

---

## 6. 一次交互式对话的核心链路

下面是最关键的部分：用户在 REPL 输入一条消息之后，系统是怎么跑完一轮的。

```mermaid
flowchart TD
    A["用户在 REPL 输入 prompt"] --> B["REPL 处理输入与命令队列"]
    B --> C["构造 messages / tools / MCP / permission context"]
    C --> D["query() 发起模型请求"]
    D --> E["模型流式返回文本或 tool_use"]
    E --> F{"是否触发工具调用"}
    F -- "否" --> G["输出 assistant message"]
    F -- "是" --> H["权限检查 + 执行 Tool"]
    H --> I["写回 tool_result 到消息流"]
    I --> D
    G --> J["记录 transcript / 更新状态 / 等待下一轮输入"]
```

---

## 7. REPL 层：`src/screens/REPL.tsx`

`REPL.tsx` 是交互层核心。

它负责的事情很多，但可以压缩成 4 类：

### 7.1 输入管理

- 维护 PromptInput
- 处理快捷键、搜索、高亮、历史记录
- 处理 slash commands 和排队命令

### 7.2 渲染管理

- 渲染消息列表
- 渲染工具确认框
- 渲染任务列表、提示框、状态栏
- 处理 terminal title、focus、tab status、通知

### 7.3 会话桥接

- 接入 remote session / direct connect / SSH session
- 接入 swarm / teammate / mailbox / bridge
- 管理本地与远程 agent 任务

### 7.4 查询编排

REPL 在用户提交输入后，会组织：

- 当前消息列表
- 当前 tools
- MCP clients
- permission context
- thinking config
- session 信息

然后调用 `query(...)` 进入一轮 agentic loop。

所以 REPL 不只是“UI 壳子”，而是交互式会话的总控制器。

---

## 8. 单轮 agentic loop：`src/query.ts`

如果说 `main.tsx` 是进程级编排器，那么 `query.ts` 就是“一轮对话级编排器”。

它负责把一次用户请求执行到底。

### 8.1 输入

`query()` 接收的核心参数包括：

- `messages`
- `systemPrompt`
- `userContext`
- `systemContext`
- `canUseTool`
- `toolUseContext`
- `fallbackModel`
- `maxTurns`
- `taskBudget`

### 8.2 主要职责

`query.ts` 内部负责：

- 调 Anthropic / provider API
- 处理流式返回
- 识别 `tool_use`
- 执行工具编排
- 把 `tool_result` 重新送回模型
- 处理 auto compact / reactive compact / context collapse
- 处理 token budget / task budget
- 处理 stop hooks / post-sampling hooks
- 直到本轮结束

### 8.3 为什么它是项目最关键的业务文件

因为 Claude Code 这类产品的核心不是“调用一次 LLM”，而是：

> LLM 输出工具调用 -> 本地执行 -> 结果回灌 -> 再继续推理，直到任务完成。

这个闭环就是 `query.ts` 的职责。

---

## 9. 会话级封装：`src/QueryEngine.ts`

`query.ts` 管一轮，`QueryEngine.ts` 管多轮。

它的职责更偏“会话容器”：

- 保存 `mutableMessages`
- 保存累计 usage
- 管理 transcript 持久化
- 处理用户输入预处理
- 构造 `processUserInputContext`
- 调 `fetchSystemPromptParts(...)`
- 再调用 `query(...)`

### 9.1 它解决了什么问题

它把“单轮循环”提升成“一个可连续对话的会话对象”，所以更适合：

- SDK / headless
- 跨轮状态持久化
- transcript 恢复
- 文件缓存、memory、permission denial 跟踪

### 9.2 典型顺序

`submitMessage()` 大致会做：

1. 设置 cwd 和会话初始状态
2. 拉取 system prompt / user context / system context
3. 执行 `processUserInput(...)`
4. 先把用户消息写入 transcript
5. 调 `query(...)`
6. 流式接收 assistant / user / tool / result
7. 持续写 transcript、更新 usage、处理边界条件

所以如果你是从“非 UI 的主逻辑”入手，`QueryEngine.ts` 比 `REPL.tsx` 更适合作为阅读入口。

---

## 10. 上下文构造：`src/context.ts`

这个文件专门负责在每轮请求前准备系统上下文。

主要包含两块：

### 10.1 `getSystemContext()`

主要注入：

- git status
- 当前分支
- main branch
- 最近提交
- 可选的 cache breaker

### 10.2 `getUserContext()`

主要注入：

- 项目中的 `CLAUDE.md`
- memory 文件
- 当前日期

这意味着模型并不是“裸跑”的，而是每轮都会拿到项目约束和仓库快照。

也正因为如此，`CLAUDE.md` 在这个项目里非常关键，它相当于项目级系统提示词的一部分。

---

## 11. API 层：`src/services/api/claude.ts`

这是模型请求适配的核心文件。

它负责：

- 组织 Anthropic messages 请求参数
- 注入 system prompt、tools、betas、headers
- 处理 streaming event
- 统计 usage / cost
- 处理 retry / fallback / quota / cache
- 对接工具搜索、structured output、thinking、advisor 等高级能力

从架构角度看，它不是一个“简单 client”，而是：

> 模型协议适配层 + 请求策略层 + 流式事件转换层

如果你想看“模型到底收到了什么”和“流式事件怎么回来的”，优先看这个文件。

---

## 12. Tool 系统：`src/tools.ts` + `src/tools/*`

Tool 是项目能力注入的核心机制。

### 12.1 工具注册入口

`src/tools.ts` 负责：

- 汇总所有基础工具
- 根据 feature flag、环境变量、权限模式过滤工具
- 返回当前会话可见的 tool 列表

主工具包括：

- `BashTool`
- `FileReadTool`
- `FileEditTool`
- `FileWriteTool`
- `GlobTool`
- `GrepTool`
- `WebFetchTool`
- `WebSearchTool`
- `AgentTool`
- `SkillTool`
- `TodoWriteTool`
- `AskUserQuestionTool`
- `LSPTool`
- MCP 资源工具

### 12.2 为什么 Tool 是核心抽象

因为这个项目的 agentic loop 依赖模型“会调用工具”，而不是只吐文本。

所以系统设计基本围绕两个问题展开：

- 给模型暴露哪些工具
- 如何安全、可控、可审计地执行这些工具

### 12.3 `AgentTool` 的特殊性

`AgentTool` 不是普通工具，它相当于“在工具系统里再嵌一层子代理能力”。

它支持：

- 加载内建 agents
- 加载自定义 agents
- fork / resume 子 agent
- 管理 agent memory 和 UI

这使得系统不只是单代理，而是可以扩展成多 agent 协作。

---

## 13. MCP 与扩展能力

MCP 在这个项目里不是外围附加，而是正式的一等能力。

主链路是：

- `main.tsx` 负责收集 MCP 配置
- 通过 `getMcpToolsCommandsAndResources(...)` 建立连接
- 把 MCP tools / commands / resources 合并进当前运行时
- REPL 和 QueryEngine 再把这些能力暴露给模型

对应的工具也已经内置：

- `ListMcpResourcesTool`
- `ReadMcpResourceTool`

也就是说，这个系统不仅能调本地工具，还能把外部 MCP server 的能力并入同一轮推理。

---

## 14. Feature Flag 在哪里生效

这个项目的 feature flag 用得非常重。

几乎所有高级能力都通过：

- `feature('FLAG_NAME')`
- `FEATURE_<FLAG_NAME>=1`

来控制。

它的作用不只是“开关功能”，还包括：

- 控制 dead code elimination
- 控制开发态 / 构建态默认能力
- 控制某些模块是否被 import

典型例子：

- `BRIDGE_MODE`
- `DAEMON`
- `VOICE_MODE`
- `CHICAGO_MCP`
- `TOKEN_BUDGET`
- `COORDINATOR_MODE`
- `KAIROS`
- `PROACTIVE`

所以阅读源码时，看到某功能“好像有但没生效”，第一反应要先查它对应的 feature flag。

---

## 15. 推荐阅读顺序

如果你第一次深入这个仓库，建议按下面顺序读：

1. `src/entrypoints/cli.tsx`
   - 理解启动分流
2. `src/main.tsx`
   - 理解完整装配过程
3. `src/screens/REPL.tsx`
   - 理解交互层如何接查询
4. `src/query.ts`
   - 理解单轮 agentic loop
5. `src/QueryEngine.ts`
   - 理解会话级状态管理
6. `src/context.ts`
   - 理解上下文来源
7. `src/services/api/claude.ts`
   - 理解模型调用协议
8. `src/tools.ts` 和 `src/tools/AgentTool/`
   - 理解工具系统与子代理
9. `src/bridge/`
   - 按需看远程控制能力
10. `packages/@ant/*`
   - 按需看 Computer Use / Chrome MCP

---

## 16. 一句话总结架构

可以把这个项目理解成四层：

- 启动装配层：`cli.tsx` + `main.tsx`
- 交互会话层：`REPL.tsx` + `QueryEngine.ts`
- 推理执行层：`query.ts` + `services/api/claude.ts`
- 能力注入层：`tools.ts` + `tools/*` + MCP + feature flags

其中最关键的主路径是：

> 用户输入 -> REPL 收集上下文和工具 -> `query()` 调模型 -> 模型调用 Tool -> 本地执行并回灌结果 -> 输出 assistant 响应 -> 写入 transcript -> 进入下一轮

这条链路读通之后，这个项目的大部分模块就都能挂上位置了。
