---
title: 用导入数据向导创建向量检索索引
slug: search-import-wizard-index
category: RAG 与知识工程 > Azure AI Search > 索引与数据摄取
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors
  - https://learn.microsoft.com/en-us/azure/search/search-import-data-portal
read_scope: 正文已读
---

# 用导入数据向导创建向量检索索引

在 Azure 门户的“导入数据”向导中，从支持的数据源创建带分块与向量化的检索索引，并执行混合查询验证。向导使用内置分块设置；需要控制切分时，改用[分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)，分块方法的选择见[分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison)。

## 解决的典型问题

- 想在门户里快速得到可检索的向量索引，但不知道向导会建哪些对象？见“向导生成的对象”。
- 向导能否调整分块？见“分块”。
- 向导失败、无法分配角色或模型下拉为空，怎么排查？见“排错”。

## 开始前确认

- 订阅与搜索服务：服务需支持托管标识，所需层级以[导入数据向导文档](https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors)为准。
- 数据源：此向量检索快速开始使用 Azure Blob Storage（通用 v2 账户）、ADLS Gen2 或 OneLake。导入向导还支持其他数据源，见[向导文档](https://learn.microsoft.com/en-us/azure/search/search-import-data-portal)。
- 嵌入模型：Azure OpenAI 资源或 Microsoft Foundry 项目中的文本嵌入模型。支持的模型清单与退役安排以官方页面为准；已列入退役计划的模型不要用于新工作负载。
- 网络：向量快速开始要求向导可通过公网访问相关资源。当前导入向导的连接方式与例外见[向导网络连接说明](https://learn.microsoft.com/en-us/azure/search/search-import-data-portal#secure-connections)和[向量快速开始](https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors)。
- 角色：分配角色需要 Owner 或 User Access Administrator。

## 操作步骤

### 1. 准备数据与身份

1. 在存储账户中创建容器，上传样例 PDF。官方示例使用 azure-search-sample-data 中的 health-plan 文档。
2. 在搜索服务上启用基于角色的访问，并为自己分配 Search Service Contributor、Search Index Data Contributor 与 Search Index Data Reader。
3. 为搜索服务开启系统分配的托管标识，并授予存储账户 Storage Blob Data Reader。若使用 Azure OpenAI 嵌入模型，还需在该资源上授予搜索服务的托管标识 Cognitive Services OpenAI User；若使用 Foundry 项目，则在项目的父资源上授予 Foundry Project Manager。

**成功标志：** 容器中有若干 PDF；门户中可以查看与管理索引；索引器能够读取 Blob。

### 2. 运行导入向导

4. 在搜索服务概览页选择“导入数据”，数据源选 Blob、ADLS Gen2 或 OneLake，场景选 RAG。
5. 连接数据：选择订阅、存储账户与容器，勾选托管标识认证。
6. 向量化文本：选择模型提供方与已部署的模型，认证方式选系统分配标识（基于 hub 的 Foundry 项目保持 API 密钥）。

   ![向导“Vectorize your text”页，选择 Microsoft Foundry 项目、嵌入模型部署与系统分配标识（来源：Quickstart: Vector Search in the Azure portal - Foundry IQ）](https://learn.microsoft.com/en-us/azure/search/media/search-get-started-portal-import-vectors/vectorize-text-foundry.png)

7. 图像步骤：样例 PDF 只有徽标，可以跳过。
8. 高级设置：可选择添加语义排序、补充字段，或设置计划索引。官方示例使用一次性运行。
9. 审核并创建，填写对象名前缀。向导会生成数据源、索引、技能集与索引器。

**成功标志：** 向导显示配置完成，下表中的四类对象均已生成。

### 3. 用混合查询验证结果

10. 在“搜索管理 > 索引”中打开 JSON 视图，把查询文本替换为问题，然后执行查询。

**成功标志：** 返回若干分块文档。每个结果都是 PDF 的一个分块，`title` 显示来源文件。

## 向导生成的对象

| 对象 | 作用 |
| --- | --- |
| 数据源 | 记录到数据源的连接 |
| 索引 | 包含向量字段、向量化器、向量配置与算法。向导生成的默认索引不能在向导流程内修改 |
| 技能集 | 包含分块（Text Split 技能）与向量化（嵌入技能）；通过索引投影把分块映射到子索引 |
| 索引器 | 驱动索引管道，并保存字段映射 |

![图：导入向导生成的数据源、索引器、技能集与索引，从存储经分块与向量化写入索引](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/search-import-wizard-index-01.png)

默认字段为 `chunk_id`（文档键）、`parent_id`、`chunk`、`title` 与文本向量字段 `text_vector`。需要额外字段时，在高级设置中添加；默认字段的属性不能修改。

## 分块

向导内置分块，不提供参数配置入口。参数取值以[导入数据向导文档](https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors)为准。需要控制分块大小、重叠或切分方式时，改用[分块与向量化操作](https://docs.lunalight.top/article/rag-chunking-vectorization)中的自建流程，并按[分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison)选择方法。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 向量快速开始无法连接资源 | 相关资源未满足快速开始的网络前提 | 按[向量快速开始](https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors)检查公网访问要求；其他向导连接方式见[向导网络连接说明](https://learn.microsoft.com/en-us/azure/search/search-import-data-portal#secure-connections) |
| 无法分配角色 | 当前账号不是 Owner 或 User Access Administrator | 请管理员分配角色，或改用基于密钥的认证 |
| 删除不同步，索引中积累孤儿文档 | 未启用软删除或未配置删除检测的元数据；向导不校验这些设置 | 按官方文档配置删除检测 |
| 模型下拉为空 | 嵌入模型未部署，或资源类型不受向导支持 | 先在提供方门户部署模型。Foundry 门户中创建的 Azure OpenAI 资源不在支持范围内，需在 Azure 门户中创建 |

## 清理资源

不再需要时，删除资源组；或逐个删除存储账户、搜索服务与模型资源。仍在运行的资源会产生费用。

## 限制

- 向量快速开始的服务层级、数据源、嵌入模型、模型生命周期与默认分块参数见[向量快速开始](https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors)；向导的全部数据源、AI 技能和安全连接支持见[导入向导文档](https://learn.microsoft.com/en-us/azure/search/search-import-data-portal)。
- 本服务在官方文档中的名称为“Foundry IQ（Azure AI Search）”，文中沿用“Azure AI Search”。
- 门户菜单与按钮名称可能随版本变化。

## 参考来源

- [使用导入数据向导创建向量检索索引](https://learn.microsoft.com/en-us/azure/search/search-get-started-portal-import-vectors)：向导的前置条件、操作步骤、生成的对象与角色要求。
