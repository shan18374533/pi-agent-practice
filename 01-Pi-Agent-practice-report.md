# 实践课1：Pi Agent 安装与使用报告

**撰写人员：** dengshan

## 1. 实践环境与目的

### 1.1 实践环境

**表 1.1 实践环境与工具**

| 项目            | 内容                                 |
| ------------- | ---------------------------------- |
| 操作系统及终端       | Windows，PowerShell                 |
| Pi Agent 版本   | v1.8.0                             |
| 实践目录          | `D:\大学课程\3\上\系统分析与设计\作业\pi-test`   |
| 模型服务商         | DeepSeek                           |
| 使用的模型         | `deepseek-flash`、`deepseek-v4-pro` |
| 扩展插件          | `npm:pi-web-access`                |
| 项目级 Skill（选做） | `pptx`                             |

### 1.2 实践目的

本次实践主要学习 Pi Agent 的安装、模型配置与基本使用，掌握模型和思考级别切换、代码文件引用、图片识别及网页访问插件的使用方法，并通过安装和测试 PPT Skill，了解 Extension 与 Skill 的区别。

## 2. 实践过程与结果

### 2.1 本地安装并启动 Pi

**操作过程：** 在 PowerShell 中使用指导书给出的 Windows 安装命令：

```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装过程中选择 Pi 管理的便携版 Git Bash。下载时出现 SSL/TLS 握手失败，安装器自动改用 `Invoke-RestMethod` 继续下载，随后完成校验、解压与安装。安装器最终输出 `Pi was installed successfully`。

安装完成后，在专用实践目录中运行 Pi：

```powershell
cd "D:\大学课程\3\上\系统分析与设计\作业\pi-test"
pi
```

**实际结果：** 终端显示 Pi 版本为 `v1.8.0`，并显示当前工作目录。首次启动时自动下载并安装了 `ripgrep` 与 `fd`，同时出现 `No models available` 提示。该提示表示客户端已启动但尚未配置模型，并非客户端安装失败。

![Pi 启动界面与版本信息](images/S1-install.png)

*图 2.1 Pi 启动界面与版本信息（S1）*

### 2.2 配置模型并完成会话

**操作过程：** 选择 DeepSeek 作为模型提供商。通过 DeepSeek 开放平台获取 API Key，在 Pi 中输入 `/login`，选择 API Key 登录方式及 DeepSeek，并完成密钥配置。随后选择 `deepseek-flash` 进行中文对话测试。

测试提示词：

> 你好，请用中文介绍一下你自己，并说明你能够完成哪些编程任务。

**实际结果：** Pi 返回中文自我介绍，说明了代码阅读、目录检索、代码编写与修改、命令运行等能力。界面底部显示 `deepseek-flash` 和 `thinking off`，并出现模型调用用量，说明本次对话请求成功。

![DeepSeek Flash 模型会话](images/S2-model-chat.png)

*图 2.2 DeepSeek Flash 模型会话（S2）*

### 2.3 切换模型与模型思考级别

**操作过程：** 使用 `/model` 选择其他可用模型，并通过 `/thinking` 或思考级别切换快捷键调整推理设置。对照界面底部的状态确认变化。

**表 2.1 模型及思考级别切换记录**

| 状态      | 模型                | 思考级别   | 截图   |
| ------- | ----------------- | ------ | ---- |
| 基础会话    | `deepseek-flash`  | `off`  | S2   |
| 切换模型后   | `deepseek-v4-pro` | `off`  | S3-1 |
| 调整思考级别后 | `deepseek-v4-pro` | `high` | S3-2 |

**模型切换结果：** S3-1 显示模型已由 `deepseek-flash` 切换为 `deepseek-v4-pro`，会话界面仍可正常使用。

![切换至 DeepSeek V4 Pro 模型](images/S3-1-model-switch.png)

*图 2.3 切换至 DeepSeek V4 Pro 模型（S3-1）*

**思考级别测试：** 将思考级别调整为 `high` 后，发送：

> 请分析冒泡排序和快速排序的时间复杂度及适用场景。

界面显示 `Thinking level: high`，回复中给出了排序算法分析。截图可见冒泡排序在带优化标志的最好情况下为 O(n)，平均及最坏情况下为 O(n²)，空间复杂度为 O(1)。

![思考级别切换与算法分析](images/S3-2-thinking.png)

*图 2.4 思考级别切换与算法分析（S3-2）*

简单问答可以采用较低思考级别，算法分析和复杂代码推理可以根据需要选择较高思考级别，同时兼顾响应时间与模型用量。

### 2.4 引用代码文件与小图片测试

#### 2.4.1 使用 @ 引用代码文件

在实践目录中准备 `hello.py`，代码如下：

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

在 Pi 中通过 `@hello.py` 引用文件，并提出问题：

> 请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。

**实际结果：** Pi 显示 `read hello.py` 的文件读取记录，说明 `add(a, b)` 返回两个参数之和，调用 `add(2, 3)` 得到 5，由 `print` 输出结果。虽然会话中出现过连接超时提示，但随后已成功读取文件并返回正确解释。

![hello.py 文件引用与代码解释](images/S4-file-reference.png)

*图 2.5 hello.py 文件引用与代码解释（S4）*

示例文件：[hello.py](hello.py)。运行后的预期输出为：

```text
5
```

#### 2.4.2 小图片识别测试

**操作过程：** 准备一张 200 × 200 像素的 `test-image.png`，切换到 `deepseek-flash`，测试图片中的颜色、形状和数字。

原始测试图片：

![原始测试图片](test-image.png)

*图 2.6 原始测试图片*

测试提示词：

> 请描述图片中的颜色、形状和数字。

**实际结果：** Pi 正确识别出白色背景、浅蓝色填充的竖直长方形、深蓝紫色边框，以及长方形右侧的蓝色数字 7。

![图片识别结果](images/S5-image-recognition.png)

*图 2.7 图片识别结果（S5）*

进一步分析图片内容，得到与原图一致的结果。

![图片内容分析结果](images/S5-2-image-attachment.png)

*图 2.8 图片内容分析结果（S5-2）*

### 2.5 安装并使用网页访问插件

本次从 Pi Packages 选择 `pi-web-access` 插件，使用其中的 `fetch_content` 工具获取网页内容。

**表 2.2 网页访问插件信息**

| 项目     | 实践记录                  |
| ------ | --------------------- |
| 插件名称   | `pi-web-access`       |
| 来源     | Pi Packages / npm     |
| 安装方式   | 个人级安装                 |
| 实际使用工具 | `fetch_content`       |
| 测试地址   | `https://example.com` |
| 测试模式   | `raw`                 |

#### 2.5.1 安装插件

退出 Pi 后，在 PowerShell 中执行：

```powershell
pi install npm:pi-web-access
pi list
```

安装过程中曾出现 npm 异常退出和 `ECONNRESET` 网络错误。后续重新尝试安装，终端最终输出 `Installed npm:pi-web-access`，`pi list` 显示该插件位于 User packages 中。

![网页访问插件安装与查询](images/S6-1-plugin-install.png)

*图 2.9 网页访问插件安装与查询（S6-1）*

#### 2.5.2 重新启动与插件加载

重新在 PowerShell 中运行：

```powershell
pi
```

按 `Ctrl + O` 查看启动资源，界面 `[Extensions]` 区域出现 `pi-web-access:dist`，说明扩展已被 Pi 发现并加载。

![Pi 启动后的插件加载信息](images/S6-2-plugin-loaded.png)

*图 2.10 Pi 启动后的插件加载信息（S6-2）*

#### 2.5.3 插件功能测试

首先测试获取 `https://example.com` 的网页标题和简介，Pi 返回标题 `Example Domain` 及网页内容说明。

![网页访问功能测试](images/S6-3-plugin-test.png)

*图 2.11 网页访问功能测试（S6-3）*

为进一步验证实际工具调用，发送以下提示词：

> 请直接使用 pi-web-access 插件的 fetch_content 工具，以 raw 模式获取 https://example.com 的网页内容，返回网页标题和正文简介。不要使用 Bash 或 curl，不要修改任何配置文件。

**实际结果：** 展开工具输出后，可以看到 `fetch https://example.com`、`mode: raw` 和返回的 577 个字符的 HTML 内容。模型根据返回结果提取了网页标题 `Example Domain`，并说明该域名用于文档示例，不宜依赖它进行测试和监控。

![fetch_content 工具调用记录](images/S6-4-tool-call.png)

*图 2.12 fetch_content 工具调用记录（S6-4）*

### 2.6 安装与使用 PPT Skill（选做）

#### 2.6.1 安装 PPT Skill

使用 Pi 将 `anthropics/skills` 仓库中的 `skills/pptx` 安装到当前项目的 `.pi/skills/pptx`，保留技能入口、许可证、配套脚本和源 commit 记录文件。

安装后的目录路径：

```text
D:\大学课程\3\上\系统分析与设计\作业\pi-test\.pi\skills\pptx
```

截图中显示的主要文件结构如下（节选）：

```text
.pi/
└── skills/
    └── pptx/
        ├── LICENSE.txt
        ├── SKILL.md
        ├── SOURCE_COMMIT.txt
        └── scripts/
            ├── __init__.py
            ├── add_slide.py
            ├── apply_theme.js
            ├── clean.py
            ├── slide_text.py
            ├── thumbnail.py
            └── office/
                ├── soffice.py
                ├── validate.py
                ├── helpers/
                ├── validators/
                └── schemas/
```

**实际结果：** 安装回复显示共 59 个文件，大小约 1.3 MB，并保留 `SKILL.md`、`LICENSE.txt`、`scripts/` 及 `SOURCE_COMMIT.txt`。

![PPT Skill 安装目录结构](images/S7-skill-install.png)

*图 2.13 PPT Skill 安装目录结构（S7）*

#### 2.6.2 启动发现与 Skill 测试

在实践项目中重新启动 Pi，通过 `Ctrl + O` 查看已加载资源。`[Skills]` 区域显示 `project`，并指向本次安装的 `.pi\skills\pptx\SKILL.md`；同时 `[Extensions]` 区域仍能看到已安装的 `npm:pi-web-access`。

![启动后发现项目级 PPT Skill](images/S8-1-skill-loaded.png)

*图 2.14 启动后发现项目级 PPT Skill（S8-1）*

指导书中的 Skill 显式调用命令为：

```text
/skill:pptx 请说明这个 Skill 的名称、用途和所在目录。
```

**实际结果：** 回复给出了 Skill 名称 `pptx`、所在项目目录及用途，包括 PowerPoint 演示文稿的创建、编辑、读取分析和文件校验，并提到了 `pptxgenjs` 与配套脚本。

![PPT Skill 用途与目录说明](images/S8-skill-test.png)

*图 2.15 PPT Skill 用途与目录说明（S8）*

通过安装、启动发现及功能测试，了解了 PPT Skill 的目录结构、加载方式和主要用途。

## 3. 实践结果汇总

**表 3.1 实践结果汇总**

| 任务                | 实践结果                      | 相关截图        |
| ----------------- | ------------------------- | ----------- |
| 任务一：安装并启动 Pi      | v1.8.0 正常启动               | S1          |
| 任务二：模型配置及会话       | DeepSeek Flash 正常回复       | S2          |
| 任务三：模型与思考级别切换     | Flash → V4 Pro；off → high | S3-1、S3-2   |
| 任务四：代码文件引用        | 读取 hello.py，正确解释输出 5      | S4          |
| 任务四：图片测试          | 正确识别图片中的颜色、形状和数字          | S5、S5-2     |
| 任务五：插件安装与使用       | 安装、加载、网页获取均有实际结果          | S6-1 至 S6-4 |
| 任务六：PPT Skill（选做） | 已安装、已发现，并有名称和用途说明回复       | S7、S8-1、S8  |

## 4. 实践收获和体会

### 4.1 实践收获

这次实践让我熟悉了 Pi Agent 的基本操作。刚开始安装成功后，终端提示没有可用模型，配置 DeepSeek 时又遇到了余额不足的问题。这让我认识到，Pi 客户端能否正常启动和模型能否正常调用是两回事，遇到问题需要分别排查。

在模型切换实验中，我使用了 `deepseek-flash` 和 `deepseek-v4-pro`，并将思考级别从 `off` 调整为 `high`。以后遇到简单问答时可以选择较低的思考级别，处理算法分析等复杂问题时再根据需要调整。

通过 `@hello.py` 文件引用，我了解了 Pi 如何结合项目中的实际代码回答问题。图片测试让我了解了 Pi 在图像内容分析方面的应用。使用 `pi-web-access` 时，展开工具调用记录可以直接查看获取的网页内容，比单独查看最终回答更容易核对结果。

在 PPT Skill 的安装和测试过程中，我进一步理解了 Extension 和 Skill 的区别：Extension 可以扩展工具功能，Skill 则为特定任务提供操作说明和配套文件。今后使用 AI 辅助开发时，我会结合实际代码、工具调用和运行结果检查回答，并在提示词中明确任务范围。

### 4.2 实践中遇到的问题及处理

**表 4.1 实践中遇到的问题及处理方法**

| 问题                                     | 分析与处理                                  | 实际结果                    |
| -------------------------------------- | -------------------------------------- | ----------------------- |
| 安装 Git Bash 时出现 SSL/TLS 握手失败           | 安装器自动改用 `Invoke-RestMethod`，继续下载、校验和解压 | 安装完成，Pi 正常启动            |
| 首次启动显示 `No models available`           | 客户端未配置可用模型，通过 `/login` 配置 DeepSeek     | 收到正常中文回复                |
| DeepSeek 返回 `402 Insufficient Balance` | 检查 API 账户额度与调用条件，后续重新测试                | API 调用恢复正常              |
| 引用文件时出现 `UND_ERR_CONNECT_TIMEOUT`      | 连接超时后再次进行文件读取和解释                       | 正确读取 `hello.py`，解释输出 5  |
| 插件安装出现 npm 异常及 `ECONNRESET`            | 检查 npm 下载连接，尝试镜像源并重新安装                 | `pi list` 显示安装成功，插件正常加载 |

遇到报错时，先根据提示判断问题出在客户端安装、模型认证还是网络连接，再针对具体原因进行排查。

## 5. 参考资料

- 课程实践指导书：《Pi Agent 安装与基础使用指导》（`01-Pi-Agent-start.md`）
- Pi 项目及安装说明：https://github.com/earendil-works/pi
- Pi Packages：https://pi.dev/packages
- DeepSeek 开放平台：https://platform.deepseek.com/
- PPT Skill 来源：https://github.com/anthropics/skills/tree/main/skills/pptx
