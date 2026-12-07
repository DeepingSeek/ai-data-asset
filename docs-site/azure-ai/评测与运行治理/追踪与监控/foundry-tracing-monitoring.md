---
title: 追踪与监控
slug: foundry-tracing-monitoring
category: 评测与运行治理 > 追踪与监控
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-setup
  - https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard
  - https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/continuous-scheduled-evaluation
read_scope: 正文已读
---

托管在 Foundry 中的 agent 连接 Application Insights 后会自动开启服务端追踪，无需改代码；自有应用需要另做客户端插桩。开启后，可以在 Traces 中查看每次运行的输入、输出与工具调用，在 Monitor 标签中查看运行指标，并配置持续评测与告警。

相关页面：[可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)

## 解决的典型问题

- Traces 中看不到数据，怎么办？见“排错”。
- 怎样查看某次 agent 运行的输入、输出与工具调用？见“步骤”中的第 4 步。
- 持续评测与定期评测怎样配置，为什么没有结果？见“步骤”中的第 6、7 步与“排错”。

## 适用场景

- 需要查看某次 agent 运行的输入、输出、工具调用和延迟，定位出错或变慢的步骤。
- 需要在上线后查看 token 消耗、延迟、运行成功率等运行指标。
- 需要对生产流量做持续评测，并在 Foundry 中查看评测分数趋势，或在指标异常时收到告警。

## 前提

| 项目 | 要求 |
| --- | --- |
| Foundry 项目 | 已创建，并至少有一个 agent |
| Application Insights 资源 | 新建或连接已有资源，用于存储 trace |
| 查询权限 | 对连接的 Application Insights 有访问权；查询日志需 Log Analytics Reader 角色；若日志表设为受保护，还需 Privileged Monitoring Data Reader 角色 |
| 客户端 SDK 运行环境 | 需满足各语言 SDK 的运行时要求 |
| 数据保留 | trace 数据保留时间与计费随 Application Insights 配置 |

## 步骤

1. 连接 Application Insights：在 Foundry（new）门户中打开项目，依次选择 Build > Agents，在页面顶部选择 Traces，再点击右侧的 Connect，选择或新建 Application Insights 资源。也可以在 Manage > Project details > Connected resources 中选择 Add connection，添加 Application Insights 连接。
2. 选择插桩方式：
   - 服务端追踪（推荐的起点）：连接后自动启用，不需改代码，适用于 Foundry 中托管的 agent。
   - 客户端追踪：在自有应用中安装 OpenTelemetry 与 Azure SDK 追踪插件，并在创建项目客户端之前开启 GenAI 追踪。C# 的运行时开关与安装包见 [Trace agent 设置](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-setup)。支持的框架包括 LangChain、LangGraph、OpenAI Agents SDK 与 Microsoft Agent Framework，安装包名与代码示例同见该页。
   - VS Code 本地追踪：通过 Microsoft Foundry Toolkit for Visual Studio Code 扩展中的本地 OTLP 兼容收集器接收 span，适合开发调试，不需要 Application Insights。
3. 运行 agent 至少一次（门户或应用中均可）。
4. 在 Traces 中确认出现新 trace，并逐个 span 查看输入、输出和工具调用。trace 与 span 的定义见[可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)。
5. 查看监控仪表板：在 Build > Agents 中选择 agent，打开 Monitor 标签，查看运行指标与评测图表。

   ![Agent 监控仪表板，包含汇总卡片，以及 token 用量、运行成功率和评测分数等图表（来源：Monitor agents with the Agent Monitoring Dashboard）](https://learn.microsoft.com/en-us/azure/foundry/media/observability/how-to-monitor-agents-dashboard/foundry-metrics-dashboard.png)

6. 配置持续评测（每个 agent 响应完成后评测）：
   1. 确认项目的托管身份已分配 Foundry User 角色。未分配时，在 Azure 门户中打开 Foundry 资源的 Access control (IAM)，为项目的托管身份添加该角色。分配角色需要 Owner 或 User Access Administrator 权限。
   2. 打开 agent 的 Monitor 标签，选择齿轮图标进入 Monitor settings。
   3. 在 Recurring evaluations 中选择 Create recurring evaluation，选择持续评测，并配置评估器与每小时运行上限。
   4. 在同一列表中用开关启用或停用规则。停用规则不会删除其配置。
7. 配置定期评测（按计划评测最近的追踪，或评测固定数据集）：
   1. 在左侧导航 Improve 下打开 Evaluations 页面，选择 Create。
   2. 在 Target 中选择 agent，在 Data 中选择数据来源：Live traffic 评测最近的 trace 样本，Existing dataset 把数据集中的查询发送给 agent 并评分。然后设置运行频率。
   3. 创建与运行评测的完整步骤见 [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)。
   4. 用 SDK 配置时需要的运行环境与代码见 [设置持续与定期评测](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/continuous-scheduled-evaluation)。
8. 查看结果（持续评测与定期评测均适用）：在 Improve > Evaluations 中打开 Recurring configs 子页签，找到规则后点击 Last run 打开最新结果。

## 告警配置

告警阈值由团队在上线前定义并留存记录，定义方法见 [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)。告警的功能细节以 [监控 agent 仪表板](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard) 为准。

1. 在 Monitor 标签中打开 Monitor settings（齿轮图标）。
2. 在 Evaluation Alerts 中配置告警，可选对象包括延迟、token 用量、评测分数与红队扫描结果。
3. 如需对 trace 数据做自定义条件，可在连接的 Application Insights 资源中使用 Azure Monitor 告警。

## 告警与负责人

告警发出后，先按告警类型找到负责人，再按事件流程处置。处置步骤（发现、止血、定位、回滚、对外沟通与复盘）见 [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response)。

| 告警类型 | 对应的事件类型 | 负责人 |
| --- | --- | --- |
| 延迟、token 用量 | 可用性故障、成本异常 | 应用负责人 |
| 评测分数 | 质量退化 | 评测负责人 |
| 红队扫描结果 | 安全事件 | 安全负责人 |

## 参数表

| 设置或指标 | 作用 | 说明 |
| --- | --- | --- |
| 服务端追踪 | 无代码改动记录托管 agent 的运行 | 可在 Traces 中查看近期 trace |
| 客户端追踪 | 记录自有应用中围绕 agent 调用的逻辑 | 需额外安装 OpenTelemetry 相关包，具体包名以 SDK 说明为准 |
| Token 用量 | 查看输入输出 token 消耗 | 用量偏高时，可能提示 prompt 或回复过长 |
| 延迟（Latency） | 运行响应时间 | 响应时间明显变长时作为排查起点 |
| 运行成功率 | 完成运行的比例 | 成功率下降时作为排查起点 |
| 持续评测每小时运行上限 | 限制持续评测规则的运行次数 | 默认值见 [设置持续与定期评测](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/continuous-scheduled-evaluation) |

## 验证

- Traces 列表中出现与刚才运行对应的新记录，并显示时间、耗时与状态。
- Monitor 标签中运行指标与评测图表在所选时间范围内有数据。
- 持续评测规则为启用状态，评测运行列表中的状态为已完成（Completed）。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 看不到任何 trace | 未连接 Application Insights；没有近期流量；摄取有延迟 | 确认连接，产生新的 agent 调用，稍候后刷新 |
| 查询或查看时报授权错误 | 缺少 Log Analytics Reader；受保护表缺少 Privileged Monitoring Data Reader | 在连接资源的 Access control (IAM) 中分配角色 |
| 自有应用的 trace 不出现 | 插桩包未安装或未正确配置 | 检查包安装，并按 SDK 页面的客户端追踪说明逐项检查 |
| 仪表板图表为空 | 时间范围不含数据；流量为零；摄取延迟 | 扩大时间范围，产生流量后刷新 |
| 持续评测无结果 | 规则未启用；托管身份缺少 Foundry User；达到每小时上限 | 检查规则状态与角色分配，必要时调整上限 |

## 回滚与清理

不再需要的评测规则用步骤 6 中的开关停用，配置保留。trace 的保留与计费随连接的 Application Insights 资源配置（见前提表）。

## 限制

- trace 可能包含用户输入、模型输出与工具参数，应视为生产遥测，写入前脱敏，并套用相同的访问控制与保留策略。
- 追踪的支持范围因 agent 类型而异（prompt agent、hosted agent 与外部 agent）。各类型的支持情况以 [Trace agent 设置](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-setup) 为准。
- 仪表板中的定期评测、红队扫描与告警的功能与配额，以 [监控 agent 仪表板](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard) 为准。

## 参考来源

- [Trace agent 设置](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-setup)：连接 Application Insights、开启服务端与客户端追踪的步骤。
- [监控 agent 仪表板](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard)：仪表板中的运行指标，以及 Monitor settings 中的 Recurring evaluations 与告警设置。
- [追踪 agent 概念](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept)：追踪的基本概念，包括 trace、span 与工具调用记录。
- [可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：评测、监控与追踪的整体概念与计费说明。
- [设置持续与定期评测](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/continuous-scheduled-evaluation)：Recurring evaluations 的创建、启停与结果查看，以及 Foundry User 角色要求。
