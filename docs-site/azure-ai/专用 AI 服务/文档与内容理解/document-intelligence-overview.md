---
title: 文档智能概览
slug: document-intelligence-overview
category: 专用 AI 服务 > 文档与内容理解
type: Post
status: Published
last_synced_at: 2026-12-10
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-model
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/composed-models
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview
read_scope: 正文已读
content_role: decision
volatility: medium
---

# 文档智能概览

![Document Intelligence 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/document-intelligence.svg)

文档智能（Azure Document Intelligence，属于 Foundry Tools）是基于机器学习的 OCR 与文档处理服务，把文字、表格与关键字段转为程序可用的结构化数据。版式固定、且属于预置模型覆盖范围的单据，优先使用预置模型。版式变化大或需要自定义字段时，评估自定义模型；需要生成式输出，或要处理音频、视频时，改用[内容理解](https://docs.lunalight.top/article/content-understanding-overview)。

## 解决的典型问题

- 发票、证件、税表等单据人工录入慢且易错，预置模型能否直接使用？见“选择路径”。
- 预置模型、自定义模型与内容理解之间怎样选？见“权衡”与“选择路径”。
- 结果的置信度怎样解读，何时转人工复核？见“置信度”。

## 适用与不适用

适用：

- 发票、收据、证件、银行对账单、工资单等单据，属于预置模型的覆盖范围。
- 版式固定的表单，可以用自定义模板模型，并用标注样本训练。
- 只需要文字、表格、键值与字段，不需要对文档内容做语义推理。

不适用：

- 需要生成式输出（如摘要），或输入为音频、视频。这类需求改用[内容理解概览](https://docs.lunalight.top/article/content-understanding-overview)。
- 需要开放式问答或跨文档推理。文档智能只负责字段与结构的抽取。

## 核心概念

| 类别 | 含义 | 示例 |
| --- | --- | --- |
| 文档分析模型（Document analysis） | 抽取文字、版面与表格 | Read（印刷与手写文字）、Layout（文字、表格、标题与文档结构） |
| 预置模型（Prebuilt） | 无需训练，直接处理常见单据 | 发票（Invoice）、收据（Receipt）、身份证件、银行对账单、工资单、合同（Contract）、美国税务表单、美国房贷表格等 |
| 自定义模型（Custom） | 使用标注数据训练，适配特定表单 | 自定义神经网络模型（custom neural，适合混合版式）、自定义模板模型（custom template，适合固定版式）、组合模型（composed）、自定义分类器（classifier，先识别文档类型再路由到抽取模型） |

![文档智能版面分析示意图](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/media/overview/analyze-layout.png)

来源：What Is Azure Document Intelligence in Foundry Tools?

## 权衡

| 做法 | 代价 | 适用条件 |
| --- | --- | --- |
| 预置模型 | 基础字段由模型定义；额外查询字段的支持取决于模型与功能 | 单据类型在覆盖范围内，字段满足业务要求 |
| 自定义模板模型 | 需要标注样本；版式变化后要补充样本或重新训练 | 版式固定，需要自定义字段 |
| 自定义神经网络模型 | 需要标注样本与重新训练 | 版式混合，需要自定义字段 |
| 组合模型或自定义分类器 | 多个模型需要分别维护；分类与路由多一个步骤 | 同一流程有多种单据 |

## 选择路径

1. 需要生成式输出（如摘要），或输入为音频、视频：评估[内容理解](https://docs.lunalight.top/article/content-understanding-overview)。
2. 对单据抽取，先核对预置模型的类型与字段，评估是否满足业务要求。字段清单见[概述](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview)。
3. 需要其他业务字段时，评估模型支持的查询字段功能，或训练自定义模型。版式固定时评估自定义模板模型，混合版式时评估自定义神经网络模型。
4. 同一流程混有多种单据时，可用自定义分类器识别类型，再路由到对应抽取模型；也可评估用组合模型（composed）合并多个自定义模型。

![图：文档智能选择路径：先判断是否需要生成式输出，再选择预置、模板或神经网络模型，多种单据时用分类器或组合模型](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/document-intelligence-overview-01.png)

## 置信度

文档智能为部分分析结果返回置信度，表示预测正确的估计概率。并非所有字段都返回置信度。Content Understanding 的字段置信度和源定位取决于分析器配置。

应分别检查文字识别与键值抽取的置信度。文字识别置信度偏低时，先改善输入文档质量；键值置信度偏低时，确认输入文档与训练文档属于同一类型。官方置信度说明指出，文字识别结果的置信度不影响键值抽取结果的置信度。自定义模型的字段分数还需按模型类型和接口版本解读，见[置信度说明](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence)。复核流程与阈值设定见[文档处理场景](https://docs.lunalight.top/article/scenario-document-processing)。

## 限制

- 支持语言、页数限制、预置字段清单与字段类型，以[官方概述](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview)为准。
- 区域可用性见 [Azure 区域列表](https://azure.microsoft.com/regions)。
- Studio 与 API 之间的功能差异，以[官方概述](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview)为准。

## 参考来源

- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：页面中服务图标的来源。

- [What Is Azure Document Intelligence in Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview)：模型分类与功能说明。
- [Document layout analysis](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout)：版面分析的文字、表格与结构输出。
- [Custom document models](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-model)：自定义模型类型、适用结构与训练输入。
- [Composed custom models](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/composed-models)：模型组合、分类路由与版本差异。
- [What is Azure Content Understanding in Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview)：内容理解的输入、输出与用途。
- [Interpret and improve model accuracy and confidence scores](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence)：置信度的定义、取值范围与改进做法。
