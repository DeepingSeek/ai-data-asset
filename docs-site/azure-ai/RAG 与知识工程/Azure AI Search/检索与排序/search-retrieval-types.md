---
title: 全文、向量与混合检索
slug: search-retrieval-types
category: RAG 与知识工程 > Azure AI Search > 检索与排序
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: decision
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview
  - https://learn.microsoft.com/en-us/azure/search/vector-search-overview
read_scope: 正文已读
---

# 全文、向量与混合检索

按查询是否依赖精确词、语义相似度或两者兼有，选择 Azure AI Search 的全文、向量或混合检索。

## 解决的典型问题

- 产品编号、人名这类精确词，用关键词还是向量检索？见“何时选哪种”与“三种检索对比”。
- 用户换了说法提问，或用另一种语言提问，还能搜到吗？见“何时选哪种”。
- 既要精确匹配又要语义匹配，能否同时用？见“核心概念”中的混合检索。

## 核心概念

| 概念 | 含义 |
| --- | --- |
| 全文检索 | 对可搜索的文本字段做词法分析，并用 BM25 等函数排序 |
| 向量检索 | 对嵌入向量做近邻搜索，常见的两种方式是 HNSW 与穷举 KNN（eKNN） |
| 嵌入（embedding） | 由嵌入模型生成的数值向量，存放在向量字段中 |
| 混合检索 | 同一请求同时包含 search 与 vectorQueries，两路并行执行，再用倒数排名融合（RRF）合并为一个结果集 |
| 语义排序 | 对已有结果做二次重排，见[语义排序](https://docs.lunalight.top/article/search-semantic-ranker) |

## 何时选哪种

以下选型规则用于建立初始方案，最终以自有数据的评测结果为准。

1. 查询以精确词为主（产品编号、型号、人名、专有名词、日期）：使用全文检索。
2. 用户会换说法、使用近义词，或跨语言提问：使用支持相关语言的嵌入模型进行向量检索。只用全文检索可能漏掉语义相近的结果。
3. 两类问题都会出现（RAG 中的常见情况）：以混合检索作为起点。混合结果可以再经语义排序重排，前提是内容以散文为主。
4. 查询必须按某个字段显式排序：混合检索中显式排序会覆盖相关性排序，需要单独验证排序结果是否仍符合预期。
5. 没有嵌入模型，或不能承担嵌入调用的成本：只用全文检索。

![图：按嵌入模型可用性、问题类型与用户提问方式，选择全文、向量或混合检索的判断路径](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/search-retrieval-types-01.png)

选型后的效果比较与指标定义，见[RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)。

## 三种检索对比

| 维度 | 全文检索 | 向量检索 | 混合检索 |
| --- | --- | --- | --- |
| 擅长 | 精确词、编号、专有名词 | 语义近似、跨语言、多模态 | 兼顾精确匹配与语义 |
| 弱项 | 近义词、换说法的问题 | 精确编号、罕见词可能漏召回 | 配置与调优更复杂 |
| 过滤与排序 | 支持 | 可用可过滤的文本或数值字段过滤；显式排序会覆盖相关性排序 | 可用可过滤的文本或数值字段过滤；显式排序会覆盖相关性排序 |
| 结果合并 | 单路 BM25 | 单路近邻 | RRF 融合 |
| 是否需要嵌入模型 | 不需要 | 需要 | 需要 |

向量字段本身不可过滤。需要按元数据过滤时，在同一索引中为元数据设置可过滤的文本或数值字段。

## 结构示意

![向量检索的索引与查询流程示意](https://learn.microsoft.com/en-us/azure/search/media/vector-search-overview/vector-search-architecture-diagram-3.svg)

图片来源：[向量检索概述](https://learn.microsoft.com/en-us/azure/search/vector-search-overview)。

## 限制

- 混合检索适用条件与排序行为见[混合检索概述](https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview)。向量功能的区域、层级与配额见[向量检索概述](https://learn.microsoft.com/en-us/azure/search/vector-search-overview)。较早创建且不支持向量的服务，需按该页说明处理。
- 生成嵌入或使用 AI 向量化可能产生模型提供方的费用，费用见对应定价页。
- 向量查询参数（如 k、oversampling、exhaustive）的取值建议，见[向量检索概述](https://learn.microsoft.com/en-us/azure/search/vector-search-overview)。

## 参考来源

- [向量检索概述](https://learn.microsoft.com/en-us/azure/search/vector-search-overview)：向量检索功能、过滤、可用性和限制。
- [混合检索概述](https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview)：全文与向量检索在同一请求中的合并方式。
- [向量检索概述](https://learn.microsoft.com/en-us/azure/search/vector-search-overview)：向量字段、近邻搜索、过滤、可用性与配额。
