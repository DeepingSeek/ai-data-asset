---
title: Agent 出站网络与防火墙
slug: foundry-agent-network
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/virtual-networks
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link
read_scope: 正文已读
---

# Agent 出站网络与防火墙

为提示词智能体、托管智能体和评测的出站流量配置自有虚拟网络（虚拟网络注入），并通过防火墙检查和控制出站访问。入站隔离（专用终结点与公共访问）见 [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)。

## 适用场景

- 让智能体和评测的出站流量经由自有虚拟网络访问 Azure PaaS 资源或内部服务。
- 通过 Azure Firewall 或其他防火墙检查和控制出站流量。

## 前提

- 已有 Azure 虚拟网络，以及委派给 `Microsoft.App/environments` 的 Agent 子网。子网大小要求见 [设置 Agent 服务的专用网络](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/virtual-networks)。
- Agent 子网只能由一个 Foundry 资源独占，不能与其他 Foundry 资源共享。
- Foundry 资源与虚拟网络位于同一区域。两者不必在同一资源组。
- 标准设置需要自带 Azure Storage、Foundry IQ（Azure AI Search）和 Azure Cosmos DB，使智能体数据保存在自有租户内。
- 权限：虚拟网络上需要 Network Contributor 或同等角色。Foundry 项目资源上需要 Contributor 或 Owner，用于批准专用终结点连接，否则连接保持 Pending。
- 使用 azd 部署时，网络需要在 `azure.yaml` 中声明，见官方页面。

## 配置步骤（门户）

1. 在 Azure 门户搜索 Foundry，选择“Create a resource”。
2. 完成“Basics”后，进入“Storage”选项卡，在“Agent service”下选择“Select resources”。Basic setup 会把 Storage、Foundry IQ 和 Cosmos DB 留空，由部署自动创建。使用虚拟网络注入时，需要标准设置，并自带这三类资源。
3. 进入“Network”选项卡，把公共访问设为“Disabled”，并添加专用终结点。入站专用终结点的步骤见 [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)。
4. 出现“Virtual network injection”下拉框后，先选择虚拟网络，再选择委派给 `Microsoft.App/environments` 的子网。
5. 继续完成项目创建，在“Review + create”中确认后创建。
6. 另行为 Foundry IQ、Azure Storage 和 Azure Cosmos DB 创建专用终结点。部署 Foundry 资源时，它们不会自动创建。

也可以使用 Bicep 或 Terraform 示例部署。部署前按所用模板注册对应的资源提供程序，命令见官方示例：

```bash
az provider register --namespace <资源提供程序名>
```

## 出站验证

1. 在虚拟网络的 Subnets 中确认 Agent 子网已委派给 `Microsoft.App/environments`。
2. 确认 Foundry、Foundry IQ、Azure Storage 和 Azure Cosmos DB 的公共网络访问均为 Disabled。
3. 在虚拟网络内的机器上，对各依赖资源的主机名执行 `nslookup`，结果应解析到私有 IP。需要检查的 DNS 区域列表见官方页面。

```bash
nslookup <依赖资源的主机名>
```

4. 在项目中创建并运行一个智能体，确认能完成一次模型调用。
5. 要调用虚拟网络外的工具端点，先确认项目层面已配置有效的 capability host。只在账户层面配置不够。
6. 需要时为身份分配角色。下面的命令为托管标识分配 Managed Identity Operator（占位符替换为实际值）。跨租户访问虚拟网络时，还需在远端虚拟网络上为对应服务主体分配 Network Contributor。

```bash
az role assignment create \
  --assignee <principal-id> \
  --role "Managed Identity Operator" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.ManagedIdentity/userAssignedIdentities/<identity-name>"
```

## 防火墙与出站放行

- 出站流量可以经 Azure Firewall 或其他防火墙检查。在 hub-and-spoke 架构中，共享防火墙位于 hub 虚拟网络，Foundry 位于 spoke 虚拟网络，两者对等互连。
- 官方页面按场景列出智能体、评测与追踪、微调以及托管智能体到 A365 的放行清单。部署前按实际场景查阅 FQDN 和服务标记。
- 如果对 Agent 子网应用了网络安全组（NSG），需要为依赖项配置对应的出站允许规则，包括 Microsoft Entra 的服务标记。防火墙或 NSG 拦截依赖项时，智能体的预配和运行会失败。
- 防火墙不应对出站流量做 TLS 检查。否则自签证书会导致连接失败。
- 部署源码型托管智能体时，还需放行部署所需的端点，见官方页面。
- 不需要的可选端点可以阻断，代价是损失对应功能。例如不允许 A365 端点时，可把 Foundry 资源的 `a365LoggingEnabled` 设为 `false`。该设置只对之后启动的会话生效，已开始的会话会继续尝试连接，直到结束。

![图：Agent 出站流量经子网、防火墙与四类工具路径的示意](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-agent-network-01.png)

工具流量的路径如下。各工具的支持状态以官方页面的工具表为准。

| 流量类别 | 典型工具 | 说明 |
| --- | --- | --- |
| 经 VNet 子网出站 | MCP（私有端点）、OpenAPI、A2A、Azure Functions | 流量经 Agent 子网出站 |
| 私有终结点 | Foundry IQ、File Search | 需要对应资源的专用终结点 |
| 微软骨干网 | Code Interpreter、Function Calling | 无需额外的网络配置 |
| 公网端点 | Bing、Websearch、SharePoint | 不需要专用终结点，但流量经过公网 |

## 回滚

出站网络配置若需撤销，按问题类型处理：

1. **防火墙或 NSG 放行问题。** 只修改防火墙规则或 NSG 规则，无需回滚网络配置。修改后重新做一次出站验证。
2. **入站访问。** 移除专用终结点不会让项目公开可访问。需要临时恢复公共访问时，按 [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) 中的步骤开放“All networks”。
3. **撤销出站注入。** 新建一个不带出站注入的 Foundry 资源，迁移智能体和数据，验证后再删除旧资源。
4. **删除顺序。** 先删除 Foundry 资源，再在“Manage deleted resources”中清除（purge）软删除的资源，最后删除虚拟网络。顺序错误会导致子网仍被占用。清除后，子网释放需要一段时间，重试前应等待。

## 排错

| 现象 | 检查项 |
| --- | --- |
| 智能体无法启动 | 是否使用标准设置并自带三类资源；注入配置是否正确；子网的可用 IP 是否充足 |
| 子网报错，要求委派 | 子网未委派给 `Microsoft.App/environments`，或子网大小与地址段不符合要求 |
| 报 `CreateCapabilityHostRequestDto is invalid`，或提示需要单一的自带资源连接 | 未同时提供 Azure Cosmos DB、Storage 和 Foundry IQ 三类自带资源。已存在的项目需删除后，按设置重新创建 |
| 创建资源报 `DelegatedSubnetInUse` | 子网仍被其他 Foundry 资源占用，包括已删除但未清除的资源。清除后等待子网释放，再重试 |
| 工具调用报 “name or host unknown” | 只在账户层面配置了 capability host，需要在项目层面配置 |
| 名称解析到公网 IP | `privatelink` 专用 DNS 区域未链接到承载 Agent 子网的虚拟网络。自定义 DNS 需要把相关区域转发到 Azure DNS |
| 端口 443 超时 | NSG 出站规则或防火墙拦截。确认出站流量未经过 TLS 检查 |
| 出现 `EHOSTUNREACH` | 专用终结点地址落在托管智能体的内部沙箱网段，见“限制” |
| 智能体调用外部 API 超时 | 防火墙未放行目标的出站 HTTPS。可以使用 NAT 网关作为受控出口 |
| 评测运行报网络错误 | DNS 区域不完整，或评测计算无法经专用链路访问模型端点 |

## 限制

- 出站注入不能加到已有的 Foundry 部署上，已委派的子网也不能更换。需要改动时只能重新部署。
- 托管智能体的网络注入必须在创建 Foundry 账户时配置，创建后不能补加。
- 托管智能体的专用终结点地址如果与内部沙箱网段冲突，会出现 `EHOSTUNREACH`。冲突的网段见官方页面。
- AI Gateway（APIM）的网络隔离需要单独配置。以官方页面的限制表为准。
- Code Interpreter 在私有网络下，涉及文件上传和下载的场景受限。可以通过 SDK 显式创建容器并传入文件的方式变通。
- 地址段、子网大小、防火墙放行清单和区域要求见官方配置指南。

## 参考来源

- [Set up private networking for Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/virtual-networks)：Agent 子网、模板部署、限制与排错。
- [How to configure network isolation for Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link)：专用终结点、DNS、防火墙放行、出站注入与工具支持状态。
