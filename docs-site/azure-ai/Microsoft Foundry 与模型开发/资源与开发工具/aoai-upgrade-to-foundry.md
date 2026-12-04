---
title: 从 Azure OpenAI 资源升级到 Foundry
slug: aoai-upgrade-to-foundry
category: Microsoft Foundry 与模型开发 > 资源与开发工具
type: Post
status: Published
last_synced_at: 2026-11-27
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai-auto
read_scope: 正文已读
---

# 从 Azure OpenAI 资源升级到 Foundry

升级会把现有的 Azure OpenAI 资源变成 Foundry 资源。资源名称、标签、网络与身份配置、API 端点和密钥、自定义域名，以及既有状态都保持不变。升级后，资源还能使用更大的模型目录、Agent 服务和 Foundry Tools。

## 适用场景

- 希望在同一个端点下使用更多模型，包括其他提供方的模型。
- 需要 Agent 服务、Foundry Tools（Speech、Vision、Language、Content Understanding）或评测功能。
- 不想新建 Foundry 资源、迁移端点，或重新配置网络与身份。

## 前提

| 项目 | 要求 |
| --- | --- |
| Azure 角色 | 订阅或资源组上的 Owner 角色，用于启用托管标识、执行升级，以及为新项目分配角色 |
| 托管标识 | 在 Azure OpenAI 资源的“标识”页面中，把系统分配的托管标识设为“开启” |
| 私有网络 | 资源已有私有终结点时，不能直接通过 Foundry 门户或 Azure 门户升级。先删除私有终结点，升级后再重建；或改用 Bicep 或 Terraform 升级 |
| 区域 | 模型和功能的可用性因区域而异。Agent 服务只在部分区域可用 |

## 升级步骤

若微软已为资源安排自动升级，见 [管理自动升级](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai-auto)。以下是手动升级的步骤。

1. 确认托管标识已启用。
2. 选择一种升级入口：
   - **Foundry（classic）门户**：先关闭“New Foundry”开关。在资源概览页找到横幅“Want to try the latest industry models and Agents?”，选择 Get started，输入第一个项目名称后确认。
   - **Azure 门户**：在资源概览页找到同一横幅，确认升级。
   - **Bicep 或 ARM 模板**：把 kind 从 OpenAI 改为 AIServices，把 allowProjectManagement 设为 true，并配置托管标识，然后以 patch 方式对当前资源部署。有自定义安全配置时，官方建议用模板。
   - **Terraform**：使用 AzAPI 或 AzureRM 提供程序。使用 AzureRM 时，需选择官方页面指定的最低版本，才能完成非破坏性更新。
3. 升级完成后，项目概览页同时显示原 Azure OpenAI 端点和新的 Foundry 端点。
4. 使用私有网络时，为相关域名配置 DNS，并重建私有终结点（见下文“限制”）。

![升级入口示意（来源：Upgrade Azure OpenAI to Microsoft Foundry）](https://learn.microsoft.com/en-us/azure/foundry/media/upgrade-azure-openai/azure-portal-upgrade.png)

![图：从 Azure OpenAI 资源升级到 Foundry 的步骤，含私有终结点分支（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/aoai-upgrade-to-foundry-01.png)

## 升级期间与升级后的 API

升级是可选操作，升级后可以回滚。官方页面没有描述升级期间的中断窗口或停机时长。

官方页面明确的是：升级前后两种资源类型都是正式版并受支持；资源名称、API 端点、API 密钥、自定义域名和既有状态保持不变。因此，应用侧的端点和密钥配置通常不需要修改。

升级是对资源的管理面写操作，官方没有给出中断保证。建议按下面的顺序执行：

- 先在测试资源上完整升级一次，并跑通关键调用，如批处理、微调任务和 Responses 调用。
- 在变更窗口内升级生产资源，并提前准备回滚步骤。
- 使用私有终结点的资源，升级后必须重建终结点，才能为 services.ai.azure.com 与 cognitiveservices 创建对应的 IP 配置。这一步应纳入变更窗口。

## 验证

| 检查项 | 预期结果 |
| --- | --- |
| 资源类型 | 门户中显示为 Foundry（升级前为 Azure OpenAI） |
| 端点与密钥 | 与升级前一致 |
| 既有状态 | 微调任务、批处理、已存储的 completions 等保留 |
| 项目 | 出现默认项目，升级前的工作内容可以访问 |
| 属性 | 只读属性 previousKind 为 OpenAI，表示该资源曾升级 |

## 升级前后的对比

| 能力 | Azure OpenAI | Foundry |
| --- | --- | --- |
| 模型来源 | 仅 Azure OpenAI 模型 | Azure OpenAI 模型，以及其他提供方的模型（包括 Marketplace 销售的合作伙伴与社区模型） |
| Azure OpenAI API（批处理、已存储的 completions、微调、评测等） | 可用 | 可用 |
| Agent 服务 | 不可用 | 可用（区域受限） |
| Foundry Tools（Speech、Vision、Language、Content Understanding） | 不可用 | 可用 |
| Foundry API | 不可用 | 可用 |

以下内容保持不变：资源名称、标签、网络配置、访问与身份配置、API 端点和密钥、自定义域名，以及既有状态。

## 权限与治理

- 拥有 Cognitive Services User 角色的用户，升级后可以访问全部 Foundry 功能。只拥有 Cognitive Services OpenAI User 角色的用户，仍只能访问 OpenAI 功能。
- 含通配符的角色分配，或未限定资源类型的策略，升级后可能让用户意外获得 Foundry 功能。升级前应审查。
- 要分阶段开放非 OpenAI 功能，先更新 RBAC 角色分配、Azure Policy 和自定义角色，再升级。
- Foundry 角色近期更名，门户中可能仍显示旧名称（如 Azure AI Owner）。角色 ID 和核心权限未变。

## 费用

升级后，既有 Azure OpenAI 功能的费用与使用模式保持不变。新增功能（更大的模型目录、Agent 服务、评测等）按各自的计费方式收费，可用 Azure 定价计算器估算。

## 回滚

1. 先删除项目、连接（Connections），以及非 Azure OpenAI 的模型部署。
2. 通过以下任一方式回滚：Foundry（classic）门户 Management Center 中的回滚选项；Azure 门户资源概览页的“rollback upgrade”；或把模板中的 kind 改回 OpenAI。

- 用模板回滚时，官方示例需要同时把 `publicNetworkAccess` 设为 Enabled，否则部署失败。
- 用 Terraform 回滚时，把 kind 改回 OpenAI，并把 `allowProjectManagement` 设为 False。

## 排错

| 现象 | 处理 |
| --- | --- |
| 当前用户没有账户或写权限 | 获取管理级 Azure RBAC 角色，如 Owner、Contributor 或 Azure AI Administrator |
| 未启用托管标识 | 通过模板或 Azure 门户启用 |
| 有 Owner 或 Contributor 角色，仍无法创建 Agent | Agent 等开发操作需要数据面角色，如 Foundry User、Foundry Project Manager 或 Foundry Owner。Owner 和 Contributor 只覆盖管理面 |
| Azure Policy 冲突 | 查看策略违规详情，改用 Bicep 等模板方式升级。智能体的网络配置可能只能通过模板设置 |
| 回滚时超出订阅在该区域的 Azure OpenAI 资源数上限 | 删除或升级其他 Azure OpenAI 资源后重试 |
| 升级时超出订阅在该区域的 AIServices 资源数上限 | 删除不再使用的 Foundry 资源后重试 |
| 私有网络无法访问 | 按下文“限制”中的 DNS 与私有终结点要求检查 |

## 限制

- 不支持配置 Weights & Biases。
- 私有网络需要额外配置 DNS，并确保三个域名均可解析：`{自定义域名}.openai.azure.com`、`{自定义域名}.services.ai.azure.com`、`{自定义域名}.cognitiveservices.azure.com`。升级后需重建私有终结点。
- 模型和功能的区域差异较大，升级前应在目标区域核对。
- 门户入口名称与菜单位置可能随 Foundry 门户改版而变化，以官方页面为准。

## 参考来源

- [从 Azure OpenAI 资源升级到 Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai)：升级前提、四种升级入口、升级前后对比、私有网络、回滚、权限与费用说明。
- [管理自动升级](https://learn.microsoft.com/en-us/azure/foundry/how-to/upgrade-azure-openai-auto)：自动升级的管理方式。
