---
title: 企业 Agent 最薄可运行路径与统一验收标准
slug: m365-thin-runnable-path
category: Microsoft 365 Copilot 与企业智能体 > 实验与交付资产
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-create
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-enduser-authentication
  - https://learn.microsoft.com/en-us/purview/audit-copilot
  - https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access
  - https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-planning
---

# 企业 Agent 最薄可运行路径与统一验收标准

企业 Agent 的最薄可运行路径，是用一个工具（Agent 调用的外部服务或业务动作）、一个知识源（Agent 检索答案时使用的数据来源）和一组测试用户，跑通从测试到试点的完整链路，再用统一验收表判断它能否进入下一阶段。适合第一次把 Copilot Studio（微软用于构建 Agent 的平台）中的 Agent 推进到小范围试点的项目团队，以及需要统一交付口径的负责人。

## 解决的典型问题

- 试点前如何用同一张表判断 Agent 能否交付：见“验证”下的“统一验收表”。
- 测试通过后哪些结果能算证据，哪些只能标为方法：见“验证”下的“实验标注规则”。
- 上线后出现失败，先排查还是先回滚：见“排错”与“回滚与清理”两节。

## 前提

进入测试前需满足这些条件，用于控制变量数量。

1. 已确定一个最小场景：一个工具、一个知识源、一组测试用户。
2. 组织已启用审计。启用后，Microsoft 自有的 Copilot 与 Copilot Studio 构建的应用会自动生成审计记录，无需额外配置；非 Microsoft 的 AI 应用需要另外启用相关功能。
3. 管理员使用与日常账户分离的专用账户，并对特权管理员启用多因素认证（MFA，登录时要求第二种验证因素）。
4. 已建立至少两个紧急访问（break glass）账户。官方建议它们为仅云端账户、使用无密码认证，并从阻断登录的条件访问（Conditional Access，按条件控制登录的策略）中排除，同时为每次登录配置告警。

## 实施步骤

1. 在 Copilot Studio 中创建测试用 Agent，用测试面板检查主题与节点是否按预期触发。测试面板用于设计阶段检查对话流程，测试对话中发送的问题可用于创建自动化测试集。
2. 为每个工具标明认证方式。工具的认证方式有两种：代理作者身份（Agent author authentication，工具使用 Agent 作者的身份访问服务）与用户身份（User authentication）。用户身份模式下，用户需要在对话中自行完成服务连接，Copilot Studio 不存储凭据。用户身份仅在 Custom Website、Microsoft Teams、Omnichannel（仅实时聊天）与 SharePoint 渠道支持。
3. 为主要路径编写测试集（一组预设问题及对应的预期结果），可手动编写，也可用 CSV 或 TXT 导入。除通用质量外，其他评估方法都需要预期回答或关键词，因此相应用例应写明预期结果。评估方法的选择见[Agent 测试、评测、发布与版本管理](https://docs.lunalight.top/article/m365-agent-test-release)。
4. 以测试身份运行自动化测试。自动化测试使用当前登录用户的身份访问知识源与工具，更换运行身份时需要先注销，再以其他账户登录。
5. 测试结束后立即导出结果。测试结果在 Copilot Studio 中保存 89 天，需要长期留存时应导出为 CSV 文件。
6. 在 Microsoft Purview（微软的数据治理与合规平台）门户的审计功能中检索测试交互。CopilotInteraction 记录 Copilot 交互，包含操作用户、时间、交互位置、资源引用，以及 AgentId（Agent 标识）、AgentName（Agent 名称）等字段。Operation（操作）、RecordType（记录类型）与 Workload（工作负载）可用于筛选。
7. 对定时或后台触发，在发布后的支持渠道中单独验证，不依赖测试面板的结果。
8. 逐项填写统一验收表的证据，并按标注规则为每一项标记“方法”或“已验证”。

## 验证

七项验收标准全部有证据且标为“已验证”时，Agent 才能进入下一阶段。只要有一项仍为“方法”，该 Agent 只能停留在试点前的测试阶段。抽查时可随机选一条测试记录，确认它能在审计中找到，并能对应到测试集中的具体用例。

### 统一验收表

| 验收项 | 通过标准 | 证据要求 |
|---|---|---|
| 身份 | 每个工具的认证方式已标明为代理作者身份或用户身份，并写明选择理由 | 工具认证方式清单，列出测试时实际使用的账户 |
| 数据 | 知识源与工具可访问的数据范围与试点范围一致 | 数据范围清单，附测试集的可见人员名单 |
| 操作 | 会改变业务数据的动作都有确认步骤，取消路径可用 | 对应测试用例的执行记录，含确认与取消两种结果 |
| 权限 | 未获授权的账户无法触发同一动作 | 至少一个无权限账户的拒绝记录 |
| 审计 | 每次测试对话都能在审计中找到对应记录 | 检索条件与导出的 CSV，附 AgentId 对照 |
| 失败处理 | 每类失败都有用户可见的提示、重试方式与责任人 | 失败用例清单，列出触发条件、提示文本与责任人 |
| 回滚 | 能恢复到上一个已验证版本，并重跑测试集 | 回滚操作记录与回滚后的测试结果 |

### 实验标注规则

在测试租户中留下真实运行记录之前，实验只能标为“方法”。标注规则如下。

| 标注 | 使用条件 | 可写内容 |
|---|---|---|
| 方法 | 尚无真实运行记录 | 步骤、通过标准、预期证据 |
| 已验证 | 有真实运行记录，且证据文件可查 | 实际结果、运行日期、运行身份、证据位置 |

“已验证”只覆盖已经运行过的验收项，不能外推到整个 Agent。

## 排错

- **测试面板通过，发布渠道失败。** 测试面板不完全复现已发布渠道的行为，定时或后台触发可能不触发，或不显示后续消息。按实施步骤第 7 步，在 Teams 等支持渠道中重新测试，并把结果补入证据表。
- **用户身份工具显示 Connection failed。** 对话卡片会显示该提示与 Try again 选项。令牌过期或被撤销后需要重新连接，用户可在连接管理页面刷新或撤销授权。
- **Teams 中认证始终失败。** 先检查是否配置了单点登录（SSO），未配置时认证会一直失败。
- **审计中找不到测试记录。** 先确认组织已启用审计，再按实施步骤第 6 步的字段检索。
- **审计记录缺少模型信息。** 官方对 Auto 模型（自动选择模型的选项）的说明针对 Microsoft Copilot 与 Copilot Chat，部分请求的记录可能不含模型提供方与模型名。若测试记录出现同样情况，应在证据中注明。
- **找不到历史测试结果。** 先确认是否超过 Copilot Studio 中 89 天的保存期。需要长期留存的结果应按实施步骤第 5 步导出为 CSV。

## 回滚与清理

- 回滚要回到上一个已验证版本，回退后重跑测试集并记录结果。版本回退的具体方式取决于团队采用的开发与发布流程。
- 测试集与会话快照可能含敏感信息。快照为 zip 格式，包含诊断信息与 Agent 内容；生成的用例也可能包含连接账户可访问的敏感数据。两者都应限定在授权范围内保存。有 Agent 访问权限的制作者（maker）都可查看关联的测试集，应清点这些人员。
- 不再使用的用户身份连接应在连接管理页面撤销授权。
- 紧急访问账户每次使用后都要复盘，并保留 Microsoft Entra（身份与访问管理服务）及相关工作负载的日志。

## 限制

- 具体能力与状态以官方页面为准，包括测试面板的行为、评估方法与认证方式的支持范围，以及审计记录能否按测试账户筛出，可参考 [Test your agent - Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot) 与 [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot)。
- 统一验收表中的通过标准与证据要求是建议值，不属于官方规定，应结合团队自身的合规要求调整。

## 相关页面

- [Agent 测试、评测、发布与版本管理](https://docs.lunalight.top/article/m365-agent-test-release)：测试方法与评估指标的详细说明。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：统一验收表中“身份”项的详细做法。
- [数据边界与权限验证方法：测试用例与判定](https://docs.lunalight.top/article/m365-permission-verification)：统一验收表中“权限”项的测试用例写法。
- [Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：统一验收表中“审计”项的证据字段。
- [Agent 调用业务动作：确认、重试、超时、权限与 M365 控制点](https://docs.lunalight.top/article/m365-agent-actions)：统一验收表中“操作”项的确认与重试设计。
- [Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident)：失败升级为事件时的处置步骤。
- [Microsoft 365 Copilot 交付检查清单](https://docs.lunalight.top/article/m365-delivery-checklist)：交付前的总检查项。

## 参考来源

- [Test your agent - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot)：讲测试面板、会话快照与定时触发的验证方式
- [Create a single response test set - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-create)：讲测试集的导入方式、评估方法、运行身份、结果保存与敏感数据提示
- [Configure user authentication for tools - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-enduser-authentication)：讲工具的两种认证方式、连接失败与重新连接、支持的渠道
- [Audit logs for Copilot and AI applications | Microsoft Learn](https://learn.microsoft.com/en-us/purview/audit-copilot)：讲审计的默认生成方式、CopilotInteraction 字段与筛选方式
- [Manage emergency access admin accounts - Microsoft Entra ID | Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)：讲紧急访问账户的配置、告警与使用后复盘
- [Secure access practices for administrators in Microsoft Entra ID - Microsoft Entra ID | Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-planning)：讲管理员专用账户与 MFA 要求
