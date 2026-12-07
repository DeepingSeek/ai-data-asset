---
title: Copilot 采用指标体系：使用、行为改变与业务结果
slug: m365-adoption-metrics
category: Microsoft 365 Copilot 与企业智能体 > 部署、采用与价值衡量
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard
  - https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/track-copilot-adoption
  - https://adoption.microsoft.com/en-us/copilot/
---

# Copilot 采用指标体系：使用、行为改变与业务结果

Copilot 采用指已分配许可的员工实际用起来的程度，可分三层衡量。使用层判断有没有人在用，行为改变层判断用法是否变深，业务结果层判断工作成果是否改善。采用率低时先看使用层，确认是没人用还是用得浅，再决定要不要往后两层追查。

适合：负责为 Microsoft 365 Copilot 设定采用目标、解读用量报告与仪表板的 IT 管理员和业务负责人。

## 解决的典型问题

- [三层指标各看什么](#三层指标)：区分三层的问题、可取数据与性质。
- [仪表板与用量报告的口径](#仪表板与用量报告的口径)：读懂活跃定义、数据窗口与估算值。
- [采用率低时的诊断顺序](#采用率低时的诊断顺序)：按使用、行为、结果的顺序排查原因。

## 适用与不适用

表中的判断依据官方页面的口径。

| 情形 | 判断 | 理由 |
|---|---|---|
| 已分配许可，想知道员工是否真的在用 | 适合用使用层 | 用量报告回答的正是这个问题 |
| 分阶段推广，想检查使用增长是否达预期 | 适合用使用层 | 报告可统计过去 28 天未使用的用户数 |
| 想用仪表板数字评价个人绩效 | 不适合 | 官方提示指标变化还受季节、角色调整和组织变化影响 |
| 想直接证明财务收益 | 不适合单独使用 | 辅助小时数（Copilot 估算的节省时间）是估计值，财务换算需另行处理 |

## 三层指标

官方页面没有把采用拆成这三层，这一划分是为便于诊断而做的组织。[Microsoft Adoption 的 Copilot 页面](https://adoption.microsoft.com/en-us/copilot/)按 AI 用户、AI 领导者、AI 推动者和 IT 管理员组织资源，未提供采用指标或测量方法。

用量报告中的“活跃”指用户在任一 Microsoft 365 应用中主动提交过 Copilot 功能请求，例如发送提示词；只打开 Copilot 面板不计入。仪表板的“使用层级”按滚动 12 周把用户分为高频、习惯、新手和其他用户，高频与习惯用户需在 12 周中至少 9 周使用，高频用户另需满足平均动作数的门槛。

| 层 | 回答的问题 | 可取数据 |
|---|---|---|
| 使用层 | 员工有没有在用 | 已启用用户、活跃用户、活跃用户率、各应用的使用情况 |
| 行为改变层 | 用法是否变深、是否形成习惯 | 使用层级、情绪调查 |
| 业务结果层 | 工作成果是否改善 | Copilot 辅助小时数（估计值） |

使用层级归入行为改变层，官方页面未作这一划分。业务结果层可直接取到的数据是辅助小时数，它是估计值。

辅助小时数由动作数乘以研究来源系数算出。官方称它是粗略估计，计算方法也会随研究更新而变化。它只能说明 Copilot 可能节省了多少时间，不能单独证明业务结果改善，成果验收应结合[场景输出的验收口径](https://docs.lunalight.top/article/m365-scenario-acceptance)。

## 仪表板与用量报告的口径

[Copilot 仪表板](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard)分为准备度、采用、影响和情绪四类指标，可按租户或用户层面汇总。采用页和影响页只统计已分配 Copilot 许可的员工，准备度页还包括未分配许可、但在过去 28 天用过 Copilot Chat 的用户。

| 指标 | 数据口径 | 读数时的注意 |
|---|---|---|
| 准备度、采用、影响 | 覆盖过去 28 天 | 数据延迟最长约 6 天；新分配许可的员工另有最长约 7 天延迟 |
| 情绪 | 按所选调查周期计算 | 周期不是 28 天，不能套用 28 天窗口 |
| 活跃 Copilot 用户 | 过去 28 天内至少做过一次 Copilot 操作 | 与用量报告的人口、时间窗口可能不同 |
| 辅助小时数 | 动作数乘以研究来源系数 | 官方称粗略估计，方法会随研究更新 |

[用量报告](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage)可按 7、28、90、180 天筛选，主要指标是已启用用户、活跃用户和活跃用户率。某个自然日（UTC）的数据通常在该日结束后 48 小时内可见。系统还会每天回查前三天的数据，因此近期数字可能变动。

报告按 Teams、Outlook、Word、Excel、PowerPoint、OneNote、Loop 和 Copilot Chat 等应用拆分，并提供用户级最后活动日期表，可导出 CSV。报告默认隐藏用户名、显示名、组和站点等用户信息，需按文档单独开启。官方明确表示，审计日志不应作为使用量的依据。

## 采用率低时的诊断顺序

官方页面没有给出诊断步骤，这一顺序是为便于排查而拟定的。

1. 确认数据窗口已完整。仪表板的准备度、采用和影响页覆盖过去 28 天，数据延迟最长约 6 天，新分配许可的员工另有最长约 7 天延迟；用量报告的单日数据通常在该日结束后 48 小时内可见。窗口未完整时不下结论。
2. 看使用层的趋势与应用拆分。检查活跃用户率和过去 28 天未使用的用户数是否低于团队设定的预期，找出用量低或下降的时段，以及用量偏低的应用。
3. 使用偏低时，先按[上线后问题分流与升级](https://docs.lunalight.top/article/m365-support-triage)检查权限、许可与连接器，再用报告内置的[组织消息推荐卡](https://learn.microsoft.com/en-us/microsoft-365/copilot/track-copilot-adoption)触达未使用的用户。两张卡分别面向有 Copilot 许可、滚动 30 天内未使用的 Windows 11 用户，以及有许可的新 Microsoft Teams 用户中、滚动 30 天内未在 Teams 使用 Copilot 的人。
4. 使用层正常时看行为改变层。若新手用户占比高，说明员工刚开始使用、尚未形成习惯，建议先从场景示例和培训入手，不宜急于扩大推广。
5. 前两层正常后再看业务结果层。指标下降时还要排除季节、角色调整和组织变化，官方提示 Copilot 不太可能是唯一原因。

## 限制

- 具体能力、报告窗口与功能状态以官方页面为准，例如[Microsoft Copilot 用量报告](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage)。
- 官方记录 2025-06-01 至 2026-02-18 期间，部分邮件类指标（含辅助小时数）存在低估，2026-02-18 起已修复。该期间历史数据是否恢复，以官方说明为准。
- 三层划分与诊断顺序是组织方式，官方页面未给出目标值，仪表板数字不能直接作为考核目标。
- 范围限于 Microsoft 365 Copilot 的采用，不涉及其他产品线的指标。

## 相关页面

- [Copilot ROI：时间节省不等于财务收益](https://docs.lunalight.top/article/m365-roi)：辅助小时数如何换算为财务收益。
- [试点设计：目标、范围、退出条件与 Go/No-Go](https://docs.lunalight.top/article/m365-pilot-design)：试点阶段先确定采用指标与退出条件。
- [Microsoft 365 Copilot 企业部署路线图](https://docs.lunalight.top/article/m365-deployment-roadmap)：分阶段推广时各阶段检查哪些指标。
- [场景输出的验收口径：会议纪要、项目报告与客户简报](https://docs.lunalight.top/article/m365-scenario-acceptance)：业务结果层在具体场景中的验收方法。
- [上线后问题分流与升级](https://docs.lunalight.top/article/m365-support-triage)：使用偏低时的权限、许可、数据与连接器排查。

## 参考来源

- [Connect to the Microsoft Copilot Dashboard for Microsoft 365 customers | Microsoft Learn](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard)：讲仪表板的四类指标、活跃与使用层级的定义、数据窗口与延迟，以及辅助小时数的估计方法与已知问题
- [Microsoft Copilot Usage Report：Microsoft 365 admin | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage)：讲用量报告的筛选窗口、活跃定义、数据可见时间、应用拆分、默认隐藏的用户信息，以及审计日志的说明
- [Drive adoption with Microsoft Copilot Usage report Organizational Messaging | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/track-copilot-adoption)：讲如何用用量报告判断使用情况、统计不活跃用户，以及组织消息推荐卡
- [Microsoft Adoption Copilot landing page (adoption.microsoft.com)](https://adoption.microsoft.com/en-us/copilot/)：讲按角色组织的采用资源入口，即 AI 用户、AI 领导者、AI 推动者和 IT 管理员的资源
