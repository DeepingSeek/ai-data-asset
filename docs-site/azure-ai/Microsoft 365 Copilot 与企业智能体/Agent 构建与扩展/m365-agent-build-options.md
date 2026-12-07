---
title: Microsoft 365 Agent 构建方式选型
slug: m365-agent-build-options
category: Microsoft 365 Copilot 与企业智能体 > Agent 构建与扩展
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/plugins/overview-declarative-agent
  - https://learn.microsoft.com/en-us/microsoft-365/agents-sdk/agents-sdk-overview
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/overview-custom-engine-agent
  - https://learn.microsoft.com/en-us/plugins/agent-builder
  - https://learn.microsoft.com/en-us/plugins/agents-overview
  - https://learn.microsoft.com/en-us/plugins/copy-agent-to-copilot-studio
---

# Microsoft 365 Agent 构建方式选型

Copilot 自带的编排（决定调用哪些知识与操作、组织回答的过程）与模型能满足需求时，优先选声明式代理（declarative agent，通过配置定义指令、知识与操作的 agent）。需要自定义编排、自有模型、群组协作、外部渠道或主动消息时，才考虑自定义引擎代理（custom engine agent，可由组织自带编排与模型的 agent）。

适合：需要为 Microsoft 365 Copilot 内的 agent 确定构建路线，并明确编排与治理归属的架构师和平台团队。

## 解决的典型问题

- 哪些需求用 Agent Builder（Copilot 内快速构建声明式代理的入口）即可满足：见“适用与不适用”。
- 编排、数据源、扩展与治理在各构建方式之间有何差异：见“构建方式总表”。
- 用 Agent Builder 做出的原型何时迁移到 Copilot Studio（微软的 agent 构建平台）：见“从 Agent Builder 升级到 Copilot Studio”。

## 适用与不适用

Copilot 连接器把外部系统的内容接入 Copilot。Copilot Studio 是低代码（少写代码、多用配置与可视化操作）的 agent 构建平台。Microsoft Foundry 是微软的 AI 应用与 agent 开发平台，专业代码（pro-code）指需要编写代码的开发方式。

| 需求情况 | 适合的方式 | 不适合的情况 |
|---|---|---|
| 个人使用，目标明确，知识来自 SharePoint 或 Copilot 连接器 | 声明式代理，可用 Agent Builder 快速构建 | 需要集成外部服务的操作 |
| 需要统一约束、精选组织知识和特定操作，并在 Copilot 统一合规框架内运行 | 声明式代理（专业代码） | 需要完全控制编排、模型、托管或界面，可对比自定义引擎代理 |
| 需要低代码操作、连接器、工作流，或版本管理与分阶段部署 | Copilot Studio 代理 | 只需个人在 Microsoft 365 应用中使用的简单 agent |
| 需要自定义编排、自有模型、群组协作、外部渠道或主动消息 | 自定义引擎代理 | 只需 Copilot 自带的编排与模型 |
| 已有 Foundry 代理，要进入 Microsoft 365 Copilot 与 Teams | Foundry 代理 接入 | 尚无可发布的 Foundry 代理 |
| 现有 Microsoft 体验或已批准的 agent 能满足需求 | 不新建 | 需求与现有能力差距明显 |

## 权衡对比

从运行位置、托管成本、使用对象、触发方式与编排归属几方面比较声明式代理与自定义引擎代理，详见 [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)。

## 构建方式总表

Microsoft 365 Agents SDK（下称 Agents SDK）是构建对话式 agent 的开发框架，负责跨渠道收发消息、路由事件和管理会话状态。它本身不提供模型或编排，回答逻辑由开发者接入的 AI 服务或业务代码决定。同一套逻辑可经渠道抽象层对接 Teams、Microsoft 365 Copilot、企业网站以及 Slack 等渠道。

Work IQ Dev Tools（WIQD）是声明式代理的专业代码起点，不面向自定义引擎代理。Microsoft 365 Agents Toolkit 是用于构建代理应用的工具集，Graph API 是访问 Microsoft 365 数据的接口，Retrieval API 用于获取 Microsoft 365 与 Copilot 连接器内容。

| 构建方式 | 编排与模型 | 数据源 | 扩展方式 | 治理入口 | 适用场景 |
|---|---|---|---|---|---|
| Agent Builder | Copilot 自身 | SharePoint 内容、Copilot 连接器 | 技能 | 管理员控制访问、组织范围共享与目录发布审批 | 简单、目标明确的项目 |
| 声明式代理（专业代码） | Copilot 自身 | SharePoint、OneDrive、Copilot 连接器等经批准的信息 | 技能、连接器，或基于 MCP（模型上下文协议）的能力 | Copilot 统一合规框架 | 专门对话体验、统一约束与特定操作 |
| Copilot Studio 代理 | Copilot Studio 自身 | Microsoft 365 与 Copilot 连接器内容 | 低代码操作、连接器、工作流 | 版本管理、分阶段部署、回滚、用量分析，数据与连接器策略 | 需要版本管理或治理控制的 agent |
| 自定义引擎代理（Agents SDK） | 组织自带，可接入所选 AI 服务 | Graph API、Retrieval API（专业代码路径） | 代码扩展，经渠道抽象层发布到多个渠道 | 组织自备托管与编排 | 自定义编排、自有模型、群组协作或外部渠道 |
| Foundry 代理 接入 | 由 Foundry 中的 agent 决定 | 取决于该 agent 自身的数据接入 | 经 Foundry 门户发布，或经 Microsoft 365 Agents Toolkit 构建代理应用 | 依发布路径而定 | 已有 Foundry 代理，要进入 Microsoft 365 Copilot 与 Teams |

![Microsoft 365 Copilot 两类 agent 的承载方案：声明式代理与自定义引擎代理各自可用的构建工具（来源：Compare declarative and custom engine agents）](https://learn.microsoft.com/en-us/plugins/assets/images/custom-engine-agents/copilot-agent-architecture.png)

## 从 Agent Builder 升级到 Copilot Studio

满足下列任一条件时，可把 Agent Builder 做出的 agent 复制到 Copilot Studio 继续开发。

- 需要添加低代码操作、连接器或工作流（相关限制见“限制”）。
- 需要版本管理、分阶段部署和回滚。复制到 Copilot Studio 后可获得这些能力。
- 需要用量分析和更细的治理控制，例如通过 Power Platform 管理中心管理数据策略与连接器策略。
- 需要发布到多个渠道，或经 Teams 应用商店做管理员审核并固定到组织范围。

复制的范围与许可要求见“限制”。

## 选择路径

1. 先确认现有 Microsoft 体验或已批准的 agent 能否满足需求，能满足则不新建。
2. 需求限于个人在 Microsoft 365 应用中工作，并依赖 SharePoint 或 Copilot 连接器内容时，选声明式代理。简单项目用 Agent Builder；需要专门约束或特定操作时，用专业代码开发，可从 Work IQ Dev Tools（WIQD）起步。
3. 需要低代码操作、连接器、工作流或版本管理时，选 Copilot Studio 代理。已用 Agent Builder 做出原型的，按上一节的条件复制升级。
4. 需要自定义编排、自有模型、群组协作、外部渠道或主动消息时，选自定义引擎代理。低代码用 Copilot Studio，专业代码用 Microsoft 365 Agents SDK、Teams SDK（用于开发 Teams 应用与 agent 的工具包）或 Microsoft Foundry。
5. 已有 Foundry 代理时，经 Foundry 门户直接发布到 Microsoft 365 Copilot 与 Teams，或经 Microsoft 365 Agents Toolkit 构建代理应用接入。

![按是否需要自有模型、Teams 深度集成或主动消息，判断应构建自定义引擎代理还是声明式代理的流程（来源：Compare declarative and custom engine agents）](https://learn.microsoft.com/en-us/plugins/assets/images/agent-type-decision-guide.png)

## 限制

- Agent Builder 不支持编写集成外部服务的操作。要添加低代码操作、连接器或工作流，需把 agent 复制到 Copilot Studio。
- Agent Builder 不支持 Customer Managed Keys（客户托管密钥，即由客户自行管理的加密密钥）。
- Agent Builder 创建的 agent 不能用于 Teams 群聊或一对一聊天。
- Agent Builder 可在 Microsoft 365 聊天页面，以及 Teams 桌面版和网页版中使用，移动版不可用。
- 管理员不能在保留 agent 功能的同时，单独关闭 Agent Builder 的创建功能。
- Agent Builder 对 SharePoint 文件的自动共享只支持共享给特定安全组，不支持全组织共享。Allow web search 策略生效时，系统会阻止网页内容知识源，但界面中的开关不会变为禁用状态。
- Agent Builder 的能力依托 Copilot Studio 实现，Microsoft 365 数据、提示、指令、配置与输出可在两者之间流动。Agent Builder 创建的 agent 不占用租户的 Dataverse（Power Platform 的数据存储）权益。
- 使用 Agent Builder 需允许访问 *.api.powerplatform.com（HTTPS），并在防火墙或代理中放行。
- 复制到 Copilot Studio 时，SharePoint 文件、文件夹、站点和网站知识会带过。企业连接器、嵌入文件、Teams 聊天与会议、邮件不会带过，需在 Copilot Studio 中重新配置。复制后，提示生成的图像目前不受支持，范围受限的 Copilot 连接器也不受支持。
- 复制生成的是快照，原 agent 之后的修改不会同步到副本。
- 复制需要相应的许可，用户需具备 Dataverse 权益，所选环境需有 Dataverse 数据存储且位于受支持的数据位置。
- 系统会存储 Copilot Chat 与 Teams 中的提示和回复，管理员可通过 Content Search 或 Microsoft Purview 管理。
- 自定义引擎代理对应用清单（app manifest）有最低版本要求，具体要求以官方页面为准。
- 通过 Agents Toolkit 发布到应用商店，只适用于 Teams SDK、Agents SDK 或 Foundry 构建的 agent。
- 专业代码路径需自备编排与托管，但 Teams SDK 另带内置编排器 Action Planner，具体以官方页面为准。
- Agents SDK 支持 C#、JavaScript 与 Python，各语言所需的运行环境版本以官方页面为准。
- 政府云支持范围不同：GCC（政府社区云）支持声明式代理；GCCH（GCC High 政府云）支持经 Agents Toolkit 构建的专业代码 agent，并可使用 Agent Builder；DoD（美国国防部云）仅支持专业代码 agent，不可使用 Agent Builder。
- SharePoint 中的 agent 与第三方 agent 的具体能力与状态，以官方页面为准，参见参考来源。

## 相关页面

- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：各产品在体系中的位置，适合先看全局再选构建方式。
- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：入口产品之间的选择边界。
- [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)：两类 agent 的细化对比。
- [Bring Your Own Agent 到 Microsoft 365 Copilot：架构与接入选型](https://docs.lunalight.top/article/m365-byoa-overview)：已有外部 agent 的接入方式。
- [使用 SharePoint 内容构建权限感知知识 Agent](https://docs.lunalight.top/article/m365-sharepoint-knowledge-agent)：知识类 agent 的落地步骤。
- [Agent 知识源选型：SharePoint、连接器还是外部 API](https://docs.lunalight.top/article/m365-knowledge-source-choice)：展开总表中的“数据源”一列，说明如何选择知识来源。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：Copilot 交互的保护与治理措施。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：agent 上线后的身份与访问控制。

## 参考来源

- [Declarative agents for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/plugins/overview-declarative-agent)：讲声明式代理的定义、指令与知识来源、适用场景与政府云差异
- [What is the Microsoft 365 Agents SDK](https://learn.microsoft.com/en-us/microsoft-365/agents-sdk/agents-sdk-overview)：讲 SDK 的职责、支持的渠道与语言、对 AI 服务的中立性
- [Custom Engine Agents for Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/overview-custom-engine-agent)：讲自定义引擎代理的构建路径、数据访问方式、Foundry 接入与隐私说明
- [Agent Builder overview](https://learn.microsoft.com/en-us/plugins/agent-builder)：讲 Agent Builder 的定位、知识来源、限制、网络要求与数据处理
- [Compare declarative and custom engine agents](https://learn.microsoft.com/en-us/plugins/agents-overview)：讲两类构建方式的对比、托管与编排差异
- [Copy an agent from Agent Builder to Copilot Studio](https://learn.microsoft.com/en-us/plugins/copy-agent-to-copilot-studio)：讲升级到 Copilot Studio 的收益、复制范围与许可条件
