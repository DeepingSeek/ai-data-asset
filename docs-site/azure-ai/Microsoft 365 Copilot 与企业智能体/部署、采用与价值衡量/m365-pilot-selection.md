---
title: 试点用户、业务场景与许可证选择
slug: m365-pilot-selection
category: Microsoft 365 Copilot 与企业智能体 > 部署、采用与价值衡量
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options
  - https://learn.microsoft.com/en-us/copilot/plan/compare-copilot-e3-e5-e7
  - https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses
  - https://learn.microsoft.com/en-us/microsoft-365/admin/manage/assign-licenses-to-users
  - https://adoption.microsoft.com/en-us/copilot/
---

# 试点用户、业务场景与许可证选择

试点应选一组权限已整理、流程清楚、有人愿意反馈的用户，在一到两个可衡量的场景上验证。Copilot 的回答遵循每位用户已有的权限，所以数据权限是否就绪应先于选人判断，许可证则在选人之后确定。

适合：负责试点名单、场景和许可证分配的 IT 管理员与业务负责人。

## 解决的典型问题

- [哪些情况不宜先试点](#适用与不适用)：判断团队是否具备试点条件。
- [怎样选人与选场景](#权衡与对比)：用评分表选用户，用三条标准选场景。
- [许可证如何分配](#许可证选择的结构性考虑)：区分按用户与按组分配，并核对前置许可。

## 适用与不适用

| 情形 | 判断 | 理由 |
|---|---|---|
| 敏感文件权限未整理，过度共享较多 | 不宜先试点 | 回答只呈现用户有权访问的内容，权限范围可能超出业务需要 |
| 没有人负责收集反馈 | 不宜先试点 | 无法判断试点效果 |
| 说不清要衡量的业务结果 | 不宜先试点 | 试点结束时缺少扩大的依据 |
| 试点组含嵌套组，或用户缺少使用地点 | 先修复再试点 | 嵌套组成员不获得许可，缺少使用地点可能导致分配失败 |
| 权限已整理，流程清楚，并有人愿意带动同事 | 适合先试点 | 前提齐备，结果更容易解释 |

## 权衡与对比

### 选人标准

champion 指在团队中推动使用、收集反馈的内部推广者。Microsoft Adoption 的 Copilot 资源提供了 Champions Community，但没有给出选人标准。建议用下表评分，每项 1 到 5 分，合计分高者优先。

| 维度 | 得 5 分的情形 | 得 1 分的情形 |
|---|---|---|
| 岗位角色 | 常在 Word、Excel、PowerPoint 或 OneNote 中工作 | 很少使用这些应用 |
| 数据敏感度 | 所接触数据的权限已整理 | 接触高敏感数据，权限未整理 |
| champion 意愿 | 愿意反馈，并能带动同事 | 不愿参与反馈 |
| 与现有流程的距离 | 流程主要在 Office 应用中完成 | 需要跨多个系统改造流程 |

### 选场景标准

官方文档未给出选场景的方法，建议按三条标准判断。

- **价值可衡量**：试点前后有可比的指标，用量报告可跟踪采用趋势。
- **数据已就绪**：场景依赖的站点与文件已经整理，因为 Copilot 的访问范围由用户权限决定；站点与库的划定方法见[试点数据范围选择](https://docs.lunalight.top/article/m365-pilot-data-scope)。
- **风险可控**：可用 SharePoint Advanced Management（SharePoint 的高级管理能力）减少过度共享，并用 Microsoft Purview（微软的数据安全与合规平台）给内容加标签并做审查。

数据范围的划定方法见[试点数据范围选择](https://docs.lunalight.top/article/m365-pilot-data-scope)。

### 许可证选择的结构性考虑

Copilot 体验分三档，下表列出各档适合验证的内容。接地（grounding）指回答以组织数据为依据。只有 Premium 附加项会通过 Microsoft Graph（微软的组织数据接口，为提示词带入邮件、文件、会议和日历等上下文）自动接地，Basic 层级需要用户上传文件，或在 Outlook 与 Teams 中打开内容，或使用按量付费的 Agent。

| 层级 | 适合验证的内容 |
|---|---|
| Copilot Chat（Basic），无附加项 | 基础体验，依赖用户自行提供内容 |
| Microsoft 365 Copilot（Basic） | Office 应用内的辅助功能，缺少完整的 Graph 接地 |
| Microsoft 365 Copilot（Premium） | 依赖组织数据的业务场景 |

Microsoft 365 E3、E5、E7 是企业订阅套件，三者在 Copilot 与治理能力上不同。E3 与 E5 把 Copilot 作为附加项，E7 则包含 Copilot 与 E5 级能力。SharePoint Advanced Management 在 E3 与 E5 上需要 Copilot 附加项，在 E7 上包含在 Copilot 许可中。

分配许可时需要注意几点。

- **分配方式**：许可可在 Microsoft 365 管理中心按用户分配，也可按基于组的许可分配，组成员自动获得。分配至少需要 License Administrator 或 User Administrator 角色。官方文档描述的是按组和按用户分配，未提到按岗位属性自动分配，因此按角色试点时需要先把角色映射为组。
- **试点组保持扁平**：基于组的许可不支持嵌套组，只有第一层组的成员获得许可。
- **前置许可与使用地点**：附加项要求用户具备符合条件的前置基础许可，可用的基础计划因商业、美国政府和教育订阅而异。分配许可前需要为用户设置使用地点（用户所在的国家或地区），未单独设置的用户在基于组的许可中会继承租户位置。
- **失败与迁移**：常见失败原因是许可证不足、服务计划冲突和使用地点不受支持。错误与问题（Errors & issues）视图会列出失败用户和原因，修复后可在该视图重新处理。迁移用户时，先加入目标组并确认许可，再移出原组，以避免访问中断。
- **退出试点**：移除许可后，Exchange Online 数据会在 30 天后删除。OneDrive 文件不会因移除许可而删除，除非用户账号被删除。

## 选择路径

1. 确定目标与指标。选定一到两个场景，写明对比指标。管理试点可使用 AI Administrator 角色，它以最小权限管理 Copilot 与 AI 功能。
2. 检查数据与权限。针对选定场景检查过度共享风险，试点数据范围按[试点数据范围选择](https://docs.lunalight.top/article/m365-pilot-data-scope)划定。
3. 按评分表选人，并确认每人都有使用地点，且满足前置许可要求。
4. 为每个角色建立扁平的试点组，按组分配许可，再处理错误与问题视图中的失败项。
5. 用用量报告和场景指标评估试点，按[试点设计](https://docs.lunalight.top/article/m365-pilot-design)中的 Go/No-Go 判定（在阶段节点决定继续推进还是停止）决定扩大、调整或退出。

## 限制

- 具体能力、许可条件与功能状态以官方页面为准，例如 [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) 与 [Copilot 许可选项](https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options)。
- 不宜先试点的判断、评分表与选场景标准属于建议做法，官方没有以此形式规定。
- 中国区的许可可用性与前置许可不在这里讨论。

## 相关页面

- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：试点前需要确认的技术准备项目。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：回答可访问的数据范围由哪些权限决定。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：试点期间的标签与审查设置。
- [试点数据范围选择：站点、库与部门](https://docs.lunalight.top/article/m365-pilot-data-scope)：试点数据源的纳入、排除与整改顺序。
- [试点设计：目标、范围、退出条件与 Go/No-Go](https://docs.lunalight.top/article/m365-pilot-design)：试点的指标、时长、退出条件与 Go/No-Go 判定。
- [Microsoft 365 Copilot 企业部署路线图](https://docs.lunalight.top/article/m365-deployment-roadmap)：试点之后如何扩大部署。

## 参考来源

- [What is Microsoft Copilot?](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：讲 Copilot 的体验层级、Graph 接地、权限与治理控制、用量报告与 AI Administrator 角色
- [License Options for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options)：讲附加项的前置许可、订阅范围与按用户分配
- [Compare Copilot in E3, E5, and E7](https://learn.microsoft.com/en-us/copilot/plan/compare-copilot-e3-e5-e7)：讲 E3、E5、E7 中 Copilot 的获得方式与治理能力差异
- [Assign or unassign licenses to a group in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses)：讲基于组的许可、嵌套组限制、使用地点、失败处理与迁移顺序
- [Assign or unassign licenses for users in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/assign-licenses-to-users)：讲分配所需角色、错误与问题视图、移除许可后的数据保留
- [Copilot adoption hub (Microsoft Adoption)](https://adoption.microsoft.com/en-us/copilot/)：讲按角色组织的采用资源与 Champions Community
