---
title: 语音智能体（voice-based prompt agent）
slug: foundry-voice-agent
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: architecture-playbook
volatility: critical
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
  - https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent
read_scope: 正文已读
---

# 语音智能体（voice-based prompt agent）

语音智能体是提示词智能体的语音版本。你配置模型、指令、音频、问候语和工具，Foundry 负责语音编排。应用通过实时 WebSocket 与智能体对话，不需要自己托管语音识别、回合检测和语音合成的服务。

文本版见 [提示词智能体（prompt agent）](https://docs.lunalight.top/article/foundry-prompt-agent)。需要自带代码或自定义协议时，见 [托管智能体（hosted agent）](https://docs.lunalight.top/article/foundry-hosted-agent)。

## 为什么需要语音智能体

实时语音对话需要低延迟的音频链路：语音识别、回合检测、模型推理和语音合成要协同工作。自己搭建时，要运营多项服务，并处理用户打断、说话停顿和播报中断等问题。

语音智能体把这部分编排交给 Foundry，由 Foundry 通过 Voice Live 完成识别、回合管理、模型交互和语音合成。开发者关注的是智能体的指令、工具和业务流程。

## 什么时候选语音智能体

- 需要面向客户的实时口语交互，例如客服、呼叫中心或语音助手。
- 不想自己编排语音识别、回合检测和语音合成。
- 需要在浏览器中进行语音体验，或通过电话号码接入。

只需要文本对话时，选择 [提示词智能体](https://docs.lunalight.top/article/foundry-prompt-agent)。需要自定义语音编排或自己的协议时，选择 [托管智能体](https://docs.lunalight.top/article/foundry-hosted-agent)。

交互模式在创建智能体时选定，创建后不能更改。需要文本智能体时，另建一个。

## 工作方式

应用通过实时 WebSocket 连接智能体，而不是逐条发送文本请求。Foundry 管理智能体的生命周期和语音编排。

语音智能体支持两种模型架构：

| 架构 | 数据流 | 特点 |
| --- | --- | --- |
| 原生语音到语音（native speech-to-speech） | 音频 → 实时语音模型 → 语音回复 | 对话自然，延迟低。支持的设置和语音取决于所选模型 |
| 级联文本模型（cascaded text model） | 音频 → 语音识别 → 文本模型 → 语音合成 → 语音回复 | 文本模型和 Azure 语音的选择更广，可以精细控制转写、短语列表、回合检测和中间回复。每个阶段都会增加端到端延迟 |

典型的门户创建的语音智能体包括以下资源：

- Foundry 资源和项目。
- 一个版本化的语音提示词智能体。
- 托管的 Voice Live 模型，或符合条件的自部署模型。使用托管的 Voice Live 模型时，不需要单独部署音频模型。
- 按所选架构需要的 Foundry Tools 中的 Speech，用于转写或合成。
- Application Insights，用于追踪、监控和评测数据。
- 接入电话时需要的通道资源：Teams Phone 扩展需要 Azure Communication Services 和 Azure Event Grid；Twilio 需要 Twilio 项目连接。

## 定义的组成

| 配置项 | 说明 |
| --- | --- |
| 指令（instructions） | 定义智能体的行为和话术 |
| 模型 | 原生语音模型，或文本模型加语音链路。可用托管模型，也可用符合条件的自部署模型 |
| 音频 | 音频格式和参数，门户中可以查看默认值 |
| 转写与语言 | 通过 Foundry Tools 中的 Speech 完成转写，可配置语言和短语列表 |
| 语音与头像 | 选择语音。头像只在浏览器中提供视觉输出 |
| 问候语 | 会话开始时智能体的第一句话，可选 |
| 回合检测 | 决定何时判定用户说完 |
| 工具 | 与文本智能体相同，可以添加工具 |

## 预览功能

语音智能体已正式可用，部分功能仍为预览。下列功能需要先启用语音预览 opt-in：

| 预览功能 | 启用要求 |
| --- | --- |
| GPT-Live 定义、委派、会话与会话读取（`sub_protocol: "live"`） | 需要语音预览 opt-in |
| 内联子智能体与 Handoff（`subagent_type: "inline"`） | 需要语音预览 opt-in |
| SIP 绑定、地址与转接目标 | 绑定、转接、通话及通话任务的写入操作需要 opt-in |
| 电话外呼活动（Telephony campaigns） | 所有活动操作需要 opt-in |
| 通话后投递（`post_call`） | 需要语音预览 opt-in |

启用方式：调用预览操作时发送请求头 `Foundry-Features: VoiceAgents=V1Preview`。建立实时 WebSocket 连接时，可以使用该请求头，或使用查询参数 `foundry_features=VoiceAgents%3DV1Preview`。部分 SDK 辅助方法会自动添加请求头。

预览功能不提供服务级别协议（SLA），使用前需要核对其支持、安全、合规和可用性要求。语音 API 正式可用，不改变单独标注为预览的模型、监控或 WebRTC 能力的状态。

## 支持边界

下表是当前门户中的支持范围，以官方概述为准。

| 能力 | 当前边界 |
| --- | --- |
| 浏览器测试 | 支持，在智能体 playground 中进行 |
| 预览 Web 应用 | 智能体端点支持 Responses 协议时可用 |
| 电话号码 | 通过 Teams Phone 扩展或 Twilio 接入；直接 SIP 为预览 |
| Teams 与 Microsoft 365 Copilot 发布 | 语音布局中不显示文本智能体的标准卡片。不要把它描述为电话接入路径 |
| 头像 | 浏览器中通过 WebRTC 输出视觉内容；电话呼叫方只收到音频 |
| 监控 | 语音专用的摘要卡片、Token 分解和连接延迟图表需要 Application Insights |
| 追踪 | 使用单一的追踪视图，因为语音追踪没有 Responses API 的 `response_id` |
| 评测 | 支持整段会话评测，以及带音频评估器的模拟语音会话评测；不支持单轮评测 |
| 从追踪创建数据集 | 语音智能体暂不支持 |

## 可用性与计费

可用性取决于 Foundry 资源所在区域、所选模型和语音、订阅，以及是否启用预览功能。依赖某个具体模型前，先在门户中确认。

可能产生的费用包括：生成式 AI 模型的输入与输出、语音识别与合成、自定义语音的训练与托管、头像、Application Insights 的数据摄取与保留、Azure Communication Services 的通话与电话号码、Teams 和电话服务，以及连接的工具和数据服务。费用细节见官方的 [语音智能体计费](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-pricing)。

## 实操

官方教程按目录分组，以下入口按同样的分类列出，只做跳转，操作步骤以官方页面为准。

**快速入门（Quickstarts）**

- [Create a voice agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent)：门户、模板、SDK 或 azd 创建语音智能体。

**构建（Build）**

- [Build a voice agent with WebSocket](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/build-voice-agent)：通过实时 WebSocket 连接智能体。
- [Configure a voice agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-voice-agent)：模型、转写、语音、回合检测与工具。
- [Configure system tools](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-system-tools)：系统工具。
- [Connect with WebRTC (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/connect-voice-agent-webrtc)：通过 WebRTC 连接（预览）。
- [Use GPT-Live (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/gpt-live-integration)：GPT-Live 集成（预览）。
- [Send an image in a turn](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/send-image-input-voice-agent)：在一轮对话中发送图片。
- [Subagents: Overview](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-subagents)：子智能体概念。
- [Use a delegate subagent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-delegate-subagent-voice-agent)：委派子智能体。
- [Use an inline subagent (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-inline-subagent-voice-agent)：内联子智能体（预览）。
- [Integrate Teams Phone or Twilio](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-telephony-channels)：接入电话渠道。
- [Integrate a telephony channel via SIP (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-telephony-channels-sip)：通过 SIP 接入（预览）。
- [Place outbound calls and manage campaigns](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-outbound-calls)：外呼与活动管理（预览）。
- [Optimize a voice agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/optimize-voice-agent-instructions)：优化指令。
- [Best practices](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-best-practice)：语音智能体的最佳实践。
- [Tracing, monitoring, and evaluation](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-observability)：追踪、监控与评测。
- [Configure post-call delivery (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-voice-agent-post-call-delivery)：通话后投递（预览）。
- [Pricing](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/voice-agent-pricing)：语音智能体计费。

**部署与发布（Deploy and share）**

- [Deploy and share](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/voice-agent-channels-publish)：发布与共享。
- [Deploy a GPT Live voice agent with the Azure Developer CLI](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-gpt-live-agent)：用 azd 部署 GPT-Live 语音智能体。
- [Deploy a hosted voice agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-voice-agent-cli)：部署托管语音智能体。



## 相关页面

- [提示词智能体（prompt agent）](https://docs.lunalight.top/article/foundry-prompt-agent)：文本版的定义与运行方式。
- [托管智能体（hosted agent）](https://docs.lunalight.top/article/foundry-hosted-agent)：自带代码与协议时的选择。
- [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)：提示词、语音与托管智能体的选择。

## 参考来源

- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：语音智能体的定义、架构、资源、预览功能、支持边界与计费。
- [Quickstart: Create a voice-based prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent)：创建步骤、交互模式的创建时限制与排错。
