---
title: GitHub Copilot 套餐与工具选型
slug: copilot-plans-tool-selection
category: GitHub Copilot > 产品概览与选型
type: Post
status: Draft
last_synced_at: 2026-12-14
content_role: decision
read_scope: 正文已读
volatility: critical
sources:
  - https://docs.github.com/en/copilot/get-started/plans
  - https://docs.github.com/en/copilot/concepts/models/overview
  - https://docs.github.com/en/copilot/concepts/models/auto-model-selection
  - https://docs.github.com/en/copilot/concepts/models/bring-your-own-key
  - https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing
  - https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing
  - https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/seats-and-billing-cycles
---

# GitHub Copilot 套餐与工具选型

选择 GitHub Copilot 套餐，先看三件事：使用者是个人还是组织，需要的是行内补全与聊天，还是云端 Agent 和集中管理，以及团队是否需要统一控制模型、用量与数据。套餐决定可用的功能、额度与管理方式，而额度与模型范围的变化较快，本页只给选型思路，具体价格、额度和模型清单以套餐页为准。适合：为个人、小团队或整个组织选择 Copilot 方案的负责人。

## 解决的典型问题

- 个人开发者与组织成员的方案有什么区别？参见“方案分类与选择”。
- 需要选择具体模型，还是交给 Auto？参见“模型选择方式”。
- 计费按什么单位发生，怎样控制超额？参见“计费与用量控制”。

## 方案分类与选择

| 使用方式 | 典型对象 | 选择要点 |
| --- | --- | --- |
| 个人方案 | 个人开发者、学习者，以及符合条件的教师与开源维护者 | 个人付费。档位主要区别在可用额度与高级模型；部分身份有专门条件，以套餐页为准 |
| 组织方案（Business） | 按席位管理成员的团队 | 组织付费，集中管理成员与策略，组织内共享额度 |
| 企业方案（Enterprise） | 使用 GitHub Enterprise Cloud 的企业 | 在组织方案之上提供企业级策略、预算与审计能力 |
| 仅访问（access）方案 | 已有 GitHub Enterprise Cloud 授权、只需访问 Copilot 的成员 | 无包含额度，首次使用起按量计费 |

GitHub Enterprise Server 目前不能使用 Copilot，这类环境需要另行规划。

## 选型判断

- **只需要行内补全和聊天**：个人方案已能满足，先用一段时间观察用量。
- **需要云端 Agent 与 Pull Request 流程**：确认所选方案与客户端都支持这些功能，并检查组织是否已启用相应策略。
- **团队需要统一的模型、MCP 与插件策略**：选择组织或企业方案，由管理员在策略中设定。
- **需要审计日志、预算上限与成本中心**：选择企业方案，或组织方案加组织预算。
- **需要接入自有模型**：自带密钥（BYOK）目前在企业与组织配置中处于公开预览，并受策略控制，是否启用需要先确认。

## 模型选择方式

用户通常可以在支持的界面中选择具体模型，也可以选择 Auto，由 Copilot 按任务的复杂度与当前可用性挑选模型。Auto 下的用量仍按实际所用的模型计费，付费方案在部分场景有模型费用折扣。不同模型的速度与推理能力各有侧重，同一模型在不同 IDE 中的可用性也可能不同。

## 计费与用量控制

- 个人与组织的高级用量以 AI credits 计量。代码补全与下一编辑建议（next edit suggestions）不按 credits 计费。
- 组织和企业的额度可以在成员之间共享，额度不结转到下一个月。
- 预算分为用户、成本中心、组织与企业等层级。用户级预算始终硬性停止，其他层级需要启用“超出预算时停止用量”才会停止。
- 席位按周期末的使用者计算。移除成员后，计费持续到本周期结束。

计费细节与成本评估方法放在 [GitHub Copilot 成本与使用评估](copilot-cost-usage-evaluation.md)。

## 工具比较维度

与其他 AI 编程工具比较时，按以下维度逐项核对，不要只比较价格：

| 维度 | 需要问的问题 |
| --- | --- |
| 集成位置 | 工具在哪里运行：IDE、终端、代码托管平台，还是桌面应用 |
| 代理能力 | 是否支持多步任务、云端执行、Pull Request 交付与人工审查 |
| 数据与策略控制 | 管理员能否统一设置策略、排除敏感文件、审计使用情况 |
| 模型可选性 | 能否指定模型，是否支持自带模型，模型可用性如何随套餐变化 |
| 计费单位 | 按席位、按用量，还是两者结合；超额如何处理 |
| 管理方式 | 个人、团队与企业之间的管理边界在哪里 |

## 限制

- 套餐、额度与模型范围变化较快。在采购或推广前，需要打开套餐页核对当前内容。
- 不同客户端对功能的支持不同，套餐能力与客户端能力需要分别确认。
- 本页不写价格与额度数字。

## 相关页面

选定方案后，按团队规模进入下面的页面。

- [GitHub Copilot 概览与能力体系](https://docs.lunalight.top/article/copilot-overview-capabilities)：各入口与工作模式的整体说明。
- [GitHub Copilot 成本与使用评估](https://docs.lunalight.top/article/copilot-cost-usage-evaluation)：计费维度、用量指标与试点验收方法。
- [GitHub Copilot 企业部署与治理](https://docs.lunalight.top/article/copilot-enterprise-deployment-governance)：组织与企业层面的策略和权限。

## 参考来源

- [Plans for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/get-started/plans)：列出各类方案的适用对象与差异方向。
- [Models in GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/concepts/models/overview)：说明模型选择的基本方式与可用性限制。
- [About GitHub Copilot auto model selection - GitHub Docs](https://docs.github.com/en/copilot/concepts/models/auto-model-selection)：说明 Auto 的工作方式、计费规则与可用范围。
- [Bring your own key for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/concepts/models/bring-your-own-key)：说明自带模型的两种形式与预览状态。
- [Usage-based billing for individuals - GitHub Docs](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing)：说明个人用户的 AI credits 与超额规则。
- [Usage-based billing for organizations and enterprises - GitHub Docs](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)：说明组织与企业的额度共享与计费方式。
- [Seats and billing cycles for organizations and enterprises - GitHub Docs](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/seats-and-billing-cycles)：说明席位分配与周期计费规则。
