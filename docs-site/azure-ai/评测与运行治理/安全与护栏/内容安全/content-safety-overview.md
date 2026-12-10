---
title: 内容安全概览
slug: content-safety-overview
category: 评测与运行治理 > 安全与护栏 > 内容安全
type: Post
status: Published
last_synced_at: 2026-12-10
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/groundedness
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/default-safety-policies
read_scope: 正文已读
content_role: reference-card
volatility: high
---

# 内容安全概览

![Content Safety 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/content-safety.svg)

Azure AI Content Safety 检测文本与图像中的有害内容，并检测用户提示攻击、受保护材料和智能体的工具调用偏离。应用把输入交给它，它返回每个类别的严重度或是否命中，处理方式由应用决定。

## 解决的典型问题

- 每类检测分别做什么，输入和输出是什么？见“能力表”。
- 模型或智能体在 Foundry 中如何统一拦截？见“选择路径”。
- 每个类别的拦截强度如何设置？见 [阻止级别配置](https://docs.lunalight.top/article/content-safety-block-levels)。

## 选择路径

| 需求 | 选择 | 说明 |
| --- | --- | --- |
| 模型或智能体托管在 Foundry 中，需要调用时自动检测 | Foundry 护栏 | 护栏的配置与分配见 [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy) |
| 模型或智能体不在 Foundry 中，或需要在模型调用之外检测文本与图像 | 内容安全 API 与 Content Safety Studio | 按调用检测 |
| 需要从文档或多模态内容中抽取结构化字段 | 内容理解 | 抽取并整理字段；护栏可能限制字段生成，见 [内容理解概览](https://docs.lunalight.top/article/content-understanding-overview) |
| 需要判断回答是否基于材料，或评测整体质量 | 评测 | 有据性相关的评测方法见 [应用与智能体评测](https://docs.lunalight.top/article/eval-metrics-methods) |

## 能力表

| 类别 | 能力 | 做什么 | 输入 | 输出 |
| --- | --- | --- | --- | --- |
| 有害内容分析 | Analyze text、Analyze image | 检测仇恨、性内容、暴力、自伤 | 文本或图像 | 每个类别的严重度 |
| 提示攻击防护 | Prompt Shields | 检测用户提示攻击与文档中的间接攻击 | 用户提示、文档内容；Agent 可扫描工具响应 | 是否检测到攻击 |
| 有据性 | Groundedness detection | 检测模型回复是否基于提供的源材料 | 源材料与模型回复 | 是否有依据 |
| 受保护材料 | Protected material text detection | 检测 AI 生成文本中与已知受保护内容（如歌词、文章）匹配的部分 | AI 生成的文本 | 是否匹配 |
| 工具调用一致性 | Task adherence API | 检测智能体的工具调用是否偏离用户意图 | 用户意图与工具调用 | 是否偏离 |
| 自定义检测 | Custom categories（standard） | 训练自定义类别，检测文本是否匹配 | 文本 | 是否匹配 |
| 自定义检测 | Custom categories（rapid） | 快速定义新出现的有害内容模式 | 文本与图像 | 是否匹配 |

文档攻击（间接攻击）可通过 [Prompt Shields API](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection) 检测，也可在 Foundry 护栏中配置。API 返回检测结果，由应用决定如何处理；Foundry 的文档攻击检测默认关闭，配置方式见 [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。

## 管理工具

- Content Safety Studio：在线测试文本与图像审核，管理文本黑名单，并查看调用的类别、严重度、延迟与错误等监控数据。
- 黑名单：Studio 内置术语黑名单，也可以上传自定义黑名单。

## 身份、加密与定价

- 资源创建时默认启用托管标识，也支持 Microsoft Entra ID。为其他用户授予访问权限时，可分配 Cognitive Services User 与 Reader 角色。
- 静态数据加密支持客户管理密钥（CMK）。
- 定价层与费率见 [官方概述页](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview)。

## 限制

- 受保护材料、有据性检测与自定义类别（standard）仅支持英文。其他语言的训练与测试范围见官方概述页，其余语言需要自行测试。
- 不能用于检测非法儿童性剥削图像。
- 分类模型会产生误报与漏报，上线前用自有样本评估。
- 能力状态、生命周期信息与区域范围以官方概述页为准。

## 相关页面

- 护栏中的控制项与分配：[护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)
- 阻止级别的判断方法：[阻止级别配置](https://docs.lunalight.top/article/content-safety-block-levels)
- 第一次调用：[内容安全快速开始](https://docs.lunalight.top/article/content-safety-quickstart)

## 参考来源

- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：页面中服务图标的来源。

- [What is Azure AI Content Safety?](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview)：能力、管理工具、身份、语言、定价层与限制。
- [Guardrails and controls overview in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview)：护栏的风险适用性、干预点、动作，以及智能体护栏的覆盖关系。
- [Default safety policies in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/guardrails/default-safety-policies)：默认护栏的阻止级别，以及分类模型的误报与漏报说明。
