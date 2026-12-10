---
title: 客户服务通话的分析流水线
slug: call-analysis-after-call
category: 场景与案例 > 客户服务分析
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/call-center-openai-analytics
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-conversation-pii
  - https://azure.microsoft.com/pricing/details/microsoft-foundry/
  - https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/
  - https://azure.microsoft.com/pricing/details/cognitive-services/speech-services/
  - https://azure.microsoft.com/zh-cn/pricing/details/storage/blobs/
  - https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing
  - https://prices.azure.com/api/retail/prices
  - https://azure.microsoft.com/pricing/calculator/
read_scope: 正文已读（架构页与对话 PII 页，2026-12-03 核对）；Microsoft Foundry 定价总览页未列出各服务的计费单位，计费单位以各服务定价页为准
---

# 客户服务通话的分析流水线

通话结束后按批次分析录音，得到通话原因、情绪、投诉趋势和每通电话的摘要。流水线由定时任务或文件到达触发，依次完成转写、个人信息脱敏、模型分析与结果写入，再进入报表和 CRM。坐席需要在通话中获得提示时，应改用实时语音方案。

## 解决的典型问题

- 录音量大，人工抽听覆盖不了，怎样按原因和情绪统计？见“数据流”。
- 录音中有身份证号、住址等个人信息，送入模型前怎样处理？见“数据流”中的脱敏步骤。
- 分析维度经常调整，预置分析器的输出是否够用？见“关键决策与权衡”。
- 流水线的月成本由哪些用量决定？见“成本模块”。

## 示意场景

示意场景是一家虚构的家电售后中心（假设，非真实客户）。它每天约 6,000 通电话，平均 4 分钟，即每天约 400 小时录音。管理层每周查看一次投诉原因的变化，坐席在 CRM 中查看每通电话的原因与摘要。

这个场景有两个决定：通话结束后分析即可，不需要实时结果；投诉原因的分类随售后政策调整，因此选择可自定义提示词的路径一。下文的数据流、决策与成本测算都以这个场景为例。

## 典型条件

适用于通话结束后分析原因分布、情绪变化与投诉趋势的场景。转写文本要送入语言模型之前，先做个人信息脱敏。

不适用于：

- 坐席或客户在通话中需要提示或引导。改用实时方案，见“相关页面”。
- 只需把录音转成文字存档，不做意图、情绪或摘要分析。使用批量转写即可。

## 数据流

1. 电话系统录制通话，把音频上传到 Blob 存储。
2. Azure Functions 通过定时触发（处理一段时间内累积的文件）或 Blob 触发（文件到达时）启动批处理应用。
3. 应用按场景选择一条路径。
   - 路径一（转写后分析）：
     1. 调用语音批量转写，得到带说话人区分的文本。原始转写文件可选择保存。
     2. 用语言服务的会话 PII 检测识别并脱敏转写文本。该接口每次请求提交一通对话，异步结果保留 24 小时，应用需在此之前取回并写入存储。
     3. 脱敏后的文本交给语言模型，完成意图与情绪判断、实体抽取和摘要。模型输出还需单独配置个人数据护栏检测。
   - 路径二（预置分析器）：
     1. 音频交给 Content Understanding 的通话中心音频分析器，同时得到转写、说话人区分、摘要、情绪、实体与通话类别。
     2. 场景需要时，应用对分析器的结果做一次自定义脱敏。
4. 应用把结果写入 Blob 存储。Power BI 展示分析指标，CRM 显示每通电话的原因与摘要，供坐席查看。

官方架构图给出了上下游边界：录音从电话系统进入，结果流向报表、Web 应用与 CRM。

![呼叫中心数据分析的官方架构图，来源：呼叫中心数据分析架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/_images/call-center-analytics.svg)

官方图没有区分两条路径。下图只画两条路径的差异。

![图：通话分析的两条处理路径：录音上传后，路径一依次转写、脱敏并交给语言模型分析，路径二由通话中心分析器直接输出，结果汇入报表与 CRM](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/call-analysis-after-call-01.png)

## 关键决策与权衡

### 批量还是实时

示意场景选批量。管理层看的是每周趋势，结果晚于通话结束不影响决策，坐席也不需要在通话中看到分析结果。批量处理由调度控制，不占用通话链路。实时分析需要低延迟的语音链路和中间结果处理，只有坐席或客户需要在通话中使用结果时才值得投入。

### 路径一还是路径二

| 路径 | 得到什么 | 维护成本 | 适用条件 |
| --- | --- | --- | --- |
| 路径一：转写、脱敏、语言模型 | 按提示词定义的原因、情绪与实体 | 需要组合三类服务，自行维护提示词与输出结构 | 分析维度经常调整，或同一份文本要做多种分析 |
| 路径二：预置通话中心分析器 | 分析器定义的转写、摘要、情绪与实体 | 组件少，输出结构由分析器决定；脱敏需应用自行补充 | 分析维度与预置输出接近 |

示意场景的投诉原因分类随售后政策调整，因此选路径一。如果只需要转写与脱敏、不需要生成式摘要，官方架构页还列出了不接生成式模型的替代方案。

### 模型输入前是否脱敏

录音中的身份信息会直接出现在转写文本里。路径一在送入模型前完成脱敏。路径二的分析器本身输出转写与摘要，场景需要时由应用对结果再做一次自定义脱敏。这一步不能省略，因为脱敏后的文本才是模型和报表的输入。

## 成本模块

![图：月成本的用量结构：音频时长、token、存储量与报表用户数经计费项汇入月成本；会话 PII 检测、输出护栏与通话中心分析器以灰色虚线标出，未计入](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/call-analysis-after-call-02.png)

价格为 2026-12-04 的 Azure 公开零售价，币种美元，取美国东部区域口径，不含税、折扣与协议价。用量为示意假设。月费用 = 单价 × 月用量，token 用量以百万为单位代入。实际费用以官方定价页或 Azure 定价计算器为准。Power BI Pro 的单价取自微软官网定价页，该页未标注区域。单价来源：[Azure OpenAI 服务定价](https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/)、[语音服务定价](https://azure.microsoft.com/pricing/details/cognitive-services/speech-services/)、[Blob 存储定价](https://azure.microsoft.com/zh-cn/pricing/details/storage/blobs/)、[Power BI 定价](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing)，数值取自 [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)。

| 成本项 | 计量单位 | 单价（美元） | 月用量（假设） | 月费用（美元） |
| --- | --- | --- | --- | --- |
| 语音批量转写（标准，S1） | 每音频小时 | 0.18 | 12,000 小时（6,000 通/天 × 30 天 × 4 分钟） | 2,160.00 |
| 语言模型输入（GPT-5.4 mini，全球标准） | 每 100 万输入 tokens | 0.75 | 360 百万 tokens（每通 2,000 × 18 万通） | 270.00 |
| 语言模型输出（GPT-5.4 mini，全球标准） | 每 100 万输出 tokens | 4.50 | 72 百万 tokens（每通 400 × 18 万通） | 324.00 |
| ![Azure Storage](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/storage/10086-icon-service-Storage-Accounts.svg) Blob 存储（热层，LRS，首 50 TB 档） | 每 GB 每月 | 0.0208 | 725 GB（录音 720 GB 滚动保留 30 天，文本与结果 5 GB） | 15.08 |
| Power BI Pro（按年付费） | 每用户每月 | 14.00 | 20 人 | 280.00 |
| 合计（5 项） | | | | 3,049 |

未计入：会话 PII 检测、输出护栏、路径二的通话中心分析器、Azure Functions 与 CRM 的许可费，这些项目的单价或用量以官方定价页为准。

- 语音批量转写是主要驱动项，占合计的 70.8%。音频每增加 1,000 小时，月费用增加 180 美元。
- 输出 token 是第二驱动项，占 10.6%。每通输出减少 100 token，月费用减少 81 美元。
- 只对需要分析的通话做转写与模型分析。通话量减半（每天 3,000 通）时，转写与模型费用合计减少 1,377 美元，约占合计的 45%。

## 失败模式与验收

| 风险 | 表现 | 检查方法 |
| --- | --- | --- |
| 脱敏遗漏 | 个人信息进入模型或报表 | 抽样对比脱敏前后的文本 |
| 转写错误 | 说话人混淆，专有名词识别错误，下游分析随之出错 | 抽样对比录音与转写文本 |
| 分类漂移 | 意图或情绪标签随模型或分析器版本变化 | 固定样本集做回归；分析器复制一份并固定版本 |
| 结果未取回 | 超过 24 小时未取回的 PII 结果被清除，通话缺少脱敏结果 | 为取回任务设置告警，并核对每日提交数与写入数 |
| 用量超出预期 | 音频时长增长导致费用与处理时间上升 | 按音频时长监控用量，与预算对照 |

验收标准：

- 固定样本集的意图与情绪标签与人工标注的一致率达到约定阈值。
- 抽样的脱敏结果中没有未处理的个人信息。
- 每通电话的 PII 结果在 24 小时内取回并写入存储。
- 报表与 CRM 中的通话原因与录音内容一致（抽样比对）。

## 限制

- 本流水线在通话结束后批量处理，不提供近实时分析。
- 会话 PII 检测的适用条款、支持的语言与区域，以官方页面为准。
- 会话 PII 的异步结果只保留 24 小时，需要长期留存时由应用写入存储。
- 预置分析器的定义变化可能改变输出结构，复制并固定版本可以降低影响。

## 相关页面

- [语音服务概览](https://docs.lunalight.top/article/speech-overview)：转写形态的选择，需要在通话中介入时参考。
- [语音转文字快速开始](https://docs.lunalight.top/article/speech-to-text-quickstart)：批量转写的最小调用示例。
- [语言服务概览](https://docs.lunalight.top/article/language-overview)：脱敏的输入形态与能力边界。
- [语言服务快速开始](https://docs.lunalight.top/article/language-quickstart)：语言分析的最小调用示例。
- [内容理解概览](https://docs.lunalight.top/article/content-understanding-overview)：预置分析器与自定义分析器。
- [Foundry 语音代理](https://docs.lunalight.top/article/foundry-voice-agent)：实时语音坐席的构建方式。
- [实时语音客服加速器案例](https://docs.lunalight.top/article/case-realtime-call-center-accelerator)：通话中由 AI 坐席直接回答的开源实现，成本结构与通话后分析不同。
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)：分类与抽取的评测方法。
- [示例仓库索引](https://docs.lunalight.top/article/samples-forgebook)：其中的多模态配方组合了语音转写与人工复核。

## 参考来源

- [呼叫中心数据分析架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/call-center-openai-analytics)：组件、两条处理路径、替代方案、成本因素与架构图。
- [对话中的个人身份信息检测与脱敏](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-conversation-pii)：每次请求一通对话、异步结果保留 24 小时、转写与音频时间信息，以及区域支持范围。
- [Microsoft Foundry 定价](https://azure.microsoft.com/pricing/details/microsoft-foundry/)：定价总览。各服务的计费单位需以对应定价页为准。
- [Azure OpenAI 服务定价](https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/)：成本模块中语言模型输入与输出的计费口径（GPT-5.4 mini，全球标准）。
- [语音服务定价](https://azure.microsoft.com/pricing/details/cognitive-services/speech-services/)：成本模块中语音批量转写的计费口径（标准，S1）。
- [Blob 存储定价](https://azure.microsoft.com/zh-cn/pricing/details/storage/blobs/)：成本模块中热层 LRS 存储的计费口径。
- [Power BI 定价](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing)：成本模块中 Power BI Pro 每用户每月的单价。
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)：成本模块中各单价的数值取自该零售价接口，币种美元，区域美国东部（eastus）。
- [Azure 定价计算器](https://azure.microsoft.com/pricing/calculator/)：估算入口，计算器的操作以其界面为准。
