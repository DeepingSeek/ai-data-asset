---
title: GitHub Copilot 概览与能力体系
slug: copilot-overview-capabilities
category: GitHub Copilot > 产品概览与选型
type: Post
status: Published
last_synced_at: 2026-12-14
content_role: architecture-playbook
read_scope: 正文已读
volatility: high
sources:
  - https://docs.github.com/en/copilot/get-started/about-github-copilot
  - https://docs.github.com/en/copilot/get-started/where-to-use-github-copilot
  - https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-in-ides
  - https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli
  - https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github
  - https://docs.github.com/en/copilot/concepts/copilot-surfaces/github-copilot-app
---

# GitHub Copilot 概览与能力体系

GitHub Copilot 是内建于 GitHub 开发流程的 AI 辅助工具，能力可按工作模式由轻到重分为四类：行内建议、聊天、Agent 模式与委派云端 Agent。它可以在 IDE、终端、GitHub 网站、桌面应用和移动端中使用，同一账号的设置在支持的入口之间延续。适合：开发者、技术负责人与平台团队，需要先弄清 Copilot 覆盖哪些环节、各入口分别适合什么任务。

## 解决的典型问题

- 行内建议、聊天、Agent 和云端 Agent 有什么区别？参见“工作模式由轻到重”。
- 同一个团队在 IDE、终端和 GitHub 网站上用的是同一套能力吗？参见“入口与运行位置”。
- 定制指令、Skills、MCP 等配置放在哪里，怎样让它们生效？参见“定制与上下文”。

![图：GitHub Copilot 的四类能力（辅助、智能体、定制、外部能力）与组织和企业控制项](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/copilot-overview-capabilities-01.png)

## 入口与运行位置

| 入口 | 运行位置 | 典型用途 |
| --- | --- | --- |
| IDE 扩展 | 本机编辑器，支持 VS Code、Visual Studio、JetBrains 等 | 行内补全、编辑器内聊天、在本地文件上运行 Agent |
| Copilot CLI | 本机终端，也可在 GitHub 托管的环境中运行 | 终端内的交互任务、可脚本化的非交互调用 |
| GitHub 网站与移动端 | GitHub 云端环境 | 回答仓库问题、在仓库中规划修改、审查 Pull Request |
| Copilot 桌面应用 | 本机应用，会话可放在本地或云端沙箱 | 同时管理多个并行的 Agent 任务 |
| SDK | 用户自建的应用 | 把 Copilot 能力接入自有应用 |

入口的可用功能取决于账号与所用客户端，具体差异以各入口的官方页面为准。

## 工作模式由轻到重

1. 行内建议：在编辑时补全代码片段、函数和变量名，开发者逐条接受或忽略。
2. 聊天：用自然语言询问代码库、解释代码、提出修改建议，回答依赖所选的上下文。
3. Agent 模式：Copilot 围绕一个目标做多步工作，自行决定改哪些文件、运行哪些命令，关键步骤需要人工批准。
4. 委派云端 Agent：从 Issue 或任务描述出发，Agent 在云端分支上修改代码并创建 Pull Request，由人工审查后合并。

越往后的模式，自主程度越高，审查与权限边界也越重要。选择模式的思路参见《GitHub Copilot Agent 与自主开发》。

## 定制与上下文

Copilot 的输出受三类输入影响：仓库上下文、用户在对话中提供的文件与引用，以及配置好的定制内容。定制内容包括自定义指令、可复用的提示文件、自定义 Agent、Skills、MCP 服务器与 Hooks，它们各自回答不同的问题。定制类型的划分与选择参见《GitHub Copilot 定制与扩展》。

仓库索引让 Copilot 能按语义查找代码，在 GitHub.com 与 GitHub Mobile 的仓库问答中，语义检索仅限默认分支。Copilot 只适用于托管在 GitHub 上的仓库。

## 与其他产品的边界

GitHub Copilot 面向开发与代码协作。Microsoft 365 Copilot 面向办公数据与办公应用，二者是不同的产品线，各自的入口、授权与数据边界不同。Microsoft 365 Copilot 的产品体系参见《Microsoft 365 Copilot 产品体系与能力地图》。

## 限制

- 功能可用性随套餐与客户端变化，套餐选择参见《GitHub Copilot 套餐与工具选型》。
- Copilot 的建议不保证正确或符合策略，生成的代码需要按同事的代码审查标准检查。
- 组织成员需要由管理员分配席位才能使用，个人与组织的管理方式不同。

## 相关页面

- [GitHub Copilot 套餐与工具选型](https://docs.lunalight.top/article/copilot-plans-tool-selection)：按功能需求、团队规模与授权方式选择套餐与入口。
- [GitHub Copilot 快速入门与开发环境](https://docs.lunalight.top/article/copilot-quickstart-environment)：各入口的安装与首次使用步骤。
- [GitHub Copilot Agent 与自主开发](https://docs.lunalight.top/article/copilot-agent-autonomous-dev)：Agent、云端 Agent 与 CLI 的委派边界。
- [GitHub Copilot 定制与扩展](https://docs.lunalight.top/article/copilot-customization-extensions)：各类定制内容的位置、作用与选择。
- [GitHub Copilot 企业部署与治理](https://docs.lunalight.top/article/copilot-enterprise-deployment-governance)：组织层面的策略与权限。
- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：办公场景 Copilot 的产品线与授权边界，与本页的 GitHub Copilot 相区分。

## 参考来源

- [About GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/get-started/about-github-copilot)：说明 Copilot 的主要功能、工作流位置与 Agent 的审批方式。
- [Where to use GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/get-started/where-to-use-github-copilot)：列出 App、CLI、IDE、网站、SDK 与移动端的分工。
- [GitHub Copilot in IDEs - GitHub Docs](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-in-ides)：说明 IDE 中的 Agent 运行位置与可用配置。
- [GitHub Copilot CLI - GitHub Docs](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli)：说明终端入口的平台、运行方式与限制。
- [GitHub Copilot on GitHub.com and GitHub Mobile - GitHub Docs](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github)：说明云端会话、仓库写权限与数据保留的基本规则。
- [GitHub Copilot app - GitHub Docs](https://docs.github.com/en/copilot/concepts/copilot-surfaces/github-copilot-app)：说明桌面应用的并行会话与运行模式。
