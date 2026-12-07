---
title: Agent 测试、评测、发布与版本管理
slug: m365-agent-test-release
category: Microsoft 365 Copilot 与企业智能体 > Agent 构建与扩展
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-create
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels
  - https://learn.microsoft.com/en-us/power-platform/alm/overview-alm
  - https://learn.microsoft.com/en-us/power-platform/alm/pipelines
  - https://learn.microsoft.com/en-us/power-platform/alm/delegated-deployments-setup
---

# Agent 测试、评测、发布与版本管理

Agent 上线前，先用固定测试集检查回答，再按 Dev、Test、Prod（分别指开发、测试与生产环境）的顺序经审批发布。发布时同时保留可回退的旧版本。

适合：用 Copilot Studio（微软的 Agent 构建平台）开发 Agent，并需要在开发、测试与生产环境之间留存审批记录的团队。

## 解决的典型问题

- 测试集的字段与判定规则：见“测试集设计”。
- 发布前的审批环节与 Agent 在环境间的流转：见“发布审批与环境流程”。
- 发布后出现问题，回滚并确认结果：见“回滚与清理”。

## 前提

- Agent 已在 Copilot Studio 中创建，并有可用于测试的开发环境。
- 参与 ALM（应用生命周期管理，指方案从开发到运维的全过程管理）的每个环境都包含 Dataverse 数据库（Power Platform 的数据存储）。
- 方案（Power Platform 中打包组件、在环境之间迁移的单位）建议保存在源代码管理中作为可信来源，并可借助 Azure DevOps 或 GitHub 等 CI/CD（持续集成与持续部署）平台自动化构建、测试与部署。
- 测试与生产环境的连接、连接引用（方案中指向连接的组件）与环境变量须事先规划好。

## 测试集设计

测试集是一组固定的问题、期望回答与判定规则，用来重复检查 Agent 的回答。单响应测试集（single response test set）中，每条用例是一个不带上下文的问题，直接发给 Agent 运行。下表列出一条用例需要确定的四项内容。

| 字段 | 写什么 | 说明 |
|---|---|---|
| 输入 | 发给 Agent 的问题 | 导入文件的列名为 Question，每条问题有长度上限 |
| 期望 | 期望回答 | 导入时列名为 Expected response，导入可留空，但匹配、相似度与语义比较方法需要它 |
| 权限角色 | 运行测试的账号角色 | 测试以登录用户的连接运行，建议记录角色，便于复现权限结果 |
| 判定 | 通过或失败的规则 | 见表后说明 |

判定方法包括通用质量（无需期望回答）、语义比较、文本相似度、精确匹配、关键词匹配、能力调用、分类与内容安全。通用质量、语义比较与文本相似度给出得分，其余方法给出通过或失败。部分方法需要创建者设置通过分数，官方页面没有统一阈值，发布门槛由团队自行设定。

用例可以手工编写，也可以从 CSV 文件导入，或从测试对话、知识源、主题与分析主题生成。在测试对话中发送过的问题，可以复用为自动化测试集。

自动化测试以登录用户的连接运行，账号必须有权访问用例涉及的认证知识源或工具。生成的用例可能包含该账号可见的敏感数据。建议测试集与结果文件只分享给有权限的人。

## 发布审批与环境流程

流水线（pipelines，Power Platform 内置的分阶段部署功能）为每次部署请求创建一次导出。同一个产物依次经过各阶段，因此定制内容不能跳过测试或审批。

1. 在开发环境修改 Agent，并把包含该 Agent 的方案保存到源代码管理。Agent 可作为组件包含在方案中。
2. 在开发环境运行测试集并记录结果。建议未通过的用例先修复或说明原因，再发起部署。
3. 发起从开发到测试环境的部署请求。部署前验证会标记缺失的依赖项，并检查连接与环境变量。
4. 审批通过后部署到测试环境。若使用委派部署，部署以服务主体（代表应用运行的身份）或阶段负责人的身份运行，不由发起部署的制作者直接执行。每次委派部署都保持待审批状态，直到获得批准。
5. 在测试环境完整运行测试集。建议全部通过后再发起到生产环境的部署请求，并经同样的审批。
6. 在生产环境发布 Agent。发布会把最新内容推送到所有已连接渠道，未发布的编辑对用户不可见。
7. 先发布给自己，测试已发布的版本，再扩大到 Teams 或 Microsoft Copilot。Demo 网站只用于收集干系人反馈，不用于生产。

审批通常由 Power Automate（微软的流程自动化服务）的 OnApprovalStarted 流程调用 UpdateApprovalStatus 动作完成，也可以使用自定义审批步骤。审批人必须与阶段配置的委派人为同一身份。

若委派给服务主体，配置人须拥有该企业应用在 Microsoft Entra ID（微软的身份与访问管理服务）中的所有权。阶段负责人必须是已登录的个人用户，不能是团队，审批也须由同一身份完成。

![Agent 从 Dev 测试经部署前验证与审批到 Test 与 Prod 发布的流程，以及发布后回滚的红色虚线路径](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-agent-test-release-01.png)

## 版本管理

流水线开启重新部署历史版本的设置后，可以从运行历史重新部署过去的方案版本。未开启时，只能部署或导入更高的方案版本。

ALM 治理涵盖部署控制、变更跟踪、审查、审计与回滚。建议每次发起部署前，在源代码管理中记录方案版本、对应的测试结果与审批人，使每个发布版本都能追溯。

## 验证

- 测试面板用于设计时检查，显示触发了哪些主题与节点。
- 发布后，在 Teams 等渠道验证计时器与无活动触发的事件。
- 发布后，已有会话保留旧内容，新会话使用最新已发布版本。Teams 等持久通道可能需要发送重新开始命令，或等待更长时间。
- 建议发布后用同一测试集重跑，并与发布前的记录对比。结果一致，且渠道中的新会话给出新回答，才算发布完成。

## 排错

| 现象 | 可能原因 | 处理 |
|---|---|---|
| 测试面板正常，Teams 中定时事件未触发 | 用例只在测试面板中验证 | 发布后在 Teams 中验证，见“验证” |
| Teams 中仍是旧回答 | 已有会话保留旧内容 | 发送重新开始命令，或开启新会话 |
| 部署前验证提示缺失依赖 | 依赖项、连接或环境变量不完整 | 补齐后重新发起部署请求 |
| 委派部署无法批准 | 审批人与阶段委派人不一致，或阶段负责人是团队 | 由阶段配置的个人用户审批，负责人改为个人 |
| 测试用例结果异常，且涉及认证知识源 | 运行账号没有访问权限 | 换用有权限的账号复跑 |
| 通过流水线部署较低的方案版本 | 未开启重新部署历史版本的设置，只能部署更高版本 | 手动提高方案版本后重新导入，见“回滚与清理” |
| 找不到历史测试结果 | 结果生成后未及时导出 | 今后在生成后及时导出为 CSV，见“回滚与清理” |

## 回滚与清理

回滚步骤如下。

1. 确定要回退到的方案版本，并在源代码管理中找到该版本的记录。流水线为每次部署保存托管（锁定的部署版本）与非托管（可编辑的源版本）导出。
2. 若流水线已开启重新部署历史版本的设置，选择旧方案版本，经同样审批后部署到目标环境。
3. 若未开启该设置，官方页面给出的变通办法是下载导出文件，修改 solution.xml 中的版本号，再手动导入。
4. 回退后在目标环境运行同一测试集，并与回退前的记录对比。结果不一致时，不宣布回滚完成。
5. 按“验证”一节检查已发布版本与渠道表现。

清理要点如下。

- 测试结果应及时导出为 CSV 文件留存。
- 保存的对话快照是 zip 文件，内含对话诊断与 Agent 内容，官方页面提示其中可能有敏感信息。建议分享前检查内容，用完后删除副本。
- 不再使用的测试集与导出文件，删除前确认无人依赖。

## 限制

- 测试面板不能完全复现已发布渠道的行为，计时器与无活动触发的事件可能不触发。
- 测试结果在 Copilot Studio 中只保留有限时间。
- 流水线一次部署请求只包含一个方案，不能跨租户部署，跨租户场景官方推荐 Azure DevOps 或 GitHub。流水线部署不包含 Dataverse 表数据。

## 相关页面

- [Microsoft 365 Agent 构建方式选型](https://docs.lunalight.top/article/m365-agent-build-options)：先确定构建方式，再进入测试与发布流程。
- [Agent 调用业务动作：确认、重试、超时、权限与 M365 控制点](https://docs.lunalight.top/article/m365-agent-actions)：动作类用例的判定依据与失败处理。
- [管理中心职责边界](https://docs.lunalight.top/article/m365-control-plane-boundary)：环境拓扑与 DLP（数据丢失防护）分组的说明见该页。
- [Agent 注册、清单、责任人与生命周期治理](https://docs.lunalight.top/article/m365-agent-lifecycle)：发布记录与责任人的登记方式。
- [Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident)：发布后出现事件时的处置步骤。
- [Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：审批记录与部署记录可用的证据形式。

## 参考来源

- [Test your agent - Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot)：讲测试面板的用途与局限，以及测试对话如何复用为测试集。
- [Create a single response test set - Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-create)：讲测试集的字段、导入格式、判定方法、账号连接与结果保留。
- [Key concepts - Publish and deploy your agent - Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels)：讲发布机制、会话生效方式，以及先测试后扩大的顺序。
- [Application lifecycle management (ALM) with Microsoft Power Platform](https://learn.microsoft.com/en-us/power-platform/alm/overview-alm)：讲方案、Dataverse、源代码管理与 ALM 治理。
- [Overview of pipelines in Power Platform](https://learn.microsoft.com/en-us/power-platform/alm/pipelines)：讲流水线的导出与阶段顺序、部署前验证、回滚方式与范围限制。
- [Deploy pipelines as a service principal or pipeline owner](https://learn.microsoft.com/en-us/power-platform/alm/delegated-deployments-setup)：讲委派部署、审批流程与审批身份要求。
