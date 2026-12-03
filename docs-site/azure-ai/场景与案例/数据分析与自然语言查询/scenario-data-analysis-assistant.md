---
title: 数据分析助手
slug: scenario-data-analysis-assistant
category: 场景与案例 > 数据分析与自然语言查询
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction
  - https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent
  - https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/
read_scope: 正文已读
---

# 数据分析助手

数据分析助手让业务人员用自然语言查询已定义好的指标，并临时切换维度。问数结果用于决策前，要先与报表对账。结果要进入财务结账或对外披露时，以固定报表为准。

## 解决的典型问题

- 业务问题要先找报表、再筛选、再计算，链路长。自然语言问数能否缩短这条路径？见“典型条件”。
- 同一指标在不同报表中数字不一致，问数会放大这个问题。见“失败模式”。
- 报表内 Copilot 与 Fabric 数据代理（可配置、可发布的问数入口）应选哪一个？见“关键决策”。

## 典型条件

适用于围绕已建模指标提问、临时切换维度或时间范围的场景。语义模型需定义度量值并补充字段说明。

不适用于：

- 需要归因、因果或预测分析。Fabric 数据代理生成读取查询，不负责这类分析。
- 处理 PDF、Word 等非结构化文档。应使用[企业知识助手](../企业知识问答/scenario-enterprise-knowledge-assistant.md)。

## 核心概念

| 概念 | 在本场景中的含义 |
| --- | --- |
| 语义模型 | 表、关系、度量值与业务含义的集合，是问数的主要依据 |
| 度量值 | 语义模型中定义好的指标公式。问数与报表应共用同一个度量值 |
| 数据准备 | 模型所有者为语义模型补充描述、命名与业务说明，让 Copilot 正确理解数据 |
| 数据代理 | Fabric 中可配置、可发布的问数入口，可连接湖仓、仓库、语义模型、KQL 数据库等数据源 |
| 口径 | 同一指标在报表与问数中的定义是否一致 |

## 数据流

以 Fabric 数据代理为例，一次提问的处理步骤如下：

1. 提问人以自己的 Microsoft Entra ID 身份提问。代理用该身份读取数据源的结构，只能看到其有权限的表与字段。
2. 代理把问题、数据源结构、数据代理指令和示例查询组合起来，判断应查询哪个数据源。
3. 按数据源选择生成工具：湖仓和仓库生成 SQL，语义模型生成 DAX，KQL 数据库生成 KQL。
4. 校验生成的查询，并确认其为只读查询。
5. 以提问人的权限执行查询。语义模型的行级安全与列级安全仍然生效。
6. 把结果以可读形式返回给提问人。

## 关键决策与权衡

### 问数入口选报表内 Copilot 还是 Fabric 数据代理

Power BI 提供语义模型、报表与报表内 Copilot。Fabric 数据代理可查询湖仓、仓库、KQL 数据库和 Power BI 语义模型，因此可与报表内 Copilot 并存。

| 方案 | 能回答的范围 | 代价 | 选择条件 |
| --- | --- | --- | --- |
| 报表内 Copilot（Power BI） | 当前打开的报表及其语义模型；相关问题也可能由通用知识回答 | 在报表中操作；回答可能超出语义模型依据 | 问题围绕当前打开的报表，且可核对回答依据 |
| Fabric 数据代理 | 湖仓、仓库、语义模型、KQL 数据库等，可组合多个数据源 | 需要配置数据表、指令与示例查询，发布后维护；示例查询不适用于语义模型 | 问题跨多个数据源，或要把问数作为独立入口发布给一组用户，并可被其他工具调用 |
| 固定报表 | 预先设计好的视图 | 不能临时切换维度 | 问题集固定，结果需要逐个可追溯 |

报表内 Copilot 与 Fabric 数据代理都要求受支持的付费容量，免费 SKU 和试用容量不支持。需求随容量层级、区域与功能体验而异，实施前按官方前提核对。按以下顺序选择：

1. 问题只围绕当前打开的报表：用报表内 Copilot。
2. 问题跨多个数据源，或要作为独立入口发布给一组用户：用 Fabric 数据代理。
3. 结果用于财务、对外披露或其他需要逐个数字可追溯的决策：以固定报表为准，问数只用于探索。

![图：问数入口的选择顺序，依次判断问题范围、是否跨源或需独立发布，以及结果是否用于财务或对外披露（自绘）](../../../../assets/diagrams/export/scenario-data-analysis-assistant-01.png)

独立式 Copilot 与工作区应用内的 Copilot 正在退役（[退役安排见 Copilot for Power BI 概述](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction)），新方案应选用报表内 Copilot 或 Fabric 数据代理。

### 决策二：指标定义放在哪里

- **语义模型的度量值（建议作为口径来源）**：报表与问数共用同一公式，改一处即可生效。代价是模型所有者要维护描述。只提问时，代理以提问人对语义模型的读取权限访问，不需要工作区级访问。
- **数据代理的指令**：可以快速说明术语与数据源选择，但只作用于该代理。同一指标在其他入口仍可能得到不同结果。
- **提问人自行编写的提示词**：每次提问各不相同，不能作为口径来源。

## 成本驱动因素

- **提问次数与对话长度**：Copilot 计费以 token 消耗为依据。对话越长，带入的上下文越多。
- **下游用量**：问数触发的 DAX 查询、语义模型刷新与订阅，按 Fabric 标准路径单独计费。
- **语义模型的刷新频率**：刷新频率由业务时效要求决定，频率越高，下游用量越多。
- **同时提问的人数**：影响容量占用。可在 [Fabric 容量指标应用](https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app)中按 Copilot in Fabric 操作筛选观察。
- **数据代理的配置与维护工时**：数据表选择、指令与示例查询需要人工更新。
- **人工复核比例**：抽样核对的比例决定人工成本。指标风险越高，复核比例越高。
- **专用容量的使用方式**：是否使用专用的 Fabric Copilot 容量，决定 Copilot 用量归集到哪个容量。

成本模型的建立方法见[成本估算方法](../../架构与选型/成本与容量/cost-estimation-method.md)。

## 参考实现

- [创建 Fabric 数据代理](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent)：从选择数据源、配置指令与示例查询到发布的官方教程。
- [Copilot for Power BI 概述](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction)：报表内 Copilot 的前提条件，以及语义模型准备入口。
- [企业参考架构](../../架构与选型/企业参考架构/arch-enterprise-ai-reference.md)：身份、网络与运维要求。数据与检索部分可参考。
- 若同一入口还需要检索文档，检索部分见 [RAG 参考架构](../../RAG%20与知识工程/RAG%20架构/rag-reference-architecture.md)。

## 失败模式

| 风险 | 表现 | 控制 |
| --- | --- | --- |
| 指标口径不一致 | 同一问题在报表与问数中得到不同数字 | 度量值集中在语义模型，问数与报表共用 |
| 字段含义被误读 | 相似字段被当成同一指标 | 为关键字段补充描述，表名与字段名使用描述性命名，上线前抽样核对 |
| 回答不来自企业模型 | 问题超出语义模型范围时，Copilot 会改用通用知识回答 | 核对回答是否引用了模型中的表与度量值，通用知识回答不用于决策 |
| 权限越界 | 授权过宽，或误以为配置数据代理即授予了数据权限 | 代理以提问人身份执行，配置或共享代理不授予底层数据权限；用无权限的测试账号验证 |
| 策略截断 | Microsoft Purview 数据丢失防护或访问限制策略阻止查询，回答不完整 | 上线前用含敏感数据的数据源测试，被截断的问题单独记录 |
| 上下文串扰 | 前面的提问影响后面的回答 | 换主题时清空对话，再提问 |
| 下游数字对不上 | 问数数字与报表基准不一致 | 按验收标准对账，偏差回写到语义模型描述 |

组件层面的身份与网络要求见[企业参考架构](../../架构与选型/企业参考架构/arch-enterprise-ai-reference.md)。上线前的回归与门禁见[上线门禁与回归](../../评测与运行治理/应用与智能体评测/eval-release-gates.md)。

## 验收标准

- 标注问题集（每个问题附基准答案，覆盖主要指标）的回答与基准一致，偏差原因已记录。
- 语义模型中的关键度量值均有描述。
- 用无权限的测试账号查询受限数据，结果被拒绝或不可见。

## 限制

- Fabric 数据代理目前不支持非英语语言；问题、指令与示例查询使用英文。
- 数据代理只生成读取查询，不写入、修改或删除数据。
- 数据代理回答会限制或摘要化返回数据，不适合导出完整明细；行列上限以官方页面为准。
- 对话历史可能不会长期保留。
- 功能范围、容量、区域与退役安排以官方页面为准。

## 参考来源

- [Copilot for Power BI 概述](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction)：报表内 Copilot 的功能范围、前提条件、语义模型与通用知识的回答规则、计费说明，以及独立式与应用内 Copilot 的退役公告。
- [Fabric 数据代理概念](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent)：数据源范围、查询生成方式、权限模型、治理与限制。
- [创建 Fabric 数据代理](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent)：数据源选择、指令与示例查询、发布与权限要求。
- [AI 与机器学习架构方案](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/)：架构中心的 AI 与机器学习方案入口。
