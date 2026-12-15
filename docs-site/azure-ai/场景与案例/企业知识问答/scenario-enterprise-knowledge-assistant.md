---
title: 企业知识助手
slug: scenario-enterprise-knowledge-assistant
category: 场景与案例 > 企业知识问答
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview
  - https://github.com/Azure-Samples/azure-search-openai-demo
  - https://github.com/Azure-Samples/chat-with-your-data-solution-accelerator
  - https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/
  - https://azure.microsoft.com/zh-cn/pricing/details/search/
  - https://azure.microsoft.com/zh-cn/pricing/details/storage/blobs/
  - https://azure.microsoft.com/zh-cn/pricing/details/app-service/windows/
  - https://azure.microsoft.com/pricing/details/application-gateway/
  - https://azure.microsoft.com/pricing/details/azure-firewall/
  - https://azure.microsoft.com/pricing/details/ddos-protection/
  - https://azure.microsoft.com/pricing/details/monitor/
  - https://azure.microsoft.com/pricing/details/cognitive-services/content-safety/
  - https://prices.azure.com/api/retail/prices
read_scope: 正文已读
---

# 企业知识助手

员工用自然语言查询内部制度、手册和工单，得到附出处的回答。回答只引用该员工有权查看的文档，每条结论都能回到原文核对。

## 解决的典型问题

- 制度、手册和工单分散在多个系统中，员工找不到当前有效的版本。见“数据流”。
- 通用大模型不了解内部制度，直接回答可能过时或编造。见“数据流”中的拼装回答与无依据分支。
- 回答要只基于员工有权查看的文档，并能回到原文核对。见“关键决策与权衡”和“失败模式与验收”。

## 示意场景（假设）

以下规模均为假设，用于演示设计与计算，不代表真实客户。

某制造企业（假设）有 3,000 名员工。文档库包含制度、工艺手册和设备维修工单，约 2 万份文档，平均 10 页。制度类文档存放在 Azure Data Lake Storage Gen2 中，按部门授权。工单在自研系统中，权限是企业内部维护的用户组。员工每个工作日约提问 1,500 次。

适用于员工要从制度、手册和工单中查找答案、核对出处，且不同员工可见的文档不同的场景。

不适用于：

- 问题要对结构化数据做汇总，例如按区域统计销售额同比。见[数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)。
- 问题只依赖通用常识。直接调用模型即可，回答不能作为企业依据。

## 数据流

导入在后台完成，查询由员工触发。两条链路共用同一个索引。

导入：

1. 从文档库、共享盘、Wiki 与工单系统导入文档，保留来源地址、更新时间与权限信息。权限的获取方式见“关键决策与权衡”。
2. 按标题与段落切块，每块记录所属文档与权限字段。
3. 为每块生成向量，连同元数据写入 Azure AI Search 索引。

查询：

4. 员工以自己的身份提问。原生权限下，查询携带员工的 Microsoft Entra 令牌；安全过滤下，应用根据已认证身份生成过滤条件。
5. 检索服务用关键词、向量或混合方式查询，只返回通过权限过滤的前 N 个块。
6. 有块通过过滤时，应用把这些块与问题组合为提示词，由模型生成回答。没有块通过时，进入无依据分支。
7. 每条结论附出处（文档名与段落位置），员工可以打开原文核对。
8. 记录员工的评价、点击的出处与无依据的问题，用于调整切块与检索，并补充到评测集。

![图：企业知识助手的导入与查询流程，查询时先做权限过滤，无通过过滤的块时拒答或转工单，反馈回流到切块与评测集](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/scenario-enterprise-knowledge-assistant-01.png)

## 核心组件

官方文档当前把该服务标为 Foundry IQ (Azure AI Search)，本页统一写作 Azure AI Search。

| 组件 | 职责 | 详情 |
| --- | --- | --- |
| ![Azure AI Search](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/search.svg) Azure AI Search | 存放块、向量、元数据与权限字段，执行检索 | [索引字段设计](https://docs.lunalight.top/article/search-index-fields) |
| 文档权限 | 原生 ACL/RBAC 过滤，或应用管理的安全过滤 | [安全过滤](https://docs.lunalight.top/article/search-security-filter) |
| ![Azure OpenAI](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/ai%20%2B%20machine%20learning/03438-icon-service-Azure-OpenAI.svg) 嵌入模型 | 把块与问题转换为向量 | [嵌入的调用方式](https://docs.lunalight.top/article/aoai-function-calling) |
| 切块与向量化 | 按规则切块并生成向量，可由索引器完成，也可由外部管道完成 | [分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization) |
| ![Foundry Models](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/ai%20%2B%20machine%20learning/038470614-icon-service-Foundry-Models.svg) Foundry 模型部署 | 基于通过过滤的块生成回答 | [部署类型与选型](https://docs.lunalight.top/article/foundry-deployment-types) |
| ![Foundry Agent Service](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/ai%20%2B%20machine%20learning/038470523-icon-service-Foundry-Agent-Service.svg) Foundry Agent Service | 调用检索工具，执行内容安全，管理会话 | [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types) |
| ![Azure Cosmos DB](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/databases/10121-icon-service-Azure-Cosmos-DB.svg) 会话存储（Azure Cosmos DB） | 保存对话记录与工具调用明细，支持续接 | [企业 AI 参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference) |
| 网络与身份 | 私有终结点，服务间使用托管标识 | [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) |
| ![Content Safety](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/content-safety.svg) 内容安全 | 筛查提示词与回答中的有害内容 | [内容安全概览](https://docs.lunalight.top/article/content-safety-overview) |
| ![Azure Monitor](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/monitor/00001-icon-service-Monitor.svg) 监控 | 记录调用追踪与告警 | [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview) |

基线参考架构把这些组件放在一条请求路径上：应用通过 Agent 调用 Azure AI Search 与语言模型，每次请求与工具调用的明细写入 Azure Cosmos DB，入口由应用网关与 Web 应用防火墙提供。

![来源：基线 Microsoft Foundry 聊天参考架构（网络拓扑：应用网关与 WAF、App Service、私有终结点、Azure AI Search 与存储）](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/_images/baseline-microsoft-foundry.svg)

上图展示网络边界与私有终结点，请求路径见上段说明。导入、权限与拒答流程不在该图中，见上文数据流图。

## 关键决策与权衡

### 文档权限用原生过滤还是安全过滤

示意企业的两类文档需要不同的做法。制度文档在 ADLS Gen2 中，权限是按部门设置的文件 ACL，原生 ACL 过滤可以把这些权限同步进索引，查询时用员工令牌判断。工单在自研系统中，用户组不来自 Microsoft Entra，安全过滤更合适：索引写入可信的组标识，查询时应用附加过滤条件。

| 做法 | 代价 | 适用条件 |
| --- | --- | --- |
| 原生 ACL/RBAC 过滤 | 数据源与权限格式需在支持范围内；解析须使用标准或默认方式，纯文本、Markdown、JSON 等解析模式不支持；权限刷新不提供即时撤权 | 文档在受支持的数据源中，权限来自 Microsoft Entra |
| 应用管理的安全过滤 | 应用负责身份认证、身份映射与索引同步，每次查询都要附加过滤条件；过滤错误即越权 | 自定义身份系统，或原生集成不适用 |

两种做法都依赖权限来源的可信性。官方文档说明，文档键只用于选择要更新的记录，不构成授权边界；写入权限字段的发布者必须受信任。应用也不能先取回无权文档再过滤，那样受限内容已进入应用处理链，漏删时会进入提示词。

### 切块与向量化走索引器还是外部管道

集成向量化由索引器与技能集完成切块和向量化，切块规则受索引器能力约束。外部管道由应用切块并调用嵌入模型，再把块与权限字段推送到索引。

示意企业的制度按条款切分，需要在切块时写入自定义元数据，因此选择外部管道。推送时，权限字段必须写到每个块上，不能只写在文档记录上。官方文档说明，推送式的 ACL 写入为正式可用功能，权限值由推送方提供，推送方须是受信任的发布者。

### 无依据时拒答还是转工单

| 做法 | 代价 | 适用条件 |
| --- | --- | --- |
| 直接回答未找到依据，并列出可检索的文档范围 | 员工可能放弃使用；未覆盖的问题无人跟进 | 问题多为一次性查询，文档覆盖稳定 |
| 拒答后创建工单，转给知识负责人补充文档 | 占用知识负责人工时，转单量越大，工时越多 | 制度、财务、合规类问题，错误回答代价高 |

示意企业按问题类型组合：制度与合规类问题转单，其余直接拒答。转单由知识负责人处理，工时不在云账单内。

## 成本模块

![图：成本结构：用量驱动、计费项与月成本的对应关系](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/scenario-enterprise-knowledge-assistant-02.png)

价格为 2026-12-04 的 Azure 公开零售价，币种为美元，取美国东部区域口径，不含税、折扣与协议价。用量为示意假设：每月 33,000 次问答（每工作日 1,500 次，按 22 个工作日计），见表中“月用量”列。实际费用以官方定价页或 Azure 定价计算器为准。

| 成本项 | 计量单位 | 单价（美元） | 月用量（假设） | 月费用（美元） |
| --- | --- | --- | --- | --- |
| 模型输入，非缓存（GPT-5.4 mini，全球标准） | 每 100 万输入 token | 0.75 | 118.8 百万 token（33,000 次 × 3,600） | 89.10 |
| 模型输入，缓存命中 | 每 100 万缓存输入 token | 0.075 | 79.2 百万 token（33,000 次 × 2,400） | 5.94 |
| 模型输出 | 每 100 万输出 token | 4.50 | 19.8 百万 token（33,000 次 × 600） | 89.10 |
| 嵌入（text-embedding-3-small） | 每 100 万 token | 0.02 | 4.65 百万 token（查询 1.65 + 增量 3.00） | 0.09 |
| AI Search Basic（1 个搜索单元） | 每 SU 每小时 | 0.101 | 1 个 SU，730 小时 | 73.73 |
| AI Search 语义排序器 | 每 1,000 次查询 | 1.00 | 32 个计费单位（33,000 次减去每月前 1,000 次免费） | 32.00 |
| Blob 存储，热层，LRS | 每 GB 每月 | 0.0208 | 40 GB（2 万份文档） | 0.83 |
| App Service P0v3（Windows） | 每实例每小时 | 0.1575 | 1 个实例，730 小时 | 114.98 |
| Application Gateway WAF v2 固定费 | 每网关每小时 | 0.36 | 1 个网关，730 小时 | 262.80 |
| Azure Firewall Basic | 每部署小时 | 0.395 | 1 个防火墙，730 小时 | 288.35 |
| DDoS IP Protection | 每公网 IP 每月 | 199.00 | 1 个公网 IP | 199.00 |
| Azure Monitor 日志摄入（分析日志） | 每 GB | 2.30 | 15 GB（每月 20 GB，减去免费的前 5 GB） | 34.50 |
| AI Content Safety 文本审核（标准） | 每 1,000 条文本记录 | 0.375 | 66,000 条（提示词与回答各一条） | 24.75 |
| **合计（13 项，取整）** | | | | **1,215** |

未计入：会话存储（Azure Cosmos DB 存储，以官方定价页为准）、Cosmos DB 请求单位（用量需按压测结果确定，以官方定价页为准）、应用网关容量单元（用量随流量变化，以官方定价页为准）、人工转单（工时不在云账单内）。首次建库的嵌入为一次性费用：30 万块 × 500 token，按每 100 万 token 0.02 美元计，约 3.00 美元，不计入月合计。

- 主要驱动项是固定费用。防火墙（288.35 美元，占 23.7%）和应用网关（262.80 美元，占 21.6%）是两个最大项。连同 DDoS 防护，三项合计 750.15 美元，占 61.7%。模型推理合计 184.14 美元，占 15.2%。
- 降低成本的做法：把缓存命中比例从 40% 提高到 60%，例如固定系统提示与前缀。模型输入费用由 95.04 美元降至 68.31 美元，月合计减少 26.73 美元，降至约 1,188 美元。

## 失败模式与验收

| 风险 | 表现 | 检查方法 |
| --- | --- | --- |
| 检索不到相关块 | 回答称无依据，或引用与问题无关的段落 | 用标注问题集评测检索命中，指标见 [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics) |
| 越权返回内容 | 无权用户看到受限文档的块 | 用不同身份的测试账号做越权测试，覆盖每个数据源与每类块 |
| 权限字段缺失 | 部分块没有权限标识，查询结果与预期不符 | 对同一文档的全部块做身份测试，确认每个块都带有权限字段 |
| 撤权延迟 | 调岗或离职的员工在刷新周期内仍能看到内容 | 测量撤权后的生效时间，写入上线说明 |
| 无依据时仍然作答 | 检索无结果，回答却给出具体结论 | 用没有答案的问题测试，应走拒答或转单分支 |
| 引用错误 | 回答中的出处与原文不符 | 抽样核对出处与原文段落是否一致 |
| 文档更新未进入索引 | 回答依据的是旧版制度 | 抽样对比源文档的更新时间与索引中的内容 |
| 会话串号 | 不同用户看到彼此的对话记录 | 用两个账号交叉测试会话列表与续接 |

验收标准：

- 标注问题集的检索命中达到业务方约定的阈值，未命中的问题已归类。
- 抽样回答的每条出处都能打开，内容与回答一致。
- 受限文档在越权测试中全部不可见，撤权生效时间在约定范围内。
- 会话记录只对所属用户可见。
- 无依据的问题走拒答或转单分支。

## 参考实现

- 门户验证：[用导入数据向导创建向量检索索引](https://docs.lunalight.top/article/search-import-wizard-index)，可以先在门户中验证切块、索引与检索。
- 智能体接入：先[创建 prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)，再按[为 agent 添加工具](https://docs.lunalight.top/article/foundry-add-agent-tools)接入检索。
- 代码样例：[azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo) 是 RAG 聊天应用样例，可以对照本页的组件边界。
- 接入与问答加速器：[chat-with-your-data-solution-accelerator](https://github.com/Azure-Samples/chat-with-your-data-solution-accelerator) 是基于 RAG 模式的加速器，包含文档上传与网页索引的接入流程、带引用的问答，以及管理端。可以对照本页的数据流与运维边界。仓库自述为起点，而非开箱即用的生产系统，上线前仍需补充权限与评测。

## 相关页面

- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：切块、检索与拒答的完整设计。
- [企业 AI 参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)：身份、网络与运维边界。
- [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)：对结构化数据问数的场景。
- [智能文档处理](https://docs.lunalight.top/article/scenario-document-processing)：输出结构化字段的场景。
- [SimpleChat 企业知识问答实现案例](https://docs.lunalight.top/article/case-simplechat-knowledge-assistant)：开源应用的架构、部署与权限边界。
- [场景对比](https://docs.lunalight.top/article/scenario-comparison)：四类场景的选择路径。

## 限制

- 基线参考架构是聊天界面与智能体的设计。导入、权限与拒答流程需按实际数据源补充并验证。
- 原生权限过滤的数据源、权限格式与解析要求以官方页面为准。基于 Purview 敏感度标签的过滤不在本页的设计范围内。
- 检索阈值与拒答策略由团队按业务要求确定。
- 成本模块的用量为示意假设，实际费用以官方定价页或合同为准。

## 参考来源

- [基线 Microsoft Foundry 聊天参考架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：组件、请求路径、架构图、成本优化项与主要成本驱动因素。
- [文档级访问控制（Foundry IQ (Azure AI Search)）](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)：五种权限方法、原生权限的正式可用范围、解析模式要求、权限来源的可信性与撤权、刷新时效。
- [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo)：RAG 聊天应用样例仓库。本页仅引用仓库的组件边界，未逐文件核对代码。
- [chat-with-your-data-solution-accelerator](https://github.com/Azure-Samples/chat-with-your-data-solution-accelerator)：加速器的接入、问答、部署方式与许可证说明，依据仓库首页与 README 的概述，未逐文件核对代码。
- [Azure OpenAI 定价](https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/)：成本模块中模型输入、缓存输入、输出与嵌入的计费口径。
- [Azure AI Search 定价](https://azure.microsoft.com/zh-cn/pricing/details/search/)：搜索单元与语义排序器的计费口径。
- [Blob 存储定价](https://azure.microsoft.com/zh-cn/pricing/details/storage/blobs/)：热层存储的计费口径。
- [App Service 定价（Windows）](https://azure.microsoft.com/zh-cn/pricing/details/app-service/windows/)：P0v3 实例的计费口径。
- [Application Gateway 定价](https://azure.microsoft.com/pricing/details/application-gateway/)：WAF v2 固定费的计费口径。
- [Azure Firewall 定价](https://azure.microsoft.com/pricing/details/azure-firewall/)：Basic 部署费的计费口径。
- [DDoS Protection 定价](https://azure.microsoft.com/pricing/details/ddos-protection/)：IP Protection 的计费口径。
- [Azure Monitor 定价](https://azure.microsoft.com/pricing/details/monitor/)：日志摄入的计费口径与免费额度。
- [Azure AI Content Safety 定价](https://azure.microsoft.com/pricing/details/cognitive-services/content-safety/)：文本审核的计费口径。
- [Azure 零售价接口](https://prices.azure.com/api/retail/prices)：成本模块的单价数值取自该接口，查询区域为美国东部（eastus），币种为美元。
