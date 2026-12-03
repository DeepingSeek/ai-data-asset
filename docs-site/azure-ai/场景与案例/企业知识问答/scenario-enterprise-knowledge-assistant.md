---
title: 企业知识助手
slug: scenario-enterprise-knowledge-assistant
category: 场景与案例 > 企业知识问答
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: architecture-playbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/
  - https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization
  - https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search
  - https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview
  - https://github.com/Azure-Samples/get-started-with-ai-chat
  - https://github.com/Azure-Samples/azure-search-openai-demo
read_scope: 仅元数据
---

# 企业知识助手

员工用自然语言查询企业内部文档，得到基于这些文档、可追溯出处的回答。回答只能使用当前用户有权访问的内容，每条结论都要能回到原文。组件的详细设计见 [RAG 参考架构](../../RAG%20与知识工程/RAG%20架构/rag-reference-architecture.md)，网络、身份与运维边界见 [企业 AI 参考架构](../../架构与选型/企业参考架构/arch-enterprise-ai-reference.md)。

## 解决的典型问题

- 企业知识分散在文档库、共享盘、Wiki 与工单中，员工怎样快速找到答案？见“数据流”。
- 通用大模型不了解内部制度，直接问答可能过时或凭空生成，怎么办？见“数据流”中的检索与拼装回答。
- 回答怎样只基于用户有权访问的内容，并能追溯到出处？见“关键决策与方案取舍”与“失败模式与验收”。

检索增强生成（RAG）先检索相关片段，再让模型基于片段作答，把回答限定在企业材料之内。

## 典型条件

适用于员工要从制度、手册、工单等非结构化文档中查找答案，并核对出处的场景。若不同员工可访问的文档不同，检索系统还必须按用户权限过滤结果。

不适用于：

- 问题要对结构化数据做聚合，例如按区域统计销售额同比。这类问题见“与相邻方案的区别”。
- 问题只依赖通用常识，不需要企业资料。可直接调用模型，但回答不作为企业依据。

## 数据流

1. **接入**：从文档库、共享盘、Wiki 等来源导入文档，保留来源地址、更新时间和可信的权限元数据。若数据源支持，可用 Azure AI Search 原生文档权限；其他权限模型由应用实现过滤。
2. **切分**：按标题与段落把文档切成语义相对完整的块，每块记录所属文档。
3. **向量化与写入索引**：为每块生成向量，连同元数据与安全字段写入 Azure AI Search 索引（该服务现称 Foundry IQ，后文统一用 Azure AI Search）。
4. **权限过滤**：按数据源选择权限机制。支持的数据源可在查询时用用户身份和索引中的 ACL/RBAC 元数据执行原生过滤；自定义权限模型由服务端根据已认证身份生成可信的访问标识，并把安全过滤条件加入每次检索。
5. **检索**：用关键词、向量或混合方式查询索引，只返回通过过滤的前 N 个块。
6. **拼装回答**：把通过过滤的块与问题放入提示词，由模型生成回答。没有块通过时，走无依据分支（见下文）。
7. **引用**：回答中的每条结论附出处（文档名与段落位置），用户可以打开原文核对。
8. **记录反馈**：记录员工的评价、点击的出处与无依据的问题，用于调整切分与检索，并补充到评测集。

![图：企业知识助手的导入与查询流程，查询时先做权限过滤，无通过过滤的块时拒答或转工单，反馈回流到切分与评测集（自绘）](../../../../assets/diagrams/export/scenario-enterprise-knowledge-assistant-01.png)

## 核心组件

| 组件 | 职责 | 详情页 |
| --- | --- | --- |
| Azure AI Search | 存放块、元数据、向量与权限字段，并执行检索 | [索引字段设计](../../RAG%20与知识工程/Azure%20AI%20Search/索引与数据摄取/search-index-fields.md) |
| 切分与向量化 | 把文档切块并生成向量，可由索引器完成，也可由外部管道完成 | [分块与向量化操作](../../RAG%20与知识工程/数据准备/rag-chunking-vectorization.md) |
| 嵌入模型 | 把块与问题转换为向量 | [用嵌入模型生成向量](../../Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-embeddings.md) |
| 文档权限 | 按数据源使用原生 ACL/RBAC 过滤，或采用应用管理的安全过滤 | [文档级访问控制](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)；[安全过滤](../../RAG%20与知识工程/Azure%20AI%20Search/权限与网络/search-security-filter.md) |
| Foundry 模型部署 | 基于通过过滤的片段生成回答 | [部署类型与区域范围](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-deployment-types.md) |
| Foundry Agent Service | 编排检索工具调用，执行内容安全，管理会话 | [Agent 类型对比](../../Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-agent-types.md) |
| 会话存储（Azure Cosmos DB） | 保存对话记录，支持续接 | [企业 AI 参考架构](../../架构与选型/企业参考架构/arch-enterprise-ai-reference.md) |
| 网络与身份 | 私有连接，服务间使用托管标识 | [网络隔离](../../Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-network-isolation.md) |
| 内容安全 | 筛查提示词与回答中的有害内容 | [内容安全概览](../../评测与运行治理/安全与护栏/内容安全/content-safety-overview.md) |
| 监控 | 记录调用追踪、token 用量与告警 | [可观测性概览](../../评测与运行治理/追踪与监控/foundry-observability-overview.md) |

## 关键决策与权衡

### 选择文档权限机制

| 做法 | 代价 | 适用条件 |
| --- | --- | --- |
| 原生 ACL/RBAC 过滤：索引同步受支持数据源的权限元数据，查询时传递用户身份 | 数据源、权限格式、API 与同步方式受支持范围限制；需监控权限元数据的新鲜度 | 数据来自 Azure AI Search 当前支持原生权限过滤的数据源，且组织使用 Microsoft Entra 权限 |
| 应用管理的安全过滤：索引写入可信的用户或组标识，每次查询由应用附加过滤器 | 应用负责身份认证、权限映射、索引同步与每次查询过滤；过滤器错误会导致越权 | 自定义身份系统，或原生 ACL/RBAC 集成不适用 |

不要让应用先取回无权文档再过滤；这会把受限内容带入应用处理链，漏删时还会进入提示词。前端隐藏引用也不能替代查询时权限过滤。实现范围见[文档级访问控制](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)与[安全过滤](../../RAG%20与知识工程/Azure%20AI%20Search/权限与网络/search-security-filter.md)。

### 是否使用集成向量化

| 做法 | 代价 | 适用条件 |
| --- | --- | --- |
| 集成向量化：索引器通过技能集完成切分与向量化，查询时由向量器把问题转为向量 | 依赖索引器、技能集与嵌入模型的配额；配额耗尽时的影响与补跑方式见 [RAG 参考架构](../../RAG%20与知识工程/RAG%20架构/rag-reference-architecture.md) | 团队希望减少自建的切分与向量化代码，切分规则不需要定制 |
| 外部管道：应用自行切分、调用嵌入模型，再写入索引 | 需要维护切分、重试与增量更新代码 | 切分规则按文档类型调整，或需要在切分时写入自定义元数据 |

### 答案是否强制引用

| 做法 | 代价 | 适用条件 |
| --- | --- | --- |
| 每条结论附出处，出处可以打开原文 | 提示词与界面都要处理出处；需要抽样核对出处与原文是否一致 | 员工会据此做制度、财务或合规判断 |
| 只在回答末尾列出参考文档 | 无法定位到段落，核对成本高 | 仅用于查找资料的内部问答，不作为决策依据 |

### 无依据时拒答还是转人工

| 做法 | 代价 | 适用条件 |
| --- | --- | --- |
| 直接回答“未找到依据”，并说明可检索的文档范围 | 员工可能放弃使用；未覆盖的问题没有人跟进 | 问题多为一次性查询，文档库覆盖面稳定 |
| 拒答后创建工单，转给知识负责人补充文档 | 占用人工，转人工比例越高成本越高 | 制度、财务、合规类问题，错误回答的代价高 |

两种做法可以按问题类型组合使用。

## 相邻方案

| 方案 | 回答依据 | 典型问题 | 与本场景的关系 |
| --- | --- | --- | --- |
| 企业知识助手（本场景） | 非结构化文档中检索出的片段 | 出差住宿标准在哪一条制度里？ | 本场景 |
| [数据分析助手](../数据分析与自然语言查询/scenario-data-analysis-assistant.md) | 语义模型中的结构化数据 | 本季度各区域销售额同比变化？ | 数据源不同 |
| [智能文档处理](../智能文档处理/scenario-document-processing.md) | 单据内容，输出结构化字段 | 从这批发票中抽取金额与税号 | 输出是结构化数据，不是开放问答 |
| 直接调用大模型（无检索） | 模型训练时获得的知识 | 通用常识类问题 | 没有企业依据，不宜作为企业知识来源 |

## 成本驱动因素

- 文档总量与更新频率：决定切分与向量化的次数，以及索引刷新的频率。
- 每次问答的检索次数、返回块数与回答长度：决定查询量与模型的输入输出量。
- 索引规模与查询并发：决定检索服务的容量配置。
- 会话数与保留时间：决定会话存储量。未清理的会话与智能体会持续计费。
- 出口流量与外部工具调用：外部调用经 Azure Firewall 时，防火墙层级与跨区域带宽计入成本。
- 转人工比例：无依据问题越多，人工处理的工作量越大。
- 高峰并发：决定模型部署的配额规划，见[不同预算下的部署方案](../../架构与选型/成本与容量/azure-ai-budget-deployment-strategy.md)。

成本模型的建立步骤见[成本估算方法](../../架构与选型/成本与容量/cost-estimation-method.md)。

## 参考实现

- 开源样例：[开源项目索引](../../MVP%20实验室与资源/示例仓库/samples-open-source-index.md) 中的 RAG 聊天应用样例，可用来对照本场景的组件。
- 门户验证：[用导入数据向导创建向量检索索引](../../RAG%20与知识工程/Azure%20AI%20Search/索引与数据摄取/search-import-wizard-index.md)，可以先在门户中验证切分、索引与检索。
- 智能体接入：[创建 prompt agent](../../Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-prompt-agent-tutorial.md) 后，工具的添加步骤见[为 agent 添加工具](../../Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-add-agent-tools.md)。

![来源：azure-search-openai-demo（README）](https://github.com/Azure-Samples/azure-search-openai-demo/raw/main/docs/images/appcomponents.png)

## 失败模式与验收

| 风险 | 表现 | 检查方法 |
| --- | --- | --- |
| 检索不到相关段落 | 回答称无依据，或引用与问题无关的段落 | 用标注问题集评测检索命中，指标见 [RAG 评测指标](../../RAG%20与知识工程/检索质量优化/rag-evaluation-metrics.md) |
| 越权返回内容 | 无权用户看到受限文档的片段 | 用不同身份的测试账号做越权测试；过滤规则需同时作用于检索与提示词 |
| 无依据时仍然作答 | 检索无结果，回答却给出具体结论 | 用没有答案的问题测试，应走拒答或转人工分支 |
| 引用错误 | 回答中的出处与原文不符 | 抽样核对出处与原文段落是否一致 |
| 文档更新未进入索引 | 回答依据的是旧版制度 | 抽样对比源文档的更新时间与索引中的内容 |
| 会话串号 | 不同用户看到彼此的对话记录 | 用两个账号交叉测试会话列表与续接；会话归属的校验要求见[企业 AI 参考架构](../../架构与选型/企业参考架构/arch-enterprise-ai-reference.md) |
| 单区域中断 | 所在区域故障时服务不可用 | 区域边界与容灾要求见[企业 AI 参考架构](../../架构与选型/企业参考架构/arch-enterprise-ai-reference.md) |

验收标准：

- 一组标注问题（覆盖主要文档库）的检索命中达到业务方约定的阈值，未命中的问题已归类。
- 抽样回答的每条出处都可以打开，内容与回答一致。
- 受限文档在越权测试中全部不可见。
- 会话记录只对所属用户可见。
- 无依据的问题走拒答或转人工分支。

## 限制

- 样例仓库提醒不要把样例代码直接作为生产环境的一部分。样例中的引用功能不代表生产方案。
- 检索阈值与拒答策略由团队按业务要求确定。
- 组件的区域、模型与工具支持，以及配额限制，以各服务官方页面为准。

## 参考来源

- [基线版本 Foundry 聊天参考架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：组件、请求路径、会话归属与内容安全要求，以及成本项。
- [AI 与机器学习架构方案](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/)：架构中心的 AI 入口。
- [集成向量化概览](https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization)：索引器驱动的切分与向量化，以及嵌入配额的影响。
- [文档级访问控制](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)：原生 ACL/RBAC 权限过滤与应用管理的安全过滤模式。
- [安全过滤（Security trimming）](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search)：自定义权限模型下安全字段的设计与过滤查询。
- [get-started-with-ai-chat](https://github.com/Azure-Samples/get-started-with-ai-chat)：入门级聊天应用样例。
- [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo)：RAG 聊天应用样例，覆盖索引、检索与回答生成，并提醒不要把样例代码直接作为生产环境的一部分。
