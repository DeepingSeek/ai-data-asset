---
title: 企业 AI 成熟度等级 E1 至 E5
slug: fde-enterprise-ai-maturity-levels
category: FDE企业AI落地与交付 > 需求发现与场景定义
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/
  - https://www.nist.gov/itl/ai-risk-management-framework
---

企业 AI 成熟度分为 E1 至 E5 五级，判断依据是组织能否持续、安全、可衡量地实现 AI 价值。六个评估维度附有建议权重。

## 解决的典型问题

- 判断企业处于哪一级，并说明哪些指标不能单独作为依据。
- 说明体系化与 AI 原生的含义，以及它们不要求什么。
- 说明六个评估维度及其建议权重。

## 等级表

各等级的特征与下一阶段重点如下。

| 等级 | 名称 | 核心特征 | 下一阶段重点 |
| --- | --- | --- | --- |
| E1 | 探索级 | 员工自发使用，存在零散试用，缺少统一管理和业务指标 | 摸清现有使用情况，建立基本规范，选定试点场景，明确负责人 |
| E2 | 试点级 | 有明确的试点场景和业务负责人，开始衡量效果 | 从验证技术可行，转向验证业务价值与可复制性 |
| E3 | 体系化级 | 有统一治理制度、身份与权限管理、应用生命周期管理、可复用组件，以及成本与效果监控 | 推动跨部门的规模化业务集成 |
| E4 | 规模化级 | 多个业务线稳定使用，AI 嵌入日常流程，有业务 KPI，能持续衡量投资回报，具备生产运维能力 | 跨流程协同与运营优化 |
| E5 | AI 原生级 | 设计业务流程时优先考虑人机协作，AI 参与持续运营与决策支持，AI 价值进入经营管理体系 | 持续的业务重构 |

![图：企业 AI 成熟度从 E1 探索级到 E5 AI 原生级逐级提升](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-enterprise-ai-maturity-levels-01.png)

## 判断时的三个要点

- 平台配齐，成熟度不一定高。企业可以购买统一的 AI 平台，并配置模型网关、权限、审计与成本管理，但业务部门没有实际采用，没有业务 KPI，也没有明确责任人。这种情况下，整体成熟度仍然不高。
- 体系化可以由多个平台实现。企业可以用多个现有平台，加上统一的规范和治理机制达到 E3。判断的是管理与运营是否一致。
- AI 原生企业仍然保留大量人工审批和确定性流程。高风险行业尤其如此，业务也不必全部使用自治 Agent。

## 六个评估维度

| 维度 | 评估内容 | 建议权重 |
| --- | --- | --- |
| E-D1 战略与领导力 | AI 战略、业务目标、管理层支持、预算机制 | 15% |
| E-D2 业务流程与场景 | 场景识别、流程分析、业务集成、复用能力 | 20% |
| E-D3 数据与技术基础 | 数据质量、知识治理、系统集成、平台能力 | 20% |
| E-D4 安全与治理 | 权限、合规、风险管理、生命周期治理 | 20% |
| E-D5 人员与组织 | AI 素养、岗位培训、变革管理、组织协同 | 10% |
| E-D6 价值与运营 | 关键指标、投资回报、监控、成本、持续优化 | 15% |

六个维度的得分按权重加总，定级方法见 [诊断执行步骤与报告](https://docs.lunalight.top/article/fde-ai-maturity-diagnosis)。金融、医疗等高风险行业可以提高安全与治理维度的权重，但权重不能掩盖重大安全缺陷。

## 相关页面

- [企业 AI 能力与成熟度诊断框架](https://docs.lunalight.top/article/fde-ai-maturity-framework)：三条主线的总览。
- [诊断执行步骤与报告](https://docs.lunalight.top/article/fde-ai-maturity-diagnosis)：评分、定级与报告结构。
- [风险治理与生产准入](https://docs.lunalight.top/article/fde-ai-governance-production-gate)：安全与治理维度的准入条件。
- [业务价值与投资回报](https://docs.lunalight.top/article/fde-ai-value-roi)：价值与运营维度的指标口径。
- [AI 项目启动前的现状评估清单](https://docs.lunalight.top/article/fde-readiness-assessment)：单个项目启动前的条件检查。

## 限制

六个维度的权重是咨询模型的初始配置，属于自定义参数。各等级的分数区间与门槛尚未经过真实客户样本校准。成熟度等级不等同于合规认证，也不替代企业在具体法规下的合规判断。

## 参考来源

- [AI adoption（Cloud Adoption Framework）](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/)：覆盖领导层推动 AI 采用、集中治理与员工访问，以及采用的阶段划分。
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)：覆盖 AI 风险管理框架的定位与 Govern、Map、Measure、Manage 四项功能名。
