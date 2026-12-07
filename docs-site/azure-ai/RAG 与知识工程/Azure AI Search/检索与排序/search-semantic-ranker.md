---
title: 语义排序
slug: search-semantic-ranker
category: RAG 与知识工程 > Azure AI Search > 检索与排序
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/search/semantic-search-overview
  - https://learn.microsoft.com/en-us/azure/search/semantic-how-to-configure
  - https://learn.microsoft.com/en-us/azure/search/semantic-how-to-query-request
  - https://learn.microsoft.com/en-us/azure/search/semantic-how-to-enable-disable
  - https://learn.microsoft.com/en-us/azure/search/search-region-support
read_scope: 正文已读
---

# 语义排序

语义排序在 Azure AI Search 的初始检索结果上执行二次排序，并可返回从文档原文抽取的语义标题（captions）与答案。它不会在整个语料库上重新检索，也不生成新文字。

## 解决的典型问题

- 结果是词多但不相关的文档排在前面，怎么办？见“核心能力”中的 L2 重排与“语义配置步骤”。
- 结果页怎样快速展示最相关的原文句子？见“核心能力”中的语义标题与高亮。
- 语义排序会不会重新检索整个语料，或生成新文字？见“能做与不能做”与“失败模式”。

关键词或 RRF 的初始排序只看词与分数，可能把“词多但不相关”的文档排在前面。语义排序在初始结果上增加一层语义相关性判断，并抽出最能概括文档的原文句子，便于在结果页展示。

## 核心能力

| 能力 | 作用 | 说明 |
| --- | --- | --- |
| L2 重排 | 对 BM25 或 RRF 的初始结果重新打分 | 始终执行 |
| 语义标题与高亮（captions、highlights） | 从字段中抽取原文句子，并标出关键短语 | 结果为原文，不是生成文本 |
| 语义答案（answers） | 查询为问句且文档中有答案式文本时，返回一个答案 | 可选 |
| 查询改写（query rewrite） | 把文本查询扩展为多个变体，修正拼写或加入同义表达 | 可用状态与调用条件见“限制” |

## 处理流程

| 阶段 | 做法 |
| --- | --- |
| 收集与摘要 | 只有排在前列的一部分初始结果进入语义排序。每个文档的摘要输入有 token 上限，title 与 keywords 有各自的上限，content 使用剩余 token |
| 打分 | 为每个文档给出 @search.rerankerScore，分数越高越相关 |
| 输出 | 按分数降序返回重排结果、captions 与 answers |

![图：语义排序在排名靠前的初始结果上做二次排序，输出重排结果，不补回未召回的内容](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/search-semantic-ranker-01.png)

超出上限的内容会被忽略，因此语义配置中应把最重要的字段排在前面。

## 分数含义

| 分数 | 含义 |
| --- | --- |
| 4 | 高度相关，完整回答问题 |
| 3 | 相关，但缺少使其完整的细节 |
| 2 | 部分相关，只回答了问题的一部分 |
| 1 | 相关，但只回答了很小一部分 |
| 0 | 不相关 |

分数分布可能因基础设施状况与模型更新而变化，自定义阈值时不宜设得过细。

## 能做与不能做

| 能做 | 不能做 |
| --- | --- |
| 把语义上更贴近查询意图的结果提前 | 在整个语料库上重新检索 |
| 找到可用于标题与答案的原文片段 | 生成新的文字或信息 |
| 按查询意图对结果做语义判断，适用于以散文组织的内容 | 答案不在结果中时给出答案 |

## 语义配置步骤

1. 确认区域与计费。服务所在区域需支持语义排序，区域清单见[区域支持](https://learn.microsoft.com/en-us/azure/search/search-region-support)。计费方案默认为免费计划，超出免费额度后需切换到标准计划，操作见[启用或禁用语义排序计费](https://learn.microsoft.com/en-us/azure/search/semantic-how-to-enable-disable)。
2. 选择语义字段。一个标题字段（短字符串）、若干内容字段（自然语言段落）、可选的关键词字段。字段必须是可搜索、可返回的字符串，并按优先级排列。
3. 在索引中添加语义配置。索引定义中的 `semantic` 节，最小结构见[索引字段设计](https://docs.lunalight.top/article/search-index-fields)。语义配置可随时新增或修改，无需重建索引。
4. 设置查询。将 `queryType` 设为 `semantic` 并指定语义配置名。`queryType=semantic` 需要非空的纯文本或混合查询，不支持空查询、纯向量查询、简单语法、Lucene 语法或覆盖相关性分数的显式排序。需要摘录时请求 captions，需要答案时请求 answers。
5. 验证。用一组已知答案的问题检查结果顺序与 @search.rerankerScore 是否合理，并确认 captions 为原文句子。

## 失败模式

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 搜索请求返回错误，语义排序未运行 | 查询为空、使用不兼容的语法，或添加了覆盖相关性分数的显式排序 | 提供非空自然语言查询，移除显式排序，并检查请求模式，见[语义查询请求](https://learn.microsoft.com/en-us/azure/search/semantic-how-to-query-request) |
| 重排后结果几乎不变，或正确文档仍不在结果中 | 初始结果没有召回相关文档。语义排序只重排已有结果，不会补回语料中未召回的内容 | 先检查召回，见[全文、向量与混合检索](https://docs.lunalight.top/article/search-retrieval-types)，再评估重排 |
| 标题或摘录为空 | 语义配置没有合适的标题字段或内容字段，或字段不可搜索、不可返回 | 补充字段并满足属性要求，见[索引字段设计](https://docs.lunalight.top/article/search-index-fields) |
| 答案缺失 | 查询不是问句，或文档中没有答案式文本。语义排序不会生成答案 | 接受无答案结果，或改进内容的表述 |
| 关键信息没有参与排序 | 长文本被截断，关键字段排在后面 | 按优先级调整字段顺序，把最能概括内容的字段放在前面 |
| 语义查询的费用高于预期 | 自动化脚本批量发起语义查询；只有搜索字符串非空的查询才计费 | 监控用量，只对需要语义排序的查询设置 queryType 为语义 |
| 同一查询的分数与顺序在不同时间略有变化 | 基础设施状况与模型更新会改变分数分布 | 阈值不要设得过细，并用自有数据评测 |
| 查询改写结果不稳定，或区域不可用 | 支持区域与请求条件不满足 | 查阅[语义排序概述](https://learn.microsoft.com/en-us/azure/search/semantic-search-overview)及[区域支持](https://learn.microsoft.com/en-us/azure/search/search-region-support)，再决定是否启用 |
| 服务所在区域不支持语义排序 | 语义排序只在部分区域提供 | 在支持的区域创建服务，或改用不做语义排序的检索 |

## 限制

- 语义排序的效果依赖内容。信息密集、以散文组织的内容收益最大，表格与短字段较弱。语义答案与标题的质量需要用自有数据评测。
- 语义排序使用前 50 个初始结果；标题与内容字段的输入长度有限。查询改写的状态与区域支持见[语义排序概述](https://learn.microsoft.com/en-us/azure/search/semantic-search-overview)和[区域支持](https://learn.microsoft.com/en-us/azure/search/search-region-support)。
- 参与重排的结果数量、输入长度上限与区域可用性，以[语义排序概述](https://learn.microsoft.com/en-us/azure/search/semantic-search-overview)为准。免费额度与计费计划见[语义排序计费](https://learn.microsoft.com/en-us/azure/search/semantic-how-to-enable-disable)。

## 参考来源

- [语义排序概述](https://learn.microsoft.com/en-us/azure/search/semantic-search-overview)：重排流程、语义标题与答案、查询改写与计费概要。
- [配置语义排序](https://learn.microsoft.com/en-us/azure/search/semantic-how-to-configure)：语义配置的字段要求与 JSON 结构。
- [语义查询请求](https://learn.microsoft.com/en-us/azure/search/semantic-how-to-query-request)：查询条件、语法限制、排序要求与 captions/answers 请求方式。
- [启用或禁用语义排序计费](https://learn.microsoft.com/en-us/azure/search/semantic-how-to-enable-disable)：免费与标准计费计划。
