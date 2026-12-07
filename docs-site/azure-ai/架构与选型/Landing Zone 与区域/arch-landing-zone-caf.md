---
title: Landing zone 与 CAF
slug: arch-landing-zone-caf
category: 架构与选型 > Landing Zone 与区域
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: architecture-playbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/azure/governance/policy/overview
  - https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects
  - https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies
  - https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction
  - https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview
  - https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging
read_scope: 正文已读（landing zone 概览与参考架构）；Azure Policy、Defender、资源锁与命名标签条目依据对应官方概览页，未逐页核对
---

# Landing zone 与 CAF

Azure landing zone 为多订阅 Azure 环境提供治理、安全与扩展基础。平台 landing zone 管理组织级治理和共享能力，工作负载 landing zone 承载各团队的环境；平台团队与工作负载团队按职责分别管理。AI 工作负载沿用这套边界，并落实策略、日志、安全监控、命名、标签与资源锁。

## 解决的典型问题

本章适用于在 Azure 多订阅环境中规划治理、网络和共享能力的团队。

- 多个订阅的 AI 项目，治理、网络与成本归属如何统一？见“核心概念”与“拓扑与实施方式”。
- 平台团队与工作负载团队的职责如何划分？见“核心概念”。
- 新增 AI 应用如何复用同一套标准？见“与 AI 工作负载的关系”。
- 策略、数据驻留、日志与资源锁如何落地？见“Azure Policy 的落地方式”至“资源锁”各节。

AI 工作负载分布在多个订阅和环境时，平台 landing zone 为工作负载团队提供统一治理与共享能力；各团队在约定的策略和网络边界内部署应用。

## 核心概念

| 概念 | 含义 |
| --- | --- |
| 平台 landing zone | 集中的治理、安全与共享资源基础，通常每个 Microsoft Entra 租户一个 |
| 工作负载 landing zone | 一个工作负载一个，包含其全部环境（如开发、测试、生产），每个环境由一个或多个订阅组成 |
| 管理组层级 | 组织全部订阅的治理结构，区分平台资源与工作负载资源 |
| 集中资源 | 连接与网络、安全监控、身份服务、管理服务等；只集中能带来明确治理、运维或经济收益的能力 |
| 订阅分发（subscription vending） | 可重复地请求、创建并交付工作负载订阅；数量增长后宜自动化 |
| 工作负载放置 | 按需求放入 Online、Corp（内部）或 Local 管理组，并继承其策略 |
| 实施方式 | 加速器（基于基础设施即代码）或自行构建 |

![来源：What is an Azure landing zone?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/media/azure-landing-zone-conceptual-architecture.svg)

## 拓扑与实施方式

| 选项 | 说明 | 注意 |
| --- | --- | --- |
| Hub-spoke 网络 | 连接订阅集中在 hub，安全、管理、身份与连接各自独立订阅 | 参考架构中的示例包含防火墙、DDoS 防护与 VPN/ExpressRoute 网关 |
| Azure Virtual WAN | 以 Virtual WAN hub 承载多区域连接 | 适合多区域场景，具体配置见官方页面 |
| 仅管理组层级 | 只关注治理结构，不限定网络拓扑 | 适合先统一治理再决定网络 |
| 加速器 | Microsoft 提供的基础设施即代码加速器，按推荐实践部署 | 对大多数组织是最快路径；加速器的名称、版本与支持范围见限制 |
| 自行构建 | 内部团队或与 Microsoft 或合作伙伴共同设计 | 投入较大，需要自行维护 |

参考架构中的管理组示例包括 Security、Management、Identity、Connectivity、Corp、Online、Local、Sandbox 与 Decommissioned，用于说明层级划分，不代表必须采用的数量。

## AI 工作负载的落位

- Microsoft Foundry 资源可以加入工作负载 landing zone 的环境中，AI 能力按工作负载逐个部署。
- 数据与 AI 工作负载可以作为独立的工作负载 landing zone，与平台 landing zone 由平台团队与工作团队分别管理。
- 具体的 AI 安全与网络控制（例如私有端点、出口防火墙、托管标识）见[企业 AI 参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)与[安全基线](https://docs.lunalight.top/article/arch-security-baseline)。

## Azure Policy 的落地方式

Azure Policy 用于评估资源是否符合组织规则，并可审计、拒绝变更或修正资源。常用对象包括策略定义、计划和分配：

- **定义（definition）**：描述一条规则，例如允许的资源位置或必需的标签。内置定义见[内置策略目录](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)。
- **计划（initiative）**：把相关定义打包，便于整体分配与审计。
- **分配（assignment）**：把定义或计划绑定到管理组、订阅或资源组。在管理组分配的策略向下作用于其下全部订阅与资源，这是“平台统一约束”的实现方式。

效果（effect）决定违规时的行为，常用的有：审计（Audit，只记录，适合先观察）、拒绝（Deny，阻止违规创建）、DeployIfNotExists 与 Modify（自动补齐配置，例如诊断设置或标签）。建议新规则先以审计上线，确认范围与误报后再切换为拒绝。效果的完整说明见[策略效果](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)。

## 数据驻留与区域策略

位置类策略限制资源可创建的区域，但不决定推理数据的处理范围。推理数据范围由部署类型决定，详见[部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。有驻留要求时，应同时核对资源位置策略和部署类型。

## 日志集中

- 平台团队可集中管理 Log Analytics 工作区，并统一设定诊断日志与活动日志的保留期和访问权限。
- 可用 DeployIfNotExists 策略为符合条件的新建资源配置诊断设置，避免逐个手工配置。
- AI 应用的追踪与评测数据见[可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)。日志中不记录不必要的敏感提示词。

## Defender 与安全监控

- 在目标订阅启用 [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction) 和所需计划，并将安全告警接入平台的集中运营流程。
- Defender for Cloud 提供 AI 安全态势管理与 AI 威胁防护；适用计划、覆盖范围与费用依所启用的计划而异，见[限制](#限制)。
- 为安全告警指定责任人与处置流程，确保告警进入运营流程。

## 命名、标签与资源锁

- **命名**：按资源类型选择 CAF 建议的命名组件，例如工作负载、环境、资源类型或区域；各类资源的命名约束不同。规则见[资源命名](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)，并写入立项模板供评审核对。
- **标签**：按团队、项目或环境定义成本归属标签，规则见[资源标签](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)。资源组标签不会自动继承到资源；可用 Azure Policy 按组织规则强制标签规范，具体策略定义见[内置策略目录](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)（方法见[成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)）。
- **资源锁**：可对共享资源（如网络、Key Vault、Log Analytics 工作区）设置删除锁（CanNotDelete），防止控制平面删除。不对需要频繁变更的资源设置只读锁（ReadOnly），因为它会阻止控制平面更新，包括自动化操作；数据平面操作不受资源锁控制。锁的类型与作用范围见[资源锁](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)。

## 失败模式

评审 landing zone 时，检查以下常见治理偏差。

| 失败模式 | 触发条件 | 应对 |
| --- | --- | --- |
| 治理分散 | 各订阅各自配置策略，没有统一的管理组层级 | 按管理组层级继承策略，不为单个项目另建一套治理 |
| 过度集中 | 把不产生明确治理、运维或经济收益的能力放进平台 | 只集中能带来明确收益的能力，例如连接、安全监控与身份服务 |
| 手工分发订阅 | 工作负载订阅的请求与创建没有可重复的流程，数量增长后人工成为瓶颈 | 建立订阅分发流程，规模增长后自动化 |
| 管理组放置错误 | 工作负载放入 Online、Corp 或 Local 的选择与需求不符，继承了不匹配的策略 | 按工作负载需求选择管理组，并在部署前核对继承的策略 |
| 数据驻留误判 | 只限制了资源位置，却使用了处理范围更广的部署类型 | 按部署类型核对推理数据的处理范围，驻留要求同时写入策略与部署清单 |
| 日志分散 | 各工作负载各自保存日志，无法统一查询与保留 | 用诊断设置策略集中转发到平台工作区 |
| 标签缺失导致成本无法归属 | 标签未通过策略补齐，成本报表无法按团队分摊 | 用 Azure Policy 强制必需的标签规则，并定期核对 |

## 限制

- 加速器的名称、版本与支持范围见 [Azure landing zone 概览](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)。
- Defender for Cloud 各计划的覆盖范围与费用见[官方概览](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)和计划详情。
- 内置标签策略的具体名称、适用范围与 effect 按[内置策略目录](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)当前定义核对。
- 页面示意图中的订阅与区域数量为示例，不代表推荐数量。

## 参考来源

- [Azure landing zone 概览（CAF Ready 阶段）](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)：平台与工作负载 landing zone、管理组层级与实施方式。
- [Baseline Microsoft Foundry Chat 参考架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：AI 工作负载在 landing zone 中的位置关系。
- [Azure Policy 概述](https://learn.microsoft.com/en-us/azure/governance/policy/overview)与[策略效果](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)：策略的定义、分配与效果。
- [Azure Policy 内置策略目录](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)：当前内置定义；具体标签策略按目录核对。
- [Microsoft Defender for Cloud 概述](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)：安全监控与计划。
- [Azure Resource Manager 管理概述](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)：资源管理层与作用域。
- [资源锁](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)：锁类型、作用范围与控制平面限制。
- [资源命名](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)与[资源标签](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)：CAF 的命名与标签约定。
