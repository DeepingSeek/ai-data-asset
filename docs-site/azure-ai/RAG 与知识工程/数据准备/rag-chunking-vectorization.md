---
title: 分块与向量化操作
slug: rag-chunking-vectorization
category: RAG 与知识工程 > 数据准备
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase
  - https://learn.microsoft.com/en-us/azure/search/search-howto-reindex
read_scope: 正文已读
---

# 分块与向量化操作

在 Azure AI Search 中设置分块参数后，抽查块数、重叠与模型输入长度，再决定是否重建索引。适用于已选择 Azure AI Search 的团队。分块方法的选择见[分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison)。

## 解决的典型问题

- 文档太长，超过嵌入模型的输入上限，怎么切？见“步骤”与“参数表”。
- 切完的块数和内容对不对，怎么检查？见“验证”。
- 块之间为什么没有重叠，或答案缺上下文？见“排错表”。
- 切分参数改坏了，怎么回到旧版本？见“回滚”。
- 修改字段或切分方式后，怎么重建索引？见“重建”。

## 适用场景

- 文档超过嵌入模型或对话模型的输入 token 上限，需要切分。
- 整页内容包含多个子主题，整体向量表示效果差，需要更细粒度的块。
- 需要在 Azure AI Search 中使用内置的文本切分技能（Text Split skill），或在外部切分后再写入索引。

## 前提

| 项目 | 说明 |
| --- | --- |
| 检索服务 | 已创建 Azure AI Search 服务，并确认所用 API 版本 |
| 集成向量化 | 若使用内置切分与向量化，需要配置索引器（indexer）与技能集（skillset） |
| 外部切分 | 若不能使用集成向量化，可用 LangChain 等库在外部切分后写入索引 |
| 模型输入限制 | 查阅所用嵌入模型的输入上限，具体数值见[分块与向量化官方说明](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents) |

## 步骤

1. 估算文档的 token 分布。用与模型一致的分词器统计每页或每块的 token 数，记录最小、平均和最大值。官方示例使用一份 PDF 文件演示。
2. 选择切分模式。`pages` 为默认值，块由多个句子组成；`sentences` 为单句块，块数会多得多。
3. 设定最大块长度与重叠长度。起点取值见[分块与向量化官方说明](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)，再按文档特点调整。
4. 试跑切分，统计块数，并抽查相邻块的重叠内容。
5. 按所用模型的 token 上限复核块大小。字符数与 token 数不一致，模型计量的 token 数可能与切分器的字符数不同。
6. 再决定是否向量化与写入索引。在索引中记录所用的切分参数与索引名，便于回滚和后续比较实验。

## 参数表

| 参数 | 含义 | 说明 |
| --- | --- | --- |
| `textSplitMode` | 切分模式：`pages` 或 `sentences` | 默认 `pages`；`sentences` 按句末标点切分 |
| `maximumPageLength` | 每块最大字符数 | 切分器不会拆开句子，实际长度随内容变化 |
| `pageOverlapLength` | 与前一块重叠的字符数 | 必须小于最大块长度的一半 |
| `maximumPagesToTake` | 从文档取多少块，0 表示全部 | 默认 0 |
| `defaultLanguageCode` | 句子切分所用语言 | 影响 `sentences` 模式下的句子边界 |

结构化数据通常需要较少重叠，叙述性文本可能需要更多。通用的起点与重叠比例见[官方说明](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)。

## token 计量

Text Split 的计量单位、分词器设置与接口要求会随 API 能力变化。使用前查看[官方分块说明](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)，并按模型的 tokenizer 验证每个块的输入长度。

## 示例块数的变化

同一份示例文件在不同参数下，块数差别很大：最大长度与重叠都会明显改变块数，`sentences` 模式的块数远多于 `pages` 模式。具体数字见[官方说明](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)。

这只是单一样本，不宜直接套用到其他语料。应使用自有文档的样本统计块数。

## 验证

| 检查项 | 通过标准 |
| --- | --- |
| 块数 | 与估算的数量级一致，无明显异常 |
| 重叠 | 相邻块的开头与前一块的结尾有可见的重复内容 |
| 长度 | 按所用模型的 tokenizer 计算，所有块都在上限之内 |
| 上下文 | 抽查若干块，确认关键概念没有被拆散 |

## 回滚

1. 改动前保存当前配置：索引定义、技能集与索引器定义，导出为 JSON，并记下切分参数。
2. 若新切分导致检索变差，先切回旧的技能集或索引器定义。若应用直接引用索引名，改为指向保留的旧索引；若使用索引别名，切回别名即可。
3. 旧索引在新索引通过验证前保留。删除索引不可逆，删除前确认没有应用仍在引用它。

## 重建

以下修改需要完整重建索引：修改字段名、数据类型，或 searchable、filterable、sortable、facetable 等属性；修改已有的分析器定义。已有字段的定义不能原地修改。

切分参数变化也会改变块边界，已有的块需要整体重新切分并写入。只有内容有增量变化时，才用 `mergeOrUpload` 按键更新。

1. 导出旧索引定义，并备份索引内容。若服务容量允许，在重建期间保留旧索引。
2. 用新名称创建索引，按修订后的字段与配置定义。
3. 更新或新建索引器与技能集，指向新索引，并按新切分参数运行。
4. 用“验证”表中的方法抽查块数、重叠与长度。
5. 切换应用引用（或索引别名）到新索引。确认检索结果后，再删除旧索引。

![图：索引重建流程，新建索引并切换引用，切换后检索变差时切回旧配置，确认后再删除旧索引](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/rag-chunking-vectorization-01.png)

官方的索引更新与重建流程见[更新或重建索引](https://learn.microsoft.com/en-us/azure/search/search-howto-reindex)。

## 排错表

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 设置了重叠，但块之间看不到重叠 | 重叠值过大，超过切分器的处理范围 | 减小重叠值，并确认小于最大块长度的一半 |
| 答案不完整，缺少上下文 | 块过小，相关信息分散在多块中 | 增大最大块长度或增加重叠；也可在块中补充文档标题 |
| 块数远多于预期 | 使用了 `sentences` 模式 | 改用 `pages` 模式 |
| 超出模型输入限制 | 字符数与 token 数不一致 | 用模型对应的 tokenizer 复核，并查看“token 计量”中的官方接口说明 |

## 相关页面

- [分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison)
- [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)

## 限制

- 输入上限、推荐起点与示例统计会随模型和官方文档更新而变化，具体数值见[分块与向量化官方说明](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)。
- 参数名与示例可能随 API 更新而变化，使用前查看官方页面。

## 参考来源

- [使用 Azure AI Search 分块文档](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)：分块参数、切分模式与示例设置。
- [RAG 分块阶段](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase)：分块在 RAG 数据管道中的位置与设计考虑。
- [更新或重建索引](https://learn.microsoft.com/en-us/azure/search/search-howto-reindex)：索引字段与分析器变更的重建规则，以及索引别名的切换方式。
