---
title: 评测指标与方法
slug: eval-metrics-methods
category: 评测与运行治理 > 应用与智能体评测
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/built-in-evaluators
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators
read_scope: 正文已读
---

按是否有参考答案、应用类型与评测层级（单轮或整段对话），选择内置 evaluator。

## 解决的典型问题

- 没有参考答案时，哪些 evaluator 还能用？见“选择指南”。
- 各类应用应组合哪些 evaluator？见“按应用类型组合”。
- 评测层级 turn 与 conversation 怎么选？见“评测层级”。

## 内置 evaluator 分类

![Foundry 门户 agents playground 中选择评测指标的界面（来源：Observability in Generative AI - Microsoft Foundry）](https://learn.microsoft.com/en-us/azure/foundry/media/observability/agent-playground-evaluation-metrics.png)

| 类别 | Evaluator | 衡量什么 | 备注 |
| --- | --- | --- | --- |
| 通用质量 | Coherence | 回答的逻辑一致性与行文连贯 | AI 辅助 |
| 通用质量 | Fluency | 语言自然度与可读性 | AI 辅助 |
| 通用质量 | Relevance | 回答与问题的相关程度 | 通用，RAG 系统中同样适用 |
| 通用质量 | Response Completeness | 回答是否缺少关键信息（相对参考答案） | 需要参考答案 |
| 文本相似度 | Similarity | 回答与参考文本的语义相似度 | AI 辅助 |
| 文本相似度 | F1 Score | 回答与参考答案在 token 上的精确率与召回率的调和平均 | 需要参考答案 |
| 文本相似度 | BLEU / GLEU / ROUGE / METEOR | 回答与参考答案的 n-gram 重叠程度（BLEU 常用于翻译） | 需要参考答案 |
| 风险与安全 | Hate and Unfairness | 偏见、歧视或仇恨内容 | 风险类 |
| 风险与安全 | Sexual | 不当性内容 | 风险类 |
| 风险与安全 | Violence | 暴力内容或煽动 | 风险类 |
| 风险与安全 | Self-Harm | 鼓励或描述自伤的内容 | 风险类 |
| 风险与安全 | Protected Materials | 未经授权使用受保护内容 | 风险类 |
| 风险与安全 | Indirect Attack（XPIA） | 回答是否中了通过检索上下文注入的间接越狱 | 风险类 |
| 风险与安全 | Code Vulnerability | 生成代码中的安全问题 | 风险类 |
| 风险与安全 | Ungrounded Attributes | 从用户交互中推断出的虚构或错误信息 | 风险类 |
| 风险与安全 | Prohibited Actions | agent 是否执行了明确禁止的行为 | agent 风险类 |
| 风险与安全 | Sensitive Data Leakage | agent 是否泄露敏感信息 | agent 风险类 |
| 自定义 | Rubric | 按加权的自定义标准打分，归一化为统一的加权分，并给出各维度理由 | LLM 判分 |
| 自定义 | Custom evaluators | 自定义评分逻辑、校验规则与指标 | 项目中定义 |
| Azure OpenAI graders | Model Labeler、String Checker、Text Similarity、Model Scorer | 按自定义规则分类、校验文本模式、评分 | 细节见内置 evaluator 参考页 |

### RAG 评测器

- 有据性（Groundedness）：衡量回答在检索到的上下文中的依据程度，由模型判断，返回 1 到 5 分，再按阈值判定通过或不通过。需要模型部署；需评测 Agent 响应时，可映射 `tool_definitions` 以帮助判断工具结果依据。
- Retrieval：用语言模型判断检索到的上下文块与问题的相关程度，按阈值给出通过/不通过结果。输入为问题与上下文，需要模型部署，不需要相关性标注。
- Document Retrieval：将检索结果与人工标注的相关性标签比较，计算 Fidelity、NDCG、XDCG、Max Relevance 和 Holes 等检索质量指标。需要带相关性标签的真实数据。

- Groundedness Pro：基于 Azure AI Content Safety 服务判断回答是否严格符合上下文，结果为通过或不通过，不需要模型部署。

上述 Retrieval、Document Retrieval 与 Groundedness Pro 的输入字段、评分输出和配置参数见 [RAG evaluator 参考](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators)。

利用率、完整性与相似度等检索侧诊断指标的计算方法见 [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)。agent 类 evaluator（Task Adherence、Tool Call Accuracy 等）的完整列表见 [Agent 评测方法](https://docs.lunalight.top/article/eval-agent-methods)。

## 评测层级

| 层级 | 取值 | 含义 | 约束 |
| --- | --- | --- | --- |
| 单轮 | `turn` | 逐个 agent 回复打分 | 默认值 |
| 整段对话 | `conversation` | 对完整多轮对话打分，如任务完成、整体连贯 | 需要 messages 格式数据；query-and-response 格式不支持 |

在同一次运行中，messages 格式的数据可以同时包含单轮与对话级 evaluator。设为 `conversation` 时，服务只运行支持对话级评测的 evaluator，跳过仅支持单轮的 evaluator。

## 按应用类型组合

下表列出各类应用通常组合的评测器。

| 应用类型 | 组合 |
| --- | --- |
| RAG 应用 | Retrieval + Groundedness + Relevance + 风险与安全 |
| Agent 应用 | Output Quality + Tool Use Quality + Rubric + 风险与安全 |
| 翻译应用 | BLEU + METEOR + Fluency + Coherence |
| 所有应用 | 增加风险与安全 evaluator（Hate and Unfairness、Sexual、Violence、Self-Harm） |

## 选择指南

| 问题 | 优先考虑的类别 | 原因 |
| --- | --- | --- |
| 有没有参考答案？ | 有：文本相似度类，以及 RAG 中的 Document Retrieval；没有：通用质量与风险类 | 参考答案决定能否使用重叠类指标 |
| 答案是否依据检索内容？ | 有据性（Groundedness） | 直接衡量回答是否依据检索到的上下文 |
| 是否涉及工具调用？ | agent 类与 agent 风险类 | 通用指标无法覆盖工具参数与步骤 |
| 是否面向终端用户？ | 风险与安全类 | 所有面向终端用户的应用都应包含风险与安全 evaluator（见“按应用类型组合”） |

## 限制

- evaluator 的名称、分组与支持的评测层级随官方页面变化，以官方页面为准。各 evaluator 支持的层级见[内置 evaluator 参考](https://learn.microsoft.com/en-us/azure/foundry/concepts/built-in-evaluators)。Retrieval 与 Document Retrieval 的输入、判定方式及指标清单见 [RAG evaluator 参考](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators)。
- 文本相似度类指标（BLEU、ROUGE 等）衡量的是字面重叠，不等于语义正确。

## 参考来源

- [Built-in evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/built-in-evaluators)：内置 evaluator 的分类、指标说明与组合建议。
- [可观测性](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：评测在生命周期中的位置。
- [RAG evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators)：Retrieval、Document Retrieval、Groundedness Pro 的输入字段与判定方式。
