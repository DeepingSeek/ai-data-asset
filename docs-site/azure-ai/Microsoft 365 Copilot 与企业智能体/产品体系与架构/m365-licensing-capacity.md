---
title: 许可证、计费与容量结构
slug: m365-licensing-capacity
category: Microsoft 365 Copilot 与企业智能体 > 产品体系与架构
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: critical
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options
  - https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing
  - https://learn.microsoft.com/en-us/copilot/plan/compare-copilot-e3-e5-e7
---

# 许可证、计费与容量结构

Microsoft Copilot 可以作为附加项（叠加在用户已持有的 Microsoft 365 套餐上分配的许可）分配到符合条件的商业、美国政府或教育订阅，也可以包含在一种包含式套餐中提供。在 Copilot Studio 中运行的代理另按 Copilot Credits（Copilot Studio 的统一计量单位）计量，预付容量按月执行。适合：负责分配许可、估算代理用量的 IT 管理员，以及审核采购结构的财务与采购负责人。

## 解决的典型问题

- 基础许可、附加项与前置许可如何搭配：见“许可的组成”一节。
- 代理用量如何计量，预付容量超量会怎样：见“容量与计费”一节。

## 许可的组成

下表列出三个层级。附加项需要前置基础许可才能生效，包含式套餐则把 Copilot 与其他能力放在同一套餐中。

| 层级 | 含义 | 要点 |
|---|---|---|
| 前置基础许可 | 用户已持有的 Microsoft 365 套餐，是附加项的前提 | 按商业、美国政府和教育三类订阅分别列出 |
| Microsoft Copilot 附加项 | 叠加在前置基础许可上分配的许可 | Microsoft Copilot Business 按年承诺，面向用户数在上限以内、持有符合条件的 Microsoft 365 Business 许可的组织；超过上限应选择企业版许可选项 |
| 包含式套餐 | 把 Copilot 与其他能力放入同一套餐 | 包含较高层级企业套餐的全部能力，并把 Microsoft Copilot、Microsoft Entra Suite 和 Microsoft Agent 365 纳入同一许可 |

分配时需注意三点：

- 附加项与其前置服务计划必须分配到同一组，否则分配失败。
- 购买或分配前，先依据 Microsoft Product Terms（微软产品条款）与服务说明确认资格。
- 可用 Copilot 服务计划诊断工具检查单个账户是否满足访问 Copilot 功能的条件。

## 容量与计费

Copilot Studio 的用量以 Copilot Credits 计量。该单位自 2025 年 9 月 1 日起取代原来的“messages”计量，每包数量和按量费率未变。

按量付费与预付是两种获取方式，容量约束不同：

| 获取方式 | 计费方式 | 容量特点 |
|---|---|---|
| 按量付费 | 经 Azure 订阅按月结算 | 按实际用量结算 |
| 一年期预购计划（Copilot Credit Commit Units） | 一年期预付 | 预付容量按月强制执行，未用完的积分不结转 |
| Copilot Credit 预付包订阅 | 预付包订阅 | 预付容量按月强制执行；超量时会触发技术限制，可能导致服务拒绝 |

下表列出两个影响用量的因素。

| 因素 | 对用量的影响 |
|---|---|
| 运行入口与身份 | 持有 Microsoft 365 Copilot 许可的用户，在 Copilot Chat、Teams 或 SharePoint 中以自身身份运行代理时，经典答案、生成式答案和 Graph 租户接地（依据组织数据作答）不计入按量计费表 |
| 任务复杂度 | 每次响应或动作计入的积分，取决于任务的复杂度 |

## 限制

- 价格与具体数量不列出。能力与状态以官方页面为准：[License Options for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options)。
- 计费说明只覆盖 standard harness（标准运行形态）下的代理与 agent flows。完整计费规则以该页所列的 Copilot Studio Licensing Guide 和 Copilot Credits Guide 为准：[Standard harness licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)。
- 许可的分配、调岗与回收操作由下方相关页面说明。

## 相关页面

选人、分配与入口选型的内容见下列页面。

- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：入口与构建路径的选型对比。
- [试点用户、业务场景与许可证选择](https://docs.lunalight.top/article/m365-pilot-selection)：哪些用户和场景先分配许可，以及分配许可时要考虑的结构问题。
- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：整体产品结构与能力范围，适合先建立全局认识。
- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：租户与数据准备的检查项。

## 参考来源

- [License Options for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options)：说明许可的组成、附加项与前置许可、资格条件和诊断工具
- [Assign or unassign licenses to a group in the Microsoft 365 admin center - Microsoft 365 admin | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses)：说明附加项与前置服务计划必须同组分配的规则
- [Standard harness licensing - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing)：说明 Copilot Credits、获取方式、预付容量与计量范围
- [Compare Copilot in E3, E5, and E7 | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/compare-copilot-e3-e5-e7)：对比各套餐中 Copilot 包含的能力
