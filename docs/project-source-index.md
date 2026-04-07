# 主路径源码索引表

这份文档不是总览，也不是教程，而是一个“导航表”。

适合你在读源码时碰到这些情况：

- 我知道要找某个流程，但忘了入口在哪
- 我知道有这个能力，但不知道先看哪个文件
- 我不想在超大文件里反复搜索

使用方式很简单：

- 先根据“我想搞清楚什么”找到主题
- 再根据主题跳到对应文件
- 最后按“先看 / 再看 / 最后看”的顺序读

---

## 1. 启动入口

### 我想知道程序怎么启动

先看：

- [src/entrypoints/cli.tsx](/D:/git/claude-code/src/entrypoints/cli.tsx)

再看：

- [src/main.tsx](/D:/git/claude-code/src/main.tsx)

最后看：

- [src/replLauncher.tsx](/D:/git/claude-code/src/replLauncher.tsx)

### 你会在这里看到什么

- 快速路径分流
- 默认交互路径
- `launchRepl(...)`
- `setup(...)`
- commands / agents / MCP 的装配

---

## 2. REPL 主路径

### 我想知道用户输入后发生了什么

先看：

- [src/screens/REPL.tsx](/D:/git/claude-code/src/screens/REPL.tsx)

重点搜这些名字：

- `handlePromptSubmit`
- `onQuery`
- `useMergedTools`
- `useMergedCommands`
- `useCanUseTool`
- `for await (const event of query(...))`

配合看：

- [src/replLauncher.tsx](/D:/git/claude-code/src/replLauncher.tsx)
- [docs/project-repl-query-sequence.md](/D:/git/claude-code/docs/project-repl-query-sequence.md)

### 你会在这里看到什么

- 输入分流
- slash command 处理
- 上下文准备
- query 事件消费
- UI 状态更新

---

## 3. 单轮 Query Loop

### 我想知道 assistant 是怎么进入工具循环的

先看：

- [src/query.ts](/D:/git/claude-code/src/query.ts)

重点搜这些名字：

- `query(`
- `messagesForQuery`
- `toolUseBlocks`
- `needsFollowUp`
- `streamingToolExecutor`
- `runTools(`
- `toolResults`

再看：

- [src/QueryEngine.ts](/D:/git/claude-code/src/QueryEngine.ts)

### 你会在这里看到什么

- 模型请求前的消息整理
- compact / collapse / budget
- `tool_use` 收集
- `tool_result` 回灌
- 多轮 follow-up

---

## 4. 会话级状态

### 我想知道多轮会话怎么维护

先看：

- [src/QueryEngine.ts](/D:/git/claude-code/src/QueryEngine.ts)

重点搜这些名字：

- `submitMessage`
- `fetchSystemPromptParts`
- `processUserInput`
- `recordTranscript`
- `flushSessionStorage`

再看：

- [src/state/AppStateStore.ts](/D:/git/claude-code/src/state/AppStateStore.ts)
- [src/bootstrap/state.ts](/D:/git/claude-code/src/bootstrap/state.ts)

### 你会在这里看到什么

- 会话 messages 持续积累
- transcript 持久化
- SDK / headless 路径
- usage 和 turn 状态管理

---

## 5. Tool 系统

### 我想知道模型能调用哪些工具

先看：

- [src/Tool.ts](/D:/git/claude-code/src/Tool.ts)
- [src/tools.ts](/D:/git/claude-code/src/tools.ts)

再看：

- [docs/tools/tool-system-wiki.md](/D:/git/claude-code/docs/tools/tool-system-wiki.md)

重点搜这些名字：

- `buildTool`
- `findToolByName`
- `getAllBaseTools`
- `getTools`
- `assembleToolPool`

### 你会在这里看到什么

- Tool 抽象
- Tool 注册
- Tool 过滤
- MCP Tool 合并

---

## 6. Tool 执行器

### 我想知道 tool_use 是怎么执行的

先看：

- [src/services/tools/toolExecution.ts](/D:/git/claude-code/src/services/tools/toolExecution.ts)

再看：

- [src/services/tools/toolOrchestration.ts](/D:/git/claude-code/src/services/tools/toolOrchestration.ts)
- [src/services/tools/StreamingToolExecutor.ts](/D:/git/claude-code/src/services/tools/StreamingToolExecutor.ts)

重点搜这些名字：

- `runToolUse`
- `runTools`
- `partitionToolCalls`
- `getRemainingResults`
- `addTool`
- `processQueue`

### 你会在这里看到什么

- Tool 执行入口
- 并发/串行分组
- streaming tool execution
- 中断 / fallback / synthetic error

---

## 7. 权限控制

### 我想知道 Tool 为什么不会直接执行

先看：

- [src/hooks/useCanUseTool.tsx](/D:/git/claude-code/src/hooks/useCanUseTool.tsx)

再看：

- [src/utils/permissions/permissions.ts](/D:/git/claude-code/src/utils/permissions/permissions.ts)
- [src/utils/permissions/permissionSetup.ts](/D:/git/claude-code/src/utils/permissions/permissionSetup.ts)

重点搜这些名字：

- `useCanUseTool`
- `hasPermissionsToUseTool`
- `handleCoordinatorPermission`
- `handleSwarmWorkerPermission`

### 你会在这里看到什么

- `allow / deny / ask`
- 交互式确认
- worker / coordinator 特殊路径
- classifier / hook 参与决策

---

## 8. 上下文构造

### 我想知道模型为什么能“理解当前项目”

先看：

- [src/context.ts](/D:/git/claude-code/src/context.ts)

再看：

- [src/utils/claudemd.ts](/D:/git/claude-code/src/utils/claudemd.ts)

重点搜这些名字：

- `getSystemContext`
- `getUserContext`
- `getGitStatus`
- `getClaudeMds`

### 你会在这里看到什么

- git status 注入
- `CLAUDE.md` 读取
- memory 文件注入
- 当前日期上下文

---

## 9. System Prompt

### 我想知道 system prompt 是怎么拼出来的

先看：

- [src/constants/prompts.js](/D:/git/claude-code/src/constants/prompts.js)

再看：

- [src/utils/systemPrompt.ts](/D:/git/claude-code/src/utils/systemPrompt.ts)
- [src/utils/queryContext.ts](/D:/git/claude-code/src/utils/queryContext.ts)

重点搜这些名字：

- `getSystemPrompt`
- `buildEffectiveSystemPrompt`
- `fetchSystemPromptParts`

### 你会在这里看到什么

- 默认系统提示词
- 追加 prompt 的方式
- Agent / REPL / SDK 的 prompt 拼接入口

---

## 10. API 调用层

### 我想知道请求模型时到底发了什么

先看：

- [src/services/api/claude.ts](/D:/git/claude-code/src/services/api/claude.ts)

再看：

- [src/services/api/client.ts](/D:/git/claude-code/src/services/api/client.ts)

重点搜这些名字：

- `queryModel`
- `toolToAPISchema`
- `normalizeMessagesForAPI`
- `withRetry`
- `BetaRawMessageStreamEvent`

### 你会在这里看到什么

- 请求参数拼装
- tools 转 schema
- stream 事件处理
- usage / cost / retry

---

## 11. 多 Provider 支持

### 我想知道 OpenAI / Gemini 是怎么兼容进来的

先看：

- [src/utils/model/providers.ts](/D:/git/claude-code/src/utils/model/providers.ts)

再看：

- [src/services/api/openai/index.ts](/D:/git/claude-code/src/services/api/openai/index.ts)
- [src/services/api/gemini/index.ts](/D:/git/claude-code/src/services/api/gemini/index.ts)
- [src/services/api/grok/index.ts](/D:/git/claude-code/src/services/api/grok/index.ts)

### 你会在这里看到什么

- provider 识别
- messages / tools 转换
- stream adapter

---

## 12. MCP 主路径

### 我想知道 MCP 是怎么并进来的

先看：

- [src/services/mcp/client.js](/D:/git/claude-code/src/services/mcp/client.js)
- [src/services/mcp/config.js](/D:/git/claude-code/src/services/mcp/config.js)

再看：

- [src/tools/ListMcpResourcesTool/ListMcpResourcesTool.js](/D:/git/claude-code/src/tools/ListMcpResourcesTool/ListMcpResourcesTool.js)
- [src/tools/ReadMcpResourceTool/ReadMcpResourceTool.js](/D:/git/claude-code/src/tools/ReadMcpResourceTool/ReadMcpResourceTool.js)

在 `main.tsx` 里重点找：

- `getMcpToolsCommandsAndResources`

### 你会在这里看到什么

- MCP 配置读取
- MCP 连接建立
- MCP tools / commands / resources 注入

---

## 13. AgentTool 主路径

### 我想知道子 Agent 是怎么启动的

先看：

- [src/tools/AgentTool/AgentTool.tsx](/D:/git/claude-code/src/tools/AgentTool/AgentTool.tsx)

再看：

- [src/tools/AgentTool/runAgent.ts](/D:/git/claude-code/src/tools/AgentTool/runAgent.ts)
- [src/tools/AgentTool/loadAgentsDir.ts](/D:/git/claude-code/src/tools/AgentTool/loadAgentsDir.ts)
- [src/tools/AgentTool/agentToolUtils.ts](/D:/git/claude-code/src/tools/AgentTool/agentToolUtils.ts)

重点搜这些名字：

- `assembleToolPool`
- `runAgent`
- `spawnTeammate`
- `createAgentWorktree`

### 你会在这里看到什么

- 子 agent 参数解析
- agent definitions 加载
- worktree / background / remote agent
- 子 agent 生命周期

---

## 14. Bridge / Remote

### 我想知道远程控制主链路

先看：

- [src/bridge/bridgeMain.ts](/D:/git/claude-code/src/bridge/bridgeMain.ts)
- [src/bridge/remoteBridgeCore.ts](/D:/git/claude-code/src/bridge/remoteBridgeCore.ts)

再看：

- [src/bridge/replBridge.ts](/D:/git/claude-code/src/bridge/replBridge.ts)
- [src/bridge/sessionRunner.ts](/D:/git/claude-code/src/bridge/sessionRunner.ts)

在入口文件里重点找：

- `remote-control`
- `bridge`

### 你会在这里看到什么

- bridge 模式入口
- 会话转发
- 远程 REPL 桥接

---

## 15. Daemon / Background Session

### 我想知道后台运行和长生命周期进程

先看：

- [src/daemon/main.ts](/D:/git/claude-code/src/daemon/main.ts)
- [src/daemon/workerRegistry.ts](/D:/git/claude-code/src/daemon/workerRegistry.ts)

再看：

- [src/cli/bg.ts](/D:/git/claude-code/src/cli/bg.ts)

### 你会在这里看到什么

- daemon worker 入口
- supervisor / worker 结构
- 后台 session 管理

---

## 16. Voice / Computer Use

### 我想按专题看高级扩展能力

Voice 先看：

- [src/voice/voiceModeEnabled.ts](/D:/git/claude-code/src/voice/voiceModeEnabled.ts)
- [src/hooks/useVoiceIntegration.js](/D:/git/claude-code/src/hooks/useVoiceIntegration.js)

Computer Use 先看：

- [packages/@ant/computer-use-mcp/src/index.ts](/D:/git/claude-code/packages/@ant/computer-use-mcp/src/index.ts)
- [packages/@ant/computer-use-input/src/index.ts](/D:/git/claude-code/packages/@ant/computer-use-input/src/index.ts)

Chrome MCP 先看：

- [packages/@ant/claude-for-chrome-mcp/src/index.ts](/D:/git/claude-code/packages/@ant/claude-for-chrome-mcp/src/index.ts)

---

## 17. 如果你只想快速定位函数，记住这几组关键词

### 启动

- `main(`
- `launchRepl`
- `setup(`

### 查询

- `query(`
- `onQuery`
- `handlePromptSubmit`

### 工具

- `buildTool`
- `getTools`
- `runTools`
- `runToolUse`

### 权限

- `useCanUseTool`
- `hasPermissionsToUseTool`

### 上下文

- `getSystemContext`
- `getUserContext`
- `getSystemPrompt`

### MCP

- `getMcpToolsCommandsAndResources`

### Agent

- `AgentTool`
- `runAgent`

---

## 18. 最后给你的使用建议

以后你读这个仓库时，可以把这份文档当目录索引，而不是正文。

最推荐的用法是：

1. 先带着问题来
2. 在这里找到入口文件
3. 只追 1 条调用链
4. 不要一次跳 4 个专题

这个项目最怕的不是“难”，而是“容易在大文件和多分支里丢失主线”。

所以索引表的作用就是：

> 帮你每次都快速回到主线。

---

## 19. 配套文档

- [project-study-wiki.md](/D:/git/claude-code/docs/project-study-wiki.md)
- [project-core-flow.md](/D:/git/claude-code/docs/project-core-flow.md)
- [project-repl-query-sequence.md](/D:/git/claude-code/docs/project-repl-query-sequence.md)
- [tool-system-wiki.md](/D:/git/claude-code/docs/tools/tool-system-wiki.md)
- [project-study-roadmap-7days.md](/D:/git/claude-code/docs/project-study-roadmap-7days.md)
