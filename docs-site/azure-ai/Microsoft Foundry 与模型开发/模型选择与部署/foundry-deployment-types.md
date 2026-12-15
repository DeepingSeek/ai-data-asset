---
title: 部署类型与选型
slug: foundry-deployment-types
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-14
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability
  - https://learn.microsoft.com/en-us/azure/foundry/reference/region-support
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
read_scope: 正文已读
---

部署类型决定推理数据在哪里处理、延迟特征和配额池。选定模型后，用本页确定部署类型。默认从 Global Standard 开始，只有出现明确理由时才换类型。计费方式见 [模型计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。

## 适用与不适用

适用：模型已经选定，需要决定用哪种部署类型。

不适用：还在比较模型（见 [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)）；模型是开源或自定义权重、需要专用加速器（见本页的托管计算对比）。

## 选型前先确认的维度

| 维度 | 需要确认的内容 |
| --- | --- |
| 模型来源 | 由 Azure 直接销售，还是合作伙伴与社区模型。两者的支持方和服务级别不同，以模型卡片为准。 |
| 部署选项 | 无服务器 API（由 Microsoft 托管推理端点，适用本页的部署类型）还是托管计算（部署到专用计算，不使用本页的部署类型）。 |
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

## 部署类型一览

每种类型的数据处理范围和典型用途如下。选择时按“何时选”一列对照需求。

| 部署类型 | 数据处理范围 | 何时选 |
| --- | --- | --- |
| Global Standard | 任意 Azure 区域 | 多数通用负载的默认起点，按令牌计费，配额池最大 |
| Global Provisioned | 任意 Azure 区域 | 数据可在任意区域处理，需要预留的可预测吞吐，延迟波动较小 |
| Global Batch | 任意 Azure 区域 | 大批量、非实时的异步任务（需模型支持） |
| Data Zone Standard | 数据区内 | 数据必须留在某个数据区，流量波动较大 |
| Data Zone Provisioned | 数据区内 | 数据必须留在某个数据区，同时需要预留吞吐 |
| Data Zone Batch | 数据区内 | 数据区内的异步任务（需模型支持） |
| Standard | Azure 地理区域内 | 数据必须留在某个地理区域，低用量或突发流量 |
| Regional Provisioned | Azure 地理区域内 | 数据必须留在某个地理区域，同时需要预留吞吐（需模型支持） |
| Developer | 任意 Azure 区域 | 仅用于微调模型的临时评估。无 SLA，没有数据驻留保证，生命周期较短 |

SKU 代码见 [部署类型官方页面](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)。

![部署类型参考图（来源：Understanding deployment types in Microsoft Foundry Models）](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/media/add-model-deployments/models-deploy-deployment-type.png)

## 数据处理范围

| 范围 | 推理数据的处理方式 |
| --- | --- |
| Global（全球） | 可能在部署了该模型的任意区域处理 |
| Data Zone（数据区） | 只在数据区内处理。数据区有美国、欧盟、亚太三个。欧盟数据区遵循 Azure EU Data Boundary，可包含 EFTA 国家（如挪威、瑞士）的区域 |
| Standard 与 Regional Provisioned | 在指定的 Azure 地理区域内处理。运维上可能在该地理区域内的区域之间流转 |

静态存储的数据始终保留在指定的 Azure 地理区域内。上表说的是推理数据的处理位置，两者不要混为一谈。

![图：推理数据的处理位置随部署类型变化，静态数据始终保留在所选地理区域内](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-deployment-types-01.png)

Microsoft 可能在不通知的情况下向数据区增加区域。当前的数据区区域清单见官方页面。

## 区域检查要点

同一区域也不是所有模型版本都上线，区域表又按部署类型分别列出，因此需要逐项核对：

1. 目标模型与版本，是否在目标区域的目标部署类型中可用。模型的区域可用性见 [直接销售模型的区域可用性](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability)。
2. 订阅在该区域是否有足够配额。配额与容量规则见 [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits)。
3. 依赖的 Foundry 功能（如 Agent 服务、内容安全、语音）是否也在该区域可用。各功能的区域限制见 [功能区域](https://learn.microsoft.com/en-us/azure/foundry/reference/region-support)。
4. 是否有数据驻留要求，据此选择 Global、Data Zone 还是 Regional。

新部署类型按 Global、Data Zone、地理区域的顺序上线。地理区域类型的上线时间没有保证。

![图：新部署类型的上线顺序，Global Standard 先行，Global Provisioned 随后，Data Zone 再扩展，地理区域类型按容量最后上线（来源：Foundry Models 生命周期与支持政策）](https://learn.microsoft.com/en-us/azure/foundry/openai/media/concepts/lifecycle-availability-rollout.png)

## 配额超限时

先确认所用部署类型的配额池范围，再决定怎么处理。

![图：配额超限时先确认配额池范围，再按重试、申请与评估其他类型的顺序处理](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-choose-deployment-01.png)

- **Global Standard**：同一模型与版本的部署共享订阅内所有区域的配额池。换区域不会增加可用配额。
- **Data Zone Standard**：配额池按数据区划分。换到另一个数据区会改变数据处理范围，不能当作配额问题的解决办法。
- **Provisioned（预留）**：PTU 配额按订阅、区域和部署类型分别计算。换区域需要重新确认配额与容量。

处理顺序：先按 [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits) 中的 429 步骤做重试与用量检查；需要更多配额时提交申请；配额和容量都不满足时，再评估改用其他部署类型。

## 托管计算与无服务器部署

同一个模型能用哪种部署选项，由模型提供方决定。Foundry 会根据所选模型展示可用选项，两者的差别如下。

| 对比项 | 无服务器部署（Serverless API） | 托管计算（Managed compute） |
| --- | --- | --- |
| 适合的模型 | 所有 Foundry Models，包括 Azure 直销模型和部分合作伙伴与社区模型 | 开源、合作伙伴、行业或自定义权重模型 |
| 运行位置 | Microsoft 托管的端点，按令牌或预留吞吐提供 | 由 Foundry 管理的专用 GPU 容量 |
| 数据处理范围 | 全球、数据区或地理区域，按部署类型选择 | 全球或数据区 |
| 配额 | 按模型与部署类型的配额池分配 | 按加速器类型与范围单独申请，与虚拟机配额分开 |
| 计费 | 按令牌，或预留吞吐单位（PTU） | 按小时计费 |
| 内容过滤 | 内置，可配置 | 不在部署的数据路径中，需自行调用 Azure AI 内容安全 API |

![图：托管计算与无服务器 API 的服务边界对比，推理端点与计算资源的归属不同（来源：Foundry Models 概览）](https://learn.microsoft.com/en-us/azure/foundry-classic/media/explore/platform-service-cycle.png)

## 通过 IaC 部署时

部署的 `sku.name` 决定部署类型，进而决定数据处理范围。同一模型用 Standard 与 GlobalStandard 声明时，数据处理范围不同，两者不能互相替代。

官方页面给出了可用 Azure Policy 限制部署 SKU 的示例策略。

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
- 在计费与成本页面能找到对应的部署记录。

## 限制

- 部分模型不支持全部部署类型。
- 即时访问（instant access）可按模型名直接调用，无需创建部署；调用方式与支持范围见[模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)的“调用方式”一节和官方页面。
- Developer 类型的生命周期、Provisioned 的 PTU 要求与可用容量，以官方页面为准。
- 价格、配额数值、批处理折扣与 Data Zone 覆盖的区域清单，以定价页面和官方页面为准。
- 中国区的模型与部署可用性不在本页范围内，以官方区域页面为准。

## 相关页面

- [模型计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)：各部署类型的计费单位、预留与承诺。
- [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits)：配额池范围、等级与 429 处理。
- [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)：选模型、调用方式与版本退役。
- [模型路由（Model Router）](https://docs.lunalight.top/article/foundry-model-router)：不固定单一模型、由路由按请求选择模型时的方式与限制。

## 参考来源

- [Understanding deployment types in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：部署类型、SKU 代码、数据处理范围、Azure Policy 示例。
- [Deployment overview for Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview)：部署与服务端点，托管计算与无服务器 API 的区别。
- [Microsoft Foundry Models overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview)：模型来源、部署选项与目录。
- [直接销售模型的区域可用性](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability)：各部署类型的区域表。
- [功能区域](https://learn.microsoft.com/en-us/azure/foundry/reference/region-support)：Foundry 项目与各功能的区域限制。
- [Azure OpenAI in Microsoft Foundry Models 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：配额池范围与等级规则。
