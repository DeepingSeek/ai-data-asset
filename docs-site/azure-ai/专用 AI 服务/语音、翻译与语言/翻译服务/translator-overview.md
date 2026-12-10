---
title: 翻译服务概览
slug: translator-overview
category: 专用 AI 服务 > 语音、翻译与语言 > 翻译服务
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/how-to/migrate-to-2026-06-06
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/2026-06-06/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/foundry/adaptive-custom-translation
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/custom-translator/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/language-support
read_scope: 正文已读
---

![Translator 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/translator.svg)

应用需要多语言文本时可选择 Azure Translator 文本翻译；批量翻译文件并保留格式时选择异步文档翻译；需要领域术语或风格时评估自定义翻译。语音实时互译应选择语音服务，文本翻译的 Python 调用见[翻译快速开始](https://docs.lunalight.top/article/translator-quickstart)。

## 解决的典型问题

- 应用需要在多种语言之间实时翻译文本，该用哪种开发方式？见“开发方式选择”。
- 需要保留格式地批量翻译 Word、PDF 等文档，该用哪项功能？见“功能与开发方式”。
- 译文需要符合行业术语或品牌风格，该怎么做？见“开发方式选择”。

## 功能与开发方式

| 功能 | 说明 | 开发方式 | 官方入口 |
| --- | --- | --- | --- |
| 文本翻译（新接口） | 可指定大语言模型，支持自适应自定义翻译，请求参数更丰富 | REST API | [新版 API 概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/2026-06-06/overview) |
| 文本翻译（经典接口） | 实时文本翻译，可创建动态词典，并可标记不翻译的内容 | REST API、SDK、容器 | [Translator 概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview) |
| 文档翻译（异步） | 批量翻译，保留原文档结构与格式，需要 Azure Blob 存储 | REST API、SDK、容器 | [Translator 概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview) |
| 文档翻译（同步） | 单个文件翻译，可附带词汇表文件，无需 Blob 存储 | REST API、门户、容器 | [Translator 概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview) |
| 自适应自定义翻译 | 用已对齐的源语与目标语句对构建自适应数据集 | Foundry playground 与新版文本 REST API；数据集管理 REST API | [自适应自定义翻译](https://learn.microsoft.com/en-us/azure/ai-services/translator/foundry/adaptive-custom-translation) |
| Custom Translator | 为领域术语与风格构建自定义模型，可创建短语或句子词典 | Custom Translator 门户 | [Custom Translator 概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/custom-translator/overview) |

新接口与经典接口的版本对应关系见[迁移指南](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/how-to/migrate-to-2026-06-06)。自适应翻译 playground、数据集生命周期管理 API 的状态和支持范围见[自适应翻译说明](https://learn.microsoft.com/en-us/azure/ai-services/translator/foundry/adaptive-custom-translation)。

## 开发方式选择

| 目标 | 推荐 |
| --- | --- |
| 无代码试译文本或同步翻译文件 | Microsoft Foundry 门户 |
| 在应用中调用文本翻译 | REST API 或文本翻译 SDK |
| 批量翻译大量文档 | 文档翻译（异步），需准备 Blob 存储 |
| 需要行业术语或风格 | Custom Translator 或自适应自定义翻译 |
| 语音之间的实时互译 | 语音服务的语音翻译，见[语音服务概览](https://docs.lunalight.top/article/speech-overview) |

## 限制

- 支持的语言与方言清单见[语言支持页](https://learn.microsoft.com/en-us/azure/ai-services/language-support)。
- 自适应自定义翻译的数据量要求、请求限制、速率与并发限制，见[官方概览页](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview)中链接的服务限额页。
- 新接口可指定的大语言模型，以[官方概览页](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview)为准。

## 参考来源

- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：页面中服务图标的来源。

- [Azure Translator 概览（What is Azure Translator in Foundry Tools?）](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview)：文本、文档与自定义翻译的功能入口。
- [文本翻译迁移指南](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/how-to/migrate-to-2026-06-06)：新接口与经典接口的对应关系。
- [Translator 新版 API 概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/2026-06-06/overview)：新版 API 状态、自适应自定义翻译与模型选项。
- [自适应自定义翻译](https://learn.microsoft.com/en-us/azure/ai-services/translator/foundry/adaptive-custom-translation)：门户与 API 状态、数据集与输入要求。
- [Custom Translator 概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/custom-translator/overview)：领域术语和自定义神经翻译模型。
- [语言支持](https://learn.microsoft.com/en-us/azure/ai-services/language-support)：支持的语言与方言。
