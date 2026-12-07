---
title: 网络与身份
slug: search-network-identity
category: RAG 与知识工程 > Azure AI Search > 权限与网络
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/search/search-security-built-in
  - https://learn.microsoft.com/en-us/azure/search/service-configure-firewall
  - https://learn.microsoft.com/en-us/azure/search/search-security-rbac
  - https://learn.microsoft.com/en-us/azure/search/search-security-enable-roles
  - https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors
  - https://learn.microsoft.com/en-us/azure/search/search-indexer-securing-resources
read_scope: 正文已读
---

# 网络与身份

查询或索引请求被拒绝时，按平台保护、身份角色和网络规则逐项排查。Foundry 侧的网络配置见[网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)。

## 解决的典型问题

- 数据是否加密，是否会被用于训练？见“平台内置保护”。
- 应给操作者和托管标识分配哪些角色？见“身份与角色”。
- 请求返回 403 或被拒绝，怎么排查？见“403 与网络排错”。
- 向导要求开放公网访问，之后如何收紧？见“网络访问”。

## 平台内置保护

| 项目 | 说明 |
| --- | --- |
| 传输加密 | 所有连接使用 TLS 1.2 或 1.3，端点要求 HTTPS。协议与端口细节见[内置保护](https://learn.microsoft.com/en-us/azure/search/search-security-built-in) |
| 静态加密 | 默认由服务托管密钥加密，覆盖索引、同义词映射与对象定义 |
| 客户托管密钥 | 可选，在服务托管加密之上再加一层加密 |
| 数据驻留 | 数据保存在所选服务的地理区域内，可能在同一地理区域内复制以保证可用性。个别区域有例外，见官方页面 |
| 训练数据 | 客户数据不用于训练或改进模型，包括语义排序 |
| 日志 | 资源日志记录增删改查等操作，但不记录用户身份；对象名称可能出现在遥测日志中，不宜放入敏感信息 |

## 身份与角色

| 项目 | 说明 |
| --- | --- |
| 认证方式的默认值 | 服务默认使用密钥认证。需在服务上启用基于角色的访问（或选择同时支持两种方式），Microsoft Entra 令牌才能通过 |
| 查询角色 | Search Index Data Reader：只读查询索引 |
| 写入角色 | Search Index Data Contributor：读写内容，包括加载文档 |
| 管理角色 | Search Service Contributor：创建索引、索引器、数据源等对象。不包含读取内容的权限 |
| 存储访问 | 读取 Blob 或 ADLS Gen2 需授予 Storage Blob Data Reader |
| 托管标识 | 搜索服务可开启系统分配的托管标识，用于访问存储、Azure OpenAI 等 |
| API 密钥 | 可替代角色认证；仅在服务允许密钥认证时使用。采用 Entra ID 时使用访问令牌，并为调用身份分配相应角色 |
| 角色分配权限 | 需要 Owner、User Access Administrator、Role Based Access Control Administrator，或具有角色分配写入权限的自定义角色 |
| 向导所需角色 | 见[导入数据向导](https://docs.lunalight.top/article/search-import-wizard-index) |
| 角色改名 | Foundry 相关角色已改名，例如 Foundry User 原称 Azure AI User、Foundry Project Manager 原称 Azure AI Project Manager。角色 ID 与核心权限不变，界面中可能仍显示旧名。 |

## 网络访问

| 项目 | 说明 |
| --- | --- |
| 公网访问控制 | 可用 IP 防火墙限制为指定地址、地址段或子网，并可选择允许受信任的 Azure 服务。防火墙规则只约束进入服务的请求，不约束服务发出的出站连接 |
| 免费层级 | 不支持防火墙配置 |
| 导入向导的公网要求 | 向导要求数据源与嵌入资源开放公网访问，否则向导失败。细节见[导入数据向导](https://docs.lunalight.top/article/search-import-wizard-index) |
| 向导之后的收紧 | 向导完成后，可对集成组件启用防火墙或专用终结点 |
| 同区域存储 | 搜索服务与存储账户在同一区域时，流量经私有 IP 走微软骨干网；此时不能对该存储账户配置 IP 防火墙或专用终结点来管理这些连接。 |
| 内部流量 | 服务间调用、语义排序模型调用等由微软管理，不可配置 |
| 出站连接 | 索引器访问受网络保护的内容，见[索引器访问受保护资源](https://learn.microsoft.com/en-us/azure/search/search-indexer-securing-resources) |

## 403 与网络排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 某台机器的请求返回 403 Forbidden | 客户端 IP 不在防火墙允许列表内 | 添加客户端 IP（CIDR 格式）。修改后等待至少 15 分钟再排错 |
| 使用 Entra 令牌的请求全部被拒绝，角色已分配 | 服务仍是默认的密钥认证，未启用基于角色的访问 | 在服务上启用基于角色的访问，或选择同时支持两种方式 |
| 请求以密钥方式认证，而调用方预期使用 Entra ID | 服务同时启用密钥与角色认证，且请求同时携带 API 密钥和令牌 | 移除 API 密钥，或在服务设置中只启用基于角色的访问 |
| 刚分配的角色仍然被拒绝 | 托管标识的权限变更可能需要数小时才生效 | 等待生效，不要反复修改角色 |
| 只分配了管理角色的调用方查询被拒绝 | Search Service Contributor 不含读取内容的权限 | 补分配 Search Index Data Reader |
| 带自定义 Web API 或 AML 技能的技能集，创建或修改返回 403 | 调用方只有 Search Service Contributor。较新的 REST 版本要求数据级读取权限 | 补分配 Search Index Data Reader 或 Search Index Data Contributor |
| 专用终结点已创建，但客户端无法访问 | 名称解析或网络路径问题 | DNS 与排错步骤见[网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) |
| 受信任的 Azure 资源请求被 IP 规则拦截 | 未启用受信任服务例外，或该资源未分配托管标识与所需角色 | 启用受信任服务例外，为资源分配系统托管标识，并授予所需角色 |
| 无法配置防火墙 | 当前层级为免费层级 | 升级到支持防火墙的层级，层级要求以官方页面为准 |

## 限制

- 协议版本、端口、加密算法细节、客户托管密钥的配置方法、防火墙与专用终结点的配置步骤，以及机密计算的区域可用性与费用，以[内置保护](https://learn.microsoft.com/en-us/azure/search/search-security-built-in)与[配置网络访问](https://learn.microsoft.com/en-us/azure/search/service-configure-firewall)为准。
- 出站连接的详细配置、密钥轮换与安全最佳实践见[索引器访问受保护资源](https://learn.microsoft.com/en-us/azure/search/search-indexer-securing-resources)及 Microsoft Learn 的安全指南。

## 参考来源

- [搜索服务内置安全保护](https://learn.microsoft.com/en-us/azure/search/search-security-built-in)：传输加密、静态加密、数据驻留、训练数据与日志等平台保护，以及同区域存储的网络路径。
- [配置网络访问](https://learn.microsoft.com/en-us/azure/search/service-configure-firewall)：IP 防火墙、受信任服务例外与 403 响应。
- [使用 Azure 角色连接](https://learn.microsoft.com/en-us/azure/search/search-security-rbac)：内置角色、数据平面与管理平面的权限。
- [启用基于角色的访问](https://learn.microsoft.com/en-us/azure/search/search-security-enable-roles)：认证方式选项，以及请求同时包含 API 密钥和令牌时的处理。
- [使用导入数据向导创建向量检索索引](https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors)：向量快速开始的角色与网络前提。
- [索引器访问受保护资源](https://learn.microsoft.com/en-us/azure/search/search-indexer-securing-resources)：索引器访问数据源、技能和模型时使用的出站网络连接。
