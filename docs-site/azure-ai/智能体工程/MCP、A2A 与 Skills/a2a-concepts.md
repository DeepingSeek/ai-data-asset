---
title: A2A 协议概念
slug: a2a-concepts
category: 智能体工程 > MCP、A2A 与 Skills
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: high
sources:
  - https://a2a-protocol.org/latest/
  - https://a2a-protocol.org/latest/%74opics/key-concepts/
  - https://a2a-protocol.org/latest/%74opics/streaming-and-async/
  - https://a2a-protocol.org/latest/specification/
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent
read_scope: 正文已读
---

# A2A 协议概念

A2A（Agent2Agent）是用于不同智能体应用之间通信与互操作的开放协议。调用方可以发现远程智能体、委派任务并获取任务状态或结果，同时不需要了解对方的内部实现。

## 核心对象

| 对象 | 含义 |
| --- | --- |
| Agent Card | 描述智能体身份、能力、端点、技能与认证要求的 JSON 元数据，供客户端发现并连接 |
| Task | 有自身标识与生命周期的工作单元，可跟踪长时任务和多轮交互 |
| Message | 客户端与智能体之间的一次通信，角色为 user 或 agent，可包含一个或多个 Part |
| Part | Message 或 Artifact 的内容单元，可承载文本、文件链接、内联字节或结构化数据 |
| Artifact | 任务执行中产生的结果，例如文件或结构化数据 |
| Context（contextId） | 服务端生成的标识，用于关联相关 Task 并延续交互上下文 |

A2A 客户端是代表用户发起通信的应用、服务或智能体。A2A 服务器是对外提供协议端点的远程智能体；其内部实现对调用方不可见。

- A2A 规范定义 JSON-RPC、gRPC 和 HTTP+JSON/REST 等协议绑定，具体绑定需由通信双方共同支持。
- 获取长时任务状态与结果的方式包括轮询、Server-Sent Events（SSE）流式更新和推送通知（webhook）。推送通知到达后，客户端可以查询任务的最新状态。
- 客户端通过 Agent Card 发现远程智能体。认证要求可在 Agent Card 中声明；凭据随协议请求传递。

![图：A2A 客户端发现远程智能体、发送消息、获取 Task 状态与 Artifact 的典型交互示意](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/a2a-concepts-01.png)

## 与 MCP 的边界

| 协议 | 连接的对象 | 典型用途 |
| --- | --- | --- |
| MCP | AI 应用与工具、API、数据 | 为智能体接入上下文与可执行动作 |
| A2A | 智能体与其他智能体 | 委派子任务并交换任务状态或结果 |

A2A 与 MCP 可以配合使用：智能体通过 MCP 获取数据或调用工具，再通过 A2A 把子任务委派给另一个智能体。协议分工见 [A2A 官方概览](https://a2a-protocol.org/latest/)。

## 与多智能体编排的边界

A2A 规定智能体之间如何通信，不决定任务如何拆分、由谁协调或按什么顺序调用。编排模式与选型见[单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)。

## 何时需要，何时不需要

适合使用 A2A 的情况：

- 智能体由不同团队、框架或平台构建，需要互相发现和调用。
- 被调用方不公开内部记忆、工具和实现逻辑，只提供协议端点。
- 委派任务需要持续跟踪状态或返回异步结果。

不需要 A2A 的情况：

- 只需要模型调用工具或读取数据，使用 MCP 或工具调用即可。
- 子智能体位于同一应用中，可以由应用代码直接调用。
- 系统只有一个智能体，也没有跨智能体通信需求。

## 失败模式

- **能力发现失败**：Agent Card 无法读取，或卡片中的技能与实际能力不符。调用前检查卡片中的能力声明，并在执行前处理远程调用失败。
- **任务状态不一致**：调用方与远程智能体对 Task 状态的判断不同。以 Task 当前状态为准，不依赖单条消息的到达顺序。
- **身份与授权在委派链中丢失**：中间智能体替换调用凭据后，下游智能体可能只能识别中间环节的身份。需要把调用链各跳的身份与授权范围纳入设计。

## 平台支持

Foundry Agent Service 支持入站和出站 A2A：

- **入站**：提示词智能体可暴露为 A2A 端点，并需要使用 Responses 协议。入站请求需要 Microsoft Entra ID 身份验证；不支持密钥认证或匿名访问。端点目前只支持文本内容，不支持 SSE 流式响应。配置步骤见[启用入站 A2A](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint)。
- **出站**：Foundry 智能体可通过 A2A 工具调用远程端点。项目连接支持按目标端点配置身份验证，例如密钥、OAuth 或托管标识。连接方式见[连接远程 A2A 端点](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent)。

## 限制

- A2A 规范与平台支持范围会变化，协议绑定、消息类型和认证方式以[A2A 官方规范](https://a2a-protocol.org/latest/specification/)及平台文档为准。
- Foundry 入站端点只支持文本内容，不支持 SSE 流式响应；协议层能力不等同于 Foundry 端点的支持范围。
- 核心对象定义为概述；需要精确字段时，查阅[A2A 核心概念](https://a2a-protocol.org/latest/%74opics/key-concepts/)和规范。

## 参考来源

- [A2A Protocol](https://a2a-protocol.org/latest/)：A2A 的定位及其与 MCP 的分工。
- [Core Concepts](https://a2a-protocol.org/latest/%74opics/key-concepts/)：客户端、远程智能体、Agent Card、Task、Message、Part、Artifact 与 Context。
- [Streaming & Asynchronous Operations](https://a2a-protocol.org/latest/%74opics/streaming-and-async/)：SSE 流式更新与推送通知。
- [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/)：协议绑定、Task 查询与轮询方式。
- [Foundry Agent Service 概览](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：Foundry Agent Service 的 A2A 支持概况。
- [启用入站 A2A](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint)：入站端点的协议、认证与支持边界。
- [连接远程 A2A 端点](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent)：出站 A2A 工具的连接与认证配置。
