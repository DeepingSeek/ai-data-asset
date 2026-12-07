---
title: 四类场景的选型对比
slug: scenario-comparison
category: 场景与案例 > 场景对比
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/call-center-openai-analytics
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent
  - https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction
read_scope: 正文已读
---

# 四类场景的选型对比

输入决定选型。员工用自然语言提问、要求回答附原文出处时，选[企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)。版式多样的合同、发票或理赔单据要抽取字段并入库时，选[文档处理](https://docs.lunalight.top/article/scenario-document-processing)。通话录音要做整体趋势与复盘时，选[通话分析流水线](https://docs.lunalight.top/article/call-analysis-after-call)。输入是语义模型中已定义的指标，且提问人需要临时切换维度时，选[数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)。同一业务同时包含多类输入时，按输入拆成多条路径，各自保存结果。

## 四类场景的适用边界

按输入类型匹配场景，并核对权限、质量与人工复核要求。

| 场景 | 输入形态 | 输出形态 | 主要数据源 | 人工参与位置 |
| --- | --- | --- | --- | --- |
| 企业知识问答 | 员工的自然语言问题 | 基于文档片段的回答，每条结论附出处 | 文档库、共享盘、Wiki、工单记录 | 无依据的问题转知识负责人补充文档；抽样核对出处 |
| 智能文档处理 | 合同、发票、理赔等版式多样的单据 | 按固定 schema 输出的结构化字段，附置信度 | 上传的原始文件与业务 schema | 低置信结果复核；高置信结果抽检 |
| 客户服务通话分析 | 通话录音 | 通话意图、情绪、实体与摘要，写入报表与 CRM | 录音文件 | 抽样核对转写与标签；报表与 CRM 的使用由业务人员完成 |
| 数据分析助手 | 围绕已建模指标的自然语言问题 | 基于语义模型查询结果的摘要 | 语义模型，以及可接入的湖仓、仓库、KQL 数据库 | 结果用于决策前与固定报表对账；维护度量值的描述 |

典型边界：

- 企业知识问答适用于从非结构化文档中找答案、并要求核对原文的场景。问题需要对结构化数据做聚合，或只依赖通用常识时，不适用。
- 智能文档处理适用于字段错误会带来业务后果、需要复核与审计的场景。标准单据版式稳定、预置模型已覆盖所需字段时，直接使用预置模型，不建设本方案。
- 客户服务通话分析适用于分析结果可以在通话结束后使用的场景。坐席需要在通话中使用结果，或只需要把录音转成文字存档时，不适用。
- 数据分析助手适用于问题围绕已定义度量值的场景。涉及归因、因果或预测，或数据是 PDF、Word 等非结构化文档时，不适用。

## 四类场景的权衡

下表按实现、成本、失败模式和评测要求比较四种方案。

| 维度 | 企业知识问答 | 智能文档处理 | 客户服务通话分析 | 数据分析助手 |
| --- | --- | --- | --- | --- |
| 典型条件 | 制度、手册、工单等非结构化文档，答案要能追溯到原文 | 版式多样的单据，字段错误有业务后果，团队能定义字段的验收标准 | 通话量大，需要整体趋势，结果可以在通话结束后使用 | 指标已在语义模型中定义，提问人需要临时切换维度 |
| 核心组件 | [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：检索、模型部署与出处 | [文档处理](https://docs.lunalight.top/article/scenario-document-processing)：内容理解、模型映射与复核界面 | [通话分析流水线](https://docs.lunalight.top/article/call-analysis-after-call)：批量转写、脱敏与分析 | [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)：语义模型与数据代理 |
| 主要成本驱动因素 | 文档量与更新频率、每次问答的检索与回答长度、会话保留时间、转人工比例 | 文档页数与字段数、低置信比例带来的复核工时、抽检比例 | 音频时长、模型 token 用量、并发请求数、存储保留时长 | 提问次数与对话长度、下游查询与数据刷新、数据代理的配置与维护工时 |
| 主要失败模式 | 越权返回、无依据时仍然作答、引用与原文不符、会话串号 | 抽取错误、置信度失真、版式变化导致准确率下降、复核积压 | 脱敏遗漏、转写错误、分类标签随分析器版本漂移 | 指标口径不一致、字段含义被误读、下游数字与报表对不上 |
| 上线前需要的评测 | 标注问题集的检索命中、不同身份的越权测试、抽样核对出处 | 每类字段的准确率、高置信结果的抽样审计、固定样本回归 | 固定样本集的意图与情绪标签一致率、脱敏抽样、报表与录音比对 | 带基准答案的问题集、无权限账号的查询测试、关键度量值的描述检查 |

成本模型的建立步骤见[成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)。评测的方法与指标见[评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)，上线前的回归与门禁见[上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)。

代价差异主要在人工环节。文档处理的复核与通话分析的抽检随处理量增加，企业知识问答的转人工工作量随无依据问题增加。数据分析助手的人工投入主要在维护语义模型的描述与数据代理的配置。

## 选择路径

按以下顺序识别场景：

1. 输入是语义模型中已定义的指标：选[数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)。结果用于财务结账或对外披露时，以固定报表为准，问数只用于探索。
2. 输入是通话录音：目标是整体趋势或复盘，且结果可以在通话结束后使用时，选[通话分析流水线](https://docs.lunalight.top/article/call-analysis-after-call)。坐席需要在通话中使用结果时，这条流水线不适用，改用实时形态，见该页的替代方案。
3. 输入是合同、发票、理赔等单据：需要按固定字段输出并入库时，选[文档处理](https://docs.lunalight.top/article/scenario-document-processing)。标准单据版式稳定、预置模型已覆盖所需字段时，先使用预置模型。
4. 输入是非结构化文档，且员工要用自然语言提问：选[企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)。如果需求只是抽取固定字段，回到第 3 步。
5. 同时存在多类输入时，按输入拆分，每类输入走自己的路径。例如合同既要抽取字段入库，又要供员工提问，就拆成文档处理与企业知识问答两条路径，两条路径各自保存结果。报表汇合时只读取各路径的结果，不重新处理原始输入。

![图：按输入类型识别场景：语义模型指标、通话录音、单据、非结构化文档分别对应四类场景，多类输入按输入拆分](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/scenario-comparison-01.png)

## 成本模块对比

四类场景的成本来自不同的计量单位，比较时先统一输入规模，再看哪一项主导。下表的月费用是各场景页在各自示意用量下的估算，用量假设不同，不能直接相加或直接比较高低。每个场景的完整成本模块见各场景页。

| 场景 | 主要计量单位 | 主导变量 | 测算前先确认 | 示意月费用（美元） |
| --- | --- | --- | --- | --- |
| [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant) | 提问次数与每次 token；Power BI 查看人员 | 查看人员数（许可）；每次提问的 token | 查看人员数、平均对话长度 | 约 2,040（不含 Fabric 容量） |
| [通话分析流水线](https://docs.lunalight.top/article/call-analysis-after-call) | 音频时长、模型 token、报表用户数 | 音频时长（语音转写） | 样本通话的时长与 token | 约 3,049 |
| [文档处理](https://docs.lunalight.top/article/scenario-document-processing) | 千页单位（数字页与扫描页分档）、模型 token | 模型输入 token；扫描页版面分析 | 扫描比例、平均页数、每页 token | 约 1,710 |
| [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant) | 问答次数、输入与输出 token、嵌入 token、检索服务 | 固定网络与检索服务费用；缓存命中比例 | 检索返回的块数、缓存命中比例 | 约 1,215（不含会话存储与转单人工） |

比较时注意三点：

- 示意月费用只包含页面列出的已计价项目。数据分析助手不含 Fabric 容量，企业知识助手不含会话存储，文档处理与通话分析不含各自页面标注为未计入的项目。
- 同一份输入由多条路径处理时，成本按路径分别计算。例如合同既入库又供员工提问，文档处理与企业知识助手各自计费。
- 人工成本（复核、抽检、转单）不在云账单内，需要与云服务项合并估算。文档处理与企业知识助手的成本模块都把人工工时列为单独一项。

价格来自 2026-12-04 的 Azure 零售价（美国东部，美元），实际费用以官方定价页为准。

## 限制

- 本页用于比较四种场景的选型边界；具体设计与实现见各场景页。
- 报表内 Copilot 与 Fabric 数据代理的功能范围、前提与退役安排，以[Copilot for Power BI 概述](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction)为准。
- 各服务的区域、模型支持与配额，以各服务官方页面为准。

## 相关页面

- [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)
- [文档处理](https://docs.lunalight.top/article/scenario-document-processing)
- [客户服务通话的分析流水线](https://docs.lunalight.top/article/call-analysis-after-call)
- [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)
- [企业参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)

## 参考来源

- [呼叫中心数据分析架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/call-center-openai-analytics)：批量分析与近实时分析的区别、两条处理路径，以及成本因素。
- [从非结构化内容中提取并映射信息](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing)：内容理解与模型映射的流程、置信度与人工复核，以及与文档智能预置模型的对比。
- [基线版 Foundry 聊天参考架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：会话归属的校验要求、内容安全的部署方式，以及单区域边界。
- [Fabric 数据代理概念](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent)：查询生成方式、以提问人身份执行查询，以及只读与不支持非结构化数据等限制。
- [Copilot for Power BI 概述](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction)：报表内 Copilot 的前提与范围，以及独立式 Copilot 的退役安排。
