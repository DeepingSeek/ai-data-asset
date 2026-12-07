---
title: Foundry 编码助手 Skill
slug: foundry-coding-assistant-skill
category: Microsoft Foundry 与模型开发 > 资源与开发工具
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/use-microsoft-foundry-skill
read_scope: 正文已读
---

# Foundry 编码助手 Skill

Microsoft Foundry Skill（`microsoft-foundry`）为编码助手提供一组 Foundry 工作流指引。GitHub Copilot、Copilot CLI、Claude Code 等助手，借助它按统一的方式完成部署、评测、追踪分析和排错。它是开发期的工具，不属于智能体运行时的组件。运行时 Skills 的通用概念见 [Skills 概念](https://docs.lunalight.top/article/skills-concepts)。

## 解决的典型问题

- 编码助手如何获得 Foundry 工作流的指引？见“工作方式”。
- 安装需要哪些前提，有哪些安装方式？见“前提与安装”。
- 工作区里哪些文件会影响助手的判断？见“工作区约定”。

## 前提与安装

| 项目 | 说明 |
| --- | --- |
| Azure 订阅 | 需要有效的订阅 |
| 编码助手宿主 | GitHub Copilot in Visual Studio Code、Copilot CLI 或 Claude Code 之一 |
| 本地运行环境 | Node.js 与 Git 可用。插件通过 `npx` 启动 MCP 服务器 |
| Azure CLI 与 azd | 安装并完成登录。只有使用 azd 部署流程时才需要 azd |
| Foundry 项目 | 助手需要读取或修改项目资源时必须有 |

版本要求、安装命令和插件市场名称，以 [官方页面](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/use-microsoft-foundry-skill) 为准。

安装方式分为三类：

- **仅安装 Skill**：宿主已经配置了 MCP 服务器，只需要技能内容时使用。
- **Azure Skills 插件**：把 Foundry Skill、Azure MCP 服务器和 Foundry MCP 服务器的配置一起安装。适合 Copilot CLI 和 Claude Code。
- **VS Code 扩展**：通过 Foundry Toolkit 扩展使用内置的 Foundry Skill。

## 工作方式

助手在工作区中通常按以下顺序处理任务：

1. 通过 Foundry MCP 发现当前环境中可用的工具和参数。
2. 按任务加载匹配的子技能，如创建、部署、调用、评测、追踪分析、排错、RBAC 或配额检查。
3. 从工作区和已登录的 Azure 上下文中解析项目与智能体信息。
4. 优先使用结构化的 Foundry 和 Azure MCP 工具。
5. 只有无法解析时，才向用户追问缺失的值。

![图：编码助手调用 Foundry 工具的顺序，开发者批准计划与命令后才执行](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-coding-assistant-skill-01.png)

Skill 支持两类智能体：prompt agent（由模型部署和提示词配置）和 hosted agent（容器化运行的自定义代码）。智能体类型的说明见 [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)。

## 能力范围

- 准备 Foundry 项目和资源，并检查访问权限、配额和模型可用性。
- 部署模型，构建和部署托管智能体的容器，以及重新部署。
- 调用和测试智能体，包括单轮和多轮对话。
- 批量评测、持续评测，以及提示词和指令的优化。
- 基于追踪的分析，以及托管智能体的日志与故障排查。

能力清单随官方更新而变化，以官方页面为准。

## 操作步骤

1. 在智能体代码所在的文件夹中打开编码助手。
2. 用一句话说明目标。已知时附上项目、环境、智能体文件夹或部署名称。
3. 执行前审阅助手的计划、命令、生成的文件，以及它将创建或修改的 Azure 资源。
4. 部署、微调或创建资源前，确认角色分配和会产生费用的资源，再批准执行。
5. 完成后，用助手或门户验证结果，例如确认智能体能正常响应、评测结果已生成。

## 验证

| 检查 | 预期结果 |
| --- | --- |
| 询问可用的模型 | 助手通过 Foundry 工具回答，而不是给出泛泛的说明 |
| 认证后询问资源组 | 助手通过 Azure 工具列出资源组 |
| 对 Foundry 智能体项目请求部署就绪检查 | 助手列出配置、项目访问、模型部署、评测数据和部署校验等检查项 |

## 工作区约定

助手从工作区的几类文件中解析项目和智能体信息：azd 的服务与环境配置、按环境划分的环境变量文件、Foundry 元数据文件，以及本地评测定义文件。文件名、各文件的字段和用途，以官方页面为准。

- 非敏感的覆盖状态写入 Foundry 元数据文件。不在 Foundry 文件中保存密钥。
- 如果 azd 已提供某个部署值（如项目端点或镜像仓库），助手应使用 azd 的值，不在元数据中重复存放。

## 故障排查

| 现象 | 处理 |
| --- | --- |
| 宿主找不到 Skill | 确认插件安装成功，重新加载或重启宿主 |
| MCP 工具不出现 | 确认 Node.js 可用，并且宿主中已添加 Azure 与 Foundry 的 MCP 服务器配置 |
| Azure 请求认证失败 | 重新执行 Azure CLI 登录。azd 流程还需执行 azd 登录 |
| 使用了错误的订阅 | 在 Azure CLI 中切换到目标订阅后重试 |
| Foundry 项目操作失败 | 确认账号有项目访问权限和所需的 Azure RBAC 角色 |

## 安全注意

- 批准前，审阅助手的计划和将要执行的命令。
- 部署、微调和资源创建前，确认角色分配和会产生费用的资源。
- 不在 Foundry 工作区文件中保存密钥。

## 限制

- 支持的技能和工具范围，以及所需的运行环境版本，以官方页面为准。

## 参考来源

- [在编码助手中使用 Microsoft Foundry Skill](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/use-microsoft-foundry-skill)：安装方式、工作流程、工作区文件、故障排查与安全提示。
