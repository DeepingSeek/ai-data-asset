---
title: RAG 评测指标
slug: rag-evaluation-metrics
category: RAG 与知识工程 > 检索质量优化
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators
read_scope: 正文已读
---

# RAG 评测指标

RAG 回答的质量取决于检索到的上下文，评测应先看检索侧：检索到的块有没有被回答用到，问题的各部分有没有被覆盖，相关文档是否排在前面。有据性（Groundedness）、相关性等生成侧评估器的定义与参数，见 [Foundry RAG 评估器](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators)。

## 解决的典型问题

- 检索到的块有没有被回答用到？见“上下文利用与完整性”。
- 完整性低、利用率低时，分块与 top-k 怎么调？见“组合诊断”。
- 排序是否靠前，怎么用人工标注计算？见“检索指标”。
- 相似度指标该选哪一类？见“相似度”。

## 上下文利用与完整性

| 指标 | 含义 | 常见计算方法 | 低分时的处理方向 |
| --- | --- | --- | --- |
| 利用率（utilization） | 回答用到了上下文中多少块的信息 | 用语言模型统计包含答案的块数 | 利用率低：检查检索结果的相关性 |
| 完整性（completeness） | 回答是否覆盖问题的全部部分 | 基于 AI 辅助的检索评分提示；或用模型把问题拆为意图，判断每个意图能否由检索文档回答，计算已覆盖意图的比例并平方以突出错误 | 评估嵌入模型是否与领域词汇匹配；评估分块策略；检查测试数据是否足以回答问题 |

评分宜采用目标区间，不宜只看单一目标值。利用率与完整性依赖语言模型判断，同一提示词可能得到不同结果。

## 组合诊断

| 完整性 | 利用率高 | 利用率低 |
| --- | --- | --- |
| 完整性高 | 无需处理 | 返回的数据能回答问题，但夹杂无关块。可减小 top-k，使结果更稳定 |
| 完整性低 | 模型用了提供的块，但块不足以完整回答。可增大分块的上下文、增加 top-k，或检查未返回的相关块 | 检索结果没有完整回答问题，提供的块也未被充分利用。应增大块，并调整提示词 |

上表的组合含义仅用于判断方向，不作为建议阈值。

## 检索指标

Foundry 的文档检索评估器（`document_retrieval`）用人工标注的相关性标签衡量检索结果的排序质量。输入分两部分：`retrieval_ground_truth` 记录每个文档的人工相关性标签，`retrieved_documents` 记录系统返回的文档与分数。

| 指标 | 官方定义 | 用人工标注计算 |
| --- | --- | --- |
| NDCG | 排序与理想顺序的接近程度，理想顺序是所有相关文档都排在最前 | 对每个问题，用标注的相关性等级计算系统返回顺序的 DCG，除以理想顺序的 DCG，再按问题汇总。输出为 `ndcg@K`，K 为截取的前 K 个结果 |
| Fidelity | 前 K 个检索块对该问题的覆盖程度：返回的相关文档数占数据集中已知相关文档总数的比例 | 对每个问题，统计前 K 个结果中标注为相关的文档数，除以该问题的已知相关文档总数 |

标注集中缺少判定的文档会计入 Holes 指标，应先补标，再比较不同参数的结果。调整分块、检索方式或 top-k 时，用同一套标注集逐组运行评估器，即可比较各组参数的排序质量。

## 相似度

只关心语义相似度时，可优先考虑余弦相似度（基于向量）。序列类、编辑距离类与翻译质量类指标未在这里展开，选型由数据科学团队根据测量目标决定。

## 记录与复做

- 记录每次实验的超参数（分块、嵌入模型、检索方式、top-k 等）和评测结果，便于分析参数的影响。
- 在组件级（嵌入、检索）和端到端两个层面都做记录。
- 评测次数多时，自动保存参数和结果，并绘制图表观察趋势。
- 评测不是一次性工作。文档集合和用户问题都会变化，应定期复做。

## 相关页面

- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)：生成侧评估器的组合方式。
- [分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison)：分块参数的选型。

## 限制

- 本页未给出各指标的推荐阈值，阈值由团队根据业务确定。
- 排序指标只列出 Foundry 文档检索评估器输出的 NDCG 与 Fidelity。
- 利用率与完整性依赖语言模型判断，结果具有非确定性，应看目标区间。
- 评测工具（Ragas、MLflow 等）的当前版本与接口细节见各工具官方文档。

## 参考来源

- [RAG 解决方案设计与评估：LLM 评估阶段](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase)：有据性、完整性、利用率、相关性与正确性的定义，以及相似度指标的分类。
- [Foundry RAG 评估器](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators)：文档检索评估器的 NDCG、Fidelity、Holes 等指标定义与输入格式，以及有据性、相关性评估器的定义。
