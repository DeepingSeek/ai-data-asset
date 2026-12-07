---
title: Agent 事件处置：M365 特有步骤
slug: m365-agent-incident
category: Microsoft 365 Copilot 与企业智能体 > 安全、合规与治理
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/purview/audit-copilot
  - https://learn.microsoft.com/en-us/purview/audit-solutions-overview
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention
  - https://learn.microsoft.com/en-us/plugins/govern-plugins
  - https://learn.microsoft.com/en-us/plugins/manage
---

# Agent 事件处置：M365 特有步骤

发现 Agent 越权访问数据、泄露内容或行为异常时，管理员应先在 Microsoft 365 管理中心和 Power Platform 管理中心（微软的低代码应用平台）阻止该 Agent 继续被使用，再用 Microsoft Purview（微软的数据治理与合规服务）的审计记录确定影响范围。通用流程见 Azure AI 站的事件处置页，这里只写 Microsoft 365 特有的步骤。适合：负责 Copilot 与 Agent 运维的 Microsoft 365 管理员，以及需要与安全团队共同处置的人员。

## 解决的典型问题

- 事件分几级，何时必须立即阻止：参考“事件分级与触发条件”。
- 各类 Agent 从哪个入口阻止、撤回或下线：参考“处置步骤”。
- 审计记录保留哪些、保留多久，处置生效如何确认：分别参考“取证”和“验证”。

## 事件分级与触发条件

下表的分级用于判断处置的先后次序。一级事件无需等取证全部结束，即可先行阻止。

| 级别 | 触发条件 | 首要动作 |
|---|---|---|
| 一级 | Agent 把敏感内容展示或发送给未授权用户，或访问了授权范围之外的站点、库与文件 | 立即阻止，保全审计记录，通知安全团队 |
| 二级 | Agent 返回内容异常、超出设计范围，但尚未确认数据已外发 | 缩小用户范围，取证后决定是否阻止 |
| 三级 | 连接器、权限或插件配置异常，暂未观察到数据影响 | 记录问题，修正配置，复查 |

## 前提

- 操作者具备 Microsoft 365 管理中心的管理权限。租户管理员或环境管理员在 Power Platform 管理中心配置 Copilot Studio（微软用于构建和发布 agent 的平台）的数据策略，即 DLP（数据丢失防护规则）。
- 已确认 Agent 的类型：属于某个插件包（插件包是可安装到租户的插件单元，可包含 Agent），是独立 Agent，还是 Copilot Studio agent。
- 组织启用审计后，Copilot 的用户交互与管理员操作即自动记录，无需额外配置步骤。
- 能从 Agent 的登记信息中找到责任人，登记方式见 [Agent 注册、清单、责任人与生命周期治理](https://docs.lunalight.top/article/m365-agent-lifecycle)。

## 处置步骤

1. **定级并记录。** 按上表定级，记录发现时间、Agent 名称、责任人与触发来源。二级及以上事件在改动配置前，先保留当前的配置与用户范围截图。
2. **按 Agent 类型阻止或限制。**
   - 插件包中的 Agent：在 Microsoft 365 管理中心的 Agents > Tools 中把插件包设为 Block（阻止）。阻止包含该 Agent 的插件，会同时阻止该 Agent。
   - 只需收回部分用户的访问：调整插件的用户范围（Users）。修改用户范围、阻止与卸载是三种不同操作，按需选择。
   - 独立 Agent：单个 Agent 的生命周期与可用性操作位于 Agents > All agents > Registry。它和插件的审批队列（Agents > Tools > Requests）是两个入口。
   - Copilot Studio agent：在 Power Platform 管理中心为对应环境配置数据策略，把相关连接器设为 Block。这样即可阻止 agent 使用 HTTP 请求、Power Platform 连接器作为工具，或阻止发布到指定渠道，如 Microsoft Teams 与 M365 渠道。数据策略实时生效，调整前应先通知使用者。
3. **导出审计记录。** 在删除或移除 Agent 之前，先按下一节的方法导出相关记录，避免移除后难以追溯。
4. **清理依赖。** 阻止插件包不会自动撤销远端服务的凭据或同意，也不影响其他插件共用的 MCP 服务器（Model Context Protocol 服务器，向 Agent 提供工具的远端服务）或连接器，需分别处理。管理员在管理中心完成移除操作，连接与服务的依赖则需到各自所属的产品中清理。
5. **验证并通知。** 按“验证”一节确认效果，再按“通知、恢复与复盘”一节通知相关人员。

## 取证：审计记录与保留期

Copilot 的交互与管理员操作都会进入 Purview 审计。在 Microsoft Purview 门户的审计搜索中，可按活动名称、RecordType 或 Workload 筛选。

| 审计记录 | 可用于确认 | 保留期限 |
|---|---|---|
| 活动名称为 CopilotInteraction 的交互记录 | 用户、时间、交互所在应用（AppHost），以及 Copilot 访问过的文件与站点（AccessedResources） | 因审计方案而异，见“限制” |
| 含 AgentId、AgentName、AgentVersion 的记录 | 被调用的是哪个 Agent，以及哪个版本 | 同上 |
| UpdateTenantSettings、CreatePlugin、DeletePlugin 等管理员操作 | 追查配置变更与插件增删 | 同上 |
| 服务主体、系统事件与应用活动等非用户实体的记录 | 非用户实体发起的活动 | 固定期限，不可配置，自定义保留策略不适用 |

需要按 AppIdentity 等属性过滤时，先导出结果再离线筛选。Search-UnifiedAuditLog 命令、Audit Search Graph API 与 Office 365 Management Activity API 也可用于检索与导出记录。其中 Management Activity API 可把数据导入 SIEM（安全信息与事件管理系统，用于集中分析日志），以超出默认期限保存。

超出标准保留期需要对应的审计许可证（见“限制”）。保留策略要在事件发生前配好，并列入日常检查项。

## 验证

判定标准：阻止、撤回或下线后，测试用户在新会话中无法调用该 Agent，且处置记录完整。

1. 选一个允许使用该 Agent 的测试用户，和一个不允许使用的测试用户，各开新会话测试访问效果。
2. 确认不允许的用户无法调用该 Agent。受限插件仍可被发现，用户可以申请访问，因此以能否调用为准。
3. 对 Copilot Studio agent，确认违反策略的 agent 发布按钮不可用，并可在 Channels 页面下载违规明细留存。
4. 记录已应用的控制、例外、剩余依赖与负责人。

## 排错

- **插件已阻止，但 Agent 仍可调用**：先在新会话中重测，排除旧会话的影响。再检查是否有其他插件或连接器共用同一 MCP 服务器，因为阻止插件不影响这些共用依赖。
- **远端服务的凭据仍然有效**：阻止插件不会撤销远端服务的凭据或同意，需到对应服务中单独撤销。
- **数据策略阻止连接器后，部分 MCP 工具也被阻止**：把 Power Platform 连接器设为“作为工具使用”的 Block 后，已连接 MCP 服务器中依赖这些连接器的工具同样会被阻止。排查时需一并检查这些工具。
- **审计搜索找不到目标记录**：确认筛选条件是否为活动名称、RecordType 或 Workload。按 AppIdentity 过滤需导出后离线处理。
- **只想限制单个 MCP 工具**：单个 MCP 工具的控制仅适用于已在 Agent 365（微软用于注册与管理 Agent 和 MCP 服务器的服务）中注册且支持工具发现的 MCP 服务器，不能对插件包内的单个 skill 单独阻止。

## 通知、恢复与复盘

- **通知**：一级事件立即通知安全团队、Agent 责任人，以及受影响数据的内容责任人（参见 [数据盘点与内容责任人清单](https://docs.lunalight.top/article/m365-data-inventory)）。二级事件通知 Agent 责任人与 Microsoft 365 管理员。
- **恢复**：确认依赖已清理且验证通过，并由负责人确认后再恢复。恢复时先放开测试用户，再逐步扩大用户范围。
- **复盘**：记录时间线、触发原因、已应用的控制、例外、剩余依赖与负责人。把结论更新到 Agent 的登记信息中，并检查 [敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline) 是否需要调整。

## 回滚或清理

- **误阻止**：若只需限制部分用户，优先调整用户范围（Users），保留插件以便之后放开。
- **误阻止 Copilot Studio 连接器**：恢复相关连接器前，应先通知使用者，再撤销数据策略中的 Block 设置。
- **收尾**：确认不再使用的插件包已卸载，远端凭据、同意与共用连接已分别处理，并记录责任人。

## 限制

- 独立 Agent 的阻止与停用、已发布 Copilot Studio agent 的下线，以及已生成内容与已共享文件的撤回，都未给出具体步骤。单个 MCP 工具控制的推出范围也可能变化。具体能力与状态以官方页面为准：[Govern access, tools, and connections for plugins and agents](https://learn.microsoft.com/en-us/plugins/manage)。
- Copilot 记录的保留期限、超出标准期限所需的许可证与保留策略的适用范围，请查阅官方页面：[Learn about auditing solutions in Microsoft Purview](https://learn.microsoft.com/en-us/purview/audit-solutions-overview)。
- 事件分级、验收口径、通知与复盘流程不是官方标准，可按团队的响应规程调整。

## 相关页面

- [Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：事件后需要保留并提交的证据项目。
- [Agent 注册、清单、责任人与生命周期治理](https://docs.lunalight.top/article/m365-agent-lifecycle)：Agent 登记与责任人信息，复盘结论回写到这里。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：审计与数据保护的配置入口。
- [管理中心职责边界：M365、Power Platform、Entra、Purview、Defender](https://docs.lunalight.top/article/m365-control-plane-boundary)：处置时各管理入口的分工。
- [上线后问题分流与升级：权限、许可、数据、连接器与事件](https://docs.lunalight.top/article/m365-support-triage)：事件之外的日常问题如何分流。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：复盘时检查 Agent 权限是否过宽。

## 参考来源

- [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot)：Copilot 交互与管理员操作的审计记录、字段与搜索方式
- [Learn about auditing solutions in Microsoft Purview](https://learn.microsoft.com/en-us/purview/audit-solutions-overview)：Audit (Standard) 与 Premium 的保留期、长期保留的前提与导出途径
- [Configure data policies for agents - Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)：Copilot Studio 数据策略的连接器与渠道阻断，以及违规发布的表现
- [Make plugins and agents available and govern access](https://learn.microsoft.com/en-us/plugins/govern-plugins)：插件包的 Block 与卸载，阻止包含 Agent 的插件的影响，依赖清理的分工
- [Govern access, tools, and connections for plugins and agents](https://learn.microsoft.com/en-us/plugins/manage)：修改用户范围、阻止与卸载的区别，阻止后的遗留依赖，MCP 工具控制范围，测试方法
