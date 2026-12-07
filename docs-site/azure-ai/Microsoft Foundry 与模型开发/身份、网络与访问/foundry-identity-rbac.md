---
title: 身份与 RBAC
slug: foundry-identity-rbac
category: Microsoft Foundry 与模型开发 > 身份、网络与访问
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id
  - https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/role-based-access-control
  - https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/ai-machine-learning
read_scope: 正文已读
---

# 身份与 RBAC

Foundry 的访问控制由身份认证、角色分配（RBAC）和权限范围共同决定。下文列出内置角色的职责、托管身份授权方式，以及模型推理的授权边界。

## 核心概念

同一个 Foundry 环境有两类操作。控制平面负责创建资源、项目、模型部署和连接。数据平面负责项目内的开发、评测、追踪，以及调用 agent。两者的权限分开授予。最小权限原则要求每个人只拿到完成工作所需的角色。

| 概念 | 含义 | 在 Foundry 中的体现 |
| --- | --- | --- |
| 身份认证 | 调用方如何证明自己的身份 | 推荐 Microsoft Entra ID。API 密钥拥有完全访问权，不受角色限制 |
| 权限 | 可对资源执行的操作 | 控制平面操作（Actions，管理资源）与数据平面操作（DataActions，开发与调用） |
| 范围 | 角色分配生效的资源层级 | 订阅、资源组、Foundry 资源、Foundry 项目，以及单个 agent（当前只用于 agent 端点访问） |
| 角色 | 一组命名的权限 | Foundry 内置角色，以及 Azure 通用角色 Owner、Contributor、Reader |

![Foundry Owner 角色的权限示意：上方为控制平面 Actions（模型部署、连接、发布 agent），下方为数据平面 DataActions（agent、评测、OpenAI 数据 API），范围覆盖订阅、资源组、Foundry 资源与项目（来源：Role-based access control for Microsoft Foundry）](https://learn.microsoft.com/en-us/azure/foundry/media/rbac-foundry/foundry-owner.png)

## 角色矩阵

| 角色 | 创建项目 | 项目内开发（数据操作） | 管理模型 | 发布 agent | 分配角色 | 调用 agent 端点 |
| --- | --- | --- | --- | --- | --- | --- |
| Foundry Agent Consumer | 否 | 否 | 否 | 否 | 否 | 是 |
| Foundry User | 否 | 是 | 否 | 否 | 否 | 是 |
| Foundry Project Manager | 否 | 是 | 否 | 是 | 仅可分配 Foundry User | 是 |
| Foundry Account Owner | 是 | 否 | 是 | 否 | 可分配 Foundry User、ACR 与监控相关角色 | 否 |
| Foundry Owner | 是 | 是 | 是 | 是 | 可分配 Foundry User、ACR 与监控相关角色 | 是 |

- Azure 通用角色中，Owner 可以分配任意角色，但不做项目内的数据操作。Contributor 可以创建项目、管理模型，但不能分配角色。Reader 只读。
- 微调模型同时需要数据平面和控制平面权限。同时具备两者的内置角色只有 Foundry Owner。也可以组合 Foundry User（数据平面）与 Foundry Account Owner（控制平面）。
- 访问 Foundry 项目时，不用名称以 Cognitive Services 开头的内置角色。查看配额的 Cognitive Services Usages Reader 是例外。
- 不用 Azure AI Developer 访问 Foundry 项目。该角色面向 Azure Machine Learning 工作区和 Foundry hub，不适用于项目与托管 agent。Foundry 项目使用 Foundry User 或 Foundry Owner。

### 角色名与角色 ID

Foundry 角色近期改名（例如 Azure AI User 改为 Foundry User），门户与文档中可能同时出现新旧名称。角色 ID 不变。脚本和 IaC 应使用角色 ID，而不是名称。

| 角色 | 角色 ID |
| --- | --- |
| Foundry User | 53ca6127-db72-4b80-b1b0-d745d6d5456d |
| Foundry Owner | c883944f-8b7b-4483-af10-35834be79c4a |
| Foundry Account Owner | e47c6f54-e4a2-4754-9501-8e0985b135e1 |
| Foundry Project Manager | eadc314b-1a2d-4efa-be10-5d325db5065e |
| Foundry Agent Consumer | eed3b665-ab3a-47b6-8f48-c9382fb1dad6 |

Azure 内置角色的完整定义和 ID，见 [AI + Machine Learning 内置角色](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/ai-machine-learning)。

## 团队分工示例

| 角色持有者 | 建议分配 | 目的 |
| --- | --- | --- |
| IT 管理员 | 订阅范围的 Owner | 保证 Foundry 资源符合企业标准，并为管理者分配资源级角色 |
| 管理者 | Foundry 资源范围的 Foundry Account Owner | 创建项目，管理资源和模型部署。不直接在项目中开发 |
| 团队负责人 | Foundry 资源范围的 Foundry Project Manager | 管理团队项目，分配 Foundry User |
| 开发者 | 项目范围的 Foundry User，加资源范围的 Reader | 在已部署的模型和已配置的连接上构建 agent |
| 只调用 agent 的用户或服务主体 | 项目或单个 agent 范围的 Foundry Agent Consumer | 最小权限，只能调用端点 |

Microsoft Learn 的 Foundry RBAC 权限矩阵将 Foundry Project Manager 的“创建项目”列为否；同页的企业角色映射示例却称团队负责人可用该角色创建项目，两处表述冲突。本页按权限矩阵填写角色表。部署前应在目标资源的 IAM 中确认实际权限，不要仅凭角色名称推断。

通过 Azure 门户或 Foundry 门户创建资源时，如果创建者有分配角色的权限，系统会自动分配 Foundry User。SDK 和 CLI 创建资源时不会自动分配。

## 托管身份

- 项目的托管身份需要在 Foundry 资源上分配 Foundry User。
- 调用方使用系统分配或用户分配的托管身份时，在 Foundry 资源上分配角色，即可免密钥调用。
- 访问 Foundry 之外的资源时，在被访问的资源上授予托管身份角色。例如访问新建的 Blob 存储账户时，为 Foundry 账户资源的托管身份分配 Storage Blob Data Reader。访问 Foundry IQ（Azure AI Search）时，按官方页面把 Foundry 加入该服务的角色分配。
- 分配角色需要 Owner 或 User Access Administrator 等有角色分配权限的角色。

## Azure OpenAI 推理的授权

Azure OpenAI 资源的推理授权与 Foundry 角色并存。两类页面对推理角色的命名不完全一致：

- Foundry Models 的 Entra ID 配置页适用于 Foundry 资源：开发者调用推理接口需要 Cognitive Services User，并且须在 Foundry 资源范围分配。
- Azure OpenAI 经典门户的 RBAC 页只适用于 Azure OpenAI classic 资源，列出四个角色：
  - Cognitive Services OpenAI User：可用 Entra ID 调用推理，不能创建部署。
  - Cognitive Services OpenAI Contributor：另可创建部署和微调。
  - Cognitive Services Contributor：可管理资源、查看密钥，但不能用 Entra ID 调用推理。
  - Cognitive Services Usages Reader：查看配额，须在订阅范围分配。
- Entra ID 令牌认证要求资源配置自定义子域。

项目和 agent 用 Foundry 角色。直接调用模型推理，按上面的页面核对角色。落地前，在资源的“访问控制 (IAM)”中核对目标角色的 Actions 与 DataActions。

Entra ID 认证的调用示例见 [用 Responses API 完成第一次模型调用](https://docs.lunalight.top/article/aoai-first-call)。

## 边界表

| 边界 | 管理对象 | 授权方式 | 说明 |
| --- | --- | --- | --- |
| 控制平面 | 创建资源与项目、部署模型、连接、网络设置 | Azure RBAC Actions；Foundry Account Owner、Foundry Owner 等 | 见“角色矩阵” |
| 数据平面 | 项目内开发、评测、追踪、微调、调用 agent | Azure RBAC DataActions；Foundry User、Foundry Project Manager 等 | 见“角色矩阵” |
| 模型推理（Entra ID） | 调用已部署模型的推理接口 | 以“Azure OpenAI 推理的授权”所列页面为准 | 与 Foundry 角色并存 |
| 项目托管身份到外部资源 | 项目访问 Storage、AI Search 等 | 在被访问资源上授予托管身份角色 | 见“托管身份” |
| 配额与用量 | 查看订阅配额 | Cognitive Services Usages Reader，须在订阅范围分配 | 资源组、资源或项目范围的分配不生效 |
| API 密钥 | 调用全部数据接口 | 不受角色限制 | 官方建议生产环境使用 Entra ID |
| Azure Policy 护栏 | 模型部署是否符合安全规则 | 与角色不同，按配置结果做合规检查 | 见 [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy) |
| 日志与追踪 | 查询 Application Insights 与 Log Analytics 数据 | Foundry User 为最低角色，另需在 Application Insights 上分配 Azure Monitor Reader | 见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) |

## 限制

- 角色名和权限会随改名与发布而变化。角色权限以官方权限矩阵为准，落地前核对官方角色页面。
- Agent 范围的角色分配目前只影响 agent 端点访问，不隔离项目文件。项目内的文件 ID 对能调用 agent 的人可见。调用方之间需要隔离时，应使用独立项目作为信任边界。还要检查从资源、资源组或订阅继承的角色，这些角色作用于其下的所有项目。
- Azure 门户目前只支持在 Foundry 账户范围分配 Foundry Agent Consumer。项目或 agent 范围的分配需要使用 Azure CLI。
- 通过 SDK 或 CLI 创建资源时，不会自动分配 Foundry User。
- Entra ID 令牌认证要求资源配置自定义子域。API 密钥不受角色约束，一旦泄露即具备完全访问权，应定期轮换。
- 角色分配的门户步骤会随界面改版而变化。以官方页面的当前步骤为准。

## 参考来源

- [Foundry 的 RBAC 概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry)：角色矩阵、分工示例、角色 ID、改名说明和 Agent 范围分配。
- [Foundry 中的身份验证与授权](https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry)：控制平面与数据平面、Entra ID 与 API 密钥、托管身份、自定义子域。
- [Foundry Models 的 Entra ID 无密钥认证](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id)：推理所需角色，以及关闭密钥认证的方法。
- [Azure OpenAI 基于 RBAC 的访问（经典门户）](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/role-based-access-control)：Cognitive Services OpenAI User 等角色的权限对比。
- [AI + Machine Learning 内置角色](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/ai-machine-learning)：Azure 内置角色的定义和 ID。
