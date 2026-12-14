---
title: foundry-samples：Foundry 官方文档示例总库
slug: samples-foundry-samples
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-09
content_role: reference-card
volatility: high
sources:
  - https://github.com/microsoft-foundry/foundry-samples
  - https://github.com/microsoft-foundry/foundry-samples/blob/main/CONTRIBUTING.md
read_scope: 正文已读（仓库 README 全文与顶层目录、samples 与 samples-classic 的子目录列表；各语言目录内的示例未逐个打开）
---

# foundry-samples：Foundry 官方文档示例总库

foundry-samples 是 Microsoft Foundry 官方文档示例代码的顶层仓库，收录端到端的 notebook 与示例代码，也收录常见开发任务的小段代码。

## 解决的典型问题

- 想找某种语言的 Foundry 示例，应进入哪个目录？见“目录结构”。
- 示例能否直接运行，运行前要确认什么？见“运行与验证”。
- 发现问题或想贡献示例，流程是什么？见“反馈与贡献”。

## 目录结构

| 目录 | 内容 |
| --- | --- |
| `samples` | 按语言组织的示例，子目录包括 REST、cli、cpp、csharp、java、javascript、python、rust 与 typescript |
| `samples-classic` | 经典示例，子目录按语言划分，包括 csharp、data、java、javascript、python 与 typescript |
| `infrastructure`、`migration`、`samples-mistral` 等 | 基础设施模板、迁移与其他专题，内容以各目录为准 |

同一主题可能在多个语言目录中都有示例。选择时先看目录名，再进入该目录的 README 确认前置条件。

## 运行与验证

- 每个示例在自己的目录中说明安装、构建与运行步骤，运行前先读该示例的说明。
- 拉取请求会运行不需要凭据的策略检查。托管智能体、提示词智能体与 Bicep 示例还会经过 Azure DevOps 的示例流水线验证。
- 示例会调用 Azure 资源，可能产生费用。运行后按示例说明清理资源。

## 样例方向与站内页面

| 样例方向 | 对照的站内页面 |
| --- | --- |
| 提示词智能体 | [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent) |
| 托管智能体部署 | [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent) |
| Bicep 与基础设施 | [用 IaC 创建 Foundry 资源](https://docs.lunalight.top/article/foundry-create-resource-iac) |
| SDK 与项目 | [SDK 与项目](https://docs.lunalight.top/article/foundry-sdk-projects) |

## 反馈与贡献

- 发现问题或有建议，可在仓库中提交 issue。
- Microsoft 内部贡献者若有分支权限，可直接向 main 分支提交拉取请求，由相关功能团队审查与合并。
- 其他贡献者请先阅读仓库的 CONTRIBUTING 说明。

## 限制

- 示例随平台与 SDK 变化。运行前以示例所在目录的当前说明为准。
- 样例用于学习与验证，不构成产品承诺。生产使用前需审查代码并完成安全加固。

## 相关页面

- [Microsoft Foundry 组织示例仓库导览](https://docs.lunalight.top/article/samples-microsoft-foundry-overview)：组织内全部仓库的分组与重点项目。
- [azureai-samples 导览](https://docs.lunalight.top/article/samples-azureai-samples)：Azure-Samples 组织的样例入口。

## 参考来源

- [foundry-samples 仓库](https://github.com/microsoft-foundry/foundry-samples)：顶层说明、示例验证方式与贡献入口。
- [CONTRIBUTING.md](https://github.com/microsoft-foundry/foundry-samples/blob/main/CONTRIBUTING.md)：贡献的环境准备、校验与审查说明。
