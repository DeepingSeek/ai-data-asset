---
title: 运行评测
slug: foundry-run-evaluation
category: 评测与运行治理 > 应用与智能体评测
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network
  - https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluation-permissions
read_scope: 正文已读
---

在 Microsoft Foundry 门户中为 agent、模型或数据集创建评测、运行并查看结果。上线前用它检验 agent 的行为与安全表现，上线后用它评测真实会话。SDK 方式与评测概念见 [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)。

## 解决的典型问题

- 上线前怎样用测试数据或模拟对话检验 agent 的行为与安全表现？见“步骤”。
- 评测运行慢、超时或字段映射报错，怎么处理？见“排错”。
- 运行完成后怎样查看状态与结果？见“验证”。

## 适用场景

- 上线前：用测试数据或模拟对话检验 agent 的行为、工具调用与安全表现。
- 上线后：对真实会话或已采集的 trace 做评测，监控生产质量。
- 模型对比：用同一数据集比较不同模型部署的表现。

## 前提

| 项目 | 要求 |
| --- | --- |
| Foundry 项目 | 已创建 |
| 角色 | 项目上的 Foundry User 角色；其他评测工作流所需的权限见 [评测工作流权限](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluation-permissions) |
| 判分模型权限 | 若评测会调用模型部署，当前身份还需在 Foundry account 级有 Foundry User 角色；项目级角色不授权模型推理，详见上方权限链接 |
| Traces 权限 | 评测 Traces 时，项目托管身份需在连接的 Application Insights 资源上有 Reader；若表受保护，还需 Privileged Monitoring Data Reader。权限范围见上方链接 |
| 评测对象 | 与目标对应：项目中的 agent、已部署或可即时访问的模型、CSV 或 JSONL 数据集。托管 agent 的部署见 [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent) |
| Azure OpenAI 连接 | 已部署的 GPT 模型，用于 AI 辅助质量评测 |

## 选择评测方式

| 评测对象 | 范围 | 数据来源 | 适用 |
| --- | --- | --- | --- |
| Agent | 完整对话 | 模拟数据 | 上线前测试端到端行为 |
| Agent | 完整对话 | 已有对话 | 上线后监控真实体验 |
| Agent | 单轮 | 已有数据集、合成数据、已有 trace | 调试具体回复与工具使用 |
| 模型 | 单轮 | 合成数据、已有数据集 | 模型补全质量对比 |
| 数据集 | 完整对话或单轮 | 数据集本身即对象 | 评测已生成的输出，不重新运行模型 |

## 步骤

1. 进入入口：左侧 Evaluation 页面点击 Create；或从模型页、agent 页的 Evaluation 标签点击 Create；也可在 agent 的 Playground 标签中点击 Metrics，选择 Run full evaluation。
2. 选择评测对象：Agent、Model、Dataset 或 Traces。选择 Traces 时，会按所选 agent 与时间范围从 Application Insights 检索已有 trace，即选择表中 Agent 单轮的“已有 trace”数据来源。
3. 选择范围（Agent 与 Dataset 对象）：完整对话或单轮。Model 对象仅支持单轮评测。
4. 选择数据来源：
   - 完整对话：模拟数据需上传场景描述数据集，选择模拟用户的模型，并设置每个场景的对话数与最大轮数。已有对话需设置抽样数量与时间范围，再勾选具体会话。
   - 单轮：合成数据需用提示词生成测试查询，所用模型需支持 Responses API。已有数据集需选择项目数据资产中的 CSV 或 JSONL 文件。已有 trace 按时间范围选择，仅 Agent 对象可用。
5. 配置 agent（仅 Agent 对象）：可修改评测时使用的系统提示，并设置用户提示模板，默认为 `{{item.query}}`。
6. 字段映射（使用已有数据时）：完整对话需要 messages 与 tool_definitions；单轮需要 query 与 response，context、ground_truth、tool_calls 等为可选。显示为“未分配”的必填字段需手动指定列，否则评测器会失败。
7. 选择评测器：
   - Agent 评测器：意图解析、任务遵循、工具选择与调用准确性等，仅单轮。任务完成度与客户满意度也属于 Agent 评测器，同时支持整段对话。
   - 质量评测器：连贯性、有据性（Groundedness）、相关性、流畅性等。
   - 风险与安全评测器（仅单轮）：暴力、性内容、自伤、仇恨与不公平等。
   - 自定义评测器：使用项目中已定义的评测器。

   门户会按对象与范围预选评测器。评测器组合见 [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods) 的“按应用类型组合”。
8. 命名并提交，在 Evaluation 列表中查看状态。

## 验证

- 评测列表中该项的状态依次为进行中（In Progress），最终为已完成（Completed）。
- 部分完成（Partial）表示部分评测器失败；失败（Failed）表示整体出错，需查看错误信息。
- 打开结果页查看各评测器的分数与逐条解释。

## 上线决策

评测运行与结果解释见本页“验证”与“排错”。上线是否通过及人工复核要求见[上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 评测超时或很慢 | 行数或会话过多；轮数过高；判分模型配额不足 | 减少行数，降低模拟轮数，检查判分模型配额 |
| 字段映射错误 | 数据集列名与评测器要求不一致；messages 格式有误 | 检查列名，确认 messages 为标准聊天格式 |
| 模型配额超出 | AI 辅助评测消耗 Azure OpenAI 配额 | 使用更小的数据集，或换用配额消耗更低的模型 |
| 必填字段显示为未分配 | 评测器要求的字段未映射 | 手动指定列，否则评测器会失败 |
| 创建评测返回限流 | 评测运行创建频率超过租户、订阅或项目的限制 | 按响应中的 retry-after 等待，使用指数退避重试 |

评测未通过时的回滚与上线决策，见 [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) 的“回滚与上线决策”一节。

## 限制

- 完整对话范围与部分评测器的可用性随官方页面变化，以官方页面为准。
- 音频输入目前仅支持 WAV 格式。
- AI 辅助评测会调用判分模型并产生模型消耗。Agent playground 中的评测默认开启，并计入消耗计费；如需关闭，在 playground 右上角的 Metrics 中取消勾选所有评测器。
- 数据行数、单行大小、模拟对话数与轮数、抽样数量、创建频率等数值限制，以及区域支持，见 [评测区域、限制与虚拟网络](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network)。

## 参考来源

- [评估生成式 AI 应用](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：门户中创建与运行评测的入口、评测对象、数据来源、字段映射与评测器。
- [可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：评测与 playground 评测的计费及默认开启行为。
- [评测区域、限制与虚拟网络](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network)：评测的行数、行大小与速率限制，以及区域与存储说明。
- [评测工作流权限](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluation-permissions)：评测各工作流所需的角色要求。
