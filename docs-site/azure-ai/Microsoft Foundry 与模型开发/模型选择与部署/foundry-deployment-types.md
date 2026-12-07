---
title: 部署类型与区域范围
slug: foundry-deployment-types
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability
  - https://learn.microsoft.com/en-us/azure/foundry/reference/region-support
read_scope: 正文已读
---

部署类型决定推理数据在哪里处理、按什么方式计费，以及延迟特征。本页列出各类型的数据处理范围和计费方式，并给出区域检查要点。选型流程见 [如何选择部署方式](https://docs.lunalight.top/article/foundry-choose-deployment)。

## 部署类型一览

| 部署类型 | 数据处理范围 | 计费方式 | 典型用途 |
| --- | --- | --- | --- |
| Global Standard | 任意 Azure 区域 | 按令牌 | 通用负载，默认起点，配额池最大 |
| Global Provisioned | 任意 Azure 区域 | 预留 PTU | 可预测的高吞吐，延迟波动较小 |
| Global Batch | 任意 Azure 区域 | 批处理折扣 | 大规模异步任务 |
| Data Zone Standard | 数据区内 | 按令牌 | 数据区合规 |
| Data Zone Provisioned | 数据区内 | 预留 PTU | 数据区合规加可预测吞吐 |
| Data Zone Batch | 数据区内 | 批处理折扣 | 数据区内的异步任务 |
| Standard | Azure 地理区域内 | 按令牌 | 地域合规，低用量或突发流量 |
| Regional Provisioned | Azure 地理区域内 | 预留 PTU | 地域合规加吞吐 |
| Developer | 任意 Azure 区域 | 按令牌 | 仅用于微调模型的评估。生命周期较短，没有数据驻留保证与 SLA |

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
2. 订阅在该区域是否有足够配额。配额与容量规则见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)。
3. 依赖的 Foundry 功能（如 Agent 服务、内容安全、语音）是否也在该区域可用。各功能的区域限制见 [功能区域](https://learn.microsoft.com/en-us/azure/foundry/reference/region-support)。
4. 是否有数据驻留要求，据此选择 Global、Data Zone 还是 Regional。

新部署类型按 Global、Data Zone、地理区域的顺序上线。地理区域类型的上线时间没有保证。

## 通过 IaC 部署时

部署的 `sku.name` 决定部署类型，进而决定数据处理范围。同一模型用 Standard 与 GlobalStandard 声明时，数据处理范围不同，两者不能互相替代。

官方页面给出了可用 Azure Policy 限制部署 SKU 的示例策略。

## 限制

- 部分模型不支持全部部署类型。
- 即时访问（instant access）可按模型名直接调用，无需创建部署；支持范围见官方页面。
- 批处理的折扣幅度与目标周期、Developer 类型的生命周期、Provisioned 的 PTU 要求与可用容量，以官方页面为准。
- 价格与配额的数值以定价页面和配额页面为准。
- 中国区的模型与部署可用性不在本页范围内，以官方区域页面为准。

## 参考来源

- [Understanding deployment types in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：部署类型、SKU 代码、数据处理范围、计费方式、Azure Policy 示例。
- [Deployment overview for Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview)：部署与服务端点，托管计算与无服务器 API 的区别。
- [Foundry Models overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview)：模型目录与部署选项。
- [直接销售模型的区域可用性](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability)：各部署类型的区域表。
- [功能区域](https://learn.microsoft.com/en-us/azure/foundry/reference/region-support)：Foundry 项目与各功能的区域限制。
