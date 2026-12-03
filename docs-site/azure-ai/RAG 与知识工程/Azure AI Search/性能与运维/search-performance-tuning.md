---
title: 性能调优要点
slug: search-performance-tuning
category: RAG 与知识工程 > Azure AI Search > 性能与运维
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/search/search-performance-tips
  - https://learn.microsoft.com/en-us/azure/search/monitor-azure-cognitive-search
  - https://learn.microsoft.com/en-us/azure/search/monitor-azure-cognitive-search-data-reference
  - https://learn.microsoft.com/en-us/azure/search/search-performance-analysis
read_scope: 正文已读
---

# 性能调优要点

查询或索引变慢、服务开始限流时，先检查索引结构和查询设计，再判断是否需要增加服务容量。

## 解决的典型问题

- 查询突然变慢，应先检查哪一层？见“步骤”。
- 单个查询慢与整体拥塞，该增加副本还是分区？见“扩容决策”。
- 高峰期丢请求，或只有某些查询慢，怎么定位？见“排错”。
- 调整前后效果怎样比较才可信？见“测量”。

## 前提

- 已知道当前索引的字段属性、文档规模与主要查询模式。
- 能在调整前后对同一组查询比较延迟与失败次数。

## 步骤

![字段属性按需设置的前后对比：只为需要的字段开启 searchable、filterable、sortable、facetable（来源：Performance Tips - Azure AI Search）](https://learn.microsoft.com/en-us/azure/search/media/search-performance/perf-selective-field-attributes.png)

| 步骤 | 操作 | 依据 |
| --- | --- | --- |
| 1 | 精简字段属性：只对需要全文搜索的字段设 searchable，只给确有需要的字段设 filterable、sortable、facetable | 过滤、排序、分面会增加存储，过度开启会降低索引效率 |
| 2 | 查询时用 searchFields 限定检索字段 | 每个可搜索字段都会增加查询的工作量 |
| 3 | 查询时用 select 只返回展示需要的字段 | 返回内容越多越慢；其余字段可用 Lookup API 按需获取 |
| 4 | 避免高 $skip 值，改用过滤或其他方式分批取数 | 高 skip 需要排序并处理大量文档 |
| 5 | 避免对高基数字段（如每个文档唯一的 ID 或描述）设置 facetable 与 filterable | 高基数字段会消耗大量计算 |
| 6 | 把长的 OR 过滤改为 search.in，并显式指定分隔符 | 多个 eq 串联时性能下降，search.in 更高效。例如 `search.in(userid, '123,234,345', ',')` |
| 7 | 谨慎使用前缀、模糊与正则查询 | 这类查询需要扫描大量索引项，成本更高 |
| 8 | 根据瓶颈选择扩容方式（见下表） | 单查询慢与整体拥塞的解决方法不同 |

## 扩容决策

| 症状 | 优先动作 | 说明 |
| --- | --- | --- |
| 整体延迟高，请求积压 | 增加副本（replicas） | 副本提升查询吞吐 |
| 单个查询慢，数据量大 | 增加分区（partitions） | 分区把数据拆到更多计算资源；低选择性查询与分面计数可能因并行而加快 |
| 当前层级的 CPU、内存或存储容量成为瓶颈 | 评估升级服务层级 | 层级、容量与升级条件见[服务层级与配额限制](https://learn.microsoft.com/en-us/azure/search/search-limits-quotas-capacity) |
| 正则查询复杂 | 简化正则或拆分为多个查询 | 复杂正则是高延迟的常见来源 |

## 测量

做性能基准时，用预期查询负载测试搜索服务，并尽可能同时运行预期数据摄取负载。对比调整前后的结果时，记录索引、查询集、区域、服务层级、并发、客户端延迟和失败请求。

### 测量前要固定的条件

| 条件 | 为什么要固定 |
| --- | --- |
| 索引规模与字段属性 | 索引越小查询越快；字段属性开得越多，查询与存储成本越高 |
| 查询形态 | 可搜索字段数、返回字段数、部分词搜索、分面数、`$skip` 值与过滤表达式长度都会增加查询工作量 |
| 服务层级、副本与分区 | 层级影响 CPU 与内存；副本与分区对延迟的作用不同 |
| 首次查询与后续查询 | 首次查询之后，部分内容会保留在内存中，后续查询处理更快。测量前需要预热 |
| 服务是否过载 | 查询变慢或服务开始丢弃请求，表明容量可能不足 |

测量时应同时记录上述条件。只比较延迟数字而不记录这些条件，结果无法解释。

### 测量工具与步骤

1. 准备查询集。从真实查询日志抽取查询，覆盖短查询、过滤、分面和分页等常见形态。请求数由团队根据负载与结果稳定性确定。
2. 选择工具。Azure 门户的搜索资源管理器只用于确认结果，不用于计时。计时用 REST 或 SDK 编写脚本，记录客户端耗时；需要并发压测时可使用通用负载工具（如 JMeter、k6 或 Locust）。
3. 预热。正式计时前先运行一批查询，直到 p50 基本稳定。预热请求不计入结果。
4. 固定并发与顺序。每个配置记录并发数；吞吐必须与并发一起报告。
5. 重复测试。保持查询集与并发一致，多次运行并比较延迟分布和失败比例，不只记录单次结果。
6. 对比。调整前后使用同一区域、同一层级、同一索引、同一查询集。

### 记录的指标

| 指标 | 含义 | 说明 |
| --- | --- | --- |
| 延迟分位数（p50、p95） | 客户端发出请求到收到完整响应的耗时分布 | 由客户端计时得到。服务端的平均延迟指标无法替代 p95 |
| 吞吐（每秒查询数） | 单位时间内完成的查询数 | 应与并发数一并记录 |
| 被丢弃或限流的请求比例 | 服务拒绝或丢弃的请求占比 | 报告时写明统计口径，并与监控中的限流比例对照 |

## 监控

监控在服务端汇总指标，客户端计时用于判断用户感受到的延迟。两者结合使用。

- 指标。门户指标包括 Search Latency（平均搜索延迟）、Throttled search queries percentage（被限流的查询比例）、Storage usage 和 Compute units used。指标名称、维度与适用范围见[监控数据参考](https://learn.microsoft.com/en-us/azure/search/monitor-azure-cognitive-search-data-reference)。
- 告警。可为平均搜索延迟、限流比例、存储用量和计算用量设置符合工作负载的阈值，并为服务删除事件配置通知。
- 资源日志。资源日志需要创建诊断设置并路由到 Azure Monitor Logs（Log Analytics）后才会保存或可查询。日志类别与表结构见[监控数据参考](https://learn.microsoft.com/en-us/azure/search/monitor-azure-cognitive-search-data-reference)。
- 分析。查询与索引性能的分析方法见[分析性能](https://learn.microsoft.com/en-us/azure/search/search-performance-analysis)。
- 建议。服务出现关键问题时，门户概览页会显示提醒，并可在 Azure Advisor 中查看建议。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 索引变大后变慢 | 字段属性过度开启，或文档中有不需要的内容 | 按步骤 1 精简，重新评估索引结构 |
| 只有某些查询慢 | 高 skip、复杂正则、高基数分面 | 按步骤 4、5、7 调整对应查询 |
| 高峰期丢请求或限流比例上升 | 副本或层级不足 | 按扩容决策增加副本或升级层级 |
| 加了分区但没有改善 | 瓶颈在副本数或查询设计 | 先检查查询，再考虑副本 |

## 限制

- 各层级的存储、副本与分区上限，以[服务层级与配额限制](https://learn.microsoft.com/en-us/azure/search/search-limits-quotas-capacity)为准。
- 较早创建的服务，每个分区的存储可能小于新服务，是否可以升级以官方页面为准。
- 大偏移量的阈值与检索性能建议，以[检索性能提示](https://learn.microsoft.com/en-us/azure/search/search-performance-tips)为准。
- 本页的测量步骤用于团队内对比，不规定采样次数或验收阈值。性能测试应结合预期负载，并参照[性能分析指南](https://learn.microsoft.com/en-us/azure/search/search-performance-analysis)。

## 参考来源

- [检索性能提示](https://learn.microsoft.com/en-us/azure/search/search-performance-tips)：查询设计、索引字段属性与服务容量的调优建议，以及首次查询后内容进入内存的说明。
- [服务层级与配额限制](https://learn.microsoft.com/en-us/azure/search/search-limits-quotas-capacity)：各层级的存储、副本、分区与查询限额。
- [监控 Foundry IQ（Azure AI Search）](https://learn.microsoft.com/en-us/azure/search/monitor-azure-cognitive-search)：监控数据采集、分析、告警和 Advisor 建议。
- [监控数据参考](https://learn.microsoft.com/en-us/azure/search/monitor-azure-cognitive-search-data-reference)：指标的名称、维度与资源日志字段。
