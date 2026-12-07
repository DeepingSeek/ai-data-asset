---
title: 结构化输出
slug: aoai-structured-outputs
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs
read_scope: 正文已读
---

# 结构化输出

结构化输出让模型的回答严格符合你给出的 JSON Schema。适用于数据抽取、函数参数和多步骤工作流。

JSON mode 只保证输出是合法的 JSON，结构化输出还保证输出符合指定的 schema。Chat Completions 用 `response_format` 定义 schema，Responses 用 `text.format` 定义。

## 前提

- 一个支持结构化输出的模型部署，并记下部署名。
- 端点形如 `https://<资源名称>.openai.azure.com/openai/v1/`。
- 本机装有 Python，并安装 `openai` 与 `pydantic`。

## 步骤一：用 Chat Completions 解析为 Pydantic 模型

下面的代码用 Pydantic 定义结构，SDK 把模型返回的内容解析为该对象。

```python
import os
from pydantic import BaseModel
from openai import OpenAI

client = OpenAI(
    base_url="https://<资源名称>.openai.azure.com/openai/v1/",
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
)

class CalendarEvent(BaseModel):
    name: str
    date: str
    participants: list[str]

completion = client.beta.chat.completions.parse(
    model="<部署名>",
    messages=[
        {"role": "system", "content": "Extract the event information."},
        {"role": "user", "content": "Alice and Bob are going to a science fair on Friday."},
    ],
    response_format=CalendarEvent,
)
message = completion.choices[0].message
if message.refusal:
    raise RuntimeError(message.refusal)
print(message.parsed)
```

## 步骤二：用 Responses 直接传入 JSON Schema

这种写法直接传入 JSON Schema，不依赖 SDK 的解析辅助方法。

```python
import json
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://<资源名称>.openai.azure.com/openai/v1/",
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
)

schema = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "date": {"type": "string"},
        "participants": {"type": "array", "items": {"type": "string"}},
    },
    "required": ["name", "date", "participants"],
    "additionalProperties": False,
}

response = client.responses.create(
    model="<部署名>",
    input="Extract the event information: Alice and Bob are going to a science fair on Friday.",
    text={"format": {
        "type": "json_schema",
        "name": "CalendarEventResponse",
        "schema": schema,
        "strict": True,
    }},
)
event = json.loads(response.output_text)
print(event)
```

## 与函数调用一起使用

在函数定义中设置 `strict: true`，并把 `parallel_tool_calls` 设为 `false`。结构化输出不支持并行函数调用。

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_delivery_date",
        "description": "查询订单的预计送达日期",
        "strict": True,
        "parameters": {
            "type": "object",
            "properties": {"order_id": {"type": "string"}},
            "required": ["order_id"],
            "additionalProperties": False,
        },
    },
}]

messages = [{"role": "user", "content": "订单 A123 什么时候到？"}]

response = client.chat.completions.create(
    model="<部署名>",
    messages=messages,
    tools=tools,
    parallel_tool_calls=False,
)
```

完整的函数调用往返流程见 [函数调用](https://docs.lunalight.top/article/aoai-function-calling)。

## 编写 schema 的规则

- 所有字段都列入 `required`。可选字段用可空的联合类型表示，例如 `["string", "null"]`。
- 每个对象都设置 `additionalProperties` 为 `false`。
- 支持的类型：string、number、boolean、integer、object、array、enum、anyOf。根对象不能是 anyOf。
- 支持 `$defs` 和递归引用（`$ref`）。
- 对象属性数量和嵌套层数有上限，具体数值以官方页面为准。
- 输出字段的顺序与 schema 中的顺序一致。

## 排错

| 现象 | 处理 |
| --- | --- |
| 请求被拒绝，提示 schema 不支持 | 对照下方“不支持的关键字”，删除对应约束。 |
| 可选字段缺失 | 把字段设为必填，并使用可空的联合类型。 |
| 函数调用出现多个并行调用 | 把 `parallel_tool_calls` 设为 `false`。 |
| 在 Assistants 或 Foundry Agent Service 中使用无效 | 这些场景不支持结构化输出，改用 Responses 或 Chat Completions。 |
| 响应中出现 refusal | 按拒绝处理，不解析内容，并向用户提示。 |

## 不支持的关键字

清单可能随版本变化，以官方页面为准。

| 类型 | 不支持的关键字 |
| --- | --- |
| 字符串 | minLength、maxLength、pattern、format |
| 数字 | minimum、maximum、multipleOf |
| 对象 | patternProperties、unevaluatedProperties、propertyNames、minProperties、maxProperties |
| 数组 | unevaluatedItems、contains、minContains、maxContains、minItems、maxItems、uniqueItems |

## 限制

- 以下场景不支持结构化输出：Bring your own data（使用自有数据）、Assistants 与 Foundry Agent 服务、gpt-audio 与 gpt-audio-mini。
- 支持的模型、版本和 API 版本以官方页面的列表为准。

## 参考来源

- [结构化输出](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs)：JSON Schema 输出的用法、两种 API 的写法、schema 限制、不支持的场景与多语言示例。
