---
title: AI 业务价值与投资回报计算
slug: fde-ai-value-roi
category: FDE企业AI落地与交付 > 需求发现与场景定义
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management
---

AI 业务价值分为效率、质量、经营、组织四种类型。投资回报按年度净收益除以年度总成本计算，成本需要完整纳入。

## 解决的典型问题

- 按哪几类统计收益。
- 节省的时间如何换算为财务收益。
- 年度总成本包含哪些项目。

## 四类价值

| 类型 | 典型指标 |
| --- | --- |
| 效率价值 | 任务耗时、处理量、人工工时 |
| 质量价值 | 错误率、返工率、一次完成率 |
| 经营价值 | 收入提升、成本节约、客户转化率 |
| 组织价值 | 员工采用率、知识复用率、流程覆盖率 |

## 从理论收益到财务收益

时间节省要经过核算，才能成为成本节约。例如，AI 每周为员工节省两小时，这两小时可能只是理论节省工时，企业的人力成本不一定因此减少。统计时分三个阶段：

1. 理论节省工时：按任务耗时计算的节省量。
2. 实际释放产能：节省的时间用于其他工作，并有可验证的产出。
3. 可转化的财务收益：产能释放后，形成收入增长或成本下降。

只有第三阶段的收益计入财务收益。

![图：理论节省工时、实际释放产能、可转化的财务收益三个阶段的递进关系，以及年度净收益与年度总成本的计算结构](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-ai-value-roi-01.png)

## 投资回报计算

```
年度净收益 = 可验证的效率收益 + 可归因的经营收益 + 可验证的质量收益 - AI 年度总成本

投资回报率 = 年度净收益 ÷ AI 年度总成本 × 100%
```

年度总成本包括：

- 模型调用
- 平台许可
- 开发与集成
- 数据准备
- 运营维护
- 安全治理
- 培训与变革管理

难以货币化的收益单独报告，不强行折算为财务收益。报告应写明统计期间、收益的基线，以及每项收益的归因方法。

## 成本的归集

Cost Management 可以跟踪 Azure 资源费用，支持预算与异常告警、基于标签的成本归集，以及通过成本分摊规则拆分共享成本。这些功能适合归集年度总成本中的云资源部分。人力、培训与变革管理的费用不在云账单中，需要在项目内单独归集。

## 相关页面

- [企业 AI 能力与成熟度诊断框架](https://docs.lunalight.top/article/fde-ai-maturity-framework)：价值与运营维度在框架中的位置。
- [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)：项目层面的验收指标。
- [企业 AI 应用的运行指标与 SLO](https://docs.lunalight.top/article/fde-operating-slo)：运营阶段的指标口径。
- [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)：项目前期的成本估算。

## 限制

本页的公式是咨询方法，财务口径以企业的财务制度为准。收益需要基线与可归因的证据，缺少基线时不计入投资回报。本页不列出价格、SKU 或预算数字，计费口径与价格以官方计费页面为准。

## 参考来源

- [Overview of Cost Management（Microsoft Cost Management）](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management)：覆盖成本分析、预算与异常告警、基于标签的成本归集，以及成本分摊规则。
