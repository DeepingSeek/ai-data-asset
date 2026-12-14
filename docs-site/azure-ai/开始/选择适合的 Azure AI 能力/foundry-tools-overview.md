---
title: 概览与可用服务
slug: foundry-tools-overview
category: 开始 > 选择适合的 Azure AI 能力
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services
  - https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
  - https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search
  - https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/
read_scope: 正文已读
---

# 概览与可用服务

Foundry Tools 是微软云上的一组预构建 AI 服务。开发者通过 REST API 或客户端库调用，无需自己训练基础模型，即可把语音、翻译、语言理解、视觉、文档处理等能力接入应用。

服务的选择路径见 [如何选择 Azure AI 服务](https://docs.lunalight.top/article/choose-azure-ai-service)。

## 服务地图

服务类别见[官方服务总表](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)。Image Analysis API 已宣布将退役，可按场景选择替代能力，见[迁移指南](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)。

![图：Foundry 门户中“为外部资源添加连接”的资源类型列表，包括 Azure OpenAI、Microsoft Foundry、Azure AI Search、内容安全、语音、语言、翻译与文档智能等，部分类型为预览（来源：Microsoft Learn，Foundry 门户截图）](https://learn.microsoft.com/en-us/azure/ai-services/media/ai-foundry/connections-add-assets.png)

| 服务 | 能力概述 | 站内页面 |
| --- | --- | --- |
| ![Speech 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/speech.svg) Speech | 语音转文本、文本转语音、语音翻译、说话人识别 | [语音服务概览](https://docs.lunalight.top/article/speech-overview) |
| ![Translator 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/translator.svg) Translator | 神经机器翻译，覆盖多种语言与方言 | [翻译服务概览](https://docs.lunalight.top/article/translator-overview) |
| ![Language 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/language.svg) Language | 自然语言理解与文本分析 | [语言服务概览](https://docs.lunalight.top/article/language-overview) |
| ![Vision 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/vision.svg) Vision | 分析图片与视频中的内容 | [视觉概览](https://docs.lunalight.top/article/vision-overview) |
| ![Custom Vision 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/custom-vision.svg) Custom Vision | 已公告计划退役；官方鼓励现有客户规划迁移 | [视觉概览](https://docs.lunalight.top/article/vision-overview) |
| ![Immersive Reader 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/immersive-reader.svg) Immersive Reader | 帮助用户阅读与理解文本 | [视觉概览](https://docs.lunalight.top/article/vision-overview) |
| ![Document Intelligence 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/document-intelligence.svg) Document Intelligence | 把文档转为结构化、可用于业务流程的数据 | [文档智能概览](https://docs.lunalight.top/article/document-intelligence-overview) |
| Content Understanding | 分析多种媒体内容类型 | [内容理解概览](https://docs.lunalight.top/article/content-understanding-overview) |
| ![Content Safety 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/content-safety.svg) Content Safety | 检测不希望出现的内容 | [内容安全概览](https://docs.lunalight.top/article/content-safety-overview) |
| ![Azure AI Search 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/search.svg) Foundry IQ（Azure AI Search） | 连接企业数据的全托管检索服务，支持全文、向量、混合检索，用于 RAG | [检索与排序](https://docs.lunalight.top/article/search-retrieval-types) |

Custom Vision 已公告计划退役，官方鼓励现有客户规划迁移。经典图像分类与物体检测可评估 Azure Machine Learning AutoML；生成式视觉可评估 Foundry 模型或 Content Understanding。迁移方向见 [Custom Vision 概述](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview)。

Image Analysis API 已宣布将退役，官方建议按场景规划迁移。替代能力见[Image Analysis 迁移指南](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)。

官方将 Anomaly Detector、Content Moderator、Language Understanding（LUIS）、Metrics Advisor、Personalizer 与 QnA Maker 列为计划退役服务。现有应用可继续使用，新应用不应采用，因此不列入服务地图。

## 产品名称对照

旧名称仍会出现在旧文档、搜索结果与旧代码中。下表列出官方页面确认的名称变化。

| 旧名称 | 当前名称 | 关系 |
| --- | --- | --- |
| Azure AI Studio、Azure AI Foundry | Microsoft Foundry | 平台品牌更名 |
| Azure AI Services | Foundry Tools | 服务品牌更名 |
| Azure AI Search | Foundry IQ（Azure AI Search） | 当前名称保留原名作为括号说明 |
| Foundry（经典）门户 | Foundry 门户 | 新版门户；基于 hub 的项目仍可在经典门户中使用 |
| Language Understanding（LUIS） | 对话式语言理解（CLU） | Azure Language 将 CLU 列为新开发的替代服务 |
| QnA Maker | 自定义问答（CQA） | Azure Language 将 CQA 列为新开发的替代服务 |

## 开发方式

| 方式 | 适合对象 | 说明 |
| --- | --- | --- |
| 客户端库与 REST API | 开发者、数据科学家 | 灵活性最高，可用多种语言调用，需要编程能力 |
| 设计器类工具 | 无代码或低代码用户 | 上手快，定制能力有限 |
| 容器部署 | 需要靠近数据部署的场景 | 部分服务可部署在本地或边缘，范围见[容器支持页](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-container-support) |
| CI/CD 集成 | 需要持续训练与发布自定义模型的团队 | 官方举例为 Speech 的 Azure DevOps 与 GitHub Actions 方案 |

## 限制

计费、免费层、TPS 上限、区域与语言支持的说明集中在 [如何选择 Azure AI 服务](https://docs.lunalight.top/article/choose-azure-ai-service) 的“限制”一节。具体数值以服务定价页与各服务官方页面为准。

## 参考来源

- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：服务列表、退役服务与开发方式。
- [What is Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)：Azure AI Studio、Azure AI Foundry 与 Azure AI Services 的当前名称，以及门户更名说明。
- [Foundry IQ（Azure AI Search）概述](https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search)：检索服务的产品名、能力与使用方式。
- [What is Custom Vision?](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview)：Custom Vision 的退役公告与支持期。
- [What is Image Analysis?](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis)：Image Analysis 4.0 弃用与退役公告。
- [Image Analysis 迁移指南](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)：按功能选择替代方案。
- [Azure Language 概览](https://learn.microsoft.com/en-us/azure/ai-services/language-service/)：LUIS 与 QnA Maker 的替代服务。
