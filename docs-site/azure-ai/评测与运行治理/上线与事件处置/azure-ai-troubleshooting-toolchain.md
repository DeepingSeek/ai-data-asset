---
title: Azure AI 平台排障工具链
slug: azure-ai-troubleshooting-toolchain
category: 评测与运行治理 > 上线与事件处置
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://azure.status.microsoft
  - https://learn.microsoft.com/en-us/azure/service-health/overview
  - https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings
  - https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
read_scope: 正文已读
---

# Azure AI 平台排障工具链

Azure AI 资源出现连接失败、返回错误或部署失败时，按服务健康、诊断数据、错误类别的顺序排查，仍无法定位时提交支持请求；应用层问题（回答质量、工具调用、智能体行为）见 [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response)。

## 前提

- 能访问目标订阅的门户，并有查看资源、Service Health 与诊断设置的权限。
- 知道资源名称、区域与模型部署名称。
- 能拿到失败请求的状态码与错误正文。保存前删除密钥与令牌。

## 排障顺序

1. **查服务健康**：确认目标区域与服务是否有相关事件，见下文“服务健康”。
2. **查诊断数据**：确认资源已开启诊断设置，并查看日志与指标，见“诊断设置”与“日志与指标”。
3. **按错误类别处理**：对照下表，找到对应的处理位置。

   | 现象 | 常见类别 | 处理 |
   | --- | --- | --- |
   | 返回 5xx、超时或延迟突增 | 服务端或网络 | 见“错误排查” |
   | 返回限流错误（429） | 配额或速率限制 | [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) |
   | 返回 4xx（参数、权限、路径错误） | 调用方配置 | [处理错误与重试](https://docs.lunalight.top/article/aoai-error-handling-retry) |
   | 部署失败，或目标区域没有可选模型 | 配额、区域或部署类型 | 见“错误排查” |

4. **仍无法定位**：整理信息后，按“升级提交”提交支持请求。
5. **社区线索（可选）**：用 Q&A 或搜索引擎查询同类现象。Q&A 的回答是社区内容，需对照官方文档确认。入口见 [Azure AI 官方检索与状态入口](https://docs.lunalight.top/article/azure-ai-official-search-entries)。

![图：排障三步与按错误类别的分支，4xx 修正后做最小请求验证，问题未消失则保存时间线并提交支持请求](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/azure-ai-troubleshooting-toolchain-01.png)

## 服务健康

Azure 状态页按区域展示 Azure 服务的状态，仅用于大范围事件，适合判断影响范围大的事件。门户中的 Service Health 只显示订阅实际使用的服务与区域，包括服务事件、计划维护与健康建议。资源健康（Resource Health）显示单个资源的可用性。

有相关事件时，记录事件编号、开始时间、受影响的区域与服务，并把这些信息附在支持请求中。Service Health 还可以设置告警，把事件通知发到邮件或其他渠道。

![来源：What is Azure Service Health?](https://learn.microsoft.com/en-us/azure/service-health/media/overview/azure-service-health-portal.png)

## 诊断设置

平台指标与活动日志无需配置即可收集。资源日志默认不收集，需要为每个资源创建诊断设置。

在资源菜单的“监视”部分选择“诊断设置”，添加设置后勾选需要的日志类别，并选择目的地。目的地包括 Log Analytics 工作区、存储账户、事件中心与合作伙伴方案。

选择 Log Analytics 工作区后，可以用日志查询查看数据，也可以对数据设置日志告警。长时间没有数据时，先确认设置已启用，再确认资源有流量。

删除、重命名或迁移资源前，先删除它的诊断设置。否则重建的同名资源可能套用旧的诊断设置。

## 日志与指标

- **平台指标**：在门户中查看用量与延迟的趋势。指标名称与维度，以及指标告警的创建方式，见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) 中的“用量与配额监控”一节。
- **资源日志**：通过诊断设置发送到 Log Analytics 工作区后，用日志查询按时间段筛选错误。
- **应用层 trace**：智能体或应用的调用链记录在连接的 Application Insights 中，查看方法见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)。

## 错误排查

| 现象 | 先查 | 下一步 |
| --- | --- | --- |
| 5xx 或超时集中在某一时段 | 服务健康与诊断日志 | 有相关事件时记录事件信息；没有事件时提交支持请求 |
| 4xx 持续出现 | 错误正文中的参数、权限或路径提示 | 修正后用最小请求重试 |
| 限流错误（429） | 配额与用量指标 | 见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) |
| 部署失败或模型不可选 | 订阅的可用配额，以及模型对区域与部署类型的支持 | 换区域或部署类型，或申请配额。并非所有模型都支持所有部署类型 |

## 验证

- 在相同区域和部署下，用最小请求重新调用，记录状态码与响应。
- 若问题消失，记录原因（如重试生效、配额调整、服务恢复），并在团队内同步。
- 若问题持续，保存时间线和错误信息，作为支持请求的附件。

## 升级提交

自查无果、服务异常持续，或需要订阅级操作（如配额调整）时，提交支持请求。

### 权限与支持计划

| 项目 | 要求 |
| --- | --- |
| Azure 权限 | 目标订阅需 Owner、Contributor、Support Request Contributor，或具有 `Microsoft.Support/*` 的自定义角色。多订阅请求还要求每个相关订阅具备相应权限；附加订阅可使用 Reader，或自定义角色含 `Microsoft.Support/supportTickets/read` |
| 支持计划 | 技术支持需要支持计划。订阅管理（账单、配额调整、账户转移）不需要支持计划 |
| 账单相关操作 | 涉及账户信息确认、订阅所有权转移或取消时，需要是该订阅的账单管理员 |
| 门户地址 | 商业云使用 portal.azure.com；美国政府云使用 portal.azure.us |

### 提交步骤

1. 先收集信息：按下文“需要准备的信息”整理问题描述、订阅、区域、模型和时间线。
2. 打开入口，两种方式任选其一：
   - 从门户右上角的“?”（帮助）输入问题关键词。系统先给出推荐的解决方案；仍无法解决时，选择“Create a support request”。
   - 进入具体资源，在资源菜单的“Help”部分选择“Support + Troubleshooting”。这种方式会预先带入资源上下文。
3. 选择订阅、服务、问题类型（Problem type）与子类型（Problem subtype）。选择与问题无关的服务会延迟处理。
4. 填写详细信息：说明问题开始的时间、复现步骤和影响范围。严重级别取决于支持计划和所在国家或地区；选择联系方式和支持语言，并确认国家或地区设置，该设置影响支持工程师的工作时间。
5. 在“Review + create”页面确认信息，选择“Create”提交。支持工程师会通过所选的联系方式联系你。

### 需要准备的信息

| 信息 | 为什么需要 | 注意 |
| --- | --- | --- |
| 订阅 ID、资源名称、区域 | 让工程师定位到正确的资源 | 只提供必要的标识，不写个人信息 |
| 模型名称、版本、部署类型、部署名称 | 部署类型决定数据处理范围与行为，见 [部署类型](https://docs.lunalight.top/article/foundry-deployment-types) | 无 |
| 发生时间（含时区）与频率 | 便于定位问题发生的时段 | 记录第一次出现和最近一次出现的时间 |
| 完整的错误信息（状态码、错误正文） | 便于判断是配额、参数还是服务端问题 | 删除密钥、令牌等敏感信息后再提供 |
| 最小可复现请求 | 便于工程师复现问题 | 只保留复现所需的参数 |

### 提交后的排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 找不到创建支持请求的入口 | 没有订阅上的相应角色 | 请订阅管理员分配 Support Request Contributor 角色 |
| 工程师回复“无法访问资源” | 提交时选择的订阅不正确，工程师只能访问所选订阅的资源 | 补充正确的订阅 ID，并在消息中说明 |
| 处理缓慢 | 问题类型或服务选错 | 重新选择服务和问题类型，或在消息中说明 |

## 清理

- 排查中为收集日志新建的诊断设置，不再需要时在资源的诊断设置中删除。
- 诊断设置的费用取决于目的地与数据量，只勾选需要的日志类别。

## 限制

- 错误码含义因服务而异，本页只列排查层次，不逐一解释错误码。
- 权限、支持计划与支持请求的字段，以[创建 Azure 支持请求的官方说明](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request)为准。

## 参考来源

- [Azure 状态页](https://azure.status.microsoft)：按区域展示 Azure 服务状态，用于大范围事件。
- [Azure Service Health 概述](https://learn.microsoft.com/en-us/azure/service-health/overview)：Azure 状态页、Service Health 与资源健康的区别。
- [Azure Monitor 诊断设置](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings)：平台指标与资源日志的收集方式、可选的目的地、资源删除或迁移后诊断设置的处理，以及费用影响因素。
- [如何创建 Azure 支持请求](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request)：支持请求的入口、权限、问题描述与政府云门户地址。
- [Foundry Models 部署类型](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：部署类型与模型的支持关系，以及部署不可用、区域不可用与配额超限的常见原因。
