---
title: Microsoft 365 Copilot 技术准备检查清单
slug: m365-readiness-checklist
category: Microsoft 365 Copilot 与企业智能体 > 租户与数据准备
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance
  - https://learn.microsoft.com/en-us/purview/ai-microsoft-purview
  - https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/about-admin-roles
  - https://learn.microsoft.com/en-us/microsoft-365-apps/updates/overview-update-channels
---

# Microsoft 365 Copilot 技术准备检查清单

上线 Microsoft 365 Copilot 前，逐项确认九个领域的技术前提：租户与许可证前提、身份（Entra）、SharePoint 与 OneDrive、敏感度标签、数据防护与保留、审计、网络与访问、Microsoft 365 Apps 更新通道和管理员角色。为每个领域指定责任角色，并通过官方入口确认结果。

适合：租户管理员、安全与合规团队和项目负责人。上线前，他们用本清单分配责任人并逐项确认。

## 解决的典型问题

- 哪些用户具备使用条件，参见“检查清单”中的“租户与许可证前提”和“身份（Entra）”。
- 共享与标签设置如何影响 Copilot 可见的内容，参见“SharePoint 与 OneDrive”和“敏感度标签”。
- 上线前谁负责哪一项，看表格的“责任角色”列和“管理员角色”领域。

## 检查清单

Microsoft Entra 是承载工作或学校账户的身份服务。tenant restrictions v2 是租户层面的访问控制设置，可用于控制用户通过个人 Microsoft 账户访问的入口。Copilot 的访问范围由用户权限决定。许可层级不同，组织数据访问与 Office 应用内的体验也各不相同。

SharePoint Advanced Management（SAM）随 Microsoft Copilot 许可证提供。它在识别与整改过度共享时的用法见[SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)。Copilot License Details 是诊断工具，用于检查单个用户账户是否满足 Copilot 功能的许可证要求。Microsoft Copilot Chat 对符合条件的用户不需要 Copilot 许可证。

敏感度标签用于标记内容的敏感级别，带标签的内容会在 Office 应用中显示标签名。VIEW 与 EXTRACT 是加密内容的查看与提取权限，缺少任一项时加密内容不会被返回。Microsoft Purview 是数据防护、保留与审计所依托的数据安全与合规平台。

数据丢失防护（DLP）用于识别并保护金融、健康、知识产权等敏感内容。Endpoint DLP 是作用于终端的 DLP 策略，仅适用于已接入 Microsoft Purview 的 Windows 设备，且站点需通过浏览器访问。保留策略可自动保留或删除用户的提示词与回复。

统一审计日志记录 Copilot 交互，但不含提示词与回复正文；正文需用 eDiscovery 检索。eDiscovery 是按条件检索企业内容的电子取证功能，可按 Copilot 活动搜索。WebSocket（WSS）是保持双向长连接的通信协议。

更新通道是桌面应用接收更新的节奏设置，按设备配置。Monthly Enterprise Channel 是 Microsoft 365 Apps 的月度企业更新通道。

AI Administrator 是管理 Copilot 与 AI 相关设置的管理员角色，不管理用户许可证和登录会话。Copilot controls 是管理网页搜索策略、代理创建与使用、Copilot Chat 固定位置等设置的入口。多因素认证（MFA）要求用户在密码之外再完成一种验证。

| 领域 | 检查项 | 检查方法 | 责任角色 | 官方入口 |
|---|---|---|---|---|
| 租户与许可证前提 | 基础订阅满足官方要求，使用许可功能的用户已分配 Microsoft Copilot 许可证 | 对照要求检查订阅，用 Copilot License Details 诊断单个账户 | 许可证管理员 | [Copilot 要求](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements) |
| 租户与许可证前提 | 依赖邮箱的体验需要 Exchange Online 邮箱 | 检查目标用户邮箱，组邮箱不适用 Microsoft Copilot | Exchange 管理员 | [Copilot 要求](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements) |
| 租户与许可证前提 | 许可层级与预期功能一致 | 对照概述中的功能差异，逐项确认组织数据访问与 Office 应用内体验 | 项目负责人 | [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) |
| 身份（Entra） | 用户使用 Microsoft Entra 工作或学校账户登录 | 确认目标用户账户来源为租户 | 身份管理员 | [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) |
| 身份（Entra） | 个人 Microsoft 账户入口受控 | 用 tenant restrictions v2 控制个人账户，不直接阻断 `copilot.cloud.microsoft` | 身份管理员 | [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) |
| SharePoint 与 OneDrive | 高风险站点与文件已识别（官方建议项，非强制前提） | 按[过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)的步骤识别宽泛访问并逐站整改 | SharePoint 管理员 | [安全治理蓝图](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance) |
| SharePoint 与 OneDrive | 目标用户已开通 OneDrive 账户 | 部分功能需要，确认开通情况 | SharePoint 管理员 | [Copilot 要求](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements) |
| 敏感度标签 | SharePoint 与 OneDrive 已启用敏感度标签 | 检查两项服务的标签设置；未启用时，加密文件仅限 Windows 上 Office 应用中正在使用的数据 | 信息保护管理员 | [Purview 数据保护](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview) |
| 敏感度标签 | 加密内容的使用者同时具备 VIEW 与 EXTRACT 权限 | 检查加密内容的权限分配，缺任一项时内容不会被返回 | 信息保护管理员 | [Purview 数据保护](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview) |
| 数据防护与保留 | Endpoint DLP 策略约束粘贴到第三方生成式 AI 网站的敏感信息 | 在已接入 Microsoft Purview 的 Windows 设备上确认警告或阻止模式的范围 | 合规负责人 | [Purview 数据保护](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview) |
| 数据防护与保留 | 保留策略覆盖提示词与回复 | 检查策略范围，多策略冲突时按保留原则处理 | 合规负责人 | [Purview 数据保护](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview) |
| 审计 | Copilot 交互写入统一审计日志，可按 Copilot 活动检索；提示词与回复正文经 eDiscovery 检索 | 用审计检索与 eDiscovery 各做一次搜索测试 | 合规负责人 | [Purview 数据保护](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview) |
| 网络与访问 | 放行 Microsoft 365 URL 与 IP 范围、Copilot 端点及整个 `*.cloud.microsoft` 域 | 对照要求检查出口规则，不能只放行该域下的部分应用 URL | 网络管理员 | [Copilot 要求](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements) |
| 网络与访问 | 用户设备可通过 WSS 连通 `*.office.com`、`*.cloud.microsoft` 与 `copilot.cloud.microsoft` | 在用户网络中验证完整的 WebSocket 连通性 | 网络管理员 | [Copilot 要求](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements) |
| 网络与访问 | 网页版 Word、Excel、PowerPoint 与 Copilot Chat 链接检查所需的第三方 Cookie 已允许 | 在浏览器策略中允许相应第三方 Cookie，链接检查需包含 `*.safelinks.protection.outlook.com` | 终端管理员 | [Copilot 要求](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements) |
| Microsoft 365 Apps 更新通道 | 同一设备的桌面应用使用同一更新通道 | 检查部署工具的 Channel 属性或组策略中的通道配置；更改通道可能使用户失去新通道尚未提供的功能 | 终端管理员 | [更新通道概述](https://learn.microsoft.com/en-us/microsoft-365-apps/updates/overview-update-channels) |
| Microsoft 365 Apps 更新通道 | 所用通道的更新节奏已确认 | 若用 Semi-Annual Enterprise Channel，注意其自 2026 年 7 月起每月接收功能与安全更新，回退期与支持期同时改变 | 终端管理员 | [更新通道概述](https://learn.microsoft.com/en-us/microsoft-365-apps/updates/overview-update-channels) |
| Microsoft 365 Apps 更新通道 | Copilot 质量相关更新的进入节奏符合预期 | 这类更新可能先进入 Monthly Enterprise Channel，但仅在 Current Channel 完整推出后才进入；在试点中验证目标功能 | 终端管理员 | [更新通道概述](https://learn.microsoft.com/en-us/microsoft-365-apps/updates/overview-update-channels) |
| Microsoft 365 Apps 更新通道 | Office 功能更新任务按计划运行，并能访问 Word、Excel、PowerPoint、OneNote 核心 Copilot 体验所需的网络资源 | 检查任务计划与所需网络访问 | 终端管理员 | [Copilot 要求](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements) |
| 管理员角色 | 使用最小权限角色，全局管理员尽量少，并至少保留一名 Privileged Authentication Administrator 作为后备 | 列出管理角色持有者，确认人数受控 | 全局管理员 | [管理员角色](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/about-admin-roles) |
| 管理员角色 | 管理员启用 MFA（官方安全指南建议） | 检查管理员的 MFA 状态 | 全局管理员 | [管理员角色](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/about-admin-roles) |
| 管理员角色 | Copilot controls 中的网页搜索策略、代理与 Copilot Chat 固定位置设置 | 在 Copilot controls 中检查；AI Administrator 可管理这些设置，但不管理用户许可证或登录会话 | AI Administrator | [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) |

## 限制

- 官方已将 Microsoft 365 Copilot 更名为 Microsoft Copilot，Microsoft 365 Copilot Chat 更名为 Microsoft Copilot Chat，标题暂时沿用原名称。
- 具体能力与状态以官方页面为准（[Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)）。
- 不展开 SharePoint 外部共享层级、默认链接类型与条件访问策略。市场可用性因地区而异，Copilot 调用大模型时可能路由到其他区域，中国区差异见相关页面。

## 相关页面

- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：先确认产品边界，再安排准备工作。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：说明哪些权限会限制 Copilot 访问数据。
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：地区可用性与数据驻留的差异。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：标签、DLP、保留与审计的配置路径。
- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：判定标准、评估步骤与整改流程都在该页，这里只列前提与检查项。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：Agent 的身份与访问控制。
- [试点用户、业务场景与许可证选择](https://docs.lunalight.top/article/m365-pilot-selection)：准备完成后如何选择试点用户。
- [Microsoft 365 Copilot 企业部署路线图](https://docs.lunalight.top/article/m365-deployment-roadmap)：准备之后的上线阶段安排。

## 参考来源

- [Microsoft Copilot requirements](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements)：讲许可证、Exchange Online 邮箱、网络端点、WSS、OneDrive、浏览器 Cookie、Office 更新任务与许可证诊断
- [What is Microsoft Copilot?](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：讲更名、访问范围、Copilot controls、Entra 登录、tenant restrictions v2 与数据处理位置
- [Secure & Governed Data Foundation for Microsoft Copilot - Foundational Deployment Guidance](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance)：讲过度共享治理、SAM 与推荐性质
- [Microsoft Purview data security and compliance protections for Microsoft 365 Copilot and other generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)：讲敏感度标签、VIEW 与 EXTRACT、Endpoint DLP、保留策略、统一审计日志与 eDiscovery
- [About administrator roles in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/about-admin-roles)：讲 AI Administrator、最小权限、后备管理员与 MFA 建议
- [Overview of update channels for Microsoft 365 Apps](https://learn.microsoft.com/en-us/microsoft-365-apps/updates/overview-update-channels)：讲更新通道类型、按设备配置、Semi-Annual 变化与 Copilot 质量更新的进入方式
