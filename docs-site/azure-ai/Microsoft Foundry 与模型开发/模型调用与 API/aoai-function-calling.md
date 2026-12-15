---
title: 工具调用、结构化输出与嵌入
slug: aoai-function-calling
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-12-14
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/embeddings
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses
read_scope: 正文已读
---

# 工具调用、结构化输出与嵌入

这三种能力分别解决三类问题：让模型调用应用里的函数（工具调用），让输出严格符合指定的结构（结构化输出），把文本转换为向量（嵌入）。本页对照关键格式与约束，完整的代码与步骤以官方教程为准。

![图：函数调用的往返过程，从带工具声明的请求到按调用标识回传结果](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/aoai-function-calling-01.png)

## 解决的典型问题

- 模型需要调用业务函数，工具声明与结果回传的格式在两种接口中不同。
- 需要稳定的结构化结果，而不只是合法的 JSON。
- 需要把文本转换为向量，用于检索、分类或聚类。

## 工具调用

工具调用的通用设计与安全要求，见 [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)。下表只对照两种接口的 API 写法。

| 环节 | Chat Completions | Responses API |
| --- | --- | --- |
| 工具声明 | `tools` 的每一项包一层 `function` 对象 | `tools` 的每一项为扁平结构 |
| 模型返回的调用 | `message` 中的 `tool_calls`，含调用标识、函数名与参数 | `output` 中类型为函数调用的项，含 `call_id`、函数名与参数 |
| 回传结果 | 追加 `role` 为 `tool` 的消息，并带上调用标识 | 追加类型为函数调用输出的项，并带上 `call_id` |
| 继续生成 | 带上工具结果的完整 `messages` 再次请求 | 把输出项与工具结果追加到 `input` 再次请求 |
| 并行调用 | 一次响应可含多个调用，每个都要回传结果 | 同样可含多个调用，按 `call_id` 逐个回传 |

要点：

- 工具的参数是模型生成的 JSON。应用端要捕获解析失败的情况，必要时重新请求。
- 每个调用都必须回传对应的结果。缺少任何一个，下一次请求都会失败。
- 函数名、描述与参数说明决定模型何时调用、如何填参数。写清用途与格式。
- 工具调用的选择方式（`tool_choice`）与旧参数的对应关系，以官方页面为准。

## 结构化输出

- JSON mode 只保证输出是合法的 JSON。结构化输出还保证输出符合指定的 JSON Schema。
- Chat Completions 用 `response_format` 定义 Schema，Responses API 用 `text.format` 定义。
- 编写 Schema 时的常用规则：所有字段列入必填项，可选字段用可空的联合类型表示；每个对象都关闭额外属性；根对象不能是联合类型；支持引用与递归定义。
- 对象的属性数量、嵌套层数与可用的关键字有限制。不支持的关键字清单随版本变化，以官方页面为准。
- 与工具调用一起使用时，需要为函数设置严格模式，并关闭并行调用。
- 响应中出现拒绝内容时，不解析结果，向用户提示。
- 以下场景不支持结构化输出：使用自有数据的检索、Assistants 与 Foundry Agent 服务。其他限制以官方页面为准。

## 嵌入

![图：入库时，文本先切分成块，再转成向量写入索引；查询时，问题同样转成向量，与索引比较，取出相近内容交给模型](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/aoai-embeddings-01.png)

- 嵌入模型把文本转换为一组浮点数，语义相近的文本，向量之间的距离也更近。
- 常见用途是向量检索、分类和聚类。检索增强生成中的切分与向量化，见 [切分与向量化](https://docs.lunalight.top/article/rag-chunking-vectorization)；索引中向量字段的设计，见 [索引字段](https://docs.lunalight.top/article/search-index-fields)。
- 向量的维度由所用的嵌入模型决定。不同模型生成的向量不能直接比较。
- 一次请求可以传入多条文本。输入条数与一次请求的 token 总量都有上限，超限会返回请求错误。按官方页面的建议拆分批量请求。
- 认证方式与所需角色，以官方页面和 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac) 为准。

## 实操

以下入口只做跳转，操作步骤以官方页面为准。

- [函数调用](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling)：两种接口下的工具声明、回传结果与并行调用。
- [结构化输出](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs)：JSON Schema 输出的写法、两种接口的差异与不支持的场景。
- [使用 Azure OpenAI 生成嵌入](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/embeddings)：嵌入调用的写法、认证方式与输入上限。
- [使用 Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：Responses API 中的函数调用输出项与内置工具。

## 排错

| 现象 | 处理 |
| --- | --- |
| 函数参数不是合法的 JSON | 应用端捕获解析错误，必要时重新请求 |
| 工具调用缺少回传结果 | 核对每个调用标识都有对应的结果 |
| 模型不调用函数，或参数不对 | 改进函数与参数的描述，写清用途和格式 |
| 结构化输出请求被拒绝，提示 Schema 不支持 | 对照官方页面的关键字清单，删除对应约束 |
| 嵌入请求返回请求错误 | 按官方页面检查输入条数、单条长度与 token 总量，拆分请求 |
| 响应中出现拒绝内容 | 按拒绝处理，不解析内容 |

通用的错误码与重试规则，见 [调用入口、对照与错误处理](https://docs.lunalight.top/article/aoai-responses-api)。

## 清理

- 工具调用与结构化输出不创建资源，无需清理。
- 嵌入与对话调用的计费，见 [模型计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。

## 限制

- 支持的模型、API 与部署类型因模型而异，以模型详情为准。
- 工具调用与结构化输出的支持范围、Schema 限制与 API 行为随版本变化，以官方页面为准。
- 嵌入模型的输入上限、可用区域与可用性，以官方页面为准。

## 相关页面

- [调用入口、对照与错误处理](https://docs.lunalight.top/article/aoai-responses-api)：两种调用入口的对照，错误码与重试。
- [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)：工具调用的通用设计与安全要求。
- [切分与向量化](https://docs.lunalight.top/article/rag-chunking-vectorization)：检索增强生成中向量的生成与切分。

## 参考来源

- [函数调用](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling)：两种接口的工具声明、回传结果与并行调用。
- [结构化输出](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs)：JSON Schema 输出、两种接口的写法与限制。
- [使用 Azure OpenAI 生成嵌入](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/embeddings)：嵌入调用、认证与批量输入的说明。
- [使用 Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：函数调用输出项与内置工具。
