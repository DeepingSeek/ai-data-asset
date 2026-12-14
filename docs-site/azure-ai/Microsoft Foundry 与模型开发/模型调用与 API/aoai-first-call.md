---
title: 用 Responses API 完成第一次模型调用
slug: aoai-first-call
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses
read_scope: 正文已读
---

# 用 Responses API 完成第一次模型调用

用一个 Python 脚本，通过 Responses API 向已部署的模型发送一条文本请求，并打印返回的响应对象。

## 前提

- 已部署一个 Azure OpenAI 模型，并记下部署名。
- 记下资源名称，端点形如 `https://<资源名称>.openai.azure.com/openai/v1/`。
- 本机装有 Python，并安装 SDK 与认证库：`pip install openai azure-identity`。
- 使用 Entra ID 认证时，当前登录账户需要具备访问该资源的角色，具体角色名称以官方页面为准。
- Entra ID 认证的角色分工与分配方法见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)。
- 还没有部署模型？先看 [入门：三步跑通](https://docs.lunalight.top/article/first-model-and-agent)。

## 步骤

1. 新建一个 Python 文件，粘贴下面的代码，把 `<资源名称>` 和 `<部署名>` 替换为实际值。

```python
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)
client = OpenAI(
    base_url="https://<资源名称>.openai.azure.com/openai/v1/",
    api_key=token_provider(),
)
response = client.responses.create(
    model="<部署名>",
    input="This is a test."
)
print(response.model_dump_json(indent=2))
```

2. 在终端运行该脚本。

## 验证

运行成功时：

- 终端输出一段 JSON，即完整的响应对象。
- `output` 数组中包含模型生成的消息。

同一个输入，每次返回的文本可能不同。

## 备选：使用 API 密钥

官方仍支持 API 密钥认证，但推荐使用 Entra ID。改用密钥时，在环境变量中设置 `AZURE_OPENAI_API_KEY`，并把客户端改为：

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
    base_url="https://<资源名称>.openai.azure.com/openai/v1/",
)
```

其余步骤不变。

## 排错

| 现象 | 处理 |
| --- | --- |
| 认证失败 | Entra ID：检查账户的角色分配，以及令牌作用域 `https://ai.azure.com/.default`。密钥：检查环境变量 `AZURE_OPENAI_API_KEY` 是否设置且有效。 |
| 找不到端点或部署 | 核对 `base_url` 中的资源名称，以及 `model` 中的部署名。 |
| 模型在当前区域不可用 | 不是每个模型都能在每个区域使用。见 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。 |
| 返回 429 | 增加重试与退避。配额规则见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)。 |
| 请求被内容过滤拦截 | 过滤结果字段的读取方式见 [Responses API](https://docs.lunalight.top/article/aoai-responses-api)。 |

## 清理

- 删除单条响应数据：`client.responses.delete("<response_id>")`。
- 响应在服务端保存一段时间，保留期限以官方页面为准。
- 删除部署或资源对计费的影响，见 [计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。

## 限制

- 示例在创建客户端时获取一次令牌，适合短时间运行的脚本。长时间运行的程序需要按当前 SDK 的官方说明刷新令牌。
- 模型部署名、区域和 SDK 版本因环境而异，需按自己的部署替换。

## 参考来源

- [使用 Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)：最小示例、Entra ID 与 API 密钥认证、角色要求、清理方式。
