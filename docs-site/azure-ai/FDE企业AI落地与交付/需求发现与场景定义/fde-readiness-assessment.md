---
title: AI 项目启动前的现状评估清单
slug: fde-readiness-assessment
category: FDE企业AI落地与交付 > 需求发现与场景定义
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/azure/governance/policy/overview
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
read_scope: 仅元数据
---

# AI 项目启动前的现状评估清单

启动前用本清单检查十项基础条件，每项给出就绪、需补齐或暂缓的结论。暂缓项不进入 PoC，需补齐项必须写入风险登记并指定负责人。

## 评估表

| 评估项 | 要确认的问题 | 缺失的后果 | 负责角色 |
| --- | --- | --- | --- |
| 租户与订阅结构 | 租户、管理组与订阅如何划分；AI 项目使用哪个订阅，是否允许新建；资源组与命名规则是否已有约定 | 资源落在错误的订阅，成本与权限难以隔离，后期迁移代价高 | 平台团队 |
| 区域选择约束 | 数据驻留与合规要求允许哪些区域；所需模型与功能在候选区域是否可用 | 选定区域后才发现功能不可用或不满足驻留要求，需要重做设计 | 安全负责人，平台团队 |
| 身份体系 | 用户身份来自哪个目录；服务之间用托管标识还是共享密钥；角色如何授予与回收 | 只能使用共享密钥，无法追溯到人；上线前被迫改造认证方式 | 客户身份管理员，FDE |
| 网络与出口 | 是否需要私有网络访问；允许哪些出站地址；代理与域名解析如何配置 | 上线前才发现服务无法访问，或出口策略阻断依赖服务 | 客户网络团队 |
| 数据源与权限 | 每个数据源的负责人、读取方式、字段级权限与脱敏规则是什么 | 检索或生成结果越权，或项目因无法取数而停滞 | 数据负责人，安全负责人 |
| 安全策略 | 内容安全、日志留存、密钥管理与漏洞处理的基线是否已定 | 上线评审无法通过，或事后补救代价高 | 安全负责人 |
| CI/CD | 是否有统一的流水线、环境分层与基础设施即代码标准；谁批准发布 | 环境靠手工配置，无法复现，回滚依赖人工操作 | 平台团队，开发团队 |
| 监控 | 日志、指标与告警由谁接收；是否已有统一的可观测平台 | 生产问题无人发现，故障只能靠用户投诉暴露 | 运维负责人 |
| 预算与容量 | 预算归属与审批流程；模型部署的配额能否满足峰值需求 | 上线后因配额或预算被阻断，成本无人负责 | 业务负责人，平台团队 |
| 干系人 | 业务负责人、数据负责人、安全、运维、外部实施方分别是谁；决策权如何划分 | 需求与验收反复变化，上线无人签字 | 业务负责人，FDE |

区域、网络、身份等细节由架构与选型及 Foundry 相关栏目承担，各项的深入阅读如下。

| 评估项 | 深入阅读 |
| --- | --- |
| 租户与订阅结构 | [Landing Zone 与区域](https://docs.lunalight.top/article/arch-landing-zone-caf) |
| 区域选择约束 | [中国区与全球区域的差异](https://docs.lunalight.top/article/arch-china-global-regions) |
| 身份体系 | [Foundry 身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac) |
| 网络与出口 | [Foundry 网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) |
| 网络与出口 | [Search 网络与身份](https://docs.lunalight.top/article/search-network-identity) |
| 数据源与权限 | [Search 安全过滤](https://docs.lunalight.top/article/search-security-filter) |
| 安全策略 | [安全基线](https://docs.lunalight.top/article/arch-security-baseline) |
| 安全策略 | [负责任 AI 治理](https://docs.lunalight.top/article/responsible-ai-governance) |
| CI/CD | [用基础设施即代码创建资源](https://docs.lunalight.top/article/foundry-create-resource-iac) |
| 监控 | [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview) |
| 监控 | [事故响应](https://docs.lunalight.top/article/ai-app-incident-response) |
| 预算与容量 | [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method) |
| 预算与容量 | [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) |

## 评估结果的使用方式

| 结论 | 含义 | 进入下一阶段的条件 | 后续动作 |
| --- | --- | --- | --- |
| 就绪 | 该项有负责人、有方案、有证据，满足目标阶段的要求 | 满足即可进入 PoC 或 Pilot | 留存证据，进入 Pilot 前复查 |
| 需补齐 | 该项存在缺口，但可以在计划内补齐 | 有补齐计划、负责人与完成标准，并经干系人同意带缺口推进 | 写入风险登记，设定补齐的截止节点 |
| 暂缓 | 缺口会阻断目标阶段，或无人认领 | 不进入下一阶段 | 上报干系人，决定补齐、缩小范围或终止 |

带缺口推进的条件（例如允许几项未就绪）由团队在立项前定义，本清单不设固定数量。评估在启动前完成一次，进入 Pilot 前只复查“需补齐”的项。评估由 FDE 与平台团队、安全负责人、数据负责人共同完成，每项结论由对应的负责角色确认。

## 限制

- 评估项、三档结论与使用方式是本栏目采用的工作方法，不是行业标准。客户的行业与数据类型不同，评估项需要增删。
- 区域可用性、配额、功能范围与服务要求会随官方服务变化，本清单不写具体结论。以官方页面为准，例如 [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)。
- 本清单用于启动前的现状判断，不替代上线评审。上线前的检查见[生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)。

## 相关页面

- [Landing Zone 与区域](https://docs.lunalight.top/article/arch-landing-zone-caf)：站内的架构与区域细节。
- [企业参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)：站内的架构与区域细节。
- [需求发现方法](https://docs.lunalight.top/article/fde-discovery-method)：本栏目的前一步。
- [场景筛选与评分](https://docs.lunalight.top/article/fde-use-case-scoring)：本栏目的前一步。
- [什么时候不应该使用生成式 AI、RAG 或 Agent](https://docs.lunalight.top/article/fde-when-not-ai)：本栏目的前一步。
- [企业 AI 能力与成熟度诊断框架](https://docs.lunalight.top/article/fde-ai-maturity-framework)：企业层面的现状诊断。本页检查单个项目的启动条件，两者互补。

## 参考来源

- [Azure landing zone 概览](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)：租户、管理组与订阅的平台结构。
- [Baseline Microsoft Foundry Chat 参考架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：AI 工作负载在 landing zone 中的网络、身份与组件关系。
- [Azure Policy 概述](https://learn.microsoft.com/en-us/azure/governance/policy/overview)：订阅层面的策略约束，对应安全策略与区域约束。
- [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：配额的官方说明。
