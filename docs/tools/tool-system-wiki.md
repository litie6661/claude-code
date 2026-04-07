# Tool 系统 Wiki

这份文档专门讲这个项目的 Tool 系统。

如果说整个 Claude Code 项目的核心是 agentic loop，那么 Tool 系统就是这个 loop 的“行动层”。

模型是否真的能完成任务，主要取决于两件事：

- 它看到了哪些 Tool
- 它调用 Tool 时，系统如何执行、限制、并发、回灌结果

---

## 1. 一句话理解 Tool 系统

这个项目里的 Tool 系统，本质上是一个统一能力总线。

它把下面这些能力都包装成了同一种抽象：

- 读文件
- 改文件
- 写文件
- 执行 Bash / PowerShell
- 搜索代码
- 读取 MCP 资源
- 调用子 Agent
- 进入 / 退出 Plan 模式
- 管理任务、Todo、Workflow

也就是说，在模型眼里，这些不是分散的功能，而是一组统一的可调用工具。

---

## 2. Tool 系统在整体架构里的位置

主链路可以简化成：

```text
用户输入
  -> REPL / QueryEngine 整理消息与上下文
  -> tools.ts 决定当前能暴露哪些 Tool
  -> services/api/claude.ts 把 Tool schema 发给模型
  -> 模型返回 tool_use
  -> query.ts / toolOrchestration.ts / StreamingToolExecutor.ts 执行 Tool
  -> 产出 tool_result
  -> tool_result 回灌模型
  -> 模型继续推理
```

所以 Tool 系统不是“辅助模块”，而是模型能否落地执行任务的关键层。

---

## 3. Tool 的基础抽象

核心文件：

- [Tool.ts](/D:/git/claude-code/src/Tool.ts)

这个文件做了几件事：

- 定义 `Tool` 类型
- 定义 `ToolUseContext`
- 定义 `ToolPermissionContext`
- 提供 `buildTool(...)`
- 提供 `toolMatchesName(...)`
- 提供 `findToolByName(...)`

### 3.1 为什么 `Tool.ts` 很重要

因为这里定义了所有 Tool 的“公共协议”。

你可以把它理解成：

> 任何一个能力，只要想被模型调用，就必须先变成符合 `Tool` 接口的对象。

### 3.2 `buildTool(...)` 的作用

这个项目不是每个 Tool 都手写一整套完整对象，而是通常：

- Tool 作者写一个 `ToolDef`
- 再通过 `buildTool(...)` 补齐默认行为

这样做的好处是：

- 降低 Tool 定义样板代码
- 保证各 Tool 默认行为一致
- 方便统一扩展能力

### 3.3 `ToolUseContext` 的作用

`ToolUseContext` 是 Tool 执行时拿到的上下文容器。

它里面不只是简单参数，而是包含：

- 当前 commands
- 当前 tools
- 当前 mcp clients
- 当前会话状态
- 当前 permission context
- abort controller
- 文件缓存
- AppState 读写能力
- transcript / attribution / fileHistory 的更新函数

所以 Tool 并不是“孤立函数”，而是在会话运行时里执行。

---

## 4. Tool 注册入口

核心文件：

- [tools.ts](/D:/git/claude-code/src/tools.ts)

这是 Tool 系统的注册中心。

### 4.1 `getAllBaseTools()`

这是内建 Tool 的源头。

它会把系统内建能力统一列出来，比如：

- `AgentTool`
- `BashTool`
- `FileReadTool`
- `FileEditTool`
- `FileWriteTool`
- `GlobTool`
- `GrepTool`
- `WebFetchTool`
- `WebSearchTool`
- `AskUserQuestionTool`
- `SkillTool`
- `LSPTool`
- `Task*` 系列
- MCP 资源工具

同时，这里也会根据：

- `feature(...)`
- `process.env`
- 当前平台能力

决定某些 Tool 是否进入候选集合。

### 4.2 `getTools(permissionContext)`

这是当前会话“最终内建 Tool 集合”的构造函数。

它会处理：

- simple mode
- repl mode
- deny rules
- 特殊 Tool 排除
- 某些模式下隐藏 primitive tools

这说明：

> “仓库里存在某个 Tool” 不等于 “本轮会话一定能看到这个 Tool”。

### 4.3 `assembleToolPool(...)`

这个函数用来把：

- 内建 Tool
- MCP Tool

拼成一个完整 Tool 池。

它还会做：

- deny rule 过滤
- 去重
- 排序稳定化

这个点很重要，因为模型真正拿到的往往不是纯内建 Tool，而是“内建 + MCP”的组合池。

---

## 5. Tool 生命周期

一次 Tool 调用通常会经历这几个阶段。

### 5.1 暴露给模型

在请求模型前，`services/api/claude.ts` 会把 Tool 列表转成 API schema 发给模型。

也就是说，每个 Tool 都要有：

- 名称
- 描述
- 输入 schema

模型看到的是“结构化工具定义”，不是项目源码本身。

### 5.2 模型产出 `tool_use`

模型在流式响应里返回 `tool_use` block。

`query.ts` 会持续监听 assistant stream 中的 `tool_use`。

一旦发现，就会把这些 block 收集起来。

### 5.3 权限判定

在真正执行 Tool 前，会先走权限判断。

关键文件：

- [hooks/useCanUseTool.tsx](/D:/git/claude-code/src/hooks/useCanUseTool.tsx)

这个阶段会综合判断：

- 当前 permission mode
- 用户规则
- deny / allow / ask 配置
- hook / classifier / worker / coordinator 场景
- 是否需要弹权限确认 UI

它返回的不是简单布尔值，而是更细的决策：

- `allow`
- `deny`
- `ask`

所以 Tool 系统不是“发现 tool_use 就直接执行”，而是严格经过权限网关。

### 5.4 执行 Tool

关键文件：

- [services/tools/toolExecution.ts](/D:/git/claude-code/src/services/tools/toolExecution.ts)

它负责：

- 根据 tool name 找到对应 Tool 定义
- 执行输入校验
- 跑 pre/post hooks
- 记录 telemetry
- 处理异常
- 生成标准化的 `tool_result`

这层可以看作“Tool 运行时执行器”。

### 5.5 回灌 `tool_result`

Tool 执行完以后，会生成一个用户侧的 `tool_result` message。

这个 message 会被重新加入消息流，再发给模型。

这一步非常关键，因为 agentic loop 的本质就是：

- 模型提出行动
- 系统执行行动
- 系统把结果回给模型
- 模型继续推理

---

## 6. Tool 执行的两种模式

核心文件：

- [query.ts](/D:/git/claude-code/src/query.ts)
- [services/tools/toolOrchestration.ts](/D:/git/claude-code/src/services/tools/toolOrchestration.ts)
- [services/tools/StreamingToolExecutor.ts](/D:/git/claude-code/src/services/tools/StreamingToolExecutor.ts)

这个项目的 Tool 执行，不是单一模式，而是两套机制。

### 6.1 普通批处理模式：`runTools(...)`

`toolOrchestration.ts` 里的 `runTools(...)` 负责传统批处理执行。

它会做：

- 把 Tool 调用分组
- 判断哪些 Tool 可并发
- 只读 / 并发安全工具走并行
- 非并发安全工具走串行

这里的关键点是：

- 并发不是默认无脑开
- Tool 自己要通过 `isConcurrencySafe(...)` 告诉系统它是否适合并发

### 6.2 流式执行模式：`StreamingToolExecutor`

这是更高级的一套执行器。

它的特点是：

- assistant 流式返回 `tool_use` 时，Tool 可以提前开始执行
- 不必等整轮模型输出结束后再统一跑 Tool
- 结果按接收顺序缓冲和回吐
- 支持中断、fallback、并发控制和补偿结果

这套机制的价值很大：

- 降低等待时间
- 提升长任务响应体验
- 让 Tool 执行和模型流式输出更紧密耦合

但它也明显增加了复杂度。

---

## 7. 并发模型怎么理解

Tool 系统不是所有工具都能同时执行。

项目里的判断原则大致是：

- 并发安全 Tool：可以和其他并发安全 Tool 一起跑
- 非并发安全 Tool：必须独占执行

### 7.1 为什么要区分并发安全

因为不同 Tool 的副作用不同。

比如：

- 读文件、查资源，天然更适合并发
- 改文件、跑 shell、写状态，通常更危险

如果不做并发约束，会出现：

- 文件竞争
- 状态覆盖
- 输出乱序
- 用户难以理解结果

### 7.2 `StreamingToolExecutor` 怎么控并发

它内部会追踪每个 Tool 的状态：

- `queued`
- `executing`
- `completed`
- `yielded`

再根据当前执行中的 Tool 是否都是并发安全的，决定：

- 当前 queued Tool 能不能立刻启动
- 是否必须等前面的 Tool 先结束

所以它不是简单 `Promise.all`，而是一个受规则约束的执行队列。

---

## 8. 权限系统与 Tool 的关系

Tool 系统和权限系统是强耦合的。

可以把权限判定理解成 Tool 执行前的统一防火墙。

### 8.1 权限判定入口

关键文件：

- [hooks/useCanUseTool.tsx](/D:/git/claude-code/src/hooks/useCanUseTool.tsx)

这个 hook 会把一次 tool_use 的决策交给多条路径：

- 配置规则直接放行
- 配置规则直接拒绝
- ask 模式进入交互确认
- worker / coordinator 走特殊处理
- classifier / speculative check 参与自动判断

### 8.2 为什么权限系统复杂

因为这个项目不是只有一个前台 REPL。

它还支持：

- swarm worker
- coordinator
- remote / sdk
- background task

不同运行上下文里，Tool 的确认方式完全不同。

所以权限系统必须同时支持：

- 同步直接放行
- 前台 UI 弹框
- 后台自动 deny
- leader / worker 转发授权

这也是 Tool 系统难度高的一个主要来源。

---

## 9. 3 个最值得先读的 Tool

如果你后面想通过具体 Tool 来理解整个系统，我建议优先看下面 3 个。

### 9.1 `BashTool`

文件：

- [BashTool.tsx](/D:/git/claude-code/src/tools/BashTool/BashTool.tsx)

它最能体现这个项目的复杂度，因为它涉及：

- 命令解析
- 安全判断
- 权限控制
- sandbox
- 后台任务
- 输出截断与摘要
- git 操作跟踪

为什么先看它：

- 它几乎把 Tool 运行时的难点都覆盖了

### 9.2 `FileReadTool`

文件：

- [FileReadTool.ts](/D:/git/claude-code/src/tools/FileReadTool/FileReadTool.ts)

它很适合用来理解：

- Tool 输入 schema
- 路径展开
- 读取权限判断
- 大文件 / 图片 / PDF 处理
- 返回结果结构

为什么先看它：

- 逻辑相对比 BashTool 纯
- 更容易看懂 Tool 的基础形态

### 9.3 `AgentTool`

文件：

- [AgentTool.tsx](/D:/git/claude-code/src/tools/AgentTool/AgentTool.tsx)

它是最特殊的 Tool。

因为它不是简单地“做一件事”，而是：

- 启动子 Agent
- 分配上下文
- 组装子 Tool 池
- 管理 worktree / background / async / remote agent

为什么先看它：

- 它体现了这个项目从“单工具系统”升级到“多代理系统”的路径

---

## 10. MCP Tool 在 Tool 系统里的位置

MCP Tool 并不是和内建 Tool 两套完全独立的体系。

在这个项目里，它们最终会被合并进同一个 Tool 池。

关键点：

- 内建 Tool 由 `getTools(...)` 产生
- MCP Tool 来自 MCP client 连接结果
- `assembleToolPool(...)` 负责合并两者
- deny rule 对 MCP Tool 同样生效

所以从模型视角看：

- 内建 Tool 和 MCP Tool 都是“可调用工具”
- 只是来源不同

---

## 11. Tool 系统的优点

### 11.1 抽象统一

几乎所有能力都被统一到 Tool 协议里，这让系统扩展性很好。

### 11.2 与会话运行时深度整合

Tool 不只是函数调用，而是拿到完整 `ToolUseContext`，能读写会话状态。

### 11.3 执行器设计比较成熟

从 `runTools(...)` 到 `StreamingToolExecutor`，可以看出项目不是把 Tool 当简单 RPC，而是认真处理了：

- 并发
- 中断
- fallback
- progress
- telemetry

### 11.4 权限控制比较完整

不是“工具一暴露就全能执行”，而是有完整权限判定链路。

### 11.5 支持 MCP 融合

这意味着 Tool 系统不是封闭体系，而是平台化能力接口。

---

## 12. Tool 系统的缺点

### 12.1 复杂度高

Tool 抽象虽然统一，但执行路径很长：

- 注册
- 合并
- 权限
- hooks
- telemetry
- 并发
- transcript
- 回灌

新人第一次读很容易迷路。

### 12.2 核心逻辑分散在多个文件

如果你要完整理解一次 Tool 调用，通常得同时看：

- `tools.ts`
- `Tool.ts`
- `query.ts`
- `toolOrchestration.ts`
- `StreamingToolExecutor.ts`
- `toolExecution.ts`
- 某个具体 Tool 文件

阅读成本明显不低。

### 12.3 特性分支很多

Feature Flag、环境变量、REPL mode、simple mode、worker mode、MCP mode 都会影响 Tool 可见性与行为。

这让 Tool 系统很灵活，但也会让“当前到底生效哪条逻辑”变得不直观。

### 12.4 某些 Tool 过于肥大

像 `BashTool`、`AgentTool` 这种 Tool，已经不只是单一能力实现，而像一个小子系统。

这会带来：

- 测试和修改成本上升
- 调试成本提高
- 认知门槛变高

---

## 13. 学习 Tool 系统的最佳顺序

建议按下面顺序读。

### 第一层：先看抽象

1. [Tool.ts](/D:/git/claude-code/src/Tool.ts)
2. [tools.ts](/D:/git/claude-code/src/tools.ts)

目标：

- 理解 Tool 是什么
- 理解 Tool 从哪里注册进来

### 第二层：再看执行器

1. [query.ts](/D:/git/claude-code/src/query.ts)
2. [toolOrchestration.ts](/D:/git/claude-code/src/services/tools/toolOrchestration.ts)
3. [StreamingToolExecutor.ts](/D:/git/claude-code/src/services/tools/StreamingToolExecutor.ts)
4. [toolExecution.ts](/D:/git/claude-code/src/services/tools/toolExecution.ts)

目标：

- 理解 tool_use 如何变成真实执行

### 第三层：再看权限

1. [useCanUseTool.tsx](/D:/git/claude-code/src/hooks/useCanUseTool.tsx)

目标：

- 理解 Tool 为什么不是模型一叫就执行

### 第四层：最后看具体 Tool

推荐顺序：

1. [FileReadTool.ts](/D:/git/claude-code/src/tools/FileReadTool/FileReadTool.ts)
2. [BashTool.tsx](/D:/git/claude-code/src/tools/BashTool/BashTool.tsx)
3. [AgentTool.tsx](/D:/git/claude-code/src/tools/AgentTool/AgentTool.tsx)

目标：

- 把抽象、执行器和真实业务代码挂起来

---

## 14. 最后给你的判断

如果你要长期学习这个项目，Tool 系统一定要吃透。

原因很简单：

- 它决定模型的能力边界
- 它决定 agentic loop 能不能真的落地
- 它连接了上下文、权限、执行、状态、MCP、子代理这些核心模块

可以说：

> 读懂 Tool 系统，基本就读懂了这个项目一半以上的核心工程价值。

---

## 15. 建议配合阅读

建议和下面几份一起看：

- [project-study-wiki.md](/D:/git/claude-code/docs/project-study-wiki.md)
- [project-core-flow.md](/D:/git/claude-code/docs/project-core-flow.md)
- [what-are-tools.mdx](/D:/git/claude-code/docs/tools/what-are-tools.mdx)
- [task-management.mdx](/D:/git/claude-code/docs/tools/task-management.mdx)
