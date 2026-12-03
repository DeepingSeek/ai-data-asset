---
title: Forgebook 配方集
slug: samples-forgebook
category: MVP 实验室与资源 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: reference-card
volatility: high
sources:
  - https://microsoft-foundry.github.io/forgebook/
  - https://github.com/microsoft-foundry/forgebook
read_scope: 正文已读
---

# Forgebook 配方集

Forgebook 是 Microsoft Foundry 组织维护的 Jupyter notebook 配方集，覆盖 Foundry IQ 与检索、Toolbox、智能体、模型迁移和多模态。每个配方从一个具体任务开始，读者可以把其中的模式应用到自己的项目中。

## 主题与站内对照

完整清单与配方标题见[站点目录页](https://microsoft-foundry.github.io/forgebook/)。下表只列主题、代表配方与对应的站内页面。

| 主题 | 代表配方 | 站内对照 |
| --- | --- | --- |
| Foundry IQ 与检索 | Mastering Foundry IQ；Migrate Azure OpenAI On Your Data to Foundry IQ；BYO Vector Store: LlamaCloud Index V2 到 Azure AI Search | [RAG 参考架构](../../RAG%20与知识工程/RAG%20架构/rag-reference-architecture.md)；[全文、向量与混合检索](../../RAG%20与知识工程/Azure%20AI%20Search/检索与排序/search-retrieval-types.md) |
| Toolbox 与工具 | Mastering Toolboxes in Microsoft Foundry | [Toolbox](../../Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-toolbox.md) |
| 智能体 | Create Your First Agent（上、下两部分）；Fix Agent Citations for Custom Azure AI Search Schemas | [Foundry 智能体教程](../../Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-prompt-agent-tutorial.md)；[智能体的组成与执行循环](../../智能体工程/Agent%20设计与运行循环/agents-anatomy-loop.md) |
| 模型迁移 | 从旧模型迁移到新模型的配方 | [选择部署](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-choose-deployment.md)；[从 Azure OpenAI 升级到 Foundry](../../Microsoft%20Foundry%20与模型开发/资源与开发工具/aoai-upgrade-to-foundry.md) |
| 多模态 | 图像、语音、转写与视频生成的配方；基于 Content Understanding 置信度的人工复核 | [视觉服务概览](../../专用%20AI%20服务/视觉与其他服务/vision-overview.md)；[语音服务概览](../../专用%20AI%20服务/语音、翻译与语言/语音服务/speech-overview.md)；[Content Understanding 概览](../../专用%20AI%20服务/文档与内容理解/content-understanding-overview.md) |

## 与样例仓库索引的关系

Forgebook 是 notebook 配方目录，与 [开源项目索引](samples-open-source-index.md) 中的仓库是不同类型的资源。仓库是完整的项目或样例，例如 [Azure-Samples/openai](https://github.com/Azure-Samples/openai) 与 [microsoft-foundry-basic](https://github.com/Azure-Samples/microsoft-foundry-basic)；配方是可以套用的单个模式。需要找仓库时，从开源项目索引进入。

## 运行与安全

先阅读目标 notebook 的前置条件，再按仓库 README 创建 Python 环境、安装共享依赖并启动 Jupyter。个别配方需要额外依赖。运行可能产生 Azure 费用，按配方说明清理资源。将凭据保存在 notebook 与源代码管理之外。

## 限制

- 发布范围限于 Microsoft Foundry 内部贡献者，仓库说明不接受外部配方投稿。
- 前置条件（Python 环境、Azure 资源与模型访问）因配方而异，需在每个 notebook 中查看。

## 许可与维护状态

仓库许可证为 MIT。

## 参考来源

- [Forgebook 站点](https://microsoft-foundry.github.io/forgebook/)：配方目录、主题分组与配方标题。
- [forgebook 仓库](https://github.com/microsoft-foundry/forgebook)：运行步骤、前置条件说明、发布范围与许可证。
