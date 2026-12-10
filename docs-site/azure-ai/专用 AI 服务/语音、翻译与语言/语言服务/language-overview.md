---
title: 语言服务概览
slug: language-overview
category: 专用 AI 服务 > 语音、翻译与语言 > 语言服务
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/concepts/foundry-tools-agents
read_scope: 正文已读
---

# 语言服务概览

![Language 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/language.svg)

要从文本中识别个人信息、判断语言或抽取实体，选择语言服务中对应的功能。音频转写与音频语言识别使用[语音服务](https://docs.lunalight.top/article/speech-overview)。

## 适用与不适用

适用：

- 文本中有需要识别或脱敏的个人信息，并且要在文本送入模型或存储前处理。
- 需要判断文本是哪种语言或方言，或从文本抽取常见类别的实体。

不适用：

- 输入是音频。语音转写与音频语言识别见[语音服务概览](https://docs.lunalight.top/article/speech-overview)。
- 需要翻译文本或文档。见[翻译服务概览](https://docs.lunalight.top/article/translator-overview)。

## 权衡

预构建命名实体识别（NER）不需要训练，类别由服务定义。自定义 NER 使用标注数据训练，类别由用户定义。个人身份信息（PII）检测的类别和配置选项见[官方 PII 概览](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/overview)；应用需要验证识别和脱敏结果。

## 选择路径

| 目标 | 推荐功能 | 输入 | 能否定制 |
| --- | --- | --- | --- |
| 检测并脱敏个人信息 | PII 检测 | 文本、对话转写、原生文档 | 配置选项见官方 PII 概览 |
| 判断文本是哪种语言或方言 | 语言检测 | 文本 | 否 |
| 抽取常见类别的实体，不想建模 | 预构建 NER | 非结构化文本 | 否 |
| 抽取按自有数据定义的类别 | 自定义 NER | 非结构化文本 | 是，需要训练 |
| 从临床或医疗文本抽取健康信息 | 医疗文本分析 | 非结构化文本 | 否 |

## PII 检测的能力边界

- **识别对象**：与个人相关的实体。输入可以是文本、对话（聊天记录或语音转写文本），也可以是文档；格式支持见 [PII 概览](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/overview)。
- **输出用途**：识别结果交给应用，用于脱敏或后续处理。
- **脱敏位置**：脱敏应放在文本送入语言模型之前，通话分析参考架构即按此顺序设计。模型输出中的个人信息需要另行配置个人数据护栏。
- **转写质量**：对话输入来自语音转写时，转写错误会导致个人信息漏检或误检。需要抽样比对转写文本。

![来源：What is Azure Language in Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/language-service/media/overview/text-pii.png)

![图：语音转写的对话文本先经 PII 检测与脱敏，脱敏后再送入语言模型](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/language-overview-01.png)

## 边界：语言检测与语音语言识别

两者都判断“语言”，但输入不同，不能互相替代。

| 场景 | 选择 |
| --- | --- |
| 分析文字的含义、实体、敏感信息 | Language |
| 判断文本是哪种语言 | Language 的语言检测 |
| 判断音频中说的是哪种语言 | Speech 的语言识别，见[语音服务概览](https://docs.lunalight.top/article/speech-overview) |
| 翻译文本或文档 | Translator，见[翻译服务概览](https://docs.lunalight.top/article/translator-overview) |
| 处理音频、语音转写或语音合成 | Speech，见[语音服务概览](https://docs.lunalight.top/article/speech-overview) |

## 遗留能力与智能体工具

- **遗留能力**：对话语言理解、自定义文本分类、问答、情感分析与观点挖掘、摘要等。官方标注为现有实现提供支持。新项目先评估核心能力，完整列表见[官方概览页](https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview)。
- **智能体工具**：Azure Language MCP 服务器提供远程与本地两种方式；另有意图路由智能体与精确问答智能体两个预构建智能体。其状态和要求见[工具与智能体页面](https://learn.microsoft.com/en-us/azure/ai-services/language-service/concepts/foundry-tools-agents)。

## 参考实现入口

- [语言服务快速开始](https://docs.lunalight.top/article/language-quickstart)：文本分析的上手步骤。
- [对话 PII 脱敏操作指南](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-conversation-pii)：对话文本的脱敏操作。
- [客户服务通话的分析流水线](https://docs.lunalight.top/article/call-analysis-after-call)：转写、脱敏、模型分析的组合方式。

## 限制

- 功能的可用状态、智能体工具的可用状态，以及支持的语言、方言、区域与容器可用性，以[官方概览页](https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview)及其链接的功能页为准。
- 定价与配额以官方概览页链接的定价信息为准。

## 参考来源

- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：页面中服务图标的来源。

- [What is Azure Language in Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview)：核心能力、遗留能力、选型表与智能体工具。
- [PII 检测概览](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/overview)：PII 检测的功能说明入口。
- [Azure Language 工具和智能体](https://learn.microsoft.com/en-us/azure/ai-services/language-service/concepts/foundry-tools-agents)：MCP 服务器与智能体的状态、形式及前提。
