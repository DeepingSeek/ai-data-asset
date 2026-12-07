---
title: 内容理解概览
slug: content-understanding-overview
category: 专用 AI 服务 > 文档与内容理解
type: Post
status: Published
last_synced_at: 2026-11-30
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/guardrails
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api
read_scope: 正文已读
content_role: reference-card
volatility: high
---

# 内容理解概览

Azure Content Understanding（属于 Foundry Tools）使用生成式 AI 处理文档、图像、视频与音频，并按用户定义的输出格式生成结果，便于接入自动化与分析流程。

## 解决的典型问题

- 文档、图像、音频与视频如何变成业务流程可用的字段？见“核心组件”。
- 不写复杂提示词，能否稳定抽取字段？见“核心组件”中的字段抽取。
- 如何判断结果是否可信？见“核心组件”中的置信度与源定位。复核流程见[文档处理场景](https://docs.lunalight.top/article/scenario-document-processing)。

Content Understanding 通过 schema 定义字段，抽取、分类或生成字段值。文档分析器可配置字段置信度与源定位，帮助复核结果。

## 核心组件

| 组件 | 作用 |
| --- | --- |
| 输入（Inputs） | 文档、图像、视频、音频 |
| 分析器（Analyzer） | 定义内容处理方式：抽取设置、字段 schema 与模型部署；分为预置分析器与自定义分析器 |
| 内容抽取（Content extraction） | 将输入转为规范化文本与元数据，包括 OCR、版面元素、表格、公式；音频与视频还包括语音转写 |
| 切分（Segmentation） | 按逻辑把文档或视频切为段落或场景，通过分析器 schema 中的 `enableSegment` 配置 |
| 字段抽取（Field extraction） | 三种方式：Extract（按原文抽取，仅文档）、Classify（从预定义类别中分类）、Generate（生成内容，如摘要） |
| 置信度（Confidence scores） | 字段级置信度，含义与解读见[文档智能概览](https://docs.lunalight.top/article/document-intelligence-overview) |
| 源定位（Grounding） | 标出每个值在源内容中的位置 |
| 输出（Structured output） | Markdown（用于检索）或符合 schema 的 JSON（用于自动化与分析） |

![Content Understanding 框架示意图](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/media/overview/content-understanding-framework-2025.png)

来源：What is Azure Content Understanding in Foundry Tools?

## 与文档智能的分工

文档智能的预置与自定义模型选型，见[文档智能概览](https://docs.lunalight.top/article/document-intelligence-overview)。智能文档处理的数据流与人工复核流程见[智能文档处理场景](https://docs.lunalight.top/article/scenario-document-processing)。

## 门户与入口

- Microsoft Foundry 门户：用于构建包含 Content Understanding 工具的智能体工作流。
- Content Understanding Studio：面向从 Document Intelligence 迁移的用户，提供分析器调优与基于标注的改进。
- 使用 Python SDK 分析示例文档，见[内容理解快速开始](https://docs.lunalight.top/article/content-understanding-quickstart)；REST API 等入口见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api)。

## 责任 AI 与护栏

Content Understanding 使用分配给 Foundry 模型部署的护栏。根据动作和严重性阈值，检测结果可能产生警告、抑制字段值，或阻止分析完成。

文档抽取内容可以保留，同时字段值被抑制。此时分析可能以 `Succeeded` 状态返回警告，但部分字段为空或缺失。自动化使用结果前，检查警告、操作状态和错误对象。

阻止级别的选择应按样本评测误拦与漏过，见[阻止级别配置](https://docs.lunalight.top/article/content-safety-block-levels)；护栏的创建与分配见[护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。

![图：内容理解护栏检测的三种结果分支，以及下游需要检查的警告、操作状态与错误对象](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/content-understanding-overview-01.png)

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 结果缺少业务字段 | 检查输入质量、分析器的字段定义和分析结果中的警告，再复核原文 |
| 抽取结果与源内容不符 | 使用源定位检查原文，对关键字段增加人工复核 |
| 处理任务失败 | 检查资源访问、默认模型部署和输入格式，并根据返回的错误排查 |

## 限制

- 输入文件的大小、格式与字段类型限制，见[服务限制](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/service-limits)。
- 计费方式以[概述](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview)中的定价说明为准。
- 护栏的配置与审批步骤以[护栏说明](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/guardrails)为准。

## 参考来源

- [What is Azure Content Understanding in Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview)：核心组件、字段抽取方式与服务限制。
- [Guardrails in Azure Content Understanding](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/guardrails)：护栏影响、警告与字段生成限制。
- [Content Understanding 快速开始](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api)：API 与 SDK 入口。
