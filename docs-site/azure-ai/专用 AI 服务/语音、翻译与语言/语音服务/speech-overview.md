---
title: 语音服务概览
slug: speech-overview
category: 专用 AI 服务 > 语音、翻译与语言 > 语音服务
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/speech-service/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/speech-service/fast-transcription-create
  - https://learn.microsoft.com/en-us/azure/ai-services/speech-service/regions
read_scope: 正文已读
---

# 语音服务概览

![Speech 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/speech.svg)

要把语音转成文字，先看音频是边说边出字，还是已经录好的文件。边说边出字（字幕、实时记录）选实时转写。已录好的文件选快速转写；大量录音可以异步处理，选批量转写。

## 适用与不适用

| 形态 | 适用 | 不适用 |
| --- | --- | --- |
| 实时转写（流式） | 字幕、会议或通话中的实时文字 | 录音已经存在，且不需要即时结果 |
| 快速转写（预先录制的文件） | 处理预先录制的音频文件 | 文件数量多，可以异步处理（改用批量转写） |
| 批量转写（异步） | 大量录音，结果可以稍后取回，例如每日通话录音的转写 | 需要同步返回结果，或需要在通话中使用结果 |

## 权衡

- **时效与处理方式**：实时转写会返回中间结果，应用需要处理流式结果的更新。
- **基础模型与自定义语音模型**：先用基础模型测试。环境噪声或行业术语影响识别时，可评估自定义语音模型；数据要求与可用条件见[官方概览页](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/overview)。
- **云端与容器**：可部署在云端，也可以通过容器部署到需要留在本地或边缘运行的环境。

![来源：What Is Azure Speech?](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/media/overview/speech-delivery-presence.png)

## 选择路径

1. 音频是实时产生的流，还是已经录好的文件？实时流选实时转写。
2. 已录好的文件：需要同步结果，选快速转写；文件多且可以异步处理，选批量转写。批量转写通过 REST API 提交，结果异步取回。
3. 术语或背景噪声影响识别：先用基础模型测试，结果不足时再评估自定义语音模型。
4. 通话录音的批量分析，见[客户服务通话的分析流水线](https://docs.lunalight.top/article/call-analysis-after-call)。
5. 需要判断音频里说的是哪种语言，用 Speech 的语言识别。判断文本是哪种语言，用语言服务的语言检测。两者的边界见[语言服务概览](https://docs.lunalight.top/article/language-overview)。

![图：按音频是否实时、是否需要同步结果选择转写形态，识别质量不足时再评估自定义语音模型](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/speech-overview-01.png)

## 参考实现入口

- [语音转文字快速开始](https://docs.lunalight.top/article/speech-to-text-quickstart)：上手步骤与最小示例。
- [Speech SDK 示例仓库](https://github.com/Azure-Samples/cognitive-services-speech-sdk)：语音转文本、语音合成与语音翻译的 SDK 与 REST 示例，其中包含批量转写示例。

## 限制

- 支持的语言与区域，以[官方概览页](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/overview)及其链接的[区域支持页](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/regions)为准。
- 自定义语音模型与其他语音能力的可用条件和支持范围，以[官方概览页](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/overview)及对应功能页为准。
- 负责任 AI 相关的透明度说明与使用限制分布在多个子页面，入口见官方概览页。

## 参考来源

- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：页面中服务图标的来源。

- [What Is Azure Speech?](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/overview)：能力范围、转写形态、部署位置与负责任 AI 入口。
- [快速转写](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/fast-transcription-create)：预录音频的同步处理方式与适用场景。
- [Speech 区域支持](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/regions)：区域与功能可用性。
