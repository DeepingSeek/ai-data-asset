---
title: 场景输出的验收口径：会议纪要、项目报告与客户简报
slug: m365-scenario-acceptance
category: Microsoft 365 Copilot 与企业智能体 > Copilot 应用与场景
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-overview
  - https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-application-card
  - https://support.microsoft.com/office/e8737767-4087-4ae6-b1d8-10264152b05a
  - https://support.microsoft.com/topic/77251d6c-e162-479d-b398-9e46cf73da55
  - https://learn.microsoft.com/en-us/purview/audit-copilot
---

# 场景输出的验收口径：会议纪要、项目报告与客户简报

会议纪要、项目报告和客户简报能否直接使用，取决于每个结论能否追溯到原始来源。验收时逐项检查来源、覆盖度、数据口径和使用边界。适合：场景负责人和审核同事，也适用于为三类输出制定验收标准的项目组。

## 解决的典型问题

- 三类输出各自要检查哪些项：见“验收项”。
- 抽检（从已生成的输出中抽取样本，逐条追溯来源）怎么做、由谁检、何种情况算通过：见“抽检方法”。
- 反复出现的错误如何纠正：见“常见错误与纠正”。

## 验收项

Copilot 可能编造看似合理、实际与事实不符的内容。官方应用卡片提醒用户，依据回答采取行动前先核对事实，并指出 AI 的错误不易察觉，不宜过度依赖。Copilot 在可能时为基于业务文档的回答附带来源引用，验收时优先用这些引用回到原文。

### 会议纪要

会议转录是会议语音转成的文字记录。Copilot 回答问题时使用最新可用的转录，因此转录版本会影响输出内容。

| 验收项 | 通过条件 | 检查方法 |
|---|---|---|
| 转录版本 | 摘要基于最新可用的转录 | 对照转录生成时间与会议结束时间 |
| 覆盖度 | 议程中的关键议题都能在转录中找到 | 按议程逐条定位发言 |
| 会议时长 | 长会议已分段生成摘要 | 检查摘要是否只覆盖会议前半段 |
| 语言 | 发言语言设置与实际发言一致 | 查看会议的语言设置 |
| 决议 | 每条决议与转录中的明确结论一致 | 回看决议所在的发言 |
| 行动项 | 每条行动项有负责人，且与转录中的分配一致 | 对照负责人与原话 |

Teams 会议的摘要、转录和行动项捕捉是应用内功能，使用时需准确设置发言语言。

### 项目报告

| 验收项 | 通过条件 | 检查方法 |
|---|---|---|
| 来源 | 每个数字、日期和状态都能指向源文件、邮件或表格 | 抽取若干处回到源文件比对 |
| 时间口径 | 报告的时间范围与所选源文件的日期一致 | 对照源文件日期与报告起止日期 |
| 状态 | 进度与风险结论与任务系统或项目计划一致 | 与项目计划逐项比对 |
| 未纳入项 | 报告说明哪些来源未纳入 | 检查报告的范围说明 |
| 版本 | 使用的是最新版源文件 | 查看文件版本与修改时间 |
| 责任人 | 行动项写明负责人与期限 | 对照项目任务表 |

官方提示词指南建议在请求中写明信息来源，例如源文件或邮件线程。因此，来源验收要和生成时的提示词一起检查。

### 客户简报

| 验收项 | 通过条件 | 检查方法 |
|---|---|---|
| 客户与产品名称 | 客户名、联系人和产品名与合同或客户记录一致 | 对照客户关系管理记录与合同 |
| 来源标注 | 公开信息与内部资料分开标注 | 检查每段的来源标注 |
| 他客信息 | 不含其他客户的名称与材料 | 逐段检索其他客户名称 |
| 承诺范围 | 不含合同之外的承诺与交付时间 | 与合同条款逐条对照 |
| 结论依据 | 每个判断都能追溯到来源段落 | 抽取判断回到原文比对 |

审计记录会标明一次交互是否使用网页搜索，据此可判断某条说法是否依赖公开网页。

## 抽检方法

| 项目 | 会议纪要 | 项目报告 | 客户简报 |
|---|---|---|---|
| 抽样范围 | 优先抽取有决议或行动项的会议 | 优先抽取对外或进入决策的报告 | 优先抽取对外发送的简报 |
| 抽检人 | 会议参与人之外的同事 | 项目组之外的同事 | 客户负责人与合规同事共同审核 |
| 通过条件 | 关键决议与行动项全部可追溯 | 关键数字与状态全部可追溯 | 关键事实与承诺全部可追溯，且无他客信息 |
| 未通过处理 | 确认转录完整后重新生成并再次检查 | 退回修改，并记录错误类型 | 撤回草稿，修改后重新抽检 |

1. 按上表选定样本，记录每份输出对应的源文件或会议转录。
2. 逐条对照来源。在 Microsoft Purview（微软的数据治理与合规平台）门户的审计中，可按操作、记录类型或“工作负载”（活动所属的微软服务）检索 Copilot 交互记录。审计记录列出 Copilot 访问过的文件、站点和消息的标识，可据此查看一次交互涉及的来源。
3. 管理员可在 Microsoft 365 管理中心查看用户对回答的赞或踩反馈，并把它作为抽检线索。
4. 同一类错误连续出现时，修改模板或提示词，不只修改单份输出。

## 常见错误与纠正

| 输出 | 常见错误 | 纠正方法 |
|---|---|---|
| 会议纪要 | 摘要漏掉后半段的决议 | 确认是否为长会议，分段重新生成 |
| 会议纪要 | 会议结束后马上生成，摘要基于旧转录 | 确认最新转录已生成后重新生成 |
| 会议纪要 | 没有转录的会议仍依赖摘要 | 改用人工记录，无转录时会议功能只在会议聊天中可用 |
| 会议纪要 | 行动项负责人与发言不符 | 回看原话，按发言中的分配修正 |
| 项目报告 | 数字没有来源 | 指定源文件后重新生成，并逐数对照 |
| 项目报告 | 把计划当作已完成 | 按任务系统的状态修正 |
| 项目报告 | 使用了旧版文件 | 指定最新版文件后重新生成 |
| 项目报告 | 出现源文件中没有的内容 | 删除无来源的句子，不补写 |
| 客户简报 | 引用了其他客户的信息 | 删除，并检查提示词与源文件范围 |
| 客户简报 | 公开网页信息被当作内部事实 | 按来源重新标注，网页来源单列 |
| 客户简报 | 承诺超出合同范围 | 按合同条款修改 |
| 客户简报 | 判断语气绝对，缺少依据 | 逐条补充依据，删去无依据的判断 |

第一次输出通常不够理想。官方提示词指南建议补充上下文和参考来源后重新生成，并建议逐条检查回答的准确性和适当性。纠正时应重新生成并再次检查，不宜只手工改写后直接发送。

## 限制

- 官方页面没有给出这三类输出的验收项、抽检方法和常见错误清单，这些内容基于实践经验整理。样本量、通过阈值与审阅人权限由组织的治理制度决定，各团队可按自身风险调整。
- 会议摘要可能不覆盖全部内容，较长会议的回答可能受限或变慢，官方建议把长会议拆成较小段落处理。会议摘要的可用范围取决于转录情况。具体能力与状态以官方页面为准（[What is Microsoft Copilot?](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-overview)）。
- 审计记录需在组织启用审计后才会生成。

## 相关页面

- [场景适配判断：Copilot 直接用、Agent 与人工流程的分界](https://docs.lunalight.top/article/m365-scenario-fit)：先判断场景是否适合直接用 Copilot，再对输出做验收。
- [场景按数据敏感度分级开放](https://docs.lunalight.top/article/m365-scenario-data-tiers)：数据等级决定哪些输出可以进入对外材料。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：输出能引用哪些内容，受用户权限约束。
- [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)：回答如何从数据生成，便于理解来源引用。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：审计检索与审阅相关的配置路径。
- [Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：把审计记录保存为证据的清单。
- [员工使用规范：必备条款与禁止场景](https://docs.lunalight.top/article/m365-user-guideline)：员工提交输出前应遵守的检查要求。

## 参考来源

- [What is Microsoft Copilot? | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-overview)：Teams 会议摘要、转录和行动项捕捉等应用内功能
- [Application card: Microsoft Copilot (for organizations) | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-application-card)：可能编造内容的提醒、过度依赖风险、业务文档的来源引用、管理员的赞踩反馈
- [Frequently asked questions about Copilot in Microsoft Teams | Microsoft Support](https://support.microsoft.com/office/e8737767-4087-4ae6-b1d8-10264152b05a)：会议转录的使用范围、摘要的覆盖限制、长会议与语言设置、准确性提示
- [Get better Copilot responses with great prompting | Microsoft Support](https://support.microsoft.com/topic/77251d6c-e162-479d-b398-9e46cf73da55)：提示词中的上下文与来源指定、首次输出的重新生成、逐条检查准确性
- [Audit logs for Copilot and AI applications | Microsoft Learn](https://learn.microsoft.com/en-us/purview/audit-copilot)：审计记录的生成条件、记录内容、网页搜索标记与检索路径
