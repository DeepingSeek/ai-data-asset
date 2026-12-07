---
title: 索引字段设计
slug: search-index-fields
category: RAG 与知识工程 > Azure AI Search > 索引与数据摄取
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/search/search-what-is-an-index
  - https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-create-index
  - https://learn.microsoft.com/en-us/azure/search/semantic-how-to-configure
  - https://learn.microsoft.com/en-us/azure/search/search-limits-quotas-capacity
read_scope: 正文已读
---

# 索引字段设计

适用于为新的检索场景设计索引 schema，决定每个字段能否被全文搜索、过滤、排序、做分面，以及能否返回给调用方。

## 解决的典型问题

- 字段该设置哪些属性，才既能检索又不浪费存储？见“字段属性参数表”。
- 字段定义创建后还能修改吗？见“前提”与“排错”。
- 向量字段与语义配置怎样写进索引定义？见“向量与语义配置示例”。

## 前提

- 已列出文档模型与查询需求（全文、过滤、排序、分面、结果展示）。
- 接受一个约束：字段定义在索引创建后基本锁定。新增字段通常可行，修改已有字段一般需要重建索引。语义配置可随时新增或修改，无需重建。
- 开发阶段建议用代码定义 schema，便于反复重建。

## 步骤

| 步骤 | 操作 | 要点 |
| --- | --- | --- |
| 1 | 列出查询需求 | 每个字段对应一个用途：检索、过滤、排序、分面或仅内部使用 |
| 2 | 选择字段类型 | 文本用 Edm.String；多值用 Collection(Edm.String)；数字、时间、地理位置用对应类型；向量用 Collection(Edm.Single) |
| 3 | 显式设置属性 | 不依赖 API 或 SDK 默认值，尤其对敏感字段 |
| 4 | 指定 key 字段 | 恰好一个，类型为 Edm.String |
| 5 | 为向量字段设置维度与向量配置 | 维度须与嵌入模型输出一致；每个向量字段通过 `vectorSearchProfile` 引用一个配置 |
| 6 | 用代码重建验证 | 通过脚本创建、导入、删除索引，减少手工改动 |

## 字段属性参数表

| 属性 | 含义 | 注意 |
| --- | --- | --- |
| searchable | 参与全文或向量搜索 | 只有字符串类型可设为可搜索；文本会经过分词 |
| filterable | 可用于 $filter | 字符串过滤按完整值匹配，不分词 |
| sortable | 可用于排序 | Collection(Edm.String) 不能排序 |
| facetable | 可用于分面计数 | 地理位置类型不能分面 |
| key | 文档唯一标识 | 只能有一个，必须是 Edm.String |
| retrievable | 能否在结果中返回 | 设为 false 时不能通过 $select 取回；内部排序、过滤等仍可能受影响 |

## 设计示例

下表为示意，不是官方配置。

| 字段 | 类型 | 属性 | 用途 |
| --- | --- | --- | --- |
| id | Edm.String | key，retrievable | 文档唯一标识 |
| title | Edm.String | searchable，retrievable | 展示与全文匹配 |
| body | Edm.String | searchable | 正文仅用于检索，不一定需要过滤 |
| category | Edm.String | filterable，facetable | 结果页分类筛选 |
| published_at | Edm.DateTimeOffset | filterable，sortable | 按时间过滤与排序 |

敏感字段（例如文档的访问组标识）的设计与查询过滤，见[安全过滤](https://docs.lunalight.top/article/search-security-filter)。

## 向量与语义配置示例

索引定义包含文档键、标题与内容字段、向量字段、向量配置和语义配置。字段名为示例；`dimensions` 必须与所用嵌入模型的输出一致，示例值不适用于所有模型。

```json
{
  "name": "docs-index",
  "fields": [
    { "name": "chunk_id", "type": "Edm.String", "key": true, "filterable": true, "retrievable": true },
    { "name": "title", "type": "Edm.String", "searchable": true, "filterable": true, "sortable": true, "retrievable": true },
    { "name": "chunk", "type": "Edm.String", "searchable": true, "retrievable": true },
    { "name": "text_vector", "type": "Collection(Edm.Single)", "searchable": true, "retrievable": false, "stored": false, "dimensions": 1536, "vectorSearchProfile": "vector-profile-1" }
  ],
  "vectorSearch": {
    "algorithms": [
      { "name": "hnsw-1", "kind": "hnsw", "hnswParameters": { "metric": "cosine" } }
    ],
    "profiles": [
      { "name": "vector-profile-1", "algorithm": "hnsw-1" }
    ]
  },
  "semantic": {
    "defaultConfiguration": "my-semantic-config",
    "configurations": [
      {
        "name": "my-semantic-config",
        "prioritizedFields": {
          "titleField": { "fieldName": "title" },
          "prioritizedContentFields": [ { "fieldName": "chunk" } ]
        }
      }
    ]
  }
}
```

要点：

- 向量字段必须可搜索，且不能设为可过滤、可分面或可排序。需要按元数据过滤时，为向量字段配一个可过滤的文本或数值字段。
- 语义配置中的字段必须是可搜索、可返回的字符串字段，内容字段按优先级排列。
- 索引定义通过 REST 的 PUT 请求提交，请求需附带 api-version 参数，取值见[REST 版本说明](https://learn.microsoft.com/en-us/azure/search/search-api-versions)。
- 查询时使用 `queryType` 为语义，并指定 `semanticConfiguration`，查询设计见[语义排序](https://docs.lunalight.top/article/search-semantic-ranker)。

## 验证

- 用搜索资源管理器或 REST 请求执行一次过滤查询、一次排序查询和一次分面查询，确认结果符合预期。
- 在“搜索管理 > 索引”页面查看索引大小。filterable、sortable、facetable 会增加存储占用。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 字段无法用于 $filter | 未设置 filterable | 修改后需重建索引（字段定义锁定） |
| 排序报错 | 字段不可排序，或为集合类型 | 改用可排序的标量字段 |
| 索引体积偏大 | 对不需要的字段开启了过滤、排序或分面 | 只保留查询需要的属性 |
| 字符串字段长度报错 | 同时可过滤、排序或分面的字符串有长度上限 | 把长文本放入仅可搜索、可返回的字段 |
| 敏感数据在结果中可见或可被间接推断 | 字段设计阶段未排除敏感内容 | 敏感内容不进入索引；访问控制见[安全过滤](https://docs.lunalight.top/article/search-security-filter) |

## 限制

- 字段数和向量维度的层级上限见[服务层级与配额限制](https://learn.microsoft.com/en-us/azure/search/search-limits-quotas-capacity)；字段属性影响的字符串长度限制见[索引概述](https://learn.microsoft.com/en-us/azure/search/search-what-is-an-index)。
- 向量与语义配置示例的 JSON 结构与 REST 版本以官方页面为准。

## 参考来源

- [索引概述](https://learn.microsoft.com/en-us/azure/search/search-what-is-an-index)：索引、字段与属性的基本概念，字符串长度与索引大小的估算。
- [创建向量索引](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-create-index)：向量字段、向量配置与 profile 的 JSON 结构。
- [配置语义排序](https://learn.microsoft.com/en-us/azure/search/semantic-how-to-configure)：语义配置的字段要求与 JSON 结构。
