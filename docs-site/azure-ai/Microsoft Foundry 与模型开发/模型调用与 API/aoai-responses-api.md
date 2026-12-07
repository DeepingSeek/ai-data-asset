---
title: Responses API
slug: aoai-responses-api
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling
read_scope: 正文已读
---

# Responses API

Responses API 是 Azure OpenAI 的多轮响应接口，合并了 Chat Completions 和 Assistants 的部分能力。它可以由服务端保存上下文，并提供内置工具。

## 与 Chat Completions 的主要差异

| 维度 | Chat Completions | Responses API |
| --- | --- | --- |
| 多轮状态 | 客户端每次回传完整 messages | 用 previous_response_id 串接，或把输出项放进下一次 input |
| 结构化输出的字段 | response_format | text.format |
| 内容过滤结果 | prompt_filter_results、content_filter_results | 顶层 content_filters 数组。SDK 通常没有类型定义，需按原始字段读取 |
| 函数调用返回 | role 为 tool 的消息 | function_call_output 项，带 call_id |
| 内置工具 | 无 | Code Interpreter、文件与图片输入等 |
| 存储 | 不适用 | 响应在服务端保存一段时间，可按 ID 删除 |

函数调用的请求与返回格式见 [函数调用](https://docs.lunalight.top/article/aoai-function-calling)。

## 核心能力

| 能力 | 要点 |
| --- | --- |
| 创建、读取、删除响应 | 按响应 ID 操作 |
| 压缩（Compaction） | 支持上下文压缩。可单独调用，也可在请求中配置，参数见官方页面 |
| 流式输出 | 把 stream 设为 true 获取流式结果。流中出错的处理方式见官方页面 |
| 函数调用 | 模型返回 function_call，应用执行后用 function_call_output 继续 |
| 内容过滤 | 被拦截请求的返回形式和过滤结果字段见官方页面 |
| Code Interpreter | 在沙箱中运行 Python。除令牌费用外另有费用，计费与限额以官方页面为准 |
| 图片输入 | 支持 URL、Base64 数据和文件 ID。支持的格式与 detail 参数见官方页面 |
| PDF 输入 | 支持 Base64、文件 ID 或文件 URL |

## 最小示例

下面的示例用 previous_response_id 串接两轮对话。`<部署名>` 需替换为部署名。

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://<资源名称>.openai.azure.com/openai/v1/",
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
)

first = client.responses.create(model="<部署名>", input="解释什么是灾难性遗忘。")
second = client.responses.create(
    model="<部署名>",
    previous_response_id=first.id,
    input="用适合大一学生的语言再解释一次。",
)
print(second.output_text)
```

认证方式有 API 密钥和 Microsoft Entra ID 两种。Entra ID 的依赖、作用域和完整示例见 [第一次模型调用](https://docs.lunalight.top/article/aoai-first-call) 与官方页面。

## 限制

- 图像生成中的多轮编辑与流式输出组合目前不受支持。官方页面未说明这两项能力是否分别不支持。
- PDF 文件上传的 purpose 设为 user_data 目前不支持，可暂时使用 assistants。
- background 模式与流式输出组合时存在已知性能问题。
- 最新功能需要 v1 API。上方示例的端点是 v1 端点，不带 api-version 参数。
- 支持的模型与区域并非全部一致。区域见 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)，模型列表见官方页面。
- 参数细节和计费以官方页面为准。

## 参考来源

- [使用 Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：概述、能力列表、示例、认证方式与已知问题。
- [函数调用](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/function-calling)：两种接口下函数调用请求与返回格式的对照。
