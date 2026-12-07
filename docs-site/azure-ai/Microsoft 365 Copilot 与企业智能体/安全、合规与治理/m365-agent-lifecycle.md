---
title: Agent 注册、清单、责任人与生命周期治理
slug: m365-agent-lifecycle
category: Microsoft 365 Copilot 与企业智能体 > 安全、合规与治理
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: architecture-playbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/microsoft-agent-365/overview
  - https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview
  - https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-365-overview
  - https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-actions
  - https://learn.microsoft.com/en-us/microsoft-agent-365/admin/policy-template
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-share-bots
---

# Agent 注册、清单、责任人与生命周期治理

代理治理的第一步是建立清单：组织要先知道有哪些代理，每个代理归谁负责，再决定谁能使用它们。Microsoft Agent 365 是面向 AI 代理的可观测性平台，其中的治理能力让 IT、安全和业务团队在同一处看到组织内的代理，包括其他公司构建的代理。Microsoft 365 管理中心里的代理注册表（Agent Registry）提供这份清单。

适合：负责 Copilot 与自建代理治理的 Microsoft 365 管理员、AI 管理员，以及需要为代理指定责任人和审批规则的业务负责人。

## 解决的典型问题

- 组织里有哪些代理，哪些没有责任人或在管理之外运行：“资产清单与 Agent Registry”“影子 Agent 的发现、评估与处置”。
- 代理发布前谁来批，批准后谁能用，责任人离开或代理不再需要时怎么办：“责任模型”“发布审批与策略模板”“下线、移交与孤儿资产”。
- 第三方代理要满足哪些条件才能进入 Microsoft 365：“第三方 Agent 的审批基线”。

## 边界

清单、责任、审批与下线是这里的范围。相邻问题的归属如下：

| 问题 | 归属 |
|---|---|
| 代理是否存在、由哪个平台创建、谁负责 | 本页 |
| 代理以什么身份运行、拿到哪些权限 | [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access) |
| 代理出现风险后如何处置 | [Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident) |

## 管理流程与组件

代理从出现到下线，经过五个阶段，每个阶段都有对应的管理动作。

| 阶段 | 产品提供的能力 | 管理员动作 |
|---|---|---|
| 发现与登记 | 注册表列出代理；注册表同步列出已扫描的外部连接平台 | 核对清单，导出 CSV 做盘点 |
| 审批与激活 | 用户申请需 AI 管理员批准；激活时套用策略模板 | 批准请求，限定受众为用户、组或全员 |
| 责任指派 | 注册表统计无 owner 的代理 | 为代理指派 owner |
| 运行监控 | 注册表显示责任人与使用情况；风险信号需相应许可 | 调查有风险的代理，检查报错的代理 |
| 阻止与删除 | 阻止后组织内用户都无法使用；删除为软删除（先保留、可恢复） | 确认影响后阻止或删除，30 天内可恢复 |

![代理从注册、审批、发布、运行与变更到下线或移交的状态流转](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-agent-lifecycle-01.png)

## 关键决策

### 资产清单与 Agent Registry

注册表位于管理中心的“Agents > All agents > Registry”，按发布者类型列出代理：微软提供的、外部合作伙伴构建的、由本组织发布的，以及由创建者共享的。同一个 Copilot Studio 代理可能在注册表中出现多行，例如“由创建者共享”和“由本组织发布”各一行，这是代理生命周期与发布记录的预期结果。

导出的 CSV 可选择包含责任人、状态、发布者类型、平台、渠道以及创建和修改日期等列，适合做定期盘点。建议以代理为单位统计，避免按注册表行数计数，并为每个代理补充业务用途和下线计划。

### 责任模型：Owner、Sponsor、Maker

Owner 是代理的管理责任人，治理的目标是每个代理都有 owner。产品并不强制这一点，注册表会统计没有 owner 的代理，管理员可以为其指派新的 owner。Agent Builder（一种代理创建平台）创建的代理支持多个 owner，但最后一位 owner 不能被移除。

只有 AI 管理员或全局管理员能批准请求、指派 owner，其他角色只能监控缺口。只有代理 owner 能共享代理，或分配 Analytics viewer 角色（用于查看代理的分析数据）。

Maker 是在 Copilot Studio 中创建或共享代理的人。用于对话的共享可以指向个人、安全组或全组织，但须开启 Entra 手动认证并要求用户登录，收件人也需具备相应的 Copilot Studio 许可。协作编辑是 Web 应用中的另一种共享方式：协作者能编辑和发布，但不能删除，须具备 Environment Maker 安全角色（Dataverse 环境中的一项安全角色），且只能添加组织内的单个用户。

Sponsor（业务发起人）是建议设立的角色，指对代理的业务用途负责、决定是否扩大受众或下线的业务负责人。

### 发布审批与策略模板

代理在发布给组织前需要审核和批准，管理员决定谁能使用它。激活时，AI 管理员批准用户的申请，申请人才能创建代理实例；管理员同时限定受众为用户、组或全员。

策略模板汇集 Microsoft Entra（身份与访问管理服务）、Purview（数据治理与合规服务）、SharePoint Online 和 Defender（安全防护服务）的预定义治理与安全策略，代理激活时套用。微软提供默认模板，管理员也可以自建模板，加入条件访问、访问包（Entra 中打包资源与访问策略的单位）和自定义安全属性（Entra 中用于标记对象的属性）等策略。

模板变更只影响新激活的代理，不改变已批准的代理，所以建议在审批前选定模板。加入模板的 Entra 策略须先在 Entra 中创建，且要求代理以其 Entra 身份认证，否则运行时可能不生效。AI 管理员的权限不足以单独配置条件访问和自定义安全属性，自定义安全属性策略还需全局管理员与 AI 管理员都具备 Attribute Assignment Administrator 角色。

建议审批记录写明用途、受众、数据来源、责任人和套用的模板，作为后续复审的依据。

### 下线、移交与孤儿资产

下线有两个动作：阻止与删除。阻止后，组织内任何用户都无法使用该代理；对 Copilot Studio 和 Agent Builder 代理，这还会影响 Microsoft Copilot、Outlook 和 Teams。

删除是软删除，保留 30 天，期间可以恢复或永久删除，删除、恢复和永久删除事件都写入审计日志。Power Platform 环境的 IP 防火墙处于强制执行时，管理中心发起的这些管理动作会失败，需改用 Power Platform API。

移交只适用于共享的 Agent Builder 和 Copilot Studio 代理，不适用于微软自有或预置代理。移交后，原 owner 失去全部访问权限。组织删除共享代理的创建者后，代理可能变成无 owner 的孤儿资产，注册表会统计这类代理。

共享代理不会连带共享它使用的 Power Automate 流程，流程所有者需要单独添加。连接绑定各使用者的身份，使用外部服务连接的共享代理可能对其他用户失效。建议下线时先阻止使用，确认没有业务依赖后再删除；移交前逐项检查 owner 名单、流程和连接。

### 影子 Agent 的发现、评估与处置

注册表摘要统计没有 owner 的代理和非托管代理。非托管代理指在 Agent 365 之外创建或管理的代理，不受其风险防护与可观测性覆盖；Agent 365 可以经由已连接的平台发现非 Microsoft 代理。建议按三步处置：

1. 发现：对照非托管代理的统计与注册表同步列出的扫描平台，找出注册表之外的代理。
2. 评估：看用途、受众规模、涉及的数据和外部连接，判断风险等级。
3. 处置：能说明用途的纳入治理，即指派 owner 并走审批；无法说明用途的，限制受众或阻止使用并下线。

草稿代理的可见范围见“限制”一节。

### 第三方 Agent 的审批基线

Agent 365 概览能看到其他公司构建的代理，注册表也把“外部合作伙伴构建”列为独立的发布者类型。官方页面没有规定第三方代理的准入条件，下表的要求是建议，右列为对应的产品事实。

| 准入项 | 建议要求 | 产品依据 |
|---|---|---|
| 来源 | 登记为外部合作伙伴构建，写明发布方 | 注册表的发布者类型 |
| 受众 | 按用途限定到具体用户或组，不默认全员 | 激活时可限定受众 |
| 身份 | 能以 Entra 身份认证，否则不套用依赖身份的策略 | 自定义 Entra 策略的前提 |
| 策略 | 审批前选定模板，审批后不补套 | 模板变更只影响新激活的代理 |
| 复审 | 每年复审一次，发布方更新后也复审 | 无直接对应的产品依据 |

## 失败模式

| 失败模式 | 典型表现 | 对应控制 |
|---|---|---|
| 无责任人 | 组织删除共享代理的创建者后，代理没有 owner | 注册表筛选无 owner 的代理，指派新 owner |
| 清单缺口 | 代理在注册表之外运行，盘点遗漏 | 对照已连接平台的扫描结果，导出 CSV 核对 |
| 审批后补套策略 | 已批准的代理无法套用新模板 | 审批前选定模板 |
| 移交后失效 | 流程未随共享迁移，连接对其他用户不可用 | 移交前逐项检查流程与连接 |
| 误删 | 误删代理 | 30 天软删除期内可恢复，删除事件写入审计日志 |

## 限制

- 概览页目前只能看到 Copilot Studio 的草稿代理，其他平台的草稿代理不在其中。
- 查看风险信号需要相应许可，风险计数可能落后安全门户最多一小时。
- 具体能力与状态以官方页面为准：[Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)、[Governance and Lifecycle actions for agents](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-actions)。正文中的“建议”（Sponsor 职责、影子 Agent 处置步骤、第三方准入要求和复审节奏）不是官方要求，应结合组织的审批制度调整。

## 相关页面

- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：代理身份、授权与条件访问。
- [Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident)：代理出现风险后的处置步骤。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：策略模板中 Purview 策略涉及的数据保护细节。
- [Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：删除、恢复等事件的审计证据整理方式。
- [Agent 测试、评测、发布与版本管理](https://docs.lunalight.top/article/m365-agent-test-release)：发布前的测试与版本控制。

## 参考来源

- [Microsoft Agent 365 overview | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)：讲 Agent 365 的集中视图、注册表、治理要求、责任人与审批
- [Agent Registry in Microsoft 365 admin center | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview)：讲注册表的路径与发布者类型、无 owner 与非托管代理的统计、共享代理无 owner 的情形、CSV 导出字段
- [Agent overview in Microsoft 365 admin center | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-365-overview)：讲管理员的治理任务、审批与指派 owner 的角色限制、常见代理创建平台、已连接平台的扫描、草稿代理的可见范围
- [Governance and Lifecycle actions for agents available in Microsoft 365 admin center | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-actions)：讲激活审批与受众设定、阻止与软删除、移交规则与多 owner 限制
- [Policy templates | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/policy-template)：讲策略模板的组成、激活时套用、适用时机与自定义 Entra 策略的前提
- [Share agents with other users - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-share-bots)：讲共享方式、协作者角色与限制、流程和连接的归属、owner 的共享权限
