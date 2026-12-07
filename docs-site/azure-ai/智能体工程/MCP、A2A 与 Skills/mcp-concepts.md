---
title: MCP 概念
slug: mcp-concepts
category: 智能体工程 > MCP、A2A 与 Skills
type: Post
status: Published
last_synced_at: 2026-11-29
content_role: architecture-playbook
volatility: high
sources:
  - https://modelcontextprotocol.io/
  - https://modelcontextprotocol.io/docs/learn/architecture
  - https://a2a-protocol.org/latest/
read_scope: 正文已读
---

# MCP 概念

MCP（Model Context Protocol，模型上下文协议）是一个开源标准，用于把 AI 应用连接到外部的数据源、工具与工作流。官方把它比作 AI 应用的 USB-C 接口：统一接口，一次实现，多处接入。

## 解决的典型问题

- 每个 AI 应用都要为外部系统单独写集成，能否只实现一次？见本节下方段落。
- 一个 MCP 服务器能否被多个客户端共用？见“传输方式”。
- MCP 与 Tool calling、Skills、A2A 有什么区别？见“与相邻概念对比”。

没有统一协议时，每个 AI 应用都要为每个外部系统单独写集成。使用 MCP 后，服务器只需实现一次协议，任何支持 MCP 的客户端都能使用它；智能体也可以通过同一套协议接入相同的工具与数据。

## 核心角色

| 角色 | 说明 | 示例 |
| --- | --- | --- |
| Host（宿主） | 承载 AI 应用，负责协调一个或多个 client | 编码助手、IDE 等 AI 应用 |
| Client（客户端） | 与一个 server 保持专用连接，从 server 获取上下文 | Host 为每个 server 创建一个 client |
| Server（服务器） | 向 client 提供上下文，可在本地或远程运行 | 本地文件系统服务器、远程监控服务的 MCP 服务器 |

![图：Host 内的每个 Client 与一个 Server 保持专用连接，本地 Server 经 stdio 连接，远程 Server 经 Streamable HTTP 连接](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/mcp-concepts-01.png)

## 协议原语（primitives）

| 原语 | 由谁提供 | 作用 |
| --- | --- | --- |
| Tools | Server | 可执行的动作，例如查询数据库、调用 API |
| Resources | Server | 上下文数据，例如文件内容、数据库表结构 |
| Prompts | Server | 可复用的交互模板 |
| Elicitation | Client | Server 向用户请求补充信息或确认操作 |

客户端通过 `*/list` 发现可用原语（例如 `tools/list`），再通过 `tools/call` 等方法执行。列表可以动态变化。

## 传输方式

| 传输 | 适用场景 | 特点 |
| --- | --- | --- |
| stdio | 同一台机器上的本地进程 | 无网络开销，通常只服务一个 client |
| Streamable HTTP | 远程服务器 | 客户端用 HTTP POST 发送消息，可选 SSE 流式返回；可服务多个 client。官方建议使用 OAuth 获取认证令牌。 |

## 通知与订阅

服务器可以在状态变化时向客户端发送通知，例如工具列表变化，通知以 JSON-RPC 通知形式发送，不需要响应。

- 变更通知是可选的：客户端需通过长连接的 `subscriptions/listen` 请求声明要接收的通知类型，服务器只推送已声明的类型。
- 投递是尽力而为的，不保证每条通知都送达。客户端仍需通过轮询或定期刷新保证结果的新鲜度。

## 与相邻概念对比

| 概念 | 与 MCP 的关系 |
| --- | --- |
| Tool calling | 模型请求调用工具的机制；MCP 可以把外部服务器的工具提供给该机制使用。见 [Tool calling 概念](https://docs.lunalight.top/article/agents-tool-calling) |
| Skills | 打包的指令、脚本与资源；与 MCP 面向不同层面。见 [Skills 概念](https://docs.lunalight.top/article/skills-concepts) |
| Foundry toolbox | 在 Foundry 中把多种工具（包括 MCP 服务器）组合为受管端点，产品说明见 [Foundry toolbox](https://docs.lunalight.top/article/foundry-toolbox) |

A2A 连接的是智能体与其他智能体，与 MCP 的分工见 [A2A 协议概念](https://docs.lunalight.top/article/a2a-concepts)。

## 使用 MCP 的检查项

- 只连接可信的 MCP 服务器。远程服务器要确认其来源与认证方式。
- 只暴露任务所需的工具子集，有副作用的工具调用需人工确认。工具返回内容的防护与工具调用的控制见 [Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection) 与 [工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection)。
- 工具参数的校验与安全建议见 [Tool calling 概念](https://docs.lunalight.top/article/agents-tool-calling)。

## 失败模式

- 工具列表过期：变更通知是尽力而为的投递，客户端可能仍持有已被移除的工具，或漏掉新增的工具。应按“通知与订阅”一节定期刷新或轮询 `tools/list`。
- 工具名称不匹配：`tools/call` 的 `name` 必须与 `tools/list` 返回的名称完全一致。未先发现工具就凭记忆或其他来源拼写名称，调用会失败。
- 传输方式不匹配：stdio 服务器通常只服务一个客户端，给多个宿主共用会超出其设计范围。需要服务多个客户端时，应选用 Streamable HTTP。

## 限制

- MCP 只规定上下文交换协议，不规定 AI 应用如何使用模型或管理上下文。
- Roots、Sampling 与协议日志已在规范中标为弃用，替代做法见 [MCP 架构](https://modelcontextprotocol.io/docs/learn/architecture)。
- 协议变化较快，具体的协议版本与各语言 SDK 的 API 以 [MCP 官网](https://modelcontextprotocol.io/) 的规范与 SDK 文档为准。

## 参考来源

- [What is MCP（MCP 官网）](https://modelcontextprotocol.io/)：MCP 的定位、用途与基本概念。
- [MCP 架构](https://modelcontextprotocol.io/docs/learn/architecture)：角色、协议原语、传输方式与通知机制。
- [A2A 概览](https://a2a-protocol.org/latest/)：A2A 的定位，以及它与 MCP 的分工。
