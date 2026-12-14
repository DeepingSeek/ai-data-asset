---
title: 配额与区域可用性
slug: aoai-quotas-rate-limits
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/quota
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/automate-quota-deployments
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/quotas-limits
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits-gov
  - https://learn.microsoft.com/en-us/azure/foundry/reference/region-support
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-get-started
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput-billing
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput
  - https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/usages/list
  - https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/model-capacities/list
  - https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-metric-alert-rule
read_scope: 正文已读
---

配额决定部署每分钟能用多少令牌（TPM）和请求（RPM），区域决定模型能否部署。下面先讲清几条关键规则，再按官方“Quota limits and region availability”模块的 8 个页面说明各自用途。具体操作与完整数值以官方页面为准。

## 解决的典型问题

- 调用返回 429：先分清是哪一类限流，再决定重试、调配额还是换部署类型。见“429 怎么判断”。
- 新建部署时配额不足，或模型在目标区域没有：见“配额的范围”与“区域检查”。
- 需要批量创建部署，或在政府云中使用：见“模块地图”第 4 项与第 7 项。

## 关键规则

| 规则 | 要点 |
| --- | --- |
| 管理层级 | 订阅是最高层级，配额不在租户层面强制执行。 |
| 配额单位 | 按每个部署分配 TPM。RPM 随 TPM 按比例设定，比例因模型而异，不能单独调整。 |
| 分配方式 | 同一模型的配额可以在多个部署之间切分，但各部署之和不能超过该区域或配额池的上限。 |
| 用量等级 | 免费层与多个付费等级。等级由订阅的用量、付款记录和报价决定，只影响按量计费的标准类部署的默认配额。可以关闭自动升级，方法见官方页面。 |
| 申请增加 | 申请不改变等级。免费层订阅不能申请。 |
| 批准不等于有容量 | 配额是上限，不保证该区域有可用容量。预留（PTU）部署尤其要先确认容量。 |
| 即时访问模型 | 使用独立的全局配额池，不占用区域配额。Global Standard 部署会先从全局配额中保留一部分。 |

## 配额的范围

| 部署类型 | 配额池 |
| --- | --- |
| Global Standard | 同一模型与版本的部署，共用订阅内所有区域的一个池 |
| Data Zone Standard | 同一模型与版本的部署，在每个数据区内共用一个池 |
| 地理区域的标准部署（Standard） | 按订阅、区域、模型分别计算 |
| 预留（Provisioned） | 按订阅、区域、部署类型分别计算，单位为 PTU，与按量池不互通 |

以门户 Quota 页的 **Scope** 列为准：显示 Global 或 Data Zone 的模型为订阅级管理，显示某个区域名的为按区域管理。订阅级管理正在覆盖更多模型，不要凭模型类型推断。

## 模块地图

下表按官方目录的 8 个页面列出用途，目录名与官方目录一致。

| 官方页面（目录名） | 看什么 | 什么时候用 |
| --- | --- | --- |
| [Region availability for Foundry Models sold by Azure](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability) | 模型在各区域、各部署类型的上线情况，三类部署的数据处理范围 | 选定模型与部署类型后，逐一核对目标区域 |
| [Manage quotas for Foundry resources](https://learn.microsoft.com/en-us/azure/foundry/how-to/quota) | 门户 Quota 页的 TPM 与 PTU 分配，在部署之间调整分配，提交增加申请 | 在门户中调整配额 |
| [Manage Azure OpenAI deployment quotas](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota) | 用量与配额的查看方式，速率限制响应头，429 的分类与重试 | 排查 429，做客户端限流 |
| [Automate Azure OpenAI deployments with quota](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/automate-quota-deployments) | 用 REST、CLI、PowerShell、ARM、Bicep、Terraform 创建部署并指定 TPM | 批量创建部署，或用基础设施即代码管理 |
| [Foundry Models quotas and limits](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/quotas-limits) | 非 Azure OpenAI 模型的限额、并发请求数与客户端超时建议 | 使用其他提供方的模型 |
| [Azure OpenAI quotas and limits](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits) | 配额范围、配额池、用量等级的完整规则，默认限额表，申请规则 | 查询等级与默认限额的权威来源 |
| [Azure OpenAI quotas and limits in Azure Government](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits-gov) | 政府云按区域的配额规则，不做等级自动调整，申请使用单独的表单 | 部署在政府云 |
| [Feature availability by region](https://learn.microsoft.com/en-us/azure/foundry/reference/region-support) | Foundry 项目可创建的区域，依赖服务的区域入口，政府云的功能限制 | 确认语音、内容安全、Agent 服务等依赖服务在同一区域可用 |

## 429 怎么判断

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 提示超出限额 | 该部署的 TPM 或 RPM 已用完 | 查看该部署分到的 TPM，必要时在门户调整分配或申请增加 |
| 提示服务暂时无法处理、系统繁忙 | 后端容量紧张，多为暂时性 | 按 `retry-after-ms` 退避重试；持续出现时再评估预留（PTU） |
| 未超过配额，但响应头中的 token 上限低于部署配置的 TPM | 共享池容量紧张，系统暂时下调了该部署的有效限额 | 退避重试，这类下调通常在数小时内恢复；需要稳定吞吐时评估预留（PTU） |

要点：

- 用量指标只统计成功处理的请求，被限流的请求不计入。所以用量低于配额仍可能收到 429，指标适合看趋势，不单独用来判断限流。
- RPM 按秒级的短窗口评估。请求集中到达时，即使整分钟内没有超过，也会返回 429，需要把流量摊平。
- 被拒绝的请求同样计入每分钟限额，不退避的重发会让限流更严重。
- 响应头 `x-ratelimit-remaining-requests` 与 `x-ratelimit-remaining-tokens` 给出剩余额度，应用可据此提前降速，降速阈值由团队自行设定。
- 把响应头 `x-ratelimit-limit-tokens` 与部署配置的 TPM 对比，可以判断是否存在临时下调。
- 客户端重试的写法见 [处理错误与重试](https://docs.lunalight.top/article/aoai-error-handling-retry)。

## 查看与调整配额

- **门户**：在 Manage 中打开 Quota 页，分为 TPM 与 PTU 两个标签。点击某个部署可以看到它的分配与用量，“共享同一配额的部署”一栏列出同一池中的其他部署，可在这里释放或调高分配。调整后生效需要一段时间，刷新页面确认。具体步骤见模块地图第 2 项。
- **权限**：查看配额需要订阅级的 Cognitive Services Usages Reader 角色。只在资源组或资源级分配角色不够，因为用量接口是订阅范围的。调整分配和申请增加需要更高的权限，以官方页面为准。
- **程序化查询**：Usages 接口返回某区域每条配额的已用与上限，适合做用量告警。Model Capacities 接口返回某模型在各区域、各部署类型的可用容量，适合在建部署前检查。接口说明见参考来源。
- **指标与告警**：请求数（可按状态码拆分）与输入、输出令牌数（可按部署拆分）在 Azure 门户的指标浏览器中查看。给 429 设告警时按状态码拆分，配置方法见参考来源。

## 申请增加与容量

- 在门户 Quota 页的 TPM 或 PTU 标签提交申请。处理按提交顺序进行，并优先照顾正在用满现有配额的客户。未实际使用现有配额的申请可能被拒。
- 无法在门户提交时，按官方页面中的备用表单提交（见模块地图第 2 项）。
- 预留（PTU）配额是上限，不是容量保留。批准后仍要确认该区域的容量，容量估算方法见下方“实操”。

## 自动化创建部署

- 创建部署时通过容量参数分配 TPM，换算方式以官方页面为准。
- 管理资源用的接口版本与推理调用的版本不同，按自动化页面的说明使用。
- 用接口直接删除资源时，配额不会立即释放。要立即回收，按官方页面中的清除步骤操作。

## 区域检查

1. 在区域可用性页确认模型在目标区域、目标部署类型中上线（模块地图第 1 项）。
2. 在门户 Quota 页确认该区域有配额，并看 Scope 列判断是订阅级还是区域级管理。
3. 确认依赖的语音、内容安全、Agent 服务在同一区域可用（模块地图第 8 项）。
4. 有数据驻留要求时，按 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types) 选择 Global、Data Zone 或地理区域类型。
5. 政府云部署：模型区域与功能清单以政府云页面为准。批处理、微调、无服务器端点等功能在政府云中不可用（见模块地图第 8 项）。

## 限制

- 配额数值、等级阈值、申请条件和区域清单变化较快，以官方页面为准。
- 有配额不代表有容量，部署可能因容量不足而失败。
- 政府云的配额规则与公有云不同，见模块地图第 7 项。

## 实操

官方教程按主题分组，以下入口按同样的分类列出，只做跳转，操作步骤以官方页面为准。

**部署与配置**

- [Determine PTU sizing for a workload](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing)：估算工作负载所需的 PTU 容量，在申请预留配额前使用。

**运行与治理**

- [RBAC, roles, permissions](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry)：查看配额和调整分配所需的角色与范围。
- [Microsoft Foundry governance](https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview)：门户 Manage 中的配额、成本与合规入口。
- [Operate provisioned deployments in production](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-get-started)：预留部署上线后的运维操作。
- [Provisioned throughput billing and cost management](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput-billing)：预留部署的计费规则与成本管理。

## 相关页面

- [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)：三类部署的数据处理范围与计费方式。
- [模型路由（Model Router）](https://docs.lunalight.top/article/foundry-model-router)：路由部署的配额与限流。
- [处理错误与重试](https://docs.lunalight.top/article/aoai-error-handling-retry)：429 的客户端重试写法。
- [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)：版本退役时配额与部署如何迁移。

## 参考来源

- [What is provisioned throughput for Foundry Models?](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput)：PTU 的配额与容量、延迟目标。
- [Usages - List](https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/usages/list)：查询某区域配额已用量与上限的接口说明。
- [Model Capacities - List](https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/model-capacities/list)：查询某模型在各区域与部署类型的可用容量的接口说明。
- [Create Azure Monitor metric alert rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-metric-alert-rule)：指标告警规则的创建方式。
