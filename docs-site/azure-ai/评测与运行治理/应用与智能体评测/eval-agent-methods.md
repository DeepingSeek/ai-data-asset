---
title: Agent 评测方法
slug: eval-agent-methods
category: 评测与运行治理 > 应用与智能体评测
type: Post
status: Published
last_synced_at: 2026-11-29
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/built-in-evaluators
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview
read_scope: 正文已读
---

为 agent 设计评测时，要覆盖工具调用与步骤，而不只看最终回答：agent 会规划步骤、调用工具并跨多轮对话，只看最终回答发现不了工具选错、参数错误或步骤绕远路。

## 解决的典型问题

- 评测数据从哪里来，一次评测经过哪些步骤？见“数据流”。
- agent 的评测要分哪几个阶段做？见“三个阶段”。
- 哪些 evaluator 能覆盖工具调用与任务完成？见“Agent 相关 evaluator”。

## 核心概念

| 概念 | 含义 | 要点 |
| --- | --- | --- |
| Evaluator（评估器） | 评分方法 | 有的是确定性计算，有的由 judge 模型打分并给出解释；可用内置或自定义 |
| Tracing（追踪） | 记录 LLM 调用、工具调用、agent 决策与服务依赖 | 基于 OpenTelemetry；支持的框架见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) |
| Red teaming（红队测试） | 用模拟攻击探测安全与安全性漏洞 | AI red teaming agent 基于 PyRIT 框架；结果需人工复核后才能判定为真实风险 |
| Continuous evaluation（持续评测） | 对生产流量按采样率评测 | 上线后使用 |
| Scheduled evaluation（定期评测） | 用固定测试集定期评测，发现系统漂移 | 上线后使用 |
| Guardrail（护栏） | 在运行时对输入、工具调用、工具返回、输出做控制 | 与评测的区别见下文“与相邻概念的区别” |

## 与相邻概念的区别

| 对比项 | 关注点 | 典型问题 |
| --- | --- | --- |
| 模型基准 | 不同模型之间横向比较 | 该选哪个模型 |
| Agent 评测 | 单个 agent 的规划、工具调用与输出 | agent 是否把事情做对了 |
| 运行时护栏 | 实时拦截输入、工具调用、工具返回与输出 | 这一次请求是否要阻止 |
| 运营监控 | 生产环境中的延迟、错误、token 与质量趋势 | 系统是否在退化 |

## 数据流

一次 agent 评测分六步进行：

1. 准备输入：使用自带的评测数据集，或让 agent 对测试输入生成回复；也可以直接评测线上追踪（trace）。
2. 采集执行过程：追踪记录 LLM 调用、工具调用、agent 决策与服务依赖。
3. 选择评测层级：`turn` 逐个 agent 回复打分；`conversation` 对整段对话打分，只支持 messages 格式数据。层级取值与数据格式见 [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods) 的“评测层级”。
4. 运行 evaluator：确定性评测器直接计算；AI 辅助评测器由 judge 模型打分，并给出解释。
5. 汇总与比较：与上一版本的基线比较，比较方法见 [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) 的“通过标准”。
6. 上线后回流：持续评测对生产流量按采样率评测，定期评测用固定测试集检测漂移；失败的线上会话补入样例集。

## 关键决策

### 三个阶段

| 阶段 | 目标 | 常用手段 |
| --- | --- | --- |
| 基础模型选择 | 比较模型的质量、任务表现、伦理与安全画像 | Foundry 模型基准（model benchmark）；Azure AI Evaluation SDK 测试指定模型端点 |
| 上线前评测 | 确认 agent 是否可以上线，找出边缘案例 | 自带数据评测（bring your own data）；内置或自定义 evaluator；AI red teaming agent |
| 上线后监控 | 发现真实流量中的质量与安全问题 | 运营指标；持续评测；定期评测；定期红队测试；Azure Monitor 告警 |

![来源：Observability in Generative AI - Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/media/evaluations/lifecycle.png)

图示为官方文档中的 AI 应用生命周期：模型选择、构建应用、运营化。文中的三个阶段按评测目标划分，与图中的阶段不一一对应。

### Agent 相关 evaluator

下表列出官方参考页中的 agent evaluator。

| Evaluator | 衡量什么 |
| --- | --- |
| Task Adherence | agent 是否按系统指令跟进已识别的任务 |
| Task Completion | 是否端到端完成用户请求的任务 |
| Intent Resolution | 是否准确识别并响应用户意图 |
| Customer Satisfaction | 整段对话的满意度（包括六个维度：帮助性、完整性、清晰度、语气、问题解决与适应性） |
| Task Navigation Efficiency | 步骤序列是否接近预期或最优路径 |
| Tool Call Accuracy | 工具调用的整体质量：选择、参数、效率 |
| Tool Selection | 是否选择了最合适、最高效的工具 |
| Tool Input Accuracy | 工具参数是否正确（如类型、格式、完整性） |
| Tool Output Utilization | 是否正确理解并使用工具返回结果 |
| Tool Call Success | 工具调用是否在技术层面成功执行 |

![图：Agent 相关 evaluator 按观察范围分组，工具类只用于单轮，任务完成与满意度也支持整段对话](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/eval-agent-methods-01.png)

Intent Resolution、Task Adherence 与工具类 evaluator 只用于单轮范围。Task Completion 与 Customer Satisfaction 同时支持整段对话。

批量组合型 evaluator 把多项判断合并为一次 judge 调用：Output Quality 合并流畅度、连贯性、意图解析、任务遵循、有据性与任务完成；Tool Use Quality 合并五个工具类 evaluator。

各类应用的 evaluator 组合（含 Agent 应用）见 [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods) 的“按应用类型组合”。

## 失败模式

| 失败模式 | 表现 | 处理 |
| --- | --- | --- |
| 评测器与任务不匹配 | 只用通用质量指标评测需要调用工具的任务，工具参数错误不会反映在分数上 | 补充工具类与任务类 evaluator，见“Agent 相关 evaluator” |
| 评测层级用错 | 对需要整段对话才能判断的任务只做单轮评测；或对 query-and-response 数据设为 conversation | 按任务范围与数据格式选层级；conversation 需要 messages 格式 |
| 评测数据与线上分布不一致 | 样例集多为单轮短问题，线上是多轮长对话，离线分数达标而线上失败 | 把线上失败会话补入样例集，见 [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) 的“样例集准备” |
| judge 模型偏差 | 评审模型对某类回答偏严或偏松，分数直接比较会得出错误结论 | 与人工抽检对照后再采信，见 [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) 的“人工评测” |

## 限制

- evaluator 名称、分组与可用范围会随官方页面更新，以官方页面为准。
- judge 模型类 evaluator 会给出解释，但评分结果仍需与人工抽检对照。

## 参考来源

- [可观测性](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：生命周期三阶段、追踪、红队与持续评测。
- [Built-in evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/built-in-evaluators)：agent evaluator 的名称、用途与组合型 evaluator 的构成。
- [Foundry 护栏概览](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview)：护栏的干预点与动作，用于区分护栏与评测。
