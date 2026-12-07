---
title: Agent 知识源选型：SharePoint、连接器还是外部 API
slug: m365-knowledge-source-choice
category: Microsoft 365 Copilot 与企业智能体 > Agent 构建与扩展
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-overview
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-unstructured-data
  - https://learn.microsoft.com/en-us/plugins/overview-declarative-agent
---

# Agent 知识源选型：SharePoint、连接器还是外部 API

能直接在 SharePoint 中维护的内容优先用 SharePoint。数据在外部系统、且已有预置连接器（微软或合作伙伴维护的现成连接器）时，用连接器（把外部系统数据接入 Microsoft 365 的组件）。只有连接器无法满足实时性或权限要求，才考虑外部 API。选型时还要看两点：权限能否跟随用户，以及内容多久更新一次、出问题由谁维护。适合：正在为 Agent 或声明式代理（通过指令与知识源配置构建的代理）确定知识来源的项目负责人和架构师。

## 解决的典型问题

- 同一类内容该放 SharePoint 还是接入连接器：见「权衡或对比」。
- 外部系统的数据要不要进入索引，以及何时改为实时读取：见「何时用连接器引入外部数据」。
- 知识源确定后按什么顺序确认权限与代理类型：见「选择路径」。

## 适用与不适用

同步型连接器把外部内容索引进 Microsoft Graph（微软统一的数据访问接口），联合连接器通过 MCP（Model Context Protocol，模型上下文协议，让代理连接外部工具与数据的开放标准）实时读取，不做索引。

| 知识源 | 适用 | 不适用 |
|---|---|---|
| SharePoint 文件 | 制度、手册等已在 SharePoint 或 OneDrive 中维护，且有明确责任人 | 文件散落在多个系统，或站点权限尚未理清 |
| 同步型连接器 | 外部内容需要索引，并与 Microsoft 365 内容一起搜索 | 必须读取实时状态，或无人能持续维护连接器 |
| 联合连接器 | 数据不宜复制，需要实时读取源系统内容 | 需要对大量内容做索引式搜索 |
| 外部 API | 需要调用业务系统的查询或操作接口，且团队能维护代码 | 只需读取文件，或已有连接器覆盖该系统 |

## 权衡或对比

Copilot Studio 是微软用于构建代理的平台，Entra ID 是微软的身份与访问管理服务。

| 知识源 | 权限如何跟随 | 更新频率 | 运维责任 | 适用场景 |
|---|---|---|---|---|
| SharePoint 文件 | Copilot Studio 中连接器方式使用提问用户自己的 Entra ID 身份认证，只返回该用户可访问的内容 | 上传方式定时同步，约 4 到 6 小时一次，不能手动触发；连接器方式经 SharePoint 搜索索引读取，新内容索引完成前可能不可见 | 站点与库的内容责任人，加上 Agent 构建者 | 文件已在 SharePoint 中，且希望直接引用原站点内容 |
| 同步型连接器 | 每条索引内容带 ACL（访问控制列表），只展示用户在源系统中已有权限的内容 | 定期检查变更，管理员可设同步频率并触发完整爬取 | 预置连接器由 Microsoft 或合作伙伴维护；自定义连接器由开发者维护 | 多个外部系统的内容需要统一搜索 |
| 联合连接器 | 用户用自己的凭据连接，权限判断交给源系统 | 通过 MCP 实时读取 | 管理员控制开关与人群，源系统负责权限判断 | 数据不宜复制，需要实时读取 |
| 外部 API | 由团队自行设计身份传递与过滤 | 取决于调用时机 | 团队维护代码、接口变更与错误处理 | 需要调用业务接口或执行动作 |

运维责任分三层。租户管理员负责连接器开关、同步范围和人群；内容责任人负责源内容与权限；开发团队负责自定义连接器与外部接口。

### 何时用连接器引入外部数据

外部数据只需要被搜索，且预置连接器已覆盖时，用同步型连接器。管理员在租户中配置同步型连接器，范围覆盖整个组织。用户也可以自助配置，用自己的身份授权后只同步该用户范围内的内容；断开或禁用后，索引内容随之移除。

- 预置连接器数量多，应先在其中查找。接入自定义连接器时，开发者要定义架构、在 Entra ID 注册并编写拉取代码，还需持续维护。官方建议优先使用预置连接器。
- 自定义连接器只能通过租户配置接入，自助配置与联合连接器不支持。
- 在 Copilot Studio 中，Salesforce、ServiceNow、Confluence 和 Zendesk 的非结构化知识源以整个知识库或空间为单位索引，不能选单篇文章。无权限的用户只会收到“no results could be found”。
- 数据不宜复制、需要实时读取，或源系统已经负责权限判断时，改用联合连接器。联合连接器用用户自己的凭据连接，用户还需具备 Microsoft 365 Copilot 许可。
- 若连接器提供写、改、删工具，Copilot 可代用户操作源系统。这类工具默认在每次执行前请用户批准；用户也可以对单个工具设为不再逐次确认。管理员可在 Microsoft Purview（微软的数据安全与合规平台）中审计这些操作。
- Researcher agent（Microsoft 365 Copilot 的研究代理）不支持写、改、删动作，联合连接器在该体验中保持只读。
- 管理员可用“Agent and plugin access”按发布方类型批量开关，并用“User access”与分阶段发布限定人群。

## 选择路径

按下列顺序依次确认，前一步的结论决定后一步怎么做。

1. 内容是否已在 SharePoint 或 OneDrive 中维护，并有明确的内容责任人？是则优先用 SharePoint 知识源，并先检查过度共享，见 [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)。上传方式还需用户具备 Power Apps 或 Dynamics 365 的使用许可，并为代理开启 Dataverse 搜索（Dataverse 是存放上传文件并生成索引的微软数据服务）。
2. 数据在外部系统且预置连接器已覆盖：需要统一搜索时用同步型连接器；数据不宜复制或需要实时读取时用联合连接器。
3. 预置连接器没有覆盖：先确认团队能否长期维护自定义连接器，包括注册、拉取代码与持续维护。能力不足时，改用第 4 步的外部 API，或暂缓接入。
4. 需要调用业务接口的查询或操作，或连接器无法满足实时与权限要求：用外部 API，并按 [Agent 调用业务动作](https://docs.lunalight.top/article/m365-agent-actions) 设计确认、重试、超时与权限。
5. 知识源选定后，记录知识源、权限、同意与数据边界、所有者和支持联系人，再决定用声明式代理还是自定义引擎代理，见 [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)。

## 限制

- 联合连接器的写、改、删能力，官方概览页称只读，联合连接器专页则说明可在用户批准后写入，具体能力与状态以官方页面为准（[Copilot connectors overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview)，[Federated connectors overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-overview)）。
- Copilot Studio 的知识源数量与对象数上限随编排方式和知识源类型变化，具体以官方页面为准（[Knowledge sources summary](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio)，[Unstructured data as a knowledge source](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-unstructured-data)）。
- 外部 API 的身份传递、过滤与运维分工，上述官方页面未涉及，需结合团队的合规与运维要求自行落地。

## 相关页面

- [使用 SharePoint 内容构建权限感知知识 Agent](https://docs.lunalight.top/article/m365-sharepoint-knowledge-agent)：SharePoint 知识源的构建步骤。
- [Agent 调用业务动作：确认、重试、超时、权限与 M365 控制点](https://docs.lunalight.top/article/m365-agent-actions)：外部 API 动作的控制点。
- [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)：选定知识源后的代理类型选择。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：代理访问数据时的身份与权限边界。
- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：接入 SharePoint 前的权限清理。

## 参考来源

- [Copilot connectors overview - Microsoft 365 Copilot connectors | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview)：讲同步型与联合型连接器的区别、ACL 权限过滤、同步机制，以及预置与自定义连接器
- [Federated connectors overview - Microsoft 365 Copilot connectors | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-overview)：讲联合连接器的实时读取、用户身份、写操作批准与管理员控制
- [Knowledge sources summary - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio)：讲 Copilot Studio 的知识源类型、Entra ID 认证与编排方式的差异
- [Unstructured data as a knowledge source - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-unstructured-data)：讲文件上传与 SharePoint 连接器的权限校验、同步频率，以及非结构化连接器的索引粒度
- [Declarative agents for Microsoft 365 Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/overview-declarative-agent)：讲声明式代理的适用场景、构建前需记录的依赖，以及需改用自定义引擎代理的情况
