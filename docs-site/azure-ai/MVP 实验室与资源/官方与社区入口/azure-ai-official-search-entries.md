---
title: 检索、状态与提问渠道
slug: azure-ai-official-search-entries
category: MVP 实验室与资源 > 官方与社区入口
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/search/
  - https://learn.microsoft.com/en-us/answers/questions/
  - https://azure.microsoft.com/en-us/updates/
  - https://azure.status.microsoft/en-us/status
  - https://status.cloud.microsoft/
  - https://learn.microsoft.com/en-us/azure/service-health/overview
  - https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request
  - https://github.com/Azure/azure-sdk-for-python
  - https://github.com/Azure-Samples/azure-search-openai-demo
read_scope: 正文已读
---

# 检索、状态与提问渠道

查资料、看服务状态、提问与反馈，分别有不同的官方入口。先按问题类型选入口，再回到产品页和门户核实结论。

## 检索与发布动态

[Azure Updates](https://azure.microsoft.com/en-us/updates/) 提供按状态筛选产品更新的入口。使用具体功能前，查看对应更新条目和产品文档。

| 入口 | 适合谁 | 使用场景 |
| --- | --- | --- |
| [Microsoft Learn 站内搜索](https://learn.microsoft.com/en-us/search/?terms=Azure%20OpenAI&category=Documentation)（示例：Azure OpenAI，类别为 Documentation） | 所有人 | 查产品文档、API、配额和部署说明 |
| [Learn 站内搜索（Azure AI Search）](https://learn.microsoft.com/en-us/search/?terms=Azure%20AI%20Search&category=Documentation) | RAG 开发和实施团队 | 查索引、向量检索、语义排序和权限过滤 |
| [Learn 站内搜索（Microsoft Foundry）](https://learn.microsoft.com/en-us/search/?terms=Microsoft%20Foundry&category=Documentation) | AI 架构师、售前 | 查 Foundry、Agent Service、模型目录 |
| [Azure Updates](https://azure.microsoft.com/en-us/updates/) | 架构师、售前、产品负责人 | 查产品更新及发布状态 |

## 服务状态

| 入口 | 适合谁 | 使用场景 | 坑点 |
| --- | --- | --- | --- |
| [Azure 状态页](https://azure.status.microsoft/en-us/status) | 运维、实施 | 按区域查看全局服务状态 | 只展示广泛影响的事件 |
| [微软服务运行状况页](https://status.cloud.microsoft/) | 运维、实施 | 查看 Microsoft 服务运行状况 | 按页面显示的服务与事件查看 |
| [Azure Service Health](https://learn.microsoft.com/en-us/azure/service-health/overview)（门户内功能） | 运维、客户负责人 | 查看与自身订阅和区域相关的故障、计划维护和健康通告 | 单个订阅或资源的异常需在这里确认；可配置告警 |

查看服务是否异常时，先看 Azure 状态页与微软服务运行状况页，再到门户的 Service Health 确认影响范围是否包含自己的订阅和区域。

![Azure Service Health 门户的 Service issues 页，可按订阅、区域、服务等筛选影响范围（来源：What is Azure Service Health? - Azure Service Health）](https://learn.microsoft.com/en-us/azure/service-health/media/overview/azure-service-health-portal.png)

## 使用提示

- 搜索产品资料时，同时尝试当前名称和旧名称，例如 Microsoft Foundry、Azure AI Foundry、Azure OpenAI、Cognitive Services。
- 配额、区域和价格需在产品页面和 Azure 门户中确认。Q&A 回答属于社区内容，不能代替官方依据。
- 配额、区域与定价的查询方法见 [模型、区域与配额入口](https://docs.lunalight.top/article/azure-ai-models-region-quota-pricing-entries)。

## 提问渠道

### 怎样提问才有效

- 标题写明产品、现象和错误码，例如“Azure OpenAI 返回 429，RPM 未超限”。
- 说明区域、部署类型、模型版本和 SDK 版本。
- 提供最小复现代码，删除所有密钥、令牌和端点中的敏感部分。
- 写明已经排查过的内容（如状态页、配额页、重试策略），避免重复回答。

### 正式渠道分工

| 需求 | 渠道 |
| --- | --- |
| 确认现象是否普遍，查看他人遇到的类似问题 | [Microsoft Q&A 问题列表](https://learn.microsoft.com/en-us/answers/questions/)、搜索引擎加 `site:learn.microsoft.com/answers` |
| 需要正式处理、留存记录、配额调整或服务异常排查 | 门户内的支持请求（需要订阅上的相应角色，技术支持需要支持计划），流程见 [排障工具链](https://docs.lunalight.top/article/azure-ai-troubleshooting-toolchain) |
| 报告 SDK 缺陷或确认 SDK 行为 | [azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) 仓库的 Issue，提交前先搜索已有 issue |
| 报告样例的运行问题或文档不一致 | 对应样例仓库的 Issue，例如 [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo)；样例通过 GitHub Issues 提供支持，不是 Microsoft 支持 |
| 安全漏洞 | 按对应仓库公布的安全报告渠道处理 |

Q&A 上的回答是社区内容，需对照官方文档确认。页面不对回答的准确性或响应时间作出承诺。

## 限制

- Learn 搜索页的筛选项可能调整，入口链接中的参数仅作示例。
- 本页列出的服务状态入口不保证覆盖每个订阅或资源的情况；需在 Service Health 查看对自身环境的影响。
- 收录范围不含 Discord、微信群等社区渠道，也不含社区博客和个人博客。

## 参考来源

- [Microsoft Learn 站内搜索](https://learn.microsoft.com/en-us/search/)：Microsoft Learn 官方资料检索入口。
- [Microsoft Q&A 问题列表](https://learn.microsoft.com/en-us/answers/questions/)：社区与工程师回答的问题列表和筛选项。
- [Azure Updates](https://azure.microsoft.com/en-us/updates/)：产品更新与发布状态入口；具体状态以更新条目和产品文档为准。
- [Azure 状态页](https://azure.status.microsoft/en-us/status)：按区域划分的全局服务状态。
- [微软服务运行状况页](https://status.cloud.microsoft/)：Microsoft 服务运行状况入口。
- [Azure Service Health 概述](https://learn.microsoft.com/en-us/azure/service-health/overview)：Azure 状态、Service Health 与 Resource Health 的区别。
- [如何创建 Azure 支持请求](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request)：支持计划、权限与支持请求流程。
- [Azure SDK for Python](https://github.com/Azure/azure-sdk-for-python)：SDK 仓库，用于提交 Issue 与确认 SDK 行为。
- [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo)：RAG 样例仓库，用于提交样例相关 Issue。
