---
title: GitHub Copilot Agent 与自主开发
slug: copilot-agent-autonomous-dev
category: GitHub Copilot > Agent 与定制扩展
type: Post
status: Draft
last_synced_at: 2026-12-14
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents
  - https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/delegating-and-parallelizing-work-with-agents
  - https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/agent-management
  - https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/about-copilot-integrations
  - https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review
  - https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents
  - https://docs.github.com/en/copilot/concepts/customizations/allowing-safe-commands
  - https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations
---

# GitHub Copilot Agent 与自主开发

Copilot 的 Agent 能围绕一个目标完成多步工作：读代码、改文件、运行命令，并把结果交给人审阅。Agent 可以在本机的 IDE 或 CLI 中运行，也可以在 GitHub 的云端环境中运行，并通过 Pull Request 交付。选择哪种方式，取决于任务是否需要边看边改、是否可以异步完成，以及涉及的权限与审查要求。适合：需要判断哪些任务交给 Agent、如何设定审查与权限边界的开发负责人。

## 解决的典型问题

- 任务应该在本地 Agent 中做，还是委派给云端 Agent？参见“运行位置与委派方式”。
- 从 Issue 到合并的流程中，人在哪些环节介入？参见“从任务到合并的流程”。
- Agent 能访问什么，会不会越权修改？参见“权限与沙箱”。

## 运行位置与委派方式

| 方式 | 运行位置 | 产出 | 人工介入点 | 适合的任务 |
| --- | --- | --- | --- | --- |
| IDE Agent 模式 | 本机编辑器 | 本地文件修改 | 每次修改与命令执行前的批准 | 需要边看边改、涉及未提交改动的任务 |
| Copilot CLI | 本机终端，可选本地沙箱或 GitHub 托管环境 | 本地文件或云端会话结果 | 取决于权限设置，可在自动批准与手动批准之间切换 | 终端中的脚本化或可重复工作流 |
| 云端 Agent | GitHub 云端环境 | 分支上的提交与 Pull Request | 审阅并合并 Pull Request | 目标清楚、可异步完成、只涉及一个仓库的任务 |
| 桌面应用 | 本机应用，会话可放在本地或云端 | 每个会话独立的 Git 工作树与分支 | 计划模式下先批准计划 | 同时管理多个相互独立的任务 |

## 从任务到合并的流程

1. **发起**：在 GitHub 上用 prompt 或 Issue 发起任务，也可以由事件或定时任务启动。
2. **执行**：云端 Agent 在云端环境中研究仓库、规划并实施修改，结果推送到一个分支。
3. **交付**：完成后生成 Pull Request，由人审阅。
4. **迭代**：在 Pull Request 评论中提及 Agent，要求它继续修改。
5. **合并**：由人批准并合并。Agent 不能批准或合并自己的 Pull Request。

Agent 的会话可以在 Agents 页签中查看，过程中可以补充指导而不必停止运行，也可以转到 VS Code 或 CLI 中接手。

## 多 Agent 与并行

主 Agent 可以把工作委派给子代理，子代理各自有独立的上下文窗口，条件允许时并行运行。这种方式适合可以拆分的独立任务；如果任务本身是顺序的，并行带不来收益，还会增加用量。Copilot 的并行与计划能力目前主要在桌面应用与 CLI 中提供。

## 权限与沙箱

- 只有对仓库有写权限的用户能触发云端 Agent 工作。没有写权限时，会话为只读。
- 云端沙箱遵守仓库与组织的防火墙允许列表。
- CLI 的自动批准模式下，Agent 拥有与用户相同的本机文件权限。需要隔离时，应启用本地沙箱。
- “安全命令自动批准”功能由模型审阅权限请求，只批准它判断为安全的命令。它不能替代沙箱或访问限制，模型也可能出错。
- 第三方 Agent（如 Anthropic Claude 与 OpenAI Codex）目前处于公开预览，需要在账户或组织中启用，并遵循同样的 Pull Request 流程。

## 审查与风险

- Agent 的日志不能替代人工审查与测试。生成的代码可能不正确或不够优化，需要按常规代码审查标准检查。
- Copilot 代码审查可以在 Pull Request 上给出意见，并可以把修复建议交给云端 Agent 生成新的 Pull Request。它的审查结果默认不计入必需的批准数。
- 对于会修改生产配置、凭据或基础设施的仓库，应先通过分支保护与规则集限定 Agent 的推送范围。

## 限制

- 云端 Agent 只能在发起任务时指定的仓库中修改代码，并且只支持 GitHub 托管的仓库。
- 部分 IDE、CLI 与第三方 Agent 的能力仍处于预览，或只在特定版本中可用。
- 工具权限的控制在云端会话中不可用，需要通过仓库与组织策略来约束。

## 相关页面

确定 Agent 的使用范围后，按治理要求设定策略，并通过试点验证效果。

- [GitHub Copilot 概览与能力体系](https://docs.lunalight.top/article/copilot-overview-capabilities)：Agent 在各入口中的定位。
- [GitHub Copilot 定制与扩展](https://docs.lunalight.top/article/copilot-customization-extensions)：指令、Skills 与 MCP 如何影响 Agent 的行为。
- [GitHub Copilot 企业部署与治理](https://docs.lunalight.top/article/copilot-enterprise-deployment-governance)：云端 Agent 的策略、规则集与审计。

## 参考来源

- [About GitHub Copilot agents - GitHub Docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents)：说明 Agent 的定义、各运行位置与委派方式。
- [Delegating and parallelizing work with agents - GitHub Docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/delegating-and-parallelizing-work-with-agents)：说明主 Agent 与子代理的分工、并行条件与用量影响。
- [Agent management - GitHub Docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/agent-management)：说明会话的查看、指导、接管与自动化方式。
- [About Copilot integrations - GitHub Docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/about-copilot-integrations)：说明从团队协作工具中触发云端 Agent 的方式。
- [GitHub Copilot code review - GitHub Docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)：说明代码审查的触发方式、产出与批准规则。
- [Third-party coding agents - GitHub Docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents)：说明第三方 Agent 的启用方式与预览状态。
- [Allowing safe commands to run without manual approval - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/allowing-safe-commands)：说明安全命令自动批准的规则与局限。
- [Risks and mitigations for GitHub Copilot cloud agent - GitHub Docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations)：说明云端 Agent 的触发权限、分支范围与防护措施。
