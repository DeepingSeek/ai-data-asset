---
title: Declarative Agent 与 Custom Engine Agent 如何选
slug: m365-declarative-vs-custom
category: Microsoft 365 Copilot 与企业智能体 > Agent 构建与扩展
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/plugins/agents-overview
  - https://learn.microsoft.com/en-us/plugins/declarative-agent-architecture
  - https://learn.microsoft.com/en-us/plugins/overview-declarative-agent
  - https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/overview-custom-engine-agent
  - https://learn.microsoft.com/en-us/plugins/data-privacy-security
---

# Declarative Agent 与 Custom Engine Agent 如何选

声明式代理（Declarative Agent）由 Microsoft 365 Copilot 驱动。在 Microsoft 365 内交付专用对话体验时通常更快落地，开发者只需配置指令、知识和操作。需要完全控制编排、指定模型，或在 Microsoft 365 之外提供服务时，应评估自定义引擎代理（Custom Engine Agent），它由开发者编排并指定模型。适合：需要在两类代理之间做选型的解决方案负责人、架构师与开发团队。

## 解决的典型问题

- 两类代理各自由谁负责编排、运行时和运维：见「责任边界」。
- 控制需求、治理要求与托管位置如何影响选择：见「选择标准」。
- 从声明式转向自定义引擎要付出什么代价：见「迁移成本与风险」。

## 适用与不适用

| 代理类型 | 适用 | 不适用 |
|---|---|---|
| 声明式代理 | 面向特定受众的专用对话；工作场景在 Microsoft 365 应用内；需沿用 Microsoft 365 的合规与安全标准 | 需要完全控制编排、模型、托管或用户界面；需要主动触发或群组协作；需要精确的执行顺序、事务、重试和恢复 |
| 自定义引擎代理 | 复杂工作流、自定义业务逻辑、指定模型；需要程序触发，或在 Teams 频道、会议中协作；需要接入已有对话助手，或在 Microsoft 365 之外提供服务 | 需求只是 Microsoft 365 内的专用对话，且声明式代理已能满足 |

### 声明式代理的执行边界

声明式代理的配置只能影响 Microsoft 365 Copilot 托管的运行时行为，不能用自定义代码替换编排器，因此行为要靠评估来验证，不能当作确定性流程。官方列出的不适合场景包括需要精确执行顺序、事务、重试和恢复的业务流程，以及大规模数据处理，这类流程可由服务承担，代理只负责收集输入。范围化网页搜索基于 Bing 索引内容，动态生成的内容可能不完整或过时，需要直接访问实时或结构化数据时，应改用受支持的 API，或 MCP（模型上下文协议，让代理连接外部工具与数据的开放标准）集成。

## 责任边界

两类代理的责任划分见下表。表中的 Microsoft Graph（访问 Microsoft 365 数据的统一 API）、Copilot Studio（低代码代理构建平台）、Microsoft 365 Agents SDK（覆盖多个渠道的代理开发工具包）与 Teams SDK（面向 Teams 频道与会议的开发工具包）等构建方式术语，完整定义见 [Microsoft 365 Agent 构建方式选型](https://docs.lunalight.top/article/m365-agent-build-options)。

| 责任项 | 声明式代理 | 自定义引擎代理 |
|---|---|---|
| 编排 | Copilot 内置的编排器负责 | 开发者提供；低代码路径由 Copilot Studio 承担；Teams SDK 内置动作规划编排器 |
| 模型选择 | 由平台提供，开发者只做配置 | 开发者指定模型 |
| 运行时 | Microsoft 托管编排和语言模型基础设施，开发者不实现对话运行时 | 低代码由 Copilot Studio 托管；专业代码通常需自行托管 |
| 数据接入 | 开发者选择知识源，并负责权限与认证 | Copilot Studio 代理原生访问 Microsoft 365 与连接器内容；专业代码经 Graph 与检索 API 获取同类数据 |
| 界面渠道 | 运行在 Microsoft 365 内，客户端由 Microsoft 托管 | Microsoft 365 Agents SDK 可覆盖 Copilot、Teams、合作伙伴平台和网站；Teams SDK 适合频道与会议 |
| 运维责任 | Microsoft 负责客户端、编排器、模型、目录分发和平台安全；开发者负责指令与工具描述、权限认证，以及自托管的 API 或 MCP 服务 | 开发者负责合规与安全保证、身份、权限与隐私；外部托管服务的运维由开发者承担 |

官方未提供统一的责任矩阵，表中的划分依据各官方页面整理。

## 选择标准

控制、定制、团队能力、治理和托管位置五项标准，分别对照两类代理。Purview 是微软的数据安全与合规平台。Foundry（微软的 AI 应用与代理构建平台）等构建平台的定义见 [构建方式总表](https://docs.lunalight.top/article/m365-agent-build-options)。

| 标准 | 偏向声明式代理 | 偏向自定义引擎代理 |
|---|---|---|
| 控制需求 | 接受 Copilot 内置的编排器和模型 | 需要完全控制工作流、模型选择和集成方式 |
| 模型与行为定制 | 通过指令、知识和操作配置，行为靠评估验证 | 可指定模型，并自行决定流程 |
| 团队能力 | 只需配置指令、知识和操作，不写编排代码 | 需自行编写编排；构建工具见 [构建方式选型](https://docs.lunalight.top/article/m365-agent-build-options)，并为托管和身份合规预留工作量 |
| 治理要求 | 继承 Microsoft 365 的合规、负责任 AI 和安全标准 | 合规与安全由开发者保证；Copilot Chat 与 Teams 中的提示与回复可经内容搜索或 Purview 管理 |
| 托管位置与成本 | 编排与模型运行在 Microsoft 365 内，无需额外托管；外部 API 或 MCP 服务仍需自行托管 | 通常托管在 Azure 等外部云服务上，并产生额外成本 |

组织可以控制哪些用户能获取、使用和启用应用（包括声明式代理），Copilot Studio 还提供对知识和操作所用连接器的治理控制。插件或代理不会授予用户超出其本身权限的数据访问，所有组件都应遵循最小权限原则。

声明式代理若使用邮件、工单等不可信来源的数据，存在提示注入（攻击者把恶意指令混入代理读取的内容，诱使代理执行非预期操作）风险。官方建议只启用可信的知识源和可信的 REST API，并对敏感操作设置人工确认。

## 选择路径

1. 先按 [构建方式选择路径](https://docs.lunalight.top/article/m365-agent-build-options) 确认能否由已有体验或已批准的代理满足；不能满足时，再判断工作场景是否在 Microsoft 365 应用内。
2. 检查是否需要完全控制编排、指定模型、程序触发、群组协作或在 Microsoft 365 之外提供服务。任一需求成立时，应评估自定义引擎代理路径。
3. 判断流程是否需要精确执行顺序、事务、重试和恢复，或是否需要大规模数据处理。若需要，可由后端服务承担这些工作，代理只负责收集输入。
4. 按团队能力选择构建工具（对应关系见 [构建方式选择路径](https://docs.lunalight.top/article/m365-agent-build-options)），并为托管、身份与合规预留工作量。
5. 依据治理要求确认托管环境与知识源的权限方案。若在政府云（面向政府机构的专用云环境）中部署，还应查看所在环境的支持范围（见「限制」），再定案。

## 迁移成本与风险

官方没有从声明式代理迁移到自定义引擎代理的指南。这些代价由两类代理的责任划分推导得出。

- 责任转移：编排、模型选择和运行时由平台提供变为由开发者提供，团队要接管这些环节的实现与托管。
- 托管成本：自定义引擎通常需要 Azure 等外部云服务托管并产生额外成本，迁移后这部分开销会出现。
- 合规重建：声明式代理继承的 Microsoft 365 合规、负责任 AI 和安全标准不会自动延续，开发者需要自行保证这些控制。
- 数据接入重写：专业代码需通过 Graph 与检索 API 获取数据，原有的知识源配置与权限认证也要重新设计。
- 行为验证：开发者编写流程后可以精确控制执行顺序，代价是测试与评估工作转由团队承担。

迁移前可以先列清楚需要保留的入口、数据源和治理策略，再判断迁移是否值得。

## 限制

具体能力、状态与各政府云环境的支持范围以官方页面为准，例如 [Compare declarative and custom engine agents | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/agents-overview) 与 [Declarative agents for Microsoft 365 Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/overview-declarative-agent)。两类代理的功能与支持范围可能随产品更新而变化。

## 相关页面

- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：先确定产品入口，再进入代理构建选型。
- [Microsoft 365 Agent 构建方式选型](https://docs.lunalight.top/article/m365-agent-build-options)：比较不同构建路径的适用范围，声明式与自定义引擎是其中两类。
- [Agent 知识源选型：SharePoint、连接器还是外部 API](https://docs.lunalight.top/article/m365-knowledge-source-choice)：知识源选定后再决定代理类型，数据接入的选择见该页。
- [Bring Your Own Agent 到 Microsoft 365 Copilot：架构与接入选型](https://docs.lunalight.top/article/m365-byoa-overview)：已有外部代理接入 Microsoft 365 Copilot 时的架构选择。
- [使用 SharePoint 内容构建权限感知知识 Agent](https://docs.lunalight.top/article/m365-sharepoint-knowledge-agent)：以 SharePoint 为知识源时的构建步骤与权限处理。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：代理访问数据时的身份与权限边界。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：代理身份、最小权限与访问控制的设计要点。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：对代理交互实施数据保护与治理的控制项。

## 参考来源

- [Compare declarative and custom engine agents | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/agents-overview)：两类代理的定义、责任差异、成本与合规对比，以及选择标准
- [Declarative agent architecture | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/declarative-agent-architecture)：声明式代理的托管运行时、责任划分、执行边界与网页搜索限制
- [Declarative agents for Microsoft 365 Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/overview-declarative-agent)：声明式代理的定义、适用条件与政府云支持范围
- [Custom Engine Agents for Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/overview-custom-engine-agent)：自定义引擎代理的开发方式、Teams SDK 与 Agents SDK 的适用场景、数据访问与提示存储
- [Plan Data, Privacy, and Security for Microsoft 365 Copilot Extensibility | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/data-privacy-security)：数据与隐私规划、提示注入风险、治理控制与最小权限原则
