---
title: 敏感度标签、DLP 与保留策略：上线前基线
slug: m365-labels-dlp-baseline
category: Microsoft 365 Copilot 与企业智能体 > 租户与数据准备
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/purview/sensitivity-labels
  - https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about
  - https://learn.microsoft.com/en-us/purview/retention-policies-copilot
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy
  - https://learn.microsoft.com/en-us/purview/ai-microsoft-purview
  - https://learn.microsoft.com/en-us/purview/ai-m365-copilot
---

# 敏感度标签、DLP 与保留策略：上线前基线

敏感度标签用来标注内容等级，也可附带加密。DLP（数据丢失防护）可按条件阻止 Copilot 处理敏感内容。保留策略决定 Copilot 交互（用户提示与 Copilot 响应）保存多久，以及到期后如何删除。上线前至少需要一组敏感度标签和一条只包含 Copilot 位置的 DLP 策略，有留存要求时还需配置 Copilot 保留策略。适合：已完成数据盘点与过度共享评估，准备为试点用户开通 Microsoft 365 Copilot 的管理员与合规负责人。

## 解决的典型问题

- 试点前必须配好哪些标签、DLP 与保留项：见“上线前最少配置”。
- 哪些项目可以放到试点之后再补：见“可后置的项目”。
- 按什么顺序配置，以及怎样确认配置已生效：见“配置步骤”与“验证方法”。

## 前提

- Purview 审计需要先开启。官方入门步骤的第一步即确认这一点，之后在 DSPM for AI（classic，Purview 中面向 AI 的数据安全概览）中切换到 Microsoft 365 Copilot 视图。
- 创建 DLP 策略需要 Entra AI 管理员、Purview 数据安全 AI 管理员等角色。官方建议使用权限最少的角色。
- Copilot 只呈现当前用户至少有查看权限的组织数据，权限沿用 SharePoint 等服务的既有访问控制。标签与 DLP 不能替代权限清理。第三方模型（Anthropic、OpenAI）在 Copilot 中作为子处理方（代为处理数据的第三方）提供，管理员可决定是否启用，并可能适用额外条款。Anthropic 子处理方模型目前不在欧盟数据边界（EU Data Boundary，微软为欧盟客户划定的数据驻留范围）之内，试点前应先决定是否启用。

### 上线前最少配置

| 项目 | 最少配置 | 说明 |
|---|---|---|
| 敏感度标签 | 一组顶层标签，通过发布策略分配给试点用户或组 | 最敏感的标签放在列表底部，优先级由列表顺序决定 |
| 标签加密 | 需要保护的标签配置加密 | 加密内容需用户同时具备 VIEW（查看）与 EXTRACT（提取）权限才会返回 |
| SharePoint 与 OneDrive 标签 | 两处都启用敏感标签 | 官方建议启用，未启用时加密文件的可用范围受限 |
| DLP 策略 | 一条 Custom 模板策略，只选 Copilot 位置，条件包含敏感标签 | 选中该位置后，界面会禁用同一策略的其他位置 |
| 保留策略 | 有留存要求时，为 Microsoft Copilot experiences 位置创建策略 | 新策略不再与 Teams 聊天共用位置 |

### 可后置的项目

这些项目可以在试点之后再补，相关条件仍在逐步推送到各租户，配置也会改变用户的操作习惯。

| 项目 | 后置理由 | 补齐时机 |
|---|---|---|
| 敏感信息类型阻止提示词（处理场景） | 逐步推送到各租户，租户内可用性不一致 | 租户可用且试点结果稳定后 |
| 外部发件人邮件条件 | 需单独评估对邮件流程的影响 | 试点稳定后 |
| 管理单元范围 | 需先在小范围内验证划分方式 | 试点稳定后 |
| 子标签与默认标签 | 影响用户操作习惯，首批标签越少越容易观察 | 试点第二阶段 |
| 自动应用的保留标签 | 用于精确保留 Copilot 引用的文件版本，需求明确后再加 | 合规需求确认后 |
| 其他 DSPM 推荐项 | 最少集合之外的推荐项可以逐项完成 | 试点后逐项完成 |
| 无留存要求时的保留策略 | 没有留存义务时可以暂不配置 | 由合规负责人书面确认 |

## 配置步骤

1. 确认审计与角色。检查 Purview 审计是否已开启，并核对配置人员是否具备创建 DLP 策略所需的最小权限角色。
2. 先建标签再发布。创建试点所需的顶层标签（旧方案称父标签，即 parent label；新方案正逐步改用标签组，即 label group），最敏感的标签放在列表底部。首批标签数量保持较少，层级不宜过深。标签发布的变更最长约 24 小时同步至全组织，应尽早完成。
3. 为 SharePoint 与 OneDrive 启用标签。官方建议为这两处启用敏感标签。未启用时，加密文件的可用范围受限于 Windows 上 Office 应用中的数据使用状态。不要把会应用加密的标签设为文档默认标签，外部协作者可能无法打开加密文件。
4. 创建 DLP 策略。在 Custom 模板中新建策略，只选择 Microsoft Copilot、Copilot Chat 与 Copilot Cowork 位置，并添加敏感标签条件。先以模拟模式（试运行策略、不改变用户操作的模式）运行，确认无误后再正式启用。策略更新最长约 4 小时后在 Copilot 体验中生效。
5. 配置保留策略（有要求时）。新建策略并选择 Microsoft Copilot experiences 位置，保留范围包括用户提示和 Copilot 响应，到期后按规则删除。同一位置存在多条适用的保留策略时，保留时长取所有策略与 eDiscovery（Purview 的检索与保全工具）保留中的最长者。
6. 检查 DSPM for AI 推荐项。确认“Create sensitivity labels for your organization”与“Protect items with sensitivity labels from Copilot processing”两项已完成。

标签先建，因为 DLP 策略的敏感标签条件要引用已存在的标签。标签发布与 DLP 更新都有生效延迟，应预留等待时间再做验证。

## 验证方法

验证以检索结果和实际回答为准。应用界面里是否还能看到某条消息，不能反映合规保留状态。

| 检查项 | 操作 | 预期结果 |
|---|---|---|
| 标签显示 | 用试点测试账号，基于带标签的测试文件提问 | 回答引用中显示优先级最高的标签 |
| 加密权限 | 用只有 VIEW、没有 EXTRACT 权限的账号提问加密内容 | 加密内容不返回 |
| 标签继承 | 基于带标签的源文件，在 Word、PowerPoint 或 Outlook 中用 Copilot 新建内容 | 新内容继承优先级最高的源标签，用户仍可覆盖 |
| DLP 模拟 | 在模拟模式下提交带标签文件的提示 | 策略触发记录可在 DLP 告警与通知中查看 |
| DLP 强制 | 生效后等待最长约 4 小时，用测试账号提问 DLP 所阻止的文件 | Copilot 不读取或使用其内容，回答引用中仍可能出现该文件 |
| 直接上传 | 在提示中直接上传带标签文件 | 此路径不作为通过依据，原因见“限制”一节 |
| 保留 | 在 eDiscovery 案件中，按 Copilot 交互的项目类别检索测试提示与响应，检索语法见[使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls) | 能找到测试提示与响应 |

## 排错

| 现象 | 处理 |
|---|---|
| 标签或 DLP 改动后结果没有变化 | 标签发布变更最长约 24 小时同步，DLP 更新最长约 4 小时生效，先等待再判断 |
| 在 Word、Excel 或 PowerPoint 中改了标签，DLP 结果未变 | 这些应用在文件打开时评估 DLP，会话中改标签需重新打开文件 |
| 界面里能看到或看不到某条消息 | 界面显示不反映合规保留状态，改用 eDiscovery 检索结果判断 |
| 加密文件没有返回 | 确认用户同时拥有 VIEW 与 EXTRACT 权限。未应用标签、但由 Azure 权限管理（含 IRM，即信息权限管理）加密的内容，同样检查这两项 |
| 邮件没有返回 | Copilot 不返回 S/MIME 加密邮件（一种邮件加密标准），这是预期行为 |
| 到期内容没有立即消失 | 删除定时任务通常需要 1 至 7 天才运行。到期内容会先移入名为 SubstrateHolds 的保留位置，之后至少保留 1 天。有其他保留策略或 eDiscovery 保留时，它们会挂起永久删除 |
| 外部协作者打不开文件 | 检查是否把会加密的标签设为默认标签 |
| 阻止提示词的条件不生效 | 先确认租户是否已可用，具体见“限制”一节，不要把它当作上线前的控制手段 |

## 回滚或清理

- DLP：建议先把策略切换为模拟模式观察，再决定是否停用或调整。策略变更最长约 4 小时后生效。
- 标签：调整发布策略后，最长约 24 小时才会生效。
- 保留：清理前先用 eDiscovery 确认哪些内容仍处于保留中，因为其他保留策略或 eDiscovery 保留会挂起永久删除。

## 限制

- DLP 不扫描直接上传到提示中的文件，这一路径无法由 DLP 覆盖。
- 阻止提示词（处理场景）、外部发件人邮件条件与管理单元范围的能力与推送进度会变化，外部邮件条件暂不适用于 Copilot Cowork。具体能力与状态以[Microsoft Purview DLP 官方页面](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)为准。
- 标签数量与层级的上限以官方页面为准，见[Learn about sensitivity labels](https://learn.microsoft.com/en-us/purview/sensitivity-labels)。许可证与计费要求见[许可证、计费与容量结构](https://docs.lunalight.top/article/m365-licensing-capacity)。

## 相关页面

- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：标签、DLP、保留与审计的完整配置及检索方法。上线前只需其中的最少配置与验证顺序。
- [数据盘点与内容责任人清单](https://docs.lunalight.top/article/m365-data-inventory)：确定哪些内容需要标签与 DLP 覆盖。
- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：先收窄权限，再依赖标签与 DLP。
- [试点数据范围选择：站点、库与部门](https://docs.lunalight.top/article/m365-pilot-data-scope)：决定标签与 DLP 先覆盖哪些位置。
- [数据边界与权限验证方法：测试用例与判定](https://docs.lunalight.top/article/m365-permission-verification)：标签与 DLP 之外的权限测试。
- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：上线前的整体检查项。

## 参考来源

- [Microsoft Purview DLP for Microsoft 365 Copilot and Cowork](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)：讲 DLP 的 Copilot 位置、可用条件、模拟模式与管理角色
- [Learn about retention for Copilot and AI apps](https://learn.microsoft.com/en-us/purview/retention-policies-copilot)：讲保留位置、保留内容、删除时间与 eDiscovery 验证
- [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)：讲权限沿用、第三方模型子处理方与欧盟数据边界
- [Microsoft Purview data security and compliance protections for Microsoft 365 Copilot and other generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)：讲加密内容的 VIEW 与 EXTRACT 权限，以及多条保留策略的取值
- [Learn about sensitivity labels](https://learn.microsoft.com/en-us/purview/sensitivity-labels)：讲标签优先级、发布策略、生效时间、默认标签与标签组
- [Use Microsoft Purview to manage data security & compliance for Microsoft 365 Copilot & Microsoft 365 Copilot Chat](https://learn.microsoft.com/en-us/purview/ai-m365-copilot)：讲审计前置、DSPM for AI 推荐项、新建内容继承标签与 eDiscovery 搜索
