---
title: Sales Analyst：销售数据自然语言分析的实现案例
slug: case-sales-analyst-agent
category: 场景与案例 > 数据分析与自然语言查询
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: casebook
volatility: high
sources:
  - https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples/sales_analyst
read_scope: 正文已读（Sales Analyst 目录的 README 与架构图，经网页摘要与图片读取；未打开 SETUP.md，未运行样例）
---

# Sales Analyst：销售数据自然语言分析的实现案例

Sales Analyst 是 Azure-Samples/openai 中的销售分析智能体方案。销售人员用自然语言提问营收趋势，智能体按提问人的角色访问 Databricks 中的数据，结合外部市场信息给出洞察与改进建议。本案例说明它的场景、组成与权限设计，并对照站内数据分析助手的要点。

## 解决的典型问题

- 自然语言问数时，如何保证每个人只看到自己该看的数据？见“方案”。
- 部署前需要哪些资源？见“条件”。
- 它与站内数据分析助手的要点如何对应？见“方案”中的对照表。

## 场景

示例场景（非真实客户）：销售分析员与销售经理希望用自然语言询问哪些区域、哪些产品的营收变化最大，并得到改进方向。方案区分两种角色：全球销售经理与国家销售经理。

## 条件

| 条件 | 说明 |
| --- | --- |
| Foundry 与模型 | Azure AI Foundry 资源，以及 Azure OpenAI 的 GPT 系列模型部署 |
| 数据平台 | Azure Databricks 工作区，数据通过 Genie 访问，并按角色的 RBAC 限定范围 |
| 外部信息 | Grounding with Bing Search |
| 安全与观测 | Azure AI Content Safety 与 Application Insights |
| 示例数据 | 合成的销售 CSV。全球销售经理的数据覆盖美国与印度，国家销售经理的数据只覆盖美国。数据许可为 CDLA |
| 使用范围 | README 说明仅用于公开数据或自有数据，不用于机密的第三方数据 |

## 方案

### 组成与数据流

1. 用户通过 Web 前端提问，Session Manager 维护会话与 WebSocket 连接。
2. Semantic Kernel 编排器通过 Microsoft Entra ID 的 OBO 令牌交换，以提问人的身份调用 Databricks Genie。Genie 只返回该角色有权访问的数据。
3. 需要外部信息时调用 Bing 检索。需要计算与作图时调用 Foundry Agent Tools 中的 Code Interpreter。
4. 图表经 Azure Storage 返回前端，销售洞察回传到会话层。
5. 输入与输出经 Content Safety 检查。用户对话写入 Azure Cosmos DB，日志写入 Log Analytics 与 Application Insights。

![Sales Analyst 架构图（来源：Azure-Samples/openai 的 Sales Analyst 目录）](https://raw.githubusercontent.com/Azure-Samples/openai/main/Agent_Based_Samples/sales_analyst/src/solution_accelerators/sales_analyst/docs/images/sales_analyst_architecture_diagram.png)

### 与数据分析助手的对照

| 数据分析助手的要点 | 样例中的对应 |
| --- | --- |
| 以提问人身份执行 | 通过 OBO 令牌交换与 RBAC，按角色限定可见数据 |
| 语义模型与指标口径 | 由 Databricks Genie 提供结构化数据访问。README 未描述语义模型的定义方式 |
| 验收与对账 | README 未提供验收问题集与基准答案 |

这张对照表说明，样例在权限设计上较为完整，在指标口径与验收上需要团队自行补齐。与数据分析助手的完整口径见 [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)。

## 结果

本案例交付的是一个多角色的销售分析智能体参考实现，展示了按角色限制数据、把内部数据与外部信息结合、以及安全与观测的组合。示例数据为合成数据，仓库没有提供准确率或耗时数据，本案例也不写这些数字。

与 [Text2SQL 与图表理解实现案例](https://docs.lunalight.top/article/case-text2sql-image-processing-ai-search) 对照，可以比较直接生成查询与通过数据平台代理访问数据两种做法。

## 限制

- README 未列出运行步骤与清理步骤，具体安装以 SETUP.md 为准。本案例未打开该文件。
- 只能用于公开数据或自有数据。落地前需按组织的数据分类与使用规则审查。
- 本案例依据 README 与架构图整理，未运行样例，也未核对权限配置与代码。
- 仓库标注为 work in progress，内容会频繁更新。

## 相关页面

- [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)：问数入口的选择、语义模型与验收标准。
- [Text2SQL 与图表理解实现案例](https://docs.lunalight.top/article/case-text2sql-image-processing-ai-search)：另一种问数路径的对照。
- [Azure-Samples/openai 样例导览](https://docs.lunalight.top/article/samples-azure-openai-samples)：本方案在官方样例目录中的位置。

## 参考来源

- [Sales Analyst 目录](https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples/sales_analyst)：方案的角色、组件、数据设定与架构图。
