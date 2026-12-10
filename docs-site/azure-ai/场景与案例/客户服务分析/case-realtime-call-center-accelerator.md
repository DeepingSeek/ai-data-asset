---
title: 实时语音客服加速器：电话与网页的 AI 语音坐席实现案例
slug: case-realtime-call-center-accelerator
category: 场景与案例 > 客户服务分析
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: casebook
volatility: high
sources:
  - https://github.com/Azure-Samples/realtime-call-center-accelerator
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule
  - https://prices.azure.com/api/retail/prices
read_scope: 正文已读（仓库 README 与基础设施模板，提示词与检索工具的相关段落；应用代码未逐文件核对）
---

# 实时语音客服加速器：电话与网页的 AI 语音坐席实现案例

Realtime Call Center Solution Accelerator 是 Azure 示例仓库，用 Azure Communication Services 提供电话与网页两种语音入口，用 OpenAI 实时语音模型作为 AI 坐席，并用 Azure AI Search 检索知识库回答问题。本案例说明它的组成、运行方式和成本结构，帮助团队判断是否以它为起点搭建实时语音客服。

## 场景

客户拨打服务热线或在网页上发起语音通话，询问产品使用、费用和服务政策等常见问题。AI 坐席直接用语音回答，不需要客户等待人工接听。

仓库的默认演示覆盖 Azure 产品问题，例如 App Service、Container Apps 和 Container Registry 的功能差异。知识库可以替换为企业自己的资料，系统提示也可以修改。

## 条件

典型的落地团队具备以下条件：

- 有可用的 Azure 订阅，能创建 Azure Communication Services、Azure OpenAI、AI Search 等资源，并具备相应的部署权限。
- 能够提供常见问题的知识库文件，并由业务部门负责更新。
- 电话号码需在 Azure 门户中手动购买，仓库不会自动配置。电话入口还需要在事件订阅中添加回调地址。
- 本地开发需要 ngrok 等隧道工具，因为 Azure Communication Services 必须能访问公网回调地址。

仓库的部署说明推荐 northeurope 作为主区域、swedencentral 作为 AI 资源区域。

## 方案

![图：实时语音客服加速器的 Azure 组件架构（来源：Realtime Call Center Solution Accelerator）](https://raw.githubusercontent.com/Azure-Samples/realtime-call-center-accelerator/main/assets/architecture.png)

| 组件 | 职责 |
| --- | --- |
| ![Azure Communication Services](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/other/00968-icon-service-Azure-Communication-Services.svg) Azure Communication Services | 提供电话与网页语音通道，来电通过事件订阅转发到应用 |
| ![Azure OpenAI](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/ai%20%2B%20machine%20learning/03438-icon-service-Azure-OpenAI.svg) Azure OpenAI 实时语音模型 | 以语音进行对话，按音频与文本 token 计费 |
| ![Azure AI Search](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/search.svg) Azure AI Search | 保存知识库切块与向量，为 `search` 工具提供检索结果 |
| ![Azure Storage](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/storage/10086-icon-service-Storage-Accounts.svg) Azure Storage | 保存知识库文件与可选的自定义系统提示 |
| Azure Container Apps | 运行 Python 后端与网页前端 |
| Azure Container Registry | 保存应用镜像 |
| ![Event Grid](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/integration/10206-icon-service-Event-Grid-Topics.svg) Event Grid | 把 ACS 的来电事件转发到应用的回调地址 |
| ![Log Analytics](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/analytics/00009-icon-service-Log-Analytics-Workspaces.svg) ![Application Insights](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/monitor/00012-icon-service-Application-Insights.svg) Log Analytics 与 Application Insights | 保存日志与调用追踪 |

运行时的处理顺序如下：

1. 客户通过网页或电话进入语音通道，ACS 把音频流送到后端。
2. 后端把音频转发给实时语音模型，并保持双向流式传输。客户可以随时打断 AI 坐席。
3. 模型遇到产品问题时调用 `search` 工具，从 AI Search 中取回相关片段，再用语音回答。系统提示要求模型只依据检索结果回答产品问题，不使用模型自身的知识。
4. 知识库在部署脚本运行时从 `data` 目录复制到 Storage，经索引器切块和向量化后写入 AI Search。修改知识库后需要重新运行部署脚本。

知识库与系统提示都可以在部署后调整。系统提示可以放在 Storage 的 `prompt` 容器中，文件存在时替代仓库内置的提示。

## 成本模块

价格为 2026-12-08 的 Azure 公开零售价，币种美元，取美国东部区域口径，未税、未折扣。区域与部署建议中的欧洲区域价格可能不同。用量为示例假设：每月 3,000 通电话，平均 4 分钟，即 12,000 分钟音频。每分钟音频按 600 个输入 token 与 600 个输出 token 计，这一速率是假设值，需要用部署后的实测用量替换。实际费用以 Azure 定价计算器或合同为准。

| 成本项 | 计量单位 | 单价（美元） | 月用量（示例） | 月费用（美元） |
| --- | --- | --- | --- | --- |
| 实时模型音频输入（全球，模型见“限制”一节） | 每 100 万 token | 100 | 7.2 百万 token（12,000 分钟 × 600） | 720.00 |
| 实时模型音频输出 | 每 100 万 token | 200 | 7.2 百万 token（12,000 分钟 × 600） | 1,440.00 |
| Container Apps 1 个 vCPU（活跃单价，全月） | 每 vCPU 秒 | 0.000024 | 2,628,000 秒 | 63.07 |
| Container Apps 2 GiB 内存（活跃单价，全月） | 每 GiB 秒 | 0.000003 | 5,256,000 GiB 秒 | 15.77 |
| AI Search Standard S1 | 每单位每小时 | 0.336 | 730 小时 | 245.28 |
| 容器镜像仓库 Standard | 每单位每天 | 0.6666 | 30.42 天 | 20.28 |
| 嵌入（text-embedding-3-large，全球） | 每 100 万 token | 0.13 | 1.3 百万 token（查询 0.3 + 增量 1.0） | 0.17 |
| Blob 存储热层 LRS | 每 GB 每月 | 0.0208 | 2 GB | 0.04 |
| Log Analytics 日志摄入 | 每 GB | 2.30 | 5 GB | 11.50 |
| **合计（9 项，取整）** | | | | **2,516** |

以下项目未计入合计：

- ACS 的电话号码与通话分钟费。价格接口未返回该服务的计量，本表不给出数值，需在官方定价页核对。电话通道的费用需要单独核算，可能是总成本的重要部分。
- 系统提示与检索结果等文本 token，以及实时模型的缓存命中。
- Container Apps 在闲置时段的费用。表中按活跃单价全月计算，因此 Container Apps 的数值偏高，属于上限估算。
- Event Grid 事件与网络出口流量。

费用结构：

- 实时模型的音频 token 合计 2,160 美元，占合计的 85.9%，是最大的驱动项。
- 音频 token 速率是最大的不确定项。输入与输出的速率各增加 100 token 每分钟，月费用约增加 360 美元。
- 平均通话时长每增加 1 分钟，月费用约增加 540 美元。

可以参考的降本方式：

- 在知识库覆盖的问题范围内缩短回答，减少输出 token；过长的开场白与复述也会增加音频输出。
- 对测试与演示环境，可在 `infra/core/app/web.bicep` 中把 `minReplicas`（默认 1）调整为 0，减少闲置时段的费用，但首次来电会有冷启动延迟。
- 部署后按实际音频分钟与 token 用量监控成本，并在 Azure Monitor 中设置预算与告警。

## 结果

该仓库提供可部署的参考实现，已包含网页语音对话、电话呼入、知识库检索、多语言回答和打断等功能。它用于验证实时语音的技术路径，不代表某个客户的上线结果。

业务效果需要在目标环境中测量。建议用真实的常见问题验证以下几点：

- 回答是否依据知识库，检索不到依据时是否如实说明。
- 电话呼入后能否在可接受的时间内开始对话。
- 连续通话中，打断与重新接续是否顺畅。
- 通话记录与日志中是否包含需要保护的个人信息，以及是否符合企业的留存要求。

## 限制

- 仓库自述为参考实现。代码中没有转人工的实现，企业需要自行补充转接、排队和工单能力。
- 仓库默认部署的模型版本为 2024-12-17 的实时模型。官方模型退役日程表未列出该版本，部署前需要通过 Models API 确认它在目标区域仍可用。日程表列出的替代模型是 gpt-realtime（2025-08-28），价格接口中未找到该模型的音频计量，因此本案例的价格以上表所列模型的计量为准。
- 语音与模型服务的区域覆盖、电话号码的可用地区，以官方页面为准。
- 本案例基于仓库的公开内容整理，未经部署验证，也未审计应用代码。许可证为 MIT，以仓库中的 LICENSE 文件为准。

## 相关页面

- [Foundry 语音代理](https://docs.lunalight.top/article/foundry-voice-agent)：语音坐席的构建方式与平台能力。
- [语音服务概览](https://docs.lunalight.top/article/speech-overview)：语音识别与合成能力的选择。
- [客户服务通话的分析流水线](https://docs.lunalight.top/article/call-analysis-after-call)：通话结束后的批量分析，适合不需要在通话中提示的场景。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：知识库检索与回答的组件和数据路径。
- [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：同样依赖检索的知识问答场景。

## 参考来源

- [Realtime Call Center Solution Accelerator](https://github.com/Azure-Samples/realtime-call-center-accelerator)：仓库的功能说明、部署步骤、知识库与系统提示的定制方式，以及架构图。
- [Foundry Models 退役日程](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule)：实时语音模型的版本状态与替代模型。
- [Azure Retail Prices API](https://prices.azure.com/api/retail/prices)：成本模块中各单价的数值来源，币种美元，区域美国东部（eastus）。
