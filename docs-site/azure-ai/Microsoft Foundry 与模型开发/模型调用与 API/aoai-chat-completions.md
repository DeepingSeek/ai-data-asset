---
title: 用 Chat Completions 完成模型调用
slug: aoai-chat-completions
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/embeddings
read_scope: 正文已读
---

# 用 Chat Completions 完成模型调用

用一个 Python 脚本，通过 Chat Completions 接口发送一组 `messages`，并打印模型回复的文本。Chat Completions 按角色（system、user、assistant）组织对话，回复内容位于 `choices` 列表中。

新应用可从 [Responses API](https://docs.lunalight.top/article/aoai-responses-api) 开始；本页演示 Chat Completions。首次调用示例见 [用 Responses API 完成第一次模型调用](https://docs.lunalight.top/article/aoai-first-call)。

## 前提

- 已部署一个对话模型，记下部署名。部署名填入 `model` 参数。
- 记下资源名称。端点形如 `https://<资源名称>.openai.azure.com/openai/v1/`，结尾的 `/openai/v1/` 不能省略。
- 本机装有 Python，并安装 SDK 与认证库：`pip install openai azure-identity`。
- 本机执行过 `az login`，当前账户在该资源上具有 `Cognitive Services User` 角色。

## 步骤

1. 新建一个 Python 文件，粘贴下面的代码，把 `<资源名称>` 与 `<部署名>` 替换为实际值。

```python
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)

client = OpenAI(
    base_url="https://<资源名称>.openai.azure.com/openai/v1/",
    api_key=token_provider,
)

response = client.chat.completions.create(
    model="<部署名>",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Who were the founders of Microsoft?"},
    ],
)

print(response.choices[0].message.content)
```

2. 在终端运行该脚本。

## 验证

运行成功时，终端输出一段模型回复的文本。把最后一行改为 `print(response.model_dump_json(indent=2))` 可查看完整响应。关键字段如下：

- `id`：本次请求的标识。
- `choices[0].finish_reason`：`stop` 表示模型正常结束。`length` 表示因输出上限或 token 上限而截断。
- `choices[0].message.role`：回复的角色，值为 `assistant`。
- `choices[0].message.content`：回复文本。
- `usage`：输入、输出和总 token 数，即 `prompt_tokens`、`completion_tokens` 和 `total_tokens`。

## 多轮对话

每次请求都要把完整的 `messages` 列表发给模型。模型不保存上一轮的内容。把每轮的回复追加回列表，下一轮才能引用前文。

示例改编自官方页面的多轮对话示例，接在上面的 `client` 之后运行：

```python
conversation = [{"role": "system", "content": "You are a helpful assistant."}]

for question in ["Who founded Microsoft?", "When was the company founded?"]:
    conversation.append({"role": "user", "content": question})
    response = client.chat.completions.create(
        model="<部署名>",
        messages=conversation,
    )
    answer = response.choices[0].message.content
    conversation.append({"role": "assistant", "content": answer})
    print(answer)
```

`messages` 越长，占用的上下文越多。输入加上输出超过模型的上下文上限时，请求会失败。长对话需要由应用自行裁剪历史，或改用 Responses API 由服务端处理截断。

## 与 Responses API 的差异

| 维度 | Chat Completions | Responses API |
| --- | --- | --- |
| 输入形式 | `messages` 数组，按角色列出 | `input` 参数 |
| 对话状态 | 客户端保存，每次请求回传 | 服务端可管理对话状态和截断 |
| 新功能 | 部分较新的功能不在该接口中提供 | 支持较新的功能 |
| 官方建议 | 已有应用的维护 | 新应用优先 |

工具调用的写法见 [函数调用](https://docs.lunalight.top/article/aoai-function-calling)。

## 排错

| 现象 | 处理 |
| --- | --- |
| 401 | 认证失败。Entra ID 方式：重新执行 `az login`，确认令牌的作用域为 `https://ai.azure.com/.default`。密钥方式：确认环境变量 `AZURE_OPENAI_API_KEY` 已设置且有效。 |
| 403 | 当前身份缺少 `Cognitive Services User` 角色。在该资源上分配此角色。角色信息见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)。 |
| 404 | 检查 `model` 是否为门户中的部署名，以及 `base_url` 是否以 `/openai/v1/` 结尾。 |
| 429 | 调用超过速率或配额。在应用中加入退避重试。配额规则见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)。 |
| 参数报错 | 推理模型不支持 `temperature` 等参数，输出上限改用 `max_completion_tokens`。 |

## 清理

脚本不创建资源，运行后无需清理。部署和资源的计费方式见 [计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。

## 限制

- 对话历史由调用方保存。超过上下文上限的请求会失败。
- 推理模型使用 `max_completion_tokens`，不支持 `temperature`、`top_p` 等参数。
- 模型、部署名和区域因环境而异，需按自己的资源替换。

## 参考来源

- [使用 Chat Completions 处理聊天模型](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt)：认证示例、消息结构、多轮对话、`finish_reason`、排错、与 Responses API 的关系。
- [使用 Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：认证写法对照。
- [Foundry Models sold by Azure](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure)：上下文窗口的计算方式。
- [使用 Azure OpenAI 生成嵌入](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/embeddings)：Entra ID 所需角色与 `az login` 说明。
