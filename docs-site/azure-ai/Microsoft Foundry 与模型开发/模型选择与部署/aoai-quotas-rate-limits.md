---
title: 配额与速率限制
slug: aoai-quotas-rate-limits
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota
  - https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/monitor-openai
  - https://learn.microsoft.com/en-us/azure/foundry-classic/openai/monitor-openai-reference
  - https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-metric-alert-rule
read_scope: 正文已读
---

配额（quota）决定一个模型部署每分钟可用的请求数（RPM）和令牌数（TPM）。超出配额时，请求会返回 429。

## 查阅表

| 查阅项 | 要点 | 去哪里看 |
| --- | --- | --- |
| 配额范围 | 最高层级是订阅，不在租户层面强制执行。配额跟踪正在从资源级、区域级转向订阅级，并逐步覆盖所有模型。 | [配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits) |
| Global Standard 配额池 | 同一模型与版本的部署，共享订阅内所有区域的配额池。Flex processing 请求使用同一配额池。 | 同上 |
| Data Zone Standard 配额池 | 同一模型与版本的部署，在每个数据区（如美国、欧盟）内共享一个配额池。 | 同上 |
| 等级（Tier） | 等级按 Azure 订阅评估，决定默认配额。等级资格取决于用量、付款记录和订阅的 Azure 报价（offer）。 | 同上的等级说明与升级条件 |
| 各模型的 RPM、TPM | 随模型、版本、部署类型和等级变化。 | 同上的配额表 |
| 查看当前等级 | 通过控制平面的 quotaTiers 接口查询。 | 同上的查询示例 |
| 查看区域配额 | 在 Foundry 门户的 Quota 页面按区域查看订阅的配额使用情况。 | [Foundry 门户配额页](https://ai.azure.com/resource/quota) |
| 申请增加配额 | 通过官方配额申请表提交。获批后增加配额，但不改变等级。Tier 0 订阅不符合申请条件。 | 同上的申请规则 |

Usage Tier 只适用于 Standard、Data Zone Standard 和 Global Standard 部署。Global Batch 和预留（Provisioned）部署不受用量等级约束，其配额规则见官方页面。

## 用量与配额监控

查看用量与配额在 Foundry 门户的 **Quota** 页面完成；查看指标与设置告警在 Azure 门户完成。

查看配额需要订阅范围的 **Cognitive Services Usages Reader** 角色。创建告警规则需要目标资源的读取权限，以及资源组的写入权限（如 Contributor）。

### 查看配额与用量

1. 打开 Foundry 门户，确认 **New Foundry** 开关已打开，进入项目，选择 **Manage**，再选择 **Quota**。
2. 在 **Token per minute** 标签页查看标准部署的 TPM 分配，在 **Provisioned throughput unit** 标签页查看 PTU 分配。
3. 点击某个部署，右侧详情窗格显示该部署当前的配额分配与用量。**Affiliated deployments using shared quota** 表格列出共享同一配额的其他部署。

经典 Foundry 门户提供指标仪表板。打开 Azure OpenAI 资源的概览窗格，选择 **Go to Microsoft Foundry portal**，再在 tools 下选择 metrics dashboard。仪表板分为 HTTP Requests、Tokens-Based Usage、PTU Utilization 和 Fine-tuning 四类。

需要自定义图表时，在 Azure 门户使用 **Metrics explorer**。常用指标如下，均可按 `ModelDeploymentName` 维度拆分到部署：

- Azure OpenAI Requests：请求数，可按 `StatusCode` 拆分。
- Processed Prompt Tokens：输入令牌数。
- Generated Completion Tokens：输出令牌数。
- Processed Inference Tokens：输入加输出的令牌数。

### 判断是否接近上限

- 令牌类指标只统计成功处理的请求。被限流的请求不计入，因此用量低于配额时仍可能收到 429。指标适合看趋势，不适合单独判断是否限流。
- 每个响应头都包含剩余额度：`x-ratelimit-remaining-requests` 和 `x-ratelimit-remaining-tokens`。应用读取这两个值，剩余额度低于团队设定的阈值时降低发送速度。官方页面没有给出百分比阈值，阈值按负载自行设定。
- 响应头 `x-ratelimit-limit-tokens` 低于部署配置的 TPM 时，系统可能正在临时下调该部署的限额。

### 设置告警

以下步骤创建的是 Azure Monitor 的指标告警规则（metric alert rule）：

1. 在 Azure 门户选择 **Monitor**，再选择左侧的 **Alerts**，然后选择 **+ Create** > **Alert rule**。也可以打开 Azure OpenAI 资源，在左侧选择 **Alerts**，再选择 **+ Create** > **Alert rule**，此时范围已设为该资源。
2. 在 **Condition** 标签页，打开 **Signal name** 下拉列表选择指标。列表中没有时，选择 **See all signals** 搜索。
3. 在 **Alert logic** 中，**Threshold** 选择 **Static**，再设置 **Aggregation type**、**Operator** 和 **Threshold value**。
4. 要按部署分别告警，在维度（dimensions）中按 `ModelDeploymentName` 拆分。每个时间序列单独触发告警，也单独计费。要单独监控 429，把 Azure OpenAI Requests 按 `StatusCode` 拆分，再选择 429 对应的取值。取值名称以门户中显示的为准。
5. 在 **When to evaluate** 中设置 **Check every**（检查频率）和 **Lookback period**（回看时长）。
6. 在 **Actions** 标签页选择或创建动作组（action group）。在 **Details** 标签页选择 **Severity** 并填写 **Alert rule name**。
7. 选择 **Review + create**，验证通过后选择 **Create**。

## 429 处理步骤

按顺序处理：

1. 确认是限流问题。即使用量指标低于配额，也可能收到 429。原因见官方页面的说明。
2. 在客户端加入重试与指数退避，避免突发流量一次打满配额。示例见 [处理错误与重试](https://docs.lunalight.top/article/aoai-error-handling-retry)。
3. 在 Azure 门户查看用量指标，判断是否接近当前等级的上限，据此调整负载或部署方式。
4. 持续超限时，申请增加配额（Tier 0 订阅不能申请），或评估预留（Provisioned）类型。预留类型按 PTU 容量计算，不受用量等级约束。

部署类型与配额池的关系见 [如何选择部署方式](https://docs.lunalight.top/article/foundry-choose-deployment)。

## 限制

- 配额数值、等级阈值与申请条件，以官方页面为准。
- 有配额不代表容量可用。PTU 部署可能因容量不足而失败。
- 同一模型在不同区域的配额分配规则因部署类型而异。区域与可用性见 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。

## 参考来源

- [Azure OpenAI in Microsoft Foundry Models 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：配额范围、配额池、等级规则、申请与查询方式、429 处理建议。
- [部署类型](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：各部署类型的数据处理范围与配额入口。
- [Manage Azure OpenAI in Microsoft Foundry Models quota](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota)：配额的查看与申请步骤、速率限制响应头、429 的分类与重试建议。
- [Monitor Azure OpenAI（经典门户版本）](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/monitor-openai)：资源概览中的指标仪表板、Metrics explorer 与诊断设置的入口。
- [Monitoring data reference for Azure OpenAI（经典门户版本）](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/monitor-openai-reference)：指标显示名称、REST API 名称与维度。
- [Create Azure Monitor metric alert rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-metric-alert-rule)：指标告警规则的创建步骤与界面名称。
