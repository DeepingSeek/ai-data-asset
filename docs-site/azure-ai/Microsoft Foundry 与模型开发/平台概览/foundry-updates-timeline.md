---
title: 新特性与动态
slug: foundry-updates-timeline
category: Microsoft Foundry 与模型开发 > 平台概览
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: critical
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/retired-models
  - https://learn.microsoft.com/en-us/previous-versions/azure/foundry-classic/openai/concepts/assistants
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry
  - https://learn.microsoft.com/en-us/azure/foundry-classic/openai/whats-new
  - https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis
  - https://learn.microsoft.com/en-us/azure/foundry/whats-new-foundry
read_scope: 正文已读
---

# 新特性与动态

按日期查看 Foundry、Azure OpenAI 与相关服务已公告的功能变化、升级和退役安排。只收录官方页面明确标注日期的条目。

## 即将生效

| 日期 | 类别 | 内容 | 相关页面 |
| --- | --- | --- | --- |
| 2028 年 9 月 25 日 | 退役计划 | Microsoft 已公告计划退役 Custom Vision，并为现有客户提供完整支持至该日；官方建议开始迁移，可按场景评估 Azure Machine Learning AutoML、Foundry 模型目录或 Azure Content Understanding。 | [视觉服务概览](https://docs.lunalight.top/article/vision-overview) |
| 2028 年 9 月 25 日 | 退役 | Image Analysis 4.0 已弃用并将退役，退役后调用将失败。 | [用 Image Analysis 分析图片](https://docs.lunalight.top/article/image-analysis-howto) |
| 2027 年 4 月 14 日 | 退役 | gpt-4o、gpt-4o-mini、gpt-4.1、gpt-4.1-mini 与 gpt-4.1-nano 的指定版本，在 Azure 公有云退役。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2027 年 1 月 14 日 | 退役 | Azure 公有云中的 gpt-4o 指定版本推理服务退役；Global Standard 与 Data Zone Standard 部署自动升级到 gpt-5.1，Provisioned 部署需自行迁移。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2026 年 12 月 15 日 | 退役 | Azure OpenAI 的 tts、tts-hd 与 whisper 模型退役。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2026 年 11 月 30 日 | 退役 | Anthropic 的 claude-sonnet-4-5 正式版退役，替代模型为 claude-sonnet-5-5。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |

## 已生效

| 日期 | 类别 | 内容 | 相关页面 |
| --- | --- | --- | --- |
| 2026 年 11 月 19 日 | 退役 | o1、o1-pro、o3、o3-deep-research、o3-mini、o3-pro 与 o4-mini 退役，替代模型为 gpt-5.6-sol 或 gpt-5.6-terra（以部署类型与区域的可用性为准）。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2026 年 11 月 1 日（此后发布的模型） | 变更 | 对此后发布的模型，Modified Abuse Monitoring 将从未来另行公布的日期起停止提供；Microsoft 会至少提前 30 天通知。 | [数据、隐私与内容过滤](https://docs.lunalight.top/article/foundry-data-privacy-filtering) |
| 2026 年 10 月 28 日 | 退役 | gpt-image-1 退役。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2026 年 8 月 26 日 | 退役 | Assistants API 退役，迁移到 Responses API 与 Foundry Agent Service。 | [Responses API](https://docs.lunalight.top/article/aoai-responses-api) |
| 2026 年 8 月 15 日 | 退役 | MAI-Image-2 退役，替代模型为 MAI-Image-2.5。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2026 年 8 月 5 日 | 退役 | claude-opus-4-1 退役，替代模型为 claude-opus-5。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2026 年 6 月 29 日 | 退役 | gpt-5-chat、gpt-5.1-chat、gpt-5.2-chat 与 gpt-5.3-chat 退役，替代模型为 gpt-chat-latest。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2026 年 3 月 31 日 | 退役 | gpt-4o 的 Regional Standard 部署退役。 | [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle) |
| 2026 年 2 月 | 新功能 | gpt-realtime-1.5 与 gpt-audio-1.5 模型上线。 | 无 |
| 2025 年 12 月 | 新功能 | gpt-image-1.5 模型上线，需提交受限访问申请。 | 无 |
| 2025 年 12 月 | 升级 | gpt-4o-mini-transcribe 模型更新，官方称实时场景下的转写准确率与稳健性提升。 | 无 |
| 2025 年 12 月 | 升级 | gpt-realtime-mini 模型更新，指令遵循与函数调用能力与 gpt-realtime 对齐。 | 无 |
| 2025 年 12 月 | 升级 | gpt-4o-mini-tts 模型更新，官方称为多语言语音合成设定了新基准。 | 无 |
| 2025 年 3 月 31 日 | 退役 | Image Analysis 4.0 的自定义图像分类、自定义对象检测、Product Recognition、Segment API 与背景去除功能退役，调用会失败。 | [用 Image Analysis 分析图片](https://docs.lunalight.top/article/image-analysis-howto) |

## 限制

- 只收录官方页面上有确定日期的条目。官方只标注到月份的条目，日期列按月份写。
- 本时间线不是完整清单。模型退役的范围因版本、部署类型与区域而异，以官方退役时间表和公告为准。
- Foundry 月度 What's new 页面按月份汇总新增或更新文章，没有为每条更新标注具体日期，因此未纳入按日期排序的时间线。

## 参考来源

- [Data, privacy, and security for Foundry Models sold by Azure](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)：修改滥用监控的适用范围与通知期限。
- [Model retirement schedule](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule)：gpt-4o、gpt-4.1、gpt-5 系列、o 系列及 Anthropic 等模型的退役日期与替代模型。
- [Retired Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/retired-models)：gpt-5-chat 系列等已退役模型的日期与替代模型。
- [Azure OpenAI Assistants API concepts (classic)](https://learn.microsoft.com/en-us/previous-versions/azure/foundry-classic/openai/concepts/assistants)：Assistants API 退役状态与替代方案。
- [Authentication and authorization in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry)：Assistants API 退役日期。
- [What's new in Azure OpenAI in Microsoft Foundry Models (classic)](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/whats-new)：2025 年 12 月至 2026 年 2 月的模型上线与更新。
- [What is Custom Vision?](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview)：Custom Vision 的完整支持截止日期与迁移方向。
- [What is Image Analysis?](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis)：Image Analysis 4.0 的退役日期，以及 2025 年 3 月 31 日退役的 API 与功能。
- [What's new in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/whats-new-foundry)：月度文章更新，条目没有具体日期，未收录。
