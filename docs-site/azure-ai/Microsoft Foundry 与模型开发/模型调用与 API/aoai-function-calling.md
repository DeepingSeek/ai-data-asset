---
title: 函数调用
slug: aoai-function-calling
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-11-27
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses
read_scope: 正文已读
---

# 函数调用

Azure OpenAI 的函数调用有两种写法：Chat Completions 和 Responses。本页对照两者的请求格式与结果回传方式，并给出可运行的最小示例。

函数调用的通用概念、工具设计和安全要求，见 [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)。

## 前提

- 一个支持函数调用的模型部署，并记下部署名。
- 端点形如 `https://<资源名称>.openai.azure.com/openai/v1/`。
- 认证方式为 API 密钥或 Microsoft Entra ID。

## 两种写法的对照

| 环节 | Chat Completions | Responses |
| --- | --- | --- |
| 工具声明 | `tools` 每项为 `{"type": "function", "function": {name, description, parameters}}` | `tools` 每项为扁平结构 `{"type": "function", name, description, parameters}` |
| 模型返回的调用 | `message.tool_calls`，每项含 `id`、`function.name`、`function.arguments` | `output` 中 `type` 为 `function_call` 的项，含 `call_id`、`name`、`arguments` |
| 回传结果 | 追加一条 `role` 为 `tool` 的消息，并带 `tool_call_id` | 追加一项 `type` 为 `function_call_output` 的内容，并带 `call_id` 与 `output` |
| 继续生成 | 再次调用 chat.completions，传入包含工具结果的完整 messages | 把返回的输出项和工具结果追加到 input，再次调用 responses |
| 并行调用 | 一次响应可含多个 tool_calls，每个都要回传结果 | 一次响应可含多个 function_call 项，每个都要用对应的 call_id 回传结果 |

Chat Completions 的 `functions` 和 `function_call` 参数已弃用，改用 `tools` 和 `tool_choice`。`tool_choice` 可设为 `auto`（默认）、`none`，或指定某个函数名强制调用。

![图：函数调用的往返过程，从带 tools 的请求到按 id 回传结果](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/aoai-function-calling-01.png)

## 最小示例：Chat Completions

```python
import json
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://<资源名称>.openai.azure.com/openai/v1/",
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
)
MODEL = "<部署名>"

def get_order_status(order_id):
    # 示例实现，替换为可信的数据源
    return {"order_id": order_id, "status": "Shipped"}

tools = [{
    "type": "function",
    "function": {
        "name": "get_order_status",
        "description": "查询订单状态",
        "parameters": {
            "type": "object",
            "properties": {"order_id": {"type": "string"}},
            "required": ["order_id"],
        },
    },
}]

messages = [{"role": "user", "content": "订单 A123 的状态是什么？"}]

# 第一次调用：模型决定是否调用函数
first = client.chat.completions.create(
    model=MODEL, messages=messages, tools=tools, tool_choice="auto",
)
message = first.choices[0].message
messages.append(message)

# 执行函数，并按 tool_call_id 回传结果
for call in message.tool_calls or []:
    args = json.loads(call.function.arguments)
    result = get_order_status(args["order_id"])
    messages.append({
        "role": "tool",
        "tool_call_id": call.id,
        "content": json.dumps(result, ensure_ascii=False),
    })

# 第二次调用：得到基于工具结果的最终回答
final = client.chat.completions.create(model=MODEL, messages=messages)
print(final.choices[0].message.content)
```

## 最小示例：Responses

```python
import json
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://<资源名称>.openai.azure.com/openai/v1/",
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
)
MODEL = "<部署名>"

def get_order_status(order_id):
    # 示例实现，替换为可信的数据源
    return {"order_id": order_id, "status": "Shipped"}

tools = [{
    "type": "function",
    "name": "get_order_status",
    "description": "查询订单状态",
    "parameters": {
        "type": "object",
        "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"],
        "additionalProperties": False,
    },
}]

conversation = [{"role": "user", "content": "订单 A123 的状态是什么？"}]

response = client.responses.create(model=MODEL, input=conversation, tools=tools)

# 保留模型返回的输出项（含 function_call），再追加工具结果
conversation += [item.model_dump(exclude_none=True) for item in response.output]
for item in response.output:
    if item.type == "function_call":
        args = json.loads(item.arguments)
        result = get_order_status(args["order_id"])
        conversation.append({
            "type": "function_call_output",
            "call_id": item.call_id,
            "output": json.dumps(result, ensure_ascii=False),
        })

final = client.responses.create(model=MODEL, input=conversation, tools=tools)
print(final.output_text)
```

## 排错

| 现象 | 处理 |
| --- | --- |
| arguments 不是合法 JSON | 官方提示返回的 JSON 不一定总是有效。应用端用 try/except 处理解析错误，必要时重新请求。 |
| 多个调用只回传了部分结果 | 每个调用都需要一条对应的结果（tool_call 的 id 或 function_call 的 call_id），否则下一次调用会失败。 |
| 模型不调用函数，或参数不对 | 在函数和参数的 description 中写清用途和格式。 |

## 限制

- 支持函数调用的模型、API 和部署类型因模型与版本而异，以模型详情为准。
- 工具和函数描述有长度上限，具体数值以官方页面为准。
- 与结构化输出一起使用（strict 模式）时，需要关闭并行调用，见 [结构化输出](https://docs.lunalight.top/article/aoai-structured-outputs)。

## 参考来源

- [函数调用](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling)：Chat Completions 的函数定义、tool_calls 与 tool 消息格式，tool_choice 与并行调用示例。
- [使用 Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：Responses 的函数调用输出项与 function_call_output 格式。
