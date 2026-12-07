---
title: 使用 Purview 保护和治理 Copilot 交互
slug: m365-purview-controls
category: Microsoft 365 Copilot 与企业智能体 > 安全、合规与治理
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/purview/ai-m365-copilot
  - https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about
  - https://learn.microsoft.com/en-us/purview/audit-copilot
  - https://learn.microsoft.com/en-us/purview/ai-microsoft-purview
---

# 使用 Purview 保护和治理 Copilot 交互

按审计、敏感度标签、数据丢失防护（DLP）、保留与通信合规（Communication Compliance，审查组织内通信内容的能力）的顺序配置 Microsoft Purview，可以查到 Microsoft 365 Copilot 的交互记录，并限制敏感内容的处理方式。Purview 是微软的数据安全与合规平台，覆盖 Microsoft 365 Copilot 与 Copilot Chat。适合：已开通 Microsoft 365 Copilot 试点，负责审计和数据治理的安全与合规人员，以及 IT 管理人员。

## 解决的典型问题

- 交互记录能不能查到：见“编号步骤”第 1 步。
- 敏感文件和敏感提示怎样限制：见“编号步骤”第 2 步和第 3 步。
- 策略怎样验证，停用一条策略时怎样处理：见“验证”和“回滚或清理”。

## 前提

- **审计已开启。** 审计负责记录 Copilot 交互，未开启时的激活方式见[上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)。
- **具备相应角色。** 创建或编辑 Copilot 相关的 DLP 策略所需的角色见[上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)。Data Security AI Admin 角色无法读取提示和响应内容，排查具体内容时需要另一个有权限的角色。
- **敏感度标签已部署。** 敏感度标签用于标记内容的敏感程度，启用加密的标签还会决定 AI 应用能否返回其中的数据，见步骤 2。

## 编号步骤

![Copilot 交互的运行期控制流程：提交提示、标签检查、DLP 判定、允许或拦截与审计记录](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-purview-controls-01.png)

1. **确认审计与交互记录可查。** 确认审计已开启，Microsoft 365 Copilot 交互会自动记入 Audit (Standard)，在 Purview 门户的 Audit 中按 CopilotInteraction 查找。记录字段与过滤方式（含按 AppIdentity 筛选需先导出的限制）见[Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)。

2. **部署敏感度标签。** 标签的发布、加密权限要求，以及 SharePoint 与 OneDrive 的启用要求见[上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)。标签不能替代权限管理：即使没有标签，Copilot 也只返回用户已有权限访问的数据。

3. **配置 Copilot 相关的 DLP 策略，并先用模拟模式验证。** DLP 按内容或标签限制 Copilot 处理信息的方式，策略的创建与初始配置见[上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)。
   - 可用的控制包括：对含敏感信息类型（SIT，Purview 用来识别特定敏感数据的模式）的提示阻止处理或阻止外部网络搜索；按敏感度标签排除文件和邮件的处理；限制外部发件域的邮件被 Copilot 处理。
   - 同一条规则不能同时使用 SIT 与敏感度标签条件，需要拆成两条规则。
   - 先开启模拟模式，模拟模式支持 Microsoft 365 Copilot 与 Cowork。确认规则匹配符合预期后，再切换为正式执行。

4. **配置保留与通信合规。** 保留策略可自动保留或删除 Copilot 交互，位置与配置见[上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)；取证时的电子取证（eDiscovery）检索方式见[审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)。
   - Communication Compliance 也列在 Purview 支持 AI 交互的能力中，具体配置以官方页面为准。

## 验证

用测试账号按顺序完成下列检查。策略生效后再开始测试，修改标签后需要重新打开文件再测试。

1. 准备两类测试内容：直接输入提示框的文字，以及带敏感度标签的测试文件。
2. 提交提示并记录 Copilot 的回答，与预期结果对照。直接上传的文件内容不在 DLP 的检查范围内，标签排除的效果需要单独测试。
3. 在 Audit 中搜索该测试账号的 CopilotInteraction 记录。对有标签的资源，AccessedResources 会带上敏感度标签 ID；策略阻止或限制资源时，PolicyDetails 会记录相关情况（字段口径见[审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)）。
4. 检查 DLPEvaluationDeferred 字段。若它显示 DLP 评估已延后，在测试记录中标注，不把这次结果当作策略结论。
5. 如需查看交互细节，可打开 DSPM for AI（数据安全态势管理）的活动浏览器。报告数据需要等待至少一天才会显示；查看提示与响应正文还需要 Microsoft Purview Content Explorer Content Viewer 角色组的成员身份。

## 排错

- **策略改动后没有效果。** 策略更新最长约需 4 小时才在 Copilot 体验中生效。先等待，再重新测试。
- **标签规则没有生效。** 标签类规则在 Word、Excel、PowerPoint 中于打开文件时评估，会话中途修改标签后需重新打开文件。文件打开后，这些应用会禁用相关 Copilot 技能。
- **提示拦截结果与预期不一致。** 先确认规则处于模拟模式还是正式执行，再确认 SIT 与标签条件没有放在同一条规则中。检查 DLPEvaluationDeferred 字段后，再判断是否为策略问题。
- **无法查看提示与响应内容。** Data Security AI Admin 角色不能读取这些内容，由有相应权限的人员排查，角色要求见“前提”。

## 回滚或清理

若要停用某条 Copilot 策略：

1. 确认要停用的是包含 Copilot 位置的策略，并记下它的名称与适用范围。
2. 优先将策略切换为模拟模式，观察一段时间后，再决定停用或删除。
3. 保存变更后等待生效，最长约需 4 小时。
4. 验证结束后，删除或移出测试账号与测试文件，避免测试内容留在正式范围内。

## 限制

- 具体能力与状态以官方页面为准，见[使用 Microsoft Purview 管理 Microsoft 365 Copilot 与 Microsoft 365 Copilot Chat 的数据安全与合规](https://learn.microsoft.com/en-us/purview/ai-m365-copilot)。
- DLP 只检查直接输入提示框的文字，无法扫描直接上传到提示中的文件内容。
- DLP 与标签控制只覆盖规则定义的内容和途径。
- 按敏感度标签排除邮件的规则只适用于 2025 年 1 月 1 日及之后发送的邮件，日历邀请不在范围内。
- 非 Microsoft 的 AI 应用，其审计与 Microsoft 365 Copilot 的标准审计范围不同，应分别评估。

## 相关页面

- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：说明 Agent 的身份与访问控制，与 Purview 的治理配置配合使用。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：说明 Copilot 如何按用户权限返回数据，是标签之外的第一层控制。
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：在中国区使用时，确认可用功能与数据驻留差异。
- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：上线前核对审计、标签等前提条件。
- [Microsoft 365 Copilot 企业部署路线图](https://docs.lunalight.top/article/m365-deployment-roadmap)：把治理配置纳入整体推广节奏。
- [敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)：标签、DLP 与保留策略的上线前初始配置与验证顺序，不含运行期控制。
- [Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：审计记录的字段、保留期与取证方式。

## 参考来源

- [Use Microsoft Purview to manage data security & compliance for Microsoft 365 Copilot & Microsoft 365 Copilot Chat](https://learn.microsoft.com/en-us/purview/ai-m365-copilot)：讲 Purview 能力清单、DSPM for AI（经典）入门步骤，以及敏感度标签的加密与权限要求
- [Microsoft Purview DLP for Microsoft 365 Copilot and Cowork](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)：覆盖 DLP 的 Copilot 位置、控制类型、模拟模式、生效时间、邮件覆盖范围与角色要求
- [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot)：覆盖 CopilotInteraction 记录、AccessedResources 与 PolicyDetails 等字段，以及审计过滤方式
- [Microsoft Purview data security and compliance protections for Microsoft 365 Copilot and other generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)：讲 DSPM 的定位、统一审计、eDiscovery、保留与角色要求
