---
title: 如何选择 Azure AI 服务
slug: choose-azure-ai-service
category: 开始 > 选择适合的 Azure AI 能力
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services
  - https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
  - https://learn.microsoft.com/zh-cn/azure/architecture/data-guide/technology-choices/ai-services
  - https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-container-support
  - https://learn.microsoft.com/en-us/azure/ai-services/authentication
  - https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search
  - https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options
  - https://azure.microsoft.com/en-us/pricing/details/cognitive-services/
  - https://azure.microsoft.com/regions
read_scope: 正文已读
---

# 如何选择 Azure AI 服务

Azure AI 的能力分为两类：可以直接调用的 AI 服务（Foundry Tools），以及用于构建智能体与模型应用的平台（Microsoft Foundry）。先判断需求属于哪一类，再按数据类型缩小范围。两者可以组合使用。

## 解决的典型问题

- 图片文字识别、语音转写、翻译这类需求，直接用大模型行不行？见“不适用的情况”。
- 服务名称很多，应该选哪一个？见“选型步骤”。
- 要一个能力，还是要一套开发平台？见“核心概念”。

## 核心概念

| 概念 | 含义 |
| --- | --- |
| ![Microsoft Foundry](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/ai%20%2B%20machine%20learning/035746832-icon-service-AI-Foundry.svg) Microsoft Foundry | 构建 agent、模型与应用的平台，提供门户、SDK、观测与治理 |
| Foundry Tools | 预构建的 AI 服务（语音、翻译、语言、视觉、文档等），通过 REST API 或客户端库调用；官方 URL 仍使用 ai-services 命名 |
| 开箱即用的 API | 不需要训练或定制，直接发送数据即可获得结果 |
| 可定制的服务 | 支持用自有数据训练或调整模型；并非所有服务都支持 |
| ![Azure AI Search](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/search.svg) Foundry IQ（Azure AI Search） | 全托管的检索服务，支持全文、向量与混合检索，是 RAG 中的检索环节 |

## 按需求选择

| 需求 | 优先考虑 | 说明 |
| --- | --- | --- |
| 语音转文字、文字转语音、语音翻译、说话人识别 | ![Speech](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/speech.svg) Speech | 语音服务 |
| 文本翻译，覆盖多种语言与方言 | ![Translator](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/translator.svg) Translator | AI 驱动的翻译服务，支持的语言以服务页面为准 |
| 理解用户文本中的意图与含义，做文本分析 | ![Language](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/language.svg) Language | 自然语言理解与文本分析 |
| 从图片与视频中分析内容 | ![Vision](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/vision.svg) Vision | 分析图片与视频中的内容。Image Analysis API 已公告退役，按场景选择替代能力，见[迁移指南](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options) |
| 从文档抽取结构化数据 | ![Document Intelligence](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/document-intelligence.svg) Document Intelligence | 把文档转为可用于业务流程的数据 |
| 对多种媒体内容做综合理解 | Content Understanding | 分析多种媒体类型 |
| 检测不当内容 | ![Content Safety](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/content-safety.svg) Content Safety | 检测不希望出现的内容 |
| 按业务定制图像识别 | ![Custom Vision](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/custom-vision.svg) Custom Vision（已公告计划退役） | 现有客户应规划迁移，替代路径见[视觉概览](https://docs.lunalight.top/article/vision-overview) |
| 帮助用户阅读与理解文本 | ![Immersive Reader](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/immersive-reader.svg) Immersive Reader | 阅读辅助 |
| 从企业文档检索依据，支撑 RAG | ![Azure AI Search](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/search.svg) Foundry IQ（Azure AI Search） | 索引与检索，见[检索与排序](https://docs.lunalight.top/article/search-retrieval-types) |
| 大模型生成、多轮对话、智能体与工具调用 | ![Microsoft Foundry](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/ai%20%2B%20machine%20learning/035746832-icon-service-AI-Foundry.svg) Microsoft Foundry | 平台级选择，见[平台概览与能力地图](https://docs.lunalight.top/article/foundry-platform-overview) |

### 不适用的情况

- 有专用服务的确定性任务（如语音转写、固定语种的文本翻译）优先使用专用服务，不必直接用大模型。大模型适合需要生成、推理或多轮对话的任务。
- 规则可以穷举、结果必须完全确定的任务（如固定格式校验、精确字段映射）不需要 AI 服务，用代码或查询实现即可。
- 只需要调用一个现成能力，没有多步推理或工具调用时，不必选择平台；先用对应的 Foundry Tools 服务。

## 选型步骤

![图：选择 Azure AI 服务的决策路径](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/choose-azure-ai-service-01.png)

| 步骤 | 检查什么 | 结果 |
| --- | --- | --- |
| 1 | 需求是单一能力（如转写、翻译、抽取），还是多步推理与工具调用 | 单一能力看 Foundry Tools；多步推理看 Microsoft Foundry |
| 2 | 数据类型是文本、语音、图像、视频还是文档 | 对应到“按需求选择”中的服务 |
| 3 | 是否需要用自有数据训练 | 需要则确认该服务是否支持定制 |
| 4 | 接入方式是 REST API、客户端库还是门户 | 多数服务提供 REST API 与多语言客户端库；快速试用可先在门户中进行 |

需要按工作负载类别（智能体、RAG、语音、图像与视频）对照时，可参考 Azure 架构中心的[选择 Azure AI 技术](https://learn.microsoft.com/zh-cn/azure/architecture/data-guide/technology-choices/ai-services)。该指南按类别列出服务，与上述选择路径互补。

## 与相邻服务的边界

| 对比对象 | 区别 |
| --- | --- |
| Foundry Tools 与 Microsoft Foundry | 前者偏“调用一个能力”，后者偏“构建与运行智能体或模型应用” |
| 现成 API 与定制模型 | 现成 API 直接使用；定制需要准备数据并训练，并非所有服务都支持 |
| 云端服务与容器 | 部分服务可部署为容器，适用于本地化、合规或数据靠近的场景 |

## 限制

服务名称、免费层、层级与区域随官方更新而变化。选型前以下列官方页面的当期内容为准。

### 免费层与计费

许多服务提供免费层，可用于试用。计费基于交易量：每个定价层设有每秒交易数（TPS）上限，超出包含的交易量后按量额外计费。具体价格以[定价页](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/)中对应服务的选项为准。

### 认证与合规

Foundry Tools 支持 Microsoft Entra ID 和资源密钥认证；部分服务也支持访问令牌。可通过 Azure 虚拟网络限制访问。各服务的认证范围见[认证说明](https://learn.microsoft.com/en-us/azure/ai-services/authentication)。合规认证与隐私条款见 [Foundry Tools 概述](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)。

### 容器

容器仅覆盖部分服务，支持范围与镜像见[容器支持页](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-container-support)。

### 区域与语言

服务的区域可用性以[Azure 区域列表](https://azure.microsoft.com/regions)为准，部署前需确认所需服务在目标区域可用。语言支持因 API 而异，以各服务的官方页面为准。

## 参考来源

- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：服务列表、免费层与计费方式、开发方式、认证与安全说明，以及已退役服务列表。
- [What is Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)：平台定位与能力范围。
- [选择 Azure AI 技术](https://learn.microsoft.com/zh-cn/azure/architecture/data-guide/technology-choices/ai-services)：按工作负载类别的服务对照。
- [容器支持](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-container-support)：容器可用的服务范围。
- [认证说明](https://learn.microsoft.com/en-us/azure/ai-services/authentication)：资源密钥、访问令牌与 Microsoft Entra ID 的使用方式。
- [Foundry IQ（Azure AI Search）概述](https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search)：检索服务的产品名与能力范围。
- [What is Custom Vision?](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview)：Custom Vision 的退役公告与替代路径。
- [What is Image Analysis?](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis)：Image Analysis 4.0 的退役公告。
- [定价页（认知服务）](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/)：按服务选择定价选项。
- [Azure 区域列表](https://azure.microsoft.com/regions)：区域列表，以及服务需按区域确认可用性的说明。
