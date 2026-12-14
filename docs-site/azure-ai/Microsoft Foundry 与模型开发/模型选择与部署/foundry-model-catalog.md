---
title: 模型目录与可用模型
slug: foundry-model-catalog
category: Microsoft Foundry 与模型开发 > 模型选择与部署
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: reference-card
volatility: critical
sources:
  - https://ai.azure.com/catalog/models
read_scope: 仅元数据
---

模型目录中的每个模型都对应一种任务类型，例如对话、语音、图像或视频。下面按任务类型列出目录首页默认显示的模型，模型名前为发布方标识，下方标注任务类型。选型标准见 [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)，部署方式见 [部署类型](https://docs.lunalight.top/article/foundry-deployment-types)。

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

列表按任务类型分组排列，每行三个模型。

|  |  |  |
| --- | --- | --- |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-6.2-astra<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-6.2-sol<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-6.1-terra<br><sub>chat-completion</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-6.1-sol<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-6-sol<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-6-luna<br><sub>chat-completion</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-6-astra<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-5.6-sol<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-5.6-luna<br><sub>chat-completion</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-5.6-terra<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-chat-latest<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/mistral.svg" alt="Mistral AI 标识" width="18"> mistral-large-4-latest<br><sub>chat-completion</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/moonshot.svg" alt="Moonshot AI 标识" width="18"> Kimi-K3.1-Pro<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/moonshot.svg" alt="Moonshot AI 标识" width="18"> Kimi-K2.7-Code<br><sub>chat-completion</sub> | FW-Kimi-K3<br><sub>chat-completion</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/deepseek-color.svg" alt="DeepSeek 标识" width="18"> DeepSeek-V4.1-Flash-1017<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/deepseek-color.svg" alt="DeepSeek 标识" width="18"> FW-DeepSeek-V4.1-Flash<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/xai.svg" alt="xAI 标识" width="18"> grok-4.7<br><sub>chat-completion</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/xai.svg" alt="xAI 标识" width="18"> grok-4.6<br><sub>chat-completion</sub> | FW-GLM-5.3<br><sub>chat-completion</sub> | FW-GLM-5.3-Flash<br><sub>chat-completion</sub> |
| muse-glimmer-30b<br><sub>chat-completion</sub> | FW-Muse-Glimmer-30B<br><sub>chat-completion</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/azureai-color.svg" alt="Microsoft AI 标识" width="18"> MAI-Thinking-1<br><sub>chat-completion</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-fable-5-2<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-fable-5-2-fast<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-fable-5-1<br><sub>messages</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-fable-5<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-opus-5-5<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-opus-5-5-fast<br><sub>messages</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-opus-5<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-opus-4-8<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-sonnet-5<br><sub>messages</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-haiku-5-5<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-mythos-5-2<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-mythos-5-2-fast<br><sub>messages</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-mythos-5-1<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/anthropic.svg" alt="Anthropic 标识" width="18"> claude-mythos-5<br><sub>messages</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-realtime-2.1<br><sub>audio-generation</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg" alt="OpenAI 标识" width="18"> gpt-realtime-2.1-mini<br><sub>audio-generation</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/azureai-color.svg" alt="Microsoft AI 标识" width="18"> MAI-Voice-2<br><sub>text-to-speech</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/azureai-color.svg" alt="Microsoft AI 标识" width="18"> MAI-Transcribe-1.5<br><sub>automatic-speech-recognition</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/azureai-color.svg" alt="Microsoft AI 标识" width="18"> MAI-Image-2.7<br><sub>text-to-image</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/azureai-color.svg" alt="Microsoft AI 标识" width="18"> MAI-Image-2.7-Flash<br><sub>text-to-image</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/fal-color.svg" alt="Fal 标识" width="18"> Fal-Kling-V3-Pro<br><sub>video-generation</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/fal-color.svg" alt="Fal 标识" width="18"> Fal-LTX-2.5-Pro<br><sub>video-generation</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/fal-color.svg" alt="Fal 标识" width="18"> Fal-LTX-2.5-Fast<br><sub>video-generation</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/fal-color.svg" alt="Fal 标识" width="18"> Fal-MiniMax-H3-Max<br><sub>video-generation</sub> |
| <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/fal-color.svg" alt="Fal 标识" width="18"> Fal-MiniMax-H3-Max-Turbo<br><sub>video-generation</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/microsoft-color.svg" alt="Microsoft 标识" width="18"> Microsoft-Decision-1.1<br><sub>text-classification</sub> | <img src="https://unpkg.com/@lobehub/icons-static-svg@latest/icons/microsoft-color.svg" alt="Microsoft 标识" width="18"> Microsoft-Decision-1<br><sub>text-classification</sub> |

## 限制

- 本列表只包含目录首页的模型，不是完整目录。目录中的模型数量远多于此，并分页显示，需要的模型请在官方目录中筛选。
- 目录中显示的模型不代表在所有区域与部署类型中都可用。区域与部署类型的对应关系见 [部署类型](https://docs.lunalight.top/article/foundry-deployment-types)。
- 模型上下线较快，模型名与访问条件以官方目录页为准。
- 发布方标识来自第三方图标包，地址指向 `latest` 版本，图标可能随包更新而变化。标识的商标归各发布方所有，不代表发布方的官方授权。未标注发布方的模型不显示标识。
- 配额与计费见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) 与 [计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。
- 中国区的模型与部署可用性不在本页范围内，以官方区域页面为准。

## 相关页面

- [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)
- [部署类型](https://docs.lunalight.top/article/foundry-deployment-types)
- [如何选择部署方式](https://docs.lunalight.top/article/foundry-choose-deployment)
- [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)
- [计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)
- [模型路由（Model Router）](https://docs.lunalight.top/article/foundry-model-router)

## 参考来源

- [Azure AI Foundry 模型目录](https://ai.azure.com/catalog/models)：模型名称与任务类型。覆盖范围：目录首页第一页的模型卡片列表，未逐个打开模型详情页。
- [@lobehub/icons-static-svg 图标包（unpkg）](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openai.svg)：发布方标识的 SVG 来源，本页引用其中的 OpenAI、Anthropic、Mistral、Moonshot AI、DeepSeek、xAI、Microsoft、Microsoft AI（azureai）与 Fal 图标。图标包为第三方整理，并非发布方官方发布。
- [lobehub/lobe-icons 仓库](https://github.com/lobehub/lobe-icons)：图标包的官方源码仓库，图标的维护与更新在此进行。
