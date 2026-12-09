# 实践课2：组织建仓与源码分析

**撰写人员：** 邓珊　｜　**GitHub 登录名：** `shan18374533`

## 1. 实践目的

通过小组 Fork 仓库获取 Pi Agent 源码，了解 Monorepo 的工程组织方式，阅读各子模块的说明、构建配置和源码目录，分析模块的职责、构建顺序及直接依赖关系，为后续团队开发和源码维护打好基础。

## 2. 源码获取与版本确认

### 2.1 实践环境

| 项目               | 内容                                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------------- |
| 操作系统及终端          | Windows，PowerShell                                                                                        |
| 课程源仓库            | [hunnuOpenSourceSoftware2026/pi-hunnu-2026](https://github.com/hunnuOpenSourceSoftware2026/pi-hunnu-2026) |
| 小组提供的 Fork 仓库    | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026)                               |
| 实际 Clone 地址      | `https://github.com/liushuchang1/pi-hunnu-2026.git`                                                       |
| 本地源码路径           | `D:\PiPractice2\pi-hunnu-2026`                                                                            |
| 当前分支             | `main`                                                                                                    |
| 本地完整 Commit      | `e882a42a6f6f5793922d4803384f80d2429ceba4`                                                                |
| 根包名称及版本          | `pi-monorepo`，`0.0.3`                                                                                     |
| 子模块版本            | `1.5.2`                                                                                                   |
| 工程声明的 Node.js 要求 | `>=22.19.0`                                                                                               |
| 主要构建工具           | npm workspaces、TypeScript（根目录声明版本 `7.0.2`）                                                                |

### 2.2 小组仓库与源码下载

小组提供的仓库为课程仓库的 Fork，仓库页面显示默认分支为 `main`，并标明原始课程仓库。

![图2-1 小组提供的 Fork 仓库](assets/02-source-analysis/S0-fork-repository.jpg)

在 PowerShell 中建立全英文实验目录，配置 Git 网络连接参数，采用 HTTP/1.1 和浅克隆方式下载小组仓库的 `main` 分支源码，减少历史记录的下载量，完成本地源码环境的准备。

```powershell
cd D:\PiPractice2
git config --global http.sslBackend openssl
git config --global http.version HTTP/1.1
git clone --depth 1 --single-branch --branch main https://github.com/liushuchang1/pi-hunnu-2026.git
cd pi-hunnu-2026
```

### 2.3 检查源码来源及版本

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

本地终端显示源码目录为 `D:\PiPractice2\pi-hunnu-2026`，`origin` 的 fetch 和 push 地址均指向 `liushuchang1/pi-hunnu-2026`，当前分支为 `main`，完整提交编号为 `e882a42a6f6f5793922d4803384f80d2429ceba4`。

![图2-2 本地仓库来源、分支及提交版本](assets/02-source-analysis/S1-local-repository.png)

### 2.4 源码目录结构

```powershell
Get-ChildItem -Name
Get-ChildItem .\packages -Directory -Name
```

项目采用 Monorepo 组织方式。根目录中的 `packages/` 保存多个独立模块，`apps/` 保存应用工程，`scripts/` 保存构建及检查脚本，`docs/` 保存文档。根目录的 `package.json` 声明工作区和统一命令，`package-lock.json` 记录依赖解析结果，`tsconfig.base.json` 提供公共 TypeScript 编译选项。

![图2-3 项目根目录及 packages 子目录](assets/02-source-analysis/S2-source-structure.png)

本地版本的 `packages/` 共包含 12 个目录，其中 11 个模块由根目录 `build` 脚本依次构建，额外的 `evals` 模块用于评估测试。

## 3. 构建方式与构建顺序

### 3.1 根目录构建配置

阅读根目录 `package.json` 中的 `workspaces` 与 `scripts.build`，可见项目将 `packages/*`、`apps/*` 以及部分示例项目纳入工作区，并通过一条串联命令按指定顺序构建核心模块。

实际 `scripts.build` 为：

```sh
cd packages/telemetry && npm run build && cd ../schema && npm run build && cd ../chord && npm run build && cd ../tui && npm run build && cd ../codemode && npm run build && cd ../mcp && npm run build && cd ../ai && npm run build && cd ../durable && npm run build && cd ../env && npm run build && cd ../agent && npm run build && cd ../coding-agent && npm run build
```

按照该命令，构建顺序为：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

命令通过 `&&` 连接各步骤，前一个模块构建成功才会继续执行下一步。根目录也提供 `build:offline`，其整体顺序与 `build` 一致，但在 `ai` 模块使用 `npm run build:offline`，不执行模型目录重新生成步骤。

### 3.2 子模块构建配置

多数子模块的 `build` 为：

```sh
tsc -p tsconfig.build.json
```

各模块的 `tsconfig.build.json` 继承根目录的 `tsconfig.base.json`，设置输入目录 `src`、输出目录 `dist`，并通过 `include`、`exclude` 等确定编译范围。公共配置启用 `strict`、`declaration`、`declarationMap`、`sourceMap` 等选项，因此常规构建会输出 JavaScript、类型声明及对应的映射文件。

根目录的 `tsconfig.json` 则设有 `noEmit: true`，并将多个工作区包的导入映射到源码，用于项目整体类型检查。它与各模块用于实际产出 `dist` 的 `tsconfig.build.json` 职责不同。

`ai` 和 `coding-agent` 除 TypeScript 编译外还分别执行模型数据生成及资源复制、CLI 打包等步骤。

## 4. 子模块功能与依赖分析

### 4.1 模块分析表

结合各模块的 `README.md`、`package.json`、`tsconfig.build.json` 和 `src` 目录信息，整理如下。表中列出各模块在 `dependencies` 中声明的直接内部运行依赖。

**表 4-1　Pi Agent 构建涉及的 11 个模块**

| 子模块            | 主要功能                                                                                      | build 执行过程与产物                                                                                                                                                                                              | 直接内部运行依赖                                     | 依据文件或代码位置                                                                                                                                                             |
| -------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `telemetry`    | 提供与厂商无关的遥测接口、Span 上下文传播、计数器及直方图，并提供内存实现和空操作实现；业务模块可以接入自己的观测后端。                            | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。                                                                                                                     | 无                                            | `packages/telemetry/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/index.ts`、`src/metrics.ts`、`src/memory.ts`、`src/noop.ts`                               |
| `schema`       | 提供 JSON Schema 构造器、类型推断和参数校验，支持 Draft 2020-12 与 Draft 7，将规则编译为闭包而不使用 `eval`。              | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。                                                                                                                     | 无                                            | `packages/schema/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/builders.ts`、`src/compiler.ts`、`src/validator.ts`、`src/formats/`                          |
| `chord`        | 跨进程对象运行时。以契约描述对象状态和方法，提供文档、存储、链接、插件热重载、同步及多端访问能力。                                         | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。                                                                                                                     | `schema`、`telemetry`                         | `packages/chord/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/contracts/`、`src/documents/`、`src/store/`、`src/link/`、`src/telemetry-ingest/`              |
| `tui`          | 终端界面组件库，提供差分渲染、同步输出、输入编辑、自动补全、滚动、Markdown 和终端图片显示等能力。                                     | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。 原生组件另有 `build:native:darwin`、`build:native:linux`、`build:native:win32` 脚本，不在普通 build 中。                             | 无                                            | `packages/tui/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/tui.ts`、`src/tui-main-screen.ts`、`src/tui-alt-screen.ts`、`src/components/`                   |
| `codemode`     | 在 QuickJS/WASM 沙箱中运行模型编写的 JavaScript，仅开放注入工具等受控接口；脚本可组合多次工具调用，减少中间结果进入模型上下文。              | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。 构建配置还纳入 `src/cloudflare-modules.d.ts`。                                                                              | 无                                            | `packages/codemode/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/runtime/`、`src/wasm.ts`、`src/portable.ts`、`src/cloudflare.ts`                           |
| `mcp`          | 独立的 Model Context Protocol 客户端，负责连接、初始化、工具发现与调用、请求关联及取消，支持 stdio 和 Streamable HTTP 等传输方式。 | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。                                                                                                                     | 无                                            | `packages/mcp/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/client.ts`、`src/protocol/`、`src/transports/`、`src/oauth/`                                    |
| `ai`           | 统一不同模型服务商的调用接口，负责模型目录、服务商与认证配置、流式响应、工具参数校验、用量和成本统计。                                       | `npm run generate-models && npm run build:offline`：先执行 `node catalog/generate.ts --strict` 生成模型相关数据，再检查模型数据、执行 TypeScript 编译，并清理及复制 `src/providers/data` 到 `dist/providers/data`。生成 JS、声明文件及服务商数据资源。       | `schema`、`telemetry`                         | `packages/ai/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/models.ts`、`src/providers/`、`src/api/`、`src/models.generated.ts`、`src/telemetry.ts`           |
| `durable`      | 可持久化的智能体运行时，将对话、模型调用、工具调用、任务及文档状态写入存储；进程中断后可依据持久化状态恢复执行。                                  | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。 构建配置引用 chord、ai 的声明文件，并纳入 `src/images/photon-wasm.d.ts`。                                                            | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `packages/durable/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/harness/`、`src/session/`、`src/storage/`、`src/tasks.ts`、`src/codemode/`                   |
| `env`          | 提供面向 Pi Durable 的远程执行环境，通过连接访问远端守护进程，执行文件操作和命令；支持通过 SSH 建立远端环境。                           | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。 另有 `build:daemon` 调用 Cargo 编译 Rust 守护进程，普通 build 不会执行它。                                                             | `chord`、`durable`                            | `packages/env/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/remote-env.ts`、`src/connection.ts`、`src/ssh.ts`、`src/process.ts`                             |
| `agent`        | 实现有状态的 Agent 与工具调用循环，管理对话上下文、消息转换、工具执行、工具结果和流式事件，并通过 `ai` 访问模型。                           | `tsc -p tsconfig.build.json`，将 `src/` 中的 TypeScript 编译到 `dist/`，生成 JS、`.d.ts` 声明和映射文件。                                                                                                                     | `ai`、`schema`                                | `packages/agent/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/agent.ts`、`src/agent-loop.ts`、`src/types.ts`、`src/stream-fn.ts`                            |
| `coding-agent` | 面向用户的编程智能体 CLI，集成模型访问、Agent 循环、终端交互、MCP、代码沙箱、会话管理以及 read、bash、edit、write 等工具，并支持扩展及技能。    | 先运行 `build:unbundled`：编译 TS、设置 `dist/cli.js` 和 `dist/rpc-entry.js` 的可执行属性并复制主题、图片、HTML 导出等资源；再调用 `scripts/build-coding-agent-bundle.mjs` 打包。`bin.pi` 指向 `dist/bundle/cli.js`；可执行二进制由另设的 `build:binary` 生成。 | `agent`、`ai`、`codemode`、`mcp`、`tui`          | `packages/coding-agent/` 下的 `README.md`、`package.json`、`tsconfig.build.json`；`src/cli.ts`、`src/main.ts`、`src/core/`、`src/modes/`、`src/extensions/`、`src/rpc-entry.ts` |

### 4.2 补充模块 evals

除指导书列出的 11 个构建模块外，本地源码还包含 `packages/evals`，用于 Pi 编程智能体的行为评估，包括主机测试、文档审计及有无文档的对照评估。它的 `package.json` 没有 `build` 命令，提供 `eval`、`eval:host`、`eval:audit`、`eval:docs` 等脚本。

其内部开发依赖为 `ai` 和 `coding-agent`，分别用于模型访问与编程智能体评估。主要依据为 `packages/evals/README.md`、`package.json`、`src/cli.ts`、`src/harness.ts`、`src/plan.ts` 和 `src/report.ts`。因此它不属于根目录 `build` 的 11 个模块，但在关系图中用虚线单独标注。

### 4.3 模块层级与依赖关系图

![图4-1 Pi Agent 模块层级与直接依赖关系](assets/02-source-analysis/module-dependencies.svg)

**图例：** 实线表示 `dependencies` 中的直接内部运行依赖，虚线表示 `devDependencies` 中的内部开发依赖。箭头统一为“使用方 → 被依赖方”。可编辑图源：[Mermaid 源文件](assets/02-source-analysis/module-dependencies.mmd)；[Graphviz DOT 源文件](assets/02-source-analysis/module-dependencies.dot)。

层级以运行依赖的最长路径为依据：无内部运行依赖的模块归为第一层，其余模块层级取所有直接依赖中的最高层级加一。

| 层级          | 模块                                          | 划分依据                                                             |
| ----------- | ------------------------------------------- | ---------------------------------------------------------------- |
| L1 基础层      | `telemetry`、`schema`、`tui`、`codemode`、`mcp` | 无内部运行依赖，提供相对独立的遥测、校验、终端界面、沙箱和协议客户端能力。                            |
| L2 通用服务层    | `chord`、`ai`                                | 使用基础层的 `schema` 和 `telemetry`，分别负责跨进程对象运行时和统一模型访问。               |
| L3 智能体运行层   | `durable`、`agent`                           | 在模型访问等基础上实现持久化智能体或通用有状态智能体。                                      |
| L4 集成与远程执行层 | `env`、`coding-agent`                        | `env` 对接 durable 的远程环境；`coding-agent` 集成 agent、ai 和终端工具等面向用户的能力。 |
| 独立评估模块      | `evals`                                     | 不参与常规构建，仅通过开发依赖使用 `ai`、`coding-agent` 进行评估。                      |

本版本共核对出 18 条直接内部运行依赖，另有 2 条评估模块内部开发依赖。

`durable` 和 `agent` 同属智能体运行层，两者没有直接依赖关系；`env` 与 `coding-agent` 分别面向远程执行和编程交互，体现了同一 Monorepo 下不同功能分支的模块化设计。

## 5. 原理理解

### 5.1 根目录与子模块中的 npm run build 分别读取什么配置、执行什么工作？

npm 在当前目录读取相应的 `package.json`，查找 `scripts.build` 并执行。

根目录的 `build` 主要承担构建调度职责：依次进入各个子模块执行该模块的 `npm run build`，并在中途发生错误时停止后续构建。根目录命令本身不直接将整个仓库编译到一个统一的 `dist`。

进入子模块后，npm 读取子模块自己的 `package.json`。多数模块通过 `tsc -p tsconfig.build.json` 读取自身的构建配置，再继承根目录的 `tsconfig.base.json`，将 TypeScript 源码编译为可运行的 JavaScript 并生成类型声明文件。`ai` 需要先生成和校验模型数据，再编译和复制数据；`coding-agent` 还需要复制资源并打包 CLI。因此不同模块虽共享基础编译选项，具体构建步骤和产物仍可能不同。

### 5.2 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

在本仓库的 11 模块构建顺序中，每一个被声明的内部运行依赖都排在使用它的模块之前，符合依赖的拓扑顺序。这使后续模块能够利用前面模块已经生成的 JavaScript 及类型声明文件。

例如，`agent` 的 `tsconfig.build.json` 将 `@earendil-works/pi-ai` 映射到 `../ai/dist/index.d.ts`，因此应先构建 `ai`。`env` 的构建配置还引用 `../durable/dist/env/index.d.ts` 和 chord 的声明文件，对应其两个内部运行依赖。

但是相邻构建并不必然意味着有直接依赖。根目录脚本首先构建 `telemetry`，接着构建 `schema`，两个模块均无内部运行依赖；`tui` 与 `codemode` 也是相邻构建且互不依赖。它们的先后属于构建脚本选定的线性次序，而不是调用关系。判断模块之间是否直接依赖，应查看对应 `package.json`，并结合构建配置和源码定位。

### 5.3 选择一条涉及至少三个模块的依赖路径，说明模块如何分工

本次实践重点分析 `coding-agent`、`agent`、`ai` 和 `schema` 四个模块，其直接依赖路径如下：

```mermaid
flowchart LR
    CA["coding-agent"] --> AG["agent"]
    AG --> AI["ai"]
    AI --> SC["schema"]
```

以用户在 Pi 中提出读取项目文件并回答问题的请求为例：

1. `coding-agent` 提供命令行交互、会话组织和内置文件工具，将用户任务及可调用工具交给智能体运行层。
2. `agent` 管理上下文、消息和工具调用循环，将消息转换为模型可以理解的形式，通过配置的流式调用接口请求模型；收到工具调用后执行相应工具，将结果加入上下文，并继续需要的后续模型调用。
3. `ai` 统一不同服务商的模型调用方式，处理认证、模型选择、流式响应、用量统计等差异。在工具参数校验中，其 README 所述 `validateToolCall` 使用 pi-schema 编译规则并验证参数。
4. `schema` 提供 JSON Schema 构造、编译和校验机制，使工具参数可按照预定义约束检查类型、必填字段等内容，为上层模型调用和工具执行提供统一的数据规范。

其中 `coding-agent → agent`、`agent → ai`、`ai → schema` 均可在使用方模块的 `package.json` 的 `dependencies` 中找到。`coding-agent` 也直接依赖 `ai`，`agent` 也直接依赖 `schema`，说明实际工程不是简单的单一线性调用链，而是多个共享基础能力组合而成的依赖网络。

## 6. 实践总结

本次实践完成了 Pi Agent 源码的下载、版本确认、目录阅读与构建配置分析。通过比较根目录和各子模块的 `package.json`，明确了 Monorepo 中统一构建调度与独立模块构建之间的区别，也认识到构建顺序只能提供分析依赖的线索，不能替代对实际依赖声明的检查。

在梳理智能体执行链时，我进一步理解了 Pi 的模块化设计：编程助手负责用户交互及工具集成，Agent 负责执行循环，AI 模块封装模型访问，基础模块提供数据校验及观测能力。不同模块职责相对独立，有利于后续分工维护及功能扩展。通过对模块职责和依赖关系的梳理，我对 Pi Agent 的整体架构与构建机制有了更系统的认识，也为后续团队开发和源码维护打下了基础。

## 7. 参考依据

- 本地源码提交：`e882a42a6f6f5793922d4803384f80d2429ceba4`
- 根目录 `README.md`、`package.json`、`tsconfig.json`、`tsconfig.base.json`
- 各模块的 `README.md`、`package.json`、`tsconfig.build.json` 与源码目录
- 实践课2指导书《小组组织建仓与 Pi Agent 源码阅读》
