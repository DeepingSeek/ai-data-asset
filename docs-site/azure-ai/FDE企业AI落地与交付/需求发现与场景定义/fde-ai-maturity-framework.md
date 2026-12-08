---
title: 企业 AI 能力与成熟度诊断框架
slug: fde-ai-maturity-framework
category: FDE企业AI落地与交付 > 需求发现与场景定义
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: decision
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/
  - https://www.nist.gov/itl/ai-risk-management-framework
---

用三条相互独立的主线（Agent 能力、使用者驾驭能力、企业成熟度）判断客户当前所处的位置，再用风险治理与业务价值两项横向机制决定下一步做什么。本页是这一组页面的入口，每条主线与每项机制各有独立的分页。

## 解决的典型问题

- 客户现在处于什么水平，判断依据是什么。
- 哪些场景可以推进，哪些应先补治理或培训。
- 投入多少资源，如何证明项目产生了价值。

## 三条主线

三个问题衡量的对象不同，分别评估：

| 问题 | 主线 | 评估对象 | 等级 |
| --- | --- | --- | --- |
| AI 能独立完成多复杂的任务 | Agent 能力 | 具体的 AI 系统 | A1 至 A5 |
| 人能把 AI 用到什么程度 | 使用者驾驭能力 | 个人与团队 | H0 至 H5 |
| 企业能否持续把 AI 转化为业务价值 | 企业成熟度 | 组织 | E1 至 E5 |

三条线不做平均。一家企业可以同时拥有 A4 的 Agent、H2 的员工和 E2 的组织。把三者平均成一个分数没有意义，因为它们衡量的对象不同。诊断的重点是三者是否匹配：技术能力是否超出了组织的治理能力和使用者的驾驭能力。

![图：三条主线与两项横向机制的关系，交叉诊断位于三条主线之后，风险治理与业务价值位于交叉诊断之后](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-ai-maturity-framework-01.png)

## 两项横向机制

- **G：风险治理。** 决定系统能否进入生产环境。判断依据是场景的风险等级与生产准入状态。
- **V：业务价值。** 决定投入是否值得继续。判断依据是可验证的效率、质量、经营与组织收益。

两项机制贯穿三条主线，不单独成级。

## 如何阅读这一组页面

| 页面 | 回答的问题 | 适合先读的角色 |
| --- | --- | --- |
| [Agent 等级与能力矩阵](https://docs.lunalight.top/article/fde-agent-capability-levels) | AI 系统能独立完成到什么程度 | 解决方案架构师、FDE |
| [使用者驾驭等级](https://docs.lunalight.top/article/fde-human-ai-proficiency-levels) | 人能否有效、安全地使用 AI | 培训负责人、业务负责人 |
| [企业成熟度等级](https://docs.lunalight.top/article/fde-enterprise-ai-maturity-levels) | 组织能否持续实现 AI 价值 | 管理层、售前顾问 |
| [风险治理与生产准入](https://docs.lunalight.top/article/fde-ai-governance-production-gate) | 场景能否进入生产，处于哪个准入状态 | 安全、合规、实施负责人 |
| [业务价值与投资回报](https://docs.lunalight.top/article/fde-ai-value-roi) | 投入是否值得，收益如何计算 | 业务负责人、财务负责人 |
| [诊断执行步骤与报告](https://docs.lunalight.top/article/fde-ai-maturity-diagnosis) | 如何执行评估并输出报告 | 售前顾问、FDE |

建议的阅读顺序：

1. 先读本页，确定三条主线的含义。
2. 首次交流时，读诊断执行步骤，按一级快速诊断执行。
3. 需要给出具体判断时，查阅对应主线的等级页。
4. 涉及上线与投入时，再读风险治理与业务价值两页。

## 相关页面

- [需求发现方法](https://docs.lunalight.top/article/fde-discovery-method)：诊断之后，从业务流程定位具体场景。
- [AI 项目启动前的现状评估清单](https://docs.lunalight.top/article/fde-readiness-assessment)：单个项目启动前的条件检查，与企业层面的诊断互补。
- [FDE 五层能力模型](https://docs.lunalight.top/article/fde-capability-model)：衡量 FDE 团队成员自身能力的模型，衡量对象与本框架不同。

## 限制

本框架是咨询分级方法，不是官方标准。三条主线的等级、权重、风险分类和准入状态都是自定义分类。技术等级不等于生产准入，成熟度等级不等于合规认证。涉及 Azure 产品能力的内容，以官方页面为准。

## 参考来源

- [AI adoption（Cloud Adoption Framework）](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/)：覆盖组织层面的 AI 采用基础，包括领导层推动、集中治理、员工访问与培训，以及采用的阶段划分。本框架的企业层与使用者层以此为背景。
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)：覆盖 AI 风险管理框架的定位，以及 Govern、Map、Measure、Manage 四项功能名。G 维度的治理设计以此为参考。
