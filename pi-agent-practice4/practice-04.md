# 实践课4：Pi Agent 的模型调用与运行流程

**撰写人员：** 邓珊　｜　**GitHub 登录名：** `shan18374533`

## 1. 实践目的

　　在实践课3完成源码安装、依赖修复和编译的基础上，本次实践通过在 Agent 循环中添加两条日志，观察 Pi Agent 的模型调用、工具执行及工具结果写入上下文的过程。通过对比直接问答与读取本地文件两次实验，分析不同任务的执行路径，理解 `coding-agent`、`agent`、`ai` 与远程模型服务之间的协作关系。

## 2. 实践环境

| 项目 | 实验配置 |
| --- | --- |
| 操作环境 | Windows PowerShell 5.1 |
| 本地工作目录 | `D:\PiPractice3-safe` |
| Pi 版本 | 1.5.2 |
| 实验模型 | `deepseek-v4-pro` |
| 推理级别 | `high` |
| 小组代码仓库 | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026) |
| 源码修改文件 | `packages/agent/src/agent-loop.ts` |
| 实际启动入口 | `packages/coding-agent/dist/bundle/cli.js` |

　　本次实验沿用实践课3的独立工作区和已配置的依赖环境，不重新安装依赖。两次会话使用相同的模型和推理级别。

## 3. Agent 循环的源码修改

　　首先在项目目录下定位模型调用与工具结果写入上下文的代码。

```powershell
cd D:\PiPractice3-safe
Select-String -Path .\packages\agent\src\agent-loop.ts -Pattern 'const response = await streamFunction','currentContext.messages.push(result)' -SimpleMatch -Context 4,4
```

### 3.1 模型调用前的日志

　　在 `streamAssistantResponse` 函数中，于 `const response = await streamFunction(...)` 语句之前添加日志（修改后截图中第 412 行）。每次执行到该日志语句，表明 Agent 已到达一轮模型调用的位置，即将把准备好的模型上下文交给模型调用函数。该日志用于记录模型调用的开始，而非确认远程模型已成功返回响应。

```typescript
console.error("[P4] Agent 即将请求模型");
const response = await streamFunction(config.model, llmContext, {
    ...config,
    apiKey: resolvedApiKey,
    identity: mergeClientIdentity(DEFAULT_AGENT_IDENTITY, config.identity),
    signal,
});
```

![模型调用前的新增日志](assets/04-Pi-Agent-runtime-trace/S1-model-call-log.png)

### 3.2 工具结果写入上下文后的日志

　　在 `runLoop` 函数中，于 `currentContext.messages.push(result)` 之后、`newMessages.push(result)` 之前添加日志（修改后截图中第 285 行）。该日志位于 `for` 循环内部，每向当前上下文写入一条工具结果消息，就会打印一次。

```typescript
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文");
    newMessages.push(result);
}
```

![工具结果写入上下文后的新增日志](assets/04-Pi-Agent-runtime-trace/S2-tool-result-log.png)

### 3.3 核对源码差异

　　保存源码后，在 PowerShell 中执行：

```powershell
git diff -- packages/agent/src/agent-loop.ts
```

　　实际代码差异如下：

```diff
diff --git a/packages/agent/src/agent-loop.ts b/packages/agent/src/agent-loop.ts
index 24497b2..0169c82 100644
--- a/packages/agent/src/agent-loop.ts
+++ b/packages/agent/src/agent-loop.ts
@@ -282,6 +282,7 @@ async function runLoop(

                                 for (const result of toolResults) {
                                         currentContext.messages.push(result);
+                                        console.error("[P4] 工具结果已加入上下文");
                                         newMessages.push(result);
                                 }
                         }
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
         const resolvedApiKey =
                 (config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;

+        console.error("[P4] Agent 即将请求模型");
         const response = await streamFunction(config.model, llmContext, {
                 ...config,
                 apiKey: resolvedApiKey,
```

　　本次源码修改仅增加两条 `console.error` 日志语句，未改变原有的上下文处理、工具执行及模型调用逻辑。两处日志分别记录 Agent 到达模型调用位置和工具结果写入上下文的事件，为后续运行流程分析提供依据。

## 4. 重新编译与启动

### 4.1 重新编译源码

　　在项目根目录运行构建命令，构建完成后检查退出状态。

```powershell
cd D:\PiPractice3-safe
npm run build
$LASTEXITCODE
```

　　实际构建结束信息及退出码如下：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
PS D:\PiPractice3-safe> $LASTEXITCODE
0
```

　　构建过程中出现了 npm 对 `min-release-age`、`min-release-age-exclude` 配置的警告，但构建正常结束，退出码为 `0`，说明本次源码修改后的构建成功。

![重新编译结果、退出码和启动命令](assets/04-Pi-Agent-runtime-trace/S3-rebuild-success.png)

### 4.2 准备实验文件并检查编译产物

　　在项目根目录创建文件 `practice4.txt`，写入自定实验代号，并检查实际启动入口。

```powershell
Set-Content -Path .\practice4.txt -Value "DS-P4-2026" -Encoding ASCII
Get-Content .\practice4.txt
Test-Path .\packages\coding-agent\dist\bundle\cli.js
```

　　文件内容检查结果为 `DS-P4-2026`，启动入口的路径检查结果为 `True`，表明实验文件已按要求创建，且指定的编译产物存在。

### 4.3 启动 Pi Agent

　　指导书中的启动入口为 `packages/coding-agent/dist/cli.js`。本次沿用实践课3验证的实际构建产物 `packages/coding-agent/dist/bundle/cli.js`，使用以下命令启动本地编译的 Pi：

```powershell
node .\packages\coding-agent\dist\bundle\cli.js --no-extensions --no-skills --no-prompt-templates --no-context-files --no-mcp
```

　　启动时保留内置工具，并通过命令行参数禁用本次实验不需要的扩展、技能、提示模板、上下文文件及 MCP。完成项目目录信任确认后，Pi 成功进入交互界面，显示版本 `v1.5.2`、工作目录 `D:\PiPractice3-safe` 和模型 `deepseek-v4-pro`。启动命令见 S3，成功启动后的交互界面见 S4。

![本地编译产物启动后的交互界面](assets/04-Pi-Agent-runtime-trace/S4-agent-startup.png)

## 5. 两次会话的运行记录

### 5.1 会话 A：直接问答

　　在 Pi 启动后的新会话中输入以下指令：

> 请直接用一句话解释什么是 Git 分支。

　　截图中实际出现的日志：

```text
[P4] Agent 即将请求模型
```

　　Pi 最终回复：

> Git 分支是一条独立的提交历史线，让你能在不影响主线的情况下并行开发、试验新功能，之后再随时合并回去。

　　本次会话未调用工具，截图中可见一条模型请求日志，未出现工具结果写入上下文的日志。结合实际回复及运行记录，可判断本次会话进入一轮模型调用，模型基于当前上下文直接生成最终回复。

![会话 A 的直接问答结果及日志](assets/04-Pi-Agent-runtime-trace/S5-direct-answer.png)

### 5.2 会话 B：读取文件

　　通过 `/new` 创建独立的新会话，界面显示 `New session started`。保持与会话 A 相同的模型及推理级别，输入以下指令：

> 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。

　　指令仅提供文件名和读取要求，未直接给出实验代号。运行记录显示，Pi 调用了本地 `read` 工具读取 `practice4.txt`。

　　截图中实际可见的两条日志按显示顺序记录如下：

```text
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

　　Pi 最终回复：

> 文件中的实验代号是：DS-P4-2026

　　回复内容与本地文件中的实验代号一致。

![会话 B 的文件读取结果及日志](assets/04-Pi-Agent-runtime-trace/S6-read-file.png)

　　结合工具调用记录、最终回复及两处日志的源码位置，可以推导本次会话的执行路径：第一轮模型调用生成 `read` 工具调用请求，Agent 在本地执行工具并将结果写入上下文，随后再次请求模型以生成最终回复。按照一次工具调用后模型直接回答的执行路径，本次会话应进入两轮模型调用，对应的典型完整日志顺序为：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

　　S6 截图仅保留了上述顺序中的后两条日志，未完整显示第一轮模型请求日志。截图直接体现了工具结果写入上下文后，Agent 再次进入模型调用的过程；两轮模型调用的判断来自工具执行记录、日志及源码逻辑的综合分析，而非截图中两条模型请求日志的直接计数。

## 6. 运行流程分析

### 6.1 两次会话的对比

| 对比项目 | 会话 A：直接问答 | 会话 B：读取文件 |
| --- | --- | --- |
| 用户任务 | 解释 Git 分支 | 读取本地实验代号 |
| 模型 | `deepseek-v4-pro` | `deepseek-v4-pro` |
| 工具调用 | 无 | `read practice4.txt` |
| 截图可见的模型请求日志 | 1 条 | 1 条 |
| 截图可见的工具结果日志 | 0 条 | 1 条 |
| 进入模型调用的轮数 | 1 轮（依据运行记录判断） | 2 轮（依据执行路径推导） |
| 最终回复 | Git 分支的一句话解释 | `DS-P4-2026` |

　　会话 A 中，模型根据已有上下文直接回答问题，无须调用工具。会话 B 中，模型先生成工具调用请求，Agent 在本地执行读取操作并获取结果，再将更新后的上下文用于下一轮模型调用。与会话 A 相比，会话 B 在生成最终回复前增加了工具执行、上下文更新及再次请求模型的环节。

### 6.2 谁实际读取了文件

　　实际读取文件的是由本地 Pi Agent 执行的 `read` 工具。远程模型根据用户指令生成工具调用请求，由 Agent 调用 `read` 读取 `practice4.txt` 并获取文件内容。在本次实验中，远程模型通过工具返回的结果获取文件信息，而非直接访问本地文件系统。

### 6.3 下一轮模型请求增加了什么

　　与第一轮模型请求相比，下一轮请求的上下文增加了包含工具调用请求的模型回复，以及 `read` 返回的工具结果消息（其中包含文件内容 `DS-P4-2026`）。新增日志位于 `currentContext.messages.push(result)` 之后，表明工具结果已写入 Agent 的当前上下文。随后出现的模型请求日志表明，Agent 已再次进入模型调用环节，使模型能够依据工具返回的文件内容生成最终回复。

　　这一过程更新的是模型调用所使用的对话上下文，而非模型权重，不涉及模型训练。

### 6.4 Agent 的运行流程图

![Pi Agent 的模型调用与工具执行流程](assets/04-Pi-Agent-runtime-trace/agent-runtime-flow.svg)

　　图中，`coding-agent` 负责命令行交互和会话管理，`agent` 负责维护消息上下文、组织模型调用及工具执行循环，`ai` 提供与远程模型服务交互的接口。对于本次实验中的两类任务，若模型直接生成最终回复，则通过 `coding-agent` 将回复呈现给用户；若模型生成工具调用请求，则由本地 Agent 执行相应工具，将工具结果写入上下文，并进入下一轮模型调用。

　　图中 `[P4] Model request` 对应“Agent 即将请求模型”，`[P4] Tool result added` 对应“工具结果已加入上下文”。

## 7. 实践总结

　　本次实践在原有 Agent 循环中增加两条日志，完成了源码的重新编译、本地编译产物的启动及两次独立会话实验。会话 A 展示了无需工具的直接问答路径；会话 B 展示了工具调用、工具结果写入上下文及再次请求模型的过程。结合源码和实际运行记录，可以分析两类任务在 Agent 循环中的差异。

　　通过对照源码位置和运行日志，进一步明确了 Pi Agent 各模块的职责：远程模型负责生成回复或工具调用请求，本地 Agent 负责组织模型调用、管理上下文及执行工具，`ai` 和 `coding-agent` 分别提供模型交互接口和用户交互入口。各模块通过消息传递与上下文更新协作完成用户任务。
