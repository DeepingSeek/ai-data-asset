---
title: "Copilot 场景按数据敏感度分级开放"
slug: m365-scenario-data-tiers
category: Microsoft 365 Copilot 与企业智能体 > Copilot 应用与场景
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy
  - https://learn.microsoft.com/en-us/purview/sensitivity-labels
  - https://learn.microsoft.com/en-us/purview/ai-microsoft-purview
  - https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about
  - https://support.microsoft.com/office/0bf9dd3c-96f7-44e2-8bb8-790bedf066b1
---

# Copilot 场景按数据敏感度分级开放

Copilot 场景应先判断数据等级，再决定是否开放：公开和内部资料在用户已有权限的范围内开放。机密资料需要加密或 DLP（数据丢失防护，依策略阻止敏感内容被 Copilot 处理的功能）保护后才开放。高度机密资料默认不进入 Copilot 场景。Copilot 只呈现用户本来就有查看权限的组织数据，所以等级规则要与权限、标签一起执行，单独依赖其中一项不够。适合：负责客户、财务、人事、法务资料的数据责任人，以及需要决定开放范围和演示口径的安全与合规人员。

## 解决的典型问题

- 客户资料、财务、人事、法务各自能否进入 Copilot 场景：见“适用与不适用”一节。
- 敏感度标签与数据等级如何对应，跨等级汇总的输出按哪一级处理：见“权衡或对比”一节。
- 外部参会人和客户保密文档出现在会议或演示中时怎么处理：见“选择路径”第 5 步。

## 适用与不适用

数据敏感度标签是 Microsoft Purview（微软的数据安全与合规产品）中用来给文件和邮件分类的标记。官方示例标签为 Personal、Public、General、Confidential、Highly Confidential，这些标签可以自定义，名称和数量由贵组织决定。

表中用 L1 至 L4 表示四个等级。标签可以施加加密、页眉页脚或水印，也可以只作分类标记，所以对应到某个等级时还要检查标签是否带加密。

| 等级 | 对应标签示例 | 典型内容 | Copilot 场景口径 |
|---|---|---|---|
| L1 公开 | Public，或未加标签 | 已对外发布的产品资料 | 在用户权限范围内开放 |
| L2 内部 | General | 部门周报、会议纪要、流程文档 | 在权限范围内开放，过度共享的站点先整改 |
| L3 机密 | Confidential | 客户合同与报价、财务预测、项目方案 | 按部门或项目小范围开放，须有加密或 DLP 覆盖 |
| L4 高度机密 | Highly Confidential | 人事档案、薪酬、法务函件、并购材料 | 默认不开放，仅在合规批准的专用场景中试点 |

### 按内容类型的开放规则

| 内容类型 | 默认等级 | 开放规则 |
|---|---|---|
| 客户资料（合同、报价、需求文档） | L3 | 项目团队与客户责任人可用，对外共享前先检查标签与 DLP |
| 财务（预算、预测、利润明细） | L3 或 L4 | 管理层可用于汇总，明细表默认不开放 |
| 人事（档案、薪酬、绩效） | L4 | 默认不开放，仅人事团队在批准的场景中使用 |
| 法务（合同审阅、诉讼与监管函件） | L4 | 默认不开放；Copilot 不返回使用 S/MIME（一种邮件加密标准）的邮件 |

## 权衡或对比

标签优先级由列表顺序决定，最严格的标签应放在列表底部。Copilot 在多源内容生成或引用时选用优先级最高（通常最严格）的标签，所以把 L2 与 L3 资料合成一份简报时，输出标签取优先级更高的那一个。

等级规则依赖三层控制：

- 权限决定用户能拿到哪些内容。
- 加密标签会触发 Copilot 的 VIEW（查看）与 EXTRACT（复制内容）权限检查，两项都具备时才返回内容。
- DLP 依据敏感度标签阻止 Copilot 处理带标签的组织内容。

未加密的标签不会触发这两项检查，所以 L3 与 L4 不能只靠打标签，要配合加密或 DLP。具体配置见[敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)。

| 开放策略 | 做法 | 好处 | 代价 |
|---|---|---|---|
| 全部开放 | 只靠用户权限，不分等级 | 上手最快 | 权限过宽时，可呈现的内容最多 |
| 按等级开放 | 按 L1 至 L4 设定规则，权限、标签与 DLP 配合 | 风险与收益可以分开管理 | 需要维护标签口径与责任人 |
| 一刀切排除 | 所有场景都排除敏感资料 | 风险最低 | 客户与财务场景无法使用，采用率低 |

建议按等级开放：L1 与 L2 场景可以先行上线，L3 与 L4 按控制措施逐步放开。

## 选择路径

1. 盘点等级与责任人。用[数据盘点与内容责任人清单](https://docs.lunalight.top/article/m365-data-inventory)列出每类内容的责任人，按上表给站点与库标注等级，并确认标签名称与列表顺序。
2. 收敛权限。L2 及以上的站点先检查访问范围，过度共享的站点先整改再开放场景。Copilot 只呈现用户已有查看权限的内容，权限过宽时，Copilot 能呈现的内容也随之增加。
3. 为 L3 与 L4 配置加密或 DLP。给 L3 与 L4 绑定加密标签或 DLP 策略。在 Word、Excel、PowerPoint 中，会话中途改标签要到文件下次打开才生效，策略变更也需要预留生效时间。
4. 检查隐私控制与提示说明。确认没有关闭“分析内容的已连接体验”相关控制，否则 Word、Excel、PowerPoint、Outlook、OneNote 中的 Copilot 功能会不可用。把 DLP 的“了解访问限制”链接指向企业自己的合规说明页，让用户了解内容被拦截的原因。
5. 确定演示口径。演示前按下列规则准备：
   - 外部参会人看不到贵组织的敏感度标签，演示内容只用 L1 资料，不依赖标签提示判断等级。
   - 客户保密文档不在会议中直接打开，也不让 Copilot 处理；需要展示结构时，使用同等格式的虚构样例。
   - Copilot 在本组织之外托管的会议中不工作，因此不向外部参会人承诺 Copilot 的行为。
   - 会议组织者通过“允许 Copilot 和 Facilitator”选项控制本会议是否启用 Copilot。需要会后回顾（recap）时必须开启转录；仅会中模式下，未转录内容与 Copilot 交互在会议结束后即失效。
   - 敏感度标签禁止导出会议内容时，Copilot 回复无法导出到 Word 或 Excel，演示前要确认标签设置。
   - 系统会存储演示中的提示词与回复，管理员可通过 Content search（Purview 的内容检索功能）或 Purview 查看，并为聊天交互设置保留策略，演示账户与内容按真实使用对待。

## 限制

- 等级划分、开放规则与演示口径需按贵组织的标签、合规要求和适用法规调整。
- 上传到提示中的文件内容不在 DLP 扫描范围内，DLP 只检查用户在提示中输入的文本；标签规则阻止的文件和邮件仍可能出现在引用中。
- 会议转录与回顾的存储位置、会议外人员的访问范围，以及访客在贵组织会议中的使用方式，具体能力与状态以官方页面为准：[Copilot in Teams meetings](https://support.microsoft.com/office/0bf9dd3c-96f7-44e2-8bb8-790bedf066b1)。

## 相关页面

- [场景适配判断：Copilot 直接用、Agent 与人工流程的分界](https://docs.lunalight.top/article/m365-scenario-fit)：判断哪些任务适合 Copilot 直接处理，哪些需要 Agent 或人工流程。
- [场景输出的验收口径：会议纪要、项目报告与客户简报](https://docs.lunalight.top/article/m365-scenario-acceptance)：会议纪要、项目报告与客户简报的检查标准。
- [敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)：标签、DLP 与保留策略的上线前配置基线。
- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：权限暴露面的排查方法。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：审计、保留与 eDiscovery 的配置思路。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：Copilot 如何在用户权限内取数，这是等级规则的前提。

## 参考来源

- [Data, Privacy, and Security for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)：权限模型、交互记录的存储与管理、隐私控制对 Office 应用中 Copilot 功能的影响
- [Learn about sensitivity labels | Microsoft Learn](https://learn.microsoft.com/en-us/purview/sensitivity-labels)：标签示例与可自定义性、标签优先级、EXTRACT 权限与标签可见范围
- [Microsoft Purview data security and compliance protections for Microsoft 365 Copilot and other generative AI apps | Microsoft Learn](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)：加密内容的 VIEW 与 EXTRACT 要求、未加密标签的作用、S/MIME 邮件、DLP 与审计覆盖
- [Microsoft Purview DLP for Microsoft 365 Copilot and Cowork | Microsoft Learn](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)：DLP 的 Copilot 策略位置、标签规则的适用范围、标签生效时间、上传文件的扫描范围与策略生效时间
- [Copilot in Teams meetings（Microsoft 支持页面）](https://support.microsoft.com/office/0bf9dd3c-96f7-44e2-8bb8-790bedf066b1)：会议中 Copilot 的启用控制、转录前提、导出限制与外部会议的适用范围
