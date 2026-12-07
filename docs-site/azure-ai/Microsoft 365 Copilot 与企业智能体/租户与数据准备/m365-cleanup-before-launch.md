---
title: 上线前是否需要清理历史数据
slug: m365-cleanup-before-launch
category: Microsoft 365 Copilot 与企业智能体 > 租户与数据准备
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance
  - https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery
  - https://learn.microsoft.com/en-us/sharepoint/site-lifecycle-management
  - https://learn.microsoft.com/en-us/sharepoint/inactive-site-policy
  - https://learn.microsoft.com/en-us/sharepoint/site-ownership-policy
  - https://learn.microsoft.com/en-us/microsoft-365/archive/archive-setup
---

# 上线前是否需要清理历史数据

上线前是否清理历史数据，由站点风险和责任人情况决定，一般不做全量清理。高风险站点先收窄访问范围再上线；所有者缺失或不足的站点先补齐所有者；其余站点保留内容，纳入常规治理。判断时先看访问范围是否过宽、责任人是否明确，数据量只是次要因素。适合：负责试点或正式开放决策的 IT 与数据治理负责人，以及需要确定上线前处理范围的站点负责人。

## 解决的典型问题

- 高风险站点该先清理还是先收窄访问：见「选择路径」的第一步和第二步。
- 没有所有者或所有者已离职的站点如何处置：见「选择路径」的第三步。
- 不做全量清理时还能用什么控制：见「权衡与对比」中的替代控制表。

## 适用与不适用

| 适合先处理 | 不适合先处理 |
| --- | --- |
| 高风险站点访问范围宽，且含敏感内容 | 内容有效、责任人明确，访问范围与职责相符 |
| 站点没有所有者，或所有者已离职 | 仍在使用，且所有者数量满足策略要求 |
| 长期无人访问，且不在试点范围内 | 已进入试点范围并完成权限复核 |

两列的划分依据是风险与责任人两项。

## 权衡与对比

三种做法各有代价，组织可以组合使用。

| 做法 | 收益 | 代价 |
| --- | --- | --- |
| 先清理再上线 | 历史内容少，结果更干净 | 周期长，清理中可能误删仍有用的内容 |
| 先收窄访问再上线 | 减少 Copilot 可接触的内容范围 | 组织搜索和 Copilot 可用的内容随之减少 |
| 不清理，只补所有者和策略 | 责任清楚，内容不动 | 内容仍按现有权限可访问 |

不做全量清理时，可用下列三类站点级控制替代，它们的限制各不相同。

| 控制 | 作用 | 限制 |
| --- | --- | --- |
| Restricted Content Discovery（限制可发现性） | 限制站点内容在组织搜索和 Copilot 回答中的可发现性 | 不改变现有权限，也不从搜索索引中删除内容 |
| 站点所有者策略 | 找出所有者数量不足的站点，并通知补齐 | 只读、锁定等强制动作仅针对零所有者站点（没有任何所有者的站点） |
| 不活跃站点策略 | 对闲置站点只读或存档 | 只读站点需要租户管理员解锁；存档站点只有租户管理员能重新激活 |

## 选择路径

Microsoft 的基础部署指引主张先减少 Copilot 可接触的内容范围（即暴露面），再加固环境。按下列顺序处理：

1. **按风险定级**：访问范围含全组织或外部共享链接，且内容敏感的站点属于高风险；访问范围合理，但所有者不足或内容明显过期的属于中风险；内容有效、责任人明确的属于低风险。上线前，高风险站点收窄访问范围，中风险站点补齐所有者，低风险站点纳入常规治理。

2. **高风险站点先临时限制可发现性**：Restricted Content Discovery 是站点级设置，可限制站点内容在组织搜索和 Copilot 回答中的可发现性，适合作为复核期间的临时控制，且只用于必要站点。大站点的生效时间可能超过一周，需要预留窗口。收窄访问范围需要单独调整权限。

3. **所有者缺失的站点先定所有者**：
   - 站点所有者策略可设定每个站点的最少所有者或管理员数量，不满足时生成报告并通知相关人员。
   - 所有者或管理员离职时，其经理会收到站点需要所有者的通知。系统在离职 30 天后删除用户信息，超过 30 天后可能无法发送此类通知，因此离职要及时处理。若所有者经 Microsoft 365 组添加，Teams 站点不会发送该通知，需人工检查。
   - 运行策略前，要先修正因删除并重建账户造成的用户 ID 不匹配，否则所有者判定可能不准确。
   - 有所有者的站点先收到提醒，三次通知后进入三个月冷静期。

4. **长期不活跃站点先报告再选动作**：先用模拟模式运行策略，它只生成报告。确认名单后再切换为正式模式，按计划运行并发送通知。站点生命周期策略只通知所有者和管理员，并执行配置的动作，本身不删除站点。
   - 不活跃判定综合 SharePoint、Teams、Viva Engage（微软的企业社交平台）和 Exchange 的活动。编辑文件会重置状态，只点击邮件中的站点链接不算活动。
   - 所有者点击通知邮件中的“认证站点”（即确认站点仍在使用）后，策略在一年内不再检查该站点。
   - 三次月度通知无响应后，可选择不处理、只读，或只读一段时间后存档（Archive）；只读期可配置为 3、6、9 或 12 个月。
   - 报告列出超过六个月不活跃的站点，可下载 CSV 并筛出未处理的站点。

5. **存档与上线前复核**：
   - Microsoft 365 Archive（存档功能）需要 SharePoint 管理员或全局管理员角色，并在 Microsoft 365 管理中心开启。开启后，管理员可在 SharePoint 管理中心存档站点。
   - 上线前复核三项：高风险站点已收窄访问，没有零所有者站点（没有任何所有者的站点），不活跃站点已进入报告或处置。如需删除，先由所有者书面确认，再由管理员人工执行。

## 限制

- 风险分级、处置顺序和删除要求属于建议做法，官方文档并未规定，组织应按自身数据敏感度与合规要求调整。
- 离职人员的个人 OneDrive 内容应由组织的离职流程确定保留、转交或删除，不在站点处置范围内。Restricted Content Discovery 只适用于 SharePoint 站点，不支持 OneDrive 站点。
- 启用 Archive 需先配置计费，仅开启 Archive 不会创建自动存档不活跃文件的策略，该策略属于 SharePoint Advanced Management（SharePoint 的高级管理能力）。具体能力、计费与状态以官方页面为准：[Set up Microsoft 365 Archive](https://learn.microsoft.com/en-us/microsoft-365/archive/archive-setup)。

## 相关页面

- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：找出访问范围过宽的站点和文件。
- [数据盘点与内容责任人清单](https://docs.lunalight.top/article/m365-data-inventory)：确认站点与内容的责任人，作为补齐所有者的依据。
- [试点数据范围选择：站点、库与部门](https://docs.lunalight.top/article/m365-pilot-data-scope)：决定哪些内容进入试点，影响清理范围。
- [敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)：上线前的标签、DLP（数据防丢失策略）与保留策略配置。
- [Copilot 场景按数据敏感度分级开放](https://docs.lunalight.top/article/m365-scenario-data-tiers)：按内容敏感度决定各场景的开放范围。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：Purview（微软的数据合规与治理平台）提供的审计与治理配套控制。

## 参考来源

- [Secure & Governed Data Foundation for Microsoft Copilot - Foundational Deployment Guidance | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance)：说明先减少暴露面、再加固环境的部署思路
- [Restrict discovery of SharePoint sites and content - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)：介绍 Restricted Content Discovery 的作用、限制与生效时间
- [SharePoint site lifecycle management - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/site-lifecycle-management)：梳理三类生命周期策略，以及模拟与正式两种运行模式
- [Manage inactive sites using inactive site policies - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/inactive-site-policy)：解释不活跃判定、认证站点、只读与存档选项
- [Create a SharePoint site ownership policy - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/site-ownership-policy)：列出所有者数量要求、离职通知与零所有者站点的强制动作
- [Set up Microsoft 365 Archive - Microsoft 365 Archive | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/archive/archive-setup)：说明存档的角色要求、启用方式，以及与自动存档策略的关系
