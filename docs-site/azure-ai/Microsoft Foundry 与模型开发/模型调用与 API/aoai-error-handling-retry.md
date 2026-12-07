---
title: 处理错误与重试
slug: aoai-error-handling-retry
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
  - https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle
  - https://github.com/openai/openai-python
read_scope: 正文已读
---

遇到 429 或超时时，应用应当等待一段时间后重新发送同一个请求，等待时间随重试次数指数增长。429 表示请求超出了部署的速率限制，或服务暂时无法处理请求。超时表示请求在设定的时间内没有返回。示例使用 OpenAI Python SDK 的 `max_retries` 与 `timeout` 参数，再加一段应用层退避代码，处理这两类错误。

## 解决的典型问题

- 429 后请求直接失败，需要让应用自动重试。
- 请求长时间没有返回，需要设置超时并重试。
- 某个错误码是否值得重试。

## 前提

- 已部署一个 Azure OpenAI 模型，并记下资源端点和部署名。部署名填在请求的 `model` 参数中。
- 已安装 SDK 和身份库：`pip install openai azure-identity`。
- 将资源端点和部署名设为环境变量 `AZURE_OPENAI_ENDPOINT`、`AZURE_OPENAI_DEPLOYMENT`。使用 API key 时，再设置 `AZURE_OPENAI_API_KEY`；使用 Entra ID 时，先执行 `az login`，并确认当前身份在资源上具有 `Cognitive Services OpenAI User` 角色。
- 示例使用 Azure OpenAI v1 API，端点会追加 `/openai/v1/`，不需要 `api-version` 参数。

## 步骤

1. 把下面的代码保存为 `retry_example.py`，设置环境变量后运行 `python retry_example.py`。

```python
import os
import random
import time

import openai
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
from openai import OpenAI

# SDK 内置重试次数。设为 0 后，重试由下面的应用层退避统一处理，避免两层重试叠加。
SDK_MAX_RETRIES = 0
# 最多尝试次数（含第一次请求）
MAX_ATTEMPTS = 5
# 第一次退避的基础时长（秒）与单次等待的上限（秒）
BASE_DELAY_SECONDS = 1.0
MAX_DELAY_SECONDS = 30.0
# 429 与连接错误（包括超时）可重试
RETRYABLE_ERRORS = (openai.RateLimitError, openai.APIConnectionError)

api_key = os.getenv("AZURE_OPENAI_API_KEY")
if not api_key:
    api_key = get_bearer_token_provider(
        DefaultAzureCredential(), "https://ai.azure.com/.default"
    )

client = OpenAI(
    base_url=f"{os.environ['AZURE_OPENAI_ENDPOINT'].rstrip('/')}/openai/v1/",
    api_key=api_key,
    max_retries=SDK_MAX_RETRIES,
    timeout=10.0,  # 单次请求的超时时间（秒）
)


def chat_with_retry(**kwargs):
    for attempt in range(1, MAX_ATTEMPTS + 1):
        try:
            return client.chat.completions.create(**kwargs)
        except RETRYABLE_ERRORS as exc:
            if attempt == MAX_ATTEMPTS:
                raise
            delay = min(MAX_DELAY_SECONDS, BASE_DELAY_SECONDS * 2 ** (attempt - 1))
            delay *= 0.5 + random.random() / 2  # 随机抖动，避免多个客户端同时重试
            print(f"第 {attempt} 次请求失败（{type(exc).__name__}），{delay:.1f} 秒后重试")
            time.sleep(delay)


if __name__ == "__main__":
    response = chat_with_retry(
        model=os.environ["AZURE_OPENAI_DEPLOYMENT"],  # 填部署名
        messages=[{"role": "user", "content": "用一句话介绍 Azure OpenAI。"}],
    )
    print(response.choices[0].message.content)
```

2. 说明代码中的几个参数：
   - `max_retries=0` 关闭 SDK 内置重试。自定义重试外层若再叠加 SDK 重试，每次应用层尝试都会触发多次请求。若只需要 SDK 内置重试，把 `SDK_MAX_RETRIES` 改为 `2` 以上，删除 `chat_with_retry` 的循环，并直接调用 `client.chat.completions.create`。
   - `timeout=10.0` 把单次请求的超时设为 10 秒。SDK 的默认超时为 10 分钟。
   - `RETRYABLE_ERRORS` 对 429 和连接错误重试；`APITimeoutError` 是连接错误的一种。其他异常直接抛出。
   - 退避时长按 `BASE_DELAY_SECONDS × 2^(次数−1)` 计算，上限为 `MAX_DELAY_SECONDS`，再乘以 0.5 到 1.0 之间的随机数。
   - 示例没有读取 429 响应中的 `retry-after-ms` 头。应用可优先采用该头指定的等待时间，再用指数退避作为回退。

## 验证

1. 把代码中的 `timeout=10.0` 临时改为 `timeout=0.001`，运行脚本。
2. 若输出中出现 `APITimeoutError` 或 `APIConnectionError` 的重试记录，说明重试逻辑生效。前四次失败会打印重试记录，第五次失败后脚本抛出异常。
3. 验证完成后把 `timeout` 改回 `10.0`。

## 错误码对照

| 状态码 | SDK 异常类 | 含义 | SDK 默认是否重试 | 本示例的处理 |
| --- | --- | --- | --- | --- |
| 400 | `BadRequestError` | 请求被拒绝，例如输入超出长度限制 | 否 | 不重试。缩短输入或修正请求体后再发送。 |
| 401 | `AuthenticationError` | 认证失败 | 否 | 不重试。检查 API key 与端点。 |
| 403 | `PermissionDeniedError` | 没有访问权限 | 否 | 不重试。检查访问权限。 |
| 404 | `NotFoundError` | 资源不存在 | 否 | 不重试。检查 `model` 参数是否填的是部署名。 |
| 429 | `RateLimitError` | 超出速率限制，或服务暂时无法处理请求 | 是，默认 2 次 | 指数退避后重试。 |
| 500 及以上 | `InternalServerError` | 服务端错误 | 是，默认 2 次 | 本示例不重试。需要时把该类加入 `RETRYABLE_ERRORS`，并把 `SDK_MAX_RETRIES` 改为默认值。 |
| 无响应码 | `APIConnectionError` | 无法连接 API，例如网络问题或超时 | 是，默认 2 次 | 本例关闭 SDK 重试，由应用层按退避策略重试。 |

本表列出 HTTP 状态码与 SDK 异常的对应关系；Azure 特有的错误体代码不在表中。

![图：请求失败后的处理路径，区分可重试错误与直接抛出的错误](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/aoai-error-handling-retry-01.png)

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 429，消息为 "Rate limit is exceeded" 类 | 请求超出部署的 TPM 或 RPM | 退避重试。在 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) 中检查部署的 TPM 分配。 |
| 429，消息为 "System is experiencing high demand" 类 | 后端容量紧张，通常是暂时的 | 按 `retry-after-ms` 的时长等待后重试。持续出现时，评估预留部署类型。 |
| 429，响应头 `x-ratelimit-limit-tokens` 低于部署配置的 TPM | 标准部署的限额被系统临时下调 | 退避重试。官方页面说明这种调整通常在几小时内恢复。 |
| 重试次数用完后仍是 429 | 重试间隔过短。失败的请求也计入速率限制 | 增大 `BASE_DELAY_SECONDS`，或降低并发。 |
| 频繁超时 | `timeout` 设得太短，或输出过长 | 增大 `timeout`，并限制生成的输出长度。 |
| 抛出 `APIConnectionError` | 连接阶段失败或超时，SDK 以连接错误抛出 | 示例已对 `openai.APIConnectionError` 重试；持续失败时检查网络和端点。 |
| 400 | 输入超出长度限制等原因 | 不重试。缩短输入。 |
| 404 | `model` 参数填的是模型名，不是部署名 | 改为部署名。 |
| 401 或 403 | 密钥、端点或访问权限有误 | 检查环境变量与访问权限。 |

## 限制

- 具体异常类以所用 SDK 版本为准。`openai.RateLimitError`、`openai.APITimeoutError` 与 `openai.APIConnectionError` 的名称来自官方 SDK 文档。
- 示例采用 Azure OpenAI v1 API。长时间运行的应用可使用 Entra ID token provider，SDK 会自动获取和刷新令牌。
- 退避参数（基础时长、上限、尝试次数）是示例取值，不是官方推荐值。
- 速率限制规则、等级和配额数值见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)，并以官方页面为准。

## 参考来源

- [Azure OpenAI v1 API](https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle)：v1 endpoint、无需 `api-version` 的请求方式，以及 Entra ID token provider 的自动刷新。
- [Manage Azure OpenAI in Microsoft Foundry Models quota](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota)：429 的类型、速率限制响应头、退避重试的写法，以及 SDK 内置重试与自定义重试不应叠加的说明。
- [Azure OpenAI in Microsoft Foundry Models 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：TPM 与 RPM 的限流规则，以及 HTTP 429 的触发条件。
- [openai-python（官方 SDK 仓库）](https://github.com/openai/openai-python)：`max_retries` 的默认值与可重试的错误类型、`timeout` 默认值，以及状态码与异常类的映射。
