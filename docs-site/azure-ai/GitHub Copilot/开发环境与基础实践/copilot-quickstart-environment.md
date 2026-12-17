---
title: GitHub Copilot 快速入门与开发环境
slug: copilot-quickstart-environment
category: GitHub Copilot > 开发环境与基础实践
type: Post
status: Published
last_synced_at: 2026-12-14
content_role: runbook
read_scope: 正文已读
volatility: high
sources:
  - https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-in-your-ide
  - https://docs.github.com/en/copilot/get-started/cli-quickstart
  - https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-on-github-com
  - https://docs.github.com/en/copilot/troubleshooting-github-copilot
  - https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-in-ides
  - https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli
---

# GitHub Copilot 快速入门与开发环境

第一次使用 Copilot 的开发者，需要先确认账号已有可用的套餐或席位，再选择入口。编辑器中的扩展适合日常编码，终端中的 CLI 适合不离开命令行的任务，GitHub 网站适合直接在仓库上提问与发起任务。安装与登录步骤以官方快速入门为准。适合：首次接入 Copilot 的开发者，以及为团队编写环境说明的人。

## 开始前确认

- 账号已有可用的 Copilot 套餐，或已被组织管理员分配席位。组织中的成员如果看不到功能，先检查席位分配。
- 同一个仓库在不同入口的能力可能不同。个人设置只有在入口支持时才会延续。
- 如果网络经过代理或防火墙，先确认 Copilot 的端点可访问，证书配置正确。

## 选择入口

| 入口 | 适合什么时候用 | 首次使用的检查点 |
| --- | --- | --- |
| IDE 扩展（VS Code、Visual Studio、JetBrains、Eclipse、Xcode） | 日常编码，需要行内建议与编辑器内聊天 | 扩展已安装并登录；能看到行内灰字建议 |
| Copilot CLI | 在终端里完成任务，或在脚本中调用 | 在项目目录中启动，确认该目录可用于 AI 工具；未登录时先完成登录 |
| GitHub 网站 | 不想安装任何软件，直接在仓库上提问或发起任务 | 能从仓库页面发起会话；发起修改类任务需要仓库写权限 |

同一台机器可以同时使用多个入口，但要避免在不同入口对同一批文件做互相冲突的修改。

## 首次使用的最小流程

各入口的首次使用步骤见官方快速入门：[IDE 扩展](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-in-your-ide)、[CLI](https://docs.github.com/en/copilot/get-started/cli-quickstart)、[GitHub 网站](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-on-github-com)。完成后应能确认以下几点：

- IDE 中出现行内建议，并能在聊天面板中提问。
- CLI 能在项目目录中启动，并完成一次只读提问。
- 网站入口能从仓库页面发起会话，修改类任务需要仓库的写权限。

Agent 模式会修改文件并运行命令，运行命令需要经你批准；修改后可以在 IDE 中审阅并接受。

## 常见问题的排查顺序

1. 看不到建议或聊天入口时，先确认扩展已登录、套餐或席位可用，再查看 IDE 的 Copilot 日志。
2. 连接失败或响应缓慢时，检查代理、证书与防火墙设置。
3. CLI 的登录问题见 [CLI 认证排错](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/troubleshoot-copilot-cli-auth)。其他问题参见 [GitHub Copilot 排错指南](https://docs.github.com/en/copilot/troubleshooting-github-copilot)。

## 团队环境的约定

- 在仓库中放置指令文件，写明项目的语言版本、测试命令与代码风格，让所有成员的 Copilot 获得一致的背景。
- 为团队的 IDE 与 CLI 统一设置允许使用的功能，并在组织层面下发托管设置。
- 在 README 或贡献指南中写明哪些文件不适合交给 Copilot 处理，并在企业环境中配置内容排除。

## 限制

- 安装、登录与界面入口随版本变化较快，安装命令、快捷键与截图以官方快速入门为准。
- 不同 IDE 对 Agent 模式的支持不同，具体支持矩阵以官方页面为准。

## 相关页面

- [GitHub Copilot 开发工作流与最佳实践](https://docs.lunalight.top/article/copilot-dev-workflow-practices)：行内建议、聊天与 Agent 的日常使用方法。
- [GitHub Copilot 定制与扩展](https://docs.lunalight.top/article/copilot-customization-extensions)：把团队约定写入指令与 Skills。
- [GitHub Copilot 套餐与工具选型](https://docs.lunalight.top/article/copilot-plans-tool-selection)：确认个人或组织方案是否满足需求。
- [GitHub Copilot 官方资源与常见问题](https://docs.lunalight.top/article/copilot-resources-faq)：官方资源与常见问题的汇总。

## 参考来源

- [Quickstart for using GitHub Copilot in your IDE](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-in-your-ide)：说明 IDE 扩展的前提、支持的编辑器与首次使用方式。
- [Getting started with GitHub Copilot CLI](https://docs.github.com/en/copilot/get-started/cli-quickstart)：说明 CLI 的安装途径、首次启动与登录。
- [Quickstart for using GitHub Copilot on GitHub.com](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-on-github-com)：说明网站入口的发起方式与仓库权限要求。
- [Troubleshoot GitHub Copilot](https://docs.github.com/en/copilot/troubleshooting-github-copilot)：列出 IDE 日志、防火墙、代理与证书、响应慢等排错指南。
- [GitHub Copilot in IDEs](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-in-ides)：说明 IDE 中 Agent 的运行位置与可用配置。
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli)：说明 CLI 的运行方式、平台与限制。
