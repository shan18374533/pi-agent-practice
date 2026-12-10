# 实践课3：Pi Agent源码安装与编译

**撰写人员：** 邓珊　｜　**GitHub 登录名：** `shan18374533`

## 1. 实践目的

在实践课2完成源码获取与模块分析的基础上，建立 Pi Agent 的本地开发环境，理解 npm 工作区的依赖安装方式、构建脚本的执行顺序以及源码与编译产物之间的关系。通过本地启动与模型对话验证程序运行情况，并结合实际遇到的依赖安全问题，完成问题定位、独立工作区修复和重新构建。

## 2. 开发环境与源码来源

### 2.1 检查开发工具
在 Windows PowerShell 中执行：

```powershell
node --version
npm --version
git --version
```

| 工具 | 实际版本 | 用途 |
| --- | --- | --- |
| Node.js | v24.13.0 | 运行 JavaScript 程序及构建脚本 |
| npm | 11.6.2 | 安装依赖和执行项目脚本 |
| Git | 2.53.0.windows.2 | 获取源码、管理版本及工作区 |
| PowerShell | 5.1 | 执行实验命令 |

本地 Node.js 版本满足项目根配置声明的 `>=22.19.0`，同时符合指导书建议的 Node.js 24 LTS 环境，因此沿用已有开发工具。

![S1 开发环境版本检查](assets/03-source-build/S1-environment.png)

### 2.2 确认本地源码及版本
沿用实践课2下载的小组仓库，在全英文路径下检查源码来源和版本：

```powershell
cd D:\PiPractice2\pi-hunnu-2026
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

| 项目 | 实际结果 |
| --- | --- |
| 课程仓库 | [hunnuOpenSourceSoftware2026/pi-hunnu-2026](https://github.com/hunnuOpenSourceSoftware2026/pi-hunnu-2026) |
| 小组 Fork 仓库 | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026) |
| 实际 Clone 地址 | `https://github.com/liushuchang1/pi-hunnu-2026.git` |
| 原始源码目录 | `D:\PiPractice2\pi-hunnu-2026` |
| 当前分支 | `main` |
| 完整 Commit | `e882a42a6f6f5793922d4803384f80d2429ceba4` |
| 本地 Pi 版本 | `1.5.2` |

`origin` 的 fetch 和 push 地址一致，均指向小组仓库。当前源码与实践课2分析的版本一致，可直接在该目录进行依赖安装和编译。

![S2 本地路径、远端地址、分支和 Commit](assets/03-source-build/S2-local-repository.png)

## 3. 项目配置与构建依据
### 3.1 主要配置文件

结合实践课2的源码分析，梳理与本次安装、构建有关的文件。

| 文件或目录 | 作用 |
| --- | --- |
| `README.md` | Development 部分介绍依赖安装、本地构建及开发运行方式 |
| `package.json` | 声明 Node.js 版本要求、工作区、项目脚本和开发依赖 |
| `package-lock.json` | 记录依赖解析结果及锁定版本 |
| `packages/` | 保存 Monorepo 中的各个子包 |
| `packages/coding-agent/package.json` | 声明 CLI 包的构建脚本和 `bin.pi` 入口 |
| `packages/coding-agent/src/cli.ts` | 本地源码版 CLI 入口 |
| `packages/coding-agent/dist/bundle/cli.js` | 构建后的 CLI 入口 |

在根目录执行：

```powershell
npm pkg get engines.node scripts.build
```

得到 `engines.node` 为 `>=22.19.0`，并确认根目录构建脚本依次调用 11 个模块的构建命令。

![S3 Node.js 版本要求及根构建脚本](assets/03-source-build/S3-build-config.png)

### 3.2 构建脚本与执行顺序

根目录的 `scripts.build` 按以下顺序执行：

```text
telemetry → schema → chord → tui → codemode → mcp
→ ai → durable → env → agent → coding-agent
```

脚本使用 `cd` 切换至各模块目录，再通过 `npm run build` 执行对应子包的构建配置。命令之间使用 `&&` 连接，只有前一步成功，才继续执行下一步。

**Node.js 版本要求在哪里？** 根目录 `package.json` 的 `engines.node` 字段声明了项目所要求的 Node.js 版本；安装依赖时还需要考虑各个依赖包自身的版本要求。

**`npm run build` 实际从哪里读取命令？** npm 从当前项目的 `package.json` 中读取 `scripts.build`。根目录脚本负责组织构建顺序，进入各子包后，又由各子包自己的 `package.json` 决定具体编译、生成和资源复制任务。

项目采用 npm workspaces 管理多个子包，在根目录统一安装依赖并组织构建，有助于统一管理依赖声明、锁文件及工作区内部包的关联。

## 4. 安装项目依赖
### 4.1 安装命令

在原始源码根目录执行：

```powershell
npm install --ignore-scripts
```

安装结束后检查退出码和依赖目录：

```powershell
Write-Host "Install exit code: $LASTEXITCODE"
Test-Path .\node_modules
```

`npm install` 根据依赖声明和锁文件解析、下载并安装当前项目所需的库及开发工具，并建立 `node_modules`、关联本地工作区包。`--ignore-scripts` 用于跳过安装阶段自动执行的生命周期脚本，后续通过 `npm run build` 主动执行项目的构建流程。

该命令没有使用 `-g`，所以安装对象是当前项目的依赖，不会自动替换实践课1安装的全局 Pi 命令。

### 4.2 安装结果

| 检查项 | 实际结果 |
| --- | --- |
| 新安装依赖包 | 335 个 |
| 审计依赖包 | 358 个 |
| 安装时间 | 约 1 分钟 |
| 安装退出码 | `0` |
| `node_modules` 目录 | `True` |
| 初始完整依赖审计 | 6 个漏洞（5 个高危、1 个严重） |

安装过程出现 npm 配置兼容性和部分依赖弃用警告，但命令正常结束，依赖目录已生成。安全审计结果另行分析，具体排查与修复过程见第 6 节。

![S4 依赖安装结束及结果验证](assets/03-source-build/S4-dependency-install.png)

## 5. 本地编译与产物验证
### 5.1 编译原始课程源码

在 `D:\PiPractice2\pi-hunnu-2026` 下执行：

```powershell
npm run build
```

构建过程由根脚本组织各工作区依次完成编译。根据项目配置，首次构建涉及 AI 模块的模型目录数据生成；这些数据用于模型信息和能力配置，不是大模型权重。

在 CLI 模块的构建日志中可以看到 TypeScript 编译、入口文件处理和 `copy-assets` 资源复制步骤。项目不仅生成 JavaScript 程序，还需要复制终端主题、图片、HTML 导出模板等运行资源，最后生成 `dist/bundle` 目录。

### 5.2 验证构建结果

构建结束后执行：

```powershell
Write-Host "Build exit code: $LASTEXITCODE"
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

| 检查项 | 实际结果 |
| --- | --- |
| 根构建退出码 | `0` |
| Bundle 文件数量 | 84 个 |
| Bundle 大小 | 9.4 MiB |
| CLI 入口文件存在 | `True` |
| 本地构建版本 | `1.5.2` |

根构建脚本成功结束，CLI 入口存在且可以通过 Node.js 正常运行，说明本次源码构建已完成。

![S5 原始源码构建结束、退出码及版本验证](assets/03-source-build/S5-build-success.png)

源码通常位于各模块的 `src` 目录，而 `dist` 保存编译、打包后的产物。后续功能开发应修改源码，再重新构建；直接修改 `dist` 文件可能在下次构建时被覆盖。首次构建并准备好有效的模型目录数据后，也可以按项目提供的 `npm run build:offline` 命令进行后续离线构建。

## 6. 实践困难与解决过程
### 6.1 npm 配置与依赖弃用警告

在读取配置、安装依赖及构建过程中，npm 多次提示：

```text
Unknown project config "min-release-age"
Unknown project config "min-release-age-exclude"
```

这说明当前 npm 版本未识别项目配置中的相应选项。此外，安装日志中还出现 `prebuild-install` 和 `node-domexception` 的弃用提示。

安装及构建的退出码均为 `0`，依赖目录与构建产物也通过了检查，说明相关警告未阻止本次安装和编译完成。因此沿用课程项目的原有配置。

### 6.2 定位运行时依赖漏洞

在原始源码完成编译并进入 Pi 启动流程后，为进一步了解安全审计结果，执行：

```powershell
npm audit --omit=dev
npm explain cross-spawn
npm explain minimatch
npm explain ws
git status --short
```

排除开发依赖后，审计发现 3 个运行时依赖漏洞，其中 1 个严重、2 个高危。通过 `npm explain` 检查依赖来源，明确问题涉及 CLI、MCP 和 AI 等相关模块的第三方依赖。

| 依赖包 | 原安装版本 | 审计等级 | 问题类型 | 修复目标版本 |
| --- | --- | --- | --- | --- |
| `cross-spawn` | 7.0.6 | 严重 | Windows 命令及参数注入风险 | 7.1.2 |
| `minimatch` | 11.0.3 | 高危 | 模式匹配和资源消耗风险 | 11.0.12 |
| `ws` | 8.21.0 | 高危 | 内存资源耗尽风险 | 8.23.1 |

审计建议使用 `npm audit fix --force`，涉及超出原有依赖声明范围的版本更新。为保留原始课程源码及其构建环境，本次使用独立工作区进行针对性的依赖调整。

![S6-1b 原始运行时依赖审计汇总及项目启动信任提示](assets/03-source-build/S6-1b-source-trust.png)

### 6.3 建立独立工作区并修复依赖
使用 Git worktree 基于原提交建立独立实验目录：

```powershell
cd D:\PiPractice2\pi-hunnu-2026
git worktree add --detach D:\PiPractice3-safe HEAD
cd D:\PiPractice3-safe
```

该工作区基于同一个 Git 提交，但具有独立的工作目录，因此可以在本地调整依赖配置并重新构建，而不必覆盖原始实验目录。

依照审计报告提供的修复目标，调整对应工作区的依赖声明：

```powershell
npm pkg set "dependencies.cross-spawn=7.1.2" -w packages/coding-agent -w packages/mcp
npm pkg set "dependencies.minimatch=11.0.12" -w packages/coding-agent
npm pkg set "dependencies.ws=8.23.1" -w apps/p2
npm pkg set "devDependencies.ws=8.23.1" -w packages/chord
npm pkg set "overrides.ws=8.23.1"
npm install --ignore-scripts
npm audit --omit=dev
```

第一轮调整后，`cross-spawn` 和 `minimatch` 不再出现在运行时审计报告中，只剩 `ws` 的高危漏洞。

随后尝试：

```powershell
npm audit fix --ignore-scripts
npm ls ws --all
```

检查发现配置要求 `ws@8.23.1`，但根依赖树实际仍安装了 `ws@8.21.0`，npm 因版本不一致报告 `invalid` 和 `ELSPROBLEMS`。因此进一步明确安装所需版本：

```powershell
npm install ws@8.23.1 --save-exact --ignore-scripts --prefer-online
npm ls ws --all
npm audit --omit=dev
```

最终，主要运行时依赖使用 `ws@8.23.1`，`npm ls ws --all` 不再报告此前的版本不一致错误，运行时审计结果为 `found 0 vulnerabilities`。

![S7 依赖树版本核对及运行时安全审计结果](assets/03-source-build/S7-dependency-audit.png)

| 阶段 | 运行时审计结果 |
| --- | --- |
| 修复前 | 3 个漏洞：2 个高危、1 个严重 |
| 第一轮调整后 | 1 个高危漏洞 |
| 指定安装 `ws@8.23.1` 后 | 0 个已报告漏洞 |

本次依赖调整聚焦运行时安全审计，`npm audit --omit=dev` 最终报告 0 个漏洞；包含开发依赖的完整审计报告为 4 个高危漏洞，开发测试工具链的依赖树中仍包含 `ws@8.21.0`。随后通过重新构建和模型对话验证调整后的运行兼容性。

### 6.4 修复后重新构建
在 `D:\PiPractice3-safe` 中执行：

```powershell
npm run build
Write-Host "Build exit code: $LASTEXITCODE"
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

重新构建的退出码仍为 `0`，Bundle 文件数量为 84 个、大小为 9.4 MiB，CLI 入口检查为 `True`，版本号为 `1.5.2`。修复后的依赖配置通过了本次构建及后续基础运行验证。

![S8 独立实验工作区重新编译成功及入口验证](assets/03-source-build/S8-rebuild-success.png)

这次问题排查形成了从审计发现、依赖来源定位、工作区隔离、版本调整到重新构建验证的完整过程。原始课程源码目录与独立实验目录分别保留，便于比较两次构建的结果。

## 7. 启动本地 Pi 与模型对话
### 7.1 验证原始源码入口
在原始源码目录执行：

```powershell
cd D:\PiPractice2\pi-hunnu-2026
.\pi-test.bat --version
.\pi-test.bat
```

版本验证返回 `1.5.2`。随后进入项目目录信任确认流程，并成功启动 Pi 终端交互界面，工作目录显示为 `D:\PiPractice2\pi-hunnu-2026`，分支为 `main`。

![S6-1 本地源码脚本版本验证](assets/03-source-build/S6-1-source-version.png)

![S6-1c 本地源码版本的 Pi 交互界面](assets/03-source-build/S6-1c-source-startup.png)

`pi-test.bat` 是项目提供的源码运行入口。按照指导书所述，它通过 PowerShell 启动脚本加载源码解析器并执行 `packages/coding-agent/src/cli.ts`，而不是调用全局安装的 `pi` 命令。

### 7.2 修复后的编译产物运行与对话
完成第 6 节的运行时依赖修复和重新构建后，在 `D:\PiPractice3-safe` 中使用明确的本地编译产物路径启动程序。本次执行的命令如下：

```powershell
node .\packages\coding-agent\dist\bundle\cli.js --no-tools --no-extensions --no-skills --no-prompt-templates --no-context-files --no-mcp --no-approve
```

本次采用限制项目资源和工具加载的方式启动 Pi，使用 `deepseek-v4-pro` 模型进行基础对话功能验证，输入如下测试问题：

> 请用一句话说明源码和编译产物的区别。只回答问题，不修改文件，不调用工具。

模型成功返回回复：

> 源码是人类可读、编写的程序代码文本，而编译产物是编译器将源码转换生成、机器可直接执行的二进制文件（或中间代码）。

![S6-2 独立工作区本地编译产物的实际模型对话](assets/03-source-build/S6-2-model-chat.png)

对话结果验证了本地构建后的客户端能够连接模型服务并接收回复。结合本项目的 TypeScript 技术体系，源码和编译产物的区别可进一步概括为：源码是开发者直接阅读、修改的程序文本，编译产物是经编译和打包生成、适合由目标运行环境加载的文件；Pi 的 CLI 产物主要是由 Node.js 运行的 JavaScript 及其配套资源，不一定是独立的二进制可执行文件。

### 7.3 修复后的源码入口运行与对话
完成独立工作区的依赖修复与重新构建后，继续通过项目提供的 `pi-test.bat` 启动源码版本，在相同的实验环境中验证源码入口的基础对话功能。源码启动方式如下：

```powershell
cd D:\PiPractice3-safe
.\pi-test.bat --no-tools --no-extensions --no-skills --no-prompt-templates --no-context-files --no-mcp --no-approve
```

进入 Pi 交互界面后，使用 `deepseek-v4-pro` 模型输入与编译产物测试相同的问题：

> 请用一句话说明源码和编译产物的区别。只回答问题，不修改文件，不调用工具。

模型成功返回中文回复：

> 源码是人类可读的、程序员编写的文本指令，而编译产物是机器可直接执行、通常不可读的二进制或中间代码，二者是同一程序的“源”与“加工后结果”的关系。

![S9 独立工作区源码入口的实际模型对话](assets/03-source-build/S9-source-model-chat.png)

本次测试获得完整的模型回复，验证了修复后的源码入口能够连接模型服务并完成基础问答。

### 7.4 本地源码入口与构建产物入口的区别

| 对比项 | 本地源码入口 | 编译产物入口 |
| --- | --- | --- |
| 启动方式 | `.\pi-test.bat` | `node .\packages\coding-agent\dist\bundle\cli.js` |
| 主要运行对象 | `src/cli.ts` 源码及其相关模块 | `dist/bundle/cli.js` 及配套构建资源 |
| 适用场景 | 阅读源码、开发调试、验证源码改动 | 检查构建结果、验证打包后程序运行 |
| 本次验证 | 原始目录版本检查及启动、独立工作区模型对话 | 独立实验工作区版本检查与模型对话 |

两种本地运行方式分别对应源码开发调试与构建产物验证。通过指定项目脚本或本地 CLI 文件路径，可以明确本次运行使用的项目版本，并与全局安装的 Pi 命令区分开来。

## 8. 实践总结

通过本次实践，我完成了 Pi Agent 本地开发环境检查、项目依赖安装、源码编译、构建产物检查以及本地程序运行验证，进一步理解了 npm workspaces 管理多模块项目的方式，以及根构建脚本与子包构建脚本之间的调用关系。

在依赖安全问题排查中，我学习了利用 `npm audit`、`npm explain` 和 `npm ls` 定位依赖问题，并使用 Git worktree 隔离实验环境，通过针对性的版本调整和重新构建检查兼容性。原始课程源码和修复后的独立工作区均成功完成构建，运行时依赖审计报告的漏洞数量由 3 个降至 0 个。在修复后的工作区中，通过编译产物入口和 `pi-test.bat` 源码入口分别完成了实际模型对话，形成了从源码获取、依赖安装、本地编译、问题排查到运行验证的完整实践过程。通过这次实践，我掌握了从本地源码到可运行 CLI 的构建流程，也了解了如何在保留原始实验环境的情况下调整依赖并验证运行结果。
