---
title: 安全过滤（Security filter）
slug: search-security-filter
category: RAG 与知识工程 > Azure AI Search > 权限与网络
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview
read_scope: 正文已读
---

# 安全过滤（Security filter）

在索引中保存文档对应的用户或组标识，并在每次查询中应用安全过滤器。应用负责认证用户、取得可信标识并保护每条查询都经过过滤；RAG 应用还要在检索阶段应用同一过滤器，避免无权内容进入提示词。

## 解决的典型问题

- 搜索方案无法使用内置 ACL 时，怎样让用户只看到自己有权限的文档？见“步骤”。
- 安全字段应设置哪些属性？见“参数表（示例字段）”。
- 结果为空，或看到了不该看的文档，怎么查？见“排错”。
- RAG 应用中，怎样保证无权内容不进入提示词？见“在 RAG 中接入”。

## 适用场景

- 不同员工或部门只能看到部分文档，例如人力资源文件只对人力资源组开放。
- 希望在 RAG 中限制送入模型的上下文，使回答不引用用户无权访问的内容。
- 使用自定义身份系统，或当前数据源与权限模型不适用于 Azure AI Search 原生文档级权限。先比较[文档级访问控制方案](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)；安全过滤的实现见[安全过滤官方页面](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search)。

## 前提

- 能从可信的服务端获得调用方的用户或组标识（示例为 Microsoft Entra 对象 ID）。
- 索引中每个文档都有一个存放标识的字段，并随文档一起写入。

## 步骤

| 步骤 | 操作 | 要点 |
| --- | --- | --- |
| 1 | 在索引中新增安全字段（如 `group_ids`） | 属性见下方参数表 |
| 2 | 推送文档时写入标识 | 用 upload 写入；需要更新授权时用 mergeOrUpload 只更新该字段 |
| 3 | 查询时加入过滤 | 使用 `group_ids/any(g:search.in(g, 'group_id1,group_id2', ','))` 形式的过滤表达式。每次查询都必须带上，并由应用生成经过认证的用户或组标识 |
| 4 | 验证 | 用不同身份的组标识分别查询，确认结果集不同 |

## 参数表（示例字段）

| 字段 | 类型 | 属性 | 说明 |
| --- | --- | --- | --- |
| file_id | Edm.String | key | 文档键 |
| file_name | Edm.String | searchable，retrievable | 可检索、可返回 |
| file_description | Edm.String | searchable，retrievable | 可检索、可返回 |
| group_ids | Collection(Edm.String) | filterable，retrievable 为 false | 安全过滤字段，不返回给调用方 |

## 示例数据与结果

下表为示例数据。

| file_id | file_name | group_ids | 组 group_id1 或 group_id2 的查询是否返回 |
| --- | --- | --- | --- |
| 1 | secured_file_a | group_id1 | 是 |
| 2 | secured_file_b | group_id1，group_id2 | 是 |
| 3 | secured_file_c | group_id5，group_id6 | 否 |

## 验证

- 以只属于 group_id5 的身份查询，结果应只包含 file_id 为 3 的文档。
- 确认每次查询请求都带有过滤条件。漏加过滤会导致越权。
- 用 mergeOrUpload 修改某文档的 group_ids 后，再次查询，结果应随之变化。
- 在 RAG 中，用受限用户提问，回答引用的块都应来自其可访问的文档。

## 在 RAG 中接入

1. 编排器的检索步骤必须带上安全过滤器，只有过滤后的块才能进入提示词。
2. 文档切成多个块时，每个块都要写入相同的授权标识。
3. 若使用 Foundry Agent Service 管理会话，应用服务器必须在每次请求时确认经过认证的用户拥有所提供的会话 ID。该服务不替应用执行会话归属授权，详见[企业 Foundry 聊天基线](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)。

![图：安全过滤在 RAG 请求路径中的位置，过滤器由服务端生成](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/search-security-filter-01.png)

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 结果为空 | 标识大小写或格式与索引中的值不一致 | 统一由同一来源生成标识 |
| 看到了不该看的文档 | 某条查询未加过滤，或过滤器由前端拼接、组列表可被伪造 | 在服务端统一封装查询，由服务端根据已认证身份生成过滤器 |
| 无法返回安全字段 | retrievable 为 false，属于预期行为 | 该字段仅用于过滤，不用于展示 |
| 组很多时查询变慢 | 用多个 eq 串联过滤 | 改用 `search.in`，见[性能调优要点](https://docs.lunalight.top/article/search-performance-tuning) |
| 权限变化后结果未更新 | 文档中的标识字段未随权限同步 | 用 mergeOrUpload 只更新该字段（见步骤 2） |

## 限制

- `retrievable` 为 `false` 只会阻止该字段出现在查询结果中，不是字段级安全机制。过滤必须应用于每一次查询；不要依赖此属性保护敏感信息。
- 此模式只按字段中的标识包含或排除搜索结果，不执行认证或授权。应用必须从可信授权来源取得权限，防止客户端伪造标识或绕过过滤。
- 调用方身份的服务端获取方式、分块后的权限字段处理和组列表生成，需按应用的身份方案实现。查询延迟应按实际数据量和组数测量。

- 查询和索引结构可能随 API 更新而变化，使用前查看[安全过滤官方页面](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search)。

## 参考来源

- [安全过滤（Security trimming）](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search)：安全字段的设计、过滤查询与示例。
- [文档级访问控制概述](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)：比较安全过滤模式与内置文档级权限支持。
- [企业 Foundry 聊天基线](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：会话归属校验与企业部署中的权限边界。
