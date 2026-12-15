---
title: 调用入口、对照与错误处理
slug: aoai-responses-api
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-12-14
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
  - https://github.com/openai/openai-python
read_scope: 正文已读
---

# 调用入口、对照与错误处理

Azure OpenAI 的文本调用有两个入口：Responses API 与 Chat Completions。新应用优先使用 Responses API，已有应用可以继续使用 Chat Completions。本页对照两者的差异，列出调用失败时的处理方式，并说明何时重试。

第一次调用的完整步骤、SDK 安装与登录方法，以官方教程为准，见下方“实操”。

## 解决的典型问题

- 新应用应该选哪个调用入口。
- 调用返回 401、403、404 或 429 时，问题出在哪里。
- 哪些错误值得重试，重试时如何退避。

## 两个入口的对照

| 维度 | Chat Completions | Responses API |
| --- | --- | --- |
| 输入形式 | `messages` 数组，按角色列出对话 | `input` 参数 |
| 对话状态 | 客户端保存完整历史，每次请求回传 | 可由服务端保存响应，用 `previous_response_id` 串接，或把输出项放入下一次 `input` |
| 结构化输出的字段 | `response_format` | `text.format` |
| 函数调用的回传 | `role` 为 `tool` 的消息 | `function_call_output` 项，带 `call_id` |
| 内置工具 | 无 | 部分内置工具与多模态输入，见官方页面 |
| 新功能 | 部分较新的功能不在该接口中提供 | 支持较新的功能 |
| 适用场景 | 已有应用的维护 | 新应用的首选 |

推理模型的参数支持范围不同，以所用模型的说明为准。工具调用的格式对照见 [工具调用、结构化输出与嵌入](https://docs.lunalight.top/article/aoai-function-calling)。

## 前提

- 已部署一个模型，并记下部署名。请求中的 `model` 字段填部署名，不是模型名。
- 端点与密钥从部署详情页获取。端点格式以官方页面为准。
- 推荐使用 Microsoft Entra ID 认证。调用方需要在资源上具有相应角色，角色分配见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)。
- 还没有部署模型？先看 [入门：三步跑通](https://docs.lunalight.top/article/first-model-and-agent)。

## 实操

以下入口只做跳转，操作步骤以官方页面为准。

- [使用 Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：发送第一次请求，认证方式，多轮对话与内置工具。
- [使用 Chat Completions 处理聊天模型](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt)：`messages` 的结构、多轮对话与 `finish_reason`。
- [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：速率限制规则与 HTTP 429 的触发条件。

## 错误码对照

| 状态码 | 常见原因 | 处理 | 是否重试 |
| --- | --- | --- | --- |
| 400 | 请求格式错误，超出上下文长度，或被内容过滤拦截 | 核对错误信息中的校验内容，缩短输入或修正请求体 | 否 |
| 401 | 密钥无效，或 Entra ID 令牌的作用域不正确 | 检查密钥，或检查令牌的作用域与登录状态 | 否 |
| 403 | 当前身份缺少资源上的角色，或网络访问受限 | 检查角色分配与资源的网络设置 | 否 |
| 404 | 端点地址有误，或 `model` 填的不是部署名 | 核对端点与部署名 | 否 |
| 429 | 超出速率限制或配额，或服务暂时繁忙 | 退避后重试；规则见下方 | 是 |
| 500 及以上 | 服务端短暂故障 | 退避后重试；持续出现时查看服务运行状况 | 是 |

配额规则与申请方法见 [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits)。

## 重试要点

![图：请求失败后的处理路径，区分可重试错误与直接抛出的错误](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/aoai-error-handling-retry-01.png)

- 可以重试的错误是 429、超时与连接错误，以及 500 及以上的服务端错误。400、401、403、404 修正原因后再发送，重试不会改变结果。
- 退避的等待时间随重试次数递增，并加入随机抖动，避免多个客户端同时重试。若响应头给出了等待时间，优先采用。
- SDK 内置重试与应用层重试不要同时开启。二者叠加时，一次失败会触发多次请求。二者选其一。
- 失败的请求也会计入速率限制。重试间隔过短，会持续触发 429。
- 单次请求的超时时间按应用场景设置，并限制生成的输出长度，避免长时间等待。
- 完整的重试实现与参数，以官方配额页面和 SDK 文档为准。

## 清理

- Responses API 的响应保存在服务端一段时间，可以按响应 ID 删除。保存期限以官方页面为准。
- 删除部署或资源对计费的影响，见 [模型计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。

## 相关页面

- [工具调用、结构化输出与嵌入](https://docs.lunalight.top/article/aoai-function-calling)：工具调用的格式对照，结构化输出的规则，嵌入的调用方式。
- [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits)：配额池、429 的判断与申请增加。
- [部署类型与选型](https://docs.lunalight.top/article/foundry-deployment-types)：各部署类型的数据处理范围与计费方式。

## 限制

- 支持的模型、功能与区域因部署而异，以模型详情与部署类型页面为准。
- 响应的保存期限、内置工具与多模态输入的支持范围，以官方页面为准。
- 两种接口的参数与返回格式随版本变化，以官方页面为准。

## 参考来源

- [使用 Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：两种接口的能力范围、认证方式与删除响应的方法。
- [使用 Chat Completions 处理聊天模型](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt)：Chat Completions 的消息结构与多轮对话。
- [Manage Azure OpenAI in Microsoft Foundry Models quota](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota)：429 的类型、速率限制响应头与退避重试的写法。
- [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：速率限制规则与 HTTP 429 的触发条件。
- [openai-python（官方 SDK 仓库）](https://github.com/openai/openai-python)：SDK 的重试与超时参数。
