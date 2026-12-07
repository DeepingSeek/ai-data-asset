---
title: SharePoint 与 OneDrive 过度共享风险评估
slug: m365-oversharing-assessment
category: Microsoft 365 Copilot 与企业智能体 > 租户与数据准备
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance
  - https://learn.microsoft.com/en-us/sharepoint/data-access-governance-reports
  - https://learn.microsoft.com/en-us/sharepoint/data-access-governance-site-permissions-report
  - https://learn.microsoft.com/en-us/sharepoint/site-access-review
  - https://learn.microsoft.com/en-us/sharepoint/restricted-access-control
  - https://learn.microsoft.com/en-us/sharepoint/data-access-governance-sharing-links-report
---

# SharePoint 与 OneDrive 过度共享风险评估

过度共享评估用于找出 SharePoint 与 OneDrive 中访问范围超过实际需要的站点和文件，并交给站点负责人逐站整改。原因在于 Microsoft 365 Copilot 基于用户本来就有权访问的数据生成回答，访问范围过宽的内容同样可能进入回答。适合：持有管理员权限、能与站点负责人协作整改、计划在试点或全面部署前清理权限的 IT 与数据治理团队。

## 解决的典型问题

- 哪些站点和文件对全组织或匿名开放：见[编号步骤](#编号步骤)的前两步
- 整改先从哪里开始，由谁处理：见[编号步骤](#编号步骤)的第四步
- 整改后怎么确认有效，报表异常时怎么办：见[验证](#验证)与[排错](#排错)

## 前提

- **管理员权限**：执行人需要具备 SharePoint 管理员角色，才能查看数据访问治理报表，并能对站点发起访问审阅。
- **报表能力**：快照报表反映生成时的站点权限状态，数据可能滞后于生成时间。活动报表追踪近期的共享与授权行为（统计窗口见[限制](#限制)），包括共享链接的创建和宽泛授权。两者要对照使用，快照作为基线，活动报表说明基线之后发生了什么。
- **评估范围已定义**：列出要评估的站点、文档库，以及 OneDrive 账户范围。OneDrive 的覆盖方式与站点不同，见[限制](#限制)。
- **站点负责人名单**：整改要交给站点负责人处理，名单要先确认。
- **配套能力**：官方页面说明 SharePoint Advanced Management（SAM，SharePoint 的高级管理能力）随 Microsoft Copilot 许可证提供，用于管理共享与访问，并支持治理工作。Microsoft Purview 是配套的数据安全与合规平台，用于防止数据丢失、管理内部风险并满足合规要求。

## 编号步骤

1. **划定评估范围（站点、库）。** 快照报表中的“站点权限总览”列出站点的权限状态。页面只展示权限用户数较多的一部分站点，完整数据可导出 CSV 离线分析；处于无访问（NoAccess）锁定状态或归档状态的站点不纳入，因为无法读取角色和组信息。首轮按业务线或敏感度划定范围。

2. **找出组织范围与匿名共享链接。** 运行共享链接活动报表（需要手动运行，完成可能需要最多 24 小时）。报表把链接分为三类：“Anyone”链接、“组织内用户（People in the organization）”链接，以及与组织外人员共享的“特定人员”链接。每个站点还会显示适用的策略，包括敏感度标签、非托管设备控制、站点外部共享设置和主要管理员，便于判断风险。

3. **识别“所有人（外部用户除外）”等宽泛授权。** 报表把“所有人（外部用户除外）”（Everyone except external users，简称 EEEU）和 Everyone 作为两类宽泛授权计数。站点权限总览中的用户数会展开组并去重，但创建匿名或组织内链接、授予 EEEU 访问只形成潜在暴露，不会立即增加计数，所以还要结合链接报表。EEEU 与 Everyone 的计数不含隐藏系统组（SharePoint 内部使用的系统组，例如经典发布站点的 Style Resources Reader 组）中的权限，这类权限通常是设计所需，不应直接当作过度共享，逐条确认后再决定是否整改。

4. **选择整改动作。** 决定整改动作时可考虑三项因素：暴露内容的敏感度、受影响内容的数量，以及对用户工作流的干扰。补救动作分为两类：

| 动作 | 适用情况 | 注意 |
| --- | --- | --- |
| 站点访问审阅 | 站点有明确负责人，需要其判断 | 管理员看不到文件级明细，由负责人处理 |
| 受限访问控制（RAC） | 高敏感站点需要立即收紧 | 生效与 Copilot 体现需要时间 |

管理员发起站点访问审阅，可直接在报表界面选择站点。批量发起的站点数量有上限，超出时需使用 PowerShell。系统邮件通知站点负责人，邮件会针对具体问题（如 EEEU 共享、共享链接或权限基线），并附上管理员自定义的说明。负责人可以从组中移除 EEEU，或管理访问、删除链接，完成后提交“完成审阅”并附备注，状态回传给管理员。

受限访问控制（Restricted Access Control，RAC）把站点访问限制在指定的控制组内。启用后，不在控制组内的用户即使原本有权限或持有共享链接，也无法访问站点或内容，组织范围搜索和 Copilot 同样遵守该策略。将用户加入控制组不会自动授予站点权限，用户必须同时具备内容权限和控制组成员身份。

5. **复查。** 整改后重新生成快照与活动报表，对照基线确认 EEEU 计数和共享链接是否下降。微软建议快照报表按季度运行、活动报表按月运行。重新运行有间隔限制，所以复查要按节奏排期，不宜临时反复运行。

![宽泛授权判定后按隐藏系统组与敏感内容分流为高、中、低整改优先级](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-oversharing-assessment-01.png)

## 验证

这些做法是建议，官方页面没有给出固定的验证流程。

- **按权限差异抽样**：每类敏感度选取若干站点，用不同权限的测试账户（站点成员、无权限的普通员工、站点负责人）尝试打开内容和搜索。
- **检查 RAC 站点的搜索结果**：等待搜索索引更新后再测试，大站点更新更慢。
- **在 Copilot 中验证**：用无权限账户提问，确认回答没有引用已收紧的内容。收紧的策略传导到 Copilot 需要一段时间，测试前先留出等待时间。
- **对照报表**：整改站点在后续快照中 EEEU 计数下降，共享链接活动报表中对应类别减少。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 报表长时间没有结果 | 首次生成耗时较长，之后的报表通常在一天内完成 | 等待完成后再查看，不要反复触发 |
| 报表与最新权限不一致 | 数据可能比生成时间滞后 | 以报表生成时间为准，整改后重新生成再判断 |
| 站点未出现在报表中 | 站点处于无访问锁定状态或归档状态 | 确认站点状态，恢复访问后重新运行 |
| 人数不少但看不到对应链接 | 人数会展开组并去重，链接不计入人数 | 改看共享链接报表 |
| EEEU 或 Everyone 出现在隐藏系统组中 | 隐藏系统组不计入计数，部分属于设计需要 | 逐条确认用途，不直接整改 |
| 已收紧的内容仍出现在搜索或 Copilot 中 | 策略生效与索引更新有延迟 | 等待索引更新，大站点等待更久 |

权限显示与预期不符时，先确认三项：报表生成时间、站点是否在评估范围内、相关权限是否属于隐藏系统组。三项都排除后，对照官方页面的报表说明重新判断。

## 回滚或清理

- **撤销链接前先通知**：撤销匿名或组织链接前，先通过站点负责人通知已知使用者，并留下通知记录。
- **记录变更**：每次改动记录站点、动作（移除 EEEU、删除链接、启用 RAC）、时间、执行人和负责人的回复。Microsoft Purview 审计会记录施加、移除和修改控制组等操作，可与变更记录对照。
- **回退 RAC**：移除控制组限制时，使用 Set-SPOSite 的 ClearRestrictedAccessControl 参数。回退后，搜索和 Copilot 的结果可能需要一段时间才会更新，应在测试中确认。
- **清理控制组**：负责人确认整改完成后再移除控制组，避免在整改过程中中断访问。

## 限制

- 由世纪互联运营的 Microsoft 365 租户无法使用数据访问治理报表和站点访问审阅，即使有相应许可证。这类租户的替代做法不在此展开，可参考[中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)。
- 使用高级许可的管理员可查看部分数据访问治理报表，但看不到快照报表，也不能执行补救动作。
- OneDrive 的覆盖情况需单独处理：站点权限总览覆盖 SharePoint 与 OneDrive 站点，共享链接活动报表只覆盖 SharePoint 站点，OneDrive 的共享链接数据需通过 PowerShell 获取。站点访问审阅不支持 OneDrive 账户。
- 共享链接报表的统计窗口以报表界面显示的范围为准。相关说明中分别写作近 28 天和近 30 天。
- 具体能力与状态以官方页面为准：[Data access governance reports for SharePoint sites](https://learn.microsoft.com/en-us/sharepoint/data-access-governance-reports)。

## 相关页面

- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：评估开始前需要确认的租户条件。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：Copilot 如何沿用用户已有的权限。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：敏感度标签、审计与整改的配套治理。
- [使用 SharePoint 内容构建权限感知知识 Agent](https://docs.lunalight.top/article/m365-sharepoint-knowledge-agent)：整改后的站点内容如何被 Agent 使用。
- [Microsoft 365 Copilot 企业部署路线图](https://docs.lunalight.top/article/m365-deployment-roadmap)：评估结果在部署节奏中的位置。

## 参考来源

- [Secure & Governed Data Foundation for Microsoft Copilot - Foundational Deployment Guidance | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance)：讲蓝图的三个支柱、管理员动作与 SharePoint Advanced Management
- [Data access governance reports for SharePoint sites - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/data-access-governance-reports)：讲快照与活动报表、补救动作、适用范围与许可限制
- [Data access governance reports - get site permission states snapshot report for SharePoint sites - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/data-access-governance-site-permissions-report)：讲站点权限总览的运行规则、字段含义与导出
- [Initiate site access reviews for Data access governance reports - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/site-access-review)：讲站点访问审阅的发起、通知与回传流程
- [Restrict SharePoint site access with Microsoft 365 groups and Microsoft Entra security groups - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/restricted-access-control)：讲受限访问控制的生效、搜索与 Copilot 延迟、审计与回退
- [Data access governance reports - get sharing links activity report for SharePoint sites - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/data-access-governance-sharing-links-report)：讲共享链接的三类划分、策略显示与运行限制
