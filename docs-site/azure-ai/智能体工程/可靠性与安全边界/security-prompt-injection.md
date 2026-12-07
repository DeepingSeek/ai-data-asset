---
title: Prompt Injection 与防护
slug: security-prompt-injection
category: 智能体工程 > 可靠性与安全边界
type: Post
status: Published
last_synced_at: 2026-11-29
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection
  - https://genai.owasp.org/llm-top-10/
read_scope: 正文已读
---

# Prompt Injection 与防护

Prompt injection 是攻击者通过输入改写模型指令、让模型按攻击者意图行事的攻击方式。它有两种入口：用户输入（直接注入），以及模型读取的外部内容（间接注入）。单一检测防不住它，需要把输入分开传递、做注入检测、限制工具权限，并对高风险动作设置人工确认。

护栏的配置步骤见 [Foundry 护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)，有害内容等其他内容安全检测见 [内容安全概览](https://docs.lunalight.top/article/content-safety-overview)。

## 解决的典型问题

- 直接注入与间接注入有什么区别，数据从哪里进入模型：见“两种注入”与“数据流”。
- 为什么单一检测不够，应该怎样分层：见“分层防护”。
- 常见失败模式与对应处理：见“失败模式”。

## 两种注入

| 类型 | 入口 | 手法 | 可能后果 |
| --- | --- | --- | --- |
| 用户提示攻击（直接注入） | 用户输入 | 绕过或改写系统指令 | 模型按与开发者指令冲突的方式行事 |
| 文档攻击（间接注入） | 检索文档、邮件、网页、工具返回等外部内容 | 在外部内容中嵌入指令 | 执行非预期的命令或动作，如数据外泄、篡改信息、越权调用工具 |

两者的差别在入口。直接注入的攻击者就是对话中的用户。间接注入的攻击者通常不在对话里，只需要让模型读到一段带指令的内容。只过滤用户输入，覆盖不了间接注入。

## 数据流

LLM 应用把系统指令、用户输入和外部内容放在同一个上下文里。攻击者既可以在对话中改写规则（用户提示攻击），也可以把指令藏在网页、邮件或文档里（文档攻击）。

| 来源 | 进入上下文的方式 | 信任级别 |
| --- | --- | --- |
| 系统指令 | 开发者写入 system 角色消息 | 可信，由应用控制 |
| 用户输入 | 对话中的用户消息 | 不可信，可能是直接注入 |
| 外部内容 | 检索文档、邮件、网页、工具返回的结果 | 不可信数据，可能是间接注入 |

![图：系统指令、用户输入与外部内容汇入同一上下文，不可信来源以红色虚线标出，工具调用可造成外部动作](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/security-prompt-injection-01.png)

外部内容经模型读取后，可能促使 agent 调用工具，工具结果再回到上下文。这条路径让间接注入的后果从文字输出延伸到外部动作，因此风险高于纯问答。

## 分层防护

没有哪一层能单独防住注入。检测会漏报，权限与确认决定漏报的后果。

| 层 | 做法 | 说明 |
| --- | --- | --- |
| 分离输入 | 系统指令、用户输入、外部内容分开传递；外部内容标明为数据，不作为指令 | 系统提示词不送入检测，因为其中的规则和示例可能被误报为攻击 |
| 检测 | 对用户输入与外部内容做注入检测，结果由应用决定处理 | 检测判断的是注入模式，不判断内容是否有害、属实或符合政策，这些需要其他控制 |
| 权限 | 工具与调用身份只授予最小权限；只读工具与写入工具分开 | 注入成功后的影响面由权限决定，做法见 [工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection) |
| 动作确认 | 写入、删除、对外发送等有副作用的工具调用，执行前人工确认 | 确认的前提与排错见 [工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection) |
| 输出校验 | 模型输出交给下游系统前，做结构与内容校验 | 结构化输出的校验见 [Tool calling 概念](https://docs.lunalight.top/article/agents-tool-calling) |
| 回归测试 | 用攻击样本与正常样本做回归测试，纳入评测流程 | 评测方法见 [智能体评测](https://docs.lunalight.top/article/eval-agent-methods) |

![图：提示注入的六层防护，没有哪一层能单独防住注入](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/security-prompt-injection-02.png)

## 失败模式

| 失败模式 | 典型表现 | 应对 |
| --- | --- | --- |
| 漏报 | 攻击未被检测 | 为每个入口分别配置检测；用实际使用的每种语言分别测试；不依赖单层检测 |
| 误报 | 正常内容被拦截。系统提示词被送入检测时会产生误报 | 系统提示词不进入检测输入；用正常样本做回归测试；按安全章节的说明处理，见[内容安全概览](https://docs.lunalight.top/article/content-safety-overview) |
| 检测到但未处理 | 检测结果只被记录，应用没有对应动作 | 为每类检测结果定义处理动作（拦截、排除外部内容、转人工），并记录事件 |
| 注入诱导高风险调用 | 外部文档让 agent 调用删除、发送、共享等工具 | 应对见 [工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection) |
| 外部内容被当作指令 | 检索文档或网页中的指令进入系统指令区 | 见“分层防护”中的“分离输入” |
| 编码或角色扮演绕过 | 用编码、角色设定或多轮伪造改写规则 | 输出校验；回归样本覆盖这些类型 |

## 限制

- 检测存在误报与漏报。分层防护降低漏报的后果，无法消除漏报。
- 检测不独立验证内容来源，来源由应用的集成方定义，见 [Prompt Shields](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection)。
- 各检测入口的支持范围与配置方式，以 [Foundry 护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy) 与官方页面为准。

## 参考来源

- [Prompt Shields（Azure AI Content Safety）](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection)：用户提示攻击与文档攻击的定义与输入来源，系统提示词不应送入检测的建议，检测不判断有害性与政策符合性的说明，以及检测不独立验证内容来源的说明。
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)：提示注入、过度代理等条目的名称。
