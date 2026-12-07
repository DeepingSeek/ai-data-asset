---
title: Copilot 与 Agent 的审计证据清单
slug: m365-audit-evidence
category: Microsoft 365 Copilot 与企业智能体 > 安全、合规与治理
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/purview/audit-copilot
  - https://learn.microsoft.com/en-us/purview/audit-solutions-overview
  - https://learn.microsoft.com/en-us/purview/audit-log-retention-policies
  - https://learn.microsoft.com/en-us/purview/retention-policies-copilot
  - https://learn.microsoft.com/en-us/purview/ai-microsoft-purview
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy
---

# Copilot 与 Agent 的审计证据清单

取证时先查审计日志（记录用户与服务活动的日志），确认时间、用户、宿主应用和访问的资源，提示与回复正文则需用 eDiscovery（电子取证，按条件检索并导出邮箱内容的功能）取回。组织具备相应订阅时，标准审计（Audit (Standard)，基础审计方案）默认开启，Microsoft Copilot 的交互自动记入其中，无需额外设置。读者是负责安全、合规与内审的人员，他们需要确认某次 Copilot 或 Agent（智能体，可调用数据与业务动作）操作是否发生，以及留下了哪些证据。

## 解决的典型问题

- 某次交互或访问留下了哪些记录：见“证据清单”。
- 正文怎样取回，记录保留多久：见“保留期与取证”。
- 读取字段时容易误判的地方：见“字段口径与注意事项”。

## 证据清单

| 场景 | 留下的证据 | 字段或操作名 | 注意 |
|---|---|---|---|
| 交互（用户向 Copilot 提问） | Microsoft Copilot 记录为 CopilotInteraction；非 Microsoft AI 应用为 AIAppInteraction 或 ConnectedAIAppInteraction | 用户、时间、AppHost、Messages | 正文不在此记录中 |
| 检索（Copilot 读取文件或站点作为依据） | 交互记录中的 AccessedResources | 资源 ID、站点 URL、名称、敏感度标签 ID、动作、成功或失败 | 交互数据中保存对依据内容的引用 |
| 工具调用（如网页搜索） | 同一交互记录中的插件标识 | AISystemPlugin.Id，网页搜索为 BingWebSearch | 需已启用网页搜索 |
| 发布（插件或提示手册上线） | 管理员操作记录 | CreatePlugin、EnablePromptBook | 删除插件另记为 DeletePlugin |
| 管理员操作（租户设置变更等） | 管理员操作记录 | UpdateTenantSettings | 由租户管理员执行 |

以上操作均可在 Purview 门户的 Audit 页面按 Operation、RecordType 或 Workload 过滤查询。非 Microsoft AI 应用的交互（AIAppInteraction 或 ConnectedAIAppInteraction）不包含在企业订阅中，需另行启用相应功能，记录保留 180 天。

## 保留期与取证

### 保留期

| 记录 | 默认保留 | 调整方式 | 注意 |
|---|---|---|---|
| 标准审计（Audit (Standard)）记录 | 180 天 | 无需额外设置 | 组织有相应订阅时默认启用 |
| 高级审计（Audit (Premium)，可设保留策略）默认策略中的 Exchange、SharePoint、OneDrive、Entra 记录 | 1 年 | 默认策略不可编辑 | 仅适用于具备相应高级许可的用户；其他用户与来宾用户为 180 天 |
| 非用户实体记录（服务主体、系统事件、应用活动） | 固定 1 年 | 自定义策略不能改变 | 服务主体指应用或服务在租户中的身份 |
| Copilot 交互记录 | 180 天 | 可用自定义策略调整，许可条件参见“保留期”小节的规则 | 默认的 1 年列表不含 Copilot，因此按通用规则为 180 天 |
| 提示与回复副本（Copilot 保留策略位置） | 取决于是否配置保留策略 | 保留策略可自动保留或删除 | 副本在用户邮箱的隐藏文件夹中 |

- 自定义策略优先于默认策略，优先级数字越小，优先级越高。
- 自定义策略可按记录类型或活动设置 7 天至 7 年的保留期。7 天与 30 天需具备高级许可；3 年、5 年、7 年需高级许可加长期保留附加许可，10 年需长期保留附加许可。
- 超过 180 天的保留要求生成记录的用户具备相应许可级别；不具备时，适用优先级最高的其他适用策略。
- 保留期在记录进入审计管道时确定，之后修改许可或策略不影响已写入的记录。
- 新建保留策略时，Copilot 位置已与 Teams 聊天分开，分为 Microsoft Copilot experiences、Enterprise AI apps 与 Other AI apps。
- 多个策略或 hold（暂停删除的保留设置）同时适用时，保留时间最长者生效。

### 取证方式

| 方式 | 适用 | 注意 |
|---|---|---|
| Purview 门户的 Audit 页面 | 按 Operation、RecordType 或 Workload 查找交互与管理员记录 | 按应用身份筛选的做法见字段口径 |
| Search-UnifiedAuditLog 命令或 Audit Search Graph API | 脚本化查询审计记录 | 适合在脚本中批量查询 |
| Office 365 Management Activity API | 导出到 SIEM（安全信息与事件管理系统） | 可保留长于默认 180 天的数据 |
| eDiscovery 案件 | 取回提示与回复正文 | 数据源选目标用户的邮箱，条件为 Type > Contains any of > Copilot activity；结果可导出或加入审阅集 |
| Purview 中的 Copilot 存储数据 | 管理员用 Content search（内容搜索）查看提示、回复与引用 | Teams 中的 Copilot 聊天可用 Teams 导出 API 读取 |

取证时建议按这个顺序操作：先确认保留策略与 hold 状态，再建案搜索，最后导出或加入审阅集。hold 会暂停永久删除，因此要先确认它的状态。

用户在 My Account 中删除 Copilot 活动历史后，提示与回复会从应用视图中移除，但副本可能仍保存在 SubstrateHolds（系统暂存位置）中。应用中显示的内容不能反映真实保留状态，应以 eDiscovery 的结果为准。

副本的永久删除定时任务通常需 1 至 7 天运行，消息在 SubstrateHolds 中至少保留 1 天后才可被永久删除。即使保留删除设置为 1 天，从进入 SubstrateHolds 到永久删除也可能约需 16 天，期间仍可被 eDiscovery 检索。

其他保留策略、Litigation Hold（诉讼保留，暂停永久删除的设置）或 eDiscovery hold 都会暂停永久删除。离职用户的 Copilot 消息保存在非活动邮箱中，仍受保留策略与 eDiscovery 约束。

## 字段口径与注意事项

| 字段或标识 | 口径 | 注意 |
|---|---|---|
| RecordType、Operation | Microsoft Copilot 交互为 CopilotInteraction；非 Microsoft AI 应用为 AIAppInteraction 或 ConnectedAIAppInteraction | 检索时需分别按类型查询 |
| AppHost | 发起交互的宿主应用，如 Word 或 Teams | 无 |
| Messages | 消息 ID、isPrompt 标记（区分是否为提示）、JailbreakDetected 标记（是否检测到越狱） | 不含提示或回复正文 |
| AccessedResources | 资源 ID、站点 URL、名称、敏感度标签 ID、动作（read、create、modify）、成功或失败 | 标签以 ID 记录 |
| AISystemPlugin.Id | 值为 BingWebSearch 时表示网页搜索 | 需已启用网页搜索 |
| ModelTransparencyDetails | 含模型提供方（ModelProvider）与模型名称（ModelName） | 选择 Auto（自动选择模型）时部分请求可能没有这些信息 |
| AppIdentity | 应用标识字段 | 筛选需先导出，再离线处理 |

## 限制

- 具体能力与状态以官方页面为准，见 [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot)。
- 未涉及 Copilot Studio 与 Microsoft 365 Agent 的工具调用和发布记录，也未说明查看审计日志的角色与导出上限。
- 官方各页对审计记录是否含正文的描述不一致，取证前应先在样例记录中确认 Messages 字段。

## 相关页面

- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：说明运行期的审计、数据丢失防护（DLP）与保留配置，可与证据清单对照阅读。
- [管理中心职责边界](https://docs.lunalight.top/article/m365-control-plane-boundary)：区分 M365、Power Platform、Entra、Purview 与 Defender 的职责，取证前先确定由哪个管理中心提供记录。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：说明 Agent 的身份来源，便于把服务主体记录与具体 Agent 对应。
- [Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident)：事件发生后，按该页步骤调取上表列出的证据。
- [客户安全问卷的答题口径与证据对照](https://docs.lunalight.top/article/m365-security-questionnaire)：把证据清单中的各项对应到问卷条目。

## 参考来源

- [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot)：说明 CopilotInteraction 等记录类型、各字段含义、管理员操作名与检索方式
- [Learn about auditing solutions in Microsoft Purview](https://learn.microsoft.com/en-us/purview/audit-solutions-overview)：介绍标准与高级审计的默认保留期、非用户实体记录的保留，以及访问审计数据的途径
- [Manage audit log retention policies](https://learn.microsoft.com/en-us/purview/audit-log-retention-policies)：列出默认策略与自定义策略的保留时长、许可条件和优先级规则
- [Learn about retention for Copilot and AI apps](https://learn.microsoft.com/en-us/purview/retention-policies-copilot)：涵盖提示与回复副本的位置、删除时效、hold 的影响，以及离职用户的处理
- [Microsoft Purview data security and compliance protections for Microsoft 365 Copilot and other generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)：介绍 eDiscovery 的取证步骤，以及多个策略并存时的保留规则
- [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)：说明交互存储数据的内容、管理员查看方式、用户删除活动历史，以及 Teams 导出 API
