---
title: Microsoft 365 Copilot 产品体系与能力地图
slug: m365-product-map
category: Microsoft 365 Copilot 与企业智能体 > 产品体系与架构
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: reference-card
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio
  - https://learn.microsoft.com/en-us/graph/overview
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview
---

# Microsoft 365 Copilot 产品体系与能力地图

Microsoft 365 Copilot 的主要入口是应用内 Copilot 与 Copilot Chat，两者的回答依据网页数据或组织数据，并受用户权限约束。Microsoft Graph（访问 Microsoft 365 与 Microsoft Entra 等云服务数据的统一入口）是组织数据的来源之一，连接器则把 Microsoft 365 之外的系统接入 Copilot；Copilot Studio 是用于构建代理的低代码工具，官方概览将其列为 Microsoft 365 Copilot 之外的产品。适合：刚接触该体系、需要按数据依据和使用入口给各产品分类的架构师、IT 管理员与业务负责人。

## 解决的典型问题

- 应用内 Copilot 与 Copilot Chat 的入口和数据依据有何不同？参见“产品与入口一览”。
- Microsoft 365 之外的系统数据如何接入？参见“数据来源与访问方式”。
- 代理如何构建、能发布到哪些渠道？参见“产品与入口一览”中的 Copilot Studio 一行及其后的段落。

## 产品与入口一览

| 产品或能力 | 面向谁 | 数据来源 | 使用或构建方式 | 官方入口 |
|---|---|---|---|---|
| 应用内 Copilot（Word、Excel、PowerPoint、Outlook、Teams、OneNote 等） | 在这些应用中工作的员工 | 网页数据和/或组织数据，受用户权限约束 | 在应用内直接使用 | [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) |
| Copilot Chat（官方现名 Microsoft Copilot Chat） | 需要通过聊天获取回答的员工 | 网页数据；组织数据的获取方式依版本而异 | 网页、应用、Edge 与 Outlook、Teams 等多个入口 | [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) |
| Copilot Studio 与代理（Agent） | 构建和管理代理与工作流的团队 | 组织数据与系统，经预置或自定义连接器接入 | 图形化低代码构建 | [Copilot Studio 概览](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio) |
| Microsoft Graph | 开发者与 IT 团队 | Microsoft 365 与 Microsoft Entra 等云服务数据 | REST API 与 SDK，需身份验证和授权 | [Graph 概览](https://learn.microsoft.com/en-us/graph/overview) |
| Microsoft 365 Copilot 连接器 | 管理员与开发者 | Microsoft 365 之外的系统，如 Box、Salesforce、Jira | 预置连接器，或用 Microsoft 365 Agents Toolkit（开发工具包）与 Graph 连接器 API 自建 | [连接器概览](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview) |

Copilot Chat 可从 copilot.cloud.microsoft 网页、Microsoft Copilot 应用、Edge 浏览器，以及 Outlook 和 Teams 中访问。

Copilot Studio 的基本构建单元包括代理、工作流和代理流，三者可单独使用，也可组合成端到端业务流程。代理可发布到 Microsoft Teams、Microsoft Copilot、网站和移动应用等渠道。

Autopilot 是拥有自己代理用户账户的持久代理，以自身身份在 Microsoft 365 中执行操作。它的身份模型、与其他代理的区别及治理要点，见 [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)。

Security Copilot 与 GitHub Copilot 也带有 Copilot 名称，但官方概览把它们列为独立于 Microsoft 365 Copilot 的其他产品。

## 数据来源与访问方式

基础体验（Basic）的 Copilot Chat 基于公共网页数据，不能通过 Graph 访问组织数据，组织内容需要用户通过上传或打开等方式提供给 Copilot Chat。完整体验（Premium）则经 Microsoft Graph 自动获取组织数据。

外部系统的接入分为两类，区别在于是否建立索引。同步型连接器把外部内容索引进入 Microsoft Graph；联合型连接器通过 Model Context Protocol（MCP，让 AI 应用访问外部系统的通用协议）实时获取外部内容，不建立索引。

| 访问方式 | 适合场景 | 约束 |
|---|---|---|
| Graph API | 实时访问，可限于单个用户或整个租户 | 只有通过身份验证和授权的调用方才能读取 |
| Graph Data Connect | 定期批量导出到 Azure 数据存储 | 适用于批量场景，不用于实时访问 |
| 同步型连接器 | 外部内容索引进入 Microsoft Graph | 保留源系统的访问控制信息 |
| 联合型连接器 | 通过 MCP 实时获取外部内容 | 不建立索引 |

Graph 可访问的数据覆盖邮件、日历、OneDrive、SharePoint、Teams、联系人和人员关系等 Microsoft 365 核心服务。

同步型连接器索引时保留源系统的访问控制信息，搜索和 Copilot 只展示用户在源系统中本就有权访问的内容。用户以自己的身份连接自助配置的同步型连接器，连接器只索引其个人范围内的内容。

![Microsoft Graph 居中，外部数据经连接器进入，Graph 数据经 Data Connect 输出到 Azure 的示意（来源：Microsoft Graph overview - Microsoft Graph | Microsoft Learn）](https://learn.microsoft.com/en-us/graph/images/microsoft-graph-dataconnect-connectors-enhance.png)

## 限制

- 应用内 Copilot 与 Copilot Chat 的体验随租户配置和许可而变，组织数据的具体获取范围也依版本而定。
- 中国区的产品可用性与入口不包括在内。
- 声明式代理与 Microsoft 365 Agents Toolkit 的构建细节不展开。
- 具体能力与状态以官方页面为准，包括 Copilot Cowork、Copilot Code、Autopilot 等能力的状态，以及连接器的读写范围：[Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)。

## 相关页面

先读选型页，再按构建方式进入 Agent 相关页面。

- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：按场景比较这几类入口，包括 Foundry Agent Service。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：说明数据访问如何受用户权限约束。
- [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)：展开 Graph 如何参与一次请求；Grounding 指让回答依据组织数据的过程，语义索引指供检索使用的内容索引。
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：查看中国区的功能与数据驻留差异。
- [Microsoft 365 Agent 构建方式选型](https://docs.lunalight.top/article/m365-agent-build-options)：比较代理的构建方式。
- [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)：比较两类代理的选择路径。
- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：接入前逐项检查租户与数据。

## 参考来源

- [What is Microsoft Copilot? | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：概述 Copilot 体系、访问入口与数据依据
- [Overview - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)：介绍 Copilot Studio 的构建单元、发布渠道与数据接入
- [Microsoft Graph overview - Microsoft Graph | Microsoft Learn](https://learn.microsoft.com/en-us/graph/overview)：说明 Graph 的数据范围、访问方式与批量导出
- [Copilot connectors overview - Microsoft 365 Copilot connectors | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview)：说明连接器类型、权限保留与预置连接器
