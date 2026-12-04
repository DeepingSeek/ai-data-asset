---
title: Tool calling 概念
slug: agents-tool-calling
category: 智能体工程 > 工具调用与结构化输出
type: Post
status: Published
last_synced_at: 2026-11-29
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
read_scope: 正文已读
---

# Tool calling 概念

Tool calling（函数调用）是模型请求“调用某个函数并传入这些参数”、由应用执行函数并把结果回传的协作机制，是智能体连接外部能力的基础。

## 解决的典型问题

- 模型本身不能查询实时数据或执行动作，应用如何借助工具完成？见“调用往返”。
- 模型返回的参数如何保证结构可用？见“结构化输出”。
- 工具调用如何防止误用？见“安全建议”。

模型本身无法查询实时数据，也不能直接执行动作。Tool calling 的分工是：模型根据上下文生成结构化的调用请求（函数名与 JSON 参数）；应用决定是否执行、如何执行，再把结果交还模型，由模型生成最终回答。动作始终由应用控制。

## 适用场景

- 模型需要读取实时信息，如当前时间、订单状态。
- 模型需要触发业务动作，且应用保留最终执行权。
- 一次回答需要并行调用多个函数（需模型支持 parallel tool calling）。

## 核心概念

| 概念 | 含义 | 设计上要注意 |
| --- | --- | --- |
| tools 定义 | 应用向模型声明可调用的函数，包括名称、用途与参数结构 | 名称与描述直接影响模型是否调用、如何填参 |
| tool_choice | 决定模型是否调用工具，以及调用哪个函数 | 默认由模型自行决定；需要强制调用或禁止调用时在请求中指定 |
| tool call | 模型给出的调用请求，包含函数名与参数 | 参数由应用解析并校验，校验通过前不执行 |
| tool result | 应用执行函数后交还模型的结果 | 只回传必要字段，避免把原始数据整体塞回上下文 |
| parallel tool calling | 一次响应中包含多个调用 | 需确认模型与部署类型是否支持 |

## 调用往返

1. 携带 tools 与用户输入调用模型。
2. 模型返回 tool call，应用据此调用自己的函数或 API。
3. 应用把执行结果追加到对话，再次调用模型，得到最终回答。

![图：工具调用往返，图中 ①–⑧ 为时序编号，校验失败分支接在 ③ 之后，应用在校验通过后才执行函数（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/agents-tool-calling-01.png)

消息格式与具体 API 的写法见 [函数调用（API 写法）](../../Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-function-calling.md)。

## 与相邻概念对比

| 维度 | Tool calling | MCP | Skills |
| --- | --- | --- | --- |
| 工具定义在哪里 | 应用请求中声明的函数 | 外部 MCP 服务器暴露的 tools、resources、prompts | 打包的指令、脚本与资源 |
| 谁执行 | 应用代码执行函数 | MCP 客户端调用 MCP 服务器 | 智能体按任务需要使用 |
| 典型用途 | 应用内的自定义函数 | 跨应用复用外部系统的工具与数据 | 为专门任务提供可复用的做法与资源 |

## 结构化输出

结构化输出是让模型按给定的 JSON Schema 返回数据的能力。Tool calling 中的参数本身就是一种结构化输出：模型按参数 schema 生成，应用再解析与校验。协议层的写法见 [函数调用（API 写法）](../../Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-function-calling.md)，schema 支持的关键字与模型范围见 [结构化输出（API 写法）](../../Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-structured-outputs.md)。

以下校验与失败处理为应用侧做法：

| 失败类型 | 表现 | 处理 |
| --- | --- | --- |
| 不是合法 JSON | 解析报错 | 不直接执行。可把解析错误作为提示重新请求一次，超过上限走降级路径 |
| 不符合 schema | 缺字段、类型不符、枚举值越界 | 在应用侧逐项校验。把具体错误回传给模型，请其修正；限制重试次数 |
| 模型拒绝输出 | 响应中是拒绝信息而非数据 | 视为失败，不当作有效结果，按降级路径处理并记录 |
| 重试仍失败 | 超过重试上限 | 降级：返回明确的失败信息，或转人工。只对低风险字段使用预设默认值。保存原始响应用于排查 |

原则：校验通过之前，不执行任何有副作用的动作。

## 调用失败与处理

| 现象 | 处理 |
| --- | --- |
| 模型没有调用函数 | 在函数 description 与参数 description 中写清用途与格式；在系统指令中说明何时应调用 |
| 模型调用了未提供的函数 | 在系统指令中写明只使用已提供的函数；应用端校验函数名 |
| 参数缺失或格式不符 | 为参数写更具体的说明与示例；应用端校验；必要时考虑调优 |
| 参数不是合法 JSON | 按上文“结构化输出”的失败处理执行 |

## 安全建议

- **校验参数**：校验模型生成的函数名、参数与调用意图，不直接执行未经校验的调用。

护栏配置见 [Foundry 护栏策略](../../评测与运行治理/安全与护栏/安全治理/foundry-guardrail-policy.md)，提示注入与过度代理等风险见 [OWASP LLM Top 10 对照](../../评测与运行治理/安全与护栏/安全治理/security-owasp-llm-top10.md)。

## 限制

- 支持 function calling 的模型、API、部署类型与版本因目录而异，需在模型详情中逐一核对。
- tool_choice、并行调用与函数描述的长度上限因模型与 API 而异，以 [Azure OpenAI 函数调用页](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling) 为准。

## 参考来源

- [Azure OpenAI 函数调用](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling)：函数的声明方式、调用与结果的消息格式、排错与安全建议。
- [Foundry 智能体概览](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：工具在智能体中的总体角色。
