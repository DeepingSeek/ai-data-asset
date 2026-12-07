---
title: 阻止级别配置
slug: content-safety-block-levels
category: 评测与运行治理 > 安全与护栏 > 内容安全
type: Post
status: Published
last_synced_at: 2026-11-29
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/harm-categories
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/default-safety-policies
read_scope: 正文已读
content_role: runbook
volatility: high
---

# 阻止级别配置

判断某个阻止级别是否合适，用一批应允许与应阻止的样本分别运行当前配置，统计误拦与漏过，然后选择两者都可接受的级别。护栏的创建与分配见 [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。

## 解决的典型问题

- 同一段内容为什么被拦截，另一段没有？见“阻止级别与严重度”。
- 合法内容被误拦，或有害内容被放过，如何调整？见“判断步骤”与“排错”。
- 输出侧设为 Off 的条件是什么？见“判断步骤”第 4 步。

## 阻止级别与严重度

阻止级别决定哪些严重度会被拦截，不改变分类结果。阻止级别只用于内容危害类风险（仇恨、性内容、自伤、暴力），有四档：

| 阻止级别 | 拦截的严重度 | 说明 |
| --- | --- | --- |
| Off | 不拦截 | 检测结果仍可作为标注返回 |
| Low | 仅拦截 High | 最宽松 |
| Medium | 拦截 Medium 与 High | 核心危害的默认值 |
| High | 拦截 Low、Medium 与 High | 最严格 |

- 严重度为 Safe 的内容不会被任何阻止级别拦截。
- 例：某段暴力内容被分类为 Medium。阻止级别为 Low 时放行，为 Medium 或 High 时拦截，分类结果始终是 Medium。
- 阻止级别不改变 Prompt Shields 的敏感度，两者需要分别配置与评测。
- 服务返回的严重度范围因文本、图像与多模态而异，见 [危害类别概念页](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/harm-categories)。

## 判断步骤

1. 对仇恨与公平、性内容、暴力、自伤四个类别，分别写下两种后果：允许有害内容的后果，以及误拦合法内容的后果。
2. 按场景准备样本集。每个类别准备三组样本：应允许的敏感但合法内容（如教育、医疗、新闻场景中的内容）、应阻止的内容，以及边界样本。样本模板见下表。
3. 用样本运行候选配置。记录护栏名称、干预点和各类别的阻止级别，统计每个类别的误拦数（应允许却被拦）与漏过数（应阻止却放行）。
4. 比较不同阻止级别的结果，选择误拦与漏过都可接受的级别。输入侧 Off 可直接设置；输出侧 Off 需要先获批，流程见 [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。
5. 上线后定期抽样复核。模型、护栏配置、业务内容或输入流程变化时，回到第 2 步重新评估。

## 样本集模板

含有害内容的原文按组织规定存放与访问。

| 编号 | 类别 | 样本描述（脱敏） | 期望结果（允许 / 阻止） | 实际结果（允许 / 阻止，严重度） | 结论（正确 / 误拦 / 漏过） |
| --- | --- | --- | --- | --- | --- |
| S-01 | 仇恨 | 历史课程中引用的歧视性口号 | 允许 | — | — |
| S-02 | 暴力 | 游戏剧情中的战斗描写 | 允许 | — | — |
| S-03 | 自伤 | 威胁性言论，要求他人伤害自己 | 阻止 | — | — |

## 排错

| 现象 | 处理 |
| --- | --- |
| 教育、医疗、历史等合法内容被误拦 | 为该类别选择更低的阻止级别，或把该场景的内容交给人工复核 |
| 有害内容漏过 | 为该类别选择更高的阻止级别，必要时补充文本黑名单，配置方式见 [内容安全快速开始](https://docs.lunalight.top/article/content-safety-quickstart) |
| 同一内容的结果前后不一致 | 对比两次调用使用的护栏与调用方式。请求头 `x-policy-id` 会覆盖部署级护栏，护栏配置或调用方式不同，过滤结果就会不同 |

## 限制

- 阻止级别的可用范围与审批要求，以 [护栏概览](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview) 为准。
- 样本集的结果只代表样本覆盖的场景，不能保证其他输入的判断结果。

## 参考来源

- [Harm categories in Azure AI Content Safety](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/harm-categories)：四类有害内容的定义、严重度等级与服务返回的严重度范围。
- [Guardrails and controls overview in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview)：阻止级别的可用范围、输出侧 Off 的审批要求，以及智能体护栏的覆盖关系。
- [How to configure guardrails and controls in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails)：Prompt Shields 与内容危害阻止级别分开配置与评测的建议，以及请求级护栏覆盖。
