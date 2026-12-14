---
title: azureai-samples：Azure AI 官方示例仓库导览
slug: samples-azureai-samples
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
volatility: high
sources:
  - https://github.com/Azure-Samples/azureai-samples
  - https://github.com/Azure-Samples/azureai-samples/tree/main/scenarios
  - https://github.com/Azure/azure-sdk-for-python
  - https://github.com/Azure/azure-sdk-for-net
  - https://github.com/Azure-Samples/azureai-travel-agent-python
  - https://github.com/Azure-Samples/azure-ai-projects-file-search
  - https://github.com/Azure/aistudio-copilot-sample
  - https://github.com/Azure-Samples/contoso-chat
  - https://github.com/Azure-Samples/contoso-creative-writer
  - https://github.com/Azure-Samples/azure-search-openai-demo
  - https://github.com/Azure-Samples/azure-search-openai-javascript
  - https://github.com/Azure-Samples/azure-search-openai-demo-csharp
  - https://github.com/Azure-Samples/azure-search-openai-demo-java
  - https://github.com/Azure-Samples/langchainjs-quickstart-demo
  - https://github.com/Azure-Samples/azure-openai-rag-workshop
  - https://github.com/Azure-Samples/azure-ai-assistant-tool
  - https://github.com/microsoft/chat-copilot
  - https://github.com/openai/openai-cookbook
  - https://github.com/Azure-Samples/serverless-chat-langchainjs
  - https://aka.ms/phi-3cookbook
read_scope: 正文已读（仓库 README 与 scenarios 目录列表，以及三个重点子项目的 README 与架构图，经网页摘要与图片读取；其余外部仓库的 README 未逐个打开，未运行样例；OpenAI Cookbook 的 README 与 examples/azure 目录列表已读取）
---

# azureai-samples：Azure AI 官方示例仓库导览

azureai-samples 是 Azure-Samples 组织下的 Azure AI 示例入口。它一方面在 `scenarios` 目录中收录按主题分组的样例，另一方面在 README 中列出其他官方与社区样例仓库。查找样例时，先按下表找到主题，再进入对应目录或仓库的 README 确认前置条件。

## 解决的典型问题

- 想找智能体、RAG、评测或微调样例，应进入哪个目录？见“scenarios 目录”。
- README 列出的外部仓库分别覆盖哪些语言与服务？见“外部样例仓库”。
- 运行样例前要确认什么？见“运行前的确认项”。
- 近一年仍在更新的子项目有哪些？见“重点子项目”。
- OpenAI 官方的 cookbook 与 Azure 有什么关系？见“OpenAI Cookbook 的定位”。

## 重点子项目

三个子项目来自 README 的外部仓库列表，近一年内仍有提交，并附有架构图。前两个另有详细案例页。

### azure-search-openai-demo：RAG 聊天应用

用于企业文档问答。文档放入 Azure AI Search 建立索引，Azure OpenAI 基于检索结果生成带引用的回答。部署用 `azd up`，清理用 `azd down`。README 提示应用需要加固后才适合生产。

![RAG 应用组件图（来源：azure-search-openai-demo 仓库 README）](https://raw.githubusercontent.com/Azure-Samples/azure-search-openai-demo/main/docs/images/appcomponents.png)

详细说明见 [azure-search-openai-demo：RAG 聊天应用的实现案例](https://docs.lunalight.top/article/case-azure-search-rag-demo)。

### contoso-creative-writer：多智能体写作助手

由研究、产品、写作、编辑四个代理依次完成文章。研究代理使用 Bing Grounding，产品代理查询 Azure AI Search 中的产品索引。提示词由 Prompty 管理，并附带按连贯性、流畅性、相关性与依据性打分的评估脚本。

![多智能体写作助手架构图（来源：contoso-creative-writer 仓库 README）](https://raw.githubusercontent.com/Azure-Samples/contoso-creative-writer/main/images/Creative_writing_aca.png)

详细说明见 [Contoso Creative Writer：多智能体写作助手的实现案例](https://docs.lunalight.top/article/case-contoso-creative-writer)。

### azureai-travel-agent-python：旅行助手

基于 Azure AI Agent Service 与 Bot Framework。README 列出的能力包括图片识别、文档理解与旅行建议。架构图显示，用户经 Web、Teams 或 Power BI 等渠道发送消息，Azure Bot Service 把消息转发到 Python 应用的 `/api/messages`，应用经 Azure AI 的代理运行时处理，结果以流式方式返回。会话历史保存在 Azure Cosmos DB，通信可经私有终结点，并可选择部署在虚拟网络中。

![旅行助手架构图（来源：azureai-travel-agent-python 仓库 README）](https://raw.githubusercontent.com/Azure-Samples/azureai-travel-agent-python/main/media/architecture.png)

运行前需要 Azure 订阅与 Azure OpenAI 配额、App Service 计划、Azure CLI 与 Azure Developer CLI，本地运行还需要 Python。服务的区域可用性以官方页面为准。README 的主要步骤是 `az login`、`azd auth login` 与 `azd up`，未给出清理步骤。

## scenarios 目录

表中的主题依据目录名概括。各目录的具体内容、依赖与步骤以目录内的 README 为准。

| 目录 | 主题 |
| --- | --- |
| `Agents` | 智能体 |
| `Assistants` | Assistants 相关示例 |
| `GPT-4V` | GPT-4V 相关示例 |
| `agent-tracing` | 智能体追踪 |
| `evaluate` | 评测 |
| `fine-tuning` | 微调 |
| `langchain` | LangChain 集成 |
| `llama-index` | LlamaIndex 集成 |
| `model-catalog` | 模型目录 |
| `projects/basic` | 项目基础示例 |
| `rag/custom-rag-app` | 自定义 RAG 应用 |
| `resource-creation` | 资源创建 |

## 外部样例仓库

README 按服务分组列出这些仓库。分组沿用 README 的标题，同一仓库可能同时涉及多项服务。

| 分组 | 仓库 | 内容 |
| --- | --- | --- |
| Agent Service | [azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | Agent Service 的 Python SDK 样例 |
| Agent Service | [azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | Agent Service 的 .NET SDK 样例 |
| Agent Service | [azureai-travel-agent-python](https://github.com/Azure-Samples/azureai-travel-agent-python) | 基于 Agent Service 的 Python 旅行智能体 |
| Agent Service | [azure-ai-projects-file-search](https://github.com/Azure-Samples/azure-ai-projects-file-search) | Python Quart 应用，通过 SSE 把智能体回复流式传给 HTML/JS 前端 |
| Azure AI Foundry | [aistudio-copilot-sample](https://github.com/Azure/aistudio-copilot-sample) | 企业聊天助手快速开始，基于 Azure AI Studio |
| Azure AI Foundry | [contoso-chat](https://github.com/Azure-Samples/contoso-chat) | 基于 Prompty 与 Azure AI Studio 的端到端 RAG 零售助手 |
| Azure AI Foundry | [contoso-creative-writer](https://github.com/Azure-Samples/contoso-creative-writer) | 基于 Prompty 与 Azure AI Studio 的端到端多智能体创意写作方案 |
| Azure AI Search | [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo) | Python 版端到端 RAG 样例 |
| Azure AI Search | [azure-search-openai-javascript](https://github.com/Azure-Samples/azure-search-openai-javascript) | JavaScript 版端到端 RAG 样例 |
| Azure AI Search | [azure-search-openai-demo-csharp](https://github.com/Azure-Samples/azure-search-openai-demo-csharp) | .NET 版端到端 RAG 样例 |
| Azure AI Search | [azure-search-openai-demo-java](https://github.com/Azure-Samples/azure-search-openai-demo-java) | Java 版端到端 RAG 样例 |
| Azure AI Search | [langchainjs-quickstart-demo](https://github.com/Azure-Samples/langchainjs-quickstart-demo) | 先用本地 Ollama 模型运行 LangChain.js，再迁移到 Azure 生产环境 |
| Azure AI Search | [azure-openai-rag-workshop](https://github.com/Azure-Samples/azure-openai-rag-workshop) | JavaScript RAG 聊天机器人的分步工作坊 |
| Azure AI Assistant | [azure-ai-assistant-tool](https://github.com/Azure-Samples/azure-ai-assistant-tool) | 在本地测试与调试 Azure OpenAI 助手的工具与 Python 中间件 |
| Copilot | [chat-copilot](https://github.com/microsoft/chat-copilot) | 构建 LLM 聊天助手的样例 |
| OpenAI | [openai-cookbook](https://github.com/openai/openai-cookbook) | OpenAI 常见任务的示例代码 |
| OpenAI | [serverless-chat-langchainjs](https://github.com/Azure-Samples/serverless-chat-langchainjs) | 无服务器的 RAG 聊天应用，可用 Ollama 与 Mistral 7B 本地运行 |
| Phi | [phi-3cookbook](https://aka.ms/phi-3cookbook) | Phi 小型语言模型的常见任务示例 |

## OpenAI Cookbook 的定位

[openai-cookbook](https://github.com/openai/openai-cookbook) 是 OpenAI 官方维护的 API 示例与指南，许可证为 MIT，最近一次推送处于 2026 年 12 月。它以 Python 为主，README 说明其中的概念可迁移到其他语言。它属于 OpenAI 而非 Azure，因此不列入上面的重点子项目。

与 Azure 相关的内容集中在仓库的 `examples/azure` 目录，其中包括 `chat`、`chat_with_your_own_data`、`embeddings`、`functions` 与 `whisper` 等 notebook，另有一个 `archive` 目录。仓库根目录没有 `azure` 文件夹，README 也没有介绍 Azure OpenAI 的前提。

使用这些示例需要 OpenAI 账号与 API 密钥，密钥通过 `OPENAI_API_KEY` 环境变量提供，也可在仓库根目录的 `.env` 文件中设置。改用 Azure OpenAI 时，端点、鉴权方式与部署名称需按 Azure 官方文档替换。

这个仓库适合作为 API 调用写法的参考，不宜直接作为 Azure 方案的依据。Azure OpenAI 相关的 notebook 与更多通用示例见 [openai-cookbook 导览](https://docs.lunalight.top/article/samples-openai-cookbook)。

## 运行前的确认项

- 本仓库 README 没有列出统一的前置条件，例如订阅、SDK 版本或 Foundry 资源。每个样例需在其目录或外部仓库的 README 中确认。
- 调用 Azure 服务或模型端点的样例会产生费用。清理方式以各样例 README 为准。
- 本仓库 README 标注 MIT 许可证。外部仓库的许可证各不相同，使用前以其许可证文件为准。
- 样例用于学习与验证。生产使用前，需按组织要求审查代码并完成安全加固。

## 限制

- 仓库与外部仓库持续更新，目录结构与运行步骤会变化。运行前以对应仓库的当前 README 为准。
- 样例仓库不构成 Microsoft 产品承诺。

## 相关页面

- [开源项目索引（RAG、Agent、评测）](https://docs.lunalight.top/article/samples-open-source-index)：按 RAG、智能体、评测与 SDK 场景列出的样例仓库，含前置与清理提示。
- [Forgebook 配方集](https://docs.lunalight.top/article/samples-forgebook)：单任务 notebook 配方。
- [Azure-Samples/openai 导览](https://docs.lunalight.top/article/samples-azure-openai-samples)：推荐、基础与端到端三类目录的状态与子项目。
- [PhiCookBook 导览](https://docs.lunalight.top/article/samples-phi-cookbook)：Phi 模型在 Foundry 与 Azure 上的样例章节。
- [Azure AI 官方与社区入口](https://docs.lunalight.top/article/azure-ai-official-search-entries)：官方文档、社区与示例的入口。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：对照 RAG 类样例的组件与数据流。
- [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：对照智能体类样例的基础步骤。

## 参考来源

- [azureai-samples 仓库](https://github.com/Azure-Samples/azureai-samples)：仓库简介、外部样例仓库的分组与列表，以及 MIT 许可证标识。
- [scenarios 目录](https://github.com/Azure-Samples/azureai-samples/tree/main/scenarios)：子目录名称，用于归纳主题。
- [azure-search-openai-demo 仓库](https://github.com/Azure-Samples/azure-search-openai-demo)：RAG 聊天应用的组件与部署说明。
- [contoso-creative-writer 仓库](https://github.com/Azure-Samples/contoso-creative-writer)：多智能体写作助手的代理分工与评估脚本说明。
- [azureai-travel-agent-python 仓库](https://github.com/Azure-Samples/azureai-travel-agent-python)：旅行助手的渠道、组件与运行步骤。
