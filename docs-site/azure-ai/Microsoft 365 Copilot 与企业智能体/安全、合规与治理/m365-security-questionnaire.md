---
title: 客户安全问卷的答题口径与证据对照
slug: m365-security-questionnaire
category: Microsoft 365 Copilot 与企业智能体 > 安全、合规与治理
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy
  - https://learn.microsoft.com/en-us/copilot/plan/manage-public-web-access
  - https://learn.microsoft.com/en-us/purview/retention-policies-copilot
  - https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor
---

# 客户安全问卷的答题口径与证据对照

客户问卷中关于 Copilot 的数据问题，可以按七类作答：数据使用、模型训练、驻留、审计、保留、网页搜索数据流和第三方模型。每类写一句口径，并附上对应的管理控制点与可导出的证据。口径只写官方页面支持的行为。
适合：安全与合规团队逐条填写客户安全问卷，并需要为每个答案准备证据的场景。

## 解决的典型问题

- [问卷问 Copilot 是否用客户数据训练模型](#模型训练)：给出训练相关的统一口径。
- [网页搜索会把什么发给外部](#网页搜索数据流)：区分完整提示词与生成的搜索查询。
- [第三方模型是否在同一边界内](#第三方模型)：区分 Anthropic 模型的条款与驻留范围。

## 数据使用

| 维度 | 内容 |
|---|---|
| 答题口径 | Copilot 只呈现用户已至少具有查看权限的数据，并遵循敏感度标签（数据分级标记）与 IRM（信息权限管理）使用权限。Copilot 服务已选择退出带人工审核的滥用监控。 |
| 控制点 | 文件与站点权限、Purview（微软的合规与数据治理产品）敏感度标签、IRM 使用权限 |
| 证据 | 权限验证的测试记录与标签配置截图，方法见[权限验证方法](https://docs.lunalight.top/article/m365-permission-verification) |
| 官方依据 | [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy) |

## 模型训练

| 维度 | 内容 |
|---|---|
| 答题口径 | 提示词、回复和通过 Microsoft Graph（访问 Microsoft 365 数据的统一接口）访问的数据，不用于训练基础大语言模型（底层通用模型），包括 Microsoft Copilot 使用的模型。可选的用户反馈同样不用于训练。 |
| 控制点 | 服务承诺条款；管理员可通过管理控制管理反馈 |
| 证据 | 问卷附上官方隐私页面链接作为依据 |
| 官方依据 | [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy) |

## 驻留

| 维度 | 内容 |
|---|---|
| 答题口径 | 欧盟客户受 EU Data Boundary（欧盟数据边界）覆盖。全球流量可能发往欧盟及其他地区做大语言模型处理，欧盟以外客户的查询可能在美国、欧盟或其他地区处理。 |
| 模型调用 | 调用通常路由到所在区域最近的数据中心，高负载时可能调用其他有容量的区域。 |
| 控制点 | ADR（高级数据驻留）与 Multi-Geo（多地理位置部署）中的驻留承诺，自 2024 年 3 月 1 日起适用 |
| 证据 | ADR 或 Multi-Geo 的配置状态记录；存储地区与模型处理地区分开描述 |
| 官方依据 | [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy) |

## 审计

| 维度 | 内容 |
|---|---|
| 答题口径 | 交互数据（提示词、回复和引用依据）在 Microsoft 365 内加密存储，并受组织的合同承诺约束。 |
| 查看方式 | 管理员可通过内容搜索或 Purview 查看和管理交互数据。 |
| 控制点 | 内容搜索、Purview 搜索、eDiscovery（电子数据取证搜索） |
| 证据 | 内容搜索的导出结果。统一审计日志的字段范围见[限制](#限制)。 |
| 官方依据 | [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy) |

## 保留

| 维度 | 内容 |
|---|---|
| 答题口径 | Copilot 保留策略与 Teams 聊天保留策略分开配置，可通过“Microsoft Copilot experiences”位置覆盖 Microsoft 365 Copilot 的提示词与回复。 |
| 存放位置 | Copilot 消息存放在用户 Exchange（微软邮件服务）邮箱的隐藏文件夹中。永久删除之前，eDiscovery 可以搜索这些消息。 |
| 控制点 | Purview 中的 Copilot 保留策略。同一位置的其他保留策略、Litigation Hold（诉讼保留）、延迟保留（delay hold）或 eDiscovery 保留适用于该邮箱时，永久删除会暂停。 |
| 证据 | 保留策略配置记录与 eDiscovery 搜索结果。Copilot 应用中可见的消息不能代表保留状态，应以 eDiscovery 工具验证。 |
| 官方依据 | [Learn about retention for Copilot and AI apps](https://learn.microsoft.com/en-us/purview/retention-policies-copilot) |

删除不会立即完成。保留计时任务通常在 1 至 7 天内运行，消息在 SubstrateHolds（上述隐藏文件夹的系统名称）中至少保留 1 天，之后系统才会永久删除。问卷中写删除时间时，应以这一延迟为准。

用户通过 My Account 门户删除 Copilot 活动历史（提示词与回复）后，消息同样进入 SubstrateHolds，并受同样的计时影响。

## 网页搜索数据流

开启网页搜索后，Copilot 发给 Bing 的内容按下表区分。

| 数据 | 是否发送给 Bing |
|---|---|
| 生成的简短搜索查询 | 是 |
| 完整提示词 | 否，极短的完整提示词例外 |
| Microsoft 365 整份文件 | 否，但查询可能受文档内容影响 |
| Entra（微软身份服务）标识符（用户名、域、租户 ID） | 否 |
| 客户端 IP 地址 | 是，用于本地化结果 |

| 维度 | 内容 |
|---|---|
| 边界 | 在客户未另行指示的情况下，提示词与回复留在 Microsoft 365 服务边界内。 |
| 查询条款 | 生成的搜索查询受 Microsoft 服务协议和隐私声明约束，Product Terms（产品条款）另有承诺，不受 DPA（数据处理附录）约束。 |
| 适用范围 | EU Data Boundary 与 HIPAA（美国医疗健康信息隐私法规）不适用于这些查询。 |
| 查询用途 | 依 Product Terms 承诺，生成的搜索查询不用于训练生成式 AI 基础模型或改进 Bing，并视为客户机密信息。 |
| 日志 | 网页搜索查询日志可在 eDiscovery 与 DSPM for AI（Purview 中面向 AI 应用的数据安全态势管理）中搜索和审计。 |
| 控制点 | Cloud Policy 服务（集中管理租户策略的服务）中的 Allow web search in Copilot 策略，以及用户侧的 Web content 开关 |
| 证据 | 查询日志的导出结果，以及 Allow web search 策略的配置记录 |
| 官方依据 | [Data, privacy, and security for web search in Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/manage-public-web-access) |

未配置管理员策略时，网页搜索默认可用，除非关闭可选的连接体验。美国政府 GCC（政府社区云）与 DoD（国防部环境）客户默认关闭，需通过策略开启。

## 第三方模型

| 维度 | 内容 |
|---|---|
| 答题口径 | Anthropic 是 Microsoft 的子处理方（受 Microsoft 委托处理客户数据的第三方）。除标注为 Anthropic models with Data Retention 的模型外，Claude 模型适用 Product Terms 与 DPA。 |
| 驻留 | Copilot 中的 Claude 模型目前不在 EU Data Boundary 与境内处理承诺之内。欧盟、欧洲自由贸易联盟（EFTA）和英国租户默认关闭这些模型。 |
| 默认状态与可用范围 | 大多数商业云客户默认开启，欧盟、EFTA 和英国除外；GCC High、DoD 等主权云不提供这些模型。 |
| 保留 | Anthropic models with Data Retention（下称 Data Retention 模型）默认关闭，需管理员单独开启。开启后，Anthropic 作为独立处理方。 |
| 保留期限 | 开启后，Anthropic 依其自身条款可能保存大部分输入和输出最多 30 天；信任与安全用途的内容最长两年，分类评分最长七年。未经明示许可，保留数据不用于训练。 |
| 控制点 | Microsoft 365 管理中心 Copilot 设置中名为 AI providers operating as Microsoft subprocessors 的页面（界面名称以官方页面为准），可按用户或安全组限制，也可关闭 Anthropic 子处理方功能 |
| 证据 | 上述设置的截图或导出记录 |
| 官方依据 | [Claude models from Anthropic in Microsoft Online Services](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor) |

## 限制

- 合同层面的答复以 Product Terms 与 DPA 原文为准，这些内容不替代合同条款。
- 具体能力、功能开关、产品名称和地区支持以官方页面为准，例如 [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)。Anthropic 相关设置将于 2026 年 12 月 9 日起有重要变更，答复前以 [Claude models from Anthropic in Microsoft Online Services](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor) 为准。
- 范围只限于 Anthropic 提供的 Claude 模型，不包括统一审计日志中 Copilot 的具体字段、未配置保留策略时的默认保留期限、分国家的驻留清单，以及其他第三方模型。

## 相关页面

- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：权限、标签与数据可见范围的架构解释。
- [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)：提示词从请求到回复的数据流动过程。
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：中国区的功能与驻留差异。
- [Copilot 与 Agent 的审计证据清单](https://docs.lunalight.top/article/m365-audit-evidence)：审计证据的取得与整理方式。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：保留、搜索与治理的配置步骤。
- [数据边界与权限验证方法：测试用例与判定](https://docs.lunalight.top/article/m365-permission-verification)：验证权限边界的测试方法。
- [管理中心职责边界：M365、Power Platform、Entra、Purview、Defender](https://docs.lunalight.top/article/m365-control-plane-boundary)：各控制点归属的管理中心。

## 参考来源

- [Data, Privacy, and Security for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)：讲数据使用、模型训练、驻留，以及交互数据的存储与搜索。
- [Data, privacy, and security for web search in Microsoft Copilot and Microsoft Copilot Chat | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/manage-public-web-access)：讲网页搜索的数据流、数据用途与管理控制。
- [Learn about retention for Copilot and AI apps | Microsoft Learn](https://learn.microsoft.com/en-us/purview/retention-policies-copilot)：讲 Copilot 保留策略、删除延迟与保留暂停的条件。
- [Claude models from Anthropic in Microsoft Online Services | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor)：讲第三方模型的子处理方关系、驻留范围与管理设置。
