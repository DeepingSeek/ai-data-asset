---
title: 不同月度预算下的 Azure AI 模型部署方案
slug: azure-ai-budget-deployment-strategy
category: 架构与选型 > 成本与容量
type: Post
status: Published
last_synced_at: 2026-12-01
sources:
  - https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput
  - https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/priority-processing
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
read_scope: 正文已读（部署类型、PTU 与定容页面，2026-11-27 核对）；配额与限制页、定价页未逐条核对，具体数值以官方页面为准
content_role: decision
volatility: critical
---

# 不同月度预算下的 Azure AI 模型部署方案

编制 Azure AI 月度预算时，要同时考虑模型、调用量、并发、数据驻留、稳定性与配套服务。按比例拆分预算只能作为规划起点；部署方式与 PTU 规模还要根据工作负载、实际流量和服务约束评估。单价与价格条件以官方定价页和合同为准。

预算规模不会单独决定模型或 PTU 数量。

## 解决的典型问题

- 固定月度预算能支撑多大的调用规模？见“计算方法”。
- 何时使用 Standard、Batch、Priority Processing 或 Provisioned？见“部署方式的选择”。
- 预算充足，为什么仍无法上线？见“配额与预算是两个问题”。

## 适用场景

- 立项时确定模型与部署的初始方案，并编制预算申请材料。
- 月账单持续增长，需要判断是否从按量付费转向 PTU。
- 预算从一档升至另一档，需要调整模型分层、容量与治理方式。

## 前提

- 已采集需求：日活、峰值 RPM、平均输入与输出 token、时延目标（见“需求采集”）。
- 已确定数据驻留要求：全球处理、数据区或地理区域。
- 中国区项目的模型、部署类型与价格需单独核对，见[中国与全球区域差异](../Landing%20Zone%20与区域/arch-china-global-regions.md)。

## 预算与影响成本的变量

预算相同，可支撑的调用能力可能差别很大。下表列出影响模型成本的主要变量。

| 变量 | 需要收集的数据 | 对成本的影响 |
| --- | --- | --- |
| 模型层级 | 任务所需的能力档位 | 不同档位的单价差异较大 |
| 输入 Token | 每次请求的平均与 P95 输入长度 | 长上下文和整篇文档输入会增加成本 |
| 输出 Token | 每次请求的平均输出长度 | 输出单价通常高于输入，需单独计算 |
| 请求量 | 日均与峰值请求数 | 决定月度 Token 总量 |
| 并发 | 峰值 RPM 与并发会话数 | 决定配额与部署容量 |
| 缓存命中率 | 可复用的系统提示与上下文比例 | 影响输入成本 |
| 实时性 | 在线响应或离线处理 | 决定 Standard、Priority、PTU 或 Batch |
| 数据边界 | 全球、数据区或地理区域 | 限定可选部署类型，并影响价格 |
| 可用性 | 单部署、双部署或跨区域 | 决定冗余成本 |
| RAG | 检索、Embedding、文档解析与存储 | 推理之外的主要成本 |

## 预算拆分

预算模型应覆盖以下成本项：

```text
月度总成本
= 模型推理 + Embedding + 检索服务 + 文档解析 + 数据存储
+ 应用托管 + API 网关 + 网络 + 日志与监控 + 评测 + 安全与灾备
```

各阶段的初始比例如下。比例是规划起点，不是官方定价或固定配比。

| 档位与典型阶段 | 模型推理 | RAG 与数据 | 应用与网关 | 监控与评测 | 预留缓冲 |
| --- | --- | --- | --- | --- | --- |
| 档位一：PoC、小型内部应用 | 45%–60% | 15%–25% | 10%–20% | 5%–10% | 10% |
| 档位二：部门级生产应用 | 50%–65% | 10%–20% | 10%–15% | 5%–10% | 10% |
| 档位三：多场景生产应用 | 50%–65% | 10%–20% | 10%–15% | 5%–10% | 10% |
| 档位四：企业级平台 | 45%–60% | 10%–20% | 10%–20% | 5%–10% | 10%–15% |

## 四档方案总览

| 档位 | 典型阶段 | 默认部署方式 | 模型策略 | PTU | 高可用 |
| --- | --- | --- | --- | --- | --- |
| 档位一 | PoC、小型内部应用 | Global Standard | 轻量模型为主，强模型按需 | 不考虑 | 单区域、单主部署 |
| 档位二 | 部门级生产应用 | Global Standard，离线任务用 Batch | 按复杂度分三级路由 | 只采集数据，不采购 | 核心部署配置备用部署 |
| 档位三 | 多场景生产应用 | Standard 为主，Batch 处理离线任务 | 模型路由、缓存、异步分流 | 对稳定高负载做盈亏评估 | 双区域或主备部署 |
| 档位四 | 企业级平台 | PTU 核心 + Standard 溢出 + Priority + Batch | 多模型分层、统一网关、容量池 | 对核心稳定负载采购并治理 | 多区域、故障转移、容量预留 |

## 部署方式的选择

多数工作负载可先评估 Global Standard。只有数据驻留、预留吞吐或异步批处理等需求明确时，才评估其他部署类型。可用选项因模型和区域而异。详细选型规则见[如何选择部署方式](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-choose-deployment.md)。
- 数据驻留要求限定可选范围：全球类型可在任意 Azure 区域处理推理数据；数据区类型只在该数据区内处理；地理区域类型在指定 Azure 地理区域内处理（依据：[部署类型页面](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)）。
- 不要求实时返回的批量任务（如分类、批量摘要、文档处理）可以用 Batch。Batch 使用独立的排队 token 配额，避免影响在线负载。
- [Priority Processing](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/priority-processing) 面向需要低延迟、同时希望保留按量付费灵活性的负载。PTU 面向需要固定容量和可预测吞吐的负载；是否适用以工作负载基准测试为依据。

![图：部署类型的适用条件，先按驻留要求限定范围，再依据异步批处理、低延迟与预留吞吐需求评估（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/azure-ai-budget-deployment-strategy-01.png)

## 按量付费还是 PTU

PTU 的计费规则（按部署数量按小时计费，删除部署后停止）见[计费与成本](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-billing-cost.md)。因此，PTU 的盈亏必须按稳定负载比较，而不是按月度总量比较。

应继续按量付费的情况：

- 月流量较小，或请求量不稳定。
- 场景仍在试验，模型频繁切换。
- 峰值负载无法预测，固定容量的利用率预计较低。
- 没有稳定的低延迟要求。

应启动 PTU 评估的情况：

- 流量连续数周稳定，核心模型与版本已确定。
- 生产应用需要一致的延迟表现。
- 已掌握峰值 RPM、平均输入与输出 Token。
- 固定负载占总请求的大部分，Standard 的按量成本接近 PTU 总成本。
- 团队能够管理容量利用率与预留。

不应仅凭以下理由购买 PTU：预算进入较高档位；某月 Token 成本突然升高；偶尔遇到 429；销售预测未来用户会大量增长；希望以 PTU 解决所有可用性问题。

### 盈亏评估方法

```text
Standard 月成本 = Σ（输入 Token × 输入单价 + 缓存输入 Token × 缓存单价 + 输出 Token × 输出单价）
PTU 月成本 = PTU 数量 × 折扣后每 PTU 小时单价 × 计费小时数
```

- 单价以合同价格或官方定价页面为准，按每百万 Token 换算。
- 计费小时数按部署存在的时长计算，月度估算取 30 天 × 24 小时。
- 若使用预留，按折扣后单价计算；预留不保证容量，需先创建部署确认容量（见 PTU 页面）。
- 比较时只比较同一批稳定负载。

PTU 数量由 Foundry 门户中的容量计算器，或按[PTU 定容方法](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing)根据峰值 RPM、平均输入与输出 Token（以及缓存命中率）计算，并用代表性流量做基准测试。只用月度 Token 总量无法判断 PTU 是否合适。

## 配额与预算是两个问题

预算充足不代表有足够配额。上线前需分别核对：

- 订阅内目标模型与版本的配额
- 部署类型的配额，包括 PTU 配额
- TPM 与 RPM
- Batch 的排队 Token 限额
- 数据区或区域的实际容量

PTU 配额按订阅、区域与部署类型分别计算，配额不保证容量。区域容量不足时，PTU 部署会失败，需要替代区域或申请配额（依据：[PTU 页面](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput)）。按量类型的配额作用域与数值以[配额与速率限制](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-quotas-rate-limits.md)为准。

出现 429 时，先检查 TPM、RPM、重试与退避策略，以及容量分配，不要直接判定为服务故障或盲目扩容。429 的处理步骤见[配额与速率限制](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-quotas-rate-limits.md)。

### 容量维度

除模型配额外，下列维度也会限制承载能力，需按目标区域逐项确认：

| 维度 | 影响 | 处理要点 |
| --- | --- | --- |
| 配额与容量 | 配额不保证区域内有可分配容量 | 部署前核对容量，区域不足时准备替代区域或申请配额 |
| 会话存储与保留期 | 随会话数与保留期增长 | 按保留天数估算，备份另行计算 |
| 向量索引副本 | 影响检索延迟与可用性 | 副本数按[企业参考架构](../企业参考架构/arch-enterprise-ai-reference.md)的设置核对 |
| 出口防火墙吞吐 | 限制外呼工具调用的上限 | 防火墙层级不同，吞吐上限不同，以官方页面为准 |
| 模型区域可用性 | 决定能否按计划部署 | 逐区域确认模型与部署类型是否可用 |

## 计算方法

先按业务量估算调用成本，再用峰值流量核对容量。下列比例与系数是规划假设，上线前应替换为实际日志与合同价格后重新计算。

```text
日请求数 = 日活 × 每人每日请求数
月请求数 = 日请求数 × 30
单次成本 = 非缓存输入 × 输入单价 + 缓存输入 × 缓存单价 + 输出 × 输出单价
加权单次成本 = Σ（各层级占比 × 该层级单次成本）
模型月成本 = 月请求数 × 加权单次成本
```

峰值估算使用以下公式：

```text
忙时请求数 = 日请求数 × 忙时占比
峰值 RPM ≈ 忙时请求数 ÷ 60 × 峰值系数
峰值 TPM ≈ 峰值 RPM × 加权平均 Token 数
```

假设与依据：

- **忙时占比统一取 15%**：忙时请求数占日请求数的比例，取 12%–15% 区间的上限。偏高取值降低漏配风险；应以真实峰值日志替换。
- **峰值系数取 4**：峰值分钟的请求量相对忙时平均值的倍数，同样是假设。
- **开发与测试用量按生产的 20% 计入**：仅用于成本，不计入峰值。
- **RAG 与平台成本按预算比例分配**：不逐项核算。
- **Batch 任务未计入**：离线任务需按量单独估算。

### 承载上限的口径

```text
承载上限（次/月）= 模型可用预算 ÷ 生产单次加权平均成本
```

承载上限是生产均值的换算：在分层比例不变、只计生产推理的前提下，模型可用预算能覆盖的月请求数。它不含开发与测试用量（若计入，分母乘以 1 加上开发测试比例），不含峰值余量，也不是 TPM 或 PTU 的容量上限。峰值能力要按峰值 RPM 与 TPM 单独核对。

### 各档的判断要点

- **档位一**：高能力模型的请求占比可能很低，但其推理成本仍可能占大部分。先做模型路由，比更换模型更有效。用量尚未稳定时，PTU 的固定费用通常不划算。
- **档位二**：离线任务移入 Batch 后，在线推理成本会下降。模型预算余量不大时，先观察两到三个月的增长，再决定是否评估 PTU。
- **档位三**：轻量与通用模型承担多数请求，其生产 Standard 月成本是 PTU 盈亏比较的基准。只有在预期利用率下，PTU 的月成本明显低于这一基准时，才值得采购。
- **档位四**：Standard 模式的模型预算余量接近零时，无法承接增长。PTU 的主要收益是延迟一致性与吞吐保障，应在收益可以量化时才采购。峰值 TPM 需先确认目标部署的配额，否则预算充足也无法承接峰值。

## 需求采集

在给出部署建议之前，至少收集下列信息：

| 类别 | 需要回答的问题 |
| --- | --- |
| 业务 | 场景是什么？用户是谁？是否直接面向客户？ |
| 用户 | 日活（DAU）、月活（MAU）和峰值并发是多少？ |
| 请求 | 日均请求量与峰值 RPM 是多少？ |
| Token | 平均及 P95 的输入、输出 Token 是多少？ |
| 时延 | 首 Token 与完整响应的目标是多少？ |
| 可用性 | 允许中断多长时间？是否需要跨区域？ |
| 数据 | 是否允许全球处理？是否有驻留要求？ |
| 模型 | 哪些任务需要高能力模型？ |
| RAG | 文档数量、更新频率与权限模型是什么？ |
| 运维 | 谁负责监控、扩容、评测和事故处理？ |
| 财务 | 预算是硬上限，还是随业务量弹性增长？ |
| 合同 | EA、MCA-E 或 CSP 下的实际价格与支持条件是什么？ |

## 验证

上线前逐项确认：

成本

- [ ] 已分别统计输入、缓存输入与输出的 Token 分布，而不只用平均值。
- [ ] 已计入 RAG、监控、网关和应用托管的成本。
- [ ] 已分别估算正常、峰值与增长场景。
- [ ] 已设置预算告警与异常消费告警。
- [ ] 已预留 10%–15% 的缓冲。

容量

- [ ] 已确认目标模型与版本的订阅配额。
- [ ] 已用真实流量测试峰值 RPM 与 TPM。
- [ ] 已验证 429 的重试与退避。
- [ ] 已验证部署故障与区域故障时的行为。
- [ ] PTU 方案已用代表性流量做基准测试。

治理

- [ ] 已定义允许使用的模型清单。
- [ ] 已按应用、团队或用户归集用量。
- [ ] 日志不记录不必要的敏感提示词。
- [ ] 已建立模型版本的升级与退役流程。
- [ ] 已完成质量、成本与延迟的回归测试。

## 排错表

| 错误 | 后果 | 修正 |
| --- | --- | --- |
| 直接用预算决定模型 | 高价模型占满预算 | 按任务复杂度做模型路由 |
| 只计算 Token | 实际账单高于预测 | 加入检索、日志、网关、存储和环境成本 |
| 用户少就认为负载低 | 单次长上下文仍可能触发 TPM 限制 | 同时测量 RPM、TPM 与上下文长度 |
| 预算高就直接购买 PTU | 利用率低，形成固定浪费 | 先运行 Standard，建立流量基线 |
| 只部署一个区域 | 区域容量或服务事件导致中断 | 对关键业务设计备用部署 |
| 全部使用高能力模型 | 成本与延迟不必要地上升 | 高频低复杂度任务使用轻量模型 |
| 忽视输出 Token | 成本估算明显偏低 | 分开计算输入、缓存输入与输出 |
| 把 429 当作服务故障 | 错误升级或盲目扩容 | 先检查 TPM、RPM、重试与容量分配 |
| 多个团队各自购买 PTU | 闲置容量重复付费 | 建立统一容量池，按团队分摊 |
| 网关只做转发 | 无法限流、归集用量和审计 | 网关承担认证、限流、审计与成本归集 |

## 相关页面

- [成本估算方法](cost-estimation-method.md)：建立成本模型的通用操作步骤，含控制手段与常见误区。
- [如何选择部署方式](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-choose-deployment.md)：为已选定的模型决定部署类型。
- [部署类型](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-deployment-types.md)：各部署类型的数据处理范围与计费方式。
- [计费与成本](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-billing-cost.md)：按 Token 与 PTU 的计费规则。
- [配额与速率限制](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-quotas-rate-limits.md)：上线前的容量核对与 429 处理。
- [企业知识问答场景](../../场景与案例/企业知识问答/scenario-enterprise-knowledge-assistant.md)：本页 RAG 成本假设所对应的典型场景。

## 限制

- 本页的成本占比与容量估算参数是规划假设，不代表 Azure 的官方价格或实际负载。上线前应以合同价格和实际日志重算。
- 各模型的输入、缓存输入与输出价格，以[Azure OpenAI 定价页](https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/)为准。人民币报价与最终价格以客户报价和协议为准。
- Global、Data Zone 与地理区域三类部署的价格差异，以定价页面为准。
- PTU 的最小部署单位、吞吐量与预留价格，按模型与区域以[PTU 定容页面](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing)为准。
- Priority Processing 支持的模型与区域，以及 Spillover 的支持范围与费用，以官方页面为准。
- 配额作用域与区域容量，须在目标订阅中确认。
- 中国区的模型、部署类型与价格须单独核对，不套用全球区结论。
- EA、MCA-E 与 CSP 等协议下的最终价格以合同为准。

## 参考来源

- [Azure OpenAI 定价](https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/)：计费项与价格结构。本页不采用其中的具体单价。
- [Understanding deployment types in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：各部署类型的数据处理范围、计费方式与选型建议。
- [Provisioned throughput](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput)：PTU 的概念、计费与容量。
- [Provisioned throughput 容量规划](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing)：PTU 定容所需的峰值 RPM、输入与输出 Token。
- [Priority Processing](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/priority-processing)：低延迟按量处理的适用情形与限制。
- [配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：配额类型、作用域与 TPM、RPM 规则。
