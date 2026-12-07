---
title: Microsoft 365 Copilot 交付检查清单
slug: m365-delivery-checklist
category: Microsoft 365 Copilot 与企业智能体 > 实验与交付资产
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/about-admin-roles
  - https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/assign-admin-roles
  - https://learn.microsoft.com/en-us/purview/audit-copilot
  - https://learn.microsoft.com/en-us/copilot/adopt/enablement-resources
  - https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance
  - https://learn.microsoft.com/en-us/microsoft-365/admin/manage/message-center
---

# Microsoft 365 Copilot 交付检查清单

Microsoft 365 Copilot 交付验收需要确认四组移交项：管理员角色与许可、审计配置、回滚证据和责任人，每一项都要有责任人与签收记录。适合：负责把 Copilot 交给运维、安全和业务方的交付负责人，以及需要定期复核租户配置的管理员。

## 解决的典型问题

- 管理员角色与许可证如何移交，并留下可查验的记录：见[管理员角色与许可](#管理员角色与许可)。
- 审计日志是否已经覆盖 Copilot 交互：见[审计配置](#审计配置)。
- 产品更新后哪些配置需要复核：见[产品更新后的变更复核](#产品更新后的变更复核)。

## 验收移交清单

移交清单分为四组：管理员角色与许可、审计配置、回滚证据和责任人。

### 管理员角色与许可

管理中心（Microsoft 365 admin center，微软 365 的统一管理入口）的角色在 Role assignments 中分配，按业务职能划分，[角色说明](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/about-admin-roles)列出了各角色的职责。官方建议全局管理员尽量少，并按最小权限原则（只授予完成工作所需的权限）选择更窄的角色。购买 Microsoft 365 商业版订阅的人默认是全局管理员，移交时应确认该名单已收窄（[分配管理员角色](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/assign-admin-roles)）。

| 角色 | 负责的事项 | 移交时检查 |
|---|---|---|
| AI Administrator | 管理 Microsoft Copilot、Copilot 代理及相关服务健康信息，不管理人工用户的许可证与登录会话 | 名单已导出，并指定接管人 |
| License Administrator | 分配和移除许可证 | 每笔分配可对应到操作人 |
| User Administrator、Password Administrator | User Administrator 负责创建、禁用用户等，Password Administrator 负责为用户重置密码 | 与 Copilot 试点团队分开持有 |
| Privileged Authentication Administrator | 官方建议至少保留一名，以防全局管理员被锁定 | 人选已确定并记录 |
| Global Administrator | 覆盖范围最大的管理员角色，对组织设置和大部分数据有几乎无限的访问权限 | 数量与名单已记录 |

官方建议对所有用户启用 MFA（多重身份验证，登录时需要第二种验证方式），管理员尤其需要。管理员清单可以通过 Export admin list 导出为 CSV，作为移交时的名单留存。

许可证分配与部分 Copilot 功能配置通过管理中心的 [Setup guide](https://learn.microsoft.com/en-us/copilot/adopt/enablement-resources) 完成，该指南是 Copilot 启用流程的配置入口。每一笔许可分配都应能对应到具体操作人。

### 审计配置

审计日志记录谁在何时做了什么操作。若组织已启用审计，Copilot 用户交互与管理员活动会自动生成审计日志，无需额外配置即可支持 Copilot 审计（[Copilot 与 AI 应用的审计日志说明](https://learn.microsoft.com/en-us/purview/audit-copilot)）。

| 检查项 | 官方说明的内容 | 证据 |
|---|---|---|
| 审计开关 | 启用后，Copilot 交互与管理员活动自动记录 | 开关状态的截图或配置导出 |
| 日志内容 | 记录交互用户、发生时间和地点，以及 Copilot 访问过的文件或站点等资源 | 抽样的一条记录 |
| 管理员设置 | 对 Copilot 设置、插件、提示库和工作区的管理操作也会产生日志 | 变更单与日志对应 |
| 检索条件 | 在 Microsoft Purview（微软的合规与数据治理平台）门户的 Audit 中可按多个属性筛选 | 交付时保存的检索条件 |

审计证据的完整清单见[审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)，上表只保留移交时需要核对的项目。

### 回滚证据

回滚前后的状态要留下可比对的记录。Microsoft 的[部署蓝图](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance)建议管理员识别高风险站点与文件，必要时临时限制访问，并持续执行防护设置。

| 回滚对象 | 需要留下的证据 |
|---|---|
| 许可分配 | 回收前后的分配名单导出 |
| 访问范围 | 站点或文档库的访问调整记录 |
| 高风险站点 | 临时限制访问的开始与解除记录 |
| 管理员设置 | 审计日志中对应的设置变更记录 |

### 责任人与签收

每个移交项都要指定责任人，并留下签收记录，写明移交日期、接收人和证据位置。

| 移交项 | 责任人 | 签收记录 |
|---|---|---|
| 管理员角色名单 | 管理员清单负责人 | 导出清单与签收日期 |
| 许可分配 | 许可分配人 | 分配记录与业务负责人确认 |
| 审计配置 | 安全或合规负责人 | 审计开关状态与检索条件 |
| 回滚证据 | 运维负责人 | 回滚记录与触发条件 |
| 业务场景 | 业务负责人 | 验收用例与使用规范确认 |

缺少其中任何一项，移交都不算完成。

## 产品更新后的变更复核

消息中心（Message center）位于管理中心的 Health 下，用于跟踪功能更新、变更与需要采取的行动（[消息中心说明](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/message-center)）。公告分为 Prevent or fix issues、Plan for change、Stay informed 三类，较新的公告标注 High、Medium 或 Low 相关性等级。需要采取行动的重大更新（Major update）通常至少提前 30 天通知，并在公告中标注。

复核时按公告类型处理，只记录公告标题、类型和复核结论。

| 公告类型或信号 | 复核动作 | 责任人 |
|---|---|---|
| Prevent or fix issues | 确认是否影响已移交的许可、角色或审计设置，并建立任务 | 运维负责人 |
| Plan for change | 评估对试点范围、培训和使用规范的影响 | 交付负责人 |
| Stay informed | 保存公告，确认无需动作 | 管理员 |
| Major update | 在生效前完成复核 | 交付负责人 |
| Scheduled、Rolling out、Launched | 对照当前配置，确认审计与权限设置仍符合移交记录 | 审计负责人 |

公告可以同步为 Microsoft Planner（微软的任务管理工具）中的任务，便于跟踪到期处理。部分管理员角色（如 Compliance administrator、Reports reader）无法访问消息中心，复核人需要时可分配 Message center reader 角色。

## 与准备清单的分工

| 页面 | 管什么 | 不管什么 |
|---|---|---|
| [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist) | 决定用户和数据能否进入试点 | 试点后的移交与更新复核 |
| 交付检查清单 | 试点后的管理员角色、许可、审计、回滚与责任人移交 | 是否进入试点的判断 |

交付方法与阶段模板见 Azure AI 站的 FDE（前线部署工程师）交付模板。检查项只覆盖 Microsoft 365 Copilot。

## 限制

- 签收字段、回滚步骤、复核周期和责任人分工是建议做法，官方资料未规定，应结合组织的治理要求调整。
- 许可分配步骤与 Copilot 功能的具体能力与状态以官方页面为准（[Microsoft Copilot adoption and onboarding guide for IT admins](https://learn.microsoft.com/en-us/copilot/adopt/enablement-resources)）。
- 审计日志的保留期限、字段与检索细节，具体能力与状态以官方页面为准（[Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot)）。

## 相关页面

- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：试点前的技术准备，是本页的前置步骤。
- [管理中心职责边界](https://docs.lunalight.top/article/m365-control-plane-boundary)：M365、Power Platform、Entra、Purview、Defender 各自的管理范围，用于确认移交对象。
- [审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：Copilot 与 Agent 的完整审计证据项。
- [Agent 生命周期治理](https://docs.lunalight.top/article/m365-agent-lifecycle)：Agent 的注册、清单与责任人规则，可补充责任人表。
- [上线后问题分流与升级](https://docs.lunalight.top/article/m365-support-triage)：移交后问题的分流路径。
- [试点设计](https://docs.lunalight.top/article/m365-pilot-design)：退出条件与 Go/No-Go（继续或暂停的判断），可作为验收前的对照依据。
- [企业 Agent 最薄可运行路径](https://docs.lunalight.top/article/m365-thin-runnable-path)：同目录的交付资产页，包含统一验收标准。

## 参考来源

- [About administrator roles in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/about-admin-roles)：讲管理员角色分工、AI Administrator 的职责范围，以及 MFA 与 Privileged Authentication Administrator 的建议
- [Assign admin roles in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/assign-admin-roles)：讲角色分配入口、管理员清单导出与全局管理员数量建议
- [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot)：讲 Copilot 审计日志的生成、字段与检索方式
- [Microsoft Copilot adoption and onboarding guide for IT admins](https://learn.microsoft.com/en-us/copilot/adopt/enablement-resources)：讲启用流程与 Setup guide 入口
- [Secure & Governed Data Foundation for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance)：讲过度共享、防护栏与临时限制访问的建议
- [Prepare for Microsoft 365 updates with Message center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/message-center)：讲公告分类、相关性等级、发布状态与 Planner 同步
