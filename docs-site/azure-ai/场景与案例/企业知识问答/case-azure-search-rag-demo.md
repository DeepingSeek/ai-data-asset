---
title: azure-search-openai-demo：RAG 聊天应用的实现案例
slug: case-azure-search-rag-demo
category: 场景与案例 > 企业知识问答
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: casebook
volatility: high
sources:
  - https://github.com/Azure-Samples/azure-search-openai-demo
read_scope: 正文已读（仓库 README 与架构图，经网页摘要与图片读取；未运行 azd up，未打开 productionizing 指南与代码）
---

# azure-search-openai-demo：RAG 聊天应用的实现案例

azure-search-openai-demo 是 Azure-Samples 中的 RAG 聊天应用参考实现。它把文档放入 Azure AI Search 建立索引，再由 Azure OpenAI 基于检索到的内容生成带引用的回答。本案例说明它的场景、条件与组成，并指出哪些部分可以直接参考，哪些部分需要另行加固。

## 解决的典型问题

- 企业知识问答的最小组成是什么？见“方案”。
- 部署前需要哪些权限与资源？见“条件”。
- 样例能否直接用于生产？见“限制”。

## 场景

示例场景（非真实客户）：员工想查询公司福利、内部政策和岗位职责。仓库附带的示例数据描述一家虚构公司 Zava 的上述内容，可以在不接触真实数据的情况下验证链路。

## 条件

| 条件 | 说明 |
| --- | --- |
| Azure 订阅与权限 | 需要能写入角色分配的权限，例如 Owner、User Access Administrator 或 Role Based Access Control Administrator。订阅级部署权限不足时，可改为部署到已有资源组 |
| 模型与检索服务 | Azure OpenAI 中的聊天模型部署，以及 Azure AI Search |
| 托管方式 | 默认部署到 Azure Container Apps，也可选 Azure App Service。基础设施定义在仓库的 `infra` 目录中 |
| 本地工具 | Azure Developer CLI、Python、Node.js、Git；Windows 另需 PowerShell。版本要求以 README 为准 |
| 费用 | README 提示 AI Search 等资源会立即计费，使用后需删除 |

## 方案

### 组成

- 前端：浏览器中的聊天界面，提供设置面板。
- 后端：`app` 目录中的 Python 服务，负责编排检索与模型调用。
- Azure AI Search：索引 `data` 目录中的文档，如 PDF，并在提问时返回相关内容。
- Azure OpenAI：接收提示词与检索到的内容，生成带引用的回答。

![RAG 应用组件图（来源：azure-search-openai-demo 仓库 README）](https://raw.githubusercontent.com/Azure-Samples/azure-search-openai-demo/main/docs/images/appcomponents.png)

### 数据流

- 部署时运行 `azd up`，创建资源并把 `data` 目录中的文档索引到 Azure AI Search。
- 提问时，应用检索相关内容，连同问题交给模型，返回回答与引用。
- 界面支持多轮对话，并可展示检索的思考过程与引用来源。

### 运行路径摘要

1. 用 `azd init` 获取模板，或在 Codespaces、Dev Container 中打开。
2. 依次执行 `azd auth login` 与 `azd env new`。
3. 执行 `azd up` 部署，完成后打开输出的访问地址。
4. 代码改动用 `azd deploy` 发布，基础设施改动用 `azd up`。
5. 不再使用时执行 `azd down`，并确认删除资源。

完整步骤以 README 与官方教程为准，本页只列出关键命令。

### 可选功能

README 列出的可选功能包括语音输入与输出、用 Cosmos DB 保存对话历史、用 Microsoft Entra 做登录与访问控制、用 AI Vision 与 Content Understanding 处理多模态内容，以及用 Application Insights 做追踪。

## 结果

本案例交付的是一条可部署的参考链路：文档入库、检索、生成回答、展示引用，以及删除资源的清理流程。仓库没有提供准确率、耗时或成本数据，本案例也不写这些数字。

与站内 [SimpleChat 企业知识问答实现案例](https://docs.lunalight.top/article/case-simplechat-knowledge-assistant) 对照，可以比较两种实现在组件选择与部署方式上的差异。

## 限制

- README 说明应用不经加固不适合直接用于生产。加固要点参阅仓库中的 productionizing 指南。
- 示例数据是虚构公司的材料，README 对 PDF 文档声明仅供演示并保留权利。
- 本案例依据 README 与架构图整理，未运行 `azd up`，也未核对代码与依赖。
- README 未列出许可证，使用前以仓库的许可证文件为准。

## 相关页面

- [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：场景与方案选型。
- [SimpleChat 企业知识问答实现案例](https://docs.lunalight.top/article/case-simplechat-knowledge-assistant)：另一种实现的对照。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：组件与数据流的通用说明。
- [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)：上线前评估检索与回答质量的指标。
- [样例仓库导览](https://docs.lunalight.top/article/samples-azureai-samples)：本样例在官方示例集合中的位置。

## 参考来源

- [azure-search-openai-demo 仓库](https://github.com/Azure-Samples/azure-search-openai-demo)：RAG 组成、部署与清理命令、可选功能与生产前的限制说明。
