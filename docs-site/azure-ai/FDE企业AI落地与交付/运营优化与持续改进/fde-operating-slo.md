---
title: 企业 AI 应用的运行指标与 SLO
slug: fde-operating-slo
category: FDE企业AI落地与交付 > 运营优化与持续改进
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: reference-card
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
  - https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response
read_scope: 仅元数据
---

# 企业 AI 应用的运行指标与 SLO

上线后，团队用八项运行指标判断 AI 应用是否按交付要求运行：可用性、P95 延迟、任务完成率、有据率、工具成功率、安全触发率、降级率和单任务成本。每项指标写明定义、测量口径和归属角色。目标值由团队在[交付契约](https://docs.lunalight.top/article/fde-delivery-contract)中设定，并登记为 SLO（服务水平目标，Service Level Objective）。

## 指标清单

| 指标 | 定义 | 测量口径 | 归属角色 |
| --- | --- | --- | --- |
| 可用性 | 统计窗口内得到正常响应的请求占比 | 成功响应数除以总请求数。超时和 5xx 计为不可用。安全策略主动拦截单独计入安全触发率，不计入不可用 | 平台团队 |
| P95 延迟 | 95% 的请求在该时间内完成 | 按场景分开统计，问答、工具调用、批处理不混算。流式输出时同时记录首个 token 的时间，区分等待与生成耗时 | 应用负责人 |
| 任务完成率 | 发起的任务中，无需人工接管即达到结束状态的占比 | 以任务为分母。“结束状态”的判定标准由业务负责人写入评测集，系统不自行判断 | 业务负责人 |
| 有据率 | 答案的关键结论带有可核验来源，且来源支持该结论的占比 | 按抽样核对。“引用存在”与“引用支持结论”分别记录 | 评测负责人 |
| 工具成功率 | 智能体调用工具后返回预期结果的占比 | 按工具分开统计。失败原因分为参数错误、权限拒绝、超时和下游错误四类 | 应用负责人 |
| 安全触发率 | 输入或输出被内容安全策略、Prompt 注入检测拦截的占比 | 按拦截类型分开统计。短时间内突增视为事件信号，进入事件处置流程 | 安全负责人 |
| 降级率 | 请求走入降级路径（简化回答、转人工、返回缓存结果等）的占比 | 按降级原因分开统计。降级的触发条件在上线前写定 | 应用负责人、运维负责人 |
| 单任务成本 | 完成一个任务的平均费用，包括模型调用、检索、工具与重试 | 按任务类型统计，与账单对账。重试产生的费用单独列出 | 业务负责人、运维负责人 |

## SLO 的登记方式

每项指标登记时写明以下四项：

1. 目标值与统计窗口，例如按日或按周计算。
2. 告警阈值与接收人。
3. 超限时的动作，例如暂停灰度发布、切换到降级路径，或进入事件处置流程。
4. 复盘的周期与负责复盘的角色。

## 指标之间的读法

单个指标变化时，需要同时看下列组合才能判断原因。

| 观察到的变化 | 常见原因 | 先查看 |
| --- | --- | --- |
| 可用性下降 | 依赖服务故障、限流或部署错误 | 错误分类与部署记录 |
| P95 延迟上升，可用性不变 | 检索或工具调用变慢，或输出变长 | 分段耗时，检索与工具的单独延迟 |
| 有据率下降，任务完成率不变 | 检索结果变差，或模型脱离引用作答 | 检索命中记录与抽样核对结果 |
| 工具成功率下降 | 参数格式变化、权限收紧或下游接口变更 | 工具失败的原因分类 |
| 降级率上升，可用性不变 | 服务没有宕机，但某条路径持续降级，多为容量或质量问题 | 降级原因分类 |
| 单任务成本上升，任务完成率不变 | 重试增多、上下文变长或检索返回过多片段 | 重试次数与输入长度分布 |
| 安全触发率突增 | 异常输入集中出现，或策略误伤正常请求 | 拦截样本与误伤复核 |

## 限制

- 本栏目采用的工作方法：这组指标与口径是本栏目的做法，不是行业标准。
- 目标值、统计窗口与告警阈值由团队决定，本栏目不给数字。
- 指标的采集方式与可用的监控功能以官方页面为准。
- 有据率与任务完成率依赖抽样或评测，口径需要与评测集一起定义。

## 相关页面

- [Foundry 可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)：指标、日志与追踪的采集入口。
- [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)：请求级追踪，用于定位延迟和工具调用的失败环节。
- [AI 应用事件处置](https://docs.lunalight.top/article/ai-app-incident-response)：指标异常后的事件分类与升级。
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)：有据率与任务完成率的评测口径。
- [企业 AI 应用生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)：日志告警与成本预算两项的上线前检查要求。
- [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)：上线前的验收指标，验收指标与运行指标应使用同一组定义。

## 参考来源

- [Foundry 可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：日志、追踪与指标的采集概念。
- [生成式 AI 应用评测](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：生成式 AI 应用的评测方法，有据率与任务完成率可对照其口径。
- [安全事件响应框架](https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response)：安全相关指标突变时的响应框架。
