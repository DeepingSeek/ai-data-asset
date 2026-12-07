---
title: 中国区 Microsoft 365 Copilot 功能与数据驻留差异
slug: m365-china-region
category: Microsoft 365 Copilot 与企业智能体 > 产品体系与架构
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: architecture-playbook
read_scope: 正文已读
volatility: critical
sources:
  - https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-operated-by-21vianet
  - https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-purview-compliance-portal-availability
  - https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-adr-overview
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy
---

# 中国区 Microsoft 365 Copilot 功能与数据驻留差异

中国区 Microsoft 365 服务由 21Vianet 运营，Copilot 的功能可用性和数据驻留需要按环境逐项确认，不能直接套用全球服务的说明。运营方不同不代表功能全部不可用。21Vianet 版服务说明描述的是部分功能尚未启用。适合：需要判断中国区租户能否使用 Copilot，并要确认数据驻留与治理边界的架构师和合规负责人。

## 解决的典型问题

- 运营方差异与功能可用性差异有什么不同：见“先区分两个维度”。
- 每项功能的中国区状态如何确认：见“功能对照表”。
- 选型前需要确认哪三件事：见“对架构师的含义：选型前要确认的三件事”。

## 先区分两个维度

第一个维度是服务由哪个运营方提供。21Vianet 版服务由 21Vianet 运营并交付，页面称 Microsoft 不直接运营该服务（数据驻留与法律约束的来源见“数据驻留与跨境相关官方说明摘要”）。

第二个维度是每项 Copilot 功能在哪些环境可用，它还取决于已连接体验的设置。Copilot 隐私页说明，在运行最新版应用时，关闭“分析内容的已连接体验”会使 Word、Excel、Outlook、PowerPoint、OneNote 中的 Copilot 功能不可用。

## 边界

21Vianet 版与全球服务的功能进度可能不同，具体差异见服务说明脚注。判断时按功能逐项看，不能因为服务整体有差异就判定所有 Copilot 功能不可用。

Purview（微软的数据安全与合规平台）在 21Vianet 版中只提供部分功能。页面称功能表可能在不另行通知的情况下变化，应以 21Vianet Message Center（管理员接收服务变更通知的入口）的通知为准。平台功能表中“Roadmap.office.com 对部分服务更新”一行在所列计划下均为不提供，查看路线图时要留意这一点。

## 数据流与数据驻留

请求处理的分步流程见[请求处理与数据流](https://docs.lunalight.top/article/m365-request-flow)。全球服务的模型调用路由以隐私页为依据：请求路由到所在地区内最近的数据中心，负载较高时可能调用其他地区的容量，非欧盟客户的查询可能在其他地区处理。中国区这条路径没有对应说明：21Vianet 版服务说明没有 Copilot 条目，Copilot 隐私页也未提及 21Vianet 或中国大陆，因此这段描述不宜直接套用到中国区。

训练相关说明见[数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)。用户交互数据按与租户其他 Microsoft 365 内容一致的合同承诺处理和存储。

## 数据驻留与跨境相关官方说明摘要

- 21Vianet 版服务由 21Vianet 运营并交付，页面表述为数据留在中国境内，并注明服务受中国法律约束（[Microsoft 365 operated by 21Vianet](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-operated-by-21vianet)）。
- 21Vianet 版部分功能尚未启用，功能会逐步与全球服务对齐（同上）。
- ADR（Advanced Data Residency，高级数据驻留）是附加项，为符合条件的租户提供扩展服务覆盖、指定 Local Region Geography（本地区域地理范围）内的静态数据驻留承诺，以及迁移服务。ADR 覆盖表的服务类别中列出 Microsoft 365 Copilot 与 Microsoft 365 Copilot Chat（[Advanced Data Residency](https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-adr-overview)）。
- ADR 资格要求中的 Local Region Geographies 列表未包含中国大陆，资格还要求覆盖租户全部付费许可证。页面也未说明 ADR 是否适用于 21Vianet 运营的租户（同上）。
- Product Terms（产品条款）的数据驻留承诺已把 Copilot 列为覆盖工作负载，ADR 与 Multi-Geo（多地理位置部署）都为 Copilot 提供驻留承诺（[Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)）。
- 页面称，Anthropic 作为子处理方提供的模型目前不在 EU Data Boundary（欧盟数据边界）范围内。第三方模型的数据边界需单独查看子处理方页面（同上）。
- 关闭可选已连接体验可能影响 Web 搜索等功能的可用性（同上）。
- 21Vianet 版 Purview 的正文未提及 Copilot、AI 或 DSPM for AI（DSPM for AI，即面向 AI 的数据安全态势管理）（[Microsoft Purview operated by 21Vianet](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-purview-compliance-portal-availability)）。

## 功能对照表

下表列出各功能的中国区状态与确认方式。

| 功能 | 中国区状态 | 确认方式 | 官方来源 |
| --- | --- | --- | --- |
| Microsoft 365 Copilot | 21Vianet 服务说明未列出 | 在服务说明中查找对应条目，未找到 | [21Vianet 服务说明](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-operated-by-21vianet) |
| Copilot Chat | 21Vianet 服务说明未列出 | 同上 | [21Vianet 服务说明](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-operated-by-21vianet) |
| Copilot 可选已连接体验（如 Web 搜索） | 隐私页未提及中国区 | 查看隐私页的隐私控制相关章节 | [Copilot 隐私页](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy) |
| ADR 对 Copilot 的驻留承诺 | ADR 页未说明适用于 21Vianet 租户 | 查看 Local Region Geographies 与租户适用范围 | [ADR 概览](https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-adr-overview) |
| Retention labels（保留标签） | 不支持 | 查看服务说明的 Data lifecycle 部分 | [21Vianet 服务说明](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-operated-by-21vianet) |
| Advanced Data Governance、Customer Lockbox、eDiscovery（电子取证）(Premium) | 所列计划均未提供 | 查看服务说明的计划表 | [21Vianet 服务说明](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-operated-by-21vianet) |
| 手动敏感度标签、DLP（数据丢失防护）、eDiscovery (Standard) | 按计划不同 | 按计划逐项确认 | [Purview 功能可用性](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-purview-compliance-portal-availability) |
| Audit (Standard) | 所列计划均可用 | 对照计划列确认 | [Purview 功能可用性](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-purview-compliance-portal-availability) |
| Teams DLP、客户管理密钥（Customer Managed Key） | 有限子集，页面称无确认的时间表 | 脚注针对 E5 授权的 Information Protection and Governance 套件 | [Purview 功能可用性](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-purview-compliance-portal-availability) |
| Information Barrier（信息屏障） | 有限子集，页面称无确认的时间表 | 所属 IRM 功能组由 Purview E5 授权 | [Purview 功能可用性](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-purview-compliance-portal-availability) |

## 对架构师的含义：选型前要确认的三件事

1. 确认服务运营方。先判断目标租户属于 21Vianet 运营的服务还是全球服务，因为数据驻留与法律约束随运营方而变，功能进度也不同。
2. 逐项确认功能状态。Copilot 与 Copilot Chat 在 21Vianet 服务说明中没有对应条目，需逐项查找。Purview 相关能力按计划和子集分别确认，部分功能可用不代表其他能力也可用。
3. 确认数据驻留与跨境边界。需要明确模型推理位置、第三方模型的子处理方边界，以及 ADR 是否适用于该租户。21Vianet 版服务说明与 ADR 页面都没有给出这些中国区说明，方案中应把这三点列为上线前必须落实的事项，并记录结论。

## 失败模式

- 把运营方差异当成全部功能不可用。页面描述的是部分功能尚未启用，整体判断会误判选型结论。
- 把全球服务的 Copilot 隐私说明套用到中国区，导致对数据处理位置的判断出错。
- 按路线图推断中国区的功能进度。Roadmap.office.com 对部分服务更新不提供，这种推断会失效。
- 把 Purview 的有限子集当作完整能力。例如页面把 Teams DLP 与 Customer Managed Key 列为有限子集，治理设计会留下缺口。

## 限制

- 具体能力与状态以官方页面为准，参见 [Microsoft 365 operated by 21Vianet 服务说明](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-operated-by-21vianet) 与 [Microsoft Purview operated by 21Vianet 功能可用性](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-purview-compliance-portal-availability)。

## 相关页面

- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：各产品与能力的整体位置，适合先建立全局视图。
- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：按场景选择产品形态。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：权限模型如何决定 Copilot 能访问的内容。
- [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)：全球服务中一次请求的分步处理路径；中国区不直接套用其中的驻留说明。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：Purview 相关控制的落地步骤。
- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：上线前的租户准备项。

## 参考来源

- [Microsoft 365 operated by 21Vianet - Service Descriptions | Microsoft Learn](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-operated-by-21vianet)：21Vianet 版服务说明、计划表、平台功能与脚注
- [Microsoft Purview operated by 21Vianet - Service Descriptions | Microsoft Learn](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-purview-compliance-portal-availability)：21Vianet 版 Purview 功能可用性表与脚注
- [Advanced Data Residency: Overview and requirements - Microsoft 365 Enterprise | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-adr-overview)：ADR 覆盖表与资格要求
- [Data, Privacy, and Security for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)：Copilot 数据使用、交互数据存储、数据驻留与隐私控制
