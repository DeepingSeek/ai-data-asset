---
title: 入门：三步跑通
slug: first-model-and-agent
category: 开始 > 开发者入门路线
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code
  - https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses
read_scope: 正文已读
---

# 入门：三步跑通

按三步从选服务走到第一次模型调用。每一步列出操作与预期结果，具体操作在链接的页面中完成。

## 前置条件

- 一个有效的 Azure 订阅，以及可访问的 Microsoft Foundry 项目。
- 按这条路线调用已部署的模型。没有部署时，先按官方快速入门“设置 Microsoft Foundry 资源”的说明完成资源创建与模型部署；其他免部署调用方式以[官方快速入门](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code)为准。
- 本机装有 Python。第 3 步的 SDK 与认证库安装方法见[官方教程：使用 Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)；其他开发环境按官方快速入门准备。
- 能以 `az login` 登录，且该账号对项目有访问权限。

## 三步

### 第 1 步：选服务

- 操作：阅读[如何选择 Azure AI 服务](https://docs.lunalight.top/article/choose-azure-ai-service)，判断需求是现成的 AI 能力，还是构建智能体与模型应用的平台。
- 预期结果：确定路径。单一能力使用 Foundry Tools 中的对应服务；需要推理、多轮对话或工具调用的，使用 Microsoft Foundry。

### 第 2 步：认识平台

- 操作：阅读[平台概览与能力地图](https://docs.lunalight.top/article/foundry-platform-overview)，在 Foundry 门户中打开项目，确认模型部署已存在。
- 预期结果：门户中能看到项目与模型部署。能说出智能体、模型、工具与知识、观测与评测、治理与安全各自的入口。

### 第 3 步：第一次模型调用

- 操作：按[官方教程：使用 Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)向已部署的模型发送一条文本请求。调用入口的对照与常见错误见[调用入口、对照与错误处理](https://docs.lunalight.top/article/aoai-responses-api)。
- 预期结果：请求成功返回一个完整的响应对象，其中包含模型生成的文本。文本内容随输入而变。

### 延伸：第一个提示词智能体

- 操作：按[创建 prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)创建智能体并完成多轮对话。
- 预期结果：智能体创建成功，第二轮提问能够接续第一轮的上下文。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 认证失败 | 重新执行 `az login`，确认账号对项目有访问权限。第 3 步的官方教程说明了认证方式。 |
| 找不到模型部署 | 核对项目名称与部署名。代码中的模型参数需与部署名一致。 |
| 模型在所选区域不可用 | 模型与部署类型的区域范围不同，见[部署类型](https://docs.lunalight.top/article/foundry-deployment-types)。 |
| 返回 429 或配额不足 | 查看[配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)，加入重试与退避后再试。 |

## 清理

- 不再需要的模型部署可在门户中删除。删除部署和资源对计费的影响见[计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。
- 删除资源组会删除其中的资源、项目与数据。只在确认不再需要时执行。
- Responses API 支持按 ID 删除存储的响应。默认保留期限见[官方说明](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)与[Responses API 调用入口与对照](https://docs.lunalight.top/article/aoai-responses-api)。

## 限制

- 此路线只给出步骤与预期结果，不含可运行代码。代码见第 3 步页面与官方快速入门。
- 快速入门的 SDK 包名、端点格式与认证方式随官方更新而变化，以官方页面为准。

## 参考来源

- [Foundry 快速入门（代码）](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code)：前置条件、SDK 调用与清理步骤。
- [Microsoft Foundry 概述](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)：平台定位与能力范围。
- [Use the Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：响应数据的保留与删除说明。
