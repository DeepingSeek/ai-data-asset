---
title: Foundry_Toolkit_for_VSCode_Lab：在 VS Code 中构建托管智能体
slug: samples-foundry-toolkit-vscode-lab
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-09
content_role: runbook
volatility: high
sources:
  - https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab
  - https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents
read_scope: 正文已读（README 的概述、架构流程、两个实验的说明与智能体示例）；实验的逐步操作与代码未逐个打开
---

# Foundry_Toolkit_for_VSCode_Lab：在 VS Code 中构建托管智能体

这个研讨会在 VS Code 中完成托管智能体的全流程：用 Foundry 扩展生成代码骨架，本地调试，部署到 Microsoft Foundry Agent Service，最后在 Playground 中验证。实验使用 Microsoft Agent Framework 编写 Python 智能体。

## 解决的典型问题

- 托管智能体的开发与部署流程是什么？见“开发流程”。
- 两个实验分别练什么？见“实验内容”。
- 部署后怎样验证，失败时怎样排查？见“验证与排错”。

## 开发流程

1. **生成骨架**。用 Microsoft Foundry 扩展创建托管智能体，扩展会生成代码骨架，主要文件包括 `main.py`、`agent.yaml` 与 `Dockerfile`。
2. **修改与调试**。修改指令与代码，用 Agent Inspector 在本地调试。Inspector 通过本地地址向智能体发送请求。
3. **部署**。扩展构建容器镜像并推送到 Azure 容器注册表，由 Foundry Agent Service 托管运行。
4. **验证**。在 Foundry Playground 或 VS Code 的 Playground 中发送测试消息。

![图：托管智能体的开发流程，在本地生成骨架、修改并调试，再部署到 Foundry 并在 Playground 中验证](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/samples-foundry-toolkit-vscode-lab-01.png)

## 实验内容

| 实验 | 内容 |
| --- | --- |
| Lab 01 单智能体 | 构建一个把技术更新改写成高管摘要的智能体，本地测试后部署到 Foundry |
| Lab 02 多智能体工作流 | 四个智能体协作，评估简历与岗位的匹配程度，并生成学习路线 |

建议先完成 Lab 01，熟悉骨架、调试与部署，再进入 Lab 02。

## 前提

- VS Code，并安装 Microsoft Foundry 扩展与 Foundry Toolkit 扩展。
- Python，版本见仓库的前提说明。
- Azure CLI 与 Azure Developer CLI（azd）。
- 有权在目标 Foundry 项目中创建与部署智能体的 Azure 订阅。
- Docker 为可选项。未安装时，部署会改用 Azure 容器注册表的云端构建。

托管智能体的可用区域有限，以[官方概念页](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)为准。

## 验证与排错

- **本地**：Agent Inspector 能发送请求并收到回复，说明智能体代码可以运行。
- **云端**：在 Playground 中测试，回复应与本地一致。
- **部署失败**：先确认当前所选区域支持托管智能体，再检查 Azure 登录状态与目标项目的权限。
- **骨架文件被覆盖**：扩展生成的文件在修改前先备份，避免重新生成时丢失改动。

## 清理

部署的托管智能体与相关 Azure 资源会产生费用。学习结束后，按仓库说明删除不再使用的资源。

## 限制

- 骨架代码由扩展生成。学习时先读懂生成的结构，再修改指令与工具。
- 仓库中的界面与步骤会随扩展版本变化。以仓库当前说明为准。

## 相关页面

- [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)：官方快速入门，命令行部署的同类步骤。
- [VS Code 扩展](https://docs.lunalight.top/article/foundry-vscode-extension)：扩展的功能与使用方式。
- [单智能体与多智能体](https://docs.lunalight.top/article/agents-single-vs-multi)：Lab 02 的结构背景。
- [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)：提示词智能体与托管智能体的区别。
- [Microsoft Foundry 组织示例仓库导览](https://docs.lunalight.top/article/samples-microsoft-foundry-overview)：组织内全部仓库的分组。

## 参考来源

- [Foundry_Toolkit_for_VSCode_Lab 仓库](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)：研讨会的目标、架构流程与实验列表。
- [托管智能体概念](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)：托管智能体的定义与区域说明。
