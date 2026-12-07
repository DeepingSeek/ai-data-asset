---
title: Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选
slug: m365-chat-vs-copilot-studio
category: Microsoft 365 Copilot 与企业智能体 > 产品体系与架构
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
---

# Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选

员工自己用 AI 助手，选 Copilot Chat 或 Microsoft 365 Copilot；要做代理，选 Copilot Studio（低代码构建工具）或 Foundry Agent Service（用于构建、部署和扩展代理的托管平台）。代理（Agent）指能按指令调用工具完成任务的 AI 应用。适合：需要在 Microsoft 365 内确定 AI 体验，或要规划员工与客户代理的管理者、架构师和业务负责人。

## 解决的典型问题

- 员工问答该用 Copilot Chat 还是 Microsoft 365 Copilot：见“适用与不适用”。
- 低代码代理与代码托管代理怎么分：见“四者对比”。
- 代理进入 Copilot 后由谁治理：见“选择路径”。

## 适用与不适用

| 产品 | 适用 | 不适用 |
|---|---|---|
| Copilot Chat | 网页类问题，以及用户上传或打开内容后的临时处理 | 需要自动读取邮件、日历、Teams 等组织数据 |
| Microsoft 365 Copilot 完整体验 | 需要自动获取组织数据的员工，在 Microsoft 365 内工作 | 未获得 add-on 许可（叠加在基础许可之上的附加许可）的用户 |
| Copilot Studio | 团队或客户需要低代码构建代理，并接入业务系统 | 需要开发者自写代码并打包部署的代理 |
| Foundry Agent Service | 需要构建、部署和扩展代理，并使用平台托管的端点与扩缩容 | 只需要员工使用现成助手，不做代理开发 |

Copilot Chat 是随符合条件的 Microsoft 365 许可附带的基础体验（命名与产品清单见[产品地图](https://docs.lunalight.top/article/m365-product-map)）。其中，基于指令与公开网站的声明式代理（由配置定义的代理）已包含在内，自定义代理或其他代理按量付费。Microsoft 365 Copilot 分基础体验（Basic）与完整体验（Premium）两种，完整体验需要 add-on 许可。Microsoft Copilot Studio 为独立许可，不要求完整体验所用的 add-on 许可。

完整体验经 Microsoft Graph（微软用于访问 Microsoft 365 组织数据的统一接口）为回答提供个性化上下文，自动获取组织数据，用户无需手动上传；Graph 覆盖的数据范围见[产品地图](https://docs.lunalight.top/article/m365-product-map)。

Work IQ 是官方列出的另一条组织数据获取途径。它可以开启或关闭，关闭后回答不基于 Microsoft Graph 或 Work IQ 的组织数据。两种基础体验都不能通过 Microsoft Graph 读取组织数据。

使用 Microsoft Entra（微软的身份与访问管理服务）工作账号登录时，Enterprise Data Protection（企业数据保护）同时覆盖 Copilot Chat 与 Microsoft 365 Copilot 的体验。官方建议管理员指导员工使用工作账号登录。

## 四者对比

harness 是代理运行所依托的执行框架，决定推理方式与任务复杂度，也影响计费方式。prompt agent 通过指令、模型和工具配置定义，由 Foundry 运行；hosted agent 由开发者用自有代码和框架打包，平台提供托管端点。

Copilot Studio 提供三种 harness：Microsoft Copilot、Customer Conversation 与 standard，不同 harness 的功能与计费方式随之不同。Foundry 的 prompt agent 还可选用 Microsoft Copilot harness，处理多步骤的工具、文件或命令流程，它仍属于 prompt agent。Foundry 另有语音类 prompt agent 类型，并支持通过 Responses API（一种模型调用接口）调用的临时（ephemeral）代理模式。

| 维度 | Copilot Chat | Microsoft 365 Copilot | Copilot Studio | Foundry Agent Service |
|---|---|---|---|---|
| 用户场景 | 网页问答，处理用户上传或打开的内容 | 员工在 Microsoft 365 内获取 AI 辅助，完整体验可用组织数据 | 团队构建代理，接入业务系统后发布 | 开发者构建、部署和扩展代理 |
| 数据来源与权限 | 主要用网页数据，组织内容需用户在提示中显式提供 | 完整体验自动获取组织数据；基础体验不能通过 Graph 读取组织数据 | 连接器（预置或自定义）接入数据源和业务系统 | 代理在配置或代码中声明工具 |
| 构建责任（谁写逻辑、谁托管运行） | 用户只使用，不构建代理 | 用户只使用，不构建代理 | 构建者用低代码工具配置代理，运行方式由所选 harness 决定 | prompt agent 由 Foundry 运行；hosted agent 由开发者提供代码，平台提供托管端点 |
| 发布渠道 | Copilot Chat 可在各入口固定显示，管理员可控制 | 基础体验可在 Word、Excel、PowerPoint、OneNote 中使用 | Teams、Microsoft Copilot、网站、移动应用 | 可共享到 Microsoft Copilot 与 Teams，接入方式见 [Bring Your Own Agent 接入页](https://docs.lunalight.top/article/m365-byoa-overview) |
| 治理入口 | 管理中心的 Copilot controls，可整体移除 Copilot Chat 访问 | 管理中心的 Copilot controls；AI Administrator 角色可管理相关功能 | Agent inventory（代理清单）、基于角色的访问、成本管理 | hosted agent 有专用 Microsoft Entra 身份 |

表中的治理入口分两类：Copilot Chat 与 Microsoft 365 Copilot 通过管理中心的 Copilot controls 管理。代理的治理则看平台：Copilot Studio 用 Agent inventory，hosted agent 有专用 Entra 身份。

## 选择路径

这几步是判断思路，不代表微软官方的选择指南。

1. 需求只是员工个人的问答，或处理自己上传、打开的内容：选 Copilot Chat。
2. 需要自动读取邮件、文件、会议、日历和 Teams 等组织数据：选 Microsoft 365 Copilot 完整体验，并确认员工已具备 add-on 许可。
3. 需要为团队或客户构建代理并接入业务系统：选 Copilot Studio。若构建者需要自己编写并打包代码，由平台托管端点运行，可评估 Foundry Agent Service 的 hosted agent。
4. Foundry 中构建的代理若要在 Microsoft Copilot 或 Teams 中共享，按 [Bring Your Own Agent 接入页](https://docs.lunalight.top/article/m365-byoa-overview) 的接入选型处理。
5. 上线前确认治理入口：在管理中心的 Copilot controls 中设定 Copilot Chat 与代理的创建、使用规则；AI Administrator 角色可管理这些功能，无需全局管理员权限。Copilot Studio 的代理用 Agent inventory 与基于角色的访问管理，hosted agent 确认其 Microsoft Entra 身份。

![按判断顺序选择 Copilot Chat、Microsoft 365 Copilot、Copilot Studio 或 Foundry Agent Service 的决策流程](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-chat-vs-copilot-studio-01.png)

## 限制

- 价格、许可证费用、配额与模型能力比较不展开。
- 四者之间是替代、升级还是并存，不作判断。
- 部分功能在各层级都受 fair use（合理使用）限制，未逐项列出。
- Copilot Cowork、Copilot Code 与 Autopilot 需设置按量计费，持有完整体验许可也需要设置。
- 中国区的功能与数据驻留差异见相关页面。
- Work IQ 与 Bring Your Own Agent 的接入选型不展开。
- 具体能力与状态以官方页面为准：[What is Microsoft Copilot? | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)

## 相关页面

- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：四类产品在体系中的位置。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：组织数据如何受权限约束。
- [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)：请求从提交到生成回答的路径。
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：中国区的功能与驻留差异。
- [Bring Your Own Agent 到 Microsoft 365 Copilot：架构与接入选型](https://docs.lunalight.top/article/m365-byoa-overview)：外部构建的代理如何接入 Copilot。
- [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)：两类 Microsoft 365 代理的选择。

## 参考来源

- [What is Microsoft Copilot? | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：讲 Copilot Chat 与 Microsoft 365 Copilot 的体验区别、数据获取方式、Enterprise Data Protection 与 Copilot controls
- [Overview - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)：讲 Copilot Studio 的低代码构建方式、连接器、发布渠道、运营管理与 harness
- [What is Microsoft Foundry Agent Service? - Microsoft Foundry | Microsoft Learn](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：讲 prompt agent 与 hosted agent 的构建方式、平台托管能力与共享渠道
