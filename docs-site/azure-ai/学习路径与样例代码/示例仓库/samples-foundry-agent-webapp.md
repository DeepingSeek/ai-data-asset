---
title: foundry-agent-webapp：带 Entra ID 登录的智能体 Web 应用
slug: samples-foundry-agent-webapp
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-09
content_role: runbook
volatility: high
sources:
  - https://github.com/microsoft-foundry/foundry-agent-webapp
  - https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd
read_scope: 正文已读（README 的快速开始、前提、VS Code 配置、门户场景说明与排错提示）；后端与前端代码及 deployment 目录未逐个打开
---

# foundry-agent-webapp：带 Entra ID 登录的智能体 Web 应用

foundry-agent-webapp 是一个 Web 应用模板。用户通过 Entra ID 登录后，前端把消息发给后端，后端调用 Foundry 项目中的智能体并返回回复。模板通过 `azd up` 一条命令部署到 Azure 容器应用。

## 解决的典型问题

- 面向员工的智能体页面由哪些部分组成？见“组成”。
- 已经从门户复制了示例代码，为什么还要运行 `azd up`？见“与门户示例代码的区别”。
- 怎样部署，部署后和本地开发分别怎样验证？见“部署步骤”。

## 组成

| 部分 | 作用 |
| --- | --- |
| 前端 | React 与 Vite 应用，负责登录与对话界面 |
| 后端 | ASP.NET Core API，负责验证身份并调用 Foundry 智能体 |
| Entra ID 应用注册 | 由 `azd up` 通过 Bicep 创建，用于用户登录 |
| Azure 容器注册表与容器应用 | 存放镜像并运行前后端 |
| Foundry 项目与智能体 | 提供智能体的终结点与标识 |

![图：智能体 Web 应用的登录与调用路径，前端经 Entra ID 登录后把消息交给后端，后端验证令牌后调用智能体，并列出 azd up 创建的部署资源](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/samples-foundry-agent-webapp-01.png)

## 与门户示例代码的区别

Foundry 门户的“查看示例应用代码”会提供项目终结点与智能体 ID，它们告诉应用调用哪个智能体。这个模板还需要其他配置，门户不会创建这些配置。

| 来源 | 提供的内容 |
| --- | --- |
| 门户示例代码 | Foundry 项目终结点、智能体 ID |
| `azd up` | Entra ID 应用注册、JWT 认证配置、重定向地址、角色授权与 Azure 基础设施 |

只复制门户变量而不运行 `azd up`，登录地址中会缺少客户端 ID 与租户 ID，登录无法完成。

## 部署步骤

**前提**：Azure 订阅，并具有参与者角色；一个 Foundry 资源与项目，项目中至少有一个智能体；PowerShell、Azure CLI、azd、.NET SDK 与 Node.js。Docker 为可选项。

1. **获取模板**。运行 `azd init -t microsoft-foundry/foundry-agent-webapp`，或从 GitHub 克隆仓库。
2. **部署**。在仓库目录中运行 `azd up`。命令会发现 Foundry 资源，创建 Entra ID 应用注册与 Azure 基础设施，构建并部署应用，最后打开浏览器。如果订阅中有多个 Foundry 资源，命令会提示选择。
3. **验证**。在部署后的地址登录，发送一条消息，确认智能体返回回复。
4. **本地开发**。前端与后端分别在本地的开发端口运行。端口与 VS Code 任务见仓库说明。

## 验证与排错

- **登录地址中出现 `undefined`**：通常是没有运行 `azd up`，或 `.env` 文件缺少前端所需的变量。
- **登录被拒绝或设备策略阻止**：企业租户的设备合规策略可能阻止 Codespaces 等环境中的登录。此时改用本地开发。
- **组织要求额外的应用注册参数**：仓库说明中有对应的环境变量设置方法，以仓库的 hooks 说明为准。

## 清理

部署会创建容器应用、容器注册表和 Entra ID 应用注册。不再使用时，按 azd 的清理方式删除资源，再确认应用注册已被移除。

## 限制

- 模板需要目标订阅中的 Azure 与 Entra ID 权限。权限不足时部署会失败。
- 模板面向示例与起步，生产使用前需要补充网络隔离、访问控制、日志与审计。

## 相关页面

- [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：模板所调用的智能体如何创建。
- [身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac)：模板中角色授权的背景。
- [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)：生产环境的网络边界。
- [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)：提示词智能体与托管智能体的区别。
- [Microsoft Foundry 组织示例仓库导览](https://docs.lunalight.top/article/samples-microsoft-foundry-overview)：组织内全部仓库的分组。

## 参考来源

- [foundry-agent-webapp 仓库](https://github.com/microsoft-foundry/foundry-agent-webapp)：模板的组成、前提、部署步骤与排错说明。
- [安装 Azure Developer CLI](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)：azd 的安装方式。
