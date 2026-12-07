---
title: 文档智能自定义模型的选择与训练要点
slug: document-intelligence-custom-model
category: 专用 AI 服务 > 文档与内容理解
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-model
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-template
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-neural
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-classifier
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/composed-models
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence
read_scope: 正文已读
---

预置模型覆盖不了单据的业务字段，或覆盖的单据类型与自己的表单不一致时，才训练自定义模型。版式固定的表单可用自定义模板模型；版式多样或混合时，先评估自定义神经网络模型。同一流程需要处理多种单据时，可把显式分类器与抽取模型组合，让 Document Intelligence 按分类结果路由；也可单独调用分类器，再由应用选择抽取模型。

## 解决的典型问题

- 预置模型没有所需字段，要训练自定义模型，先看什么条件？见“适用与不适用”。
- 模板模型与神经网络模型怎样选？见“两种抽取模型”与“选择路径”。
- 同一流程混有多种单据，怎样自动路由？见“组合模型与自定义分类器”。

## 适用与不适用

适用：

- 预置模型不覆盖该单据类型，或覆盖了类型但缺少业务字段。
- 同类单据的字段定义稳定，并且能提供标注好的样本。
- 有人负责标注、评估结果和复核低置信度的字段。

不适用：

- 标准单据且预置模型的字段已满足要求。直接使用[文档智能快速开始](https://docs.lunalight.top/article/document-intelligence-quickstart)中的预置模型即可。
- 需要生成式摘要，或输入为音频、视频。这类需求见[内容理解概览](https://docs.lunalight.top/article/content-understanding-overview)。
- 只需要开放式问答或跨文档推理。文档智能只负责字段与结构的抽取。

## 两种抽取模型

| 维度 | 自定义模板模型 | 自定义神经网络模型 |
| --- | --- | --- |
| 适合的文档结构 | 视觉模板一致的表单，如固定格式的申请表 | 结构化、半结构化与非结构化文档，同类单据的版式可以不同 |
| 版式变化的处理 | 版式变化会降低准确率，每种版式通常需要单独的模型，再组合 | 单个模型可以覆盖同类单据的不同版式 |
| 抽取内容 | 键值对、选择标记、表格、签名与区域 | 键值对、选择标记与表格；重叠字段、签名等能力取决于接口版本 |
| 训练耗时 | 较短 | 较长，训练时长与计费方式见官方训练页 |

判断模板是否一致的方法：去掉表单中用户填写的内容，剩下的空白表单外观相同，即为一致的视觉模板。

## 选择路径

1. 先核对预置模型的单据类型与字段。覆盖且满足要求，就不训练。
2. 版式一致，选自定义模板模型。
3. 版式多样，先评估自定义神经网络模型。模板模型遇到多种版式时，按版式拆分数据，每种版式训练一个模型，再用组合模型合并。
4. 同一流程有多种单据，见下一节，用自定义分类器加组合模型。

## 组合模型与自定义分类器

组合模型用一个模型 ID 组织多个自定义抽取模型。当前 v4.0 组合流程要求训练显式分类器，再按文档类型路由到对应的抽取模型；较早版本使用隐式分类。组合与路由行为随 API 版本变化，见[组合模型官方页面](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/composed-models)。

自定义分类器可以独立识别文档类型并返回页码范围，应用随后调用对应的抽取模型。一个文件包含多份文档时，可设置 `splitMode` 拆分文档；v4.0 默认不拆分。

**选择方式**：单一抽取模型即可处理时，直接调用该模型。需要类型置信度检查、排除未知文档或分别处理文件中的多份文档时，考虑独立分类器。需要单次调用完成类型路由时，考虑组合模型；v4.0 组合流程不支持忽略文档类型。

![图：自定义模型的选择：单一模型可用时直接调用，需要类型检查或分别处理多份文档时用独立分类器，需要单次路由时用组合模型](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/document-intelligence-custom-model-01.png)

组合模型会对输入的所有页面执行分类，再按路由到抽取模型的页面计费。计费方式与版本差异见[组合模型页面](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/composed-models)。

## 训练数据准备

标注：

- 标注所有需要抽取的字段，字段值的类型与字段含义一致。例如日期字段标注真实日期，不标注随机字符串，因为合成的值会影响模型效果。
- 字段名用文档的语言命名，并与字段所表示的值对应。
- 一个字段的多个值，需要在自然阅读顺序中连续出现，并且不与其他字段交错。

样本多样性：

- 字段填写完整的样本，以及字段取值各不相同的样本。
- 覆盖实际会出现的版式、页码分隔和表格跨页等情况。
- 版式差异大时，按版式分文件夹，每个文件夹训练一个模型，再组合。
- 数据要平衡，按版式、单据类型和结构分别保证有足够的样本。
- 优先使用文本型 PDF。扫描件图像质量较低时，需要增加样本数量。

页数、文件大小与分辨率的上限，以[自定义文档模型页面](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-model)中的输入要求为准。

## 训练与评估步骤

具体操作见官方训练教程，本页只列出主要步骤：

1. 在 Document Intelligence Studio 中创建自定义抽取项目，并把存放训练数据的存储账户与 Blob 容器连接到项目。
2. 标注样本。通过 REST 接口训练时，用 `buildMode` 指定 `template` 或 `neural`。
3. 用未参与训练的样本测试模型，按字段统计准确率与置信度。
4. 出现新版式或新错误类型时，补充标注样本并重新训练。

完整流程见[如何创建自定义抽取模型](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/how-to-guides/build-a-custom-model)。

## 置信度与人工复核

置信度表示模型对某个字段预测正确的估计概率，并非所有字段都返回置信度。检查键值抽取时，也要检查文字识别结果的置信度；文字识别置信度不影响键值抽取置信度。自定义模型的字段、文字与表格置信度随模型类型和 API 版本而不同，解读方法见[官方置信度说明](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence)。

复核阈值、抽检比例与复核流程，见[文档处理](https://docs.lunalight.top/article/scenario-document-processing)。

## 限制

- 模型类型、字段支持与语言范围取决于模型及 API 版本，按官方[自定义模型概览](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-model)和具体模型页面选择。
- 训练数据页数、文件大小与分辨率有上限，要求见[自定义模型概览](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-model)及[模板模型](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-template)页面。
- 神经网络模型的训练时长与计费规则依 API 版本而异，见[神经网络模型页面](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-neural)。

## 参考来源

- [What Is Azure Document Intelligence in Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview)：自定义模型的分类与概览。
- [自定义文档模型](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-model)：模型类型对比、构建模式、训练数据与输入要求。
- [自定义模板模型](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-template)：模板模型的版式要求与多版式处理方式。
- [自定义神经网络模型](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-neural)：神经网络模型的适用结构、最佳实践与限制。
- [自定义分类器](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-classifier)：分类、文档拆分与 API 版本差异。
- [组合模型](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/composed-models)：组合模型、分类路由与版本差异。
- [置信度与准确度](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence)：分析置信度和模型准确度的解读方法。
