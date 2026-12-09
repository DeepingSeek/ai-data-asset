---
title: openai-cookbook：OpenAI 官方示例与 Azure OpenAI 对照导览
slug: samples-openai-cookbook
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
volatility: high
sources:
  - https://github.com/openai/openai-cookbook
  - https://github.com/openai/openai-cookbook/tree/main/examples/azure
  - https://github.com/openai/openai-cookbook/tree/main/examples
  - https://developers.openai.com/cookbook
  - https://github.com/openai/openai-cookbook/blob/main/examples/azure/chat.ipynb
  - https://github.com/openai/openai-cookbook/blob/main/examples/azure/chat_with_your_own_data.ipynb
  - https://github.com/openai/openai-cookbook/blob/main/examples/azure/embeddings.ipynb
  - https://github.com/openai/openai-cookbook/blob/main/examples/azure/functions.ipynb
  - https://github.com/openai/openai-cookbook/blob/main/examples/azure/whisper.ipynb
read_scope: 正文已读（仓库 examples 与 examples/azure 目录列表、五个 Azure notebook 的说明单元格，以及 developers.openai.com/cookbook 的条目列表，经网页摘要读取；其余 notebook 仅据标题归类，未逐篇打开，未运行，未核对代码）
---

# openai-cookbook：OpenAI 官方示例与 Azure OpenAI 对照导览

openai-cookbook 是 OpenAI 官方维护的示例仓库，许可证为 MIT。它的 `examples/azure` 目录收录了一组 Azure OpenAI 的 notebook，可以直接对照 Azure 端的客户端写法、认证方式与部署名称。仓库其余的示例以 OpenAI API 为主，覆盖检索、函数调用、智能体、评测、实时语音、微调与成本监控。这些通用写法可以迁移到 Azure OpenAI，但需要对照官方页面确认接口与模型的可用性。浏览入口是 [developers.openai.com/cookbook](https://developers.openai.com/cookbook)，站点按主题收录同一批内容。

## 解决的典型问题

- Azure OpenAI 的客户端、认证与部署名称怎么写？见“Azure 专属 notebook”。
- 检索、函数调用、智能体、评测等通用主题有哪些可参考的示例？见“通用示例分组”。
- 哪些示例依赖 AWS 或其他平台，不能直接套用？见“不宜直接套用的示例”。

## Azure 专属 notebook

下表列出 `examples/azure` 目录中的五个主要 notebook。另有名为 `archive` 的文件夹，保存了一组同名或相近的早期 notebook，使用时以主目录为准。

| notebook | 用途 | 客户端与认证 | 对照重点 |
| --- | --- | --- | --- |
| [chat.ipynb](https://github.com/openai/openai-cookbook/blob/main/examples/azure/chat.ipynb) | 调用 Azure OpenAI 的聊天补全，并流式输出 | `AzureOpenAI` 客户端，读取 Azure 终结点；支持 API 密钥与 Microsoft Entra ID 两种认证 | 聊天补全的基础写法；内容过滤结果的读取方式 |
| [chat_with_your_own_data.ipynb](https://github.com/openai/openai-cookbook/blob/main/examples/azure/chat_with_your_own_data.ipynb) | 把 Azure AI Search 索引中的文档作为依据，生成回答，并返回模型引用的上下文 | `AzureOpenAI` 客户端，请求的扩展地址指向部署；需要 Azure AI Search 与 Blob 存储 | 数据源接入方式；回答中的 `context` 字段 |
| [embeddings.ipynb](https://github.com/openai/openai-cookbook/blob/main/examples/azure/embeddings.ipynb) | 调用嵌入模型部署，为一段文本生成向量 | `AzureOpenAI` 客户端；部署名称在 notebook 中手动填写 | 嵌入部署名称与模型名称的对应关系 |
| [functions.ipynb](https://github.com/openai/openai-cookbook/blob/main/examples/azure/functions.ipynb) | 用 JSON Schema 定义函数，让模型返回工具调用，再把结果回传 | `AzureOpenAI` 客户端；notebook 示例为 `get_current_weather` | 工具调用的四步流程；模型版本要求 |
| [whisper.ipynb](https://github.com/openai/openai-cookbook/blob/main/examples/azure/whisper.ipynb) | 用 Whisper 部署转写音频文件 | `AzureOpenAI` 客户端；示例音频取自 Azure AI Speech SDK 仓库 | 语音转写部署的创建与调用 |

各 notebook 共同的几点：

- 认证通常有两种方式。一种是 API 密钥，从门户的“密钥和终结点”中获取；另一种是 Microsoft Entra ID，通过 `DefaultAzureCredential` 与 `get_bearer_token_provider` 获取令牌。
- 部署名称需要在 notebook 中手动填写，它对应 Azure OpenAI Studio 中创建的部署，而不是模型名称。
- 有些 notebook 设置了特定的接口版本，并说明了模型要求，例如函数调用只适用于部分模型。这些数值会随服务变化，以官方页面为准。
- 五个 notebook 的说明单元格都没有提到费用与清理步骤，例如删除部署或资源。使用前需要自行确认。

## 通用示例分组

下面按主题列出仓库中的代表性示例。链接指向 GitHub 上的 notebook 或文件夹。“站点条目”指只能在 developers.openai.com 上找到的条目，链接统一指向站点的 cookbook 页面。“对照的 Azure 能力”只指出可以去哪里查找对应的 Azure 说明，不代表 Azure 已经提供同名功能。

### 检索与 RAG

- [Parse_PDF_docs_for_RAG](https://github.com/openai/openai-cookbook/blob/main/examples/Parse_PDF_docs_for_RAG.ipynb)
- [RAG_with_graph_db](https://github.com/openai/openai-cookbook/blob/main/examples/RAG_with_graph_db.ipynb)
- [Question_answering_using_embeddings](https://github.com/openai/openai-cookbook/blob/main/examples/Question_answering_using_embeddings.ipynb)
- [Semantic_text_search_using_embeddings](https://github.com/openai/openai-cookbook/blob/main/examples/Semantic_text_search_using_embeddings.ipynb)
- [Search_reranking_with_cross-encoders](https://github.com/openai/openai-cookbook/blob/main/examples/Search_reranking_with_cross-encoders.ipynb)
- [Embedding_long_inputs](https://github.com/openai/openai-cookbook/blob/main/examples/Embedding_long_inputs.ipynb)

对照的 Azure 能力：Azure AI Search 与 RAG 参考架构。

### 函数调用与结构化输出

- [Function_calling_with_an_OpenAPI_spec](https://github.com/openai/openai-cookbook/blob/main/examples/Function_calling_with_an_OpenAPI_spec.ipynb)
- [How_to_call_functions_with_chat_models](https://github.com/openai/openai-cookbook/blob/main/examples/How_to_call_functions_with_chat_models.ipynb)
- [Structured_Outputs_Intro](https://github.com/openai/openai-cookbook/blob/main/examples/Structured_Outputs_Intro.ipynb)
- [Structured_outputs_multi_agent](https://github.com/openai/openai-cookbook/blob/main/examples/Structured_outputs_multi_agent.ipynb)

对照的 Azure 能力：模型调用与结构化输出。

### 智能体

- [Orchestrating_agents](https://github.com/openai/openai-cookbook/blob/main/examples/Orchestrating_agents.ipynb)
- [agents_sdk 文件夹](https://github.com/openai/openai-cookbook/tree/main/examples/agents_sdk)
- [agents_api 文件夹](https://github.com/openai/openai-cookbook/tree/main/examples/agents_api)
- 站点条目（[developers.openai.com/cookbook](https://developers.openai.com/cookbook)）：Building Reliable Agents with Memory and Compaction、Context Engineering 系列、Build a data analyst with the Agents API、Build a Slack bot with the Agents API。

对照的 Azure 能力：Foundry 智能体与工具调用。

### 评测

- [Custom-LLM-as-a-Judge](https://github.com/openai/openai-cookbook/blob/main/examples/Custom-LLM-as-a-Judge.ipynb)
- [Realtime_eval_guide](https://github.com/openai/openai-cookbook/blob/main/examples/Realtime_eval_guide.ipynb)
- [evals 文件夹](https://github.com/openai/openai-cookbook/tree/main/examples/evals)
- 站点条目（[developers.openai.com/cookbook](https://developers.openai.com/cookbook)）：Image Evals for Image Generation and Editing Use Cases、Macro Evals for Agentic Systems、Moving from OpenAI Evals to Promptfoo。

对照的 Azure 能力：应用评测与发布门槛。

### 成本与性能

- [Prompt_Caching101](https://github.com/openai/openai-cookbook/blob/main/examples/Prompt_Caching101.ipynb)
- [Prompt_Caching_201](https://github.com/openai/openai-cookbook/blob/main/examples/Prompt_Caching_201.ipynb)
- [How_to_count_tokens_with_tiktoken](https://github.com/openai/openai-cookbook/blob/main/examples/How_to_count_tokens_with_tiktoken.ipynb)
- [How_to_handle_rate_limits](https://github.com/openai/openai-cookbook/blob/main/examples/How_to_handle_rate_limits.ipynb)
- 站点条目（[developers.openai.com/cookbook](https://developers.openai.com/cookbook)）：How to use the Usage API and Cost API to monitor your OpenAI usage、Optimizing Customer Support Agents for Cost and Quality。

对照的 Azure 能力：成本与容量规划。

### 安全与内容审核

- [How_to_use_moderation](https://github.com/openai/openai-cookbook/blob/main/examples/How_to_use_moderation.ipynb)
- [How_to_use_guardrails](https://github.com/openai/openai-cookbook/blob/main/examples/How_to_use_guardrails.ipynb)
- [Developing_hallucination_guardrails](https://github.com/openai/openai-cookbook/blob/main/examples/Developing_hallucination_guardrails.ipynb)
- 站点条目（[developers.openai.com/cookbook](https://developers.openai.com/cookbook)）：Combining security scanners with the Agents SDK。

对照的 Azure 能力：安全与护栏。

### 实时与语音

- [Realtime_prompting_guide](https://github.com/openai/openai-cookbook/blob/main/examples/Realtime_prompting_guide.ipynb)
- [Realtime_out_of_band_transcription](https://github.com/openai/openai-cookbook/blob/main/examples/Realtime_out_of_band_transcription.ipynb)
- [Speech_transcription_methods](https://github.com/openai/openai-cookbook/blob/main/examples/Speech_transcription_methods.ipynb)
- [audio 文件夹](https://github.com/openai/openai-cookbook/tree/main/examples/audio)
- 站点条目（[developers.openai.com/cookbook](https://developers.openai.com/cookbook)）：Build Live Translation Apps with gpt-realtime-translate、Build a voice agent that follows an SOP。

对照的 Azure 能力：语音相关服务。

### 微调

- [Fine_tuning_for_function_calling](https://github.com/openai/openai-cookbook/blob/main/examples/Fine_tuning_for_function_calling.ipynb)
- [How_to_finetune_chat_models](https://github.com/openai/openai-cookbook/blob/main/examples/How_to_finetune_chat_models.ipynb)
- [Fine_tuning_direct_preference_optimization_guide](https://github.com/openai/openai-cookbook/blob/main/examples/Fine_tuning_direct_preference_optimization_guide.ipynb)
- [Reinforcement_Fine_Tuning](https://github.com/openai/openai-cookbook/blob/main/examples/Reinforcement_Fine_Tuning.ipynb)
- [Chat_finetuning_data_prep](https://github.com/openai/openai-cookbook/blob/main/examples/Chat_finetuning_data_prep.ipynb)

对照的 Azure 能力：模型微调与数据准备。

### 多模态与图像

- [GPT_with_vision_for_video_understanding](https://github.com/openai/openai-cookbook/blob/main/examples/GPT_with_vision_for_video_understanding.ipynb)
- [Generate_Images_With_GPT_Image](https://github.com/openai/openai-cookbook/blob/main/examples/Generate_Images_With_GPT_Image.ipynb)
- 站点条目（[developers.openai.com/cookbook](https://developers.openai.com/cookbook)）：视觉与文档理解的模型使用技巧。

对照的 Azure 能力：视觉与文档理解。

### 开发与编码智能体

- [Build a coding agent](https://github.com/openai/openai-cookbook/blob/main/examples/Build_a_coding_agent_with_GPT-5.1.ipynb)
- [codex 文件夹](https://github.com/openai/openai-cookbook/tree/main/examples/codex)
- 站点条目（[developers.openai.com/cookbook](https://developers.openai.com/cookbook)）：Iterating Development Workflows with Codex、Modernizing your Codebase with Codex、Migrate a Legacy Codebase with Sandbox Agents。

对照的 Azure 能力：开发辅助与代码迁移。

### 迁移

- [Prompt_migration_guide](https://github.com/openai/openai-cookbook/blob/main/examples/Prompt_migration_guide.ipynb)
- 站点条目（[developers.openai.com/cookbook](https://developers.openai.com/cookbook)）：提示词迁移与优化的新优化器条目，以及 Migrate from Whisper to GPT-Transcribe and GPT-Live-Transcribe（可与上面的 audio 文件夹对照）。

对照的 Azure 能力：模型升级与迁移。

## 不宜直接套用的示例

以下示例以 AWS 或 Databricks 为运行平台，参考其思路时需要替换基础设施部分：

- AML Analysis with the Agents SDK on Amazon Bedrock
- Build a prior authorization review assistant with the OpenAI Agents SDK and Amazon Bedrock AgentCore
- Build a ChatGPT plugin with the OpenAI Agents SDK and Amazon Bedrock AgentCore
- Getting Started with OpenAI Models on Amazon Bedrock
- Run OpenAI agents on a Databricks Sandbox

developers.openai.com 的列表中没有指向 Azure 的条目。另有一部分条目只与 ChatGPT 的管理功能有关，例如用量预算与 SharePoint 访问管理，不属于 API 层面的参考。

## 运行前提

- 通用示例需要 OpenAI API 密钥，或 Azure OpenAI 资源与对应的模型部署。
- 密钥通过环境变量或仓库中的 `.env` 文件提供，Azure notebook 使用 `AZURE_OPENAI_ENDPOINT` 与 `AZURE_OPENAI_API_KEY` 等变量。
- Python 环境需要安装 `openai`、`python-dotenv` 等包。Microsoft Entra ID 认证还需要 `azure-identity`。包的版本要求以各 notebook 为准。
- 仓库没有统一的前提清单，每个 notebook 的前提在其开头的说明单元格中。

## 限制

- 仓库与站点内容更新频繁。Azure notebook 中的接口版本、模型要求与认证方式会变化，使用前以 Azure OpenAI 官方页面为准。
- 本页只对 `examples/azure` 中的五个 notebook 做了说明单元格级别的读取。其余示例只按标题归类，未逐篇打开，也未运行。
- `archive` 文件夹与主目录的差异未逐一核对。
- 仓库页标注为 MIT 许可证。使用示例代码前，以仓库中的 LICENSE 文件为准。
- 示例中的费用与清理步骤大多没有说明，部署前需要自行核算与清理。

## 相关页面

- [Azure-Samples/openai 样例导览](https://docs.lunalight.top/article/samples-azure-openai-samples)：同为 Azure OpenAI 相关的官方样例仓库。
- [样例仓库导览](https://docs.lunalight.top/article/samples-azureai-samples)：本仓库在官方示例集合中的位置。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：对照 `chat_with_your_own_data` 与检索类示例的组件。
- [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)：对照函数调用与结构化输出类示例。
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)：对照评测类示例的指标设计。
- [评测发布门槛](https://docs.lunalight.top/article/eval-release-gates)：上线前的评测门槛设计。
- [Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)：对照安全与护栏类示例。

## 参考来源

- [openai-cookbook 仓库](https://github.com/openai/openai-cookbook)：仓库简介、MIT 许可证标识与顶层目录结构。
- [examples/azure 目录](https://github.com/openai/openai-cookbook/tree/main/examples/azure)：Azure 专属 notebook 与 `archive` 文件夹的文件列表。
- [examples 目录](https://github.com/openai/openai-cookbook/tree/main/examples)：通用示例的目录与文件列表。
- [developers.openai.com/cookbook](https://developers.openai.com/cookbook)：按主题浏览的示例条目与说明。
