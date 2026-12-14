---
title: 如何选择部署方式
slug: foundry-choose-deployment
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
read_scope: 正文已读
---

选定模型后，部署类型决定推理数据的处理范围、计费方式和延迟特征。默认从 Global Standard 开始，只有出现明确理由时才换类型。

## 选型前先确认的维度

| 维度 | 需要确认的内容 |
| --- | --- |
| 模型来源 | 由 Azure 直接销售，还是合作伙伴与社区模型。两者的支持方和服务级别不同，以模型卡片为准。 |
| 部署选项 | 无服务器 API（由 Microsoft 托管推理端点，适用部署类型）还是托管计算（部署到专用计算，按计算资源计费，不使用部署类型）。 |
| 区域可用性 | 目标模型与版本，在目标区域和目标部署类型下是否可用。逐模型核对。 |
| 版本状态 | 目标模型版本是否适用于生产和当前订阅。 |
| 功能与推理任务 | 工具调用、视觉、音频，以及聊天补全、向量嵌入等推理任务，在模型卡片中核对。 |

## 选择流程

1. 确认数据驻留要求：没有限制、必须留在某个数据区（美国、欧盟、亚太），还是必须留在某个 Azure 地理区域。
2. 确认流量形态。流量波动大时用按令牌计费；稳定的高用量用预留（Provisioned）；可以异步时用批处理（Batch）。
3. 确认延迟要求。需要稳定的延迟时，考虑预留类型。
4. 在模型的可用性信息中，核对该模型在目标区域和目标部署类型下可用。
5. 从 Global Standard 开始。只有数据驻留、预留吞吐或批处理有明确需要时，才切换类型。
6. 在部署对话框中确认部署类型、区域，以及显示的计费提示。

![图：部署方式选择路径，先确定部署形态；无服务器 API 再按数据驻留要求由宽到窄选择 Global、Data Zone 或单区域的部署类型，需要预留吞吐时对应 Provisioned 类型](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-choose-deployment-02.png)

## 选型表

| 需求 | 建议部署类型 |
| --- | --- |
| 默认起点，多数通用负载，按令牌计费 | Global Standard |
| 数据可在任意区域处理，需要预留的可预测吞吐 | Global Provisioned |
| 数据必须留在某个数据区 | Data Zone Standard；需要预留吞吐时用 Data Zone Provisioned |
| 数据必须留在某个 Azure 地理区域 | Standard；需要预留吞吐时用 Regional Provisioned（需模型支持） |
| 大批量、非实时的异步任务 | Global Batch 或 Data Zone Batch（需模型支持） |
| 微调模型的临时评估 | Developer（无 SLA） |

各类型的数据处理范围、计费方式和区域检查要点，见 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。

## 配额超限时

先确认所用部署类型的配额池范围，再决定怎么处理。

![图：配额超限时先确认配额池范围，再按重试、申请与评估其他类型的顺序处理](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-choose-deployment-01.png)

- **Global Standard**：同一模型与版本的部署共享订阅内所有区域的配额池。换区域不会增加可用配额。
- **Data Zone Standard**：配额池按数据区划分。换到另一个数据区会改变数据处理范围，不能当作配额问题的解决办法。
- **Provisioned（预留）**：PTU 配额按订阅、区域和部署类型分别计算。换区域需要重新确认配额与容量。

处理顺序：先按 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) 中的 429 步骤做重试与用量检查；需要更多配额时提交申请；配额和容量都不满足时，再评估改用其他部署类型。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 部署类型不可选 | 模型不支持该类型 | 换部署类型或换区域，以模型的可用性信息为准。 |
| 返回 429 或配额不足 | 所在配额池的每分钟请求数或令牌数已用完 | 确认配额池范围，按配额页的 429 步骤处理。 |
| 区域不可用 | 模型未在所选区域部署 | 从模型的区域列表中选择可用区域。 |
| 预留容量不可用 | 该区域没有可用的 PTU 容量 | 换区域，或改用 Global Provisioned 扩大可用范围。 |

## 验证

- 部署页面显示的部署类型与选型一致。
- 区域符合数据驻留要求。
- 用一条简短请求调用部署，能返回结果。
- 在计费与配额页面能找到对应的部署记录。

## 限制

- 部分模型不支持全部部署类型。
- 价格、配额数值、批处理折扣、Data Zone 覆盖的区域清单、Developer 类型的生命周期，以官方页面为准。

## 相关页面

- [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)：各部署类型的数据处理范围、计费方式与区域检查要点。
- [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)：配额池范围、等级与 429 处理。
- [计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)：按令牌计费与预留 PTU 计费的差异。
- [模型路由（Model Router）](https://docs.lunalight.top/article/foundry-model-router)：不固定单一模型、由路由按请求选择模型时的方式与限制。

## 参考来源

- [Understanding deployment types in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：部署类型、数据处理范围与计费方式。
- [Microsoft Foundry Models overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview)：模型来源、部署选项与目录。
- [Deployment overview for Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview)：部署与服务端点，托管计算与无服务器 API 的区别。
- [Azure OpenAI in Microsoft Foundry Models 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：配额池范围与等级规则。
