---
title: 模型、区域与配额入口
slug: azure-ai-models-region-quota-pricing-entries
category: MVP 实验室与资源 > 官方与社区入口
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/quotas-limits
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/rest/api/microsoftfoundry/accountmanagement/quota-tiers/get
read_scope: 正文已读
---

# 模型、区域与配额入口

部署模型前分别确认区域可用性、订阅配额和目标区域的部署容量。下表列出查询这三项信息的入口。

## 区域可用性与配额

| 查询入口 | 可确认的信息 | 需另行确认 |
| --- | --- | --- |
| [官方区域可用性表](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability) | 按模型和部署类别查看区域可用性；表格按部署类型和区域分列 | 当前订阅的配额管理范围见门户 Quota 页的 Scope 列；容量需通过相应配额和容量入口查询 |
| Foundry 门户的 Quota 页面 | 配额情况及 Scope 列中的配额管理范围 | 模型是否在目标区域提供，应回到区域可用性表确认 |

部署前分别确认目标区域和部署类型提供模型，并检查订阅配额及可用容量。成功创建资源不代表目标模型一定可以部署。

![图：部署前三项检查：区域与部署类型是否提供模型、配额范围、目标区域当前容量，订阅配额不能单独判定可部署（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/azure-ai-models-region-quota-pricing-entries-01.png)

## 入口总表

| 入口 | 回答的问题 | 适合谁 | 注意 |
| --- | --- | --- | --- |
| [Foundry 门户](https://ai.azure.com/) | 部署模型，并在 Quota 页面查看配额范围与当前配额 | 技术团队、架构师 | 订阅有配额不代表目标区域当前有可用容量 |
| [区域可用性（Foundry Models sold by Azure）](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability) | 模型在哪些区域、以哪种部署类型提供 | 架构师、售前 | 配额管理范围另查门户 Quota 页的 Scope 列 |
| [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits) | Azure OpenAI 模型的配额、速率限制与层级 | 实施、开发、运维 | 层级与申请规则以该页为准 |
| [Foundry Models 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/quotas-limits) | 配额管理范围、速率限制与申请方式 | 架构师、平台团队 | 数值随模型与层级变化，以官方页与门户为准 |
| [部署类型](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types) | 数据处理范围、计费方式与适用负载 | 架构师、开发者 | 各部署类型的数据处理范围不同 |
| [配额层级查询（REST API）](https://learn.microsoft.com/en-us/rest/api/microsoftfoundry/accountmanagement/quota-tiers/get) | 订阅当前层级、升级资格与升级策略 | 平台团队、自动化运维 | 不提供逐模型用量查询 |
| [旧版配额申请表](https://aka.ms/oai/stuquotarequest) | 门户无法提交申请时的备用入口 | 实施、运维 | 申请规则见下文“政策概述” |

站内相关说明：部署类型与区域范围见 [部署类型与区域范围](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-deployment-types.md)；选择部署方式见 [选择部署](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-choose-deployment.md)；估算成本时参考 [成本估算方法](../../架构与选型/成本与容量/cost-estimation-method.md)。

## 必须标出的坑

- 配额范围随模型是否纳入订阅级管理而异。已纳入的模型可在门户 Quota 页的 Scope 列查看：Global Standard 的同一模型与版本跨区域共享订阅配额池，Data Zone Standard 在各数据区域内共享；其他模型可能按区域管理。
- Global、Data Zone 和 Regional 不能只按价格比较。三者的数据处理范围、延迟波动与合规影响不同，选择方法见 [选择部署](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-choose-deployment.md)。

## 政策概述

配额层级会结合订阅用量等条件自动调整。符合条件的订阅可在 Foundry 门户申请增加配额；申请不保证批准，官方配额页说明请求按接收顺序处理，并优先考虑正在使用现有配额的客户。Free Tier（Tier 0）订阅不符合增加配额的资格。

配额申请规则以 [Foundry Models 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/quotas-limits) 与 [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits) 为准。排查配额相关异常，见 [Azure AI 项目排障工具链](../../评测与运行治理/上线与事件处置/azure-ai-troubleshooting-toolchain.md)。

## 限制

- 配额数值随订阅、模型和部署类型变化，以门户 Quota 页面和官方配额页为准。
- 配额层级接口返回订阅的当前层级、升级资格和升级策略，不包含逐模型用量。

## 参考来源

- [部署类型](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：Standard、Provisioned、Batch 类别及 Global、Data Zone、Azure geography 的数据处理范围。
- [区域可用性（Foundry Models sold by Azure）](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability)：按模型、版本、部署类别和区域列出可用性矩阵。
- [What is Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)：Foundry 门户入口与平台定位。
- [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：Azure OpenAI 的层级、免费层申请限制与配额说明。
- [Foundry Models 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/quotas-limits)：订阅级或按区域管理的配额范围、Scope 列、门户申请流程与备用表单。
- [配额层级查询（REST API 参考）](https://learn.microsoft.com/en-us/rest/api/microsoftfoundry/accountmanagement/quota-tiers/get)：订阅配额层级与升级资格信息。
