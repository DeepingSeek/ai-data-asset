---
title: SQL-AI-samples：Azure SQL 上的自然语言查询路径
slug: case-azure-sql-nl2sql-samples
category: 场景与案例 > 数据分析与自然语言查询
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: casebook
volatility: high
sources:
  - https://github.com/Azure-Samples/SQL-AI-samples
  - https://github.com/Azure-Samples/SQL-AI-samples/blob/main/AzureSQLDatabase/LangChain/dbOpenAI.ipynb
  - https://github.com/Azure-Samples/azure-sql-db-chat-sk
  - https://github.com/Azure-Samples/azure-sql-db-chatbot
read_scope: 正文已读（仓库 README 的样例总览，以及 Semantic Kernel 与 T-SQL RAG 两个样例 README 的概述和部署说明；LangChain Notebook 的代码与说明单元格、示例建表脚本；未运行，未审计库源码）
---

# SQL-AI-samples：Azure SQL 上的自然语言查询路径

SQL-AI-samples 是微软官方的 Azure SQL 与 AI 示例仓库，收录了多条不同的路径：有的让模型生成 SQL 查询结构化表，有的只做文本检索，有的服务于开发阶段。本案例梳理其中与“用自然语言查询数据”相关的部分，说明各自的组成与边界，帮助团队判断哪条路径可以作为数据分析场景的起点。

## 解决的典型问题

- 仓库里哪些样例是自然语言查询结构化数据，哪些只做非结构化检索？见“方案”中的路径总览。
- 直接生成 SQL 与检索加生成两种方式，各自的组成与风险是什么？见“方案”。
- 落地前哪些环节必须另行补齐？见“限制”。

## 场景

示例场景（非真实客户）：销售分析员在 Azure SQL 中维护了订单与商品表，希望用自然语言查询“某区域上月销售额前十的商品”，而不是每次找人写 SQL。这类问题需要对结构化表做查询，与文档问答不同。

## 条件

| 条件 | 说明 |
| --- | --- |
| 数据库 | Azure SQL Database 或 SQL Server。部分样例需要 ODBC Driver 18，部分样例会在目标库中建表并导入示例数据 |
| 模型服务 | Azure OpenAI 或 OpenAI 的端点与密钥，写入环境变量或 `.env`。部分样例需要一个嵌入模型与一个对话模型 |
| 数据库账号 | 建表与导入示例数据需要相应权限。用于问答时应使用只读账号，权限限定在示例库内 |
| 运行环境 | Python、.NET 或 Jupyter，依各样例而定 |
| 元数据 | 表结构与字段含义需要整理。模型只靠字段名时容易误读（见“限制”） |

## 方案

### 路径总览

仓库的样例按用途分组。下表列出各样例与本场景的关系。“直接相关”指用户的自然语言问题最终被转换为对结构化数据的查询。

| 样例 | 与本场景的关系 | 说明 |
| --- | --- | --- |
| LangChain 与 Azure SQL（`AzureSQLDatabase/LangChain`） | 直接相关 | 智能体把问题转换为 SQL，见下文“路径一” |
| 结构化与非结构化数据的 Semantic Kernel 聊天机器人（`azure-sql-db-chat-sk`） | 直接相关 | 同一个机器人既做检索问答，也把问题转换为 SQL，见下文“路径二” |
| 基于 Azure SQL 的 RAG 样例（`azure-sql-db-chatbot`） | 部分相关 | 按 README 描述属于检索加生成：在数据库内做向量检索，再交给模型回答，不生成查询结构化数据的语句 |
| Azure SQL + Azure OpenAI（`azure-sql-db-openai`） | 不直接相关 | 用嵌入计算相似度，属于相似内容检索 |
| Azure SQL + Azure Cognitive Search、Prompt Flow | 不直接相关 | 面向文档等非结构化内容的检索问答 |
| 内容审核的 T-SQL 脚本（`ContentModeration`） | 不直接相关 | 文本安全与个人信息识别，可作为治理环节的参考 |
| 基于提示词的 T-SQL 开发、Agent Mode | 不直接相关 | 开发阶段生成 T-SQL 与数据库项目，不参与问数 |
| 相似内容查找、FAISS、IVFFlat、Redis 等 | 不直接相关 | 向量检索的基础设施与性能样例 |
| README 中的 MSSQL MCP 服务器 | 无法使用 | 默认分支上不存在对应目录，README 中的链接失效 |

### 路径一：LangChain SQL 智能体

Notebook 用 `SQLDatabase` 连接库（`schema="dbo"`），用 `SQLDatabaseToolkit` 提供工具，再用 `create_sql_agent` 创建智能体。智能体自行读取表结构、生成 SQL 并执行，然后组织回答。

示例只有一个问题“统计 langtable 表的行数”，表中只有 10 条示例数据，只能说明链路可以跑通。

### 路径二：Semantic Kernel 聊天机器人

该样例用 Semantic Kernel 编排模型调用，对每个问题判断应走检索文本，还是生成 SQL 查询结构化数据。长期记忆也保存在 Azure SQL 中。样例提供 `deploy` 命令建表并导入示例数据，`chat` 命令启动交互。

这条路径展示了一个机器人同时处理结构化与非结构化数据的组合，较接近真实的问答形态。但它的 NL2SQL 部分仍是模型直接生成查询，没有语义模型或指标层。

### 两种查询方式的对比

| 维度 | 直接生成 SQL（LangChain、Semantic Kernel 的 NL2SQL） | 检索加生成（T-SQL RAG、Semantic Kernel 的 RAG） |
| --- | --- | --- |
| 回答依据 | 查询结果，数字来自数据库 | 检索到的文本片段 |
| 适合的问题 | 计数、汇总、筛选 | 解释、摘要、查找说明 |
| 主要风险 | 生成的查询可能语义不对，结果看似合理 | 检索不到相关片段时，回答可能偏离依据 |

两种方式都会把数据库结构或文本片段交给模型。是否可以接受，取决于数据能否离开当前环境，以及团队能否审查生成的查询。

### 与数据分析场景的对应

| 数据分析场景的概念（见场景页） | 样例中的对应 |
| --- | --- |
| 语义模型与度量值 | 没有。表结构直接暴露给模型 |
| 数据代理的指令与示例查询 | 没有统一机制，只有提示词 |
| 以提问人身份执行 | 样例使用固定连接串，未体现逐人授权 |
| 验收与对账 | 没有示例问题集与基准答案 |

## 结果

本样例交付的是若干可运行的示例与一套可对照的链路，能演示“自然语言 → 查询 → 结果”的完整过程。仓库没有提供准确率、耗时或成本数据，本案例也不写这些数字。

团队若要判断它能否用于业务，建议用本团队的表与真实问题做一次评测：

- 准备一组带基准答案的问题，覆盖主要指标与常见维度。
- 记录生成的查询是否正确、结果是否与基准一致，并记录错误类型。
- 用无权限的账号提问受限表，确认查询被拒绝。

评测结果需附上问题数量、基线与观测时间，方可写入案例。

## 限制

- 示例数据很小，不能代表业务复杂度。
- 样例没有统一的语义层、指标口径与行级权限，需要按[数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)的口径与验收要求另行补齐。
- 直接生成的查询需要审查，建议用只读账号执行。
- 本案例基于仓库与各路径的 README 及代码说明整理，未实际运行，也未审计库源码。
- 仓库 README 列出的 MSSQL MCP 服务器在默认分支上不存在。

## 相关页面

- [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)：问数入口的选择、语义模型与验收标准。
- [场景对比](https://docs.lunalight.top/article/scenario-comparison)：判断本样例属于哪类场景。
- [FDE 交付案例收录规范](https://docs.lunalight.top/article/fde-casebook-admission)：案例的字段与收录要求。

## 参考来源

- [SQL-AI-samples 仓库](https://github.com/Azure-Samples/SQL-AI-samples)：仓库总览、MIT 许可证与各样例目录。
- [LangChain NL2SQL 智能体 Notebook](https://github.com/Azure-Samples/SQL-AI-samples/blob/main/AzureSQLDatabase/LangChain/dbOpenAI.ipynb)：智能体的创建与运行示例。
- [azure-sql-db-chat-sk 仓库](https://github.com/Azure-Samples/azure-sql-db-chat-sk)：Semantic Kernel 聊天机器人，同时支持检索与 NL2SQL。
- [azure-sql-db-chatbot 仓库](https://github.com/Azure-Samples/azure-sql-db-chatbot)：在 Azure SQL 中用 T-SQL 做向量检索的 RAG 样例。
