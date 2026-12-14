---
title: agent-optimization-workshop：观测、评测与优化托管智能体
slug: samples-agent-optimization-workshop
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-09
content_role: runbook
volatility: high
sources:
  - https://github.com/microsoft-foundry/agent-optimization-workshop
read_scope: 正文已读（README 的概述、循环图、三阶段结构、基础与核心实验列表、扩展实验列表与准备步骤）；各实验页的逐步操作未逐个打开
---

# agent-optimization-workshop：观测、评测与优化托管智能体

这个研讨会以虚构的 Contoso Travel Concierge 多智能体场景为例，带读者走完智能体的运维循环：规划、构建、评测、部署、监控与优化。实验覆盖提示词智能体与托管智能体，并依次使用观测、评测、优化与监控工具。

## 解决的典型问题

- 智能体上线后，怎样持续保持质量与成本？见“运维循环”。
- 每个实验对应循环中的哪个环节？见“实验安排”。
- 开始前需要准备什么？见“准备”。

## 运维循环

研讨会的核心是下面的循环。每个实验只练习其中一个环节。

- 规划 → 构建 → 评测 → 部署 → 监控 → 优化 → 回到评测
- 监控还会进入保护环节，包括红队测试，结果回到评测

智能体的行为有不确定性，因此要以端到端的观测作为基础。先用评测衡量质量、性能与安全，再用追踪（日志）定位问题、了解成本与延迟，最后在生产环境中长期观测。

![图：智能体运维循环，规划、构建、评测、部署、监控与优化，监控后经安全检查回到评测](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/agent-optimization-workshop-01.png)

## 实验安排

研讨会分为三个阶段。

| 阶段 | 内容 | 建议时长 |
| --- | --- | --- |
| 基础 | 用 azd 或门户创建 Foundry 资源，部署模型，创建提示词智能体，部署托管智能体，端到端验证 | 约 75 分钟 |
| 核心实验 | 在提示词智能体上完成观测、评测、优化与监控，最后把循环应用到托管智能体 | 约 90 分钟 |
| 扩展实验 | 针对单个问题的深入练习，可按任意顺序完成 | 每个约 20 至 30 分钟 |

**基础阶段**按顺序完成，建立一个可以验证通过的基线。基础阶段中的 Lab 01 与 Lab 02 分别使用 azd 与门户创建资源，二选一即可。

**核心实验**按顺序完成：

| 实验 | 内容 | 循环环节 |
| --- | --- | --- |
| 0 | 概览 | 规划 |
| 1 | 在门户中观测追踪 | 监控 |
| 2 | 评测提示词智能体 | 评测 |
| 3 | 用 Foundry 技能与 Copilot 优化 | 优化 |
| 4 | 监控并追踪结果 | 监控 |
| 5 | 把循环应用到托管智能体 | 优化 |

**扩展实验**包括：排查失败的追踪、红队测试、持续评测，以及从真实追踪生成数据集。

## 准备

- 仓库提供开发容器，可以在 GitHub Codespaces 或本机 Docker 中打开，依赖与环境变量会自动准备。
- 本机手动准备时，需要 Python、Azure CLI、Azure Developer CLI、GitHub Copilot CLI 与 GitHub CLI。版本要求见仓库的准备说明。
- 仓库中有一个辅助学习的智能体（实验性），它会引导下一步，但不替读者完成操作。

## 操作顺序

1. 按基础阶段的顺序完成实验，直到端到端验证通过。
2. 按核心实验的顺序完成 0 至 5，每个实验只练一个环节。
3. 根据需要选择扩展实验。

## 验证与排错

- 每个实验末尾的验证步骤是判断进度的依据，未通过时不要进入下一个实验。
- 门户中找不到追踪：先确认智能体已被调用，再检查追踪是否已经写入。扩展实验中的排查练习可以作为参考。
- 评测分数异常：先检查评测数据集是否与智能体的场景一致。

## 对照的站内页面

| 环节 | 站内页面 |
| --- | --- |
| 观测 | [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)、[追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) |
| 评测 | [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)、[评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)、[上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) |
| 红队测试 | [红队测试](https://docs.lunalight.top/article/eval-red-teaming) |
| 托管智能体部署 | [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent) |

## 限制

- Contoso Travel Concierge 是虚构的企业场景，仅用于学习。
- 仓库在持续更新，实验界面与步骤会变化。以仓库当前的实验说明为准。
- 实验中的评测分数与成本数据，不代表生产环境的表现。

## 相关页面

- [Microsoft Foundry 组织示例仓库导览](https://docs.lunalight.top/article/samples-microsoft-foundry-overview)：组织内全部仓库的分组。
- [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response)：生产事件发生后的处理流程。

## 参考来源

- [agent-optimization-workshop 仓库](https://github.com/microsoft-foundry/agent-optimization-workshop)：研讨会的概述、循环说明、实验列表与准备步骤。
