---
title: 智能体的组成与执行循环
slug: agents-anatomy-loop
category: 智能体工程 > Agent 设计与运行循环
type: Post
status: Published
last_synced_at: 2026-11-29
content_role: architecture-playbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
  - https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/prompt-agents
read_scope: 正文已读
---

# 智能体的组成与执行循环

智能体（agent）可以理解为“模型 + 指令 + 工具 + 反复执行的运行循环”：模型推理、按需调用工具、读取结果、继续推理，直到给出最终输出。

## 解决的典型问题

- 单次模型调用为什么不能完成需要多步查询或操作的任务？见“执行循环”。
- 智能体由哪些部分组成，循环由谁实现？见“组成部分”与“循环的实现方式”。
- 循环中的失败（死循环、超时、工具失败）如何处理？见“失败模式”。

单次模型调用只能根据已有上下文回答。智能体把“判断下一步做什么”交给模型，把“执行动作”交给工具，循环与记录则由运行时负责。同一个模型因此可以完成需要多步查询或操作的任务。

## 组成部分

| 组成 | 作用 |
| --- | --- |
| 模型 | 推理与语言能力 |
| 指令 | 描述角色、行为边界与输出要求 |
| 工具 | 检索信息或执行动作，如查询接口、读取文件、调用外部服务 |
| 技能 | 专门任务的指令、脚本与资源，见 [Skills 概念](https://docs.lunalight.top/article/skills-concepts) |
| 会话 | 保存多轮交互的上下文 |
| 运行时 | 协调模型与工具调用、处理生命周期并记录追踪 |

![图：智能体接收用户消息、系统事件与智能体消息作为输入，由模型、指令与工具组成，输出智能体消息与结构化输出；工具调用包括检索、动作与记忆（来源：What is Microsoft Foundry Agent Service?）](https://learn.microsoft.com/en-us/azure/foundry/agents/media/what-is-an-agent.png)

## 执行循环

1. 应用把用户输入交给模型。
2. 模型判断：直接回答，还是请求调用某个工具。
3. 工具被执行，结果回到模型上下文中。协议层面由应用执行并回传，见 [Tool calling 概念](https://docs.lunalight.top/article/agents-tool-calling)。
4. 模型基于结果继续推理；同一次请求中可能发生多轮模型调用与工具调用。
5. 循环结束后返回最终输出，并记录本次请求的追踪信息。

![图：智能体执行循环，模型判断直接回答或请求工具，工具结果回到上下文，达到迭代上限时返回部分结果或转人工](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/agents-anatomy-loop-01.png)

运行中的每一步都记入追踪：在 Traces 中可以按调用顺序逐个 span 查看模型调用与工具调用的输入、输出和结果，用来定位出错或变慢的步骤。配置与查看方法见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)。

## 循环的实现方式

| 方式 | 循环由谁负责 | 说明 |
| --- | --- | --- |
| 托管运行时（prompt agent） | 平台托管的运行时 | 只需配置指令、模型与工具。产品形态见 [Agent 类型页](https://docs.lunalight.top/article/foundry-agent-types) |
| 应用代码自行实现 | 开发者代码，可使用智能体框架或自定义逻辑 | 可以完全控制循环、状态与停止条件，也需要自行处理失败 |
| 应用每次请求临时组装定义 | 应用代码 | 定义保存在应用中，每次请求的工具与指令都可以不同 |

## 失败模式

下表列出循环中常见的失败与应对，即循环的可靠性要求。这些应对需要落在应用代码或运行配置中。

| 失败模式 | 典型表现 | 应对 |
| --- | --- | --- |
| 死循环 | 模型反复调用同一工具，或在两个工具之间往返；token 与费用持续增长 | 设置最大迭代轮数；检测相同参数的重复调用；达到上限后返回部分结果或转人工 |
| 超时 | 单次模型调用、单次工具调用或整个循环超过时限，响应延迟 | 分别为模型调用、工具调用与整个循环设置超时；超时后取消未完成的调用并清理状态 |
| 工具失败 | 工具返回错误、超时、格式不符，或权限被拒绝 | 把错误结构化地回传给模型，允许有限次重试；区分可重试与不可重试的错误；失败记入追踪，不静默吞掉 |
| 上下文膨胀 | 每轮追加工具结果，后续推理变慢或超出上下文窗口 | 对工具结果截断或摘要，只回传必要字段 |
| 输出不合法 | 模型返回的参数或结构无法解析或校验失败 | 按 [结构化输出](https://docs.lunalight.top/article/agents-tool-calling#结构化输出) 中的校验失败处理执行 |

安全相关的失败，如被注入内容诱导的工具调用或越权调用，不在本表展开，见 [OWASP LLM Top 10 对照](https://docs.lunalight.top/article/security-owasp-llm-top10) 与 [Foundry 护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。

## 与其他概念的关系

- 工具调用的协议形式（tools、tool_choice、tool call、tool result）、结构化输出与安全建议，见 [Tool calling 概念](https://docs.lunalight.top/article/agents-tool-calling)。
- MCP 把外部工具与上下文接入智能体，见 [MCP 概念](https://docs.lunalight.top/article/mcp-concepts)。
- 工具、MCP 与 Skills 的区别，见 [Tool calling 概念](https://docs.lunalight.top/article/agents-tool-calling) 的对比表与 [Skills 概念](https://docs.lunalight.top/article/skills-concepts)。
- 没有工具与循环、只需一次性文本输出的任务，直接调用模型即可。是否需要智能体，见 [单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)。

## 限制

- 循环次数上限、超时与配额以 [Foundry 智能体概览](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) 为准。

## 参考来源

- [Foundry 智能体概览](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：智能体的形态与运行方式。
- [Prompt agent 概念](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/prompt-agents)：prompt agent 的组成项与托管运行时。
