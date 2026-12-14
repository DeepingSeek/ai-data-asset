---
title: 模型路由（Model Router）
slug: foundry-model-router
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router
read_scope: 正文已读
---

模型路由用一个模型名接收所有请求，由路由模型按每个请求的难度，从模型池中挑选实际作答的模型。它适合请求难度差异大、或希望先用一个入口观察成本与质量的场景；需要稳定、可复现输出的场景应直接部署单一模型。

![图：模型路由总览。应用、智能体或编程工具调用 auto 或路由部署，路由按所选模式在模型池中选出一个模型作答，响应中标明实际作答的模型。（来源：What is model router in Microsoft Foundry?）](https://learn.microsoft.com/en-us/azure/foundry/openai/media/model-router/model-router-overview.png)

## 解决的典型问题

- 简单分类与复杂推理混在同一接口里，固定一个模型时，要么成本偏高，要么能力不够。
- 智能体的每一步、编程工具的每次请求所需的模型能力不同，希望逐次选择。
- 上线前想在多个模型之间比较质量、成本与延迟，再决定固定哪个模型。

## 适用与不适用

| 情况 | 判断 |
| --- | --- |
| 请求难度混杂，业务能接受同一任务由不同模型作答 | 适合 |
| 智能体或编程工具按步骤调用，各步所需能力不同 | 适合 |
| 需要固定模型版本，保证输出一致并便于回归测试 | 不适合，直接部署单一模型 |
| 需要音频输入 | 不适合，路由只依据文本做决策，音频输入不支持，应直接部署对应模型 |
| 需要超长上下文 | 需谨慎，见下文“限制” |
| 需要使用 Claude 模型 | 需先在同一 Foundry 资源中部署对应的 Claude 模型，路由才会选择它 |

## 工作方式

| 环节 | 说明 |
| --- | --- |
| 路由 | 路由模型评估每个请求的复杂度，在模型池中选出一个模型作答。 |
| 模型池 | 由 OpenAI、Anthropic、Microsoft AI、xAI、DeepSeek、Meta 等提供方的模型组成。池中模型随上线与退役变化，以官方页面的模型列表为准。 |
| 响应 | 响应中的 `model` 字段标明实际作答的模型，便于审计与成本归因。 |
| 失败转移 | 所选模型返回可重试错误时，路由会自动转到次优模型，无需额外配置。 |

## 两种使用方式

| 方式 | 适合 | 说明 |
| --- | --- | --- |
| Auto | 快速起步、原型验证、低流量 | 把 `model` 设为 `auto`，无需部署，按默认的 Balanced 模式路由。 |
| 自有路由部署 | 生产流量、独立速率限制、自定义路由模式或模型子集、自定义内容过滤器、Data Zone Standard | 部署 `model-router` 后，用部署名作为 `model` 调用。 |

两种方式的调用方式相同。通常先用 Auto 验证，再把 `model` 改为部署名。

## 路由模式

路由模式决定质量与成本之间的取舍。

| 模式 | 选择倾向 | 适合 |
| --- | --- | --- |
| Balanced（默认） | 在接近最佳质量的模型中，选成本最低者 | 多数工作负载 |
| Quality | 选质量最高的模型，不考虑成本 | 法律审阅、医疗摘要、复杂推理等关键任务 |
| Cost | 允许的质量范围更宽，选成本最低者 | 高流量、预算敏感的任务，如内容分类、简单问答 |

模式可在部署上设定，也可对单次请求覆盖。具体的控制方式与当前可用状态，以官方页面为准。

## 计费与数据

- 费用由两部分组成：按输入令牌收取的路由费，加上所选模型的用量费。由自有预留（PTU）部署的 OpenAI 模型承接的请求，只收路由费。费率以官方价格页为准。
- 路由会分析提示词以决定路由，但不保存提示词。
- 内容过滤器设在路由部署上，作用于该部署的全部流量，不按底层模型分别设置。
- Auto 的数据始终按 Global Standard 方式处理。有数据驻留要求时，应使用自有路由部署，并选择 Data Zone Standard，部署类型的范围见 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。

## 选择路径

1. 先用单一模型跑通业务，记录质量、成本与延迟的基线。
2. 用自己的提示词，在路由与基线模型之间做比较。官方建议在切换生产流量前完成这一步。
3. 比较通过后，原型阶段使用 Auto；生产流量改用自有路由部署，并设定路由模式与模型子集。
4. 按 [如何选择部署方式](https://docs.lunalight.top/article/foundry-choose-deployment) 确认数据处理范围与部署类型。

## 限制

| 限制 | 说明 | 处理方式 |
| --- | --- | --- |
| 上下文窗口 | 有效上下文窗口取模型池中最小的那个。超长请求只有被路由到支持它的模型时才会成功。 | 需要长上下文时，把模型子集限制为长上下文模型。 |
| 输入类型 | 支持文本与图像输入，但路由决策只基于文本。 | 音频输入直接使用对应模型部署。 |
| 可选参数 | 所选模型不支持的参数会被丢弃，例如推理模型上的 `temperature`。 | 需要强制保留某些参数时，使用官方页面中的路由控制选项。 |
| 配额 | 路由部署的 TPM 与 RPM 限制作用于它路由的全部请求。Auto 的限制单独计算。 | 配额规则见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)。 |
| 前置条件 | Claude 模型需在同一资源中先行部署；Fireworks 模型需订阅级别启用。 | 按官方页面完成前置配置。 |
| 区域 | 并非所有区域都可用，Azure Government 不可用。 | 以官方页面的区域列表为准。 |

## 实操

官方教程按主题分组，以下入口按同样的分类列出，只做跳转，操作步骤以官方页面为准。

**快速开始**

- [Quickstart: Get started](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router)：用 Auto 或部署名发出第一条请求。

**部署与配置**

- [Deploy and configure](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-configure)：部署路由、设置路由模式、模型子集与内容过滤器。

**构建与调用**

- [Call model router](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-apis)：Responses、Chat Completions 与 Messages 三种接口的调用方式。
- [Control routing per request](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-routing-controls)：对单次请求指定路由模式与参数要求。
- [Keep a conversation on one model](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-session-affinity)：多轮对话与智能体循环中保持同一模型。

**集成**

- [Use with agents and coding tools](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-agents)：作为智能体框架与编程工具的模型使用。
- [Use with AI Gateway](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-ai-gateway)：通过 AI Gateway 别名使用自动模型选择。

**运行与治理**

- [Evaluate](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/evaluate-model-router)：上线前比较路由与基线模型。
- [Monitor](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/monitor-model-router)：查看实际模型分布与成本对比。
- [Govern with Azure Policy](https://learn.microsoft.com/en-us/azure/foundry/how-to/model-router-policy)：用策略限制可用模型。

**排错**

- [Troubleshoot](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-troubleshoot)：常见错误与处理方式。

## 相关页面

- [如何选择部署方式](https://docs.lunalight.top/article/foundry-choose-deployment)：固定单一模型时的部署类型选择。
- [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)：各部署类型的数据处理范围与计费方式。
- [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)：路由部署的配额池与 429 处理。
- [计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)：按令牌计费与预留计费的差异。
- [Responses API](https://docs.lunalight.top/article/aoai-responses-api) 与 [Chat Completions](https://docs.lunalight.top/article/aoai-chat-completions)：路由部署支持的两种调用接口。

## 参考来源

- [What is model router in Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router)：路由原理、使用方式、路由模式、接口格式、数据与计费概览。模型列表、区域、版本、价格以及各功能的细节，以官方的子页面为准。
