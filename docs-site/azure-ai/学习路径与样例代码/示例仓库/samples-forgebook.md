---
title: Forgebook 配方集
slug: samples-forgebook
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
volatility: high
sources:
  - https://microsoft-foundry.github.io/forgebook/
  - https://github.com/microsoft-foundry/forgebook
read_scope: 正文已读
---

# Forgebook 配方集

Forgebook 是 Microsoft Foundry 组织维护的 Jupyter notebook 配方集，覆盖 Foundry IQ 与检索、Toolbox、智能体、模型迁移和多模态。每个配方从一个具体任务开始，读者可以把其中的模式应用到自己的项目中。

## 解决的典型问题

- 想按任务找配方，应看哪个主题？见“主题与站内页面”。
- 配方与仓库有什么区别？见“与样例仓库索引的关系”。
- 运行配方前要准备什么？见“运行与安全”。

## 主题与站内页面

完整清单与配方标题见[站点目录页](https://microsoft-foundry.github.io/forgebook/)。下表只列主题、代表配方与对应的站内页面。

| 主题 | 代表配方 | 站内页面 |
| --- | --- | --- |
| Foundry IQ 与检索 | Mastering Foundry IQ；Migrate Azure OpenAI On Your Data to Foundry IQ；BYO Vector Store: LlamaCloud Index V2 到 Azure AI Search | [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture) |
| Toolbox 与工具 | Mastering Toolboxes in Microsoft Foundry | [Toolbox](https://docs.lunalight.top/article/foundry-toolbox) |
| 智能体 | Create Your First Agent（上、下两部分）；Fix Agent Citations for Custom Azure AI Search Schemas | [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent) |
| 模型迁移 | 从旧模型迁移到新模型的配方 | [选择部署](https://docs.lunalight.top/article/foundry-choose-deployment) |
| 多模态 | 图像、语音、转写与视频生成的配方；基于 Content Understanding 置信度的人工复核 | [视觉服务概览](https://docs.lunalight.top/article/vision-overview) |

## 与样例仓库索引的关系

Forgebook 是 notebook 配方目录，与仓库型样例是不同类型的资源。仓库是完整的项目或样例，例如 [Azure-Samples/openai](https://github.com/Azure-Samples/openai) 与 [microsoft-foundry-basic](https://github.com/Azure-Samples/microsoft-foundry-basic)；配方是可以套用的单个模式。需要找仓库时，从下方“相关页面”中的开源项目索引进入。

## 运行与安全

先阅读目标 notebook 的前置条件，再按仓库 README 创建 Python 环境、安装共享依赖并启动 Jupyter。个别配方需要额外依赖。运行可能产生 Azure 费用，按配方说明清理资源。将凭据保存在 notebook 与源代码管理之外。

## 限制

- 发布范围限于 Microsoft Foundry 内部贡献者，仓库说明不接受外部配方投稿。
- 前置条件（Python 环境、Azure 资源与模型访问）因配方而异，需在每个 notebook 中查看。

## 许可与维护状态

仓库许可证为 MIT。

## 相关页面

- [开源项目索引（RAG、Agent、评测）](https://docs.lunalight.top/article/samples-open-source-index)：仓库型样例的入口，含前置与清理提示。
- [全文、向量与混合检索](https://docs.lunalight.top/article/search-retrieval-types)：对照 Foundry IQ 与检索配方的检索方式。
- [智能体的组成与执行循环](https://docs.lunalight.top/article/agents-anatomy-loop)：对照智能体配方的执行流程。
- [从 Azure OpenAI 升级到 Foundry](https://docs.lunalight.top/article/aoai-upgrade-to-foundry)：对照模型迁移配方的背景。
- [语音服务概览](https://docs.lunalight.top/article/speech-overview)：对照多模态配方中的语音能力。
- [Content Understanding 概览](https://docs.lunalight.top/article/content-understanding-overview)：对照基于置信度的人工复核。

## 参考来源

- [Forgebook 站点](https://microsoft-foundry.github.io/forgebook/)：配方目录、主题分组与配方标题。
- [forgebook 仓库](https://github.com/microsoft-foundry/forgebook)：运行步骤、前置条件说明、发布范围与许可证。
