---
title: Text2SQL 与图表理解：AI Search 检索增强的实现案例
slug: case-text2sql-image-processing-ai-search
category: 场景与案例 > 数据分析与自然语言查询
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: casebook
volatility: high
sources:
  - https://github.com/microsoft/dstoolkit-text2sql-and-imageprocessing
  - https://github.com/microsoft/autogen
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview
  - https://learn.microsoft.com/en-us/azure/search/cognitive-search-custom-skill-web-api
  - https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure
read_scope: 正文已读（仓库 README、text_2_sql 与 image_processing 的 GETTING_STARTED、text_2_sql/autogen README、deploy_ai_search_indexes README；未部署，未逐文件审计代码）
---

# Text2SQL 与图表理解：AI Search 检索增强的实现案例

dstoolkit-text2sql-and-imageprocessing 是微软的开源示例仓库（MIT 许可证）。它为 RAG 应用补上两类数据：一是 SQL 数据库，通过多智能体生成 SQL 并执行，再把结果交给模型作答；二是含图表的文档，通过 Document Intelligence 版面分析加多模态模型，把图表内容写入检索索引。本案例说明两条链路的做法、部署步骤与需要改造的部分，帮助团队判断是否以它为起点。

本案例的类型为开源实现案例。仓库没有客户数据，文中的业务场景为示例，已标注。

## 解决的典型问题

- 数字类问题（如“销量最高的产品是什么”）靠文档向量检索答不准，能否让模型直接查询数据库？见“方案”中的 Text2SQL 流程。
- 图表中的趋势不在正文里，纯文本索引检索不到，能否在入库时把图表转成可检索的描述？见“方案”中的图表链路。
- 每个问题都让模型从头生成 SQL，耗时与成本都高，能否缓存已验证的问题与 schema 映射？见“方案”中的查询缓存。

## 场景

以下为示例场景，仓库本身未提供业务背景。仓库的示例数据库是 [AdventureWorksLT](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure)，一个微软提供的销售示例库。

| 类型 | 示例 | 适合的处理方式 |
| --- | --- | --- |
| 聚合类问题（示例） | 销售分析人员问“本月销量最高的产品是什么” | 生成 SQL 直接计算，结果可追溯到查询语句 |
| 图表类内容（示例） | 市场团队的 PowerPoint 与 PDF 中，关键结论只在图表里 | 入库时生成图表描述，检索时取回相关图表 |

仓库的 README 解释了为什么不把数据库内容直接建成索引：汇总与计算在源库中完成，数值更准确，数据更新后即时可查，无需定期生成报表文档再切块。

## 条件

- **数据源**：SQL 数据库。仓库的示例使用 SQL Server（T-SQL）；连接器还包括 PostgreSQL、Snowflake、Databricks SQL 与 SQLite，需安装对应的可选依赖。
- **数据字典**：为需要开放给模型的表与视图生成元数据，包括实体说明、字段说明、示例值与实体之间的关系图。仓库提供生成工具，输出文件需上传到存储账户，由索引器建立索引。
- **Azure 资源**：Azure OpenAI（对话模型选用 gpt-4o-mini，另需一个嵌入模型）、Azure AI Search、存储账户。图表链路还需要 Document Intelligence 与 Python Function App。
- **身份与权限**：README 建议以终端用户身份执行查询，使数据库的行级与列级安全仍然生效。Function App 需要被授予 Document Intelligence、Azure OpenAI 与存储账户的数据角色。
- **文档形态**：图表链路对 PDF 的效果好于 PPTX，仓库称两者的图表识别完整度存在差异。
- **工程能力**：团队需要会使用 Python 与 uv，并能自行创建上述资源。仓库没有基础设施模板，资源、网络与访问控制需要自行设计。

## 方案

### 组件

| 组件 | 职责 |
| --- | --- |
| `text_2_sql/autogen` | 多智能体 Text2SQL 实现，基于 [AutoGen](https://github.com/microsoft/autogen) |
| `text_2_sql/text_2_sql_core` | 智能体共用的组件：数据库连接器、提示词与结构化输出 |
| `text_2_sql/data_dictionary` | 从数据库生成实体、字段与关系的元数据 |
| `deploy_ai_search_indexes` | 用 Python 部署索引、索引器与技能集的工具，可用于 CI/CD |
| `image_processing` | Function App，提供版面分析、图表分析、图文合并、语义分块与 Markdown 清理五个技能端点 |
| Azure AI Search | 保存四类索引：Schema 存储、列值存储、查询缓存，以及图文检索索引 |

### Text2SQL 流程

每个问题依次经过以下步骤。仓库的 AutoGen 实现以问题改写开始，并把问题拆成子问题后并行处理。

1. **问题改写**：把相对日期（如“上个月”）改为绝对日期，把复杂问题拆成可以用 SQL 回答的子问题。
2. **查询缓存**（可选）：每个子问题先在查询缓存索引中查找相似的已验证问题。命中时直接复用已映射的 schema 与 SQL。
3. **Schema 选择**：缓存未命中时，从 Schema 存储索引中找出相关的表与视图，并借助实体关系图完成连接。这一步避免把全部 schema 放进提示词。
4. **消歧**：遇到多个候选列或多个筛选值时，生成选项请用户选择。
5. **生成与校验**：生成 SQL 并执行。结果不足以回答问题时，再取回更多 schema，或回到生成步骤修正。
6. **答案与来源**：输出自然语言答案，并把 SQL 语句与结果表作为来源返回。

![图：向量检索加查询缓存的 Text2SQL 逻辑流程（来源：仓库 text_2_sql README）](https://raw.githubusercontent.com/microsoft/dstoolkit-text2sql-and-imageprocessing/main/text_2_sql/images/Agentic%20Text2SQL%20Query%20Cache.png)

设计上的两个取舍：

- **数据库结果不写入缓存**。缓存只保存问题、schema 与 SQL，查询每次都在源库执行，因此结果是最新的，行级与列级安全也仍然生效。
- **缓存在用户之间共享**。缓存中没有数据，新用户可以复用其他用户已验证过的问题映射。仓库同时指出，当前示例代码会把所有提问都写入缓存，生产环境宜改用预填充或正反馈等更严格的写入策略。

### 图表链路

图表链路把文档转为可检索的文本，流程如下：

1. **版面分析**：Document Intelligence 把文档转为 Markdown，保留表格、标题与图表位置。
2. **图表描述**：提取图表，交给多模态模型（gpt-4o-mini）生成描述与摘要，用于检索。描述的目的是让图表可被检索，而不是逐项复述图表的每个细节。
3. **分块**：可选逐页分块（由 Document Intelligence 完成），或语义分块。语义分块先把句子分组，同时保证图表与表格所在的句子不被拆开，再按句子相似度合并或切分。
4. **清理**：删除不需要的图表标记，输出用于向量化的文本，并提取标题与图表属性作为关键词。
5. **运行时**：检索命中分块后，取出该分块关联的原图，交给视觉模型补充理解。

![图：语义分块的索引富化流程（来源：仓库 image_processing README）](https://raw.githubusercontent.com/microsoft/dstoolkit-text2sql-and-imageprocessing/main/image_processing/images/Semantic%20Chunking.png)

### 部署步骤

部署分为四步，细节以仓库 README 与 GETTING_STARTED 为准。

1. **数据库侧**：在 `text_2_sql_core` 中生成数据字典，把输出文件上传到存储账户的对应容器，等待索引器完成索引。
2. **索引侧**：在 `deploy_ai_search_indexes` 中用 uv 安装依赖，运行 `deploy.py`，按索引类型分别部署。类型包括 `text_2_sql_schema_store`、`text_2_sql_column_value_store`、`text_2_sql_query_cache` 与 `image_processing`。部署参数含重建索引与后缀，后缀可用于先部署测试版本。
3. **Function App**：把 `image_processing` 打包发布到 Function App，配置环境变量，并为托管标识分配所需的数据角色。存储账户中需要有 `{名称}-figures` 容器，用于保存提取的图表。
4. **应用侧**：运行 Text2SQL 的 AutoGen 示例，或把图文技能接入现有的 AI Search 技能集。

## 结果

仓库交付的是可部署的实现与工具，没有公开的客户运行数据。

| 交付物 | 内容 |
| --- | --- |
| Text2SQL 多智能体实现 | 问题改写、查询缓存、Schema 选择、消歧、SQL 生成与校验、答案与来源 |
| 查询缓存 | 基于向量检索的问题缓存，结果不入缓存，支持可选的缓存索引器 |
| 数据字典工具 | 生成实体、字段与关系元数据，支持多种数据库引擎 |
| 索引部署工具 | 以命令行部署四类索引，可替代手写 JSON 与门户操作 |
| 图文 Function App | 五个技能端点：版面分析、图表分析、图文合并、语义分块与 Markdown 清理 |
| 示例 | AdventureWorksLT 的数据字典样例，以及一条问答的输出样例（包含答案、SQL 与结果表） |

仓库称其组件已用于生产环境的 RAG 项目，但没有公开项目数量、准确率或响应时间。业务效果需要在目标环境中测量。建议上线前用真实问题集验证以下项目，并先记录基线：

- 标注问题集上的答案准确率，按聚合、筛选与多表连接分别统计。
- 查询缓存的命中率，以及命中答案的正确率。
- SQL 执行失败与需要重试的比例。
- 图表相关问题的答案是否引用了正确的图表分块。

评测方法见[运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)，指标定义见[评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)。

## 限制

- 仓库是加速器，README 明确说明：使用前需要审阅并按自身环境调整，不应直接用于生产。
- SQL 只生成 SELECT 的约束仅靠提示词实现，仓库提醒仍可能生成危险语句。上线前应在执行前校验 SQL，并限制数据库账户的权限。
- 查询缓存默认写入所有提问，错误 SQL 也会进入缓存。仓库建议生产环境改用预填充、正反馈或聊天记录分析等策略。
- 向量匹配默认使用 AI Search。仓库称可改为本地运行向量匹配；示例选用 AI Search 是为了加快实现。
- 图表链路对每份文档都要做版面分析与多模态模型调用，成本随文档数量增长。仓库建议只对部分文档启用。
- 仓库 README 中的部分路径与当前仓库不一致：README 提到的 `./function_app` 实际位于 `image_processing/src/image_processing`，README 提到的 `rag_with_ai_search.ipynb` 在仓库中不存在。
- Text2SQL 与图表链路各自独立部署，索引、Function App 与数据源需分别维护。
- 本案例基于仓库 README 与组件文档整理，未部署，也未逐文件审计代码。许可证为 MIT，以仓库中的 LICENSE 为准。
- Azure AI Search、Document Intelligence、Azure OpenAI 的功能、区域与可用状态，以官方页面为准。

## 相关页面

- [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)：问数场景的入口选择、口径与验收。
- [文档处理](https://docs.lunalight.top/article/scenario-document-processing)：图表链路所属的智能文档处理场景。
- [SimpleChat 企业知识问答实现案例](https://docs.lunalight.top/article/case-simplechat-knowledge-assistant)：另一个开源实现，以文档工作区为主。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：本案例检索部分所用的检索增强生成模式。
- [四类场景的选型对比](https://docs.lunalight.top/article/scenario-comparison)：判断问题属于哪类场景。
- [FDE 交付案例收录规范](https://docs.lunalight.top/article/fde-casebook-admission)：案例的字段与收录要求。

## 参考来源

- [dstoolkit-text2sql-and-imageprocessing 仓库](https://github.com/microsoft/dstoolkit-text2sql-and-imageprocessing)：仓库首页、Text2SQL 与图文组件的 README 与 GETTING_STARTED、索引部署说明、部署与生产注意事项。
- [AutoGen](https://github.com/microsoft/autogen)：仓库中多智能体 Text2SQL 实现所用的框架。
- [Azure AI Document Intelligence 概述](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview)：版面分析服务，图表链路的文档转换依赖它。
- [AI Search 自定义技能（Web API）](https://learn.microsoft.com/en-us/azure/search/cognitive-search-custom-skill-web-api)：图文链路的 Function App 接入 AI Search 技能集的方式。
- [AdventureWorks 示例数据库](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure)：仓库示例使用的销售数据库。
