---
title: PhiCookBook：Phi 小型语言模型的实践样例导览
slug: samples-phi-cookbook
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
volatility: high
sources:
  - https://github.com/microsoft/PhiCookBook
  - https://github.com/microsoft/PhiCookBook/blob/main/md/01.Introduction/02/03.AzureAIFoundry.md
  - https://github.com/microsoft/PhiCookBook/blob/main/md/03.FineTuning/FineTuning_AIFoundry.md
  - https://github.com/microsoft/PhiCookBook/blob/main/md/03.FineTuning/Introduce_AzureML.md
  - https://github.com/microsoft/PhiCookBook/blob/main/code/06.E2E/E2E_Phi-4-RAG-Azure-AI-Search.ipynb
read_scope: 正文已读（README 目录，以及模型目录部署、Foundry 微调、Azure ML 概述三个 Azure 相关章节，经网页摘要读取；RAG notebook 未打开，未运行样例，未核对许可证全文）
---

# PhiCookBook：Phi 小型语言模型的实践样例导览

PhiCookBook 是 Microsoft 维护的 Phi 系列小型语言模型样例集，覆盖推理、量化、评测、RAG、应用样例与微调。与 Microsoft Foundry 和 Azure 直接相关的章节集中在三类内容：在模型目录中部署并调用 Phi 模型、结合 Azure AI Search 做检索增强，以及在 Foundry 或 Azure Machine Learning 中微调。

## 解决的典型问题

- 在 Azure 上从哪里开始使用 Phi 模型？见“Azure 相关章节”与“模型目录部署”。
- 在 Foundry 中微调 Phi 模型需要哪些前提与数据？见“微调：Microsoft Foundry”。
- 仓库中的非 Azure 路径有哪些？见“其他路径”。

## Azure 相关章节

| 章节 | 内容 | 依托的服务 |
| --- | --- | --- |
| 模型目录与部署 | 在模型目录中部署 Phi-4，在 Playground 中测试，再用 Python 调用 | Microsoft Foundry |
| RAG | Phi-4 系列结合 Azure AI Search 的检索增强样例，另有不依赖云服务的 SQLite FTS5 混合检索样例 | Azure AI Search |
| 微调（Foundry） | 在 Foundry 中微调 Phi-3 mini，经训练、部署的完整流程 | Microsoft Foundry |
| 微调（Azure ML） | Azure Machine Learning 能力概述，以及 Phi-3 的 SDK 与 CLI 微调章节 | Azure Machine Learning |
| 推理与部署（Kaito） | 在 AKS 与 Azure Containers 上推理 Phi 模型，并提供对应的微调章节 | Azure Kubernetes Service |
| 评测 | 在 Foundry 中评测应用，并附 Promptflow 评测章节 | Microsoft Foundry |

## 重点章节说明

### 模型目录部署

章节在 Foundry 的模型目录中找到 Phi 模型并部署 Phi-4，在 Playground 中测试，然后用 Python 调用已部署的模型。示例通过 `AzureOpenAI` 客户端连接，凭据由 Microsoft Entra ID 的令牌提供，依赖 `openai` 与 `azure-identity` 两个包。

章节没有列出前提清单。从代码可以看出，调用方需要 Azure 终结点、一个已部署的模型名称（示例中通过环境变量配置），以及 `DefaultAzureCredential` 能够使用的 Azure 凭据。

### RAG：Azure AI Search

目录中的 RAG 条目展示 Phi-4-mini 与 Phi-4-multimodal 结合 Azure AI Search 的检索增强流程。同一章节还提供基于 SQLite FTS5 与 phi-4-mini 的本地混合检索样例，不依赖云端检索服务。两条路径适合比较云端检索与本地检索的组成差异。

### 微调：Microsoft Foundry

章节的前提包括：Azure 订阅、一个 Foundry 项目、资源组上的 Azure AI Developer 角色、订阅上已注册的 Microsoft.Network 资源提供程序，以及符合 chat completions 对话结构的 JSONL 训练与验证数据。

主要步骤如下：

1. 创建 Foundry 项目，需要时同时创建 hub。
2. 准备并清洗数据集。
3. 在模型目录中选择 Phi-3 模型，点击微调。
4. 命名微调模型，选择 Chat completion 任务类型，并提供训练数据。
5. 提供验证数据，或由系统自动从训练数据中切分。
6. 设置批次倍数、学习率与训练轮数，提交作业，等待状态显示为完成。
7. 将模型部署到应用、Playground 或 prompt flow 中使用。

清理顺序需要注意：不能删除仍有部署的自定义模型，应先删除部署，再删除模型。价格在部署或微调向导的定价标签页中查看，章节未给出具体价格。章节对微调的可用区域有所限制，具体以官方页面为准。

### 微调：Azure Machine Learning

章节是 Azure Machine Learning 的概述页，说明训练、部署与 MLOps 的能力，并提到 Python SDK v2、Azure CLI v2、模型目录与 prompt flow。它不是操作步骤页。目录中对应的 Phi-3 SDK 与 CLI 微调章节，单独描述具体操作。

## 其他路径

- 本地与端侧推理：iOS、Android、Jetson、AI PC、Apple MLX、Rust、本地服务器与远程服务器。
- 第三方运行环境：Hugging Face、Ollama、NVIDIA NIM、Foundry Local、AI Toolkit for VS Code。
- 量化：llama.cpp、ONNX Runtime GenAI、Intel OpenVINO 与 Apple MLX。
- 应用样例：文本与聊天、代码生成、推理、数学、视觉、音频、混合专家（MoE）、函数调用与多模态。样例以 Python notebook 与 .NET 项目的形式提供。
- 动手实验与论文：目录中列出 .NET 实验、Olive 微调实验室与若干技术报告。

## 运行前提

- 仓库没有统一的前提清单。Azure 相关章节需要 Azure 订阅与 Foundry 项目，本地与端侧路径需要相应的硬件与工具。
- 工具方面，克隆需要 Git，notebook 需要 Jupyter，.NET 项目需要对应的 .NET 环境。仓库也列出 GitHub Codespaces 与 Dev Container 作为可选环境。
- 费用：仓库没有给出总体费用说明。Foundry 的部署与微调费用以向导中的定价信息与官方页面为准。

## 限制

- README 提到示例曾依赖的一项服务已停止提供，具体情况以 [Microsoft Foundry 官方页面](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry) 为准，迁移前请先确认当前可用的入口。
- 模型名称与版本变化较快，页面只写模型族名。具体版本与可用性以模型目录和官方页面为准。
- 仓库内容以 README 与各章节为准。
- 仓库标注 MIT 许可证，使用前以仓库根目录的 LICENSE 文件为准。
- README 建议在应用中加入安全系统（如 Azure AI Content Safety），并对应用的性能与安全做评估。

## 相关页面

- [模型目录](https://docs.lunalight.top/article/foundry-model-catalog)：在模型目录中查找与部署模型的入口。
- [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)：部署方式的选择与区域限制。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：检索增强的通用组件与数据流。
- [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)：评估检索与回答质量的指标。
- [评测发布门槛](https://docs.lunalight.top/article/eval-release-gates)：上线前的评测门槛设计。
- [样例仓库导览](https://docs.lunalight.top/article/samples-azureai-samples)：其他官方样例仓库的分组与重点项目。
- [开源项目索引（RAG、Agent、评测）](https://docs.lunalight.top/article/samples-open-source-index)：按场景列出的样例仓库，含前置与清理提示。

## 参考来源

- [PhiCookBook 仓库](https://github.com/microsoft/PhiCookBook)：章节目录、许可证标识与各路径的概述。
- [模型目录部署章节](https://github.com/microsoft/PhiCookBook/blob/main/md/01.Introduction/02/03.AzureAIFoundry.md)：在 Foundry 模型目录中部署 Phi-4 并调用。
- [Foundry 微调章节](https://github.com/microsoft/PhiCookBook/blob/main/md/03.FineTuning/FineTuning_AIFoundry.md)：微调的前提、步骤、清理顺序与价格查看位置。
- [Azure ML 概述章节](https://github.com/microsoft/PhiCookBook/blob/main/md/03.FineTuning/Introduce_AzureML.md)：Azure Machine Learning 的能力范围。
- [RAG notebook](https://github.com/microsoft/PhiCookBook/blob/main/code/06.E2E/E2E_Phi-4-RAG-Azure-AI-Search.ipynb)：Phi-4 与 Azure AI Search 结合的检索增强样例。
