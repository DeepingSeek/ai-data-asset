---
title: 计费与成本
slug: aoai-billing-cost
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: reference-card
volatility: critical
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput-billing
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai
  - https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/
read_scope: 正文已读
---

# 计费与成本

Azure OpenAI 的费用取决于部署类型。按令牌计费时，按实际消耗的输入和输出令牌付费。预留（PTU）部署按小时计费，与是否有请求无关。Azure 预留可以为 PTU 计费叠加折扣。

## 核心概念

以下计费口径来自部署类型比较与 PTU 计费页面；模型单价和当前预留条款以官方页面为准。

| 概念 | 含义 | 计费方式 |
| --- | --- | --- |
| Standard（按令牌） | 按实际消耗的输入和输出令牌付费 | 按令牌 |
| Batch | 异步批处理，适合不需要实时返回的任务 | 按令牌，享批处理折扣 |
| Provisioned（PTU） | 预留模型处理容量 | 按已部署的 PTU 数量按小时计费，与是否有请求无关 |
| Azure 预留（Reservation） | 对 PTU 计费的承诺折扣 | 按月或按年承诺的折扣单价计费，不保证容量 |
| PTU | 与具体模型无关的处理容量单位 | 部署时占用对应数量的 PTU 配额 |

![图：Azure OpenAI 四种计费模式，每种模式列出计费依据与关键规则](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/aoai-billing-cost-01.png)

## 按令牌与预留 PTU 的对比

| 对比项 | 按令牌（Standard） | 预留 PTU（Provisioned） |
| --- | --- | --- |
| 计费依据 | 令牌消耗 | 已部署的 PTU，与是否有请求无关 |
| 适合的负载 | 波动大、开发测试、低用量 | 稳定、高并发、延迟敏感 |
| 延迟保证 | 无延迟 SLA（尽力而为） | 有按模型定义的延迟目标 |
| 扩缩容风险 | 无 | 缩容会释放容量，之后扩容不保证仍有容量 |
| 承诺折扣 | 不适用 | 可用 Azure 预留降低单价，按部署类型分别购买 |

选错部署类型有两种常见后果：流量不高却长期占用 PTU，或流量高时仍按令牌计费而成本偏高。计费模型应与延迟要求和数据驻留要求一起决定，选型见 [如何选择部署方式](https://docs.lunalight.top/article/foundry-choose-deployment)。

## 按小时计费的规则（Provisioned）

- 费用随 PTU 数量和部署存在的时间计算。单价见定价页面。
- 部署存在不足一小时的，按比例计费。例如存在 15 分钟按 1/4 小时计费。
- 调整 PTU 数量后，计费立即按新数量变化。
- 预留部署不能暂停，删除部署后计费才停止。
- 扩容需要可用容量。缩容会释放容量，之后再扩容不保证能拿到同样的容量。

## 预留要点

- 按部署类型分别购买。Global Provisioned、Data Zone Provisioned、Regional Provisioned 的预留互不通用。
- Global 预留不绑定区域，可覆盖多个区域的 Global PTU 部署，合计部署的 PTU 不超过预留数量。
- Data Zone 与 Regional 预留需要与部署的区域一致才能匹配。
- 超出预留数量的 PTU 按小时单价计费。
- 预留只是计费折扣，不保证容量。官方建议先创建部署确认容量，再购买预留。
- 预留的生效范围可以是资源组、订阅、管理组或计费账户。取消或换购可能产生费用。

## 成本跟踪

用 Microsoft Cost Management 查看费用和预留利用率，也可以设置预留的自动续订。利用率、购买记录、摊销成本和费用分摊的操作入口见官方页面。

## 从 Azure OpenAI 资源升级后的计费

从 Azure OpenAI 资源升级到 Foundry 后，既有功能的费用说明见 [从 Azure OpenAI 资源升级到 Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai)。模型目录、Agent 服务、评测等新增功能可能有各自的计费方式，单价见定价页面。

## 费用估算示例

以下公式用于估算，单价以[定价页面](https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/)为准。

### 按令牌计费

按令牌计费的部署按实际消耗的输入和输出令牌付费。定价页面以每 1M 令牌为单位列出输入和输出单价。

月费用 = 月输入令牌数 ÷ 1,000,000 × 每百万输入令牌单价 + 月输出令牌数 ÷ 1,000,000 × 每百万输出令牌单价

| 变量 | 含义 | 取值来源 |
| --- | --- | --- |
| 月输入令牌数 | 一个月内发送给模型的提示（输入）令牌总数 | 指标 Processed Prompt Tokens 按月汇总 |
| 月输出令牌数 | 一个月内模型生成的输出令牌总数 | 指标 Generated Completion Tokens 按月汇总 |
| 每百万输入令牌单价 | 该模型与部署类型的输入单价 | 定价页面，此处用 `<输入单价>` 占位 |
| 每百万输出令牌单价 | 该模型与部署类型的输出单价 | 定价页面，此处用 `<输出单价>` 占位 |

定价页面中另列缓存输入单价的模型，缓存命中的输入令牌按缓存单价计算。本公式不展开缓存部分。

计算示例（占位符）：某模型一个月的输入令牌数为 `<月输入令牌数>`，输出令牌数为 `<月输出令牌数>`，则：

小计 = `<月输入令牌数>` ÷ 1,000,000 × `<输入单价>` + `<月输出令牌数>` ÷ 1,000,000 × `<输出单价>`

### 预留（PTU）部署

PTU 部署按已部署的 PTU 数量按小时计费，与是否有请求无关。

费用 = PTU 数 × 每小时单价 × 部署小时数

| 变量 | 含义 | 取值来源 |
| --- | --- | --- |
| PTU 数 | 部署配置的 PTU 数量 | 部署详情，调整数量后按新数量计费 |
| 每小时单价 | 该模型系列与部署类型对应的每 PTU 每小时单价 | 定价页面，此处用 `<单价>` 占位 |
| 部署小时数 | 部署存在的小时数 | 部署的创建与删除时间 |

部署存在不足一小时的，按比例计费。例如存在 15 分钟，按 1/4 小时计费。

计算示例（占位符）：一个 PTU 部署配置了 `<PTU 数>` 个 PTU，当月存在 `<部署小时数>` 小时，每小时单价为 `<单价>`，则：

小计 = `<PTU 数>` × `<单价>` × `<部署小时数>`

由 Azure 预留覆盖的 PTU 按预留单价计费，超出预留数量的 PTU 仍按每小时单价计费。预留的购买与匹配规则见上文"预留要点"。

## 限制

- PTU 配额按订阅、区域和部署类型分别计算，不同区域之间不互通。有配额不代表有容量，部署可能因容量不足而失败。
- 预留条款（购买权限、期限、取消与换购费用）以官方页面为准。换购会重置期限，跨部署类型的换购不支持。
- 早期采用的承诺模型（Commitment）客户可以与小时计费并存，新客户不能使用该模型。
- 预留匹配规则与超出部分的计费示例，以官方页面为准。

## 参考来源

- [Provisioned throughput 计费](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput-billing)：小时计费规则、预留的匹配与成本跟踪。
- [Provisioned throughput](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput)：PTU 的概念、配额与容量、延迟目标。
- [部署类型](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：标准、批处理与预留类部署类型的说明。
- [从 Azure OpenAI 资源升级到 Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai)：升级后既有功能的费用与新增功能的计费说明。
- [Azure OpenAI 定价页面](https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/)：按令牌计费的单价单位（每 1M 令牌）与输入、输出分开计价的说明。单价以该页面为准。
