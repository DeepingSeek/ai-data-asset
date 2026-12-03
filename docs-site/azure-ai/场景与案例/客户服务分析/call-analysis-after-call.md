---
title: 客户服务通话的分析流水线
slug: call-analysis-after-call
category: 场景与案例 > 客户服务分析
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/call-center-openai-analytics
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-conversation-pii
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/
read_scope: 正文已读
---

# 客户服务通话的分析流水线

通话结束后要分析通话原因、情绪和投诉趋势时，可用批量分析流水线处理录音。流程由定时任务或文件到达触发，依次完成转写、个人信息脱敏、模型分析和结果汇总，再写入报表与 CRM。坐席需要在通话中获得提示或介入时，应选择实时语音方案。

## 典型条件

适用于通话结束后分析原因分布、情绪变化与投诉趋势的场景。若转写文本要送入语言模型，先执行个人信息脱敏。

不适用于：

- 坐席在通话中需要提示，或系统需要在通话中引导客户。改用实时方案，见“相关方案”。
- 只需要把录音转成文字存档，不做意图、情绪或摘要分析。使用批量转写即可。

## 数据流

1. 电话系统录制通话，把音频上传到 Blob 存储。
2. Azure Functions 通过定时触发（处理一段时间内累积的文件）或 Blob 触发（文件到达时）启动批处理应用。
3. 路径一（转写后分析）：
   1. 调用语音批量转写，得到带说话人区分的文本。原始转写文件可选择保存。
   2. 用语言服务的会话 PII 检测识别并脱敏转写文本。
   3. 脱敏后的文本交给语言模型，完成意图与情绪判断、实体抽取和摘要。
4. 路径二（预置分析器）：音频交给 Content Understanding 的通话中心音频分析器，同时得到转写、说话人区分、摘要、情绪与实体。场景需要时，应用再对结果做一次自定义脱敏。
5. 应用把结果写入存储。Power BI 展示分析指标，CRM 显示每通电话的原因与摘要，供坐席查看。

![图：通话分析的两条处理路径：录音上传后，路径一依次转写、脱敏并交给语言模型分析，路径二由通话中心分析器直接输出，结果汇入报表与 CRM（自绘）](../../../../assets/diagrams/export/call-analysis-after-call-01.png)

## 关键决策与权衡

选择批量处理还是实时处理：

| 选择 | 代价 | 适用条件 |
| --- | --- | --- |
| 批量分析（本流水线） | 结果在通话结束后生成，坐席在通话中无法使用；处理量由调度控制，不占用通话链路 | 目标是趋势与复盘，结果可以晚于通话 |
| 实时分析 | 需要低延迟的语音链路与中间结果处理 | 坐席或客户需要在通话中使用结果 |

再确定分析路径：

| 做法 | 代价 | 适用条件 |
| --- | --- | --- |
| 路径一：转写、脱敏、语言模型 | 需要组合三类服务，并自行维护提示词与输出结构 | 分析维度需要频繁调整，或同一份文本要做多种分析 |
| 路径二：预置通话中心分析器 | 组件少，输出结构由分析器定义；如需脱敏，应用要额外实现 | 分析维度与预置输出接近，团队希望少维护流程 |
| 只用语音转写与语言服务脱敏，不接生成式模型 | 没有生成式模型提供的摘要与灵活抽取 | 只需要转写与脱敏，不需要生成式摘要 |

## 成本驱动因素

- 音频总时长，以及分析器或语言模型消耗的 token 量。
- 并发请求数。并发越高，同一时段内的处理量越大。
- 处理后存储的数据量与保留时长。
- 部署区域。
- 脱敏与输出护栏的调用量，随转写文本量增加。
- 人工抽检的比例。抽检越多，人工复核的成本越高。

费用估算方法见[成本估算方法](../../架构与选型/成本与容量/cost-estimation-method.md)。

## 相关方案

- 需要在通话中介入：见[语音服务概览](../../专用%20AI%20服务/语音、翻译与语言/语音服务/speech-overview.md)的转写形态选择。
- 脱敏的输入形态与能力边界：见[语言服务概览](../../专用%20AI%20服务/语音、翻译与语言/语言服务/language-overview.md)。
- 实时语音坐席的构建方式：见[Foundry 语音代理](../../Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-voice-agent.md)。

## 参考实现

- 语音转写：[语音转文字快速开始](../../专用%20AI%20服务/语音、翻译与语言/语音服务/speech-to-text-quickstart.md)。批量转写的完整操作见官方[批量转写文档](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/batch-transcription)。
- PII 脱敏：[对话中的个人身份信息检测与脱敏](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-conversation-pii)。
- 语言分析：[语言服务快速开始](../../专用%20AI%20服务/语音、翻译与语言/语言服务/language-quickstart.md)。
- 预置分析器：[内容理解概览](../../专用%20AI%20服务/文档与内容理解/content-understanding-overview.md)。
- 示例：[示例仓库索引](../../MVP%20实验室与资源/示例仓库/samples-forgebook.md)中的多模态配方，组合了语音转写与人工复核。

## 失败模式与验收

| 风险 | 表现 | 检查方法 |
| --- | --- | --- |
| 脱敏遗漏 | 个人信息进入模型或报表 | 抽样对比脱敏前后文本 |
| 转写错误 | 说话人混淆，专有名词识别错误，下游分析随之出错 | 抽样对比录音与转写文本 |
| 分类漂移 | 意图或情绪标签随模型或分析器版本变化 | 用固定样本集做回归；分析器复制一份并固定版本 |
| 结果晚于需要 | 分析结果到达时，报表或 CRM 的使用时机已过 | 确认业务需要的时效；为处理超时设置告警 |
| 用量超出预期 | 音频时长增长导致费用与处理时间上升 | 按音频时长监控用量，并与预算对照 |

验收标准：

- 固定样本集的意图与情绪标签与人工标注的一致率达到业务方约定的阈值。
- 抽样的脱敏结果中没有未处理的个人信息。
- 报表与 CRM 中的通话原因与录音内容一致（抽样比对）。

评测方法见[评测指标与方法](../../评测与运行治理/应用与智能体评测/eval-metrics-methods.md)。

## 限制

- 本流水线在通话结束后批量处理，不提供近实时分析。
- Conversation PII 服务的适用条件与限制见[官方页面](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-conversation-pii)。
- 预置分析器定义变化可能改变输出结构；复制并固定分析器版本可降低此类变化带来的影响。

## 参考来源

- [呼叫中心数据分析架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/call-center-openai-analytics)：批量流水线的组件、两条处理路径与替代方案。
- [对话中的个人身份信息检测与脱敏](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-conversation-pii)：对话文本与语音转写的 PII 检测、脱敏与音频时间信息。
- [AI 与机器学习架构方案](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/)：架构中心 AI 与机器学习方案的分类入口。
