---
title: 企业 RAG PoC：从样本文档到可验证答案
slug: fde-rag-poc
category: FDE企业AI落地与交付 > 方案验证与价值评估
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: runbook
sources:
  - https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators
read_scope: 仅元数据
---

# 企业 RAG PoC：从样本文档到可验证答案

用客户的真实样本文档建立测试集，验证检索增强生成（RAG）系统能否把相关段落找出来，并给出带引用、且引用段落确实支持结论的答案。检索命中的标准是相关段落进入候选结果，答案成功的标准是有据且完整，两者分开判定、分开统计。

## 前提

| 项目 | 要求 | 责任角色 |
| --- | --- | --- |
| 样本文档 | 覆盖目标任务的代表性文档，包含新旧版本，以及正常文档和边界文档 | 应用负责人 |
| 权限信息 | 每份文档的访问权限（用户、组或安全标签）可以导出，并已获得使用授权 | 平台团队 |
| 业务专家 | 能判定标准答案和相关段落，参与测试集审核 | 业务负责人 |
| 数据使用授权 | 样本的脱敏规则、存放位置与保留期限已批准 | 安全负责人 |
| 方案决策 | 确定索引方式、引用格式与验收标准 | FDE 或解决方案架构师 |

## 编号步骤

1. **建测试集。** 每条测试样例包含下表字段。问题类型至少覆盖直接事实、跨段综合、无答案和越权四类。测试集由业务专家与项目团队分别审核一次，审核结果留档。

   | 字段 | 说明 |
   | --- | --- |
   | 问题 | 用户可能提出的自然语言问题，包括口语化表达 |
   | 标准答案 | 业务专家确认的完整答案 |
   | 来源文档与段落 | 支持标准答案的文档名称和段落位置 |
   | 调用身份 | 提问时使用的用户或组，用于权限测试 |
   | 问题类型 | 直接事实、跨段综合、无答案或越权 |

2. **保留权限。** 索引中保留每份文档的访问控制信息，检索结果按调用者的身份过滤。仅在前端隐藏结果不够，用共享账号检索全部内容同样不符合要求。过滤字段与配置方式取决于所用的检索服务，写入方案前需对照官方页面确认。站内做法见 [安全过滤](https://docs.lunalight.top/article/search-security-filter)。
3. **设计引用。** 每个答案附带来源文档名称和段落位置，引用格式在全部测试中保持一致。读者应当能在原文中定位到引用段落。每个结论对应一个引用，避免只列出一个来源却综合了多处内容。
4. **定义检索命中与答案成功。** 两者分别判定：

   | 判定对象 | 成功的定义 | 失败时的含义 |
   | --- | --- | --- |
   | 检索命中 | 标注的相关段落出现在候选结果中 | 检索环节有缺口，答案难以可靠 |
   | 答案成功 | 答案正确、完整，且关键结论的引用段落支持该结论 | 若检索命中而答案失败，可能是生成或提示问题 |

5. **运行验收。** 冻结测试集，使用固定配置运行一轮，记录检索结果、答案、引用和核验结果。与基线（人工检索或现有搜索）在同一测试集上对比。越权测试单独运行，结果单列。指标门槛按 [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance) 设定。

## 验证

| 检查项 | 通过标准 |
| --- | --- |
| 测试集 | 每条有标准答案和来源，并经业务专家审核 |
| 检索 | 检索命中率达到立项时定义的目标 |
| 引用 | 抽样核验中，回答有据率达到立项时定义的目标 |
| 权限 | 无权限身份提出的测试问题，结果中不包含受限文档 |
| 失败样本 | 所有失败样本已归类为检索、引用、生成或权限问题 |

## 排错

![图：越权测试单独运行，普通测试样例的检索命中与答案成功分别判定，失败原因各自归类](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-rag-poc-01.png)

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 检索不到 | 文档未进入索引；切分把答案拆散；问题与文档用词差异大；文件格式未能解析 | 先直接查看目标文档的入库结果，再逐层检查解析、切分和查询 |
| 引用错位 | 引用编号与段落对应错误；引用的是相邻段落；答案综合了多处内容却只列出一处 | 检查引用与段落标识的映射关系，要求每个结论对应一个引用，核验时逐条比对原文 |
| 越权结果 | 索引中缺少权限字段；过滤条件没有使用调用者身份；测试使用了共享账号 | 停止越权测试，检查权限字段和过滤逻辑，修复后重跑全部越权测试，并通知安全负责人 |
| 检索命中但答案错 | 提示词没有要求依据材料作答；上下文过长；模型补充了材料之外的内容 | 收紧回答要求，允许回答“材料中未找到”，对比修改前后的结果 |

## 回滚或清理

测试结束后，按下表清理样本、索引和权限。

| 对象 | 清理动作 | 责任角色 | 确认方式 |
| --- | --- | --- | --- |
| 样本副本 | 删除本地副本和临时导出文件；保留测试集清单与版本标识，用于复现 | FDE | 清单中的副本已全部清除 |
| PoC 索引与索引器 | 删除，或按数据保留规则处理 | FDE | 索引列表中无 PoC 专用索引 |
| 测试账号与组 | 撤销测试身份和临时角色分配 | 平台团队 | 用无权限账号访问原测试内容，结果被拒绝 |
| PoC 报告 | 记录清理时间与责任人，附失败样本分类 | 业务负责人 | 报告中有清理记录 |

## 限制

- 检索参数（分块、混合检索、重排）与架构细节见 [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture) 与 RAG 栏目的其他页面。
- 权限过滤、索引与服务配置以 [Azure AI Search 安全过滤官方页面](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search) 为准。
- 验收方法是本栏目采用的工作方法，并非行业标准。

## 相关页面

- [企业 AI PoC 的范围控制与时间盒](https://docs.lunalight.top/article/fde-poc-scope-timebox)：PoC 的范围、样本与时间盒做法。
- [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)：检索命中率与回答有据率的验收方法。
- [安全过滤](https://docs.lunalight.top/article/search-security-filter)：权限过滤的实现步骤。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：RAG 的架构参考。
- [RAG 质量评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)：检索与生成质量指标。
- [RAG 质量下降排查：数据、索引、检索还是生成](https://docs.lunalight.top/article/fde-rag-quality-troubleshooting)：上线后质量下降时的排查顺序。
- [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)：测试集的构建方法。

## 参考来源

- [安全过滤官方页面](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search)：Azure AI Search 安全过滤的官方说明。
- [RAG 阶段的 LLM 评测](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase)：RAG 评测的架构指南。
- [RAG 评测器](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators)：官方 RAG 评测器的说明。
