---
title: Microsoft 365 Copilot 企业部署路线图
slug: m365-deployment-roadmap
category: Microsoft 365 Copilot 与企业智能体 > 部署、采用与价值衡量
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: architecture-playbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements
  - https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance
  - https://learn.microsoft.com/en-us/copilot/adopt/enable-users
  - https://learn.microsoft.com/en-us/copilot/manage/copilot-admin-reports
  - https://adoption.microsoft.com/copilot-chat/success-kit/
---

# Microsoft 365 Copilot 企业部署路线图

企业推广 Microsoft 365 Copilot（现称 Microsoft Copilot）可以按评估、准备、试点、扩展、运营五个阶段推进，每个阶段设门禁条件，全部满足才进入下一阶段。门禁以权限整治和许可前提为基础：Copilot 只基于用户本已有权限访问的数据作答。适合负责推广节奏的项目负责人，以及协调 IT、安全合规与业务部门的实施团队。

## 解决的典型问题

- 每个阶段要达到什么标准才能进入下一阶段：见[阶段与门禁](#阶段与门禁)
- 推广时谁负责哪部分工作：见[角色分工](#角色分工)
- 推广前容易漏掉的前提与风险：见[失败模式](#失败模式)

## 边界

推广范围先由四类前提决定。这些前提决定某个用户能否使用 Copilot，也决定哪些工作要先于许可分配完成。

- 许可与账户：用户需要符合条件的 Microsoft 365 基础订阅和 Microsoft Entra 工作或学校账户（企业或学校分配的身份），并由管理员为其分配 Copilot 许可。基于设备的 Microsoft 365 Apps 许可不支持 Microsoft 365 Copilot。
- 邮箱：邮箱类体验需要 Exchange Online 邮箱（Microsoft 365 的云端邮箱服务），群组邮箱不受支持。
- 网络：放行 Microsoft 365 相关地址、Copilot 端点与整个 `*.cloud.microsoft` 域，并验证到 `*.office.com`、`*.cloud.microsoft` 和 `copilot.cloud.microsoft` 的 WSS（加密的 WebSocket 长连接）连通性。
- 内容来源：Teams 会议需开启转录或录制，Copilot 才能引用会议内容；Loop 与 Whiteboard（Microsoft 365 中的协作应用）需在租户中单独启用；部分功能要求用户有 OneDrive 账户。

### 角色分工

四类角色各有主责。推广计划里每项工作都应有一个明确的负责角色。

| 角色 | 负责的工作 |
|---|---|
| IT | 分配 Copilot 许可，放行网络端点，配置 Copilot controls（管理 Copilot 体验的一组管理员控制项），查看就绪与使用报告 |
| 安全合规 | 整治过度共享（用户可访问的文件与站点超出业务所需），部署默认护栏（可强制执行的默认策略），查看 Microsoft Purview（Microsoft 365 的合规与数据治理服务）审计日志，跟进 AI 相关监管要求 |
| 业务负责人 | 确定试点场景与人员，决定代理（Agent）的使用范围，用使用报告判断业务采用情况 |
| 实施团队 | 配置欢迎邮件与组织消息，开启反馈功能，处理用户问题，维护培训材料 |

## 数据流与组件

采用流程从分配许可开始。分配许可后，系统会发送通知邮件；官方也建议管理员在分配许可时发送欢迎邮件，两者需要区分。之后管理员排定的组织消息（以 Teams 推送的应用内提示）送达用户，用户使用后可以提交反馈，使用报告用于运营复核。

建议的采用顺序如下：

许可分配 → 欢迎邮件 → 组织消息 → 用户使用 → 反馈 → 使用报告 → 运营复核

| 组件 | 作用 | 主要阶段 |
|---|---|---|
| 体验分层 | Copilot Chat（Basic）、Microsoft 365 Copilot（Basic）、Microsoft 365 Copilot（Premium），另有按量计费（按实际用量付费）能力 | 评估 |
| 组织数据接入 | Premium 经 Microsoft Graph（访问 Microsoft 365 数据的统一接口）自动接入组织数据 | 评估、准备 |
| Copilot controls | 管理 Copilot Chat 固定位置、网页搜索 grounding（让回答参考网页内容的设置）、Agent 创建控制与用户访问移除 | 准备、运营 |
| 报告来源 | Microsoft 365 管理中心、Viva Insights Copilot Analytics、Microsoft Purview 审计日志、Power Platform 与 Copilot Studio 分析 | 准备、试点、运营 |
| 用户触达 | 欢迎邮件、组织消息与反馈功能 | 扩展 |

## 关键决策

### 整治的三个支柱

官方蓝图分三个支柱：整治过度共享、设置护栏、满足 AI 相关监管要求。

蓝图建议先快速减少 Copilot 可触达的暴露面，再用护栏加固环境。推荐的管理员动作包括识别高风险站点与文件、必要时临时限制访问、修复访问问题并持续执行护栏。

### 先整治还是先试点

建议把整治放在准备阶段，试点范围在整治之后确定。这样试点中看到的权限状态更接近正式推广时的状态。试点数据范围怎样划定，见[试点数据范围选择](https://docs.lunalight.top/article/m365-pilot-data-scope)。

### 体验分层与计费

Premium 经 Microsoft Graph 自动接入组织数据。Basic 与 Copilot Chat 不能经 Graph 使用组织数据，用户需要上传或打开内容，或使用按量计费的代理方式。

因此，要验证依赖组织内容的体验，建议优先选用 Premium 用户作为试点。试点的人群、指标与退出条件见[试点设计](https://docs.lunalight.top/article/m365-pilot-design)。官方页面列出 Cowork、Code 与 Autopilot 三项能力，使用前需先配置按量计费。评估阶段要决定是否开放这些能力，并写明计费策略。

### 报告与采用指标

报告分四类来源，推广中用途不同。就绪报告覆盖许可资格、应用就绪度与技术阻碍，适合推广前评估。使用报告覆盖采用人数、活跃趋势、应用集成与热门 Agent，适合试点与运营阶段复盘。

管理中心报告页中的 Copilot Dashboard 列出采用率、生产力影响与投资回报率（ROI）指标，但未说明计算方法，不宜直接引用其中的 ROI 数字。试点中三层指标的定义与数据来源见[试点设计](https://docs.lunalight.top/article/m365-pilot-design)。

![Microsoft 365 Copilot 推广五阶段（评估、准备、试点、扩展、运营）与各阶段门禁条件](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-deployment-roadmap-01.png)

### 阶段与门禁

表中列出各阶段的目标、产出和进入下一阶段的门禁条件。门禁依据前面的前提与报告能力确定。

| 阶段 | 目标 | 产出 | 门禁条件 |
|---|---|---|---|
| 评估 | 明确推广目标、体验分层与计费范围 | 体验分层选择、许可与计费策略、就绪报告基线 | 许可与前置许可符合要求；按量计费能力的开放范围已定；推广目标有对应指标 |
| 准备 | 满足前提条件，整治数据权限，设置护栏 | 网络与邮箱配置记录、过度共享整治清单、护栏策略 | 就绪报告无技术阻碍项；高风险站点和文件已处理；反馈功能已启用 |
| 试点 | 在限定人群中验证体验、权限表现与使用习惯（设计细节见[试点设计](https://docs.lunalight.top/article/m365-pilot-design)） | 试点名单与场景清单、使用报告、反馈记录 | 试点用户可见内容符合预期；安全合规确认治理控制生效；使用报告能显示采用人数与活跃趋势 |
| 扩展 | 分批分配许可，推送欢迎邮件与组织消息 | 分批计划、组织消息排期、培训材料 | 上一批采用数据稳定；支持渠道能处理问题；新批次的许可前提已检查 |
| 运营 | 持续监控采用与风险，管理许可与 Agent | 定期使用报告、Agent 清单、治理责任表 | 每期报告有负责人复核；护栏与权限检查有执行记录；Agent 创建范围符合治理规则 |

门禁全部满足才进入下一阶段。缺项时在当前阶段补齐，不跳过门禁。

### 用户触达与反馈

组织消息由管理员在管理中心的 Set up Microsoft Copilot 页面排定，并通过 Teams 向指定人群推送应用内提示。用户若要对回答点赞或点踩并提交日志与截图，需先通过云策略（Cloud policy）或组策略为 Microsoft 365 Apps 启用反馈功能。用户开始使用后，官方建议运行使用报告，查看采用、留存与参与度。

## 失败模式

- 先分配许可、后整治权限：Copilot 只基于用户本已有权限作答，未整治的过度共享会让回答覆盖超出业务所需的内容。
- 忽略前提条件：群组邮箱不支持邮箱类体验，基于设备的 Microsoft 365 Apps 许可不支持 Microsoft 365 Copilot，网络端点未放行会影响连通性。
- 会议与协作内容缺失：Teams 会议未开启转录或录制时，Copilot 无法引用其内容；Loop 与 Whiteboard 未单独启用时，相关体验无法使用。
- 反馈通道未开：用户无法对回答点赞、点踩或提交日志与截图，问题难以回收。
- 日常使用全局管理员：查看管理中心报告需要 AI Administrator 角色，官方建议采用权限最小的角色，避免日常使用全局管理员。
- 护栏只配置一次：蓝图建议持续执行护栏，因此需要定期检查新增的站点与文件是否符合策略。
- 把 Dashboard 的 ROI 直接汇报：指标计算方法未说明，直接汇报容易误导决策。

## 限制

- 现有官方页面没有给出评估、准备、试点、扩展、运营五个阶段，也没有门禁条件、试点用户选择和分批扩展的指引。阶段、门禁与采用顺序是建议的推广设计，官方并未发布这一流程。
- 官方已将 Microsoft 365 Copilot 更名为 Microsoft Copilot。产品名称、体验分层与功能状态变化较快，具体能力与状态以官方页面为准：[What is Microsoft Copilot?](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)
- 不涵盖中国区的部署与功能差异。
- Copilot Chat Success Kit 页面只列出准备租户、管理员控制、培训材料和入职邮件模板等主题，不涉及阶段划分。

## 相关页面

- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：各体验与组件的边界速查，可用于评估阶段对照。
- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：评估阶段的选型输入。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：推广前提中权限概念的依据。
- [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)：组织数据进入回答的路径。
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：中国区地域边界的单独讨论。
- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：准备阶段的总表，可对照整治与前提检查项。
- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：准备阶段的数据整治方法与报表用法。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：准备与试点阶段的安全门禁。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：Agent 的身份与权限控制。
- [试点用户、业务场景与许可证选择](https://docs.lunalight.top/article/m365-pilot-selection)：试点阶段的人员与场景输入。
- [试点数据范围选择：站点、库与部门](https://docs.lunalight.top/article/m365-pilot-data-scope)：试点阶段的数据源划定。
- [试点设计：目标、范围、退出条件与 Go/No-Go](https://docs.lunalight.top/article/m365-pilot-design)：试点阶段的指标、时长、退出条件与判定。
- [Microsoft 365 Agent 构建方式选型](https://docs.lunalight.top/article/m365-agent-build-options)：扩展阶段前选择 Agent 构建方式。

## 参考来源

- [What is Microsoft Copilot? | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：体验分层、组织数据接入、按量计费能力、Copilot controls、采用报告
- [Microsoft Copilot requirements | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements)：许可、邮箱、网络与功能前提
- [Secure & Governed Data Foundation for Microsoft Copilot - Foundational Deployment Guidance | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance)：三个支柱、过度共享整治与护栏动作
- [Welcome users, create organizational messages, and enable feedback for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/adopt/enable-users)：欢迎邮件、组织消息、反馈启用与使用报告
- [Microsoft Copilot reports for IT admins | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/manage/copilot-admin-reports)：报告来源、就绪与使用报告、管理角色
- [Copilot Chat Success Kit, from Microsoft Adoption](https://adoption.microsoft.com/copilot-chat/success-kit/)：准备租户、管理员控制、培训材料与入职邮件模板等主题
