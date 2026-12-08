---
title: 模型目录与可用模型
slug: foundry-model-catalog
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-07
content_role: reference-card
volatility: critical
sources:
  - https://ai.azure.com/catalog/models
read_scope: 仅元数据
---

模型目录中的每个模型都对应一种任务类型，例如对话、语音、图像或视频。下面的表格按任务类型整理目录首页默认显示的模型，并注明发布方。选型标准见 [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)，部署方式见 [部署类型](https://docs.lunalight.top/article/foundry-deployment-types)。

## 解决的典型问题

1. 目录中的模型分属哪类任务，例如对话、语音、图像、视频或文本分类。见[任务类型](#任务类型)与[模型列表](#模型列表)。
2. 某个模型能否在目标区域与部署类型中使用。见[限制](#限制)。
3. 模型的最新上线情况与访问条件以官方目录为准。

## 任务类型

| 标签 | 含义 |
| --- | --- |
| chat-completion | 对话补全，文本输入、文本输出 |
| messages | 消息（Messages）接口形式，本页中的 Claude 系列模型使用此形式 |
| audio-generation | 音频生成，本页中为实时语音类模型 |
| text-to-speech | 文本转语音 |
| automatic-speech-recognition | 语音转文字 |
| text-to-image | 文本生成图像 |
| video-generation | 视频生成 |
| text-classification | 文本分类 |

## 模型列表

发布方依模型名归类，页面未标注的记为“未标注”。列表按任务类型分组排列。

| 模型 | 发布方 | 任务类型 |
| --- | --- | --- |
| gpt-6.2-astra | OpenAI | chat-completion |
| gpt-6.2-sol | OpenAI | chat-completion |
| gpt-6.1-terra | OpenAI | chat-completion |
| gpt-6.1-sol | OpenAI | chat-completion |
| gpt-6-sol | OpenAI | chat-completion |
| gpt-6-luna | OpenAI | chat-completion |
| gpt-6-astra | OpenAI | chat-completion |
| gpt-5.6-sol | OpenAI | chat-completion |
| gpt-5.6-luna | OpenAI | chat-completion |
| gpt-5.6-terra | OpenAI | chat-completion |
| gpt-chat-latest | OpenAI | chat-completion |
| mistral-large-4-latest | Mistral | chat-completion |
| Kimi-K3.1-Pro | Moonshot AI | chat-completion |
| Kimi-K2.7-Code | Moonshot AI | chat-completion |
| FW-Kimi-K3 | 未标注 | chat-completion |
| DeepSeek-V4.1-Flash-1017 | DeepSeek | chat-completion |
| FW-DeepSeek-V4.1-Flash | DeepSeek | chat-completion |
| grok-4.7 | xAI | chat-completion |
| grok-4.6 | xAI | chat-completion |
| FW-GLM-5.3 | 未标注 | chat-completion |
| FW-GLM-5.3-Flash | 未标注 | chat-completion |
| muse-glimmer-30b | 未标注 | chat-completion |
| FW-Muse-Glimmer-30B | 未标注 | chat-completion |
| MAI-Thinking-1 | Microsoft AI | chat-completion |
| claude-fable-5-2 | Anthropic | messages |
| claude-fable-5-2-fast | Anthropic | messages |
| claude-fable-5-1 | Anthropic | messages |
| claude-fable-5 | Anthropic | messages |
| claude-opus-5-5 | Anthropic | messages |
| claude-opus-5-5-fast | Anthropic | messages |
| claude-opus-5 | Anthropic | messages |
| claude-opus-4-8 | Anthropic | messages |
| claude-sonnet-5 | Anthropic | messages |
| claude-haiku-5-5 | Anthropic | messages |
| claude-mythos-5-2 | Anthropic | messages |
| claude-mythos-5-2-fast | Anthropic | messages |
| claude-mythos-5-1 | Anthropic | messages |
| claude-mythos-5 | Anthropic | messages |
| gpt-realtime-2.1 | OpenAI | audio-generation |
| gpt-realtime-2.1-mini | OpenAI | audio-generation |
| MAI-Voice-2 | Microsoft AI | text-to-speech |
| MAI-Transcribe-1.5 | Microsoft AI | automatic-speech-recognition |
| MAI-Image-2.7 | Microsoft AI | text-to-image |
| MAI-Image-2.7-Flash | Microsoft AI | text-to-image |
| Fal-Kling-V3-Pro | Fal | video-generation |
| Fal-LTX-2.5-Pro | Fal | video-generation |
| Fal-LTX-2.5-Fast | Fal | video-generation |
| Fal-MiniMax-H3-Max | Fal（MiniMax） | video-generation |
| Fal-MiniMax-H3-Max-Turbo | Fal（MiniMax） | video-generation |
| Microsoft-Decision-1.1 | Microsoft | text-classification |
| Microsoft-Decision-1 | Microsoft | text-classification |

## 限制

- 本列表只包含目录首页的模型，不是完整目录。目录中的模型数量远多于此，并分页显示，需要的模型请在官方目录中筛选。
- 目录中显示的模型不代表在所有区域与部署类型中都可用。区域与部署类型的对应关系见 [部署类型](https://docs.lunalight.top/article/foundry-deployment-types)。
- 模型上下线较快，模型名与访问条件以官方目录页为准。
- 配额与计费见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) 与 [计费与成本](https://docs.lunalight.top/article/aoai-billing-cost)。
- 中国区的模型与部署可用性不在本页范围内，以官方区域页面为准。

## 相关页面

- [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)
- [部署类型](https://docs.lunalight.top/article/foundry-deployment-types)
- [如何选择部署方式](https://docs.lunalight.top/article/foundry-choose-deployment)
- [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)
- [计费与成本](https://docs.lunalight.top/article/aoai-billing-cost)

## 参考来源

- [Azure AI Foundry 模型目录](https://ai.azure.com/catalog/models)：模型名称、发布方与任务类型。覆盖范围：目录首页第一页的模型卡片列表，未逐个打开模型详情页。
