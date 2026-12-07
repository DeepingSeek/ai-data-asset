---
title: 管理中心职责边界：M365、Power Platform、Entra、Purview、Defender
slug: m365-control-plane-boundary
category: Microsoft 365 Copilot 与企业智能体 > 安全、合规与治理
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: reference-card
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention
  - https://learn.microsoft.com/en-us/power-platform/admin/environments-overview
  - https://learn.microsoft.com/en-us/power-platform/admin/use-service-admin-role-manage-tenant
  - https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview
---

# 管理中心职责边界：M365、Power Platform、Entra、Purview、Defender

Power Platform 管理中心负责环境和数据策略，Microsoft 365 管理中心负责用户与许可证。数据策略（DLP，Data Loss Prevention）用于限制应用、流和智能体可用的连接器。身份、内容治理与威胁检测的分工见限制一节。适合：负责划分管理员职责、规划 Dev（开发）、Test（测试）、Prod（生产）环境与 DLP 分组的 IT 管理员与安全负责人。

## 解决的典型问题

- 谁能配置数据策略、创建环境：见「门户职责」和「Copilot Studio 管理员角色与最小权限矩阵」。
- Dev、Test、Prod 怎样分环境，DLP 怎样分组：见「Dev、Test、Prod 环境与 DLP 分组」。
- 安全原则要落到哪个控制点：见「零信任的控制点映射」。

## 门户职责

Copilot Studio 的数据策略在 Power Platform 管理中心配置。下表列出两个门户的分工。Entra、Purview 与 Defender 的分工见限制一节。

| 门户 | 管什么 | 谁负责 | 典型操作 |
| --- | --- | --- | --- |
| Power Platform 管理中心 | 环境、数据策略、Copilot Studio 连接器分组 | Power Platform 管理员、环境管理员 | 配置数据策略，按范围添加或排除环境 |
| Microsoft 365 管理中心 | 用户与许可证 | 全局管理员 | 创建用户，添加许可证 |

## Copilot Studio 管理员角色与最小权限矩阵

Copilot Studio 的数据策略需要具备租户层面管理权限的角色（如 Power Platform 管理员）或环境管理员（Environment Admin，负责单个环境的管理员）来配置。下表列出各角色可以执行的操作、不能执行的操作与分配要点。

| 角色 | 可以做 | 不能做 | 分配要点 |
| --- | --- | --- | --- |
| 全局管理员 | 创建用户、添加许可证，查看和管理租户策略 | 未列明 | 须直接分配，不支持安全组继承；日常运维中不建议长期使用 |
| Power Platform 管理员 | 管理 Power Platform 环境和设置，查看和管理租户策略 | 管理用户账户、订阅，或 Exchange、SharePoint 应用设置 | 须直接分配，不受环境安全组限制 |
| Dynamics 365 管理员 | 管理 Power Platform 环境和设置，查看和管理租户策略 | 管理用户账户、订阅，或 Exchange、SharePoint 应用设置 | 须直接分配；环境分配了安全组时需加入该组 |
| 环境管理员（Environment Admin） | 设置数据策略，添加或移除管理员和制作者 | 未列明 | 按环境分配 |
| 环境制作者（Environment Maker） | 在环境内创建应用、连接、自定义连接器和流 | 未列明 | 按环境分配 |

用即时访问（JIT，需要时才临时授予权限）和角色范围最小授权（JEA，只授予任务所需的权限）落实最小权限。

## Dev、Test、Prod 环境与 DLP 分组

环境是存放业务数据、应用、聊天机器人和流的容器，可按角色、安全要求或受众隔离应用。官方文档举的一个例子是把测试版与生产版放到不同环境。数据策略限制应用、流和智能体可使用的连接器，降低组织数据意外暴露的风险。

### 环境类型

| 环境类型 | 官方说明 | 建议用法 |
| --- | --- | --- |
| Production | 正式工作 | 只放已通过测试的智能体 |
| Sandbox | 非生产，用于开发和测试，支持复制与重置 | 作为 Dev 与 Test 环境 |
| Trial | 有期限，到期后过期 | 只用于试验 |
| Developer | 仅限所有者使用 | 个人实验，不作为团队环境 |
| Default | 不提供备份保证，不应用于生产负载 | 不放正式智能体 |

每个租户自动创建一个默认环境（Default），有许可证的用户默认获得制作者角色，Power Platform 管理员不再自动获得默认环境的系统管理员角色。环境内的应用只能连接同一环境中部署的数据源，包括连接、网关、流和数据库。因此 Dev 与 Prod 的数据源需要分别配置。

![同一租户下的三个环境各自独立，应用、流与 Dataverse 数据库分别放在各自环境中（来源：Power Platform environments overview - Power Platform | Microsoft Learn）](https://learn.microsoft.com/en-us/power-platform/admin/media/environments-overview/environments.png)

### 数据策略的范围与连接器分组

| 范围选项 | 作用 |
| --- | --- |
| 添加全部环境 | 新建环境自动纳入 |
| 添加指定环境 | 只作用于列出的环境 |
| 排除指定环境 | 作用于其余环境，排除的环境不受影响 |

租户级策略作用于所有环境中的所有智能体。

Copilot Studio 连接器分为 Business、Non-business、Blocked 三组，同一策略内的连接器必须在同一组，数据不能在不同组的连接器之间共享。策略阻止的连接器在制作阶段无法保存；运行阶段，策略会禁用对应连接并报错。

| 典型管控项 | 说明 |
| --- | --- |
| 阻止无 Entra ID 认证的聊天连接器 | 强制用户认证 |
| 阻止 HTTP 连接器 | 典型管控项之一，建议在 Prod 中启用 |
| 阻止 Microsoft Copilot Studio 连接器 | 该连接器用于事件触发器和自动评估 |
| 按渠道阻止发布 | 若阻止了所有渠道，智能体将无法发布 |

自 2025 年初起，所有租户都强制执行数据策略，智能体不再支持豁免。Copilot Studio 的部分虚拟连接器治理正在转入独立的治理规则，与数据策略和高级连接器策略（ACP）分开管理。

### Dev、Test、Prod 的分组

下表按环境划分三份策略，各份策略的范围互不重叠。

| 环境 | 策略范围 | 连接器与管控重点 |
| --- | --- | --- |
| Dev | 添加指定的 Dev 环境 | 分组较宽，允许试验用的 Non-business 连接器 |
| Test | 添加指定的 Test 环境 | 与 Prod 分组一致，提前发现阻断 |
| Prod | 排除 Dev 与 Test 环境 | 阻止 HTTP 连接器，要求 Entra ID 认证，按渠道控制发布 |

## 零信任的控制点映射

微软零信任指导的三条原则是：假设已被攻破、显式验证、最小权限访问。零信任覆盖身份、设备、应用、数据和网络等领域，网络位置本身不足以作为信任依据。

| 原则 | 控制点 | 所在门户 | 对应章节 |
| --- | --- | --- | --- |
| 假设已被攻破 | 按环境隔离 Dev、Test、Prod，应用只连接本环境的数据源 | Power Platform 管理中心 | 环境类型 |
| 假设已被攻破 | 把高风险连接器放入 Blocked 组，并阻止 HTTP 连接器 | Power Platform 管理中心 | 数据策略的范围与连接器分组 |
| 显式验证 | 阻止无 Entra ID 认证的聊天连接器，强制用户认证 | Power Platform 管理中心 | 数据策略的范围与连接器分组 |
| 最小权限 | 只授予任务所需的管理角色，用 JIT 或 JEA 限制长期高权限 | Power Platform 与 Microsoft 365 管理中心 | Copilot Studio 管理员角色与最小权限矩阵 |
| 最小权限 | 运行阶段，策略禁用 Blocked 组的连接器 | Power Platform 管理中心 | 数据策略的范围与连接器分组 |

## 限制

- 具体能力与状态以官方页面为准，包括 Microsoft 365 管理中心、Entra、Purview、Defender 的职责与操作，Copilot 相关功能状态，以及环境类型的弃用安排。管理员角色的权限范围可参考[服务管理员角色](https://learn.microsoft.com/en-us/power-platform/admin/use-service-admin-role-manage-tenant)。
- 数据策略变更的生效时间以[数据策略](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)页面的说明为准。
- 官方页面未规定角色矩阵、环境分组与控制点映射，实施时需按组织的数据分级调整。

## 相关页面

- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：Agent 身份与访问控制的细节。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：内容保护与治理的操作细节。
- [Agent 注册、清单、责任人与生命周期治理](https://docs.lunalight.top/article/m365-agent-lifecycle)：注册、责任人与生命周期的细节。
- [Agent 测试、评测、发布与版本管理](https://docs.lunalight.top/article/m365-agent-test-release)：发布流程以该页为准。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：数据访问范围与权限划分的细节。
- [敏感度标签、DLP 与保留策略：上线前基线](https://docs.lunalight.top/article/m365-labels-dlp-baseline)：上线前的标签与 DLP 基线。

## 参考来源

- [Data policies - Power Platform | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)：数据策略的配置范围、生效时间与连接器阻断
- [Configure data policies for agents - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)：Copilot Studio 连接器分组、典型管控项与豁免规则
- [Power Platform environments overview - Power Platform | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview)：环境类型、环境角色与数据源连接范围
- [Use service admin roles to manage your tenant - Power Platform | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/admin/use-service-admin-role-manage-tenant)：服务管理员角色的权限范围与分配方式
- [Zero Trust as a security foundation | Microsoft Learn](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview)：零信任三条原则与最小权限的实现方式
