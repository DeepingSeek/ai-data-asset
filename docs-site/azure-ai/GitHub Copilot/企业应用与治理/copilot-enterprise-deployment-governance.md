---
title: GitHub Copilot 企业部署与治理
slug: copilot-enterprise-deployment-governance
category: GitHub Copilot > 企业应用与治理
type: Post
status: Published
last_synced_at: 2026-12-14
content_role: decision
read_scope: 正文已读
volatility: medium
sources:
  - https://docs.github.com/en/copilot/concepts/enterprise/governance-controls
  - https://docs.github.com/en/copilot/concepts/enterprise/policies
  - https://docs.github.com/en/copilot/concepts/enterprise/mcp-management
  - https://docs.github.com/en/copilot/concepts/enterprise/opentelemetry
  - https://docs.github.com/en/copilot/get-started/enterprise-ai-governance
  - https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion
  - https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/session-data
  - https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations
---

# GitHub Copilot 企业部署与治理

企业推广 GitHub Copilot 时，要决定三件事：哪些策略由企业统一设定，哪些交给组织或团队决定；哪些内容不能被 Copilot 读取或引用；哪些活动需要留痕、可审计。Copilot 的策略按层级下发，托管设置通过 JSON 文件或设备管理（MDM）推送到用户机器上。适合：负责推广、安全与合规的平台团队和管理员。

## 解决的典型问题

- 策略应该由企业统一设定，还是下放给组织？参见“治理层级”。
- 哪些文件不希望被 Copilot 读取，怎样排除？参见“内容排除与会话数据”。
- MCP 服务器、插件与云端 Agent 如何被限制？参见“Agent 与工具的治理”。

## 治理层级

![图：Copilot 策略按企业、组织、用户逐层设置，并列出同一用户属于多个组织或企业时的冲突规则](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/copilot-enterprise-deployment-governance-01.png)

| 层级 | 可以控制什么 | 说明 |
| --- | --- | --- |
| 企业 | 基础策略、预算、审计、托管客户端设置 | 策略先在企业层设定，也可以选择让组织自行决定 |
| 组织 | 组织内的策略与成员设置 | 同一企业下有多个组织时，通常采用限制较少的策略，但有例外；不同企业的策略冲突时，通常采用限制最多的策略 |
| 团队 | 部分模型与功能设置 | 可对团队下发差异化设置，但并非所有策略都支持团队级 |
| 用户 | 个人策略，不能与企业或组织策略冲突 | 个人设置只能在企业和组织允许的范围内调整 |

策略只适用于持有 Copilot 席位的用户。并非所有策略都适用于每个入口，推广前要逐项确认目标入口的支持情况。

## 推广前的准备

推广前，企业需要决定两件事。一是哪些模型、功能与外部工具允许使用，并写成可下发的托管设置。二是是否在网络层阻止个人套餐的使用。Copilot 的端点按套餐（SKU）区分，阻止个人套餐需要同时使用 GitHub 上的企业设置与企业代理或防火墙规则。其余准备工作可参考[在企业中采用 GitHub Copilot](https://docs.github.com/en/copilot/get-started/enterprise-ai-governance)，网络与托管设置的配置方式见[治理控制](https://docs.github.com/en/copilot/concepts/enterprise/governance-controls)。

## 内容排除与会话数据

- 内容排除：仓库管理员、组织所有者或企业所有者可以配置排除规则。被排除文件不会生成行内建议，也不会被 Copilot 代码审查。它不是文件系统的安全边界，不能替代操作系统权限与访问控制。
- 会话数据：同步到云端的本地会话（Copilot CLI 或 GitHub Copilot 应用）默认只有本人可见。GitHub Actions 云端会话默认对能访问仓库的人可见，沙箱云端会话默认不共享。关闭同步不会删除已经上传的副本。

## Agent 与工具的治理

- MCP 服务器：先用策略决定 MCP 能否运行，再用托管设置统一下发允许与禁止的服务器。托管设置可按名称、URL 或启动命令匹配。用户仍可能通过编辑本地配置绕过限制，因此需要结合仓库规则与权限一起使用。
- 云端 Agent：只有对仓库有写权限的用户能触发它工作；它只能推送到单一分支，不能批准或合并 Pull Request；提交会被签名；来自无写权限用户的事件默认忽略。企业可以用规则集约束人类与 Agent 的贡献。
- 插件：组织的托管策略优先于插件中的仓库默认值，成员不能关闭已被要求的插件。

## 可观测性

OpenTelemetry 可以由企业通过托管设置统一开启，托管值优先于本地设置与环境变量。默认输出不包含可直接识别身份的属性、提示词与响应；身份字段和内容类别需要单独开启。提示词、响应与工具输出可能包含源代码和敏感信息，建议只开启业务必需的类别。

## 限制

- 审计日志不覆盖本地客户端的全部活动，Agent 会话的细分记录也有限。
- 不同策略在不同客户端中的支持程度不同，VS Code 本地 Agent 支持的观测设置较少。
- 数据驻留与日志保留期限等内容，以官方页面、合同条款与管理员的实际配置为准。

## 相关页面

先按治理层级确定策略，再对照成本与使用评估的指标检查推广效果。

- [GitHub Copilot 套餐与工具选型](https://docs.lunalight.top/article/copilot-plans-tool-selection)：选择组织或企业方案的判断依据。
- [GitHub Copilot 成本与使用评估](https://docs.lunalight.top/article/copilot-cost-usage-evaluation)：预算、用量与试点验收的方法。
- [GitHub Copilot 定制与扩展](https://docs.lunalight.top/article/copilot-customization-extensions)：需要治理的各类定制内容。

## 参考来源

- [Governance controls for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/concepts/enterprise/governance-controls)：说明企业如何下发托管设置、控制网络端点与审计日志。
- [GitHub Copilot policies for enterprises and organizations - GitHub Docs](https://docs.github.com/en/copilot/concepts/enterprise/policies)：说明策略的层级关系与生效范围。
- [MCP server usage in your company - GitHub Docs](https://docs.github.com/en/copilot/concepts/enterprise/mcp-management)：说明 MCP 服务器的总开关、托管设置与绕过风险。
- [OpenTelemetry for agent monitoring - GitHub Docs](https://docs.github.com/en/copilot/concepts/enterprise/opentelemetry)：说明观测数据的默认内容与可选类别。
- [Adopting GitHub Copilot in your enterprise - GitHub Docs](https://docs.github.com/en/copilot/get-started/enterprise-ai-governance)：说明在企业中推广 Copilot 时的准备工作。
- [Content exclusion for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion)：说明内容排除的配置者、作用范围与局限。
- [About GitHub Copilot session data - GitHub Docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/session-data)：说明本地会话同步到云端的条件与可见范围。
- [Risks and mitigations for GitHub Copilot cloud agent - GitHub Docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations)：说明云端 Agent 的触发权限、分支范围与提交签名等防护措施。
