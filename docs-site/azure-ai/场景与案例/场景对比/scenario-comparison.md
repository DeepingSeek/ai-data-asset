---
title: 四类场景的成本与落地对比
slug: scenario-comparison
category: 场景与案例 > 场景对比
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/call-center-openai-analytics
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent
  - https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction
  - https://prices.azure.com/api/retail/prices
read_scope: 正文已读
---

# 四类场景的成本与落地对比

四类场景的成本结构、落地前提和失败后果差别很大。下面先比较落地复杂度，再比较成本结构与成本随规模的变化。

## 落地复杂度

| 维度 | 企业知识问答 | 文档处理 | 通话分析 | 数据分析助手 |
| --- | --- | --- | --- | --- |
| 上线前要先定的事 | 文档权限用原生过滤还是安全过滤 | 字段 schema 与验收标准 | 批量还是实时，选路径一还是路径二 | 度量值口径与语义模型描述 |
| 数据准备 | 切块、元数据与权限字段写入每个块 | 按版式分组的标注样本集 | 录音留存期限与脱敏规则 | 为关键字段补充描述，建立测试问题集 |
| 组件数量 | 最多：检索、权限、会话存储、内容安全、网络 | 中等：队列、版面抽取、模型、复核界面、存储 | 路径二最少；路径一需组合转写、脱敏与模型 | 较少，但依赖 Fabric 容量与数据代理的配置 |
| 人工参与 | 知识负责人补充文档，抽样核对出处 | 复核员、质检员、场景负责人三类角色 | 抽样核对转写与标签 | 维护描述，结果与报表对账 |
| 失败后果 | 越权返回即数据泄露 | 赔付等错误直接影响业务 | 个人信息进入模型或报表 | 指标口径不一致，影响决策 |
| 上线评测 | 标注问题集加越权测试 | 字段级准确率加抽样审计 | 标签一致率加脱敏抽样 | 带基准答案的问题集加无权账号测试 |
| 结果时效 | 提问时返回 | 异步处理，经复核后入库 | 通话结束后按批次 | 提问时返回 |

按组件数量、人工环节和权限模型的难度，落地复杂度从低到高大致是：通话分析（批量，路径二）、数据分析助手、文档处理、企业知识问答。这是根据各场景页的组件与流程做的判断，不是测量结果。数据分析助手的技术门槛不高，但语义模型的口径维护是长期投入，容易被低估。

## 成本结构

成本数字取自各场景页的成本模块，价格为 2026-12-04 的美国东部零售价。各场景的用量假设不同，所以这里比较的是成本结构与降本杠杆，不比较总额的高低。

| 场景 | 示意月费用（美元） | 示意用量 | 与用量无关的费用占合计 |
| --- | --- | --- | --- |
| 企业知识问答 | 1,215 | 每月 33,000 次问答，约 2 万份文档 | 约 77%，主要是防火墙、应用网关、DDoS 防护和搜索单元 |
| 文档处理 | 1,710 | 每月 3 万份材料，约 24 万页 | 0%，全部按页数与 token 计费 |
| 通话分析 | 3,049 | 每月 18 万通电话，约 1.2 万小时录音 | 约 9%，为 20 个 Power BI Pro 席位 |
| 数据分析助手 | 2,040 | 每月 3.2 万次提问，100 名查看人员 | 约 69%，为 Power BI Pro 席位 |

月费用只包含各场景页列出的已计价项目。数据分析助手不含 Fabric 容量，企业知识问答不含会话存储与人工转单，通话分析不含 PII 检测与分析器，文档处理不含容器应用等未确定的项目。人工复核与抽检按工时计，不在云账单内。

## 成本随规模的变化

| 场景 | 成本随什么增长 | 最有效的降本杠杆 | 节省幅度 |
| --- | --- | --- | --- |
| 企业知识问答 | 网络与安全组件固定计费，问答量增加时主要是模型与语义排序费用上升 | 缓存命中比例从 40% 提高到 60% | 约 2% |
| 文档处理 | 页数与每页输入 token 成正比，几乎没有固定部分 | 每页输入 token 从 5,000 降到 3,000 | 约 21% |
| 通话分析 | 音频小时是最大的驱动项，占合计的 70.8% | 通话量减半，只分析需要分析的通话 | 约 45% |
| 数据分析助手 | 查看席位成正比，问数量只占 31.4% | 查看人员从 100 减到 50 | 约 34% |

企业知识问答的成本主要是固定的，规模扩大后单次成本会下降。文档处理与通话分析的成本随量线性增长，降本靠减少每单位的用量。数据分析助手的成本主要是席位，席位管理比问数次数更能影响费用。

## 限制

- 示意用量是假设，各场景的规模不同。比较结构与降本杠杆，不能据此判断哪个场景总体更贵。
- 价格为 2026-12-04 的美国东部零售价，实际费用以官方定价页为准。Power BI Pro 的价格页未标注区域。
- 复杂度排序是判断，不是测量结果。
- 报表内 Copilot 与 Fabric 数据代理的计费与退役安排，以官方页面为准。

## 相关页面

- [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：成本模块与失败模式的完整说明。
- [文档处理](https://docs.lunalight.top/article/scenario-document-processing)：成本模块、复核流程与失败模式的完整说明。
- [客户服务通话的分析流水线](https://docs.lunalight.top/article/call-analysis-after-call)：成本模块与两条处理路径的完整说明。
- [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)：成本模块与问数入口的完整说明。
- [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)：建立成本模型的步骤与对账方法。
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)：上线前评测的方法与指标。

## 参考来源

- [呼叫中心数据分析架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/openai/architecture/call-center-openai-analytics)：批量分析与近实时分析的区别，以及通话分析的组件与处理路径。
- [从非结构化内容中提取并映射信息](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing)：内容理解与模型映射的流程、置信度与人工复核。
- [基线版 Foundry 聊天参考架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：会话归属的校验要求与问答场景的组件边界。
- [Fabric 数据代理概念](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent)：查询生成方式、以提问人身份执行查询，以及只读与不支持非结构化数据等限制。
- [Copilot for Power BI 概述](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction)：报表内 Copilot 的前提与范围，以及独立式 Copilot 的退役安排。
- [Azure 零售价接口](https://prices.azure.com/api/retail/prices)：各场景成本模块中单价的数值来源，币种美元，区域美国东部。本页的比例与节省幅度由这些单价计算得出。
