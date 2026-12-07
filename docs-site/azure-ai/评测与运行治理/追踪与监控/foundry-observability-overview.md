---
title: 可观测性概览
slug: foundry-observability-overview
category: 评测与运行治理 > 追踪与监控
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept
  - https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview
  - https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network
  - https://azure.microsoft.com/pricing/details/foundryobservability/
read_scope: 正文已读
---

要观测 Foundry 中的 AI 应用，需要看三类数据：评测给输出的质量与安全性打分，监控记录上线后的运行指标和质量趋势，追踪记录一次运行中每一步的输入、输出与工具调用。追踪与监控数据存放在连接的 Application Insights 资源中，评测结果在 Foundry 的 Evaluations 页面和 agent 的 Monitor 标签中查看。

相关页面：[追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)、[Agent 评测方法](https://docs.lunalight.top/article/eval-agent-methods)（生命周期三阶段）

## 解决的典型问题

- 怎样度量模型输出的质量、依据性与安全性？见“观测对象”。
- 一次 agent 运行出错，问题出在哪一步？见“数据流”中的追踪，排查步骤见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)。
- 上线后质量漂移，怎样及时发现？生命周期三阶段见 [Agent 评测方法](https://docs.lunalight.top/article/eval-agent-methods)，监控与告警见“数据流”。

## 观测对象

| 对象 | 解决的问题 | 产出的数据 | 要点 |
| --- | --- | --- | --- |
| 评测（Evaluation） | 输出的质量、安全与可靠性是否达标 | evaluator 评分与解释 | 内置 evaluator 覆盖连贯性、流畅性、基于依据性、相关性、安全性以及 agent 工具调用等，也可自定义 |
| 监控（Monitoring） | 上线后的运行与质量趋势 | 延迟、token 消耗、错误率、质量分数 | 与 Application Insights 集成，可对质量阈值或有害内容设置告警 |
| 追踪（Tracing） | 一次运行中每一步发生了什么 | trace、span、工具调用记录 | 基于 OpenTelemetry。trace 是一次运行的完整记录，span 是其中的单个步骤 |
| Evaluator | 具体的评分方法 | 分数，部分附带说明 | 确定性计算与 AI 辅助（由判分模型打分）两类 |

## 数据流

| 环节 | 输入 | 输出 | 说明 |
| --- | --- | --- | --- |
| 应用或 agent | 用户请求、模型调用、工具调用 | span（基于 OpenTelemetry） | 托管 agent 使用服务端追踪，无需改代码；自有应用需做客户端插桩。Agent 在 Foundry 之外运行时，可注册为外部 agent，把 trace 发送到同一个 Application Insights 资源，注册步骤见 [监控 agent 仪表板](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard) |
| Application Insights | span、运行指标、token 与延迟数据 | Traces 页与仪表板数据 | 追踪与监控数据存放于连接的资源中 |
| 评测 | 数据集、模拟或真实会话、按 agent 与时间范围选取的 trace | evaluator 分数与解释 | 按 trace 评测时，从连接的 Application Insights 取数；AI 辅助 evaluator 调用判分模型 |
| 监控与告警 | 运行指标与评测分数 | 仪表板图表、告警通知 | 告警阈值由团队定义，见 [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) |

![图：托管智能体与自有应用的追踪数据汇入同一 Application Insights 资源，再流向追踪仪表板、监控告警与按 trace 的评测](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-observability-overview-01.png)

## 关键决策

| 决策 | 选择 | 代价 |
| --- | --- | --- |
| 评测、监控、追踪是否分开配置 | 分开配置，各自回答不同问题 | 需要维护三类配置和三个查看入口，跨类别排查时要靠版本字段与时间范围关联 |
| 遥测放在哪里 | 追踪、监控与按 trace 的评测共用连接的 Application Insights 资源 | 保留期与费用随该资源的配置；查询这些数据需要对该资源的相应角色（见[追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)的前提） |
| 版本字段 | 在 trace 与评测记录中写入提示词版本、模型部署名与应用版本 | 应用代码要在每次调用时写入这些字段；上线前未写入的历史数据无法按版本拆分 |
| 插桩方式 | 托管 agent 用服务端追踪，自有应用的业务逻辑另做客户端插桩 | 托管 agent 免改代码，但服务端追踪看不到自有应用中的逻辑；客户端插桩要维护依赖包与配置 |

## 失败模式

| 失败模式 | 表现 | 设计上的应对 |
| --- | --- | --- |
| 日志没有版本字段 | 只能看到整体指标，无法按提示词版本拆分，退化时找不到是哪次变更引起的 | 按上文“关键决策”中的版本字段写入 |
| 告警只看平均值 | 平均延迟正常，但少数最慢的请求（尾部延迟）已经影响用户，告警不触发 | 对延迟设置尾部分位数告警，并按 agent 分别统计 |
| 只评测线上流量 | 线上流量每天不同，分数波动无法区分是模型变化还是流量变化 | 用固定测试集做版本对比，线上采样用于发现新问题 |

排错步骤（看不到 trace、授权错误、仪表板为空等）见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) 的“排错”一节。

## 与相邻能力的关系

| 对比对象 | 关注点 | 与可观测性的关系 |
| --- | --- | --- |
| Foundry 评测 | 输出质量与安全评分 | 评测可针对数据集、模拟会话或生产 trace 进行 |
| Foundry 治理（原称 Control Plane） | 企业 AI 车队的集中管理 | Manage 中的 Operations 汇总跨项目的调用、错误、延迟和 token 用量；再进入项目级监控查看可用的 trace 与评测 |

## 限制

- 风险与安全评测、agent playground 中的评测按消耗计费，计费标准以 [Azure 定价页](https://azure.microsoft.com/pricing/details/foundryobservability/) 为准。
- Agent playground 中的评测默认开启，关闭方法见 [可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)。
- AI 辅助 evaluator 的区域支持与评测运行的速率限制，见 [评测区域、限制与虚拟网络](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network)。
- 多 agent 场景中 span 的嵌套关系，以 [追踪 agent 概念](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept) 为准。

## 参考来源

- [可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：评测、监控与追踪三类能力的定义、生命周期阶段与计费说明。
- [追踪 agent 概念](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept)：追踪的基本概念，包括 trace、span 与工具调用记录。
- [监控 agent 仪表板](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard)：仪表板中的运行指标，以及 Monitor settings 中的周期性评测与告警设置。
- [Foundry 治理概览](https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview)：Manage 中的 Operations 与 Compliance 概述（原称控制平面）。
- [评测区域、限制与虚拟网络](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network)：AI 辅助 evaluator 的区域支持与评测运行的速率限制。
- [Azure 定价页](https://azure.microsoft.com/pricing/details/foundryobservability/)：评测与监控相关功能的计费说明。
