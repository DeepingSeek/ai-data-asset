---
title: 试点数据范围选择：站点、库与部门
slug: m365-pilot-data-scope
category: Microsoft 365 Copilot 与企业智能体 > 租户与数据准备
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery
  - https://learn.microsoft.com/en-us/sharepoint/restricted-access-control
  - https://learn.microsoft.com/en-us/sharepoint/advanced-management
  - https://learn.microsoft.com/en-us/sharepoint/data-access-governance-reports
  - https://learn.microsoft.com/en-us/copilot/plan/architecture-data-protection-auditing
---

# 试点数据范围选择：站点、库与部门

试点数据源应选权限已整理、负责人明确、内容与试点场景相关的站点、文档库与部门，并把高泄露风险、正在审查权限和无人维护的内容排除在外。Copilot 只总结或引用用户已获授权的内容，已过度共享的内容也可能提供给所有有权访问的人，所以数据源的权限状态决定试点结果能否采信。适合：负责划定试点数据范围的 SharePoint 管理员、数据治理负责人与站点负责人。

## 解决的典型问题

- [哪些站点和库可以进入试点](#适用与不适用)：按权限、负责人和内容状态逐项判断。
- [哪些内容要排除，用什么手段](#权衡与对比)：比较排除、受限内容发现与受限访问控制。
- [数据范围怎样定下来](#选择路径)：从权限基线到交接清单的五个步骤。

## 适用与不适用

站点或库是否纳入，按其状态逐项判断。受限内容发现（RCD）是一项站点设置，可让内容不再出现在组织级搜索与 Copilot 发现场景中；受限访问控制（RAC）也是站点设置，可把访问限定在指定控制组内。

| 站点或库的情形 | 判断 | 理由 |
|---|---|---|
| 权限覆盖面广，含外部来宾或“所有人（外部用户除外）”权限 | 整改后再纳入 | Copilot 可能把过度共享的内容提供给所有有权访问的人 |
| 财务、人力资源等高泄露风险站点 | 排除，或先用 RAC 收紧 | 试点初期建议先排除 |
| 正在审查权限的站点 | 暂不纳入，审查结束后再评估 | 审查期间权限频繁变动，结果不稳定 |
| 无负责人或长期不活跃的站点 | 不纳入 | 站点所有权策略与不活跃站点策略可找出这类站点；无人维护的权限问题难以在试点中修正 |
| 带 DKE（双密钥加密）保护的内容 | 不纳入，并单独记录 | Copilot 无法访问 DKE 保护的内容，纳入后试点结果不能代表正式部署 |
| 权限干净、负责人明确、内容与试点场景相关 | 纳入 | 回答依据可追溯，问题有人跟进 |

## 权衡与对比

比较三种处理方式对已有访问和 Copilot 结果的影响：

| 手段 | 对已有访问的影响 | 对搜索与 Copilot 的影响 | 适用情形 |
|---|---|---|---|
| 试点数据源排除 | 不改变站点权限 | 只在试点期间隔离，正式部署后 Copilot 仍会访问这些内容 | 试点期间隔离内容 |
| 受限内容发现（RCD） | 不改变权限，有权用户仍可直接访问 | 在组织级搜索与 Copilot 发现场景中隐藏，内容不从索引移除 | 高泄露风险站点、权限审查中的站点、分阶段推广 |
| 受限访问控制（RAC） | 组外用户即使有权限或共享链接也无法访问 | 组织级搜索与 Copilot 同样遵守该策略 | 需要立即收紧的高敏感站点 |

RCD 可在 SharePoint 管理中心或 PowerShell 中开启。RAC 的控制组可以是 Microsoft 365 组或 Microsoft Entra 安全组，把人加入控制组不会自动授予访问权，用户仍需拥有站点或文件的访问权限。

使用 RCD 需要 Copilot 许可与 SharePoint Advanced Management（SAM，SharePoint 的高级管理能力）。RAC 的前提条件同样是 SAM 的前提条件。共享渠道站点和私有渠道站点不随团队站点自动继承 RAC，需逐个单独配置。

### 选择标准

划定数据范围时，按维度逐项判断。其中 EEEU 指“所有人（外部用户除外）”权限。

| 维度 | 判断方法 | 依据 |
|---|---|---|
| 权限范围 | 用数据访问治理快照找出覆盖面广、含外部来宾或 EEEU 权限的站点 | 快照报告可作为候选站点的筛选依据 |
| 负责人 | 站点有可联系的负责人，无人负责的站点不纳入 | 站点所有权策略可要求站点有负责人，不符合时通知 |
| 活跃度 | 用不活跃站点策略找出长期不用的站点，不作为试点数据源 | 不活跃站点策略可检测不活跃站点并通知站点所有者 |
| 标签与加密 | 统计库内带敏感度标签和 DKE 加密的文件比例 | 敏感度标签与加密影响 Copilot 能否总结内容 |
| 自定义权限文件 | 统计库内带用户自定义权限的加密文件占比 | Copilot 通常无法使用未打开的此类文件，官方列有例外 |
| 内容量与生效时间 | 大站点收紧后生效更慢，应提前安排 | 大站点的设置生效更慢 |
| 部门边界 | 部门边界清楚的站点可对应一个控制组 | RAC 控制组可用 Microsoft 365 组或 Microsoft Entra 安全组 |
| 场景相关性 | 站点内容能否支撑选定场景 | 内容不能支撑场景，试点结果无法采信 |

选择时以站点归属的部门为准。站点与部门的对应关系确定后，再决定哪些站点用 RAC 收紧。

## 选择路径

1. 用数据访问治理快照建立基线，列出候选站点，标出覆盖面广、含外部来宾或 EEEU 权限的站点。快照报告与补救操作需要 SAM。
2. 按适用与不适用表剔除高泄露风险、正在审查权限、无负责人和长期不活跃的站点，并为每项排除记录理由。
3. 对保留的站点检查敏感度标签、DKE 加密和带用户自定义权限的加密文件占比，占比偏高的库先整改，再决定是否纳入。
4. 对需要收紧的站点，只需在组织级搜索与 Copilot 发现场景中隐藏时用 RCD，需要限制访问时用 RAC。收紧后按内容量留出生效时间，共享渠道与私有渠道站点逐个配置。
5. 把最终的站点与库清单交给试点人与场景选择流程，并为所有排除项安排正式部署前的整改计划。

## 限制

- 选择标准需按组织的敏感度分类调整，不能照搬为唯一依据。
- RCD 是为部署期间审查权限设计的临时治理控制，过度使用会减少组织级搜索和 Copilot 可用的内容；它只隐藏组织级搜索与 Copilot 发现场景，站点上下文搜索、Feed、推荐和已打开文档的总结不受影响。
- 在 Teams 会议与聊天中，敏感度标签目前无法识别，因此不能只靠标签排除这类内容。具体能力与状态以官方页面为准：[Data protection and auditing for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/architecture-data-protection-auditing)。

## 相关页面

- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：确定数据范围前要确认的租户条件。
- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：用快照与活动报告找出权限过宽的站点。
- [数据盘点与内容责任人清单](https://docs.lunalight.top/article/m365-data-inventory)：为每个站点和库确认内容责任人。
- [敏感度标签、数据丢失防护（DLP）与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)：标签覆盖与 DLP 设置对试点数据的影响。
- [上线前是否需要清理历史数据](https://docs.lunalight.top/article/m365-cleanup-before-launch)：排除项中的历史内容如何处理。
- [试点用户、业务场景与许可证选择](https://docs.lunalight.top/article/m365-pilot-selection)：试点人与业务场景的决定方法在该页说明。

## 参考来源

- [Restrict discovery of SharePoint sites and content - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)：RCD 的作用、适用场景、生效延迟与使用前提
- [Restrict SharePoint site access with Microsoft 365 groups and Microsoft Entra security groups - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/restricted-access-control)：RAC 的控制组、搜索与 Copilot 的遵守方式，以及共享渠道与私有渠道站点的单独配置
- [SharePoint Advanced Management overview - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/advanced-management)：SAM 的治理能力，站点所有权策略与不活跃站点策略
- [Data access governance reports for SharePoint sites - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/data-access-governance-reports)：快照报告的用途、站点权限报告的筛选依据，以及 SAM 的要求
- [Data protection and auditing for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/architecture-data-protection-auditing)：Copilot 对过度共享内容的处理，敏感度标签、加密与 DLP 的影响
