---
title: "员工使用规范：必备条款与禁止场景"
slug: m365-user-guideline
category: Microsoft 365 Copilot 与企业智能体 > 部署、采用与价值衡量
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy
  - https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about
  - https://learn.microsoft.com/en-us/purview/ai-microsoft-purview
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-application-card
  - https://learn.microsoft.com/en-us/legal/ai-code-of-conduct
---

# 员工使用规范：必备条款与禁止场景

员工使用规范要写明员工能输入什么、必须核实什么、哪些场景禁止使用，以及违规如何处理。规范定义行为要求，微软 Purview（微软的数据安全与合规平台）的敏感度标签（给文件和邮件分类的标记）与 DLP（数据丢失防护，用于识别并限制敏感信息的处理或外发的功能）可为其中一部分提供技术控制。规范与这两项配置应使用同一套数据等级和责任人口径。读者是制定员工 AI 使用制度的管理者、信息安全与合规人员，以及向员工讲解 Copilot 使用边界的 HR 与业务负责人。

## 解决的典型问题

- 规范应包含哪些必备条款，以及每条条款的依据：详见“必备条款清单”。
- 哪些场景禁止使用 Copilot，复核要求如何随数据等级变化：详见“禁止场景与复核要求”。
- 规范中的输入限制如何与标签和 DLP 配置对应：详见“与标签和 DLP 对齐”。

## 必备条款清单

表中每一条都是规范应写入的条款。“依据”列标明官方来源；没有官方来源的条款标为“规范建议”。

| 条款 | 员工要做到的事 | 依据 |
|---|---|---|
| 输出核实 | 审阅并核实 Copilot 输出，输出可能不准确、无依据或不完整，不直接当作事实使用。 | 官方应用卡 |
| 输入边界 | 提示词只写完成工作所需的信息，不把超出自身权限的资料转入。 | 官方隐私说明：Copilot 只呈现用户至少具有查看权限的组织数据 |
| 活动记录知情 | 知道提示词与回复会作为活动历史存储，管理员可通过 Content search（内容搜索）或 Purview 查看。 | 官方隐私说明 |
| 个人历史管理 | 需要时可在 My Account（用户账户门户）中删除自己的 Copilot 活动历史。 | 官方隐私说明 |
| 不得欺骗或冒充 | 不用 Copilot 生成内容欺骗或故意误导他人，未经明确有效同意不冒充他人获取信息或权限。 | 官方行为准则的禁止用途 |
| 不移除来源标记 | 不以移除或改写为目的处理 AI 内容凭证（AI Content Credentials，标记 AI 内容来源的凭证）；为提高凭证准确性而做的改动（含重新签名）不在此列。 | 官方行为准则的禁止用途 |
| 重大决策人工监督 | 不得在缺乏适当人工监督时，用 Copilot 决定会对他人法律地位、财务地位或就业机会产生重大影响的事项；用于重大决策时，受影响的人要能理解决策方式并可申诉。 | 官方行为准则与应用卡 |
| 高风险领域谨慎 | 医疗、金融等高风险领域应谨慎对待，未经人工核实不得直接采用结论，并按组织审批流程使用。 | 官方应用卡；审批流程为规范建议 |
| 合规义务 | 组织自行评估适用的法律法规义务，员工使用时遵守组织签约的服务条款与行为准则。 | 官方应用卡 |
| 违规处理 | 员工违规按组织制度处理。 | 规范建议 |

其中“不得欺骗或冒充”“不移除来源标记”与“重大决策人工监督”对应官方行为准则的用途限制。

## 禁止场景与复核要求

数据等级的定义与各类内容的开放规则见[Copilot 场景按数据敏感度分级开放](https://docs.lunalight.top/article/m365-scenario-data-tiers)。表格按等级列出禁止场景与复核要求。

| 数据等级 | 禁止场景 | 复核要求 |
|---|---|---|
| L1 公开 | 对外发布的内容未经核实；把 Copilot 输出直接当作事实依据 | 作者核实事实与引用后再发布 |
| L2 内部 | 把内部资料粘贴到第三方生成式 AI 站点 | 作者自检，团队负责人定期抽查 |
| L3 机密 | 把客户或财务资料粘贴到第三方站点；把输出直接用于对客户的最终结论 | 数据责任人在提交或对外发送前复核，并确认标签与 DLP 覆盖 |
| L4 高度机密 | 默认不用 Copilot 处理人事、薪酬、法务函件 | 仅在合规批准的专用试点中使用，复核记录留存 |

无论数据等级如何，任何员工都不得执行这些场景。

| 场景 | 规范要求 | 依据 |
|---|---|---|
| 无人工监督地决定会对个人法律地位、财务地位或就业机会产生重大影响的事项 | 禁止 | 官方行为准则 |
| 医疗、金融等高风险领域的结论未经核实直接采用 | 禁止 | 官方应用卡提出的高风险领域谨慎要求 |
| 生成欺骗性或误导性内容，或冒充他人 | 禁止 | 官方行为准则 |
| 以移除或改写为目的处理 AI 内容凭证 | 禁止 | 官方行为准则 |
| 把敏感信息粘贴到浏览器中的第三方生成式 AI 站点 | 禁止；Windows 设备上的端点 DLP（在终端设备上运行的 DLP 功能）可警告或阻止向第三方站点分享敏感信息 | 官方 Purview 说明 |

复核记录可放在工单或文档版本历史中，记录复核人、日期与结论。

## 与标签和 DLP 对齐

规范中的每条输入限制都应有对应的技术控制；没有控制时，只能依靠员工自觉遵守。建议让规范、标签与 DLP 使用同一套等级名称和同一份责任人清单。

| 规范条款 | 对应控制 | 对齐时要注意 |
|---|---|---|
| 含敏感信息的提示词不得进入 Copilot 处理 | DLP 的 Copilot 策略位置（DLP 中专门作用于 Copilot 的策略范围）可基于敏感信息类型阻止含敏感数据的提示词进入处理 | 只检查用户在提示框中输入的文字 |
| 带指定标签的内容不得由 Copilot 处理 | 敏感度标签条件可让 Copilot 不处理带指定标签的文件，也适用于部分 Exchange（微软邮件服务）邮件 | 这些条目仍可能出现在回复引用中 |
| 上传文件的内容受复核约束 | 无法依靠 DLP 扫描 | DLP 不扫描直接上传到提示词中的文件内容，上传行为要写进复核要求 |
| 加密资料的访问 | 加密标签要求用户同时具备 VIEW 与 EXTRACT 使用权限（前者为查看，后者为提取内容），AI 应用才会返回内容 | 授权申请流程应同时包含这两项权限 |
| 不把资料粘贴到第三方 AI 站点 | Windows 设备上的端点 DLP 可警告或阻止向浏览器中的第三方生成式 AI 站点分享敏感信息 | 只覆盖 Windows 设备 |
| 标签与策略的生效时间 | 改标签、改策略后需等待生效，细节见[敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline) | 规范发布要预留等待期 |

审计、通信合规、eDiscovery（电子取证）、保留策略与 Insider Risk Management（内部风险管理）都可覆盖 AI 交互，建议让违规处置条款与这些能力对应。审计与保留的配置思路见[使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)。

## 限制

- 这些条款是通用框架，需结合贵组织的制度与适用法规定稿。
- DLP 的部分功能（提示词内的敏感信息类型阻止、外部邮件排除与管理单元范围）各租户可用性不一，引用这些功能前要先在本租户确认。具体能力与状态以官方页面为准：[Microsoft Purview DLP for Microsoft 365 Copilot and Cowork](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)。
- 行为准则中的负责任 AI 要求以客户开发的应用为对象，用途限制则同时约束客户、用户与应用。员工日常使用的条款以贵组织签约的条款为准。

## 相关页面

- [Copilot 场景按数据敏感度分级开放](https://docs.lunalight.top/article/m365-scenario-data-tiers)：数据等级的定义与各等级的开放规则。
- [敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)：标签、DLP 与保留策略的上线前配置。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：审计、保留与 eDiscovery 的配置思路。
- [场景输出的验收口径：会议纪要、项目报告与客户简报](https://docs.lunalight.top/article/m365-scenario-acceptance)：场景输出的检查标准，可与本规范的复核要求配合使用。
- [Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident)：Agent 相关事件的 M365 特有处置步骤。
- [上线后问题分流与升级：权限、许可、数据、连接器与事件](https://docs.lunalight.top/article/m365-support-triage)：员工反馈的问题如何分流。

## 参考来源

- [Data, Privacy, and Security for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)：说明 Copilot 的权限范围、活动历史的存储与管理，以及在 My Account 中删除历史。
- [Microsoft Purview DLP for Microsoft 365 Copilot and Cowork | Microsoft Learn](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)：涵盖 DLP 的 Copilot 策略位置、敏感度标签条件，以及标签与策略的生效时间。
- [Microsoft Purview data security and compliance protections for Microsoft 365 Copilot and other generative AI apps | Microsoft Learn](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)：涉及 VIEW 与 EXTRACT 权限要求、端点 DLP，以及审计与 eDiscovery 等功能的适用范围。
- [Application card: Microsoft Copilot (for organizations) | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-application-card)：列出输出核实、高风险领域、重大决策与组织合规义务。
- [Code of Conduct for Microsoft AI Services | Microsoft Learn](https://learn.microsoft.com/en-us/legal/ai-code-of-conduct)：规定禁止用途、AI 内容凭证与违反准则的后果。
