---
title: VS Code 工具地图
slug: foundry-vscode-extension
category: Microsoft Foundry 与模型开发 > 资源与开发工具
type: Post
status: Published
last_synced_at: 2026-11-29
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/get-started-projects-visual-studio-code
read_scope: 正文已读
---

# VS Code 工具地图

本页用于查找：在 VS Code 的 Microsoft Foundry Toolkit 扩展中，每类任务在哪个区域、由哪个入口完成，以及应该去哪一页看细节。操作步骤以官方快速入门为准。

## 前提

| 项目 | 要求 |
| --- | --- |
| 编辑器 | Visual Studio Code，并安装 Microsoft Foundry Toolkit 扩展 |
| 登录 | 登录 Azure 账户，并设置要使用的 Foundry 项目 |
| 角色 | 在 Foundry 项目上有访问与开发权限。角色分配见 [身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac) |
| 开发环境 | 见 [官方快速入门](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/get-started-projects-visual-studio-code) |
| 本地模型 | 可通过 ONNX、Ollama 或 Foundry Local 使用 |

## 工作区结构

| 区域 | 作用 |
| --- | --- |
| My Resources | 查看模型、agent、工具、知识源、评测、最近资源，以及 Foundry 项目中的资源 |
| Developer Tools | 发现模型和工具；构建、调试、部署、测试、评测和监控 AI 应用与 agent |
| Help And Feedback | 询问 Copilot，查看入门与发布信息，报告问题 |

![工作区界面示意（来源：Foundry 项目 VS Code 快速入门）](https://learn.microsoft.com/en-us/azure/foundry/media/how-to/get-started-projects-vs-code/foundry-toolkit-overview.png)

设置项目后，My Resources 中应能看到该项目下的模型、agent 或工具。

## 任务与入口

| 任务 | 入口或功能 | 相关页面 |
| --- | --- | --- |
| 发现和比较模型 | Model Catalog、Model Playground。可比较提示词、参数和附件 | [部署类型与选型](https://docs.lunalight.top/article/foundry-deployment-types) |
| 创建 prompt agent | Agent Builder。保存版本，并生成调用已保存 agent 的客户端代码 | [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types) |
| 开发 hosted agent | 基于 Microsoft Agent Framework 的代码项目，可从源码或容器镜像部署 | [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent) |
| 添加工具 | Tool Catalog，发现 Foundry 工具、MCP 服务器和 toolbox | [为智能体添加工具](https://docs.lunalight.top/article/foundry-add-agent-tools) |
| 本地调试 | Agent Inspector，查看本地实时请求、流式响应和工具调用 | 实时事件，与追踪记录的数据来源不同 |
| 查看追踪 | 本地 OpenTelemetry 收集，或查看 hosted agent 的遥测数据（Application Insights） | [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) |
| 评测 | 数据集，以及内置或自定义的评测器，用于模型、prompt 和 agent | [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation) |
| 资源管理 | 在 My Resources 中查看模型端点与认证信息，浏览工具和知识源 | [平台概览](https://docs.lunalight.top/article/foundry-platform-overview) |

## 限制

- 各功能的状态以 [官方快速入门](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/get-started-projects-visual-studio-code) 为准，版本差异见 [发布说明](https://github.com/microsoft/foundry-dev-tools/blob/main/WHATS_NEW.md)。
- 本地保存的 prompt 不代表模型推理在本机运行。本地 prompt 的工具、结构化输出和数据集评测选项与云端 Foundry prompt agent 不同。

## 参考来源

- [Foundry 项目 VS Code 快速入门](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/get-started-projects-visual-studio-code)：工作区结构、主要任务与入口。
