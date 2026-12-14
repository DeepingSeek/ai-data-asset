---
title: 平台概览与能力地图
slug: foundry-platform-overview
category: Microsoft Foundry 与模型开发 > 平台概览
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai
read_scope: 正文已读
---

想做模型调用、智能体或检索增强生成（RAG），先从哪里入手？本页列出 Microsoft Foundry 的主要能力和入口，并说明 Azure OpenAI 在其中的位置。

Foundry 把智能体、模型和工具放在同一个资源提供程序命名空间下，统一用 RBAC、网络和策略管理。新项目可以先从一次模型调用或一个提示词智能体开始，之后再按需加入工具和自定义代码。

## 能力一览

![图：Azure AI Foundry 产品概览，左侧为开发入口，右侧为模型目录、服务与可观测性（来源：微软官方配图，图中沿用旧称 Azure AI Foundry）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-platform-overview-02.png)

| 能力 | 包含什么 |
| --- | --- |
| 智能体 | 提示词智能体、语音智能体，以及运行自有代码的托管智能体 |
| 模型 | 模型目录中的模型，以及部署方式和数据处理范围 |
| 模型调用与 API | Responses API、函数调用、结构化输出 |
| 工具与知识 | 内置工具和 MCP。Toolbox 是官方推荐的统一添加工具方式 |
| 开发与资源 | 门户、SDK、VS Code 扩展，以及用 IaC 创建资源 |
| 身份与网络 | Microsoft Entra 身份、RBAC、网络隔离、Azure Policy |
| 观测、评测与安全 | 追踪、评测、监控仪表板（部分为预览）、内容过滤。这部分位于“评测与运行治理”一级 |

相关页面：

- **智能体**：[Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)、[提示词智能体概念](https://docs.lunalight.top/article/foundry-prompt-agent)、[托管智能体概念](https://docs.lunalight.top/article/foundry-hosted-agent)、[语音智能体](https://docs.lunalight.top/article/foundry-voice-agent)
- **模型**：[选择部署](https://docs.lunalight.top/article/foundry-choose-deployment)、[部署类型与数据处理范围](https://docs.lunalight.top/article/foundry-deployment-types)
- **模型调用与 API**：[Responses API](https://docs.lunalight.top/article/aoai-responses-api)、[函数调用](https://docs.lunalight.top/article/aoai-function-calling)、[结构化输出](https://docs.lunalight.top/article/aoai-structured-outputs)
- **工具与知识**：[Toolbox](https://docs.lunalight.top/article/foundry-toolbox)、[为智能体添加工具](https://docs.lunalight.top/article/foundry-add-agent-tools)
- **开发与资源**：[SDK 与项目](https://docs.lunalight.top/article/foundry-sdk-projects)、[VS Code 扩展](https://docs.lunalight.top/article/foundry-vscode-extension)、[用 IaC 创建资源](https://docs.lunalight.top/article/foundry-create-resource-iac)
- **身份与网络**：[身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac)、[网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)
- **观测、评测与安全**：[可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)、[运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)、[内容安全概览](https://docs.lunalight.top/article/content-safety-overview)

### Agent Service 的组成

| 组成 | 说明 |
| --- | --- |
| 运行时 | 托管提示词智能体与托管智能体，负责会话、工具调用和生命周期 |
| Toolbox | 把工具打包为一个 MCP 兼容端点，供多个智能体共用，并集中管理认证、治理与版本 |
| 模型 | 模型目录中的多种模型，切换模型不需要改智能体代码 |
| 观测 | 端到端追踪、指标与评测，并集成 Application Insights |
| 优化（预览） | 智能体优化器基于评测结果生成更好的指令、技能、工具描述和模型选择 |
| 身份与安全 | Microsoft Entra 身份、RBAC、内容过滤与虚拟网络隔离 |
| 发布 | 版本管理，发布为稳定端点，并通过 Microsoft Copilot、Teams 和 Entra Agent Registry 共享 |

## 从任务出发

| 我想…… | 去哪里 |
| --- | --- |
| 选择服务，或判断该用哪类 AI 能力 | [选择适合的 Azure AI 能力](https://docs.lunalight.top/article/choose-azure-ai-service) |
| 第一次调用模型 | [用 Responses API 完成第一次模型调用](https://docs.lunalight.top/article/aoai-first-call) |
| 用 Chat Completions 调用模型 | [用 Chat Completions 完成模型调用](https://docs.lunalight.top/article/aoai-chat-completions) |
| 生成文本向量 | [用嵌入模型生成向量](https://docs.lunalight.top/article/aoai-embeddings) |
| 选择模型，并了解版本的生命周期 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 选择部署方式 | [如何选择部署方式](https://docs.lunalight.top/article/foundry-choose-deployment) |
| 处理 429 或配额不足 | [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) |
| 创建第一个提示词智能体 | [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent) |
| 选择智能体类型 | [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types) |
| 把托管智能体部署到 Foundry | [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent) |
| 为智能体添加工具 | [为 agent 添加工具](https://docs.lunalight.top/article/foundry-add-agent-tools)、[Toolbox 与工具](https://docs.lunalight.top/article/foundry-toolbox) |
| 用代码创建资源 | [用 IaC 创建 Foundry 资源](https://docs.lunalight.top/article/foundry-create-resource-iac) |
| 配置身份、角色与网络 | [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)、[网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) |
| 理解资源、项目与部署之间的关系 | [资源、项目与部署的关系](https://docs.lunalight.top/article/foundry-resource-project-deployment) |
| 检查数据保留与内容过滤 | [数据、隐私与内容过滤](https://docs.lunalight.top/article/foundry-data-privacy-filtering) |
| 查看近期的功能变化、升级与退役 | [新特性与动态](https://docs.lunalight.top/article/foundry-updates-timeline) |
| 从 Azure OpenAI 资源升级 | [从 Azure OpenAI 资源升级到 Foundry](https://docs.lunalight.top/article/aoai-upgrade-to-foundry) |
| 上线前做评测与门禁 | [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) |

## 本章的阅读顺序

本章按部署流程排列，建议按以下顺序阅读：

1. 平台概览（本页）
2. 模型选择与部署
3. 模型调用与 API
4. Agent Service
5. 资源与开发工具
6. 身份、网络与访问

## 与其他章节的分工

| 章节 | 本章不讲的内容 | 去哪里 |
| --- | --- | --- |
| 开始 | 服务选择与第一次跑通的路线 | 开始 |
| RAG 与知识工程 | 分块、检索、Azure AI Search 的索引与排序 | RAG 与知识工程 |
| 智能体工程 | 智能体的设计、运行循环、函数调用与 MCP 的通用方法 | 智能体工程 |
| 评测与运行治理 | 评测指标、追踪、内容安全与护栏策略 | 评测与运行治理 |
| 架构与选型 | 企业参考架构、Landing Zone、成本与容量规划 | 架构与选型 |
| 专用 AI 服务 | 语音、翻译、视觉、文档智能等预构建服务 | 专用 AI 服务 |
| 新特性与动态 | 官方更新说明与功能变化，按时间倒序 | [新特性与动态](https://docs.lunalight.top/article/foundry-updates-timeline) |
| 学习路径与样例代码 | 样例仓库、学习路线与社区入口 | 学习路径与样例代码 |

本章只讲 Foundry 的产品实现，即平台上怎样创建、配置和调用。通用方法与上面的章节互相链接，不在本章重复。

![图：Foundry 智能体的三层组成，应用入口、智能体运行与数据与工具](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-agent-platform-v1-columns.png)

## Azure OpenAI 在这里的位置

Azure OpenAI 既是一个模型来源，也是一种资源类型。

- **模型**：OpenAI 系列模型和其他提供方的模型一起列在模型目录中。部署类型决定推理数据的处理范围，见 [部署类型与数据处理范围](https://docs.lunalight.top/article/foundry-deployment-types)。
- **API**：升级前后，批处理、微调和评测等 Azure OpenAI API 都可以继续使用。
- **资源**：现有 Azure OpenAI 资源可以升级为 Foundry 资源，端点、API 密钥和既有状态保持不变。Foundry 资源包含 Azure OpenAI 资源的全部能力，并可以使用 Agent 服务和 Foundry Tools。升级步骤见 [从 Azure OpenAI 资源升级到 Foundry](https://docs.lunalight.top/article/aoai-upgrade-to-foundry)。

## 开发入口

| 入口 | 适合做什么 |
| --- | --- |
| Foundry 门户 | 探索模型、调试提示词、无代码创建提示词智能体 |
| SDK（Python、C#、JavaScript、Java） | 在应用代码中创建和调用智能体，各语言包见 [SDK 与项目](https://docs.lunalight.top/article/foundry-sdk-projects) |
| Azure Developer CLI（azd） | 生成项目骨架，本地运行、测试和部署托管智能体，见 [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent) |
| VS Code 扩展 | 在编辑器中连接项目，调试和部署智能体，见 [VS Code 扩展](https://docs.lunalight.top/article/foundry-vscode-extension) |
| 编码智能体与 MCP | 通过 Foundry Skill 或 MCP 服务器，让编码助手完成搭建 |

## 旧名称对照

阅读旧资料时，可以用下表找到现在的名称。

| 旧名称 | 现在的名称 |
| --- | --- |
| Azure AI Studio、Azure AI Foundry | Microsoft Foundry |
| Azure AI Services | Foundry Tools |
| Hub 项目加 Azure OpenAI 和 Azure AI Services 三类资源 | Foundry 资源（单一资源，内含项目） |
| Foundry（classic）门户 | Foundry 门户 |
| Assistants API | Responses API（Agents v2） |
| Threads、Messages、Runs | Conversations、Items、Responses、Agent Versions |

## 限制

- 部分能力仍是预览。正式可用性见 [通用可用性概览](https://learn.microsoft.com/en-us/azure/foundry/concepts/general-availability)，以官方页面为准。
- 模型、功能和区域的可用性因区域与部署方式而异，本页不列清单。

## 参考来源

- [What is Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)：平台定位、能力范围、开发入口与术语变化。
- [从 Azure OpenAI 资源升级到 Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai)：Azure OpenAI 资源与 Foundry 资源的关系，以及 API 在升级前后的可用性。
- [通用可用性概览](https://learn.microsoft.com/en-us/azure/foundry/concepts/general-availability)：功能正式可用性（GA）状态的说明。
