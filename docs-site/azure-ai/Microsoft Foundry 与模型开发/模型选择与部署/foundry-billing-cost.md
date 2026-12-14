---
title: 模型计费与成本
slug: foundry-billing-cost
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-11
content_role: reference-card
volatility: critical
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/billing-concepts
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/manage-costs
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput-billing
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/managed-compute-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/instant-models
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai
  - https://azure.microsoft.com/pricing/details/microsoft-foundry/
  - https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/
read_scope: 正文已读
---

# 模型计费与成本

Foundry 的费用由三件事决定：谁销售模型，决定计费渠道；部署类型或服务方式，决定计费单位；承诺方式，决定是否有固定费用或折扣。先判断渠道，再看单位，最后看承诺。单价以定价页面为准，本页不写数值。

![图：计费判断分三步，依次看计费渠道、计费单位与承诺方式，底部为成本跟踪的要点](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-billing-cost-01.png)

## 先判断计费渠道

| 对象 | 计费方式 | 要点 |
| --- | --- | --- |
| Azure 直接销售的模型（无服务器部署） | Microsoft 直接计费，计量为 Azure 计量 | 可使用 Azure 预付额度 |
| 合作伙伴与社区模型（无服务器部署） | Azure Marketplace | 不能使用 Azure 预付额度；计量显示在资源组下 |
| Claude 系列 | Azure Marketplace，按 Claude 消费单位（CCU）计量 | CCU 消费计入 Microsoft Azure 消费承诺（MACC） |
| 托管计算 | 按加速器小时计费 | 见下文“托管计算的计费” |
| 连接的 Azure Local | Azure Local 及相关基础设施的费用，经订阅计费 | 按 Azure Local 定价计量 |
| 即时访问 | 官方页面未单列计费方式 | 本页不推断，以定价页面与成本分析为准 |

![图：无服务器部署的计费路径，推理与计费分开，合作伙伴模型的计费经 Azure Marketplace 的 SaaS 报价完成（来源：Foundry Models 概览）](https://learn.microsoft.com/en-us/azure/foundry-classic/media/explore/model-publisher-cycle.png)

无服务器部署在部署前会显示该模型的价格信息。合作伙伴与社区模型需要先订阅 Azure Marketplace，才能部署并计费。CCU 计费正式上线前已创建的 Claude 部署，仍按原有的按模型计划计费。

## 按部署类型的计费单位

| 部署类型 | 计费单位 | 要点 |
| --- | --- | --- |
| Global Standard、Data Zone Standard、Standard | 按令牌，输入与输出分开计量 | 可按请求选择 Flex 或 Priority 处理层级，单价与标准不同 |
| Global Batch、Data Zone Batch | 按令牌，单价低于 Global Standard | 24 小时目标完成；取消任务时，已完成的部分仍计费 |
| Global Provisioned、Data Zone Provisioned、Regional Provisioned | 按部署的 PTU 数量按小时计费 | 与是否有请求无关；可用预留降低单价 |
| Developer | 按令牌 | 固定 24 小时生命周期，到期自动删除；不收取小时托管费 |

## 预留 PTU 的计费

### 按小时计费

- 费用随已部署的 PTU 数量和部署存在的时间计算，与是否有请求无关。
- 不足一小时的按比例计费。例如存在 15 分钟，按 1/4 小时计费。
- 调整 PTU 数量后，计费立即按新数量变化。部署不能暂停，删除部署后计费才停止。
- 扩容需要可用容量。缩容会释放容量，之后再扩容不保证能拿到同样的容量。
- 官方建议：短期评测或活动用按小时计费；持续的生产负载用预留。

### 按令牌与预留 PTU 的对比

| 对比项 | 按令牌（Standard） | 预留 PTU（Provisioned） |
| --- | --- | --- |
| 计费依据 | 实际消耗的令牌 | 已部署的 PTU，与是否有请求无关 |
| 适合的负载 | 波动大、开发测试、低用量 | 稳定、高并发、延迟敏感 |
| 延迟 | 尽力而为，无延迟保证 | 有按模型定义的延迟目标 |
| 成本风险 | 流量高时单价累计可能偏高 | 流量低时仍按部署规模付费 |

### Azure 预留（Reservation）

- 预留是对 PTU 小时单价的承诺折扣，按 1 个月或 1 年期购买。预留不保证容量。
- 按部署类型分别购买。Global、Data Zone、Regional 的预留互不通用。
- Global 预留不绑定区域，可覆盖多个区域的 Global PTU 部署，合计部署数不超过预留数量。Data Zone 与 Regional 预留需要与部署区域一致才能匹配。
- 超出预留数量的 PTU 按小时单价计费。建议先创建部署确认容量，再购买预留。
- 取消或换购可能产生费用。换购会重置期限，不支持跨部署类型换购。购买预留所需的权限与创建部署不同。

### 承诺层级（Commitment tiers）

固定费用包含一定的用量，超出部分按超量单价计费。购买时，Azure 门户会显示超量单价。

## 托管计算的计费

托管计算按加速器小时计费：

```
费用 = 每个模型实例的加速器数 × 实例数 × 运行小时数 × 每加速器小时单价
```

- 单价随加速器类型与部署范围（全球或数据区）不同，见定价页面。
- 删除部署后，加速器释放，计费停止。
- 配额按 GPU 数计，与 Azure 虚拟机配额分开申请；已有的虚拟机配额不能用于托管计算。
- 托管计算的内容过滤不在部署的数据路径中。需要的话，在应用中单独调用内容安全服务，该服务另计费。
- 官方页面对计费单位的说法曾经不一致。托管计算概念页与部署概览均写按加速器小时计费；模型概览页写的是虚拟机核心小时。本页以托管计算概念页为准。

## 微调模型的计费

| 费用 | 产生时机 | 计费方式 |
| --- | --- | --- |
| 训练 | 训练模型时 | 按令牌或按小时，取决于模型 |
| 托管 | 部署在有小时托管费的部署类型上，不论是否调用 | 按小时 |
| 预留容量 | 以预留 PTU 方式部署，不论用量 | 按已分配的 PTU 按小时 |
| 推理 | 调用按令牌计费的部署时 | 按输入与输出令牌；预留 PTU 部署不另按令牌计费 |

微调模型的托管费和预留容量费在部署期间持续产生，不需要时应删除或缩容。Developer 部署没有小时托管费。

## 智能体的计费

一次智能体运行的费用分布在多项计量上：

| 计费项 | 计费方式 |
| --- | --- |
| 模型调用 | 该部署的令牌。工具调用引起的额外模型轮次同样计令牌 |
| 通过模型路由的调用 | 路由自身按输入令牌计费，所选底层模型另按其单价计费 |
| 工具 | 部分工具（如代码解释器、文件搜索）除令牌外另有费用；服务端工具按其自身资源计费 |
| 托管智能体运行时 | 按会话分配的 CPU 与内存，以及计算运行时间（含挂起前的空闲时间） |
| 依赖资源 | 如 AI 搜索、存储、Application Insights，各自计量 |

门户中的智能体成本目前以模型调用为主。查看完整方案的费用，需要在 Azure 成本管理中按计量查看。

## 失败请求与其他费用

- 失败请求是否计费取决于计量，不能只看 HTTP 状态码。预留 PTU 部署不论请求成败都按部署计费。
- 被成本控制拒绝的请求在处理前即被拒绝，不计费。
- 以下资源另行计费：内容安全服务（包括无服务器部署的内容过滤器）、Azure Monitor 日志与告警、Application Insights、AI 搜索、存储与网络。
- 在自有集群上运行的 Foundry Local 推理，费用是 Azure Local 及相关基础设施的费用，见 [Azure Local 定价](https://learn.microsoft.com/en-us/azure/azure-local/overview)。

## 成本跟踪

- 用量数据几分钟内可见；费用通常在用量发生后 8 到 24 小时出现。
- 模型费用带有标签，可以归集到项目和模型部署；智能体请求还可归集到智能体。
- 在 Azure 成本管理的成本分析中，可以按计量与标签拆分费用，并按项目分摊。
- Azure 成本管理预算只发送告警，不阻止请求。Foundry 的成本控制可以在达到预算时发送告警或阻止请求。
- 当月费用是估算，以最终账单为准。门户与 Azure 门户对不上时，先核对订阅、资源组、项目和日期范围。

## 从 Azure OpenAI 资源升级后的计费

从 Azure OpenAI 资源升级到 Foundry 后，既有功能的费用说明见 [从 Azure OpenAI 资源升级到 Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai)。新增功能的计费方式各不相同，单价见定价页面。

## 费用估算示例

以下公式用于估算，单价以[定价页面](https://azure.microsoft.com/pricing/details/microsoft-foundry/)为准。

### 按令牌计费

月费用 = 月输入令牌数 ÷ 1,000,000 × 每百万输入令牌单价 + 月输出令牌数 ÷ 1,000,000 × 每百万输出令牌单价

| 变量 | 含义 | 取值来源 |
| --- | --- | --- |
| 月输入令牌数 | 一个月内发送给模型的输入令牌总数 | 指标 Processed Prompt Tokens 按月汇总 |
| 月输出令牌数 | 一个月内模型生成的输出令牌总数 | 指标 Generated Completion Tokens 按月汇总 |
| 每百万输入令牌单价 | 该模型与部署类型的输入单价 | 定价页面，此处用 `<输入单价>` 占位 |
| 每百万输出令牌单价 | 该模型与部署类型的输出单价 | 定价页面，此处用 `<输出单价>` 占位 |

计算示例（占位符）：小计 = `<月输入令牌数>` ÷ 1,000,000 × `<输入单价>` + `<月输出令牌数>` ÷ 1,000,000 × `<输出单价>`

定价页面中另列缓存输入单价的模型，缓存命中的输入令牌按缓存单价计算。本公式不展开缓存部分。

### 预留（PTU）部署

费用 = PTU 数 × 每小时单价 × 部署小时数

计算示例（占位符）：小计 = `<PTU 数>` × `<单价>` × `<部署小时数>`。由 Azure 预留覆盖的 PTU 按预留单价计费，超出预留数量的 PTU 仍按每小时单价计费。

### 托管计算

计算示例（占位符）：小计 = `<每实例加速器数>` × `<实例数>` × `<运行小时数>` × `<每加速器小时单价>`

## 限制

- 单价、预留条款（购买权限、期限、取消与换购费用）、计费单位和计量名称会变化，以定价页面与官方计费页为准。
- PTU 配额按订阅、区域和部署类型分别计算。有配额不代表有容量，部署可能因容量不足而失败。
- 早期采用的承诺模型（Commitment）客户可以与小时计费并存，新客户不能使用该模型。
- 即时访问的计费方式在官方页面未单列，本页不推断。
- 费用示例只用于估算，不代表实际账单。

## 参考来源

- [Billing concepts for Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/billing-concepts)：计费模型、模型的计费渠道、Azure 预付额度的适用范围、智能体与微调模型的计费项、失败请求。
- [Cost and FinOps overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/manage-costs)：成本数据的来源与延迟、标签与归集、预算与成本控制。
- [Provisioned throughput billing and cost management](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput-billing)：按小时计费的规则、预留的匹配与超出部分、利用率跟踪。
- [Understanding deployment types in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：各部署类型的计费方式与批处理说明。
- [Managed compute in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/managed-compute-overview)：托管计算按加速器小时计费与计费公式、GPU 配额。
- [Instant access to models](https://learn.microsoft.com/en-us/azure/foundry/concepts/instant-models)：即时访问的范围与额度，未单列计费方式。
- [从 Azure OpenAI 资源升级到 Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai)：升级后既有功能的费用与新增功能的计费说明。
- [Microsoft Foundry 定价页面](https://azure.microsoft.com/pricing/details/microsoft-foundry/)与 [Azure OpenAI 定价页面](https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/)：单价以页面为准。
