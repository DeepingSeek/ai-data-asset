---
title: "Bring Your Own Agent 到 Microsoft 365 Copilot：架构与接入选型"
slug: m365-byoa-overview
category: Microsoft 365 Copilot 与企业智能体 > Agent 构建与扩展
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/overview
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agents-overview
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/agent-applications
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams
  - https://learn.microsoft.com/en-us/microsoft-agent-365/overview
---

# Bring Your Own Agent 到 Microsoft 365 Copilot：架构与接入选型

已在 Microsoft Foundry（微软的 AI 应用与代理开发平台）或 Copilot Studio（微软的代理构建平台）中开发的代理，可以分别通过对应平台发布到 Microsoft Copilot 和 Teams。Bring Your Own Agent（BYOA，自带代理）泛指把组织已有代理接入 Microsoft 365 Copilot 的做法，选型时先看代理的构建位置，再看组织级可见要求与身份边界。适合：已有代理、需要确定接入平台与身份方式的架构负责人和开发团队。

## 解决的典型问题

- 代理在哪个平台构建？这决定走哪条发布路径，见“适用与不适用”。
- 发布后组织用户能否看到，需要哪一级审批？见“两条发布路径对比”。
- 代理以什么身份访问资源，调用方需要哪些角色？见“身份与权限边界”。

## 适用与不适用

| 情况 | 结论 |
|---|---|
| 代理已在 Microsoft Foundry 中开发，要发布到 Microsoft Copilot 与 Teams | 适用，走 Foundry 发布路径 |
| 代理已在 Copilot Studio 中开发，要发布到 Microsoft Copilot 与 Teams | 适用，走 Copilot Studio 发布路径 |
| 代理尚未开发 | 不适用，先选[构建方式](https://docs.lunalight.top/article/m365-agent-build-options) |
| 希望由 Copilot 自带的编排与模型运行，无需额外托管 | 不适用这两条发布路径，参照[声明式与自定义引擎对比](https://docs.lunalight.top/article/m365-declarative-vs-custom) |

## 两条发布路径对比

| 路径 | 前提 | 托管位置 | 身份与权限要点 | 发布与管理入口 | 适合场景 |
|---|---|---|---|---|---|
| Foundry 发布 | 代理在 Microsoft Foundry 项目中 | Foundry 项目内；旧版体验下另有独立的应用资源 | 代理有独立身份（旧版体验），原有资源权限需重新分配 | 门户直接发布；面向组织需 Microsoft 365 管理中心审批 | 代理已在 Foundry 中开发，需要终端用户始终与同一代理交互 |
| Copilot Studio 发布 | 至少发布一次，并添加 Microsoft 365 与 Teams 渠道 | 在 Copilot Studio 中构建并发布 | 认证方式需单独确定 | 全组织可见需管理员审批；仅分享给指定用户则进入“与你共享”分区 | 代理已在 Copilot Studio 中构建，需要在 Teams 与 Microsoft Copilot 中提供给用户 |

## 身份与权限边界

接入前要先确定代理以哪个身份访问组织资源，两条发布路径的身份设计不能互相套用。在 Foundry 路径的旧版发布体验中，代理发布后获得独立的 Microsoft Entra（微软的身份与访问管理服务）代理身份，原有资源权限不会自动迁移，需为新身份重新分配基于角色的访问控制（RBAC，按角色授予资源权限的机制）。

旧版体验下，调用方不能使用 API key，需要在 Agent Application 资源（旧版体验中对外提供调用的资源）上持有 Foundry User 角色，或含 applications/invoke/action 权限的自定义角色。Copilot Studio 路径需要单独确定认证方式。

通过自有应用或插件扩展 Microsoft 365 Copilot 时，应用方仍负责应用的身份、认证、部署与治理。发布插件不会托管其远程 MCP（模型上下文协议，一种连接外部工具与数据的开放协议）服务，也不会完成客户的同意和连接设置。

Microsoft Agent 365 用于统一查看和管理组织内的 AI 代理，也能纳入在其他平台构建的代理。管理员可在代理发布给组织前审核并决定使用范围，统一设置代理可连接工具的策略，并保留审计记录。访问控制依托 Microsoft Entra。数据防泄露与威胁检测则分别依托 Microsoft Purview（数据保护与合规服务）和 Microsoft Defender（安全威胁检测服务）。

代理身份、凭据与条件访问等通用设计见[Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)。

## 选择路径

1. 确认构建位置：代理在 Microsoft Foundry 中开发，走 Foundry 发布路径；在 Copilot Studio 中开发，走 Copilot Studio 发布路径。
2. 确定可见范围：仅本人使用时，Foundry 路径无需管理员审批；面向组织时，Foundry 与 Copilot Studio 路径都需要管理员审批后才对全组织可见。
3. 设计身份与权限：两条路径的身份设计不能互相套用，具体做法见“身份与权限边界”，通用的身份、凭据与条件访问设计见 [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)。
4. 评估合规与数据驻留：Foundry 发布后，Microsoft 365 和 Teams 会处理代理名称、图标、描述，以及用户与代理的回答内容。Copilot Studio 加入 Teams 时，代理内容与用户聊天内容会共享给 Teams，可能超出组织的合规及地理与区域边界。两条路径都需先完成评估。
5. 纳入统一治理：用 Microsoft Agent 365 查看多平台构建的代理，统一设置工具策略并保留审计记录。

## 限制

- 只涉及 Foundry 与 Copilot Studio 两条发布路径，其他接入方式不在范围内。
- 项目禁用公网访问时，无法从 Foundry 门户发布。
- 旧版 Agent Application 的身份、角色、渠道协议与 API key 要求适用于旧版发布体验，新模型下的要求以官方页面为准。Foundry 直接发布会自动完成 Teams 机器人注册，无需单独创建 Azure Bot Service（微软的机器人托管服务）资源；渠道协议为 Activity Protocol（Bot 消息协议），且同一时间只能启用 Responses API（模型与代理的调用接口）或 Activity Protocol 之一。
- 旧版 Agent Application 只支持无状态 Responses API，这是临时限制；在 Microsoft 365 与 Teams 中的适用情况以官方页面为准。
- Copilot Studio 的 Microsoft Copilot 渠道不支持部分节点和消息类型（如文件、语音，以及 Action.Execute 卡片，即自适应卡片中的执行动作），代理在该渠道也不接收用户反馈。
- 中国区租户的功能与数据驻留差异见[中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)；政府云租户不在范围内。
- 具体能力与状态以官方页面为准：[Ways to extend Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/overview)，[Publish agents to Microsoft Copilot and Microsoft Teams](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot)。

## 相关页面

- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：四类产品的定位差异，接入前先确定平台。
- [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)：两类代理的托管、编排与触发方式。
- [Microsoft 365 Agent 构建方式选型](https://docs.lunalight.top/article/m365-agent-build-options)：代理尚未构建时的起点。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：身份、权限与条件访问的配置。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：代理读取组织数据时的权限范围。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：数据保护与治理的配置思路。

## 参考来源

- [Ways to extend Microsoft 365 Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/overview)：扩展路径、插件分发、自有应用的身份与治理责任
- [Compare declarative and custom engine agents | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agents-overview)：声明式与自定义引擎代理的编排、托管与触发方式
- [Publish agents to Microsoft Copilot and Microsoft Teams - Microsoft Foundry | Microsoft Learn](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/publish-copilot)：Foundry 发布、审批与内容处理
- [Agent applications in Microsoft Foundry - Microsoft Foundry | Microsoft Learn](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/agent-applications)：旧版 Agent Application 的身份、角色与认证说明
- [Connect and configure an agent for Teams and Microsoft Copilot - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams)：Copilot Studio 发布、审批与渠道限制
- [Microsoft Agent 365 overview | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)：多平台代理的统一管理、策略与安全依托
