---
title: 开源项目索引（RAG、Agent、评测）
slug: samples-open-source-index
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
volatility: high
sources:
  - https://github.com/Azure-Samples/azure-search-openai-demo
  - https://github.com/Azure-Samples/python-ai-agent-frameworks-demos
  - https://github.com/Azure-Samples/openai
  - https://github.com/Azure-Samples/microsoft-foundry-basic
  - https://github.com/Azure-Samples/get-started-with-ai-agents
  - https://github.com/Azure-Samples/get-started-with-ai-chat
  - https://github.com/Azure-Samples/azureai-samples
  - https://github.com/Azure/azure-sdk-for-python
  - https://github.com/vibrantlabsai/ragas
  - https://github.com/confident-ai/deepeval
  - https://github.com/promptfoo/promptfoo
read_scope: 正文已读
---

# 开源项目索引（RAG、Agent、评测）

按 RAG、智能体、评测和 SDK 场景查找示例仓库。每行列出用途、前置条件、费用与清理方式和许可证；运行前先按仓库 README 确认当前目录结构和操作步骤。

## 解决的典型问题

- 想找 RAG、智能体、评测或 SDK 的样例，应看哪一节？见下方各分类表格。
- 哪些仓库有可对照的实现案例？见“重点子项目”。
- 运行前要确认哪些前提与费用？见表中的“前置条件”与“费用与清理”两列，以及“限制”一节。

## 重点子项目

两个仓库有对应的实现案例，案例页给出架构、部署与清理的说明。其余仓库以工具、SDK 或多框架对比为主，在下表中列出，不单开案例。

- [azure-search-openai-demo：RAG 聊天应用的实现案例](https://docs.lunalight.top/article/case-azure-search-rag-demo)：企业文档问答，附引用。
- [get-started-with-ai-agents：文件问答智能体的实现案例](https://docs.lunalight.top/article/case-get-started-ai-agents)：基于上传文件回答的智能体应用，使用 Container Apps 与 Foundry Agent Service。

## RAG 与检索

| 仓库 | 用途 | 前置条件 | 费用与清理 | 许可证 |
| --- | --- | --- | --- | --- |
| [Azure-Samples/azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo) | RAG 聊天应用，使用 Azure OpenAI 生成回答、Azure AI Search 索引和检索文档，并附引用。仓库由维护者支持，不属于 Microsoft Support；生产使用前需加固。 | Azure 订阅，需有创建角色分配和部署订阅资源的权限。本地使用 Azure Developer CLI、Python、Node.js 和 Git，也可用 Codespaces 或 Dev Container。 | Azure AI Search、Azure OpenAI 和托管服务产生费用；结束后删除应用和 Azure 资源。 | MIT |

## Agent 与多智能体

| 仓库 | 用途 | 前置条件 | 费用与清理 | 许可证 |
| --- | --- | --- | --- | --- |
| [Azure-Samples/python-ai-agent-frameworks-demos](https://github.com/Azure-Samples/python-ai-agent-frameworks-demos) | Python 示例对比 Microsoft Agent Framework、LangChain、LangGraph、OpenAI Agents、PydanticAI 和 LlamaIndex。README 提醒，多数 Ollama 模型的工具调用能力不足以支撑智能体框架。 | Python 与 uv。模型可接 Azure OpenAI、OpenAI.com 或本地 Ollama。 | Azure 部署产生费用，可用 `azd down` 清理；OpenAI.com 按服务提供方计费。 | MIT |

## Foundry 入门与方案样例

| 仓库 | 用途 | 前置条件 | 费用与清理 | 许可证 |
| --- | --- | --- | --- | --- |
| [Azure-Samples/openai](https://github.com/Azure-Samples/openai) | Azure OpenAI 与 Microsoft Foundry 样例集。README 推荐 `Agent_Based_Samples`，将 `Basic_Samples` 与 `End_to_end_Solutions` 列为旧版样例。仓库标注 work in progress，部分方案可能不适合所有行业。 | Azure 账号。Azure OpenAI 访问要求以官方文档为准；智能体方案需准备 Foundry 资源与所需模型。 | Azure 资源产生费用，按各方案 README 清理。 | MIT |
| [Azure-Samples/microsoft-foundry-basic](https://github.com/Azure-Samples/microsoft-foundry-basic) | 单区域 Foundry 聊天参考实现，使用托管智能体。README 指向覆盖更多企业要求的 Agent Service 基线参考实现。 | 资源提供程序、角色分配与 purge 权限，是该样例的部署前提，不是通用最小权限建议。 | Azure 资源产生费用。部分软删除资源会阻止同名资源重建，README 给出 AI 服务账户的清理命令；删除数据无法恢复。 | 以仓库为准 |
| [Azure-Samples/get-started-with-ai-agents](https://github.com/Azure-Samples/get-started-with-ai-agents) | Web 聊天应用，可基于上传文件回答并提供引用，使用 Container Apps 与 Foundry Agent Service。README 建议先做安全加固再用于生产。 | Azure 订阅与 Azure Developer CLI，可在 Codespaces、Dev Container 或本地运行 `azd up`。`/up` 引导部署只支持 Copilot CLI 终端，不支持 VS Code Copilot Chat。 | 部署产生费用，可执行 `azd down` 或删除资源组。 | 以仓库为准 |
| [Azure-Samples/get-started-with-ai-chat](https://github.com/Azure-Samples/get-started-with-ai-chat) | Web 聊天应用，支持直接对话，也可使用 Azure AI Search 做 RAG，部署在 Container Apps。README 建议先加固安全配置再用于生产。 | Azure 订阅与 Azure Developer CLI，可在 Codespaces 或 Dev Container 中运行 `azd up`。 | 部署产生费用，按 README 或删除资源组清理。 | 以仓库为准 |

## 评测与安全

| 仓库 | 用途 | 前置条件 | 费用与清理 | 许可证 |
| --- | --- | --- | --- | --- |
| [vibrantlabsai/ragas](https://github.com/vibrantlabsai/ragas) | RAG 与 LLM 应用评测，支持评测指标和测试数据生成。README 将 `agent_evals` 与 `prompt_evals` 模板标为 Coming Soon。 | Python 环境，以及评测所用模型的访问。 | 模型调用费用由服务提供方收取。 | Apache-2.0 |
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | LLM 应用评测框架，用法类比 Pytest，支持 CI/CD，介绍 G-Eval 与 LLM-as-a-judge。 | 指标与模型要求按 README 核对。 | 使用裁判模型时产生相应模型费用。 | Apache-2.0 |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | 用于提示词、RAG 与智能体的评估和红队测试，包含漏洞扫描。README 说明项目现属于 OpenAI，并保持开源。 | 按 README 配置运行。 | 调用模型 API 时由相应提供方计费。 | MIT |

## SDK 与综合样例

| 仓库 | 用途 | 前置条件 | 费用与清理 | 许可证 |
| --- | --- | --- | --- | --- |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | Azure SDK for Python 的开发仓库，服务库位于 `sdk` 目录。 | 使用前按目标服务库的 README 安装。 | 仓库本身不收费；调用 Azure 服务产生相应费用。 | MIT |
| [Azure-Samples/azureai-samples](https://github.com/Azure-Samples/azureai-samples) | Azure AI 示例集合，包含 notebooks 与代码示例。 | 以具体样例目录的 README 为准。 | 以具体样例目录的 README 为准。 | MIT |

## 限制

- 仓库内容、依赖和维护情况会变化；运行前以目标仓库当前 README 与许可证文件为准。
- 示例仓库不构成 Microsoft 产品承诺。生产使用前按组织要求审查代码并完成安全加固。

## 相关页面

- [azureai-samples：Azure AI 官方示例仓库导览](https://docs.lunalight.top/article/samples-azureai-samples)：`scenarios` 目录的主题分组与外部样例仓库列表。
- [Azure-Samples/openai：Azure OpenAI 与 Foundry 样例导览](https://docs.lunalight.top/article/samples-azure-openai-samples)：推荐、基础与端到端三类目录的状态与子项目。
- [Forgebook 配方集](https://docs.lunalight.top/article/samples-forgebook)：单任务 notebook 配方。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：对照 RAG 样例的组件与数据流。
- [全文、向量与混合检索](https://docs.lunalight.top/article/search-retrieval-types)：对照 RAG 样例的检索方式。
- [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)：对照 ragas 与 deepeval 的指标。
- [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)：智能体样例中的工具调用。
- [单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)：对照框架对比与多智能体样例。
- [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：对照 Foundry 智能体样例的基础步骤。
- [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)：对照官方部署流程。
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)：评测工具所用指标的基础。
- [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)：在 Foundry 中运行评测的步骤。
- [SDK 与项目](https://docs.lunalight.top/article/foundry-sdk-projects)：SDK 与项目的关系。
- [第一次调用模型与创建 agent](https://docs.lunalight.top/article/first-model-and-agent)：调用模型的起点。
- [Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)：安全与红队测试的基础。
- [工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection)：智能体工具权限的防护。

## 参考来源

- [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo)：RAG 结构、前置条件、费用提示、维护者支持说明与 MIT 许可证。
- [python-ai-agent-frameworks-demos](https://github.com/Azure-Samples/python-ai-agent-frameworks-demos)：框架覆盖、模型来源、运行环境与许可证。
- [Azure-Samples/openai](https://github.com/Azure-Samples/openai)：目录结构、推荐的智能体样例与旧版样例划分、前置条件与许可证标识。
- [microsoft-foundry-basic](https://github.com/Azure-Samples/microsoft-foundry-basic)：资源提供程序与样例权限要求、软删除清理提示及基线参考实现说明。
- [get-started-with-ai-agents](https://github.com/Azure-Samples/get-started-with-ai-agents)：上传文件检索、azd 部署与 `/up` 路径说明。
- [get-started-with-ai-chat](https://github.com/Azure-Samples/get-started-with-ai-chat)：直接对话与 RAG 模式、azd 部署与生产加固提示。
- [azureai-samples](https://github.com/Azure-Samples/azureai-samples)：综合样例集的定位与 MIT 许可证标识。
- [azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python)：仓库根目录页面，说明服务库位于 `sdk` 目录。
- [ragas](https://github.com/vibrantlabsai/ragas)：功能概览、评测模板的状态与 Apache-2.0 许可证。
- [deepeval](https://github.com/confident-ai/deepeval)：单元测试式用法、可替换的裁判模型与 Apache-2.0 许可证。
- [promptfoo](https://github.com/promptfoo/promptfoo)：功能概览、项目归属说明与 MIT 许可证。
