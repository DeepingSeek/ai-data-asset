---
title: 模型选择与生命周期
slug: foundry-model-selection-lifecycle
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-11
content_role: decision
volatility: critical
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements
read_scope: 正文已读
---

# 模型选择与生命周期

先按任务能力、上下文与部署需求缩小候选范围，再确认模型版本是否适用于生产以及退役策略。生产负载应选权重与 API 已固定的受支持版本。版本停止服务时，部署可能自动升级，也可能终止推理，因此应在选型阶段确认生命周期与升级设置。

## 适用范围

按模型能力、生命周期和版本状态筛选候选项。选定模型后，再按 [部署类型与计费](https://docs.lunalight.top/article/foundry-deployment-types)、[模型部署](https://docs.lunalight.top/article/foundry-model-deployment) 和 [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits) 确认部署条件。

## 第一步：判断类别与来源

先看模型属于哪一类，再看它由谁销售和支持。这两步决定后面的部署方式、计费渠道和支持路径，应在核对能力表之前完成。

### 模型类别

| 类别 | 一句话用途 |
| --- | --- |
| 基础模型 | 通用文本与对话能力，覆盖面广，是大多数应用的起点。 |
| 推理模型 | 面向多步推理与复杂问题求解，延迟与费用通常高于通用模型。 |
| 小模型 | 参数规模较小，适合对延迟、成本或资源更敏感的任务。 |
| 多模态模型 | 除文本外，还处理图像等其他模态的输入或输出。 |
| 领域模型 | 面向某个专业领域训练或调优，在该领域的任务上更专门。 |
| 行业模型 | 面向某个行业的场景与数据集，目录中可按行业筛选。 |

类别只用于粗筛。具体能力、上下文长度与区域，以模型卡为准。

### 模型来源

| 来源 | 支持方 | 计费渠道 | 部署选项 |
| --- | --- | --- | --- |
| Azure 直接销售（Foundry Models sold by Azure） | Microsoft，附企业级 SLA | Azure 计量 | 无服务器部署，部分模型支持预留吞吐 |
| 合作伙伴与社区（Foundry Models from partners and community） | 模型提供方，支持结构因模型而异 | 无服务器部署走 Azure Marketplace；托管计算按小时计费 | 无服务器部署或托管计算，由模型提供方决定 |

Claude 系列属于合作伙伴与社区，按 Marketplace 计费。接口形式是 Claude Messages API，需用 Anthropic SDK 或 REST 调用。

## 选型维度

| 维度 | 要确认什么 | 去哪里看 |
| --- | --- | --- |
| 能力 | 文本、图像输入、推理、嵌入、音频、图像或视频生成，哪些是任务需要的 | [模型页](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) |
| 调用接口 | 模型支持的接口形式，例如 Responses API、Chat Completions；Claude 系列为 Messages API | [模型页](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) |
| 上下文长度 | 输入、输出和推理共享的 token 预算是否够用 | [模型页](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) |
| 区域与部署类型 | 目标区域是否提供该模型和部署类型 | [模型页的区域说明](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) |
| 价格层级 | 标准计费或其他定价类别，费率以定价页为准 | [定价页](https://azure.microsoft.com/pricing/details/azure-openai/) |
| 版本与生命周期 | 目标版本是否适用于生产与当前订阅，是否进入弃用或退役阶段 | [生命周期与支持政策](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements) |

上下文窗口是一次请求能处理的 token 总量。输入、输出和推理 token 共享这份预算，输入越长，留给输出的空间越少。最大输出 token 数是上限，不会预先保留。

部分模型按请求的输入 token 数分为短上下文和长上下文两档计价。档位和费率以定价页为准。

## 生命周期状态核对

官方生命周期页区分试验版本、可用于生产的版本、旧版、弃用和退役。各阶段影响新部署资格、已有部署和推理请求。弃用阶段仍允许已部署过该版本的订阅管理部署；退役后不再接受推理请求，并返回 `410 Gone`。完整定义、客户资格和具体日期见[生命周期与支持政策](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements)。

## 调用方式

选定模型后，有两种调用路径，差别在是否需要先创建部署：

- **即时访问**：按模型名直接调用，不需要创建部署，适合试用与评估。支持的模型与范围以官方页面为准。
- **部署后调用**：先创建部署，请求中的 `model` 字段填部署名，而不是模型名。创建步骤见 [模型部署](https://docs.lunalight.top/article/foundry-model-deployment)。

官方说明见 [Foundry Models 概览](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview)。

## 选择步骤

1. 先按上面的“第一步”判断类别与来源，再列出任务必需的能力和调用接口。
2. 在模型页筛出满足能力要求的模型，核对上下文窗口。
3. 确认目标区域和部署类型提供该模型。
4. 生产负载选择官方标明可用于生产的版本。试验版本只用于非生产验证，具体限制见生命周期页。
5. 用自己的提示词和数据，比较候选模型的质量、延迟和成本，再决定。

## 版本退役怎么办

版本退役时，通知、默认版本和部署的升级设置决定迁移的时间表。按下列顺序处理：

1. 查看部署所用版本的生命周期状态。门户中可以查看，Models API 中对应 `lifecycleStatus` 字段。
2. 确认通知渠道。模型退役通知会以邮件发送给有活跃部署的订阅所有者。在 Azure 服务运行状况中，服务名选择 Azure OpenAI Service，可设置告警。这里没有单独的 Microsoft Foundry 服务项。通知时长见官方生命周期页。
3. 对支持自动升级的 Standard 部署，检查 `versionUpgradeOption`，三个取值含义不同：
   - `OnceNewDefaultVersionAvailable`：设置了新的默认版本后升级。
   - `OnceCurrentVersionExpired`：当前版本退役时升级。
   - `NoAutoUpgrade`：不自动升级。版本退役后，部署停止工作。
4. 按部署类型判断迁移由谁完成。Global Standard、Data Zone Standard 和 Standard 部署由服务按地区滚动自动升级。Provisioned 部署不自动升级，需要手动迁移。
5. 评估替代模型。用自己的应用、提示词和代表性数据比较质量、延迟和成本，并确认 API 兼容、功能支持、区域、容量和配额。官方页面指定的替代模型是推荐的迁移目标，但不限制手动选择。
6. 切换流量。Provisioned 部署可以原地迁移，也可以新建并行部署，切换流量后删除旧部署。确认新部署稳定后再删除旧部署。

![图：版本退役后按部署类型与 versionUpgradeOption 判断迁移路径](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-model-selection-lifecycle-01.png)

## 限制

- 退役日期不能延长。按官方退役时间表安排迁移。
- 安全或合规问题可能触发紧急退役，通知期会缩短。
- 模型、区域、价格和退役日期变化快。本页不写具体数值，以参考来源中的官方页面为准。
- 政府云的模型、版本和部署类型范围与公有云不同。

## 参考来源

- [Foundry Models sold by Azure](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure)：模型能力分类、上下文窗口的计算方式、短长上下文计价、区域说明入口。
- [Microsoft Foundry Models 概览](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview)：模型类别、两类模型来源、计费渠道、部署选项与即时访问。
- [Deploy and use Claude models in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude)：Claude 系列的 Messages API 调用方式。
- [Foundry Models 生命周期与支持政策](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements)：生命周期阶段、通知方式、自动升级、迁移说明。
