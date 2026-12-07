---
title: SDK 与项目
slug: foundry-sdk-projects
category: Microsoft Foundry 与模型开发 > 资源与开发工具
type: Post
status: Published
last_synced_at: 2026-11-28
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/get-started-projects-visual-studio-code
read_scope: 正文已读
---

# SDK 与项目

本页列出 Foundry SDK 的语言包、版本线和项目端点约定。具体的包名、版本和安装命令，以官方 [SDK 概览](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview) 为准。

选择依赖之前，先确认项目所在的门户是 Foundry（new）还是 Foundry classic。两者的包版本线不同，不能混用。

## 核心概念

| 概念 | 说明 |
| --- | --- |
| Foundry SDK | 通过单一的项目端点访问 Foundry 项目中的各类 API。其他 Foundry 相关 SDK（如 Microsoft Agent Framework 的 foundry 包）依赖它 |
| 项目端点 | 形如 `https://<资源名>.services.ai.azure.com/api/projects/<项目名>`。使用自定义子域名时，替换为对应的子域名 |
| 项目客户端 | 各语言的 `AIProjectClient`，用于创建和管理 agent，以及获取 OpenAI 兼容客户端 |

## 语言包与版本线

**Foundry（new）**

| 语言 | 包 | 版本 | 安装方式 |
| --- | --- | --- | --- |
| Python | `azure-ai-projects` | 2.3.0 或更高 | `pip install "azure-ai-projects>=2.3.0" "openai>=3.0.0"` |
| JavaScript 与 TypeScript | `@azure/ai-projects` | 2.8.0 | `npm install @azure/ai-projects @azure/identity` |
| .NET（C#） | `Azure.AI.Projects`、`Azure.AI.Projects.Agents`、`Azure.AI.Extensions.OpenAI` | 2.0.0（GA） | `dotnet add package` 逐个添加，另加 `Azure.Identity` |
| Java | `azure-ai-projects`、`azure-ai-agents` | 2.3.0 | 在 Maven 的 `pom.xml` 中声明依赖 |

**Foundry classic**

| 语言 | 包 | 版本 |
| --- | --- | --- |
| Python | `azure-ai-projects` | 1.0.0 |
| JavaScript 与 TypeScript | `@azure/ai-projects` | 1.0.1 |
| .NET（C#） | `Azure.AI.Projects` | 1.1.0 |

版本表以官方 SDK 概览为准。各语言的安装命令和更新记录也以该页面为准。

## 运行环境与前提

| 项目 | 要求 |
| --- | --- |
| 语言运行时 | Python 3.10 或更高；Node.js 22 或更高；.NET 8 或更高；Java 17 或更高 |
| 身份 | 通过 Azure CLI 登录，或使用 DefaultAzureCredential 等凭据。本机凭据需能请求 Foundry 访问令牌 |
| 角色 | 对 Foundry 资源拥有对应的 Foundry 角色，示例中为 Foundry User |
| 模型部署 | 项目中已有可用的模型部署。示例代码中的部署名需与项目中的一致 |

## 版本注意事项

| 事项 | 说明 |
| --- | --- |
| 同名类型冲突 | .NET 中不要同时安装预览包 Azure.AI.Projects.OpenAI 和 GA 包 Azure.AI.Extensions.OpenAI。两者的类型同名，会引起引用歧义。智能体场景只使用后者 |
| 稳定客户端 | Python 新版 SDK 2.3.0 起，托管 agent 与 toolbox 操作改用稳定客户端，不再使用 beta 命名空间 |
| 长时运行操作 | 评测、数据生成等在新版 SDK 中返回 poller，需要轮询结果 |
| 新旧版本混用 | 经典版与新版的包版本线不同。依赖管理时，按门户版本选择 |

## 版本核对方法

1. 确认项目所在的门户：Foundry（new）或 Foundry classic。
2. 打开 [SDK 概览](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview)，找到对应语言的版本表，确认当前稳定版本与门户版本的对应关系。
3. 查看本地已安装的版本：
   - Python：`pip show azure-ai-projects`
   - JavaScript：`npm list @azure/ai-projects`
   - .NET：`dotnet list package`
4. 出现 `AttributeError` 或 `ModuleNotFoundError` 时，先完成第 3 步。本地版本与官方版本表不一致时，按官方页面的安装命令重装。同一项目中不要混用新版与经典版的包。

## 与相邻工具的关系

| 工具 | 适用场景 | 与 SDK 的关系 |
| --- | --- | --- |
| Foundry 门户 | 可视化创建 agent，运行评测并查看结果 | 同一项目资源的图形入口 |
| [VS Code 扩展](https://docs.lunalight.top/article/foundry-vscode-extension) | 在编辑器中浏览资源、调试和部署 | 扩展的操作最终落到 SDK 或门户能力 |
| Microsoft Agent Framework | 代码优先的多 agent 编排 | foundry 包依赖 Foundry SDK |

## 限制

- 各语言包的版本号、运行环境要求和示例部署名会随官方更新而变化，以官方 SDK 概览为准。
- 本页不比较经典版与新版的功能差异和支持周期。

## 参考来源

- [Foundry SDK 概览](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview)：语言包、项目端点、安装方式、运行前提与版本表。
- [Foundry 项目 VS Code 快速入门](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/get-started-projects-visual-studio-code)：扩展与 SDK 的关系。
