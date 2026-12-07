---
title: 试点设计：目标、范围、退出条件与 Go/No-Go
slug: m365-pilot-design
category: Microsoft 365 Copilot 与企业智能体 > 部署、采用与价值衡量
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage
  - https://learn.microsoft.com/en-us/microsoft-365/admin/adoption/adoption-score
  - https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard
  - https://learn.microsoft.com/en-us/copilot/adopt/track-copilot-adoption
  - https://adoption.microsoft.com/copilot-chat/success-kit/
---

# 试点设计：目标、范围、退出条件与 Go/No-Go

Copilot 试点开始前要写清要证明的结论、衡量指标、时长与样本、退出条件，以及 Go/No-Go 判定。Go/No-Go 是上线前决定放行或暂停的判定。缺少其中任何一项，试点结束时就难以得出可执行的结论。适合：负责立项、设计指标并组织上线评审的管理员与项目负责人。

## 解决的典型问题

- 试点要证明什么，指标怎么定义：见「编号步骤」第 1 步和第 2 步。
- 试点跑多久、用多少人、何时结束：见「编号步骤」第 4 步和第 5 步。
- 指标不达标时是延期、缩小还是停止：见「Go/No-Go 判定与不通过的处理」。

## 前提

- 试点用户与业务场景已经确定，见 [试点用户、业务场景与许可证选择](https://docs.lunalight.top/article/m365-pilot-selection)。
- 试点数据范围已经划定，即哪些站点、库与部门进入试点，见 [试点数据范围选择](https://docs.lunalight.top/article/m365-pilot-data-scope)。
- 负责人具备查看报告的角色。[Adoption Score](https://learn.microsoft.com/en-us/microsoft-365/admin/adoption/adoption-score)（组织层面的采用度评分报告）需要 Global Reader、Reports Reader、AI Report Reader 等角色之一。
- 许可分层已确认。许可分为 Copilot Chat (Basic)、Microsoft 365 Copilot (Basic) 和 Microsoft 365 Copilot (Premium)，只有 Premium 会自动基于组织数据作答（见 [Microsoft Copilot 概览](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)）。许可层次决定试点能验证哪些场景，因此分层要在立项时确定。

## 编号步骤

1. **写下要证明的结论。** 用一句话写成：在某类用户、某类场景中，某项可测的变化会在约定时间内出现。例如：某部门的周报起草耗时会下降。

2. **定义三层指标，并统一口径。** 指标分为采用、行为改变和业务结果三层。

| 层次 | 指标示例 | 数据来源 |
|---|---|---|
| 采用 | 启用用户数、活跃用户数、活跃用户率 | [Copilot 用量报告](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage) |
| 行为改变 | 用户在目标任务中使用 Copilot 的频次与完成情况 | 问卷与抽样访谈 |
| 业务结果 | 目标流程的周期时长或返工次数 | 业务系统与负责人记录 |

用量报告中的“活跃”指用户做出有意识的操作，例如提交提示，只打开 Copilot 面板不计入。试点指标要按同样口径定义，否则报告数字与问卷数字无法对齐。

Adoption Score 按组织层面计算，适合看整体趋势，不能用来考核单个用户。许多成熟组织的单类别分数通常在 80 到 90 分之间，因此不宜把满分作为试点目标。[Copilot 仪表板](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard) 把指标分为就绪度、采用、影响和情绪四类，可以作为试点指标分层的框架。

3. **取基线并定对照组。** 试点开始前先取基线。用量报告可切换 7、28、90、180 天的视图，试点前后可以按同一视图对比。某天的 Copilot 数据通常在该天 UTC（协调世界时）结束后 48 小时内可用，取数要避开这段时间；系统还会对过去 3 天的数据做校验并补齐，最近几天的数字可能变化。

许可分配后，Copilot 仪表板的数据处理最长需要约 7 天，取基线要预留这段缓冲。对照组是不使用或使用不同设置的一组用户，用来区分变化是否来自 Copilot。两组的 Work IQ（可开关的能力，开启后回答会结合邮件、文件、会议等工作数据）设置要在试点前固定；关闭后回答仍会返回，只是不再结合这些数据。

4. **定时长与样本。** 评估期至少要覆盖仪表板展示的一个完整 28 天窗口，再加上最多 6 天的延迟，因此正式评估期不宜短于约 5 周。样本按场景分组，每个场景选一个完整团队。只选自愿参与的用户会让采用率偏高。

5. **定退出条件。** 任一条件满足即可结束或暂停，阈值由负责人在试点开始前定义，并写入立项材料。

| 类型 | 条件 | 动作 |
|---|---|---|
| 时间 | 评估期结束，并完成一次完整的数据回收 | 进入判定 |
| 指标 | 采用层已达到约定阈值，或连续两次复盘没有变化 | 提前进入判定 |
| 风险 | 出现越权访问或敏感内容外泄迹象 | 立即暂停，进入排错 |

6. **启动并记录干预动作。** 使用率偏低时，可以先用用量报告找出未使用的用户，再通过组织消息向他们发送提醒。组织消息可以按 Microsoft 365 群组限定收件人，并能查看触达数、点击数和点击率，这些记录可用于复盘干预效果（做法见 [用量报告与组织消息的推广方法](https://learn.microsoft.com/en-us/copilot/adopt/track-copilot-adoption)）。启动材料可参考 [Copilot Chat 成功套件](https://adoption.microsoft.com/copilot-chat/success-kit/) 中的培训材料和入职邮件模板。

## 验证

- 评审日要晚于最近一个完整窗口的数据可用时间。仪表板的就绪度、采用和影响页面展示的是此前 28 天的数据，最多延迟 6 天。
- 不要用审计日志代替用量数据。审计日志没有为用量统计设计，加总出的提示数或活跃用户数可能与官方报告不一致，试点指标应以官方报告为准。
- Copilot 仪表板的分析人群是所有已分配 Copilot 许可的员工，与用量报告的人群或时间窗口可能不同，两者的数字不宜直接对比。

## 排错：常见失败模式

| 失败模式 | 典型表现 | 处理 |
|---|---|---|
| 未设基线 | 试点结束后只有绝对数字，无法说明变化 | 试点前取完整窗口的基线 |
| 试点人群过窄 | 只有热心用户参与，采用率偏高 | 每个场景选完整团队 |
| 只看登录，不看任务完成 | 使用数字上升，业务结果没有变化 | 补充行为与业务结果层指标 |
| 指标口径不一致 | 问卷、报告与日志数字对不上 | 按编号步骤第 2 步统一定义 |
| 对照组受污染 | 对照组也在用 Copilot，或有人改动设置 | 试点前固定设置，并记录变更 |
| 评审过早 | 最近的数据还没有进入报告 | 按延迟窗口安排评审日 |
| 把权限或数据问题当成采用问题 | 用户反映看到不该看的内容，却只安排培训 | 先分流，安全问题暂停试点 |

权限、许可、数据或连接器问题的分流方法见 [上线后问题分流与升级](https://docs.lunalight.top/article/m365-support-triage)。

## Go/No-Go 判定与不通过的处理

| 判定 | 条件 | 动作 |
|---|---|---|
| Go | 三层指标都达到约定阈值，没有未关闭的数据或权限风险 | 按 [企业部署路线图](https://docs.lunalight.top/article/m365-deployment-roadmap) 扩大范围 |
| 有条件 Go | 采用层达标，行为或业务结果未达标 | 缩小范围，补培训后再评估一个周期 |
| No-Go | 存在未关闭的风险，或采用层长期不达标 | 暂停扩大，回到场景与数据范围重新设计 |

判定不通过时，按四步处理：

1. 判断问题属于哪一类：采用、能力、数据还是权限。
2. 采用问题：用用量报告找出未使用的用户，按编号步骤第 6 步发送提醒并记录结果。
3. 数据或权限问题：先暂停相关范围，按分流流程升级，修复后再评估。
4. 再次试点要重新立项，指标与阈值重新确认，不沿用已经失效的结论。

## 回滚或清理

- 试点结束后，把用量报告与问卷数据导出保存，以便复盘。用量报告支持导出 CSV，但用户名、显示名、组和站点等用户级信息默认隐藏，要先在报告设置中显示这些字段，才能按人员或部门分析。
- 停止向试点群组发送提醒，保留群组与触达记录供复盘。
- 许可证保留或回收由决策人确定。回收前确认试点用户没有依赖 Copilot 的在用流程。

## 限制

- 时长、样本规模、阈值和失败模式需要结合组织规模与场景调整，官方页面没有给出试点设计的建议。
- Adoption Score 在 GCC High、GCC 和 DoD 租户中不可用。只有启用 Copilot 许可时，总分才包含 AI Adoption 类别（衡量 AI 功能采用情况的分项）。
- 许可、报告和仪表板的具体能力与状态以官方页面为准，例如 [Copilot 仪表板](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard)。

## 相关页面

- [试点用户、业务场景与许可证选择](https://docs.lunalight.top/article/m365-pilot-selection)：决定谁参与、在哪些场景试点。
- [试点数据范围选择](https://docs.lunalight.top/article/m365-pilot-data-scope)：决定哪些站点、库与部门进入试点。
- [Copilot 采用指标体系](https://docs.lunalight.top/article/m365-adoption-metrics)：采用、行为与业务结果的完整指标框架。
- [Copilot ROI](https://docs.lunalight.top/article/m365-roi)：时间节省与财务收益的区别，以及业务结果层的判断。
- [场景输出的验收口径](https://docs.lunalight.top/article/m365-scenario-acceptance)：判断行为层指标中的输出质量。
- [上线后问题分流与升级](https://docs.lunalight.top/article/m365-support-triage)：试点中权限、许可、数据问题的处理。
- [Microsoft 365 Copilot 企业部署路线图](https://docs.lunalight.top/article/m365-deployment-roadmap)：Go 之后如何分阶段扩大。

## 参考来源

- [What is Microsoft Copilot? | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：讲许可分层与 Work IQ 开关。
- [Microsoft Copilot Usage Report - Microsoft 365 admin | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage)：讲活跃定义、时间视图、数据时效与导出。
- [Microsoft Adoption Score Report Overview - Microsoft 365 admin | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/admin/adoption/adoption-score)：讲组织层面计算、分数区间、查看角色与适用租户。
- [Connect to the Microsoft Copilot Dashboard for Microsoft 365 customers | Microsoft Learn](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard)：讲指标分类、数据处理时间与数据延迟。
- [Drive adoption with Microsoft Copilot Usage report Organizational Messaging | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/adopt/track-copilot-adoption)：讲分阶段推广与组织消息。
- [Copilot Chat Success Kit | Microsoft Adoption](https://adoption.microsoft.com/copilot-chat/success-kit/)：讲培训材料与入职邮件模板。
