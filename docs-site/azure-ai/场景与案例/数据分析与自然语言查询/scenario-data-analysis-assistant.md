---
title: 数据分析助手
slug: scenario-data-analysis-assistant
category: 场景与案例 > 数据分析与自然语言查询
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction
  - https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent
  - https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent
  - https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app
  - https://learn.microsoft.com/en-us/fabric/fundamentals/copilot-fabric-consumption
  - https://azure.microsoft.com/pricing/details/microsoft-fabric/
  - https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing
  - https://prices.azure.com/api/retail/prices
read_scope: 正文已读（Copilot for Power BI 概述、Fabric 数据代理概念与创建页、容量指标应用页，2026-12-03 核对）；数据代理的计费口径与 token 计量位置未在已读页面中写明，见成本模块
---

# 数据分析助手

业务人员用自然语言查询已建模的指标，并临时切换维度。问数结果用于决策前，先与报表对账；进入财务结账或对外披露的数字，以固定报表为准。

## 解决的典型问题

- 查一个指标要先找报表、再筛选、再计算，链路长。问数能否缩短这条路径？见“数据流”。
- 同一指标在报表与问数中数字不一致，问数会放大这个问题。见“失败模式与验收”。
- 报表内 Copilot 与 Fabric 数据代理应选哪一个？见“关键决策与权衡”。

## 示意场景（假设）

以下为示意场景，并非真实客户。假设一家零售企业有 800 名可以问数的业务人员（占位），销售与库存两个主题各有一个语义模型，月度财务结账使用固定报表。

- 区域经理在周会前问“本周各门店销售额与上周相比如何”。问题围绕一个打开的报表，报表内 Copilot 即可回答。
- 运营同事问“哪些高销量商品的库存低于安全线”。问题同时需要销售与库存两个语义模型，报表内 Copilot 的回答范围限于当前打开的报表，因此应配置数据代理。
- 财务需要本月结账的收入数字。以固定报表为准，问数只用于探索原因。

## 典型条件

适用于围绕已建模指标提问、临时切换维度或时间范围的场景。语义模型要先为 AI 准备：定义度量值，并为关键表与字段补充描述。

不适用于：

- 归因、因果或预测分析。数据代理只检索与汇总结构化数据，不执行高级分析、机器学习或因果推断。
- 处理 PDF、Word、文本等非结构化文档。这类问题见[企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)。
- 导出完整明细。数据代理的回答会限制并摘要返回的数据。

## 核心概念

| 概念 | 在本场景中的含义 |
| --- | --- |
| 语义模型 | 表、关系、度量值与业务含义的集合，是问数的主要依据 |
| 度量值 | 语义模型中定义的指标公式。问数与报表应共用同一个度量值 |
| 数据代理 | Fabric 中可配置、可发布的问数入口，可连接湖仓、仓库、语义模型、KQL 数据库等数据源 |
| 口径 | 同一指标在报表与问数中的定义是否一致 |

## 数据流

以 Fabric 数据代理为例，一次提问依次经过以下步骤：

1. 提问人以自己的 Microsoft Entra ID 身份提问。代理用该身份读取数据源的结构，只看到有权限的表与字段。
2. 代理把问题、数据源结构、数据代理指令和示例查询组合起来，判断应查询哪个数据源。
3. 按数据源选择生成工具：湖仓与仓库生成 SQL，语义模型生成 DAX，KQL 数据库生成 KQL。
4. 工具生成查询并校验。数据代理只生成读取查询，不生成创建、修改或删除数据的语句。
5. 以提问人的权限执行查询。语义模型的行级安全与列级安全仍然生效。
6. 返回结果，并展示中间步骤和生成的查询代码，便于核对。

问数只需要对语义模型的读取权限，不需要工作区角色。配置或共享数据代理不授予底层数据权限。

## 关键决策与权衡

### 问数入口：报表内 Copilot、数据代理还是固定报表

| 方案 | 回答范围 | 代价 | 选择条件 |
| --- | --- | --- | --- |
| 报表内 Copilot | 当前打开的报表及其语义模型。问题超出语义模型时，Copilot 改用模型的通用知识回答 | 只能在报表中使用；通用知识回答没有企业数据依据 | 问题围绕当前报表，且能核对回答是否引用了模型中的表与度量值 |
| Fabric 数据代理 | 湖仓、仓库、语义模型、KQL 数据库等，可组合多个数据源 | 需要配置数据表、指令与示例查询，发布后需维护；示例查询不支持语义模型 | 问题跨多个数据源，或要作为独立入口发布给一组用户，并可被其他工具调用 |
| 固定报表 | 预先设计好的视图 | 不能临时切换维度 | 问题集固定，结果需要逐个可追溯 |

两种问数入口都需要付费容量。报表内 Copilot 不支持试用容量与免费层级；数据代理要求付费 Fabric 容量或 Power BI Premium 容量。两者的最低层级以官方页面为准。

按以下顺序选择：

1. 问题只围绕当前打开的报表：用报表内 Copilot。
2. 问题跨多个数据源，或要作为独立入口发布给一组用户：用 Fabric 数据代理。
3. 结果用于财务、对外披露或其他需要逐个数字可追溯的决策：以固定报表为准，问数只用于探索。

![图：问数入口的选择顺序，依次判断问题范围、是否跨源或需独立发布，以及结果是否用于财务或对外披露](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/scenario-data-analysis-assistant-01.png)

### 指标定义放在哪里

- **语义模型的度量值（建议作为口径来源）**：报表与问数读取同一公式，修改一处即可生效。代价是模型所有者要持续维护描述。
- **数据代理的指令**：可以说明术语与数据源选择，但只作用于该代理。同一指标在其他入口仍可能得到不同结果。
- **提问人自行编写的提示词**：每次提问各不相同，不能作为口径来源。

## 成本模块

![图：问数成本结构：用量驱动项经计费项汇入月成本，容量费用未计入](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/scenario-data-analysis-assistant-02.png)

价格为 2026-12-04 的 Azure 公开零售价，币种为美元，取美国东部区域口径，不含税、折扣与协议价。Power BI Pro 单价取自其官网定价页，该页未标注区域。用量为示意假设，实际费用以官方定价页或 Azure 定价计算器为准。

| 成本项 | 计量单位 | 单价（美元） | 月用量（假设） | 月费用（美元） |
| --- | --- | --- | --- | --- |
| 问数用量（Copilot in Fabric） | 每 CU 小时 | 0.18 | 3,555.56 CU 小时 | 640.00 |
| Power BI Pro | 每用户每月 | 14.00 | 100 名查看人员 | 1,400.00 |
| 合计（计入 2 项，不含 Fabric 容量的固定费用） | | | | 2,040 |

用量假设：800 名问数人员（假设），每人每月提问 40 次（假设），共 32,000 次。每次提问为 2,000 输入 token 与 500 输出 token（假设）。按 Copilot in Fabric 的换算规则，每 1,000 输入 token 消耗 100 CU 秒，每 1,000 输出 token 消耗 400 CU 秒，每次提问为 400 CU 秒。月用量为 32,000 × 400 = 12,800,000 CU 秒，即 3,555.56 CU 小时，费用为 3,555.56 × 0.18 = 640.00 美元。Power BI Pro 按 100 名查看人员（假设）计，费用为 100 × 14.00 = 1,400.00 美元。

未计入：Fabric 容量的 SKU 价格（以官方定价页为准）、数据代理除 CU 用量以外的计费项（以官方定价页为准）、报表与问数的下游查询和数据刷新，以及数据代理的配置与维护工时。

- 主要驱动项是 Power BI Pro 许可，占合计的 68.6%（1,400 美元）；问数用量占 31.4%（640 美元）。问数用量与每次提问的 token 成正比，输入 token 每减少 1,000，月费用减少 160 美元。
- 降低成本的做法是只为确需查看报表的人员分配 Power BI Pro。查看人员从 100 人减至 50 人，月费用减少 700 美元，合计降至 1,340 美元。

## 失败模式与验收

| 风险 | 表现 | 控制 |
| --- | --- | --- |
| 指标口径不一致 | 同一问题在报表与问数中得到不同数字 | 度量值集中在语义模型，问数与报表共用 |
| 字段含义被误读 | 相似字段被当成同一指标 | 为关键字段补充描述，表与字段名使用描述性命名，上线前抽样核对 |
| 回答不来自企业模型 | 问题超出语义模型范围时，Copilot 改用通用知识回答 | 核对回答是否引用了模型中的表与度量值；通用知识回答不作为决策依据 |
| 权限越界 | 授权过宽，或误以为配置数据代理即授予了数据权限 | 代理以提问人身份执行；用无权限的测试账号验证，结果应被拒绝或不可见 |
| 策略截断 | Purview 数据丢失防护或访问限制策略阻止查询，回答不完整 | 上线前用含敏感数据的数据源测试，被截断的问题单独记录 |
| 上下文串扰 | 前面的提问影响后面的回答 | 换主题时清空对话；需要精确数字时开新会话重问 |
| 旧结果被复用 | 修改模型后仍得到旧答案 | 模型（结构、数据与自定义指令）未变化时，同一提问在 24 小时内返回缓存结果；仍见旧答案时换措辞或刷新模型 |
| 下游数字对不上 | 问数数字与报表基准不一致 | 按验收标准对账，偏差回写到语义模型描述 |

验收标准：

- 标注问题集（每题附基准答案，覆盖主要指标）的回答与基准一致，偏差原因已记录。
- 语义模型中的关键度量值均有描述。
- 用无权限的测试账号查询受限数据，结果被拒绝或不可见。
- 第一个计费周期内完成成本对账，偏差原因已记录。

上线前的回归与门禁见[上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)。

## 相关页面

- [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：非结构化文档的问答场景。
- [SQL-AI-samples：Azure SQL 上的自然语言查询路径](https://docs.lunalight.top/article/case-azure-sql-nl2sql-samples)：仓库中与自然语言查询相关的开源样例，不含语义模型与指标口径。
- [场景对比](https://docs.lunalight.top/article/scenario-comparison)：四类场景的选型入口。
- [企业参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)：身份、网络与运维要求。
- [Text2SQL 与图表理解实现案例](https://docs.lunalight.top/article/case-text2sql-image-processing-ai-search)：开源实现，用 Text2SQL 多智能体查询 SQL 数据库，含查询缓存与数据字典。

## 限制

- 数据代理只生成读取查询，不写入、修改或删除数据。
- 数据代理的回答只返回有限的行与列，适合汇总与问答，不适合导出明细。上限以官方页面为准。
- 数据代理目前不支持非英语。问题、指令与示例查询使用英文。
- 对话历史可能不会长期保留。
- 独立式 Copilot 与工作区应用内的 Copilot 正在退役，报表内 Copilot 不受影响。退役时间以官方公告为准。
- 功能范围、容量层级、区域与计费口径以官方页面为准。

## 参考来源

- [Copilot for Power BI 概述](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction)：报表内 Copilot 的前提条件、语义模型与通用知识的回答规则、计费说明，以及独立式与应用内 Copilot 的退役公告。
- [Fabric 数据代理概念](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent)：数据源范围、查询生成方式、权限模型、治理与限制。
- [创建 Fabric 数据代理](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent)：数据源选择、指令与示例查询、发布与权限要求。
- [容量指标应用](https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app)：Copilot 用量的查看方式、CU 计量口径与数据延迟。
- [Copilot in Fabric 的容量消耗](https://learn.microsoft.com/en-us/fabric/fundamentals/copilot-fabric-consumption)：成本模块中每 1,000 token 对应的 CU 秒换算规则。
- [Microsoft Fabric 定价](https://azure.microsoft.com/pricing/details/microsoft-fabric/)：CU 计量与容量的官方定价页。
- [Power BI Pro 定价](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing)：Power BI Pro 每用户每月单价的官方定价页。
- [Azure 零售价接口](https://prices.azure.com/api/retail/prices)：成本模块中 CU 小时单价的数值来源，查询条件为美元与美国东部区域。
