---
title: RAG 质量下降排查：数据、索引、检索还是生成
slug: fde-rag-quality-troubleshooting
category: FDE企业AI落地与交付 > 运营优化与持续改进
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
  - https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search
read_scope: 仅元数据
---

# RAG 质量下降排查：数据、索引、检索还是生成

检索增强生成（RAG）系统的答案质量下降时，按数据、索引、检索、生成的顺序逐层排查。第一步用测试集判断每个失败样本属于“检索未命中”还是“检索命中但答案错”，两类失败的修复方向不同，不能用同一套手段处理。

## 前提

| 项目 | 要求 | 责任角色 |
| --- | --- | --- |
| 基线测试集 | 沿用 PoC 阶段的测试集，包含问题、标准答案、来源段落、调用身份与问题类型，并记录版本 | 应用负责人 |
| 基线运行记录 | 上一次通过验收的运行结果，包括检索候选段落、答案、引用与判定 | 评测负责人 |
| 变更记录 | 近期对文档、切分参数、索引、嵌入模型、提示词或模型部署的改动，含时间与内容 | 应用负责人、平台团队 |
| 请求留痕 | 每次问答保存检索返回的段落编号与分数，以及送入模型的完整上下文 | 平台团队 |

## 判断失败类型

先对每个失败样本做一次判定，再决定进入哪一层排查。

| 判定 | 含义 | 排查方向 |
| --- | --- | --- |
| 检索未命中 | 标注的来源段落不在候选结果中 | 数据、索引、检索参数与权限过滤 |
| 检索命中但答案错 | 来源段落在候选结果中，答案错误、无据或不完整 | 上下文组装、提示词与引用映射 |

## 排查步骤

1. **复现下降范围。** 用同一测试集、同一版本与参数重跑，确认下降可以复现，并找出受影响的问题类型和文档集合。只凭个别用户反馈无法定位范围。

2. **检查数据（适用于检索未命中的样本）。** 找到失败样本的标准答案所在的源文档，逐项确认：
   - 文档是否已进入数据源，最近一次更新是否生效，是否被误删或移动。
   - 文档是否解析完整。扫描件、表格、页眉页脚与图片中的文字，解析时常会丢失。
   - 新旧版本是否同时存在。旧版本被召回时，答案会引用过期的规定。
   - 切分是否把答案拆到相邻的块中。

3. **检查索引（适用于检索未命中的样本）。** 直接在索引中查找目标段落，确认：
   - 段落存在，且内容字段与向量字段都已写入。
   - 查询使用的嵌入模型与建立索引时一致。两者不一致时，向量检索的结果失去可比性。
   - 最近一次变更后，索引已完成重建或刷新。字段定义的修改通常需要重建索引，原因见 [索引字段设计](https://docs.lunalight.top/article/search-index-fields)。

4. **判断检索是否命中。** 查看候选结果，确认来源段落是否进入前 K 个结果。未命中时，按以下顺序找原因：
   - 查询用词与段落差异大，关键词与语义都没有匹配到段落。
   - 权限过滤排除了段落。用失败样本的调用身份重新检索，比较结果。
   - 段落排序靠后，超出了 top-k 的截取范围。

   检索方式（全文、向量、混合检索与语义排序）的选型见 [检索类型](https://docs.lunalight.top/article/search-retrieval-types)。用同一标注集逐组运行评估，比较 NDCG 与 Fidelity。标注集中未判定的文档会计入 Holes 指标，应先补标，再比较不同参数的结果。

5. **检查生成（仅限检索命中但答案错的样本）。** 对照上下文与答案：
   - 答案包含材料之外的内容。提示词没有要求依据材料作答，或没有允许回答“材料中未找到”。
   - 来源段落在上下文中，但位置靠后或被截断。上下文过长时，关键段落容易被忽略。
   - 答案综合了多处内容，引用却只列了一处。引用映射或回答要求有问题。

   用完整性与利用率判断方向。完整性高而利用率低，说明结果中夹杂无关块，可以减小 top-k。完整性低而利用率高，说明块不足，可以增大块或增加 top-k。

6. **归类。** 每个失败样本只归入一类：数据、索引、检索、权限或生成。

## 验证

| 检查项 | 通过标准 |
| --- | --- |
| 复现 | 同一测试集重跑后，下降范围与前一次报告一致 |
| 归类 | 每个失败样本都有唯一的失败类别，并记录判定依据 |
| 修复效果 | 检索命中与答案成功分开统计，两项都达到立项时定义的目标 |
| 回归 | 修复后，全部问题类型在同一测试集中重跑，没有类型因修复而下降 |

## 排错

| 症状 | 可能原因 | 先检查什么 |
| --- | --- | --- |
| 某类文档的问题全部答错 | 文档未入库、解析丢失内容，或切分拆散答案 | 目标文档的入库结果与段落切分 |
| 新文档上线后仍检索不到 | 索引未刷新，或索引中缺少该文档的段落 | 索引中是否存在该段落，以及最近一次运行时间 |
| 全部问题的检索结果同时变差 | 嵌入模型、索引配置或切分参数发生变化 | 变更记录，对照变更前后的同一测试集结果 |
| 只有部分身份检索不到 | 权限过滤排除了段落 | 该身份的过滤条件与段落的权限字段 |
| 检索命中但引用对不上原文 | 引用编号映射错误，或答案综合了多处内容却只列一处 | 引用编号与段落标识的映射，逐条比对原文 |
| 检索命中但答案包含材料之外的内容 | 提示词未限定依据材料，或允许回答的边界不清 | 提示词中的作答要求，以及送入模型的完整上下文 |
| 检索指标正常，答案成功率下降 | 上下文过长，关键段落被截断或稀释 | 上下文长度、段落顺序与截断记录 |

## 回滚或清理

- **参数回滚。** 切分、top-k 或提示词改动后质量下降时，恢复到上一组通过验收的参数，用同一测试集重跑。
- **索引切换。** 索引重建后出现问题时，保留旧索引，直到新索引通过测试，再切换查询使用的索引名或配置。
- **失败样本入库。** 把新出现的失败样本脱敏后加入测试集，版本号递增，并记录加入原因。
- **临时产物。** 删除排查时导出的文档副本与上下文导出文件，保留失败样本的分类记录与运行编号。

## 限制

- 排查顺序与失败分类是本栏目采用的工作方法，不是行业标准。
- 检索参数（分块大小、top-k，以及混合检索与语义排序的取值）由团队在测试集上确定，本页不给数值。
- 利用率与完整性依赖语言模型判断，同一提示词可能得到不同结果，应看目标区间而不是单次分数。
- 权限过滤、索引与检索服务的配置以 [Azure AI Search 安全过滤官方页面](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search) 为准。

## 相关页面

- [企业 RAG PoC：从样本文档到可验证答案](https://docs.lunalight.top/article/fde-rag-poc)：测试集的字段，以及检索命中与答案成功的分开判定。
- [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)：检索命中率与回答有据率的目标设定。
- [Prompt、模型、知识库变化后的回归评测](https://docs.lunalight.top/article/fde-change-regression)：变更后用固定测试集重跑的做法。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：数据、索引、检索与生成各层的组件边界。
- [分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison)：切分把答案拆散时的参数选型。
- [安全过滤](https://docs.lunalight.top/article/search-security-filter)：按调用身份过滤检索结果的实现步骤。
- [RAG 质量评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)：利用率、完整性、NDCG 与 Fidelity 的定义和组合诊断。
- [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)：失败样本脱敏后纳入测试集的方法。
- [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response)：线上质量下降时的止血与回滚流程。

## 参考来源

- [RAG 解决方案设计与评估：LLM 评估阶段](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase)：有据性、完整性、利用率等评估维度的定义，用于区分检索与生成的问题。
- [Foundry RAG 评估器](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators)：文档检索评估器的 NDCG 与 Fidelity 指标，以及有据性、相关性评估器。
- [评估生成式 AI 应用](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：在同一测试集上重复运行评估的流程。
- [安全过滤官方页面](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search)：按调用者身份过滤检索结果的官方说明。
