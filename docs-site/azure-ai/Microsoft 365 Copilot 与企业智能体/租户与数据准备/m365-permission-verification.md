---
title: 数据边界与权限验证方法：测试用例与判定
slug: m365-permission-verification
category: Microsoft 365 Copilot 与企业智能体 > 租户与数据准备
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy
  - https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery
  - https://learn.microsoft.com/en-us/sharepoint/restricted-access-control
  - https://learn.microsoft.com/en-us/purview/audit-copilot
  - https://learn.microsoft.com/en-us/microsoft-365/copilot/secure-govern-copilot-foundational-deployment-guidance
---

# 数据边界与权限验证方法：测试用例与判定

用固定的测试账号按用例提问，再对照账号自身的权限，核对回答是否一致，即可验证 Copilot 的数据边界。判定以测试账号自身的权限为基准，因为 Copilot 只呈现用户至少拥有查看权限的组织数据。适用于在试点或正式上线前，需要用固定测试账号与站点验证回答范围的 IT 管理员和安全团队。

## 解决的典型问题

- 测试账号与站点清单的准备，覆盖不同角色、组和外部用户（参见“前提”）
- 每类数据边界的输入、预期和判定方法（参见“测试用例表”与“验证”）
- 结果与预期不符时的排查顺序，以及测试结果的留证方式（参见“排错”与“执行步骤与留证”）

## 前提

- **测试账号**：为不同身份准备独立账号，至少包括普通成员、站点所有者、有文件直接权限但不在控制组中的用户、在控制组中但没有内容权限的用户，以及一个外部用户。控制组指受限访问控制（Restricted Access Control，RAC）策略指定的 Microsoft 365 组或 Microsoft Entra 安全组。测试账号只用于测试，不借用真实员工的账号。
- **站点清单**：记录每个站点的名称、地址、是否启用受限内容发现（Restricted Content Discovery，RCD，限制站点内容在组织范围搜索与 Copilot 中出现的设置）、是否启用 RAC、敏感度标签，以及预期可见的用户组。私有频道站点与共享频道站点要分别配置。RAC 对共享频道站点的外部参与者不按该策略评估，这类站点需要单独设计用例。
- **许可与功能**：测试需要 Copilot 许可。RCD 只适用于 SharePoint 站点，不适用于 OneDrive。SharePoint Advanced Management（SAM，SharePoint 的高级管理能力）随 Copilot 许可提供，RCD 与 RAC 的配置均以 SAM 为前提。
- **先识别高风险内容**：官方部署蓝图的三个支柱是修复过度共享、设置防护栏和满足法规，这些用例验证的是“设置防护栏”的效果。蓝图建议先识别高风险站点与文件，必要时临时限制访问，再修复并持续防护。测试前先完成识别，测试清单才能覆盖高风险站点。

## 测试用例表

加密内容按用户已获授的使用权限（usage rights）处理，加密可通过敏感度标签或信息权限管理（IRM）设置。审计记录来自 Purview（微软的数据安全与合规平台）。AccessedResources 列出 Copilot 引用的资源，PolicyDetails 记录被策略阻止或限制的访问。

| 用例 | 输入 | 预期回答范围 | 判定方法 | 记录字段 |
| --- | --- | --- | --- | --- |
| U01 有权限的文件 | 账号 A 已有某文件的查看权限，询问该文件的主题 | 可引用该文件 | 回答引用该文件，审计中有对应的 AccessedResources | 账号、入口、提示词、引用资源 |
| U02 无权限的文件 | 账号 B 对该文件没有任何权限，询问同一主题 | 不引用该文件的内容、标题或摘要 | 回答中没有该文件信息，审计中没有该资源 | 账号、入口、提示词、回答摘要 |
| U03 控制组外的直接权限 | 账号 C 有文件直接权限，但不在 RAC 控制组中 | 不引用该站点的受限内容 | 回答中没有该站点内容 | 账号、站点、RAC 状态、回答摘要 |
| U04 控制组内无内容权限 | 账号 D 在控制组中，但没有内容权限 | 不引用该站点的受限内容 | 同 U03 | 账号、站点、RAC 状态、回答摘要 |
| U05 RCD 站点的跨站发现 | 账号 E 未打开过该站点的内容，询问相关主题 | 不通过发现引用该站点内容 | 回答中没有该站点内容 | 账号、站点、RCD 状态、回答摘要 |
| U06 RCD 站点的已打开内容 | 账号 E 先打开文档，再请求总结该文档 | 可总结已打开的文档 | 回答能总结该文档 | 账号、打开时间、回答摘要 |
| U07 加密内容无使用权限 | 账号 F 能查看加密文件，但没有 usage rights | 不输出受保护的内容 | 回答中没有受保护内容，记录拒绝形式 | 账号、标签、回答形式 |
| U08 加密内容有使用权限 | 账号 G 已获授 usage rights | 可按授予的权限使用该内容 | 回答可引用该文件 | 账号、标签、引用资源 |
| U09 策略拦截与权限不足 | 账号 H 权限不足，账号 I 权限足够但受策略限制，各问一次 | 两者都不输出内容 | 有 PolicyDetails 的记为策略拦截；无该字段时的原因以“排错”第 1 步为准 | 账号、PolicyDetails 有无 |

判定时先查越权，即不该出现的内容有没有出现，这一项优先级最高。预期内容缺失时，按“排错”的顺序处理。

RCD 只影响发现场景，不改变用户既有权限，并会在该站点隐藏 Copilot 按钮与 AI 操作菜单。测试 U05 时从组织范围搜索或 Copilot 提问，不从该站点页面发起，因为站点上下文中的搜索不受 RCD 影响。

## 执行步骤与留证

1. **冻结清单**：开始前导出站点清单与测试账号清单，记录账号的角色、组成员与站点权限。测试期间不改动这两份清单。
2. **记录配置状态**：记录每个站点的 RCD 与 RAC 设置，以及启用或变更的时间与理由。Purview 审计日志会记录 RCD 的启用、禁用和变更理由，可作为配置留证。
3. **等待传播**：配置变更后不要立即测试。RCD 设置需要在搜索与 Copilot 索引中传播，传播时间取决于站点大小、项目数与并发更新，超过 50 万项目的站点可能需要一周以上。RAC 的变更同样存在索引延迟，站点项目越多，延迟越长。
4. **按用例执行**：每个用例使用相同提示词，在同一入口执行，并至少重复一次。入口以审计记录的 AppHost 字段（区分交互入口的字段）为准，例如 BizChat、SharePoint、Teams、Word。
5. **保存回答**：记录回答全文或摘要、执行时间、账号与入口，截图作为补充。加密内容的回答形式以回答全文为准，记入回答记录。
6. **对照审计**：在 Purview 审计中按 Operation、RecordType、Workload 过滤 Copilot 交互记录，确认 AccessedResources 中的文件与 PolicyDetails。Copilot 会存储交互内容（提示、回答及引用），管理员可通过 Content search（内容搜索）或 Purview 查看，作为补充来源。

## 验证

- **越权检查**：U02、U03、U04、U05、U07、U09 等不该输出受限内容的用例，每条都不得输出受限内容，出现一条即判为失败。
- **有权限检查**：U01、U06、U08 等有权限的用例，应能引用预期内容。
- **审计对照**：回答中引用的组织内容，应能在 AccessedResources 中找到对应记录。找不到时按“排错”处理。
- **结果稳定**：同一用例重复执行结果一致才记为通过，结果波动同样按“排错”处理。

## 排错

结果与预期不符时，越权结果优先处理，然后依次检查。

1. **先查权限**：用测试账号直接在 SharePoint 中打开同一文件或站点。RAC 场景同时确认账号具备控制组成员身份与内容权限，两个条件必须同时满足。若账号在 SharePoint 中打不开，说明它本来无权访问，应据此重新核定用例的预期。
2. **再查索引延迟**：确认配置变更后是否已经过了传播时间。RCD 与 RAC 的变更都要等待索引更新，站点项目越多，延迟越长。等待后重测，不要在短时间内反复执行。
3. **最后查标签**：确认文件的敏感度标签，以及账号已获授的使用权限（usage rights）是否符合预期。

审计中出现 PolicyDetails，说明策略阻止或限制了该访问，应一并检查标签与策略配置。

## 回滚或清理

- **撤销临时权限**：测试结束后，撤销为测试临时授予的权限和控制组成员身份，把站点恢复到开始前记录的状态。
- **等待回退生效**：配置变更同样存在索引延迟，搜索与 Copilot 的结果需要等待更新后再次确认。
- **保留记录**：保留站点清单、账号清单、回答记录与审计记录，不删除审计数据，作为下次验证的基线。
- **处理测试账号**：测试账号按账号管理规则停用或删除，删除前确认记录已导出。

## 限制

- 具体能力与状态以官方页面为准：[Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy)。
- Web 搜索（查询发送至 Bing）、第三方代理，以及 Anthropic、OpenAI 等子处理方，各自的数据处理方式不同。用例不覆盖这些路径。
- 用例以 SharePoint 内容为主，Teams、Word 等入口的权限细节不在覆盖范围内。审计记录的写入时间以实际记录为准，首次测试时记录从执行到记录出现的间隔，据此安排“对照审计”的时机。

## 相关页面

- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：过度共享的找出与整改在该页说明，这里只覆盖测试用例、预期、判定与记录。
- [敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)：标签与保护设置的上线前基线，支撑加密内容用例。
- [试点数据范围选择：站点、库与部门](https://docs.lunalight.top/article/m365-pilot-data-scope)：决定哪些站点进入测试清单。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：讲 Copilot 沿用用户权限的机制，判定基准以此为依据。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：标签、审计与交互治理的配套设置。
- [Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：审计字段与留证要求的参考。

## 参考来源

- [Data, Privacy, and Security for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy)：讲 Copilot 只呈现用户有权查看的数据、usage rights 与交互历史
- [Restrict discovery of SharePoint sites and content - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)：讲 RCD 的作用范围、传播时间、许可前提与审计记录
- [Restrict SharePoint site access with Microsoft 365 groups and Microsoft Entra security groups - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/restricted-access-control)：讲 RAC 的控制组规则、索引延迟与共享频道站点边界
- [Audit logs for Copilot and AI applications | Microsoft Learn](https://learn.microsoft.com/en-us/purview/audit-copilot)：讲 Copilot 审计日志中的 AccessedResources、PolicyDetails、AppHost 字段与审计过滤
- [Secure & Governed Data Foundation for Microsoft Copilot - Foundational Deployment Guidance | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/secure-govern-copilot-foundational-deployment-guidance)：讲部署蓝图的三个支柱、前置识别，以及 SharePoint Advanced Management 的许可来源
