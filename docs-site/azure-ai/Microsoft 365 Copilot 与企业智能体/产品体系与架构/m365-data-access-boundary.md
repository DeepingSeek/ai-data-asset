---
title: 数据访问与权限边界
slug: m365-data-access-boundary
category: Microsoft 365 Copilot 与企业智能体 > 产品体系与架构
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: architecture-playbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy
  - https://learn.microsoft.com/en-us/purview/ai-microsoft-purview
  - https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/secure-govern-copilot-foundational-deployment-guidance
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio
  - https://learn.microsoft.com/en-us/microsoft-agent-365/admin/manage-copilot-agents-integrated-apps
---

# 数据访问与权限边界

Microsoft 365 Copilot 只使用当前登录用户有权访问的组织数据来生成回答。这一边界沿用 SharePoint、OneDrive、Teams、邮件等服务已有的访问控制，因此管理员需要在这些服务中维护正确的权限。负责 Copilot 上线的架构师、Microsoft 365 管理员和数据治理负责人需要判断权限、敏感度标签（为内容标注保护级别的标签）与代理（Agent，能按指令调用数据与工具完成任务的 AI 应用）各自承担什么职责。

## 解决的典型问题

- Copilot 为什么能返回某份文件，或为什么不能返回：见“权限来源与数据流”一节。
- 已有的过度共享为什么会在回答中暴露：见“失败模式”一节。
- 标签、DLP 与 agent 各自管哪一段边界：见“关键决策”一节。

## 边界

Copilot 生成回答时会执行 grounding，把提示与组织数据结合起来。分步过程见[请求处理与数据流](https://docs.lunalight.top/article/m365-request-flow)。Grounding 只访问当前用户有权访问的内容。

Copilot 只展示个人用户至少拥有查看权限的组织数据。因此，一个用户在 Copilot 中能看到的范围，由他在源系统中拥有的权限决定。

官方隐私与安全页面还说明，提示、回答以及通过 Microsoft Graph（访问邮件、文档、聊天、会议、联系人等 Microsoft 365 数据的接口）访问的数据，不用于训练基础大语言模型（LLM），包括 Copilot 使用的模型。

## 权限来源与数据流

Semantic Index（语义索引，Copilot 用来理解组织内容的索引）同样遵循用户身份的访问边界。

下表列出常见数据来源及其权限依据：

| 数据来源 | 权限依据 | 对 Copilot 的影响 |
| --- | --- | --- |
| SharePoint 与 OneDrive 文件 | 文件所在服务的权限模型 | 用户有查看权限的文件可用于回答 |
| Teams 聊天与频道 | 团队成员与共享关系 | 跨租户共享频道中，外部用户的权限同样决定可见内容 |
| 邮件、会议、联系人 | 通过 Microsoft Graph 访问，依据对应服务的权限 | 用于生成回答的数据范围随用户权限变化 |
| Copilot 连接器数据 | 用户对数据的访问权限 | 仅在用户有权访问时出现在回答中 |

Copilot 连接器是把外部系统的数据接入 Microsoft 365 的连接器。权限的起点在源系统，SharePoint 站点、OneDrive 文件夹、Teams 团队和邮箱各自的授权变化，会改变 Copilot 的可见范围。从提问到返回结果的完整路径见 [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)。

![数据访问边界：用户身份经用户可访问的内容范围到 Copilot 回答，外部用户、敏感度标签与 Restricted 边界以红色虚线框标注](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-data-access-boundary-01.png)

## 关键决策

### 敏感度标签与 DLP 的位置

Microsoft Purview（数据安全与合规平台，下称 Purview）的官方说明指出，已有的访问控制确保用户无权访问的数据既不返回给该用户，也不用于 LLM 处理。敏感度标签位于这层控制之上，作为额外的保护层。

启用加密的敏感度标签时，用户需要同时具备 VIEW（查看内容）与 EXTRACT（提取内容）两项使用权限，AI 应用才会返回数据。部分服务与产品可能只用 RMS（权限管理服务，用于加密文件并控制使用权限）加密而不加标签，此时 AI 应用仍会检查这两项权限。

Purview DLP（数据丢失防护）负责识别敏感信息并执行策略，与前面的访问检查职责不同。具体配置与治理方式，见 [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)。

### Agent 的权限语义

启用 agent 后，Copilot 会代表用户生成查询并发送给 agent。查询基于用户提示、Copilot 活动历史，以及用户在 Microsoft 365 中有权访问的数据。

在 Copilot Studio 中，SharePoint、Dataverse 以及通过 Microsoft Search 索引的企业连接器类知识源，使用 agent user 的身份认证。agent user 是 agent 在 Microsoft Entra ID（微软的身份与访问管理服务）中的用户身份。认证使用的是 agent user，但页面说明，向 agent 提问的用户只获得其本人有权访问的内容。

这一规则针对官方页面列出的三类知识源。设计 agent 时，其他知识源需对照各自的官方说明，确认访问范围是否也按提问用户的权限过滤。基于 SharePoint 内容的知识 agent 怎样构建，见 [使用 SharePoint 内容构建权限感知知识 Agent](https://docs.lunalight.top/article/m365-sharepoint-knowledge-agent)。

管理员可以在 Microsoft 365 admin center 中启用、分配、阻止或删除 agent，组织成员只能访问管理员允许的 agent。共享的 agent 会出现在 Agent Registry（管理中心中的 agent 清单）中，管理员可以查看创建者与可用性状态。

### 临时收窄可发现性

Restricted Content Discovery（下称 RCD，站点级的内容发现限制设置）可以把站点内容从组织范围搜索和 Microsoft Copilot 的发现场景中排除。它不改变权限，有权访问的用户仍可直接打开内容，也不影响用户已打开文档的使用，例如总结当前文档。

RCD 是临时治理控制，适合在高风险站点的权限审查期间使用。它仅适用于 SharePoint 站点，不支持 OneDrive 站点；生效需要 SharePoint Advanced Management（SharePoint 的高级管理能力，下称 SAM）支持。内容量大的站点，生效可能需要更长时间。过度使用会减少 Copilot 可用的内容。

![站点标注 Restricted 后，内容不进入 Copilot 回答和组织范围搜索（来源：Restrict discovery of SharePoint sites and content - SharePoint in Microsoft 365 | Microsoft Learn）](https://learn.microsoft.com/en-us/sharepoint/sharepointonline/media/restricted-content-discovery/restricted-marker.png)

## 失败模式

生成式 AI 会放大过度共享与数据泄露的风险，因为它能主动呈现内容。Copilot 只呈现用户已有权限的内容，因此授权过宽的文件，会在更多人的回答中出现。

| 失败模式 | 表现 | 边界上的检查点 |
| --- | --- | --- |
| 权限过宽 | 站点或库对大范围用户可见，内容进入其 Copilot 检索范围 | 授权是否只给了需要的用户 |
| 外部共享 | 跨租户协作中授予外部用户的权限，同样决定其可见内容 | 外部用户的成员与权限 |
| 宽泛的组授权 | 内容授予过大的组，组内成员都可能检索到它 | 组的范围是否与内容相符 |

官方蓝图的管理顺序（识别高风险站点与文件、必要时临时限制访问、修复访问问题、持续执行防护）见[企业部署路线图](https://docs.lunalight.top/article/m365-deployment-roadmap)，识别阶段的操作步骤见[SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)。

权限过宽时，应先在源系统修复授权。敏感度标签与 DLP 位于权限之上，作为补充保护，不替代源系统中的授权修复。

## 限制

- 具体能力与状态以官方页面为准，参见 [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy)。
- Researcher 与 Analyst 属于 Copilot Chat 体验，不受上述 agent 设置约束。
- agent 如何处理组织数据，取决于该 agent 自己的隐私声明与条款。Copilot Studio 知识源规则只针对官方页面列出的知识源类型。
- Copilot 的网页搜索会生成搜索查询并发送给 Bing 搜索服务，这一数据流不属于组织数据边界。
- Copilot 不返回 S/MIME（一种邮件加密与签名标准）加密的邮件。AI 应用无法访问未经用户在同一应用中打开的密码保护文档。Copilot 可以返回使用客户密钥（Customer Key）或自带密钥（BYOK，Bring Your Own Key）加密的项目。
- SharePoint 与 OneDrive 未启用敏感度标签时，Copilot 可访问的加密文件仅限 Windows 上 Office 应用中正在使用的数据。

## 相关页面

- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：各产品与能力的位置，适合先确定范围。
- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：产品入口的选型对比，确定入口后再判断数据访问范围。
- [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)：一次提问经过 Graph 与语义索引的分步数据流，不在此重复。
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：中国区可用功能与数据驻留的差别。
- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：上线前的技术准备项。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：标签、DLP 与审计的具体配置。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：agent 的身份与最小权限控制。

## 参考来源

- [Data, Privacy, and Security for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy)：Copilot 的权限依据、Semantic Index 与 grounding 边界、Graph 数据用途、跨租户协作、敏感度标签与 agent 的数据范围
- [Microsoft Purview data security and compliance protections for Microsoft 365 Copilot and other generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)：已有访问控制与敏感度标签的关系、VIEW 与 EXTRACT 使用权限、DLP 与过度共享风险
- [Restrict discovery of SharePoint sites and content - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)：Restricted Content Discovery 的作用与边界，以及作为临时治理控制的定位
- [Secure & Governed Data Foundation for Microsoft Copilot - Foundational Deployment Guidance | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/secure-govern-copilot-foundational-deployment-guidance)：蓝图的管理顺序，以及依托的 Purview 与 SharePoint Advanced Management
- [Knowledge sources summary - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio)：Copilot Studio 知识源的 Entra ID 认证方式与提问用户的可见内容
- [Manage agents in the Microsoft 365 admin center | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/manage-copilot-agents-integrated-apps)：管理员在 Microsoft 365 admin center 中启用、分配、阻止 agent，以及管理 Agent Registry
