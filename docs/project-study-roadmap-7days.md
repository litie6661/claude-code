# 新手读源码路线图（7 天版）

这份文档适合你现在这个阶段：

- 已经拿到项目代码
- 也有了几份总览型文档
- 接下来想按天推进，不想被大仓库一下压垮

这份路线图的目标不是“7 天读完项目”，而是：

> 用 7 天把这个项目最关键的主路径、能力边界和工程特点稳定建立起来。

---

## 0. 使用方式

建议你每天做 3 件事：

1. 读指定文件
2. 回答当天的问题
3. 写一个很小的总结

每天最好控制在：

- `60~120` 分钟

不要试图一次读太多。这个项目不适合猛攻，适合按主链路一点点吃透。

---

## Day 1：先建立项目地图

### 今日目标

先知道这个项目“是什么”，不要急着钻代码细节。

### 先看这些文档

- [project-study-wiki.md](/D:/git/claude-code/docs/project-study-wiki.md)
- [project-core-flow.md](/D:/git/claude-code/docs/project-core-flow.md)

### 再看这些文件

- [package.json](/D:/git/claude-code/package.json)
- [build.ts](/D:/git/claude-code/build.ts)
- [scripts/dev.ts](/D:/git/claude-code/scripts/dev.ts)

### 你今天要搞清楚的问题

- 这个项目是运行在什么技术栈上的
- 开发模式和构建模式分别怎么启动
- 它更像“聊天 CLI”还是“终端智能体运行时”

### 今天的最小产出

写 5 句话总结：

1. 这个项目的定位
2. 运行时技术栈
3. 入口文件
4. 开发启动方式
5. 你目前最感兴趣的一个模块

---

## Day 2：打通启动主路径

### 今日目标

搞清楚程序从启动到进入 REPL 的过程。

### 今天重点看

- [src/entrypoints/cli.tsx](/D:/git/claude-code/src/entrypoints/cli.tsx)
- [src/main.tsx](/D:/git/claude-code/src/main.tsx)
- [src/replLauncher.tsx](/D:/git/claude-code/src/replLauncher.tsx)

### 阅读方式

不要试图精读 `main.tsx` 全部细节，只抓这几个点：

- 快速路径有哪些
- 默认路径怎么落到 `main.tsx`
- `main.tsx` 在进入 REPL 前做了哪些准备
- `launchRepl(...)` 什么时候被调用

### 你今天要搞清楚的问题

- 为什么项目需要 `cli.tsx` 和 `main.tsx` 两层入口
- `setup()`、`commands`、`agents`、`MCP` 大概在哪个阶段进来
- REPL 启动前，运行时已经准备了哪些东西

### 今天的最小产出

自己画一个很小的启动链路：

```text
cli.tsx -> main.tsx -> launchRepl -> REPL
```

然后在每个箭头旁边写一句说明。

---

## Day 3：理解 REPL 是怎么接查询的

### 今日目标

搞清楚用户输入之后，REPL 怎么把请求送进模型循环。

### 今天重点看

- [project-repl-query-sequence.md](/D:/git/claude-code/docs/project-repl-query-sequence.md)
- [src/screens/REPL.tsx](/D:/git/claude-code/src/screens/REPL.tsx)

### 阅读时只抓这几个函数/概念

- `useMergedTools(...)`
- `useMergedCommands(...)`
- `useCanUseTool(...)`
- `handlePromptSubmit(...)`
- `onQuery(...)`
- `for await (const event of query(...))`

### 你今天要搞清楚的问题

- 用户输入为什么不会直接进入 `query()`
- `handlePromptSubmit(...)` 做了什么分流
- REPL 在调 `query()` 前准备了哪些上下文
- REPL 和 `query()` 的职责边界是什么

### 今天的最小产出

用 8~10 行字描述：

- 当用户在终端输入一句话之后，REPL 内部先后发生了什么

---

## Day 4：吃透单轮 query loop

### 今日目标

理解这个项目最核心的一轮执行逻辑。

### 今天重点看

- [src/query.ts](/D:/git/claude-code/src/query.ts)

### 阅读方式

今天只看主链路，不要纠结所有 compact / fallback 细节。

优先关注这些变量和概念：

- `messagesForQuery`
- `toolUseBlocks`
- `needsFollowUp`
- `streamingToolExecutor`
- `runTools(...)`
- `toolResults`

### 你今天要搞清楚的问题

- 发送给模型的消息是怎么整理出来的
- assistant 的 `tool_use` 是在哪一步被识别出来的
- Tool 结果为什么还能再回到下一轮模型输入里
- 为什么一次用户输入内部可能会跑多轮

### 今天的最小产出

自己写一版伪时序：

```text
准备消息 -> 调模型 -> 收 assistant -> 发现 tool_use -> 执行 tool -> 回灌 tool_result -> 再调模型
```

---

## Day 5：理解 Tool 系统

### 今日目标

搞清楚模型“能做什么”以及 Tool 是怎么被执行的。

### 今天重点看

- [tool-system-wiki.md](/D:/git/claude-code/docs/tools/tool-system-wiki.md)
- [src/Tool.ts](/D:/git/claude-code/src/Tool.ts)
- [src/tools.ts](/D:/git/claude-code/src/tools.ts)
- [src/services/tools/toolOrchestration.ts](/D:/git/claude-code/src/services/tools/toolOrchestration.ts)
- [src/services/tools/StreamingToolExecutor.ts](/D:/git/claude-code/src/services/tools/StreamingToolExecutor.ts)

### 你今天要搞清楚的问题

- Tool 是怎么定义出来的
- Tool 是怎么注册进系统的
- Tool 是怎么从 assistant 的 `tool_use` 变成真正执行的
- 为什么有并发安全 Tool 和非并发安全 Tool

### 今天的最小产出

列 3 个你认为最关键的 Tool，并写一句它们各自代表什么：

- `BashTool`
- `FileReadTool`
- `AgentTool`

---

## Day 6：理解上下文、权限、Provider

### 今日目标

搞清楚模型为什么“看起来懂当前项目”，以及 Tool 为什么不是随便执行。

### 今天重点看

- [src/context.ts](/D:/git/claude-code/src/context.ts)
- [src/hooks/useCanUseTool.tsx](/D:/git/claude-code/src/hooks/useCanUseTool.tsx)
- [src/services/api/claude.ts](/D:/git/claude-code/src/services/api/claude.ts)

### 今天重点理解 3 件事

#### 1. 上下文是怎么进来的

看：

- `getSystemContext()`
- `getUserContext()`

#### 2. Tool 权限是怎么挡住风险的

看：

- `useCanUseTool(...)`

#### 3. 模型请求是怎么被组织出来的

看：

- `claude.ts` 里怎么处理 messages / tools / headers / stream

### 你今天要搞清楚的问题

- `CLAUDE.md` 为什么重要
- git status 为什么会被注入上下文
- Tool 权限为什么必须单独一层处理
- API 层和 query 层的边界在哪里

### 今天的最小产出

分别用一句话总结：

- 上下文层做什么
- 权限层做什么
- API 层做什么

---

## Day 7：做第一次整体复盘

### 今日目标

把前 6 天的理解串起来，形成你自己的项目认知框架。

### 今天建议复读的材料

- [project-study-wiki.md](/D:/git/claude-code/docs/project-study-wiki.md)
- [project-core-flow.md](/D:/git/claude-code/docs/project-core-flow.md)
- [project-repl-query-sequence.md](/D:/git/claude-code/docs/project-repl-query-sequence.md)
- [tool-system-wiki.md](/D:/git/claude-code/docs/tools/tool-system-wiki.md)

### 今天你要回答的 5 个问题

1. 这个项目的主路径是什么
2. 哪 5 个文件最值得继续深读
3. Tool 系统为什么是项目核心
4. 这个项目最大的优点是什么
5. 这个项目最大的学习难点是什么

### 今天的最小产出

写一版你自己的“项目一句话总结”。

建议模板：

> 这是一个基于 `___` 的 `___`，它通过 `___` 把模型、工具、上下文和终端交互串成一个持续运行的 agent 系统。

---

## 8. 7 天之后你该怎么继续

7 天后，不建议继续平均用力，而应该选专题。

### 路线 A：继续深挖主路径

适合你如果还想把主链路吃得更扎实：

- 精读 `main.tsx`
- 精读 `REPL.tsx`
- 精读 `query.ts`

### 路线 B：专项读 Tool 系统

适合你如果想往 agent runtime / coding assistant 能力层深入：

- `BashTool`
- `FileReadTool`
- `FileEditTool`
- `AgentTool`

### 路线 C：专题扩展

适合你如果想研究“平台能力”：

- `bridge/`
- `daemon/`
- `voice/`
- `packages/@ant/*`

---

## 9. 学习时的 4 个建议

### 1. 不要一开始就读所有目录

主链路优先，支线能力后看。

### 2. 遇到大文件，先抓函数关系，不要逐行抠

像 `main.tsx`、`REPL.tsx`、`query.ts` 都应该先抓“职责边界”和“控制流”。

### 3. 看到 feature flag 要提高警惕

很多逻辑不是默认启用的，先确认它是不是当前主路径的一部分。

### 4. 每天都要自己输出一句话总结

只输入不输出，很容易觉得“看懂了”，但其实没有建立稳定认知。

---

## 10. 建议搭配使用的文档

- [project-study-wiki.md](/D:/git/claude-code/docs/project-study-wiki.md)
- [project-core-flow.md](/D:/git/claude-code/docs/project-core-flow.md)
- [project-repl-query-sequence.md](/D:/git/claude-code/docs/project-repl-query-sequence.md)
- [tool-system-wiki.md](/D:/git/claude-code/docs/tools/tool-system-wiki.md)

如果你后面还继续学，我建议下一步可以补：

- `Agent / MCP / Bridge 三大专题对比笔记`
- `主路径源码索引表（按函数名导航）`
