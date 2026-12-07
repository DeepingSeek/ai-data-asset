---
title: 网络隔离
slug: foundry-network-isolation
category: Microsoft Foundry 与模型开发 > 身份、网络与访问
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link
read_scope: 正文已读
---

# 网络隔离

用专用终结点（private endpoint）为 Foundry 资源和项目建立入站私有连接，关闭公共访问，并完成验证与回滚。专用终结点只管理入站访问。Agent 与评测的出站网络（虚拟网络注入、防火墙放行）见 [Agent 出站网络](https://docs.lunalight.top/article/foundry-agent-network)。

## 解决的典型问题

- 怎样关闭 Foundry 资源或项目的公共访问，只允许经虚拟网络访问？见“操作步骤”。
- 专用终结点已创建，但名称解析或访问失败？见“DNS”和“排错”。
- 验证不通过，或需要恢复公网访问时，按什么顺序回滚？见“回滚”。

## 适用场景

- 关闭 Foundry 资源或项目的公共网络访问，只允许经虚拟网络或专用链路访问。
- 资源已经存在，需要事后补加专用终结点。
- 需要从虚拟网络外（VPN、ExpressRoute 或跳板机）访问。

![图：入站访问经专用终结点进入 Foundry 资源，公网客户端在公共访问关闭时被拒绝](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-network-isolation-01.png)

## 开始前检查

- 已有 Azure 虚拟网络和目标子网。
- 专用终结点与虚拟网络位于同一区域、同一订阅。
- 权限（角色定义见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)）：
  - 虚拟网络上需要 Network Contributor 或同等角色，用于创建专用终结点。
  - Foundry 项目资源上需要 Contributor 或 Owner，用于创建并批准专用终结点连接。没有批准权限时，连接保持 Pending，需要资源所有者批准。
  - 自行管理专用 DNS 区域时，需要 Private DNS Zone Contributor 或同等角色。
- 关闭公共访问之前，确认所有调用方（应用、CI 流水线、门户用户）都能经专用链路或允许的网络访问。否则关闭后会立即失去访问。

## 操作步骤

门户的菜单与按钮会随改版变化，步骤以官方页面的当前界面为准。

### 1. 新建资源与项目时启用入站隔离

1. 在 Azure 门户搜索 Foundry，选择“Create a resource”。
2. 完成“Basics”后，进入“Networking”选项卡，把公共访问设为“Disabled”。
3. 在“Private endpoint”区域选择“+ Add private endpoint”。
4. 在端点表单中，“Basics”的“Region”选择与 VNet 相同的区域。在“Virtual Network”表单中选择目标 VNet 和子网。端点的目标类型为“account”，选择你的 Foundry 资源。
5. 继续完成项目创建表单，在“Review + create”中确认后创建。

### 2. 为已有资源补加专用终结点

1. 在门户中打开 Foundry 资源。
2. 依次选择“Resource Management”、“Networking”，打开“Private endpoint connections”，选择“+ Private endpoint”。
3. 按步骤 1 第 4 点设置区域、VNet 和子网，在“Review + create”后创建。
4. 创建后，按下一节配置 DNS，再执行“验证”。

### 3. 配置 DNS

- 创建专用终结点后，Azure 会把资源的 DNS CNAME 记录更新为 `privatelink` 子域下的别名，并默认创建对应的 [专用 DNS 区域](https://learn.microsoft.com/en-us/azure/dns/private-dns-overview) 和 A 记录。
- VNet 内外的客户端使用同一连接字符串。VNet 内解析到专用 IP。VNet 外解析到公共终结点，但公共访问关闭时无法连接。
- 使用自定义 DNS 服务器时，需要让客户端把资源 FQDN 解析为专用终结点 IP。可以把 `privatelink` 子域委派到 VNet 的专用 DNS 区域，也可以在自有 DNS 区域中添加 A 记录。自定义 DNS 的配置方法见 [VNet 名称解析](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances)。

### 4. 访问方式与公共访问

- 入站公共访问可设为 Disabled（配合专用终结点），或设为 Selected networks（门户中也标为 Enabled from selected IP addresses，只允许指定 IP 和 VNet）。
- 开放公共访问：打开项目，依次选择“Resource Management”、“Networking”、“Firewalls and virtual networks”，选择“All networks”后保存。这一操作不会删除已有的专用终结点。
- 从 VNet 外访问时，可以使用 [VPN 网关](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways)（点到站或站到站）、[ExpressRoute](https://learn.microsoft.com/en-us/azure/expressroute/)，或 [Azure Bastion](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview) 跳板虚拟机。

### 5. 可信 Azure 服务例外

公共访问受限时，可以通过网络规则例外，允许部分可信 Azure 服务访问 Foundry（REST API 或门户均可配置）。这些服务使用托管身份认证，托管身份需要已获得相应角色。

| 服务 | 资源提供程序名称 |
| --- | --- |
| Foundry Tools | `Microsoft.CognitiveServices` |
| Foundry IQ | `Microsoft.Search` |
| Azure Machine Learning | `Microsoft.MachineLearningServices` |

### 6. 移除专用终结点

- 打开项目，依次选择“Resource Management”、“Networking”、“Private endpoint connections”，选中端点后选择“Remove”。
- 移除终结点不会让项目变为公网可访问。需要公网访问时，按步骤 4 单独开放。
- 移除后，项目可能无法访问原 VNet 中的资源，原 VNet 中的资源也可能无法访问项目。

## 验证

按顺序执行，每一步都要达到“预期”列的结果。

| 步骤 | 操作 | 预期 |
| --- | --- | --- |
| 1 | 在门户中打开项目，依次进入“Networking”、“Private endpoint connections” | 连接状态为 Approved。只有 Approved 状态的终结点可以传输流量 |
| 2 | 在 VNet 内的虚拟机，或经 VPN、ExpressRoute 连接的本地机器上执行 `nslookup <Foundry 端点主机名>` | 解析到专用终结点的私有 IP |
| 3 | 执行 `Test-NetConnection <专用终结点 IP> -Port 443`（见 [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)） | `TcpTestSucceeded` 为 True |
| 4 | 在 VNet 外、未经专用链路的网络中访问同一端点 | 公共访问为 Disabled 时无法连通。若仍能连通，检查步骤 4 的公共访问设置 |

## 回滚

回滚的顺序是先恢复公网入口，再删除专用终结点。开放公共访问不会删除已有终结点，因此先开放公共访问，不会切断 VNet 内的现有路径。

1. 开放公共访问：打开项目，依次选择“Resource Management”、“Networking”、“Firewalls and virtual networks”，选择“All networks”（或门户提供的仅允许指定 IP 和 VNet 的选项）后保存。
2. 从 VNet 外访问一次端点，确认公网入口可用。
3. 移除专用终结点：依次选择“Resource Management”、“Networking”、“Private endpoint connections”，选中端点后选择“Remove”。
4. 在 VNet 内执行 `nslookup <Foundry 端点主机名>`。若仍解析到已删除终结点的私有 IP，检查 `privatelink` 专用 DNS 区域中的 A 记录和 VNet 链接。
5. 不再使用的专用 DNS 区域，确认没有其他资源依赖后，再删除或解除链接。

回滚后，VNet 内资源与项目之间的访问可能中断。回滚前应通知依赖方。

## 参数

- **公共网络访问**：Disabled、Selected networks（门户中也标为 Enabled from selected IP addresses）、All networks。决定项目是否需要专用终结点才能访问。
- **专用终结点的区域与订阅**：与 VNet 相同。
- **专用终结点连接状态**：只有 Approved 状态的终结点可以传输流量。
- **可信 Azure 服务例外**：按服务的资源提供程序名称配置。服务需要获得相应的托管身份角色。

## 排错

| 现象 | 检查项 |
| --- | --- |
| 连接长时间处于 Pending | 当前账户是否缺少 Contributor 或 Owner 权限。没有权限时，请资源所有者在“Private endpoint connections”中批准 |
| 创建专用终结点失败 | 是否在 VNet 和子网上拥有 Network Contributor 角色；子网是否还有可用 IP |
| 名称解析到公共 IP | `privatelink` 专用 DNS 区域是否已创建，并链接到 VNet。在 VNet 内执行 `nslookup` 验证 |
| 自定义 DNS 无法解析 | DNS 服务器是否把 `privatelink` 子域转发到 Azure 提供的 DNS 解析地址，或已委派到专用 DNS 区域 |
| 端口 443 超时 | NSG 出站规则是否允许到专用终结点 IP 的 443 端口；防火墙是否拦截 |
| 本地无法访问 | VPN 或 ExpressRoute 是否连通；路由表是否包含 VNet 地址空间 |
| 返回 403 Forbidden | 域名是否解析到专用 IP；凭据在项目上是否具备所需的 RBAC 角色（见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)） |

## 限制

- 专用终结点必须与 VNet 位于同一区域和同一订阅。只有 Approved 状态的终结点可以传输流量。
- 不要把 172.17.0.0/16 用作 VNet 地址段，该范围保留给 Docker 网桥。
- 移除专用终结点不会让项目公网可访问。开放公共访问也不会删除已有终结点。两者需要分别操作。
- Agent、评测与工具调用的出站网络配置见 [Agent 出站网络](https://docs.lunalight.top/article/foundry-agent-network)。

## 参考来源

- [配置 Foundry 网络隔离（专用链接）](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link)：入站专用终结点的创建、DNS、公共访问开关、移除终结点、可信服务例外与访问方式。
