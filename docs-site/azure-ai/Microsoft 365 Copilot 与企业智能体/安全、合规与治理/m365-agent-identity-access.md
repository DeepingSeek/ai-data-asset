---
title: Agent 身份、最小权限与 Conditional Access
slug: m365-agent-identity-access
category: Microsoft 365 Copilot 与企业智能体 > 安全、合规与治理
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: architecture-playbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/autopilot-overview
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/entra/agent-id/what-are-agent-identities
  - https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id
  - https://learn.microsoft.com/en-us/entra/agent-id/authorization-agent-id
  - https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-id
  - https://learn.microsoft.com/en-us/entra/agent-id/best-practices-agent-id
  - https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents
---

# Agent 身份、最小权限与 Conditional Access

代理应使用专用的代理身份运行。管理员可以单独授权、约束和审计它，退役时也不会留下孤立的凭据或权限分配。代理身份是 Microsoft Entra ID（微软的身份服务）中为 AI 代理设计的专用身份对象，与用户身份、应用身份分开定义。适合：正在规划 Copilot 相关代理的身份、权限和访问策略，需要安全、身份与 Microsoft 365 管理员共同评审的团队。

## 解决的典型问题

- 代理应以哪种身份运行，用户身份、应用身份和代理身份有什么区别？参见[边界](#边界)。
- 代理的权限如何授予，哪些高权限平台本身不允许授予？参见[关键决策](#关键决策)。
- 越权、长期凭据和过宽授权各自在哪里出问题？参见[失败模式](#失败模式)。

## 边界

Entra ID 中有三类身份需要区分，它们的认证方式与生命周期各不相同。

| 身份 | 含义 | 主要特点 |
|---|---|---|
| 用户身份 | 真人登录使用的账户 | 依赖密码、MFA（多因素认证）等人类认证，代理身份不使用这些机制 |
| 应用身份（服务主体） | 应用或工作负载在目录中的身份 | 以长期稳定为假设 |
| 代理身份 | 这里讨论的对象 | 面向动态创建、短期存在的场景，可由代理蓝图（批量创建身份的模板）批量生成，退役时不留孤立凭据或权限分配 |

需要以用户形态出现的代理，可以配对一个一一对应的代理用户账户（agent user account）。

代理访问资源大致分为两类：自主访问直接使用授予代理身份本身的权限，委派访问代表用户，可用权限由用户控制。条件访问文档把访问模式细分为三种：代表用户的访问（OBO，on-behalf-of 流程）、仅以代理身份运行的应用访问，以及以代理用户账户运行的访问。两类访问在条件访问和风险检测中的归因不同。

在 Copilot Studio 中创建的代理会自动获得代理身份，系统把创建者记为 sponsor（负责人，即发起并对代理负责的人）。由非 Microsoft 平台构建的代理，可以通过 Entra ID Auth SDK（以 sidecar 方式部署的认证组件）或工作负载身份联合（外部工作负载凭借已有的可信身份接入 Entra）接入，同样获得受治理的身份。

## 组件与访问路径

几个组件共同承担代理身份的治理。蓝图负责批量创建身份，授权层决定代理能访问什么，条件访问在访问令牌（客户端访问资源时出示的凭证）签发时介入，风险检测负责发现异常。各组件所在的管理门户与职责分工见 [管理中心职责边界](https://docs.lunalight.top/article/m365-control-plane-boundary)。

| 控制点 | 作用 | 设计时关注 |
|---|---|---|
| 代理蓝图 | 批量创建代理身份的模板 | 单实例蓝图直接向代理身份授权，多实例蓝图可配置可继承权限 |
| 授权层 | 区分 Azure 角色（管 Azure 资源）、Entra 目录角色（管目录管理）和 API 权限（管 API 调用） | 建议在最窄范围授予 |
| 条件访问 | 签发或刷新访问令牌时评估策略 | 代理的访问模式决定策略目标 |
| 风险检测 | 识别异常活动，结果进入风险代理报告 | 管理员可据此处置风险代理 |

代理享有与用户、工作负载相同的自适应访问策略、实时风险检测、生命周期管理和网络层控制，所有认证与活动均记录日志。

## Autopilot 与代理用户账户

Autopilot 是带代理用户账户的代理。它除了代理身份外，还在 Microsoft 365 中拥有一个用户形态的账户，包括邮箱、日历、OneDrive、Teams 身份和组织架构中的位置，并以自己的身份执行 Microsoft 365 操作。

普通代理的 Microsoft 365 操作只能代表已登录用户执行。两类场景下这种方式行不通：事件触发的代理没有可代表的用户；群聊中的代理无法确定该代表谁，操作会记在未发起请求的人名下。代理用户账户解决的就是这两个问题。

| 代理类型 | 代理身份 | 代理用户账户 | 能否以自身身份执行 Microsoft 365 操作 |
| --- | --- | --- | --- |
| 辅助型 | 有，代表登录用户 | 无 | 否，只能在该用户权限内 |
| 后台服务型 | 有 | 无 | 否 |
| Autopilot | 有 | 有 | 是 |

判断一个代理是否为 Autopilot，看它是否有代理用户账户。记忆、主动性等能力会随版本变化，不作为判断依据。

Autopilot 不直接创建。团队从 Foundry 托管代理（hosted agent）发布的蓝图实例化出各自的 Autopilot，每个实例有独立的代理身份和代理用户账户。蓝图定义代理能做什么，不预先授予某个团队的业务资源访问权限。各实例的访问范围由其负责人分别指派。

蓝图上配置的策略由各实例继承，蓝图停用后实例随之停止。代理身份与代理用户账户是两个不同的策略对象，面向代理身份的策略不覆盖代理用户账户，反之亦然，见[条件访问的适用范围](#条件访问的适用范围)。

每个 Autopilot 都有负责它的 manager，并受组织现有的安全、隐私和治理控制约束。上文关于 sponsor 与 owner 的核对要求针对代理身份和蓝图。代理用户账户上的 manager 字段及其核对方式，以官方页面为准。

本页不展开创建与实例化的操作步骤，相关细节以官方页面为准：[What is an autopilot in Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/autopilot-overview)，代理用户账户的说明见 [Agent users](https://learn.microsoft.com/en-us/entra/agent-id/agent-users)。

## 关键决策

### 委派权限与应用权限

代理申请权限有两种方式。委派权限代表已登录用户，需要用户或管理员同意，且不能超过该用户自身的访问范围。应用权限只以代理身份运行，必须由管理员明确同意。

| 维度 | 委派权限 | 应用权限 |
|---|---|---|
| 运行身份 | 代表已登录用户 | 代理身份本身 |
| 同意要求 | 用户或管理员同意 | 管理员明确同意 |
| 使用原则 | 能用委派权限完成的任务优先使用 | 委派权限无法完成时才使用 |

最小权限是授权的基本原则，不应因为方便而授予宽泛权限。团队还应定期审计蓝图上已同意的 API 权限，防止权限随时间蔓延。

### 管理员同意的硬性边界

管理员同意并不能突破平台限制。一批全租户级的 Microsoft Graph（微软统一的 API 入口）读写权限，以及以用户身份访问全部目录信息的权限，不能授予代理，即使管理员也无法同意。

部分高权限目录角色，如全局管理员、特权角色管理员和用户管理员，不能分配给代理身份。代理身份也不能成为角色可分配组的成员。

### 凭据：存放、轮换与边界

- 生产环境优先使用托管身份（Azure 自动管理凭据的服务身份）或证书。托管身份不保存任何密钥。客户端密钥（应用用来证明自身身份的字符串）只用于开发和测试，上线前应轮换移除。
- 使用联合身份凭据（federated identity credential，让受信任的外部身份签发的令牌换取访问凭据）时，应限制其所绑定的托管身份的范围。
- 证书私钥应存放在 Azure Key Vault（微软的密钥与证书托管服务）或 HSM（硬件安全模块）中。不同环境和蓝图之间应隔离凭据，避免一处泄露影响全部环境。证书至少每年轮换。
- 代码仓库只保存非机密配置，例如蓝图定义、权限配置和部署脚本。令牌、密钥、私钥和证书口令必须排除在外。

凭据也不应写进提示词。

### 条件访问的适用范围

条件访问（Conditional Access，简称 CA）在 Entra 签发或刷新访问令牌时评估策略。OBO 访问按用户一侧的策略评估。代理的访问模式决定令牌的主体，因而决定策略的目标。

| 情形 | 策略如何适用 |
|---|---|
| 只选择代理身份作为策略对象 | 不覆盖代理代表用户发出的请求 |
| 面向代理身份的策略 | 不适用于代理用户账户，反之亦然 |
| 面向“用户”分配范围的策略 | 不覆盖代理用户账户，需在分配中选择 Agents 范围 |
| 代理使用 API 密钥访问 | 策略不适用，请求绕过 Entra 令牌签发流程 |
| 启用了 security defaults（租户的基础安全配置） | 策略不适用 |
| 蓝图为创建代理身份获取 Graph 令牌的步骤 | 策略不适用 |

代理通常无法完成 MFA 等交互式验证，因此应为代理单独配置条件访问策略，并检查面向“所有用户”的宽泛策略是否误伤代理流量。策略可以按代理蓝图或自定义安全属性（组织自定义的标签字段）一次性覆盖一类代理，之后新建的同类代理自动受约束。

![用户、交互式代理、自主代理和代理用户账户的令牌经条件访问评估后发往目标资源的示意（来源：Conditional Access for Agents in Microsoft Entra）](https://learn.microsoft.com/en-us/entra/identity/conditional-access/media/agent-id/data-access-patterns-diagram.png)

## 失败模式

| 失败模式 | 典型表现 | 对应控制 |
|---|---|---|
| 越权 | 失败的越权访问尝试，可能是令牌被重放到未授权资源 | 风险检测告警，管理员处置风险代理 |
| 长期凭据 | 客户端密钥留在生产环境，证书长期不轮换 | 托管身份或证书，上线前移除密钥 |
| 过宽授权 | 代理持有不必要的应用权限或高权限角色 | 最小权限，定期审计已同意的 API 权限 |

Microsoft Entra ID Protection（身份风险检测服务）对代理的检测主要包括：失败的越权访问尝试、访问通常不使用的资源、登录次数异常激增，以及蓝图新添加凭据后被实际使用。

管理员可以在风险代理报告中确认被攻陷、确认安全、忽略风险或禁用代理。确认被攻陷会把风险等级设为高，可触发基于风险的条件访问阻断。

每个蓝图和代理身份在创建时须指定 sponsor，并应指定 owner（技术管理员）。这些指派要定期核对。对缺少 sponsor 或长期无活动的代理，也要定期审查，必要时退役。

## 限制

- 检测范围：多数代理风险检测只适用于自主代理的活动，OBO 流程中的风险活动归因于用户。代理风险检测当前为离线检测，新建或长期不活动的代理在学习模式下，行为类告警会被抑制。
- 具体能力与状态以官方页面为准，包括风险检测范围与条件访问的适用范围：[ID Protection for Agents](https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents)、[Conditional Access for Agents in Microsoft Entra](https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-id)。
- 面向代理的条件访问等安全功能需要额外许可，具体许可组合、生效时间以及代理不能获得的权限清单，以官方页面为准：[What is Microsoft Entra Agent ID?](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id)、[Authorization in Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/authorization-agent-id)。
- 依据为 Entra 侧文档与 Foundry 的 Autopilot 概述。不涉及 Copilot 声明式代理与插件的管理员同意流程，也不涉及中国区的代理身份与策略能力。
- Microsoft 365 Copilot 中的 Autopilot 与 Foundry 页面使用同一名称。两者的对应关系、可用范围、计费与状态以官方页面为准：[Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)、[What is an autopilot in Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/autopilot-overview)。

## 相关页面

- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：代理访问数据时的权限框架，与身份层互补。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：身份之外的数据保护与治理控制。
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：中国区的功能与数据驻留差异。
- [管理中心职责边界：M365、Power Platform、Entra、Purview、Defender](https://docs.lunalight.top/article/m365-control-plane-boundary)：各管理门户的职责分工，组件的管理位置以该页为准。
- [使用 SharePoint 内容构建权限感知知识 Agent](https://docs.lunalight.top/article/m365-sharepoint-knowledge-agent)：权限感知知识代理的构建步骤，可与委派权限的设计对照阅读。
- [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)：先确定构建方式，再设计身份与权限。

## 参考来源

- [What are agent identities? - Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/what-are-agent-identities)：讲代理身份的定义、它与用户身份和应用身份的区别，以及两类访问方式
- [What is Microsoft Entra Agent ID?](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id)：讲代理身份框架、代理蓝图、治理能力，以及非 Microsoft 代理的接入方式
- [Authorization in Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/authorization-agent-id)：讲授权层次、委派权限与应用权限、平台的硬性限制，以及高权限角色的限制
- [Conditional Access for Agents in Microsoft Entra](https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-id)：讲条件访问的评估时机、三种访问模式和不适用的情形
- [Best practices for Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/best-practices-agent-id)：讲凭据存放与轮换、最小权限，以及 sponsor 与 owner 的核对
- [ID Protection for Agents - Microsoft Entra ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/concept-risky-agents)：讲代理的风险检测项、管理员处置方式，以及离线检测的说明
- [What is an autopilot in Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/autopilot-overview)：讲 Autopilot 的代理用户账户、与其他代理的身份差异，以及蓝图与实例的关系
- [What is Microsoft Copilot?](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：列出 Microsoft 365 Copilot 中同名的 Autopilot 能力，用于区分两处的概念
