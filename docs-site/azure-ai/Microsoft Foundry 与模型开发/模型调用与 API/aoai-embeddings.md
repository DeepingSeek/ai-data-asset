---
title: 用嵌入模型生成向量
slug: aoai-embeddings
category: Microsoft Foundry 与模型开发 > 模型调用与 API
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/embeddings
read_scope: 正文已读
---

# 用嵌入模型生成向量

调用嵌入模型的 `embeddings.create` 接口，传入一段文本，从返回结果的第一项读取向量。向量是一组浮点数。语义相近的文本，向量之间的距离也更近。向量可用于向量检索、分类和聚类。

## 与 RAG 的关系

RAG（检索增强生成）用向量做语义检索。入库时，文本先切分成块，每块再转成向量写入索引。查询时，问题同样转成向量，与索引中的向量比较，取出相近的内容交给模型。

![图：入库时，文本先切分成块，再转成向量写入索引；查询时，问题同样转成向量，与索引比较，取出相近内容交给模型](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/aoai-embeddings-01.png)

切分与向量化的做法见 [切分与向量化](https://docs.lunalight.top/article/rag-chunking-vectorization)。索引中向量字段的设计见 [索引字段](https://docs.lunalight.top/article/search-index-fields)。

## 前提

- 已部署一个嵌入模型，记下部署名。部署名填入 `model` 参数。
- 记下资源名称。端点形如 `https://<资源名称>.openai.azure.com/openai/v1/`，结尾的 `/openai/v1/` 不能省略。
- 本机装有 Python，并安装 SDK 与认证库：`pip install openai azure-identity`。
- 本机执行过 `az login`，当前账户在该资源上具有 `Cognitive Services OpenAI User` 角色。官方页面推荐 Microsoft Entra ID 认证。

## 步骤

1. 新建一个 Python 文件，粘贴下面的代码，把 `<资源名称>` 与 `<嵌入部署名>` 替换为实际值。

示例会输出向量维度和前 5 个值。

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

response = client.embeddings.create(
    model="<嵌入部署名>",
    input="The quick brown fox jumped over the lazy dog.",
)

vector = response.data[0].embedding
print(f"维度：{len(vector)}")
print(vector[:5])
```

2. 在终端运行该脚本。

## 验证

运行成功时，终端输出两行：

- 第一行的数字是向量维度。维度由所用的嵌入模型决定。
- 第二行是向量的前 5 个浮点数。这些数值本身没有固定含义，用于确认服务返回了数据。

## 批量输入

`input` 参数可以传字符串列表，一次请求多条文本，例如 `input=["第一段文本", "第二段文本"]`。

官方页面对输入条数、单条输入长度，以及一次请求的 token 总量都设有上限。具体数字以官方页面为准。超过总量上限的请求返回 HTTP 400。按官方页面的建议，把大批量拆成多次请求。

## 排错

| 现象 | 处理 |
| --- | --- |
| 401 | 重新执行 `az login`，确认令牌的作用域为 `https://ai.azure.com/.default`。 |
| 403 | 当前身份缺少 `Cognitive Services OpenAI User` 角色。在该资源上分配这个角色。 |
| 404 | 端点必须包含 `/openai/v1/`，`model` 必须是有效的部署名。 |
| 400 | 检查请求体、单条输入的 token 数、输入条数和总 token 数。批量上限见上文。 |

## 清理

脚本不创建资源，运行后无需清理。部署和资源的计费方式见 [计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)。

## 限制

- 官方页面列出当前嵌入模型的输入条数、单条长度、请求总 token 与每分钟配额限制。发送批量请求前按官方页面检查这些边界。
- 嵌入模型在某些情况下可能不可靠或带来社会风险。使用前参阅页面中的负责任使用说明。

## 参考来源

- [使用 Azure OpenAI 生成嵌入](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/embeddings)：Python 示例、认证方式、所需角色、批量输入的官方说明、排错与风险说明。
