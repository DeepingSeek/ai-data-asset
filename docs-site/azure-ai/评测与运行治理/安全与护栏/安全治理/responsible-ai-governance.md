---
title: 负责任 AI 与内容安全治理
slug: responsible-ai-governance
category: 评测与运行治理 > 安全与护栏 > 安全治理
type: Post
status: Published
last_synced_at: 2026-11-29
sources:
  - https://www.microsoft.com/ai/responsible-ai
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
read_scope: 正文已读
content_role: architecture-playbook
volatility: high
---

# 负责任 AI 与内容安全治理

负责任 AI 治理要回答三个问题：为什么要控制模型输出，谁对每项控制的结果负责，控制多久复审一次。

## 解决的典型问题

- 六项原则落到日常流程中是什么样子？见“关键决策”中的“六项原则与流程的对应”。
- 责任人和复审时机怎么定？见“关键决策”中的“责任与复审”。
- 治理在哪里容易失败？见“失败模式”。

## 边界

运行时的检测与拦截见 [内容安全概览](https://docs.lunalight.top/article/content-safety-overview) 与 [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)，本页只讨论原则、责任与复审。

![图：负责任 AI 治理的三层分工，包括原则与责任、应用侧流程、运行时护栏，误拦样本回流样本集](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/responsible-ai-governance-01.png)

## 数据流

护栏在用户输入与模型输出两个干预点检查内容，智能体另有工具调用与工具响应两个干预点。动作为 Annotate 时只返回检测结果、不过滤内容；为 Annotate and block 时阻止。智能体只支持 Annotate and block。

## 关键决策

### 六项原则与流程的对应

微软列出的六项原则如下，原文表述见 [微软负责任 AI](https://www.microsoft.com/ai/responsible-ai)。下表是本站对流程的建议，不是微软的说明。

| 原则 | 通俗释义 | 在流程中的对应 |
| --- | --- | --- |
| 公平性 | 公平对待人群，避免偏见 | 评测样本覆盖不同人群与表达方式；误拦结果按群体分组复核 |
| 可靠性和安全性 | 系统稳定、安全地运行 | 上线前用样本评测护栏，上线后持续监控拦截与误报 |
| 隐私和安全 | 保护个人数据与系统 | 密钥不写进代码，访问按角色授权 |
| 透明度 | 让人理解 AI 系统如何工作 | 记录护栏配置、阻止级别与拦截原因，让审核人员能看懂拦截依据 |
| 问责制 | 人对 AI 系统保持责任 | 每项护栏配置有明确责任人，阻止级别变更留下记录 |
| 包容性 | 面向不同人群与需求设计 | 样本集包含教育、医疗、新闻等场景的合法敏感内容，避免误拦 |

### 责任与复审

| 事项 | 责任方 | 复审时机 |
| --- | --- | --- |
| 护栏控制项与阻止级别 | 安全负责人批准，应用负责人维护 | 模型、护栏配置、业务内容或输入流程变化时；上线后定期抽样 |
| 误拦与漏过的处理 | 应用负责人 | 出现申诉、事件或抽样发现问题时 |
| 输出侧 Off | 安全负责人确认业务理由，并向官方提交申请 | 每次申请或变更前 |
| 治理原则与流程 | 负责任 AI 办公室或同等职能的团队 | 组织的 AI 治理标准更新时 |

### 组织层面的做法

微软负责任 AI 页面列出两项工具：负责任 AI 仪表板，用于构建端到端的负责任 AI 体验；人与 AI 交互体验（HAX）操作手册，用于定义和实施人与 AI 交互的做法。

该页面的常见问题 04 建议组织设立负责任的 AI 办公室监督伦理与治理，并让组织内的利益相关者参与，同时提供负责任 AI 原则与做法的培训。这些是页面给组织的建议，不是微软提供的项目。

## 失败模式

| 失败模式 | 典型表现 | 应对 |
| --- | --- | --- |
| 规则未随变化更新 | 换了模型、增加功能或新增业务场景后，阻止级别和样本集仍沿用旧配置 | 把模型、护栏配置和业务场景的变化列为复审触发条件，并重跑样本集 |
| 没有明确责任人 | 无人说得清谁批准了某个阻止级别，或谁负责维护黑名单 | 为每项护栏配置登记责任人，变更记录在案 |
| 误判后没有申诉路径 | 合法内容被拦后，用户和业务方无处反馈，团队看不到误拦数 | 提供申诉或人工复核入口，把误拦样本回流到样本集 |
| 只统计拦截，不统计漏过 | 报表只显示拦截量，应阻止却放行的内容无人发现 | 同时统计误拦率与漏过率，并按类别汇总 |

## 相关页面

- 风险清单与 Azure 控制映射：[OWASP LLM Top 10 对照](https://docs.lunalight.top/article/security-owasp-llm-top10)
- 治理与运维基线：[安全基线](https://docs.lunalight.top/article/arch-security-baseline)

## 限制

- 组织的落地方式因组织而异。复审周期与责任方由组织按规模和风险确定，上文的责任与复审表是参考分工。
- 内容安全检测的是有害类别与攻击模式，不替代人工审核，也不替代法律合规判断。
- 能力与适用范围变化较快，以参考来源中的官方页为准。

## 参考来源

- [微软负责任 AI](https://www.microsoft.com/ai/responsible-ai)：六项原则、负责任 AI 仪表板与 HAX 操作手册，以及常见问题中的组织建议。
- [Azure AI Content Safety 概览](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview)：内容安全的检测能力与语言支持。
- [Foundry 护栏概览](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview)：护栏的干预点、动作、适用对象与分配方式。
- [Foundry 可观测性](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：评测、监控与追踪在生命周期中的位置。
