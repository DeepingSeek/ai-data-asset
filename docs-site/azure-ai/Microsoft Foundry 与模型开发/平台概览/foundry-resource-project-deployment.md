---
title: 资源、项目与部署的关系
slug: foundry-resource-project-deployment
category: Microsoft Foundry 与模型开发 > 平台概览
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/create-projects
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai
read_scope: 正文已读
---

Foundry 资源（account，Azure 中的资源对象）是管理、安全和监控的边界。项目（project）是组织工作与访问控制的容器。一个资源可以包含多个项目，模型部署和网络设置在资源上统一管理，项目共享这些设置。

端点、API 密钥和角色分配分别位于不同层级。排查权限或连接问题时，先确认对象位于资源、项目还是智能体层级。

## 各对象的创建与管理

| 对象 | 创建方式 | 管理位置 | 与权限和计费的关系 |
| --- | --- | --- | --- |
| Foundry 资源 | 门户、Azure 门户、SDK、CLI 或模板 | Azure 门户的资源页与访问控制（IAM） | 角色可分配在资源范围，资源是管理边界 |
| 项目 | 在资源下创建；在门户中创建项目时会自动创建资源 | Foundry 门户的 Manage 页面 | 项目是访问管理与数据隔离的容器 |
| 模型部署 | 在资源上部署模型，项目共享部署 | Foundry 门户的 Models + endpoints | 属于控制平面操作，部署权限见 RBAC 权限表 |
| 连接 | 在资源或项目上创建 | Foundry 门户 | 属于控制平面操作 |
| 智能体 | 在项目中创建，可用门户、SDK 或 REST | 项目中的智能体页面 | 智能体范围的角色目前只影响智能体端点访问 |
| API 密钥 | 资源级密钥 | Azure 门户的资源页 | 不区分角色，持有者拥有完整访问权限 |

## 角色范围

角色可以分配在三个范围：资源、项目和智能体。资源范围定义管理边界，项目范围组织工作并控制访问，智能体范围目前只用于智能体端点访问。

![图：资源、项目与智能体的范围关系，智能体范围的角色不隔离项目文件](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-resource-project-deployment-01.png)

同一资源下的项目会继承资源范围的角色分配。调用方需要彼此隔离的项目文件时，应使用独立项目作为信任边界，因为智能体范围的角色不隔离项目文件。

## 计费

升级页面说明，把 Azure OpenAI 资源升级为 Foundry 资源不会增加既有 Azure OpenAI 功能的费用。新增功能可能有各自的计费结构，计费以官方定价说明为准。

## 端点格式

| 端点 | 格式 | 用途 |
| --- | --- | --- |
| 项目端点 | `https://<resource-name>.services.ai.azure.com/api/projects/<project-name>` | Foundry SDK 与项目级接口，包括 Responses API 和智能体 |
| OpenAI 兼容端点 | `https://<resource-name>.openai.azure.com/openai/v1` | OpenAI SDK，包括嵌入请求 |
| Anthropic 端点 | `https://<resource-name>.services.ai.azure.com/anthropic` | Anthropic SDK 调用 Foundry 中的 Claude 模型 |

项目端点的路径包含项目名，只指向一个项目。OpenAI 兼容端点没有项目路径，指向资源层级。SDK 页面说明，嵌入请求目前不经项目端点路由，需要使用 OpenAI 兼容端点。

升级后的资源保留原有的 Azure OpenAI 端点，项目概览页同时显示原端点与新的 Foundry 端点。资源对外提供三个域名：`{custom-domain}.openai.azure.com`、`{custom-domain}.services.ai.azure.com` 和 `{custom-domain}.cognitiveservices.azure.com`。使用私有网络时，三个域名的 DNS 都需要能解析。

## 默认项目与其他项目

资源的第一个项目是默认项目。删除默认项目后，下一个创建的项目成为默认项目。

| 功能 | 默认项目 | 其他项目 |
| --- | --- | --- |
| OpenAI Batch、微调、存储补全 | 支持 | 不支持 |
| OpenAI SDK 与 API | 全部接口 | 仅 Responses、Files、Conversations |
| 语音微调 | 支持 | 不支持 |
| 连接、智能体、评测、追踪 | 支持 | 支持 |

## 故障边界

| 现象 | 原因与处理 |
| --- | --- |
| Agent 端点权限已隔离，但项目文件仍可被其他调用方访问 | Agent 作用域的角色目前只控制 Agent 端点，不隔离项目文件。需要按文件信任边界隔离时，使用独立项目。 |
| 非默认项目缺少 Batch、微调或已存储 completions | 这些 OpenAI 功能仅默认项目支持。按“默认项目与其他项目”表确认当前项目是否支持所需功能。 |

## 限制

- 并非所有 Foundry 功能都能在项目中组织，支持范围以官方页面为准。
- 模型、区域与部署方式的可用性不同，本页不列清单。
- 本页不写价格，计费以官方定价说明为准。

## 相关页面

- [平台概览与能力地图](https://docs.lunalight.top/article/foundry-platform-overview)
- [SDK 与项目](https://docs.lunalight.top/article/foundry-sdk-projects)
- [身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac)
- [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)
- [部署类型与数据处理范围](https://docs.lunalight.top/article/foundry-deployment-types)
- [数据、隐私与内容过滤](https://docs.lunalight.top/article/foundry-data-privacy-filtering)
- [新特性与动态](https://docs.lunalight.top/article/foundry-updates-timeline)

## 参考来源

- [Create a project - Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-projects)：资源与项目的关系、项目共享的设置、默认项目功能表。
- [Role-based access control for Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry)：角色的资源、项目与智能体范围，以及权限表。
- [Authentication and authorization in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry)：控制平面与数据平面，API 密钥的作用域。
- [Get started with Microsoft Foundry SDKs and endpoints](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview)：项目端点、OpenAI 兼容端点与 Anthropic 端点的格式。
- [Upgrade Azure OpenAI to Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai)：升级后保留的端点与配置，三个域名，计费说明。
