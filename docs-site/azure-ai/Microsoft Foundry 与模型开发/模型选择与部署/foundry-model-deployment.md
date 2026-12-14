---
title: 模型部署
slug: foundry-model-deployment
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-11
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/deploy-foundry-models
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/create-model-deployments
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/deploy-models-managed
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry
  - https://learn.microsoft.com/en-us/azure/azure-sovereign-clouds/private/foundry-local/how-to-deploy-model-foundry-portal
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/quickstart-github-models
  - https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/troubleshoot-deploy-and-monitor
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/troubleshoot-errors
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
read_scope: 正文已读
---

模型部署把目录中的模型变成一个可调用的部署名。请求中 `model` 字段填的是部署名，不是模型名。门户、代码、托管计算、连接的 Azure Local 与迁移是几条入口，差别在前置条件，调用方式相同。

## 解决的典型问题

- 第一次部署，门户和代码该选哪条路：见“部署方式怎么选”。
- 部署失败，或长时间停在创建中：见“排错”。
- 应用还在调用 GitHub Models 的端点：见“实操”中的迁移入口。

## 部署的关键概念

| 概念 | 要点 |
| --- | --- |
| 部署名 | 调用时放在请求的 `model` 字段。可以与模型名不同；同一模型可以用不同部署名部署多次，便于对比不同配置，例如不同的内容过滤器。 |
| 部署类型 | 决定推理数据的处理范围、计费方式与配额池。类型清单与选择见 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。 |
| 配额 | 部署时按 TPM 分配，占用该模型在对应配额池中的额度。超出时申请增加，或调整其他部署的分配。规则见 [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits)。 |
| 权限 | 创建与管理部署需要资源上的 Cognitive Services Contributor 或等效权限。 |
| 市场订阅 | 合作伙伴与社区模型需要先在 Azure Marketplace 订阅；Foundry Models sold by Azure 不需要。 |
| 端点与密钥 | 从部署的详情页获取。使用 Entra ID 认证时，还需要为调用方分配相应角色。 |

## 部署方式怎么选

只想先试用时，可以不创建部署，改用即时访问，按模型名直接调用。调用方式见 [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)。需要应用长期调用时，再按下表选择部署方式。

| 方式 | 适合 | 前置条件要点 |
| --- | --- | --- |
| 门户部署 | 第一次部署，想先在 Playground 里试用 | 具备部署权限；合作伙伴模型先完成市场订阅 |
| 代码部署（CLI 或 Bicep） | 需要复现、批量部署，或纳入基础设施即代码 | 先查询模型的名称、格式、版本与 SKU，再按结果创建 |
| 托管计算 | 开源、合作伙伴、行业或自定义权重模型，需要专用加速器 | 需要托管计算配额，与虚拟机配额分开；管理需 Cognitive Services Contributor 或 Foundry Owner；调用需 Foundry User；按小时计费。详见下方 |
| 连接的 Azure Local | 推理必须留在自有集群 | 集群需安装 Foundry Local 扩展，并能被门户访问；只适用于已连接环境 |
| 从 GitHub Models 迁移 | 应用仍调用 GitHub Models 的推理端点 | GitHub Models 推理接口已退役，需改为 Foundry 端点与密钥，并先部署所用模型 |

### 托管计算的前置条件

- **资源与项目**：需要 Microsoft Foundry 资源（Cognitive Services 的 AIServices 类型）和 Foundry 项目。
- **配额**：需要所选加速器类型与部署范围（全球或数据区）的托管计算配额。这份配额通过 Foundry 配额流程申请，与 Azure 虚拟机配额分开，已有的虚拟机配额不能用于托管计算。
- **角色**：创建、更新、删除部署需要资源上的 Cognitive Services Contributor 或 Foundry Owner。以 Microsoft Entra ID 调用部署需要 Foundry User。
- **计费**：按加速器小时计费，计费公式见 [模型计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。删除部署后，加速器释放，计费停止。

**官方说法不一致，请以官方页面为准**：

- 项目类型：模型概览页写明，托管计算需要使用经典门户中的 hub-based 项目；部署概览页与新版部署指南写明，使用 Foundry 资源与 Foundry 项目，不需要 AI Hub。创建前在门户中核对当前的部署入口。
- 调用角色：部署指南正文写调用需要 Foundry User，示例代码旁写 Azure AI User。角色定义以 [Foundry 的 RBAC 说明](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry) 为准。


## 部署要点

门户部署：

- 在模型目录中选择模型，使用默认设置或自定义设置创建部署。
- 部署名在创建时可以修改，之后应用把它填入 `model` 字段。
- 部署状态变为成功后，可以直接进入 Playground 测试。

代码部署：

- 先查询目录中该模型可用的定义，包括名称、格式、版本与部署类型。
- 按查询结果创建部署，再确认部署状态为成功。
- 创建后用部署名发送一条请求，确认返回结果。

调用前检查：

- 部署状态为成功。
- 请求的 `model` 字段是部署名，不是模型名。
- 端点与密钥从部署详情页获取；使用 Entra ID 时检查调用方的角色与令牌的 scope。

## 排错

部署阶段：

| 现象 | 常见原因 | 先检查 |
| --- | --- | --- |
| 部署类型不可选 | 模型不支持该部署类型 | 换部署类型或区域 |
| 提示配额不足 | 所选 SKU 或区域的配额已用完 | 门户 Quota 页，见 [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits) |
| 授权失败 | 当前身份缺少资源上的部署角色 | 资源的角色分配 |
| 模型在该区域不可用 | 区域未提供该模型或版本 | 目录中模型的区域信息 |
| 部署状态为失败 | 区域或配额条件不满足；托管计算还可能是模型与部署模板不匹配 | 部署详情中的状态信息 |
| 长时间停在创建中 | 较大的模型启动较慢 | 部署详情页的操作状态；长时间没有信息时按官方排错页处理 |

调用阶段：

| 状态码 | 常见原因 | 先检查 |
| --- | --- | --- |
| 400 | 请求格式错误，超出上下文长度，或被内容过滤拦截 | 错误信息中的校验内容 |
| 401 | 密钥无效，或 Entra ID 令牌的 scope 不正确 | 密钥、令牌与 scope |
| 403 | 网络访问限制，或资源被滥用策略暂停 | 资源的网络设置；暂停需提交支持请求 |
| 404 | 端点 URL 有误，或部署名不存在 | 端点与部署名 |
| 429 | 超出配额或被限流 | 按 `retry-after-ms` 退避重试，见 [处理错误与重试](https://docs.lunalight.top/article/aoai-error-handling-retry) |
| 500、503 | 服务端短暂故障 | 指数退避重试；持续出现时查看服务运行状况 |

## 限制

- 部署类型、托管计算可用的加速器、Azure Local 支持的模型，以及迁移的前提，都随时间变化，以官方页面为准。
- 托管计算与 Azure Local 的前置条件较多，执行前先读对应的官方页面。

## 实操

官方教程按主题分组，以下入口按同样的分类列出，只做跳转，操作步骤以官方页面为准。

**部署与配置**

- [Deploy Microsoft Foundry Models in the Foundry portal](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/deploy-foundry-models)：在门户中选择模型并创建部署，完成后在 Playground 中测试。
- [Deploy models using Azure CLI and Bicep](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/create-model-deployments)：用 CLI 或 Bicep 添加、查看与删除模型部署。
- [Deploy open-source models with managed compute in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/deploy-models-managed)：把开源模型部署到托管计算，包括扩缩容与删除。
- [Deploy a model to Foundry Local on Azure Local from the Microsoft Foundry portal](https://learn.microsoft.com/en-us/azure/azure-sovereign-clouds/private/foundry-local/how-to-deploy-model-foundry-portal)：在已连接的 Azure Local 集群上，从门户部署 Foundry Local 模型。

**迁移**

- [Migrate from GitHub Models to Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/quickstart-github-models)：把仍调用 GitHub Models 端点的应用切换到 Foundry 端点与密钥。

**排错**

- [How to troubleshoot your deployments and monitors in Microsoft Foundry portal (classic)](https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/troubleshoot-deploy-and-monitor)：经典门户中部署失败的常见错误与构建日志位置。
- [Troubleshoot common HTTP errors - Azure OpenAI in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/troubleshoot-errors)：400、401、403、404、429、500 的原因与处理方式。

## 相关页面

- [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)：各部署类型的数据处理范围与计费方式。
- [配额与区域可用性](https://docs.lunalight.top/article/aoai-quotas-rate-limits)：配额池、429 判断与申请增加。
- [处理错误与重试](https://docs.lunalight.top/article/aoai-error-handling-retry)：客户端的重试与退避写法。
- [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)：选型与版本退役。

## 参考来源

- [Understanding deployment types in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：部署类型的数据处理范围与计费方式，实操入口中未包含此页。
- [Deployment overview for Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview)：托管计算与无服务器部署的对比、托管计算的配额与计费。
- [Microsoft Foundry Models 概览](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview)：托管计算的项目类型说明（与部署概览存在不一致，见正文）。
