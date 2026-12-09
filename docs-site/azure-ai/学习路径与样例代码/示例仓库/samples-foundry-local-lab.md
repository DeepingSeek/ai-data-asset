---
title: Foundry-Local-Lab：本机构建 AI 应用研讨会
slug: samples-foundry-local-lab
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-09
content_role: runbook
volatility: high
sources:
  - https://github.com/microsoft-foundry/Foundry-Local-Lab
  - https://learn.microsoft.com/en-us/azure/foundry-local/get-started
read_scope: 正文已读（README 的学习目标、前提、快速开始、Part 1 至 Part 5 的说明与代码示例列表）；各实验指南的逐步内容未逐个打开
---

# Foundry-Local-Lab：本机构建 AI 应用研讨会

Foundry-Local-Lab 是一套在本机运行语言模型并构建应用的研讨会。它使用 Foundry Local 运行模型，并用 Microsoft Agent Framework 构建智能体，代码提供 Python、JavaScript 与 C# 三种版本。读者不需要云端账号即可完成全部实验。

## 解决的典型问题

- 不想依赖云端，怎样在自己的机器上跑模型？见“前提与安装”。
- 研讨会的模块怎样安排，学习顺序是什么？见“学习路径”。
- 实验跑不通时先查什么？见“排错”。

## 前提与安装

| 项目 | 说明 |
| --- | --- |
| 硬件 | 内存、CPU 与 GPU 要求见仓库的前提表，以仓库为准 |
| 操作系统 | 见仓库的前提表，支持 Windows 与 macOS |
| 运行时 | Python、Node.js 或 .NET 三者中至少装一种，按所选语言决定 |
| Foundry Local CLI | 按[官方入门页](https://learn.microsoft.com/en-us/azure/foundry-local/get-started)的说明安装 |

## 实验步骤

1. **安装 CLI**。按官方入门页安装 Foundry Local CLI，并确认命令可以在终端中运行。
2. **体验模型**。用 CLI 列出可用模型，再启动一个模型进行交互式对话，确认本地服务可用。
3. **选择语言**。进入 `python`、`javascript` 或 `csharp` 目录，按该目录的说明安装依赖并运行基础示例。
4. **按实验指南推进**。从 Part 1 开始，依次完成 SDK 管理、SDK 与接口调用、RAG、单智能体的实验。每个 Part 的实验指南位于仓库的 `labs` 目录。
5. **继续后续主题**。学习目标中还包括多智能体工作流、生产案例、评测、语音转写、模型编译与工具调用，以及浏览器界面，按仓库目录顺序完成。

## 学习路径

| 模块 | 内容 | 对照的站内页面 |
| --- | --- | --- |
| Part 1 至 Part 3 | CLI 与 SDK，模型别名，服务管理，OpenAI 兼容接口的流式对话 | [用 Chat Completions 完成模型调用](https://docs.lunalight.top/article/aoai-chat-completions) |
| Part 4 | 检索增强生成的最小流程 | [RAG 最小端到端示例](https://docs.lunalight.top/article/rag-minimal-end-to-end) |
| Part 5 | 单智能体的指令、角色与结构化输出 | [智能体的组成与执行循环](https://docs.lunalight.top/article/agents-anatomy-loop) |
| 后续主题 | 多智能体协作与反馈，工具调用，评测 | [单智能体与多智能体](https://docs.lunalight.top/article/agents-single-vs-multi)、[工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)、[评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods) |

## 验证

- CLI 能列出模型，并能与模型完成一次对话。
- 所选语言的基础示例能输出流式回答。
- RAG 实验的回答基于本地资料生成，而不是模型的通用知识。

## 排错

- **命令找不到**：确认 CLI 已安装，然后重新打开终端。
- **连接失败**：本地服务的端口可能动态分配。示例应通过 SDK 获取服务地址，不要把端口写死在代码中。
- **模型下载慢或失败**：先核对仓库前提表中的硬件与磁盘要求，再检查网络环境。

## 清理

本地模型占用磁盘空间。不再使用时，按 CLI 的帮助信息卸载或删除模型。

## 限制

- 本地模型的能力、速度与可用模型与云端不同，适合学习与原型验证。效果与延迟取决于本机硬件。
- 仓库内容与模型列表变化较快。以仓库当前说明为准。

## 相关页面

- [Microsoft Foundry 组织示例仓库导览](https://docs.lunalight.top/article/samples-microsoft-foundry-overview)：组织内全部仓库的分组。
- [学习路径与样例代码导览](https://docs.lunalight.top/article/mvp-lab-overview)：学习路线与其他资源。

## 参考来源

- [Foundry-Local-Lab 仓库](https://github.com/microsoft-foundry/Foundry-Local-Lab)：研讨会的学习目标、前提、目录结构与实验指南。
- [Foundry Local 入门](https://learn.microsoft.com/en-us/azure/foundry-local/get-started)：CLI 的安装方式。
