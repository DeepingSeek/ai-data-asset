---
title: RAG 端到端最小示例
slug: rag-minimal-end-to-end
category: RAG 与知识工程 > RAG 架构
type: Post
status: Published
last_synced_at: 2026-11-30
read_scope: 正文已读，覆盖向量与语义查询、嵌入与对话 SDK、搜索角色与创建资源页面
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/search/search-get-started-vector
  - https://learn.microsoft.com/en-us/azure/search/search-get-started-semantic
  - https://learn.microsoft.com/en-us/python/api/azure-search-documents/azure.search.documents.models.vectorizedquery
  - https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/embeddings
  - https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/chatgpt
  - https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/create-resource
  - https://learn.microsoft.com/en-us/azure/search/search-security-rbac
---

# RAG 端到端最小示例

这一页用一个 Python 脚本跑通最小 RAG 链路：把示例文档按固定长度切分，生成向量并写入 Azure AI Search 索引，再用关键词与向量同时查询并启用语义排序，最后让对话模型按编号引用检索到的片段作答。脚本用来确认链路可通，生产化要求见下方限制节。

## 前提

- 一个 Azure AI Search 服务，以及一个带向量字段与语义配置的索引。创建步骤见官方快速开始：[向量搜索](https://learn.microsoft.com/en-us/azure/search/search-get-started-vector)与[语义排序](https://learn.microsoft.com/en-us/azure/search/search-get-started-semantic)。
- 一个嵌入模型部署，用于生成向量。创建资源与部署模型的步骤见[创建资源并部署模型](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/create-resource)（该页面面向 Foundry 经典门户）。
- 一个对话模型部署，用于生成答案。调用方式见[对话模型文档](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/chatgpt)。
- 本地已执行 `az login`。脚本通过 `DefaultAzureCredential` 使用当前登录身份。
- 运行身份在搜索服务上具备数据角色，见排错表。

索引至少包含下列字段，字段名与脚本保持一致：

| 字段 | 说明 |
| --- | --- |
| chunk_id | 键字段，每个切分片段唯一 |
| source_id | 来源文档标识，可检索 |
| content | 片段原文，可检索，并作为语义配置的内容字段 |
| content_vector | 向量字段，维度与嵌入模型的输出一致 |

脚本读取以下环境变量。资源端点形如 `https://YOUR-RESOURCE-NAME.openai.azure.com/openai/v1/`：

| 变量 | 含义 |
| --- | --- |
| AZURE_SEARCH_ENDPOINT | 搜索服务端点 |
| AZURE_SEARCH_INDEX_NAME | 索引名 |
| AZURE_SEARCH_SEMANTIC_CONFIG | 索引中的语义配置名 |
| AZURE_OPENAI_ENDPOINT | Azure OpenAI 资源端点 |
| EMBED_DEPLOYMENT | 嵌入模型部署名 |
| CHAT_DEPLOYMENT | 对话模型部署名 |

## 步骤

以下脚本按 (a) 到 (f) 的顺序组织。每段代码都依赖前面的公共初始化。运行前安装依赖：`pip install azure-search-documents azure-identity openai`。

![图：最小 RAG 示例的写入索引与查询回答两段流程，标出搜索索引、嵌入部署与对话部署三个组件](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/rag-minimal-end-to-end-01.png)

### 公共初始化

```python
import os
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
from azure.search.documents import SearchClient
from azure.search.documents.models import VectorizedQuery
from openai import OpenAI

SEARCH_ENDPOINT = os.environ["AZURE_SEARCH_ENDPOINT"]
INDEX_NAME = os.environ["AZURE_SEARCH_INDEX_NAME"]
SEMANTIC_CONFIG = os.environ["AZURE_SEARCH_SEMANTIC_CONFIG"]
OPENAI_ENDPOINT = os.environ["AZURE_OPENAI_ENDPOINT"]
EMBED_DEPLOYMENT = os.environ["EMBED_DEPLOYMENT"]
CHAT_DEPLOYMENT = os.environ["CHAT_DEPLOYMENT"]

credential = DefaultAzureCredential()
search_client = SearchClient(endpoint=SEARCH_ENDPOINT, index_name=INDEX_NAME, credential=credential)

token_provider = get_bearer_token_provider(credential, "https://ai.azure.com/.default")
openai_client = OpenAI(base_url=OPENAI_ENDPOINT, api_key=token_provider)
```

### (a) 按固定长度切分

按字符数切分，相邻片段保留一段重叠，避免句子在边界处被截断。

```python
def chunk_fixed(text: str, size: int = 500, overlap: int = 50) -> list[str]:
    chunks = []
    start = 0
    while start < len(text):
        chunks.append(text[start:start + size])
        start += size - overlap
    return chunks
```

### (b) 调用嵌入模型生成向量

`model` 参数填写部署名。返回值中每个输入对应 `response.data` 里的一项。

```python
def embed(texts: list[str]) -> list[list[float]]:
    response = openai_client.embeddings.create(model=EMBED_DEPLOYMENT, input=texts)
    return [item.embedding for item in response.data]
```

### (c) 上传到索引

`upload_documents` 返回每条文档的结果。脚本检查 `succeeded`，有失败项时抛出异常，并列出每项的 `key` 与 `error_message`。

```python
def upload(source_id: str, chunks: list[str], vectors: list[list[float]]) -> None:
    docs = [
        {
            "chunk_id": f"{source_id}-{i}",
            "source_id": source_id,
            "content": text,
            "content_vector": vec,
        }
        for i, (text, vec) in enumerate(zip(chunks, vectors))
    ]
    results = search_client.upload_documents(documents=docs)
    failed = [(r.key, r.error_message) for r in results if not r.succeeded]
    if failed:
        raise RuntimeError(f"上传失败：{failed}")


def ingest(source_id: str, text: str) -> None:
    chunks = chunk_fixed(text)
    vectors = embed(chunks)
    upload(source_id, chunks, vectors)


ingest("doc-1", "此处放入示例文档的正文，可以是虚构或公开内容。")
```

### (d) 混合查询并启用语义排序

同时传入 `search_text` 与 `vector_queries` 即为混合查询。`query_type="semantic"` 配合 `semantic_configuration_name` 启用语义排序，名称必须与索引中的语义配置一致。

```python
def search_chunks(question: str, top: int = 5) -> list[dict]:
    query_vector = embed([question])[0]
    vector_query = VectorizedQuery(
        vector=query_vector,
        k_nearest_neighbors=top,
        fields="content_vector",
        kind="vector",
    )
    results = search_client.search(
        search_text=question,
        vector_queries=[vector_query],
        query_type="semantic",
        semantic_configuration_name=SEMANTIC_CONFIG,
        select=["chunk_id", "source_id", "content"],
        top=top,
    )
    return [dict(r) for r in results]
```

### (e) 拼接提示词，要求按编号引用

每个片段前加上序号，并把 `chunk_id` 写在同一行，便于回查来源。

```python
def build_prompt(question: str, hits: list[dict]) -> str:
    sources = "\n".join(
        f"[{i}] (chunk_id: {h['chunk_id']}) {h['content']}"
        for i, h in enumerate(hits, start=1)
    )
    return (
        "请只依据下列来源回答问题。每个结论后用方括号标注来源编号，例如 [1]。"
        "来源不足以回答时直接说明。\n\n"
        f"来源：\n{sources}\n\n问题：{question}"
    )
```

### (f) 调用对话模型并输出答案

```python
def ask(question: str) -> tuple[str, list[dict]]:
    hits = search_chunks(question)
    messages = [
        {"role": "system", "content": "你是企业知识助手，只依据用户提供的来源回答，并用方括号标注来源编号。"},
        {"role": "user", "content": build_prompt(question, hits)},
    ]
    response = openai_client.chat.completions.create(model=CHAT_DEPLOYMENT, messages=messages)
    return response.choices[0].message.content, hits


if __name__ == "__main__":
    question = "此处放入一个能在示例文档中找到答案的问题。"
    answer, hits = ask(question)
    print(answer)
    for i, h in enumerate(hits, start=1):
        print(i, h["chunk_id"])
```

## 验证

- 步骤 (c) 的上传没有抛出 `RuntimeError`，说明每个片段都已写入索引。也可以在门户的搜索资源管理器中查看索引里的文档。
- 脚本末尾打印的编号列表中，每一项都对应一个 `chunk_id`。`chunk_id` 的格式为 `来源 ID-序号`，可以对应到步骤 (a) 切出的某一段。
- 答案中的方括号编号应落在编号列表范围内，并且被引用的编号所指的片段确实包含答案依据。答案中没有任何编号，或编号超出列表范围，说明提示词或检索结果有问题，转到排错表。

## 排错

| 现象 | 检查 | 处理 |
| --- | --- | --- |
| 认证失败，上传或查询被拒绝 | 运行身份在搜索服务上的角色 | 上传需要 Search Index Data Contributor，只查询可用 Search Index Data Reader。角色在搜索服务上分配 |
| 对话或嵌入调用返回 401 或 403 | 本地是否执行 `az login`，身份是否有 Cognitive Services OpenAI User 角色 | 重新登录，并确认 token 的 scope 为 `https://ai.azure.com/.default` |
| 索引字段不匹配，向量维度与嵌入模型不一致 | 打印 `len(vectors[0])`，与索引中 `content_vector` 的维度对照 | 维度不一致时，按快速开始重新创建索引（维度在索引定义中指定），再重新上传 |
| 语义配置名错误 | `AZURE_SEARCH_SEMANTIC_CONFIG` 与索引中语义配置的名称是否相同 | 名称不同则改为索引中的名称。脚本中的名称由环境变量提供，不要写死在代码中 |
| 上传部分失败 | `upload` 抛出的 `failed` 列表 | 按 `error_message` 修正字段或数据后重新上传 |
| 无结果或结果不相关 | 1. 上传结果是否全部成功；2. 搜索资源管理器中用同一问题能否查到内容；3. 切分过短或过长，导致片段语义不完整 | 确认文档已入索引后，调整 `size` 与 `overlap` 重新切分并上传。如果查询中加了过滤条件，先去掉过滤条件再试 |

## 清理

- 删除测试索引。索引中的文档不再需要时，连同索引一起删除，避免残留资源。
- 删除不再使用的嵌入与对话模型部署。
- 示例文档使用虚构或公开内容，不把内部文档放进测试索引。
- 环境变量中的端点与密钥不写进代码、截图或文档。脚本使用 Microsoft Entra ID 登录，不需要在代码中保存密钥。
- 搜索服务、索引和模型部署在保留期间可能产生费用，费用情况在 Azure 门户的成本管理中查看。

## 限制

- 示例不做权限过滤。按用户或组限制可见内容的做法见[安全过滤](https://docs.lunalight.top/article/search-security-filter)。
- 示例不做增量更新。文档变更后的重新切分、重新向量化与删除，本页不处理。
- 示例不做生产级错误处理，没有重试、限流退避和日志。
- 切分只按字符数进行，不考虑段落与标题。切分策略的比较见[分块与向量化](https://docs.lunalight.top/article/rag-chunking-vectorization)。
- 语义排序的启用条件与配置方式，以[语义排序快速开始](https://learn.microsoft.com/en-us/azure/search/search-get-started-semantic)为准。

## 相关页面

- [分块与向量化](https://docs.lunalight.top/article/rag-chunking-vectorization)
- [语义排序](https://docs.lunalight.top/article/search-semantic-ranker)
- [检索类型](https://docs.lunalight.top/article/search-retrieval-types)
- [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)

## 参考来源

- [快速开始：向量搜索](https://learn.microsoft.com/en-us/azure/search/search-get-started-vector)：`SearchClient`、`upload_documents`、`vector_queries` 与混合查询的 Python 写法。
- [快速开始：语义排序](https://learn.microsoft.com/en-us/azure/search/search-get-started-semantic)：`query_type="semantic"`、`semantic_configuration_name` 的用法与语义配置名。
- [VectorizedQuery 类](https://learn.microsoft.com/en-us/python/api/azure-search-documents/azure.search.documents.models.vectorizedquery)：构造参数 `vector`、`k_nearest_neighbors`、`fields`、`kind`。
- [使用 Azure OpenAI 生成嵌入](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/embeddings)：`OpenAI` 客户端、`embeddings.create` 与返回值读取方式，以及输入长度相关限制。
- [使用 Azure OpenAI 对话模型](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/chatgpt)：`chat.completions.create` 与 `response.choices[0].message.content` 的用法。
- [创建 Azure OpenAI 资源并部署模型](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/create-resource)：资源与部署的创建步骤，以及部署名在 API 调用中的作用。
- [使用 Azure 角色连接 Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-security-rbac)：数据读写角色的名称与用途。
