---
title: Azure OpenAI 资源的身份与网络
slug: aoai-identity-network
category: Microsoft Foundry 与模型开发 > 身份、网络与访问
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id
  - https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/role-based-access-control
  - https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-custom-subdomains
  - https://learn.microsoft.com/en-us/azure/ai-services/disable-local-auth
  - https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-virtual-networks
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai
read_scope: 正文已读
---

# Azure OpenAI 资源的身份与网络

未升级到 Foundry 的 Azure OpenAI 资源要用 Microsoft Entra ID 调用推理，需要先生成自定义子域名，再把推理角色分配给调用方。密钥认证可以在确认所有调用方都改用 Entra ID 后关闭。

网络上，把资源的默认操作设为 Deny 并添加允许的网络，可以限制公共访问。启用专用终结点后，客户端改用自定义子域名访问。这里只写 Azure OpenAI 资源特有的步骤与差异。项目、智能体的角色矩阵见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)，Foundry 资源的专用终结点见 [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)。

## 前提

| 项目 | 要求 |
| --- | --- |
| 资源类型 | 未升级的 Azure OpenAI 资源。升级后资源类型显示为 Foundry |
| 分配角色的权限 | Owner、User Access Administrator 等可以分配角色的角色 |
| 网络 | 使用专用终结点时，需要虚拟网络和子网 |

升级步骤见 [从 Azure OpenAI 资源升级到 Foundry](https://docs.lunalight.top/article/aoai-upgrade-to-foundry)。升级后的差异见下文。

## 步骤（身份）

1. 在资源概览页选择“Generate Custom Domain Name”，生成自定义子域名。创建后不能更改。
2. 子域名只能包含字母、数字和 `-`，且不能以 `-` 结尾。
3. 在“访问控制 (IAM)”中为调用方分配推理角色，范围设为资源。角色对照见下表。
4. 等待角色生效。角色分配最多约 5 分钟生效，安全组成员变更立即生效。
5. 把应用的端点改为自定义子域名地址，并使用 Entra ID 认证调用。

| 角色 | 能否用 Entra ID 调用推理 | 其他权限 |
| --- | --- | --- |
| Cognitive Services OpenAI User | 能 | 查看资源和部署，不能创建部署 |
| Cognitive Services OpenAI Contributor | 能 | 另可创建部署、上传微调数据集 |
| Cognitive Services Contributor | 不能 | 可创建资源，查看和重新生成密钥 |

Owner 和 Contributor 只能管理资源，不授予推理访问。

经典 Azure OpenAI RBAC 页仅适用于旧 Azure OpenAI 资源，列出的 Entra ID 推理角色是 Cognitive Services OpenAI User。Foundry Models 的 Entra ID 配置页适用于 Foundry 资源，要求在 Foundry 资源范围分配 Cognitive Services User。两者面向不同的资源类型，不应互相替代。若资源已经升级到 Foundry，按 Foundry 资源的角色要求授权。

### 关闭密钥认证

在所有调用方都改用 Entra ID 认证后，再关闭密钥认证。关闭方式有两种：

- 在订阅或资源组上分配 Azure Policy “Azure AI Services resources should have key access disabled (disable local authentication)”。
- 对单个资源执行 PowerShell：`Set-AzCognitiveServicesAccount -ResourceGroupName "<资源组>" -Name "<资源名>" -DisableLocalAuth $true`。

关闭后生效需要几分钟，个别情况下可能需要数小时。

## 步骤（网络）

1. 在门户中打开资源，依次选择“Resource Management”、“Networking”。
2. 在“Firewalls and virtual networks”下选择“Selected Networks and Private Endpoints”，把默认操作设为 Deny。只设置 Deny 而不添加允许规则时，所有访问都会被拒绝。
3. 添加允许访问的虚拟网络子网。子网需要启用 `Microsoft.CognitiveServices` 服务终结点。添加规则需要子网上的 Contributor 或 Cognitive Services Contributor 角色。
4. 按需添加公网 IP 段，使用 CIDR 格式。IP 规则只接受公网地址，不接受私有地址段。
5. 保存。确认默认操作为 Deny，否则网络规则不生效。
6. 需要只允许虚拟网络内访问时，创建专用终结点。客户端必须使用自定义子域名作为端点地址，不能直接调用 `*.privatelink.openai.azure.com`。
7. 需要让可信 Azure 服务访问时，在“Networking”的“Exceptions”中勾选“Allow Azure services on the trusted services list to access this cognitive services account”。可信服务包括 Foundry Tools、Azure Machine Learning 和 Foundry IQ（Azure AI Search）。这些服务需要使用托管身份，并已获得相应角色。

### DNS 要点

- 创建专用终结点时，默认会创建专用 DNS 区域。使用自定义 DNS 服务器时，需要把 `privatelink` 子域委派到虚拟网络的专用 DNS 区域，或在自有区域中添加 A 记录。
- Azure OpenAI 的专用 DNS 区域和公共 DNS 转发器与其他 Foundry Tools 不同。具体区域名称以 [Foundry Tools 虚拟网络页面](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-virtual-networks) 引用的官方 DNS 配置说明为准。

### 与升级后的 Foundry 资源的差异

| 项目 | 经典 Azure OpenAI 资源 | 升级后的 Foundry 资源 |
| --- | --- | --- |
| 端点与密钥 | 保持不变 | 保持不变 |
| 专用 DNS | 按 Azure OpenAI 配置 | 三个域名都要能解析 |
| 专用终结点 | 已有终结点 | 升级后需要重建 |
| 推理角色的效果 | 仅 Cognitive Services OpenAI User 时只能访问 OpenAI 功能 | Cognitive Services User 可访问全部 Foundry 功能 |

升级后需要确保以下三个域名都能解析：`{自定义域名}.openai.azure.com`、`{自定义域名}.services.ai.azure.com` 和 `{自定义域名}.cognitiveservices.azure.com`。升级后还要重建专用终结点，才能为 services.ai.azure.com 和 cognitiveservices 生成对应的 IP 配置。资源已有专用终结点时，门户无法直接升级，需要先删除终结点，或改用 Bicep 或 Terraform 升级。

## 验证

| 步骤 | 操作 | 预期 |
| --- | --- | --- |
| 1 | 用已分配推理角色的 Entra ID 身份，从允许的网络调用一次推理接口 | 返回正常响应 |
| 2 | 从未允许的网络调用同一端点 | 请求被拒绝或无法连接 |
| 3 | 执行 `az cognitiveservices account show --resource-group "<资源组>" --name "<资源名>" --query properties.networkAcls.defaultAction` | 结果为 Deny |
| 4 | 执行 `Get-AzCognitiveServicesAccount` 并检查 `DisableLocalAuth` | 关闭密钥认证后为 `true` |
| 5 | 关闭后等待生效，再用旧密钥调用数据接口 | HTTP 401，错误信息为 “Access denied due to invalid subscription key or wrong API endpoint” |

## 排错

| 现象 | 检查项 |
| --- | --- |
| 401 PermissionDenied | 调用方是否分配了推理角色；Owner 和 Contributor 不授予推理访问；角色分配后是否已等待约 5 分钟 |
| 无法用 Entra ID 认证 | 资源是否已生成自定义子域名；端点地址是否使用它 |
| 允许的网络仍被拒绝 | 默认操作是否为 Deny；子网是否启用了 `Microsoft.CognitiveServices` 服务终结点；IP 段是否为公网地址 |
| 专用终结点的请求失败 | 请求地址是否为自定义子域名；DNS 是否解析到专用 IP |
| 门户无法访问 | 开启网络规则后，来自 Azure 门户的请求会被拦截。使用 Foundry 门户时，需要按官方页面添加额外的服务标签 |
| 关闭密钥认证后旧密钥仍可用 | 生效需要时间，等待后再验证 |

## 限制

- 自定义子域名创建后不能更改。要重新使用同一名称，需要先删除原资源。
- 查看配额的 Cognitive Services Usages Reader 角色只能在订阅范围分配。
- 门户的菜单名称和网络配置入口可能变化，以官方页面的当前步骤为准。
- 角色的 Actions 与 DataActions 会随产品更新变化，落地前以 [经典 RBAC 页面](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/role-based-access-control) 和 [Entra ID 配置页面](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id) 为准。

## 参考来源

- [配置 Microsoft Entra ID 无密钥认证（Foundry Models）](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id)：推理角色、角色分配的生效时间。
- [Azure OpenAI 基于 RBAC 的访问（经典）](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/role-based-access-control)：经典资源的推理角色与权限对比。
- [自定义子域名](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-custom-subdomains)：生成步骤、命名规则与不可更改的说明。
- [禁用 Foundry Tools 本地认证](https://learn.microsoft.com/en-us/azure/ai-services/disable-local-auth)：Azure Policy、PowerShell 与验证方法。
- [配置 Foundry Tools 虚拟网络](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-virtual-networks)：默认操作、网络规则、专用终结点与可信服务例外。
- [从 Azure OpenAI 资源升级到 Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai)：升级后保持不变的项目、DNS 要求与专用终结点的重建。
