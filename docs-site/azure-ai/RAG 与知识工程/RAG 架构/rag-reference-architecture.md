---
title: RAG 参考架构
slug: rag-reference-architecture
category: RAG 与知识工程 > RAG 架构
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization
read_scope: 正文已读
---

# RAG 参考架构

RAG（检索增强生成）的标准参考架构包含两条流：查询时运行的应用流，以及为检索准备数据的数据管道。两条流的组件与产品对应关系，以及企业场景中的数据流，见 [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)。

## 解决的典型问题

- 模型不了解企业私有数据，怎么让回答基于这些资料？见“应用流”。
- 数据管道要经过哪些步骤，每步做什么？见“数据管道”。
- 管线出问题时，先查哪里？见“失败模式”。

语言模型不了解企业私有数据。RAG 的做法是：查询时先检索相关内容，再把检索结果与问题一起放进提示词，让模型基于这些上下文作答。分块方式、嵌入模型、索引配置和检索方式都会影响结果，因此需要按阶段设计和评估。

## 典型条件

适用：

- 回答需要基于企业私有资料或内部文档，而模型训练数据不包含这些内容。
- 方案需要同时处理权限、网络隔离与数据来源管理，应在设计时确定。

不适用：

- 问题只需要模型已有的通用知识。直接调用模型更简单。
- 问题需要多步推理、动态选择来源或运行时拆分查询。这类问题的取舍见下文的 Agentic RAG 对比。

## 数据流

### 应用流（查询时）

1. 用户在智能应用中提问。
2. 应用调用编排器（orchestrator）。团队可以用 Microsoft Agent Framework、Semantic Kernel、Foundry Agent Service 或 LangChain 实现编排。
3. 编排器决定在 Azure AI Search 上执行哪种检索，并发出查询。
4. 编排器取前 N 个结果，与问题一起组装成提示词，发送给语言模型。
5. 编排器把回答返回智能应用，由用户阅读。

### 数据管道（离线准备）

数据管道对每个文件逐一处理，分为四个步骤：

1. **分块（Chunking）**：把文件切成语义相对完整的片段，每块尽量只表达一个概念。
2. **丰富（Enrich）**：为块补充标题、摘要、关键词等元数据，支持过滤与检索。
3. **向量化（Embed）**：用嵌入模型把块及需参与向量检索的字段转为向量。
4. **持久化（Persist）**：把块写入搜索索引，供应用流检索。

分块与向量化也可以交给索引器完成（集成向量化），操作步骤见 [分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)。

## 标准 RAG 与 Agentic RAG

| 维度 | 标准 RAG | Agentic RAG |
| --- | --- | --- |
| 检索决策 | 设计时固定，每次查询走同一条流程 | 代理在运行时决定是否检索、查哪个索引、检索几步 |
| 适用场景 | 单次检索、单一索引即可回答 | 多步推理、动态选择来源、运行时拆分查询、检索与动作结合 |
| 评测维度 | 见[RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics) | 工具选择准确率、每次请求的工具调用次数与端到端延迟 |

标准 RAG 按固定顺序执行，不适合所有场景。选型需要结合查询类型判断。

## 设计阶段与关键决策

设计时按阶段确定决策与验收标准，每个阶段可以独立评估。

| 阶段 | 要做的事 | 关键决策 |
| --- | --- | --- |
| 准备 | 明确业务领域；收集有代表性的测试文档和测试查询，包括合成查询和文档未覆盖的查询 | 测试集能否代表真实问题 |
| 分块 | 评估分块成本；判断媒体内容中哪些要忽略、哪些要保留；选择分块方法 | 分块方法是否与文档结构匹配，见[分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison) |
| 块丰富 | 清洗块内容；补充元数据 | 哪些元数据用于过滤与检索 |
| 嵌入 | 选择并评估嵌入模型 | 领域词汇是否与模型词汇匹配 |
| 信息检索 | 配置索引与向量设置；选择向量、全文、混合或多次检索；评估检索结果 | 是否需要查询拆分与过滤 |
| 端到端评估 | 评估回答质量指标；记录超参数与结果；聚合并可视化 | 指标定义见[RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics) |

## 企业部署的约束

企业部署在管线之外增加网络、身份、内容安全与区域约束，边界见 [企业 AI 参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)。管线本身有两项约束：

- 使用安全过滤模式时，每个索引块都要带有授权标识字段。权限过滤的做法见[安全过滤](https://docs.lunalight.top/article/search-security-filter)。
- 保留独立的、可定期更新的权威数据源，以便重建索引。

## 失败模式

- **阶段相互影响。** 分块、嵌入与检索的问题会相互放大，需要逐阶段验证。
- **无权内容进入提示词。** 场景层面的表现与检验方法见[企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)的失败模式与验收。
- **嵌入调用被限流。** 集成向量化使用模型配额，服务会对限流请求执行内置重试。配额仍不足时，索引器可能有文档未处理；为索引器设置计划运行可再次处理未完成项。详见[集成向量化概览](https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization)。
- **工具与模型、区域组合不支持。** 工具支持取决于模型与区域。不支持的组合可能在创建时通过，运行时失败。
- **数据源缺少权威副本。** 没有独立的权威数据源时，索引损坏或分块策略变更后无法从源头重建。

## 成本驱动因素

- 文档量与更新频率：决定切分与嵌入调用的次数。
- 块的大小与检索返回的块数：决定提示词长度与模型输入量。
- 查询量与并发：决定检索调用与模型调用的次数。
- 嵌入模型的配额：索引与查询若共用同一模型的配额，二者会相互影响。

估算方法见 [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)。

## 参考实现入口

- 门户与操作步骤：[用导入数据向导创建向量检索索引](https://docs.lunalight.top/article/search-import-wizard-index) 与 [分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)。
- 开源样例：[开源项目索引](https://docs.lunalight.top/article/samples-open-source-index)。

## 架构图

![RAG 高层架构图](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/_images/rag-high-level-architecture.svg)

来源：Design and Develop a RAG Solution on Azure

设计问题示意图列出设计 RAG 方案时需要回答的问题，与上文的设计阶段表对应。

![RAG 设计问题示意图](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/_images/rag-high-level-architecture-questions.svg)

来源：Design and Develop a RAG Solution on Azure（Microsoft Learn）

## 相关页面

- [分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison)
- [分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)
- [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)
- [安全过滤](https://docs.lunalight.top/article/search-security-filter)
- [企业 AI 参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)
- [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)
- [部署类型](https://docs.lunalight.top/article/foundry-deployment-types)
- [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)

## 限制

- 延迟、成本、并发与配额需要按实际负载测算。
- 管线设计不包含多区域容灾，区域边界见 [企业 AI 参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)。
- 编排框架和托管服务会更新，支持范围见[RAG 解决方案设计与评估指南](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide)。
- 区域、模型与工具支持，以及配额限制会随官方更新变化，最新说明见 [企业 Foundry 聊天基线](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)。
- 检索与回答的通过阈值由团队按业务要求确定。
- Agentic RAG 的评测维度与实现细节只做概述。

## 参考来源

- [RAG 解决方案设计与评估指南](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide)：RAG 应用流、数据管道与设计阶段。
- [RAG 分块阶段](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase)：数据管道中分块与丰富步骤的说明。
- [企业 Foundry 聊天基线](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：企业部署的网络、会话与内容安全要求，以及单区域设计。
- [集成向量化概览](https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization)：索引器驱动的切分与向量化，以及嵌入配额的影响。
