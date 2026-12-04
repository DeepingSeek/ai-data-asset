---
title: 架构模式选型
slug: arch-pattern-selection
category: 架构与选型 > 企业参考架构
type: Post
status: Published
last_synced_at: 2026-12-01
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-agentic
read_scope: 正文已读（智能体编排模式页的复杂度分级与概述；RAG 设计指南的标准 RAG 与智能体式 RAG 对比）
content_role: decision
volatility: medium
---

# 架构模式选型

从能满足需求的最简单层级开始，只在任务超出该层能力时升级。每升一级都会增加协调开销、延迟和调试成本。

## 解决的典型问题

- 任务应该用直接模型调用、RAG 还是智能体？见“复杂度分级”。
- 什么情况下才需要多智能体？见“选择路径”第 4 步。
- 确定层级后，如何选择实现方式？见“选择路径”第 5 步。

## 适用与不适用

本页用于立项阶段的架构层级选择，在估算成本与评估风险前使用。具体产品与 SDK 的选择见 [Agent 类型对比](../../Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-agent-types.md) 与 [部署类型与区域范围](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-deployment-types.md)。

## 复杂度分级

官方指南建议从满足需求的最低复杂度开始；增加编排层级会带来协调开销、延迟和成本。

| 层级 | 适用任务 | 代价与限制 |
| --- | --- | --- |
| 直接模型调用 | 分类、摘要、翻译等单步任务，提示词即可完成 | 最简单。没有智能体逻辑，也没有工具访问 |
| 标准 RAG（固定检索流程） | 问题能对应一次检索、一个索引 | 检索步骤固定。多步推理、运行时选择数据源或拆分问题时不够用 |
| 单智能体带工具 | 单一领域内的请求多样，部分请求需要按需调用工具或数据源 | 比多智能体容易调试和测试。需设置迭代上限，防止工具调用无限循环 |
| 多智能体编排 | 跨领域问题、各智能体需要独立安全边界，或能并行专业化的任务 | 增加协调开销、延迟与故障模式。单智能体无法可靠完成时才采用 |

智能体式 RAG 由智能体按需调用检索工具，可使用单个智能体和一个或多个工具；若任务需要多个专业智能体协作，再评估多智能体编排。

## 选择路径

先判断单次调用或固定检索能否满足任务，再评估智能体层级：

![图：从直接模型调用到多智能体编排，逐层升级的判断顺序（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/arch-pattern-selection-01.png)

1. 提示词能完成的单步任务，使用直接模型调用。
2. 问题能对应一次固定检索，用标准 RAG。参考 [RAG 参考架构](../../RAG%20与知识工程/RAG%20架构/rag-reference-architecture.md)。
3. 查询需要按需选择工具、数据源或多步检索，用单智能体。工具调用见 [工具调用与结构化输出](../../智能体工程/工具调用与结构化输出/agents-tool-calling.md)。
4. 当单智能体因提示复杂、工具过多或安全边界要求而无法可靠完成时，再评估多智能体编排。该判断是架构取舍，不是产品能力承诺。模式选择见[单智能体与多智能体](../../智能体工程/编排与多智能体/agents-single-vs-multi.md)。
5. 层级确定后，再决定实现方式：声明式智能体或托管智能体，见 [Agent 类型对比](../../Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-agent-types.md)。

## 关键决策

- 从最低可行层级开始，只有当前层级无法满足明确需求时才升级。
- 采用多智能体需要明确理由，例如安全边界、跨领域职责或并行专业化；否则优先单智能体。

## 失败模式

| 风险 | 触发条件 | 应对 |
| --- | --- | --- |
| 过度设计 | 简单查询也使用多智能体 | 按分级逐层检查，能在低层级满足时不升级 |
| 工具调用循环 | 单智能体没有迭代上限 | 设置迭代上限，并在追踪中观察调用次数 |
| 协调失败 | 多智能体之间的上下文丢失、重复或结果汇总出错 | 明确编排模式与结果汇总方式，并用端到端评测检查结果 |

## 限制

- 复杂度分级用于比较架构取舍，不限定特定框架或平台。具体产品与 SDK 的能力以官方页面为准。

## 参考来源

- [AI Agent Orchestration Patterns（Azure Architecture Center）](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns)：复杂度分级、单智能体与多智能体的适用条件。
- [Design and Develop a RAG Solution on Azure（Azure Architecture Center）](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide)：标准 RAG 与智能体式 RAG 的区别。
- [Develop an Agentic RAG Solution on Azure（Azure Architecture Center）](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-agentic)：智能体按需调用一个或多个检索工具的模式与成本、延迟权衡。
