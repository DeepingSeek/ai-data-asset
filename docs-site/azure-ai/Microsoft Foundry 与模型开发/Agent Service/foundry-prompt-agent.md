---
title: 提示词智能体（prompt agent）
slug: foundry-prompt-agent
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/prompt-agents
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
  - https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent
read_scope: 正文已读
---

# 提示词智能体（prompt agent）

提示词智能体是用声明方式定义的文本智能体。你配置模型、指令和工具，由平台运行。你不需要编写或维护编排代码，也不用打包容器或管理计算资源。

语音版见 [语音智能体](https://docs.lunalight.top/article/foundry-voice-agent)。需要自带框架、代码或协议时，见 [托管智能体（hosted agent）](https://docs.lunalight.top/article/foundry-hosted-agent)。

## 为什么需要提示词智能体

很多应用需要的是一个能多轮对话、能调用工具的助手，但不需要自己的编排代码。如果每个应用都要自己维护模型调用循环、工具调度、会话状态和运行环境，开发和运维成本都会很高。

提示词智能体把这部分交给 Foundry。定义保存为项目中的版本化资源，平台提供稳定的智能体端点，并管理版本、会话、身份、追踪和扩缩容。应用只需要调用端点，需要改变行为时修改定义即可。

## 什么时候选提示词智能体

- 希望无需部署应用代码或基础设施，快速上线。
- 行为主要由指令、模型选择和受支持的工具决定。
- 希望在门户中创建和测试，或用 SDK、REST API、azd 管理定义。
- 应用需要一个稳定的智能体端点，版本和会话交给平台管理。

如果需要多步的工具、技能、文件或命令工作流，可以在创建时选择 Copilot harness（预览）。它仍是提示词智能体，调用方式不变，运行时由 Foundry 操作。

以下需求出现时，改用托管智能体：自带框架或编排代码、添加自定义中间件或协议、控制运行时依赖和计算资源。

如果应用自己掌握完整的智能体定义，不需要保存的智能体资源，可以直接调用 Responses API。应用每次请求都指定模型、指令和工具，灵活性最高。这种无保存的方式不支持 Copilot harness 和智能体优化等需要保存资源的功能。

各类智能体的对比见 [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)。

## 工作方式

保存的提示词智能体是项目中的一个版本化资源。定义包括模型、指令、工具和其他受支持的设置。每次保存修改，都会生成一个新版本，并保留版本历史。

一次调用的过程如下：

1. 客户端把输入发送到智能体的 Responses 端点。
2. Foundry 读取保存的定义，把请求路由到所选的运行时。
3. 运行时协调模型和已配置的工具。一次请求可以包含多次模型调用和工具调用。
4. Foundry 返回完整的响应并记录追踪。如果请求使用了会话，响应内容会追加到该会话中。

会话（conversation）保存多轮对话的上下文。第二轮提问能引用第一轮的内容，依靠的就是同一个会话。

## 运行时选择

创建智能体时，可以保留默认的提示词智能体行为，或选择 Copilot harness（预览）。两者的资源类型相同，调用方式都是 Responses API。

| 选择 | 适合什么情况 | 运行时行为 |
| --- | --- | --- |
| 默认提示词智能体行为 | 只需要指令、模型调用和受支持的 Foundry 工具，配置最简单 | Foundry 协调定义中声明的模型和工具 |
| Copilot harness（预览） | 需要多步的工具、技能、文件或命令工作流，并希望由 Foundry 运行 harness 和执行环境 | harness 协调模型和受支持的能力，可提供内置的文件系统、shell、网页抓取和子智能体工具 |

预览期间需要注意以下几点：

- harness 只能在创建智能体时选定。要更改，需要创建另一个智能体。
- 应通过该智能体自己的 Responses 端点调用 harness 智能体，而不是项目级的 Responses 端点。
- 每次响应都使用一等会话（first-class conversation）。
- 确认项目区域、模型和工具支持 harness。
- 启用 shell 等广泛能力之前，先审查内置工具。

harness 的工具、文件行为、安全建议和限制，见官方的 [使用 Copilot harness 的提示词智能体](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-tools-skills-copilot-harness)。

## 定义的组成

| 组成 | 作用 |
| --- | --- |
| 模型 | 提供推理和语言能力。不同区域和工具下，模型支持范围可能不同 |
| 指令 | 描述智能体的角色、行为边界和期望的输出 |
| 工具 | 让智能体检索信息或执行动作，例如网络搜索、文件搜索、代码解释器、函数调用和 MCP 服务器 |
| 技能 | 打包可复用的指令、脚本和资源，供智能体完成专门的任务 |
| 工具箱 | 把可复用的工具放在一个托管的 MCP 兼容端点后，集中管理认证、治理和版本。见 [Toolbox 与工具](https://docs.lunalight.top/article/foundry-toolbox) |
| 运行时选择 | 创建时确定保留默认行为还是选择 Copilot harness |

工具、技能和工具箱的可用性取决于运行时和具体能力。

权限由连接和 Microsoft Entra 角色控制，只授予智能体所需的最小权限。某些操作（例如取回 Copilot harness 生成的文件）除了创建者的角色，还需要给智能体身份分配对应的角色。

## 构建与运维

三种创建路径：

- **Foundry 门户**：交互式地创建和测试智能体。修改模型、指令、工具或技能后，保存为新版本。
- **SDK 或 REST API**：在应用代码或部署代码中管理定义。
- **Azure Developer CLI（azd）**：在 `azure.yaml` 中声明定义，用 azd 部署，部署后检查持久化的定义。

创建或更新之后，建议依次做这些检查：测试多轮对话，查看追踪中的模型和工具调用，用代表性任务做评测，并确认智能体身份只拥有必要的资源权限。完整的生命周期见官方的 [Agent 开发生命周期](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/development-lifecycle)。

## 实操

官方教程按目录分组，以下入口按同样的分类列出，只做跳转，操作步骤以官方页面为准。

**快速入门（Quickstarts）**

- [Create an agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：用 SDK 或 REST API 创建提示词智能体。
- [Create an agent with the Copilot harness (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/create-web-research-agent)：带 Copilot harness 的版本。
- [Use the Responses API](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/responses-api)：不保存智能体资源，直接调用 Responses API。
- [Continuous integration and deployment](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/set-up-cicd-prompt-agent)：把智能体定义接入 CI/CD。

**构建（Build）**

- [Configure an agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-agent)：配置模型、指令和工具。
- [Build with the Copilot harness (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-tools-skills-copilot-harness)：harness 的工具、技能与文件。
- [Connect models to Microsoft Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/connected-models)：接入模型。
- [Use structured inputs](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/structured-inputs)：结构化输入。
- [Agent applications](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/agent-applications)：把智能体发布为带稳定端点的资源。
- [Best practices](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/tool-best-practice)：工具使用的最佳实践。
- [Agent optimizer overview](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-optimizer-overview)：优化器（预览）的概念。
- [Optimize a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-optimize-prompt-agent)：用优化器改进指令和工具描述。

**发布与共享（Deploy and share）**

- [Use routines](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-routines)：例程的使用方式。
- [Enable incoming A2A (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint)：开启 A2A 入站端点（预览）。


## 相关页面

- [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)：提示词、语音与托管智能体的选择。
- [托管智能体（hosted agent）](https://docs.lunalight.top/article/foundry-hosted-agent)：需要自带代码和协议时的选择。
- [为 agent 添加工具](https://docs.lunalight.top/article/foundry-add-agent-tools)：为提示词智能体接入工具的方式。
- [Toolbox 与工具](https://docs.lunalight.top/article/foundry-toolbox)：工具箱的概念与接入方式。

## 参考来源

- [Prompt agents in Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/prompt-agents)：定义、运行时选择、组成、构建路径与限制。
- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：智能体类型与平台能力。
- [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：创建步骤、示例代码与排错。
