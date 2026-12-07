---
title: Azure AI 项目常用门户与工具
slug: azure-ai-portals-and-tools
category: MVP 实验室与资源 > 官方与社区入口
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: reference-card
volatility: medium
sources:
  - https://ai.azure.com/
  - https://portal.azure.com
  - https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request
  - https://learn.microsoft.com/en-us/cli/azure/
  - https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/overview
read_scope: 正文已读
---

# Azure AI 项目常用门户与工具

按任务选择门户或命令行工具：Foundry 用于模型部署与配额查询，Azure 门户用于资源、订阅和支持请求，`az` 与 `azd` 用于脚本化管理和模板部署。

## 工具总表

在 Azure 门户提交支持请求需要订阅上的相应角色；技术支持请求还需要支持计划。具体角色和支持范围见[如何创建 Azure 支持请求](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request)。

| 工具 | 适合谁 | 典型场景 | 坑点 |
| --- | --- | --- | --- |
| [Foundry 门户](https://ai.azure.com/) | 开发、架构师、实施 | 部署模型，查看订阅在各区域的配额 | 部署前需同时确认配额与区域，入口见 [模型、区域与配额入口](https://docs.lunalight.top/article/azure-ai-models-region-quota-pricing-entries) |
| [Azure 门户](https://portal.azure.com) | 运维、实施、订阅管理员 | 查看资源、Service Health、支持请求、角色分配 | 资源级排查与订阅管理；创建支持请求需要订阅上的相应角色 |
| [Azure CLI（`az`）](https://learn.microsoft.com/en-us/cli/azure/) | 运维、平台团队 | 用交互式命令或脚本管理 Azure 资源 | 适合批量与自动化操作 |
| [Azure Developer CLI（`azd`）](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/overview) | 开发者 | 按模板预配并部署应用资源（如 `azd up`） | 部署可能产生 Azure 费用；按模板说明清理创建的资源 |
| 支持请求（站内） | 实施、运维 | 提交技术问题或配额调整 | 技术支持需要支持计划；选错服务或订阅会延迟处理。流程见 [排障工具链](https://docs.lunalight.top/article/azure-ai-troubleshooting-toolchain) |
| 监控与追踪（站内） | 开发、运维 | 查看监控与追踪的配置说明 | 见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) |

## 其他入口

- 服务状态与提问渠道：见 [检索、状态与提问渠道](https://docs.lunalight.top/article/azure-ai-official-search-entries)。
- 模型、区域与配额：见 [模型、区域与配额入口](https://docs.lunalight.top/article/azure-ai-models-region-quota-pricing-entries)。
- 样例仓库与 SDK：见 [开源项目索引](https://docs.lunalight.top/article/samples-open-source-index)，选一个与场景接近的样例，按其 README 操作。
- 成本估算方法：见 [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)。

## 限制

- 门户名称、菜单路径和界面随版本变化，本表只列用途。

## 参考来源

- [Foundry 门户](https://ai.azure.com/)：部署模型与订阅配额页的入口。
- [如何创建 Azure 支持请求](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request)：门户地址、支持计划与支持请求入口。
- [Azure CLI 文档](https://learn.microsoft.com/en-us/cli/azure/)：`az` 命令的官方文档首页。
- [Azure Developer CLI 概述](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/overview)：`azd` 的预配与部署流程；资源清理按所用模板说明操作。
