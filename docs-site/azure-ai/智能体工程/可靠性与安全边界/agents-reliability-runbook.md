---
title: 智能体运行的可靠性
slug: agents-reliability-runbook
category: 智能体工程 > 可靠性与安全边界
type: Post
status: Published
last_synced_at: 2026-11-30
read_scope: 正文已读
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns
  - https://learn.microsoft.com/en-us/azure/architecture/patterns/retry
  - https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker
  - https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept
  - https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard
---

# 智能体运行的可靠性

把模型调用、工具调用和智能体循环分别设置超时与停止条件。只对可重试的瞬时故障有限重试；有副作用的工具调用应先确认执行状态，避免重复操作。持续故障通过熔断与降级处理，并记录追踪以便排查。

## 解决的典型问题

- 模型或工具超时后，何时重试、何时终止？见“失败分类”和“处理步骤”。
- 工具会写入数据或发送消息时，如何避免失败重试造成重复操作？见“处理步骤”。
- 智能体反复调用工具时，如何停止运行并返回状态？见“处理步骤”。

## 前提

| 项目 | 要求 |
| --- | --- |
| 智能体与工具清单 | 列出每个智能体调用的模型与工具，并标明工具是否只读或有副作用 |
| 追踪记录 | 能按调用顺序查看模型与工具调用；配置方法见[追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) |
| 代码或配置入口 | 能修改模型与工具调用代码，或能在运行时配置超时和循环上限 |

## 失败分类

| 失败类型 | 典型表现 | 处理方式 | 是否重试 |
| --- | --- | --- | --- |
| 模型调用超时或限流 | 请求超时或服务返回限流错误 | 设置调用超时；遇到限流时延后重试；持续失败时熔断并降级 | 可以有限重试，间隔逐步增加 |
| 工具调用超时或失败 | 工具超时、返回服务端错误或参数格式不符 | 只对可重试的瞬时错误采用退避策略；参数错误和权限拒绝直接终止或回传模型 | 瞬时错误可以；确定性错误不可以 |
| 有副作用的工具调用 | 工具会写入、发送、扣款或创建资源；超时后无法确认操作是否已生效 | 查询操作状态后再决定是否重试；写操作使用幂等键，无法确认时转人工处理 | 默认不自动重试 |
| 迭代无法收敛 | 模型重复调用工具或达到迭代上限 | 终止循环，返回状态与已完成的部分结果 | 不重试 |
| 上下文超长 | 工具结果或历史消息过长，模型报错或响应变慢 | 截断或摘要工具结果，只回传必要字段，再重新发起请求 | 不重试原请求；缩小上下文后可重试 |

![图：失败发生后按是否有副作用、是否为可重试的瞬时错误分流，分别进入查询状态、退避重试、熔断降级或终止](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/agents-reliability-runbook-01.png)

## 处理步骤

1. **设置超时**：分别为模型调用、工具调用和整个循环设置时限。超时后取消仍在运行的调用，并把超时结果写入追踪。超时时限过长会占用线程或连接，也会延迟熔断。
2. **有限重试瞬时故障**：只对可恢复的瞬时错误使用退避重试，并设置重试上限。多个实例同时重试时，错开重试时间，避免继续增加繁忙服务的负载。把重试放在最了解故障的调用层，避免在工具、智能体循环和编排层重复叠加重试。
3. **保护有副作用的操作**：不要自动重试写入、发送、扣款或创建资源的工具。若工具提供查询接口，先确认操作是否已生效；写操作使用幂等键。无法确认执行结果时，暂停操作并等待人工确认。
4. **设置迭代上限**：限制智能体和多智能体循环的最大轮数，并定义达到上限后的处理方式，例如转交人工审核，或带质量提示返回当前最佳结果。检测到同一工具与参数连续重复调用时，也应提前终止。
5. **定义降级路径并配置熔断**：熔断器在正常状态下转发请求并统计失败；失败达到阈值后进入打开状态，后续请求立即失败，不再调用依赖；等待恢复后进入半开状态，只放行少量探测请求。探测成功后关闭熔断器；失败则重新打开。降级路径可以改用其他模型、返回缓存结果或转人工处理。降级响应应注明结果来源和状态。

   ![图：熔断器三种状态，关闭、打开、半开之间的转换条件](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/agents-reliability-runbook-02.png)

6. **记录失败**：记录失败步骤、输入类别和错误码，以便回放。把已恢复的早期重试记录为信息级日志，最终失败再记为错误。追踪可能包含用户输入和工具参数；写入前应脱敏，并沿用运行数据的访问控制。

## 验证

使用固定延迟或固定错误的替身代替真实服务，避免测试产生外部副作用。

| 测试 | 触发方式 | 通过标准 |
| --- | --- | --- |
| 模型调用超时 | 让模型替身的响应时间超过超时设置 | 调用按时取消，循环进入降级路径或返回超时状态，追踪中有对应记录 |
| 只读工具瞬时错误 | 工具替身连续返回可重试错误，之后恢复 | 重试次数不超过上限，恢复后返回结果 |
| 有副作用的工具 | 工具替身执行操作后返回超时错误 | 系统不自动重试；如因故重发，请求使用同一幂等键，操作只生效一次 |
| 迭代上限 | 模型替身每轮都请求同一只读工具 | 达到上限后停止调用工具，并返回相应状态 |
| 熔断打开与恢复 | 依赖连续失败，之后恢复 | 熔断打开后请求进入降级路径；半开探测成功后恢复正常调用 |

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 运行结束，但结果缺少工具返回内容 | 工具错误被吞掉，或模型收到空结果 | 在追踪中检查工具结果与错误，并把错误结构化地回传给模型 |
| 重试后出现重复写入 | 写操作没有幂等键，或有副作用的工具启用了自动重试 | 关闭该工具的自动重试，并为写操作加入幂等键 |
| 迭代上限频繁触发 | 工具结果不足以帮助模型收敛，或指令没有明确停止条件 | 查看追踪中的重复工具调用与参数，调整指令或工具返回字段 |
| 熔断器长时间保持打开 | 半开探测仍失败，或时间窗口与依赖恢复时间不匹配 | 检查依赖健康状况，再调整熔断窗口与阈值 |
| 降级结果过旧 | 缓存没有有效期 | 为缓存设置有效期，并在降级响应中标注结果来源 |
| 追踪中找不到超时记录 | 应用捕获了超时，但没有将其写入追踪 | 在超时和终止路径记录结构化错误，见“处理步骤”第 6 步 |

## 回滚与清理

关闭降级开关后，按以下顺序恢复：

1. 关闭降级开关，确认请求重新进入主路径；在追踪中检查模型和工具调用的耗时与结果。
2. 如果熔断器仍处于打开状态，等待半开探测并检查结果。需要立即恢复时，由运维人员手动复位熔断器。
3. 清理降级期间写入的缓存结果，并检查待人工确认的队列，确认没有需要补做或撤销的挂起写操作。
4. 在 Agent 监控仪表板中检查运行成功率和延迟恢复到降级前水平，再结束事件。指标定义见[Agent 监控仪表板](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard)。

## 相关页面

- [智能体设计与运行循环](https://docs.lunalight.top/article/agents-anatomy-loop)：智能体循环的组成与常见失败模式。
- [单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)：单智能体与多智能体的选择和协调成本。
- [工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection)：防止工具被滥用或越权调用。
- [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)：追踪配置、查看与告警。
- [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)：追踪、监控与评测之间的关系。

## 限制

- 超时、重试次数、退避间隔和熔断阈值取决于所用服务与业务场景，本页不规定数值，应结合官方文档和实测结果设定。
- 不同运行时提供的超时、迭代上限和熔断配置不同，具体能力以相应产品的官方文档为准。

## 参考来源

- [AI Agent Orchestration Patterns](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns)：单智能体迭代上限、多智能体循环上限与兜底行为。
- [Retry pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)：瞬时故障、退避策略、幂等性、重试日志与嵌套重试的影响。
- [Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)：熔断器状态、半开探测、降级与手动复位。
- [Agent tracing overview](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept)：追踪内容以及敏感信息处理建议。
- [Monitor agents with the Agent Monitoring Dashboard](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard)：运行成功率与延迟指标。
