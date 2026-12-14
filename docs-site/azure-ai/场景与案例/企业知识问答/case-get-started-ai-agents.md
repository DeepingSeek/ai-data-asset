---
title: get-started-with-ai-agents：文件问答智能体的实现案例
slug: case-get-started-ai-agents
category: 场景与案例 > 企业知识问答
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: casebook
volatility: high
sources:
  - https://github.com/Azure-Samples/get-started-with-ai-agents
read_scope: 正文已读（仓库 README 与两张图，即架构图和界面截图，经网页摘要与图片读取；未打开 Local Development Guide，未运行 azd up，未读取代码）
---

# get-started-with-ai-agents：文件问答智能体的实现案例

get-started-with-ai-agents 是 Azure-Samples 中的文件问答智能体模板。Web 聊天应用部署在 Azure Container Apps，智能体运行在 Microsoft Foundry Agent Service 上，依据用户上传的文件回答问题，并标注引用来源。它与 [azure-search-openai-demo 案例](https://docs.lunalight.top/article/case-azure-search-rag-demo) 解决的是相近的问题，区别在于检索与编排放在 Foundry 智能体中。本案例说明它的场景、条件与组成，供想把智能体运行时与 Azure 托管服务结合的团队参考。

## 解决的典型问题

- 上传文件后，智能体如何完成检索与回答？见“方案”。
- 部署前需要哪些资源与权限？见“条件”。
- 模板能否直接用于生产？见“限制”。

## 场景

示例场景（非真实客户）：员工上传产品资料或制度文件，在聊天界面中提问，并查看回答所引用的文件。界面截图中，智能体列出 Contoso 的产品清单，并在条目后标注来源文件名，例如 `product_info_1.md`。

## 条件

| 条件 | 说明 |
| --- | --- |
| Azure 订阅与权限 | 需要订阅中的 RBAC 权限，并有目标区域的模型配额。README 将这两项列为部署的前提 |
| Foundry 项目与模型 | Microsoft Foundry 项目，以及模板默认配置的聊天模型部署。具体模型以模板配置为准 |
| 托管与存储 | Azure Container Apps、存放待索引文件的 Storage 账户（`documents` Blob 容器），以及 Azure Container Registry |
| 可选服务 | Azure AI Search、Application Insights 与 Log Analytics 工作区 |
| 开发环境 | GitHub Codespaces 或 Dev Container。本地开发参阅仓库中的 Local Development Guide |

## 方案

### 组成与数据流

1. 浏览器把问题发送到 Container App 中的前端与后端。
2. 后端通过托管标识访问 Foundry 项目，把输入交给智能体，并将回答流式返回浏览器。
3. 上传的文件保存在 Storage 的 Blob 容器中。检索基于上传的文件，README 说明可使用 Foundry 的文件搜索，也可使用 Azure AI Search。架构图中，Azure AI Search 与 Blob 存储之间标有索引与查询的关系，Foundry Agent Service 旁标有 Vector Store。
4. Application Insights 接收前端与智能体的追踪数据，Log Analytics 工作区保存日志，便于排查与调优。

![架构图（来源：get-started-with-ai-agents 仓库 README）](https://raw.githubusercontent.com/Azure-Samples/get-started-with-ai-agents/main/docs/images/architecture.png)

![Web 聊天界面截图（来源：get-started-with-ai-agents 仓库 README）](https://raw.githubusercontent.com/Azure-Samples/get-started-with-ai-agents/main/docs/images/webapp_screenshot.png)

### 运行路径

1. 在 Codespaces 或 Dev Container 中打开项目，执行 `azd up`，选择订阅与区域。完成后输出 Web 应用地址。
2. 或在 Copilot CLI 终端中运行 `copilot`，输入 `/up`，按引导完成权限与模型配额检查、部署和健康检查。`/up` 只在 Copilot CLI 终端中可用，VS Code 的 Copilot Chat 窗口中不可用。
3. 不再使用时执行 `azd down`，或在门户中删除资源组，避免持续计费。

完整步骤以 README 与仓库中的指南为准。

### 安全要点

- 模板使用托管标识完成本地开发与部署。
- README 建议开启 GitHub 的密钥扫描。
- 上线前可考虑 Microsoft Defender for Cloud、防火墙，以及为 Container App 配置虚拟网络。

## 结果

本案例交付的是一个可部署的文件问答智能体模板，包括文件上传与索引、智能体检索与回答、带引用的聊天界面，以及追踪与监控。仓库没有提供回答质量、耗时或成本数据，本案例也不写这些数字。

与 [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant) 的选型对照：本模板把检索放在 Foundry 智能体中，适合需要智能体运行时、追踪与 Azure 托管资源的场景。若团队更需要自定义的检索管线，可对照 [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture) 与 azure-search-openai-demo 案例。

## 限制

- README 明确说明，未增加安全功能前不应直接用于生产。模板展示的是 Azure 服务的组合方式。
- 示例数据为虚构的产品资料。免责声明列出医疗、金融与高风险场景的使用限制，并提到出口法规与 Microsoft 产品条款。
- README 没有给出完整的前置清单，部署前需对照本地开发指南与模板配置。
- README 摘要中未给出许可证名称，使用前以仓库的许可证文件为准。
- 本案例依据 README 与两张图整理，未包含对代码与运行结果的检验。

## 相关页面

- [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：场景与方案选型。
- [azure-search-openai-demo：RAG 聊天应用的实现案例](https://docs.lunalight.top/article/case-azure-search-rag-demo)：检索放在应用层的对照实现。
- [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：智能体的基础创建与调用步骤。
- [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)：官方快速入门，部署托管智能体的步骤。
- [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)：智能体调用检索工具的方式。
- [Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)：上传文件进入提示词时的注入风险。
- [样例仓库导览](https://docs.lunalight.top/article/samples-azureai-samples)：本模板在官方示例集合中的位置。

## 参考来源

- [get-started-with-ai-agents 仓库](https://github.com/Azure-Samples/get-started-with-ai-agents)：应用组成、部署与清理命令、Copilot CLI 的 `/up` 说明、安全要点与免责声明。
