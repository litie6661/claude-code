# REPL 到 Query Loop 时序图

这份文档专门回答一个问题：

> 用户在终端里输入一句话之后，这个项目内部到底按什么顺序开始工作？

和 [project-core-flow.md](/D:/git/claude-code/docs/project-core-flow.md) 不同，这份文档更强调“时序”，也就是：

- 先发生什么
- 后发生什么
- 哪个模块把控制权交给哪个模块
- Tool 是在哪一步插进来的

---

## 1. 先给结论

交互主链路可以浓缩成下面这条线：

```text
main.tsx
  -> launchRepl()
  -> REPL.tsx
  -> handlePromptSubmit()
  -> onQuery()
  -> query()
  -> 模型流式输出 assistant / tool_use
  -> Tool 执行
  -> tool_result 回灌
  -> query() 继续下一轮
  -> REPL 收到事件并更新 UI
```

如果你后面只想快速定位源码，这 8 个点就是最关键的阅读路径。

---

## 2. 启动到 REPL 的时序

### 2.1 `main.tsx` 负责装配运行时

关键文件：

- [main.tsx](/D:/git/claude-code/src/main.tsx)

在默认交互路径里，`main.tsx` 会先完成这些工作：

1. 调用 `setup(...)`
2. 加载 `commands`
3. 加载 `agentDefinitions`
4. 加载 MCP 配置和连接
5. 构造初始 `AppState`
6. 最终调用 `launchRepl(...)`

也就是说，REPL 不是“自己长出来的”，而是 `main.tsx` 先把环境组装好，再把这些东西一次性交给 REPL。

### 2.2 `launchRepl(...)` 只是薄封装

关键文件：

- [replLauncher.tsx](/D:/git/claude-code/src/replLauncher.tsx)

它的职责很简单：

- 动态加载 `App`
- 动态加载 `REPL`
- 用 `renderAndRun(...)` 把 REPL 挂载到终端 UI

所以这里可以理解成：

> `launchRepl(...)` 本身不是业务逻辑，而是“把交互界面真正挂起来”的桥。

---

## 3. REPL 初始化阶段发生了什么

关键文件：

- [REPL.tsx](/D:/git/claude-code/src/screens/REPL.tsx)

REPL 启动后，不会立刻去调模型，而是先把交互运行时准备好。

### 3.1 合并当前可用能力

REPL 会做的关键合并包括：

- `useMergedTools(...)`
- `useMergedCommands(...)`
- MCP clients / MCP commands / MCP tools 合并
- plugin commands 合并

这一步完成后，REPL 才真正知道：

- 当前用户能用哪些 tools
- 当前 slash commands 有哪些

### 3.2 初始化权限控制

REPL 里会通过：

- `useCanUseTool(...)`

拿到 `canUseTool`。

这个函数后面会直接传给 `query(...)`，成为 Tool 执行的权限闸门。

### 3.3 初始化查询相关依赖

REPL 还会准备：

- `getToolUseContext(...)`
- `onQueryEvent(...)`
- `onQuery(...)`
- `handlePromptSubmit(...)`
- 队列处理器 `useQueueProcessor(...)`

所以 REPL 初始化的本质不是“画 UI”，而是：

> 把交互层、Tool 层、权限层、查询层连成一个可持续运行的回路。

---

## 4. 用户提交输入后的第一段时序

用户提交输入后，通常不是直接调用 `query()`，而是先经过输入处理层。

### 4.1 入口：`handlePromptSubmit(...)`

关键位置：

- [REPL.tsx](/D:/git/claude-code/src/screens/REPL.tsx)
- [handlePromptSubmit.js 对应入口引用](/D:/git/claude-code/src/screens/REPL.tsx)

REPL 在 `onSubmit` / 队列执行时，会调用 `handlePromptSubmit(...)`。

它要解决的不是“调模型”，而是：

- 这是普通 prompt，还是 slash command
- 当前是否在 loading
- 是否要排队执行
- 是否是 remote mode
- 是否有粘贴内容引用需要展开
- 是否要先执行即时命令

所以你可以把 `handlePromptSubmit(...)` 理解成：

> 用户输入进入 query loop 之前的“交通分流层”。

### 4.2 非交互命令不会直接进入模型

比如一些 slash command，会先在本地执行自己的逻辑。

只有真正需要进入模型一轮推理的输入，才会继续流到 `onQuery(...)`。

---

## 5. `onQuery(...)`：REPL 到 query loop 的桥

`onQuery(...)` 是 REPL 内部很关键的一层桥接逻辑。

它会做几件事：

### 5.1 准备本轮上下文

在真正调用 `query(...)` 前，REPL 会先准备：

- `getSystemPrompt(...)`
- `getUserContext()`
- `getSystemContext()`
- `buildEffectiveSystemPrompt(...)`

也就是说，模型每次不是直接拿“历史消息”去推理，而是拿：

- 历史消息
- system prompt
- 当前项目上下文
- 当前系统上下文
- 当前 tools

一起进入本轮。

### 5.2 准备 `toolUseContext`

REPL 会把当前运行时状态打包成 `toolUseContext`，其中包含：

- 当前 tools
- 当前 commands
- 当前 mcpClients
- AppState getter / setter
- abortController
- permission context
- 一堆状态更新函数

这是 `query()` 和 Tool 运行时共享的上下文容器。

### 5.3 真正进入 `query(...)`

最后 REPL 会调用：

- `query({ messages, systemPrompt, userContext, systemContext, canUseTool, toolUseContext, ... })`

然后对 `for await ... of query(...)` 返回的每个事件逐条处理：

- assistant message
- user message
- progress
- attachment
- result
- tombstone

因此，REPL 和 `query()` 的关系是：

- REPL 负责准备输入和消费输出
- `query()` 负责执行本轮智能体循环

---

## 6. `query()` 这一轮到底做了什么

关键文件：

- [query.ts](/D:/git/claude-code/src/query.ts)

`query()` 是整个项目最核心的执行循环。

### 6.1 先整理本轮消息

在真正发请求前，`query()` 会先处理：

- `messagesForQuery`
- compact boundary 之后的消息裁剪
- tool result budget 压缩
- history snip
- microcompact
- context collapse
- autocompact

所以发送给模型的不是原始消息数组，而是“经过压缩与整理后的本轮有效上下文”。

### 6.2 发起模型请求

它会调用 API 层，把：

- `messagesForQuery`
- `systemPrompt`
- `tools`
- `thinkingConfig`
- 各种 options

发给模型。

### 6.3 流式接收 assistant 响应

流式过程中，`query()` 会持续收到 assistant 事件。

最关键的是 assistant 内容里出现的：

- 普通文本
- `tool_use`

一旦检测到 `tool_use`，`query()` 会：

- 把这些 block 收集到 `toolUseBlocks`
- 标记 `needsFollowUp = true`

这意味着本轮还没结束，还必须执行工具并把结果喂回去。

---

## 7. Tool 插入 query loop 的时序

这是最关键的一段。

### 7.1 assistant 流中发现 `tool_use`

当 `query()` 在流式输出中发现 assistant message 里带 `tool_use` 时：

1. 把 `tool_use` block 记下来
2. 如果启用了 streaming tool execution，就立刻送进 `StreamingToolExecutor`
3. 否则等流式结束后统一交给 `runTools(...)`

### 7.2 两种执行路径

#### 路径 A：流式 Tool 执行

关键文件：

- [StreamingToolExecutor.ts](/D:/git/claude-code/src/services/tools/StreamingToolExecutor.ts)

特点：

- 工具边流边执行
- 更快返回进度和结果
- 需要处理 fallback / abort / 并发状态

#### 路径 B：批量 Tool 执行

关键文件：

- [toolOrchestration.ts](/D:/git/claude-code/src/services/tools/toolOrchestration.ts)

特点：

- 先收集完整 `toolUseBlocks`
- 再统一执行
- 逻辑相对稳定、清晰

### 7.3 Tool 结果如何回灌

无论哪条路径，最终都会产出 `tool_result` 对应的消息。

这些消息会被：

- yield 回 REPL
- 同时放进 `toolResults`

随后 `query()` 会把：

- `messagesForQuery`
- `assistantMessages`
- `toolResults`

拼成下一轮的消息输入。

这一刻就完成了经典 agentic loop：

> assistant 提出工具动作 -> 系统执行 -> 结果回灌 -> assistant 再继续

---

## 8. 一轮为什么可能会递归继续

`query()` 并不是“调用一次模型就 return”。

只要满足下面任一条件，它就可能继续下一轮：

- 本轮产生了 `tool_use`
- 需要继续 stop hook
- 触发 compact / recovery / fallback
- 还有 follow-up 消息需要送回模型

所以你看到的“单次用户输入”，在内部往往是多轮小循环拼起来的。

这也是这个项目和普通聊天客户端最大的区别之一。

---

## 9. REPL 如何消费 query 的输出

REPL 调 `query()` 时使用的是：

```text
for await (const event of query(...)) {
  onQueryEvent(event)
}
```

也就是说，REPL 不关心 `query()` 的内部细节，它只关心持续收到事件并更新界面。

这些事件可能包括：

- assistant 消息
- user/tool_result 消息
- progress 消息
- attachment
- tombstone
- result 结束态

所以 REPL 和 query 的职责边界很明确：

- `query()` 负责“算”
- `REPL` 负责“显”

---

## 10. 时序图

下面是最值得记住的一张图。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Main as "main.tsx"
    participant Launcher as "launchRepl"
    participant REPL as "REPL.tsx"
    participant Submit as "handlePromptSubmit"
    participant Query as "query.ts"
    participant API as "services/api/claude.ts"
    participant ToolExec as "Tool Executor"

    User->>Main: 启动 CLI
    Main->>Main: setup / commands / agents / MCP / initialState
    Main->>Launcher: launchRepl(...)
    Launcher->>REPL: 挂载 App + REPL

    User->>REPL: 输入 prompt
    REPL->>Submit: handlePromptSubmit(...)
    Submit->>REPL: 决定是否进入查询

    REPL->>REPL: 组装 systemPrompt / userContext / systemContext / toolUseContext
    REPL->>Query: query(...)
    Query->>API: 发起模型流式请求
    API-->>Query: assistant stream

    alt 只有文本输出
        Query-->>REPL: assistant message / result
    else 出现 tool_use
        Query->>ToolExec: 执行 tool_use
        ToolExec-->>Query: tool_result
        Query-->>REPL: tool_result message
        Query->>API: 携带 tool_result 继续请求
        API-->>Query: assistant follow-up
        Query-->>REPL: assistant message / result
    end
```

---

## 11. 你后面读源码时怎么对照这份文档

推荐你按下面顺序对照：

1. 先看 [main.tsx](/D:/git/claude-code/src/main.tsx)
   - 找 `launchRepl(...)`
2. 再看 [replLauncher.tsx](/D:/git/claude-code/src/replLauncher.tsx)
   - 理解 REPL 如何挂载
3. 再看 [REPL.tsx](/D:/git/claude-code/src/screens/REPL.tsx)
   - 找 `handlePromptSubmit`
   - 找 `onQuery`
   - 找 `for await (const event of query(...))`
4. 再看 [query.ts](/D:/git/claude-code/src/query.ts)
   - 找 `messagesForQuery`
   - 找 `toolUseBlocks`
   - 找 `needsFollowUp`
   - 找 `runTools(...)` / `StreamingToolExecutor`
5. 再看 [tool-system-wiki.md](/D:/git/claude-code/docs/tools/tool-system-wiki.md)
   - 对照理解 Tool 细节

---

## 12. 最后给你的阅读建议

你后面如果卡住了，优先问自己这 3 个问题：

1. 当前控制权在谁手里？
   - `main.tsx`
   - `REPL.tsx`
   - `query.ts`
   - Tool executor

2. 当前处理的是“用户输入”还是“模型输出”？

3. 当前这一步是在“准备下一轮”，还是在“消费上一轮结果”？

只要这 3 个问题想清楚，这个项目的主链路其实没有看上去那么乱。

---

## 13. 配套文档

建议和这几份一起看：

- [project-study-wiki.md](/D:/git/claude-code/docs/project-study-wiki.md)
- [project-core-flow.md](/D:/git/claude-code/docs/project-core-flow.md)
- [tool-system-wiki.md](/D:/git/claude-code/docs/tools/tool-system-wiki.md)
