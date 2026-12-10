# 实践课5：Pi Agent工具调用与会话恢复

**姓名：** 邓珊　｜　**GitHub 登录名：** `shan18374533`

## 1. 实践目的

　　在实践课4完成本地构建、模型调用和 Agent 循环日志观察的基础上，通过读取交接文件、恢复旧会话与新建会话的对照实验，结合 Pi Agent 源码分析输入入口、模型请求、工具执行、上下文更新及会话持久化机制，理解单轮交互中的多次模型调用以及会话历史对后续回答的影响。

## 2. 实践环境

| 项目 | 实验配置 |
| --- | --- |
| 操作环境 | Windows PowerShell 5.1 |
| 本地工作目录 | `D:\PiPractice3-safe` |
| Pi 版本 | 1.5.2（沿用实践课4的本地构建） |
| 实验模型 | `deepseek-v4-pro` |
| 推理级别 | `high` |
| Git Commit | `e882a42a6f6f5793922d4803384f80d2429ceba4` |
| 小组代码仓库 | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026) |
| 实际启动入口 | `packages/coding-agent/dist/bundle/cli.js` |

　　本次实践沿用实践课4中添加两处观察日志后的编译产物，保持相同的项目目录、模型和工具配置。源码行号以本次本地提取结果为准，其中包含实践课4新增的日志语句。

## 3. 单轮交互与工具调用

### 3.1 创建交接文件

　　在项目根目录创建 `handoff.txt`，使用 PowerShell 随机生成标识，将待办内容和启动命令写入文件。

```powershell
cd D:\PiPractice3-safe
$tag = "river-" + (Get-Random -Minimum 100000 -Maximum 1000000)

Set-Content -Path .\handoff.txt -Encoding UTF8 -Value @(
    "待办：补充 README 的启动说明"
    "启动命令：npm run demo -- --profile $tag"
)

Get-Content .\handoff.txt
```

　　实际生成的随机标识为 `river-433552`，文件内容如下：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-433552
```

![创建交接文件及实际内容](assets/05-Pi-Agent-source-reading/S1-handoff-file.png)

### 3.2 启动本地 Pi 并读取文件

　　使用实践课4的本地编译产物启动 Pi。

```powershell
node .\packages\coding-agent\dist\bundle\cli.js --no-extensions --no-skills --no-prompt-templates --no-context-files --no-mcp
```

　　通过 `/new` 创建新会话后，输入以下指令：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

　　提问中没有提供随机标识或完整启动命令。Pi 实际调用了 `read handoff.txt`，随后原样返回待办内容和完整启动命令，与本地交接文件一致。

![单轮交互中的 read 工具调用和实际回复](assets/05-Pi-Agent-source-reading/S2-read-handoff.png)

　　截图中可见实践课4添加的两条日志：

```text
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

　　结合实际工具调用记录和 Agent 循环结构，可以分析出本轮交互包含两次模型调用：第一次生成 `read` 工具调用请求；工具执行完成后，Agent 将结果加入上下文，第二次模型调用基于更新后的上下文生成最终回答。

### 3.3 图1：单轮工具调用的代码级时序图

![图1 单轮工具调用的代码级时序图](assets/05-Pi-Agent-source-reading/tool-call-sequence.svg)

　　图1按照用户、交互与会话层、Agent 执行层、模型请求层、`read` 工具五个职责层组织。模型请求层进一步区分本地接口适配器和远程 DeepSeek 模型，展示请求和流式响应之间的边界。同一职责层中的跨文件调用通过注释标明。

### 3.4 源码功能定位

| 源码文件（相对于 `packages/`） | 关键函数或语句及行号 | 功能 |
| --- | --- | --- |
| `coding-agent/src/modes/interactive/interactive-mode.ts` | `defaultEditor.onSubmit`（3325、3516–3522行）；`getUserInput()`（4430–4441行）；`session.prompt(userInput)`（1294–1296行） | 接收编辑器输入，进入会话层 |
| `coding-agent/src/core/agent-session.ts` | `prompt()`（2175–2208行）；`_startRun()`（1956–1982行）；`this.agent.prompt(messages)`（1982行） | 准备请求消息并启动 Agent |
| `agent/src/agent.ts` | `Agent.prompt()`（382–389行）；`runPromptMessages()`（441–454行）；`createContextSnapshot()`（469–474行） | 获取上下文快照并启动执行循环 |
| `agent/src/agent-loop.ts` | `runAgentLoop()`（111–134行）；`runLoop()`（172行）；`streamAssistantResponse()`（251、391行）；`streamFunction(...)`（414–419行） | 合并历史与新消息，组织模型请求 |
| `ai/src/providers/deepseek.ts` | `deepseekProvider()`（6–14行）；`openAICompletionsApi()`（13行） | 为 DeepSeek 选择 OpenAI Chat Completions 接口适配器 |
| `ai/src/api/openai-completions.ts` | `buildParams(...)`（367–374行）；`client.chat.completions.create(...)`（385行）；`tool_calls` 解析（642行起）；`stream.push({ type: "done", ... })`（694行） | 构造请求参数、发起远程请求、处理流式响应 |
| `agent/src/agent-loop.ts` | `executeToolCalls()`（520–535行）；`prepareToolCall()`（710行起）；`executePreparedToolCall()`（826–849行）；`prepared.tool.execute(...)`（837行） | 按工具名称查找工具、准备参数并执行 |
| `coding-agent/src/core/tools/read.ts` | `createReadToolDefinition()`（229行）；`execute()`（245行）；`resolveReadPathAsync(...)`（267行）；`selectLinesFromStream(...)`（301–307行） | 解析文件路径并读取文本 |
| `agent/src/agent-loop.ts` | `createToolResultMessage()`（935–948行）；`emitToolResultMessage()`（951–953行）；`currentContext.messages.push(result)`（284行） | 封装工具结果并更新当前上下文 |
| `agent/src/agent.ts`、`coding-agent/src/core/agent-session.ts` | `processEvents()`（575–621行）；`_handleAgentEvent()`（1166行起）；`_emit()`（1102–1106行） | 转发 Agent 事件、维护状态和会话 |
| `coding-agent/src/modes/interactive/interactive-mode.ts` | `subscribeToAgent()`（3525–3528行）；`handleEvent()` 的 `message_update`（3649–3683行）、`message_end`（3685–3725行） | 更新回复组件并请求终端界面渲染 |

### 3.5 模型请求与本地文件读取

　　Agent 进入 `streamAssistantResponse()` 后，通过 `config.convertToLlm(messages)` 转换消息，再构造 `llmContext`，调用配置的 `streamFunction`。DeepSeek 提供方使用 `openAICompletionsApi()`，对应适配器通过 `buildParams()` 生成包含模型、消息等信息的请求参数，再执行：

```typescript
client.chat.completions.create(params, requestOptions).withResponse()
```

　　模型通过流式响应返回工具调用信息。本地 Agent 从助手消息中提取 `type === "toolCall"` 的内容，经过工具查找和参数准备，调用 `prepared.tool.execute(...)`。实际文件读取由本地 Pi 执行，而非由远程模型直接访问电脑上的文件系统。

　　在本版本的 `read.ts` 中，默认文件操作配置包含 `readLocalFileChunks`：

```typescript
const defaultReadOperations: ReadOperations = {
    readFile: (path) => fsReadFile(path),
    createReadStream: readLocalFileChunks,
    access: (path) => fsAccess(path, constants.R_OK),
    detectImageMimeType: detectSupportedImageMimeTypeFromFile,
};
```

　　本次读取未指定特殊行范围。根据默认文件操作配置及 `isStreamableRange()` 的判断条件，对应的源码执行路径为 `selectLinesFromStream(ops.createReadStream(...))` 分支。`readLocalFileChunks()` 中实际打开文件并创建读取流的语句为：

```typescript
const handle = await fsOpen(path, "r");
// ...
yield* handle.createReadStream({ end, autoClose: false });
```

　　读取结束后在 `finally` 中关闭文件句柄。源码同时保留 `ops.readFile()` 的缓冲区读取分支，用于不具备流式操作或不符合流式范围条件的情况。本次普通文本读取对应默认流式分支。

### 3.6 工具结果如何影响下一次模型请求

　　工具返回的 `content` 等信息被包装为 `role: "toolResult"` 的消息。`runLoop()` 中执行以下语句，将工具结果添加到当前上下文：

```typescript
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文");
    newMessages.push(result);
}
```

　　正常读取完成后，循环继续调用 `streamAssistantResponse()`。这次模型请求所使用的消息已经包含第一次助手消息中的工具调用及对应工具结果。适配器的 `convertMessages()` 将工具结果转换为 `role: "tool"` 的接口消息，并保留 `tool_call_id`，使模型能够将实际读取内容与对应的工具调用联系起来。

　　最终文本通过 `message_update` 和 `message_end` 事件返回交互层。`interactive-mode.ts` 在 `handleEvent()` 中调用 `streamingComponent.updateContent(...)` 与 `ui.requestRender()`，将流式文本及完整回复显示在终端。

## 4. 恢复旧会话与新建会话的对照实验

### 4.1 恢复旧会话

　　A 阶段结束后退出 Pi，在相同项目目录下为原启动命令增加 `-c` 参数：

```powershell
node .\packages\coding-agent\dist\bundle\cli.js --no-extensions --no-skills --no-prompt-templates --no-context-files --no-mcp -c
```

　　恢复会话后输入：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

　　Pi 根据会话中已有的信息生成 README 启动说明草案，并正确写出完整启动命令：

```bash
npm run demo -- --profile river-433552
```

　　该回复与 A 阶段读取的交接文件内容一致，且未观察到新的工具调用，说明实验结果支持 Pi 利用恢复的会话历史完成后续任务。

![恢复旧会话后的 README 启动说明](assets/05-Pi-Agent-source-reading/S3-resume-session.png)

### 4.2 新建会话

　　输入 `/new` 后，界面显示 `New session started`。在相同工作目录、相同模型和相同推理级别下，再次输入与恢复旧会话实验完全一致的指令。

　　Pi 明确表示当前会话缺少交接单的内容和完整启动命令，无法起草对应的启动说明。截图未出现重新读取文件的工具调用记录，也没有输出猜测的启动命令。

![新建会话后的对照回复](assets/05-Pi-Agent-source-reading/S4-new-session.png)

### 4.3 实验结果对比

| 对照项目 | 恢复旧会话 | 新建会话 |
| --- | --- | --- |
| 操作方式 | `-c`（`--continue`） | `/new` |
| 模型 | `deepseek-v4-pro` | `deepseek-v4-pro` |
| 工作目录 | `D:\PiPractice3-safe` | `D:\PiPractice3-safe` |
| 输入指令 | 相同 | 相同 |
| A 阶段聊天历史 | 已恢复 | 不继承 |
| 新的工具调用 | 未观察到 | 未观察到 |
| 完整启动命令 | 正确给出 `npm run demo -- --profile river-433552` | 明确说明缺少命令 |
| 实验现象 | 符合恢复会话的预期 | 符合新建会话的预期 |

### 4.4 图2：恢复旧会话和新建会话的对照图

![图2 恢复旧会话和新建会话的对照图](assets/05-Pi-Agent-source-reading/session-recovery-comparison.svg)

　　图2以 A 阶段结束为共同起点，分别展示恢复旧会话和新建会话两条路径。旧会话保留 A 阶段用户请求、助手工具调用、工具结果和最终回复等聊天消息，新会话不包含这些历史内容。两者均可保留系统指令、工具配置等基础信息，图中重点比较聊天历史的差异。

### 4.5 会话保存与恢复的源码定位

| 源码文件（相对于 `packages/`） | 关键函数或语句及行号 | 功能 |
| --- | --- | --- |
| `coding-agent/src/core/agent-session.ts` | `_handleAgentEvent()`（1214–1233行）；`sessionManager.appendMessage(event.message)`（1232行） | 在 `message_end` 时持久化用户、助手和工具结果等消息 |
| `coding-agent/src/core/session-manager.ts` | `appendMessage()`（1222–1232行）；`_persist()`（1180–1197行） | 将消息保存为会话条目，以 JSONL 格式写入或追加 |
| `coding-agent/src/cli/args.ts` | `arg === "--continue" \|\| arg === "-c"`（111–112行） | 识别恢复会话参数 |
| `coding-agent/src/main.ts` | `createSessionManager()`（405行起）；`SessionManager.continueRecent(cwd, sessionDir)`（479–480行）；`createAgentSessionFromServices(...)`（905–916行） | 选择最近会话，并通过运行时装配创建会话 |
| `coding-agent/src/core/session-manager.ts` | `continueRecent()`（1811–1819行）；`_setSessionFile()`（1037–1057行）；`loadEntriesFromFile()`（628行起） | 找到最近会话文件，读取并恢复条目 |
| `coding-agent/src/core/session-manager.ts` | `buildSessionPath()`（390–416行）；`buildSessionProjection()`（544行起）；`buildSessionContext()`（1515–1518行） | 根据当前叶节点及父节点关系构建有效消息历史 |
| `coding-agent/src/modes/interactive/interactive-mode.ts` | `/new` 分支（3429–3432行）；`handleClearCommand()`（7117–7126行）；`runtimeHost.newSession()`（7120行） | 处理新建会话命令并更新界面 |
| `coding-agent/src/core/session-manager.ts` | `newSession()`（1065–1090行）；`fileEntries = [header]`（1079行）；`leafId = null`（1083行） | 初始化新会话标识、条目集合和会话文件路径 |
| `agent/src/agent.ts`、`agent/src/agent-loop.ts` | `createContextSnapshot()`（469–474行）；`messages: [...context.messages, ...initialMessages]`（123行） | 将当前会话中的有效历史与新输入组织为请求上下文 |

　　A 阶段中，用户消息、带工具调用的助手消息、工具结果消息和最终助手消息在 `message_end` 事件中被传递给 `SessionManager.appendMessage()`。持久化逻辑使用 JSONL 格式保存会话条目，为后续恢复提供数据基础。

　　恢复旧会话时，`-c` 被解析为 `continue = true`，`main.ts` 通过 `SessionManager.continueRecent()` 选择当前工作目录对应的最近会话文件。随后，`_setSessionFile()` 调用 `loadEntriesFromFile()` 读取会话条目，`buildSessionContext()` 根据会话树的有效路径构建消息上下文。启动过程将会话管理器交给运行时装配层，交互界面也可根据会话上下文重新渲染历史消息。

　　新建会话时，交互层识别 `/new` 并通过 `handleClearCommand()` 调用 `runtimeHost.newSession()`。会话管理层的 `newSession()` 初始化新的会话标识与文件路径，仅保留新会话头部、清空条目索引并将 `leafId` 设为 `null`。因此，新会话的聊天历史不包含原会话中的交接单内容。图2按照功能职责展示会话恢复与新建的主要调用路径。

　　在两次后续提问中，Agent 使用 `createContextSnapshot()` 获取当前消息状态，并在 `runAgentLoop()` 中将历史消息与本次输入合并。两次实验均要求模型仅使用当前会话中的已有信息，且实际未观察到新的工具调用。在这一条件下，恢复旧会话能够利用先前保存的消息，而新会话缺少相应历史，因此产生了不同的回答结果。

## 5. 实践总结

　　本次实践通过读取交接文件、恢复旧会话和新建会话的对照实验，将 Pi Agent 的实际运行结果与源码中的输入入口、执行循环、接口适配器、工具实现及会话管理机制对应起来。

　　单轮用户交互不等同于单次模型调用。模型产生工具调用后，本地 Agent 负责执行工具、封装结果并更新上下文，再根据新的上下文请求模型生成最终回答。通过 `read.ts` 的源码可以进一步理解，本版本的普通文本读取采用默认流式处理方式，而不是简单地将文件整体读入内存。

　　会话恢复实验表明，Pi 可以利用本地持久化的聊天历史继续之前的任务。恢复会话能够复用 A 阶段的消息和工具结果，而新建会话不会自动继承这些内容。在模型配置相同、提问一致且未观察到新工具调用的条件下，实验结果表明，会话历史的差异影响了模型对后续任务的回答。

　　结合本次源码定位，交互入口适合处理输入与显示行为，Agent 循环适合观察模型调用和工具执行过程，`read.ts` 对应文件读取功能，`session-manager.ts` 对应会话保存与恢复机制。通过按模块职责定位相关源码，可以进一步明确各功能的实现位置及调用关系，为后续源码修改与功能扩展提供依据。
