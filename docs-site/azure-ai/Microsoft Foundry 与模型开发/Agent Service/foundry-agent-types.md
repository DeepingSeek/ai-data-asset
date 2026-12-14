---
title: Agent 类型对比
slug: foundry-agent-types
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
read_scope: 正文已读
---

# Agent 类型对比

Foundry Agent Service 提供三类智能体，也支持直接调用 Responses API。三者的区别在于：开发者要写多少代码，平台托管多少。

开发者维护的代码越多，对编排的控制越强，平台托管的部分越少。选错类型会带来多余的运维成本，或无法实现所需的编排逻辑。

![图：Foundry Agent Service 位于开发框架、模型、知识与工具和智能体集成之间，平台提供托管编排、托管线程与网络隔离，并由可观测性与内容安全支撑（来源：What is Microsoft Foundry Agent Service?）](https://learn.microsoft.com/en-us/azure/foundry/agents/media/agent-service-the-glue.png)

## 核心概念

| 概念 | 说明 |
| --- | --- |
| 提示词智能体（prompt agent） | 用指令、模型和工具声明式定义，由平台运行，无需维护应用代码或容器 |
| 语音提示词智能体（voice-based prompt agent） | 面向实时语音对话。平台托管语音编排，通过 Voice Live 连接 |
| 托管智能体（hosted agent） | 开发者自带代码和框架，打包为容器或源码 zip。平台托管端点、扩缩容和身份 |
| 无状态智能体（直接调用 Responses API） | 智能体定义保存在应用代码中，每次请求时组装。平台上不保存为智能体版本 |

## 三类智能体对比

| 项目 | 提示词智能体 | 语音提示词智能体 | 托管智能体 |
| --- | --- | --- | --- |
| 创作方式 | 门户、azd、SDK 或 REST | 门户、SDK 或 REST | Agent Framework、LangGraph、OpenAI Agents SDK、Claude Agent SDK、Copilot SDK 或自有代码 |
| 需要维护的运行时代码 | 无 | 语音编排无需维护 | 需要，智能体逻辑由开发者负责 |
| 计算资源 | 平台全托管 | 平台全托管 | 容器计算由平台管理 |
| 托管端点 | 有 | 有，实时 WebSocket | 有 |
| 扩缩容 | 平台自动 | 平台与 Voice Live 管理 | 按会话和请求量自动扩缩 |
| 智能体身份（Entra） | 有 | 有 | 每个智能体有专属身份 |
| 计费构成 | 推理与工具用量 | 语音与模型用量 | 推理、工具与容器计算 |
| 典型场景 | 快速起步，无需自定义编排的生产智能体 | 客服、呼叫中心等低延迟语音场景 | 调用自有代码、多智能体系统、自定义协议 |

## 选择建议

![图：各类需求对应的智能体类型：文本类、逻辑简单选提示词智能体；实时口语交互选语音提示词智能体；需要自定义编排选托管智能体；已有代码只调用模型与平台工具则直接调用 Responses API](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-agent-types-01.png)

| 需求 | 选择 | 不适用或需要权衡的情况 |
| --- | --- | --- |
| 文本类、逻辑简单，希望尽快上线 | 提示词智能体 | 需要自定义编排、调用自有代码或使用特定框架时不适用。编排逻辑受平台能力约束 |
| 需要实时口语交互，且不想自己托管语音编排 | 语音提示词智能体 | 只需文本交互时不适用。交互模式创建后不能更改，需要文本智能体时另建一个。可用功能见官方概述 |
| 需要自定义编排、调用自有代码或使用特定框架 | 托管智能体 | 只想快速上线时成本偏高。需要自己维护代码和容器，发布流程更复杂 |
| 已有自己的智能体代码，只想调用模型和平台工具 | 直接调用 Responses API（无状态智能体） | 定义保存在应用代码中，不保存为智能体版本。因此不支持 Copilot harness 和提示词优化器 |

## 平台能力

- **工具**：内置工具（如网页搜索、文件检索、代码解释器），以及函数、OpenAPI 和 MCP 服务器等自定义工具。Toolbox 把一组工具打包为一个 MCP 兼容端点，供多个智能体共用，见 [Toolbox 与工具](https://docs.lunalight.top/article/foundry-toolbox)。
- **运行时**：Agent Runtime 托管提示词智能体与托管智能体，负责会话、工具调用和智能体生命周期。
- **观测与评测**：端到端追踪、指标与评测，并集成 Application Insights。
- **优化（预览）**：智能体优化器基于评测结果，为提示词智能体和托管智能体生成更好的指令、技能、工具描述和模型选择。
- **Copilot harness（预览）**：提示词智能体创建时可以选用，用于多步工具、技能、文件和命令工作流。资源仍是提示词智能体，仍通过 Responses API 调用；harness 由平台运行，不需要部署或维护 harness 代码。无状态智能体不支持。
- **网络**：提示词智能体支持虚拟网络注入。托管智能体支持自带虚拟网络（BYO VNet），注入必须在创建 Foundry 资源时配置，创建后不能补加。出站网络和防火墙的配置见 [Agent 出站网络与防火墙](https://docs.lunalight.top/article/foundry-agent-network)。
- **安全**：Entra 身份、Azure RBAC、内容过滤和防护措施，包括跨提示注入防护。
- **发布**：智能体版本自动快照，可以回滚或比较。可以发布为带稳定端点的资源，并通过 Microsoft Copilot、Teams 和 Entra Agent Registry 共享。A2A 协议 v1.0 正式可用，v0.3 仍为预览。

## 限制

- 可用功能和服务支持边界以 [Agent Service 概述](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) 为准。

## 参考来源

- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：三类智能体的定义、Responses API 直接调用的范围、平台能力与服务支持边界。
