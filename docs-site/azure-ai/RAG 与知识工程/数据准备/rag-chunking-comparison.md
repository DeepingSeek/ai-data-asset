---
title: 分块方案对比
slug: rag-chunking-comparison
category: RAG 与知识工程 > 数据准备
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide
  - https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents
read_scope: 正文已读
---

# 分块方案对比

先按文档结构和查询目标选择分块方案，再用自有样本比较检索效果。Azure AI Search 的内置切分方式与参数见[分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)。

## 解决的典型问题

- 整篇文档直接送入模型或块太小，该怎么切？见“核心概念”。
- 不同类型的文档应该用哪种分块方法？见“分块方法对比”与“按文档结构选择”。
- 图片多、描述成本高，怎么控制？见“图片分块的成本控制”。
- 在 Azure AI Search 中，哪些策略有内置支持？见“Azure AI Search 中的内置支持”。
- 组合策略与文档解析有哪些风险？见“组合策略与风险”。
- 哪些情况不需要分块？见“不适用”。

整篇文档直接送入模型成本高，也可能超出 token 上限；块太小又会缺少上下文，关键信息可能分散在多个块中。分块方法要针对具体文档类型和结构选择。

## 核心概念

| 概念 | 说明 |
| --- | --- |
| 分块成本 | 包括每种分块实现的工程投入，以及每份文档的处理成本。文档中有图片时，还要考虑生成图片描述的费用 |
| 加载与分块 | 可以合并在一个流程中，也可以把加载（预处理、持久化）与分块分开 |
| 半永久选择 | 分块策略一旦进入生产，更换会影响下游流程，上线前应充分比较 |

## 分块方法对比

工程投入与处理成本是官方给出的相对评级，属于主观比较，仅供参考。

| 方法 | 工程投入 | 处理成本 | 适用文档类型 | 示例工具 |
| --- | --- | --- | --- | --- |
| 固定大小（带重叠） | 低 | 低 | 散文或非散文，结构少，类型多难以逐个定制的集合 | LangChain 递归切分器 |
| 句子切分 | 低 | 低 | 非结构化的完整句子文本，作为其他方法不适用时的兜底 | spaCy、NLTK、LangChain |
| 语义分块 | 高 | 高 | 多个章节有主题重叠的文档，如财务、医疗文档 | 自定义实现 |
| 自定义代码 | 中 | 低 | 结构可推断的半结构化文档，如专利、论文、保险条款、剧本 | 正则、BeautifulSoup、lxml 等 |
| 语言模型增强 | 中 | 高 | 图片、表格、会议纪要等需要生成文本描述的内容 | Azure OpenAI、OpenAI |
| Azure Content Understanding | 低到中 | 中 | 文档、图片、视频、音频的统一处理 | Content Understanding 及其预置分析器 |
| 文档版面分析 | 中 | 中 | 半结构化文档，如新闻、网页、简历 | Document Intelligence 版面模型、Donut、Layout Parser |
| 图结构分块 | 高 | 高 | 统计类数据较多、需要跨文档关系查询的领域 | Microsoft GraphRAG、Neo4j |
| 预置模型 | 低 | 中到高 | 已有预置模型的结构化文档，如发票、收据、W-2 | Document Intelligence 与 Content Understanding 的预置模型 |
| 自定义模型 | 高 | 中到高 | 高度结构化、又没有预置模型的文档 | Content Understanding 自定义分析器、Document Intelligence 自定义模型 |

## 组合策略与风险

- **固定大小**：简单、可预测。风险是切断句子或段落。
- **可变大小**：按句末标点、换行或标题切分，保留句子结构。风险是块长度不一。
- **语义分块**：按语义单元切分，可跨页，上下文更连贯。风险是成本与实现复杂度更高。
- **组合**：固定与可变结合。例如对文档中段的块附加文档标题，以防止上下文丢失。需要自行实现，Azure AI Search 没有内置支持。
- **文档解析**：把大文档解析为多条检索文档（一对多索引），无需显式切块。严格说这不是分块，但可以达到相近的目的。

## 按文档结构选择

| 结构程度 | 典型文档 | 常用方法 |
| --- | --- | --- |
| 结构化（固定版式） | W-2 表单、保险卡 | 预置模型、自定义模型 |
| 半结构化（有一致的字段或元素） | 发票、收据、网页、Markdown | 文档版面分析模型 |
| 可推断结构（无标记，但有编号层级） | 法规、剧本、制造规格 | 自定义代码、自定义模型 |
| 非结构化 | 调研反馈、邮件、个人笔记 | 句子切分，或带重叠的固定大小分块 |

各方法不限于对应类型。实际项目应通过实验比较不同方法。

## 选择时的其他因素

- **文档形态与密度**：需要保留完整段落时，用较大块并保留句子结构。
- **用户问题类型**：针对具体事实的问题，较大块加重叠更利于保留上下文。
- **下游模型**：摘要与嵌入模型的最佳块长不同，需要找到兼顾各模型的取值。
- **结构化程度**：高度结构化的数据通常需要较少重叠，叙述性文本可以多一些。

## 加载与分块的组织方式

- 先把加载和分块合并在一个流程中，需要时再分离。
- 分离的理由包括：保存预处理结果便于检查、同一份预处理结果可尝试多种分块、加载与分块需要不同的计算资源或安全隔离。
- 避免把文档转成中间格式再分块，否则可能丢失信息。
- 使用 HTML 等带图片引用标签的格式时，解析器不能删除这些标签，否则分块代码无法识别图片位置。

## 图片分块的成本控制

官方建议用缓存降低图片描述的重复成本，流程如下：

1. 以图片内容的哈希作为键，检查是否已有缓存结果，有则直接使用。
2. 用分类器判断图片是否值得处理，并缓存分类结果。
3. 对有价值的图片生成描述，并缓存结果。

图片还需要保留来源地址。若分块后一张图的描述被拆成多块，每块都应带上图片 URL，以便查询时能返回图片来源。

## Azure AI Search 中的内置支持

- **固定大小**：Text Split 技能按字符切分。参数（切分模式、最大长度、重叠等）见[分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)。
- **可变大小**：可用 Content Understanding 技能，或 Text Split 按句切分。
- **语义分块**：可用 Content Understanding 技能并输出 Markdown。语义分块的接口与可用状态见[官方分块说明](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)。它不启用语义排序，图像描述需另行配置。
- **组合**：没有内置支持，需要自行实现。
- **文档解析**：可用 Markdown 或 JSON blob 索引，以及一对多索引。严格说不是分块。

## 不适用

分块用于超出模型输入上限、或整体向量表示效果差的内容。文档整体放得进模型输入上限，且只讨论一个主题时，分块通常不必要。

主题混杂的长页面即使放得进上限，也可能因整体向量表示效果差而需要分块。此时以检索效果为准。

## 检索效果评测

分块方案需要用自有文档和测试查询检验检索结果，不宜只看块数或示例参数。块的检索评测、记录方法和指标见[RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)。

## 架构图

![按文档结构选择分块方法的示意图](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/_images/chunking-approaches-by-document-structure.png)

来源：Develop a RAG Solution on Azure - Chunking Phase

## 相关页面

- [分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)

## 限制

- 成本只是相对评级，不含具体金额。模型与服务的计费见各服务的官方定价页。
- 产品名称与版本会随官方更新变化，最新信息见[RAG 分块阶段](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase)。
- 块大小与重叠参数的设置见[分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)。
- token 计量的接口范围与可用状态见[分块文档](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)。
- 官方示例只是单一样本，参数变化对块数的影响不宜直接套用到其他语料。重叠比例需按样本检查，不宜套用示例值。

## 参考来源

- [RAG 分块阶段](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase)：分块方法的选择依据、加载与分块的组织方式，以及图片分块的处理建议。
- [RAG 解决方案设计与评估指南](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide)：分块在整体 RAG 设计流程中的位置。
- [使用 Azure AI Search 分块文档](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)：内置切分模式、Text Split 参数与示例设置。
