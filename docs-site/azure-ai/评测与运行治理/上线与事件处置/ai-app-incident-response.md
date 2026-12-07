---
title: AI 应用事件处置与回滚
slug: ai-app-incident-response
category: 评测与运行治理 > 上线与事件处置
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview
  - https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response
read_scope: 正文已读
---

# AI 应用事件处置与回滚

AI 应用出现质量退化、安全问题、成本异常或可用性故障时，先止血，再定位原因，然后回滚或修复，最后复盘。流程适用于提示词、工具定义、模型部署与数据变更引发的问题。

![图：AI 应用事件从发现、止血、定位到可回退与否的分支，经验证后复盘并回写回归集，对外沟通与处置并行](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/ai-app-incident-response-01.png)

## 适用范围

AI 应用事件指应用的输出或行为偏离预期，并且已经影响用户、数据或成本。常见类型有四类。

- **质量退化**：回答缺少依据、答非所问，或工具调用错误率上升。上线后的持续评测分数下降也属于这一类。
- **安全事件**：模型输出包含有害内容，或提示注入使智能体执行了未授权的工具调用。
- **成本异常**：某类请求的 token 用量突然上升，或智能体反复调用模型而没有结束。
- **可用性故障**：应用无法调用模型部署，或响应延迟明显变长。

平台层的错误（状态码、配额、部署失败）按 [Azure AI 平台排障工具链](https://docs.lunalight.top/article/azure-ai-troubleshooting-toolchain) 处理。

## 分级

级别按用户影响与安全影响判断，不按技术故障的表面大小判断。安全影响优先，即使影响的用户不多，也要提高级别。

| 级别 | 判断依据 | 响应方式 |
| --- | --- | --- |
| 严重 | 大部分用户无法完成任务，或已确认有安全影响（数据外泄、有害内容外发、未授权的工具操作） | 优先止血，通知全部相关负责人，开始对外通报 |
| 重要 | 部分用户的结果明显错误或变慢，且没有可用的替代路径 | 优先止血，安排定位与回滚 |
| 一般 | 影响少数用户或内部试用，并且有替代路径 | 记录并排入修复计划 |

定级后，随着影响范围变化可以升级或降级，每次变化都要记录。

## 前提

- 提示词、工具定义、模型部署与索引的每次变更都有版本号和变更记录，回滚与定位都依赖这些记录，见“回滚”与“定位”。
- 值班人员的权限要求见“值班”。

## 发现与告警

事件通常从告警、持续评测分数下降或用户反馈中发现。告警规则与 trace 的配置见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)。告警触发后，按下文的止血、定位、回滚、对外沟通与复盘顺序处置。

## 止血

止血的目标是先停止伤害，不要求先找到根因。常用手段如下。

- 关闭相关功能开关，让受影响的入口回到原有行为。
- 回退到已验证的提示词版本。
- 切换到已通过上线门禁的模型部署。
- 降级为无检索的回答，或关闭写操作类工具，只保留只读工具。

止血动作要写入事件记录，包括执行时间与操作人。

## 定位

定位时，按版本维度拆分数据，比较事件前后的差异。维度包括提示词版本、工具版本、模型部署、索引版本与数据集版本。

建议每条 trace 都带上这些版本字段，以便按版本过滤。只在某个版本出现的问题，重点检查该版本的变更；所有版本都出现的问题，重点检查模型部署、索引或上游数据。整体的观测方法见 [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)。

## 回滚

回滚的前提是版本与配置可以回退，并且每次变更都有记录。缺少任何一项，回滚都无法保证恢复到已知状态。

- 可以回退：提示词、工具定义、模型部署与索引版本都保留上一版本，并能在短时间内切回。
- 变更记录完整：记录每次变更的内容、操作人、时间，以及对应的评测结果。
- 无法回退的变更：例如数据已删除或索引已重建且旧版本已丢失，先止血，再安排修复，不依赖回滚。

回滚后，按 [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) 的“回滚与上线决策”一节复跑回归集。回归集的维护规则也在该页。

## 验证

- 止血或回滚生效后，用定位时使用的版本维度重新查看 trace，确认问题样本不再出现。

## 对外沟通

内部通报应包含四项内容，并在每次更新时同步。

- **影响范围**：哪些用户、哪些功能，从何时开始。
- **当前状态**：已止血、正在定位，或已恢复。
- **下次更新的时间点**：没有新进展时，也要按约定的时间发出更新。
- **负责人**：谁负责处理，谁是对外联系人。

对外说明只写已确认的事实，以及用户可以采取的动作。原因未确认前，不推测原因。

## 复盘

复盘采用无责方式，聚焦系统与流程，不追究个人。复盘记录应包含根因、促成因素、发现过程与处置过程。

改进项写成可验证的任务，并注明负责人与完成标准。每个改进项都要加入回归集，使同类问题在下次上线门禁中被检出。

## 值班

- **轮值**：应用、评测与安全负责人分别排班，并公布当前值班人。
- **升级路径**：一线值班无法在合理时间内止血时，升级给应用负责人。涉及安全影响时，同时通知安全负责人。
- **权限预先准备**：值班人员需要提前具备查看 trace、切换功能开关、回退部署与查看告警的权限，不在事件发生时才申请。
- **定期演练**：按固定周期演练止血与回滚步骤，把演练中发现的问题记入复盘记录。

## 相关页面

平台层的错误见 [Azure AI 平台排障工具链](https://docs.lunalight.top/article/azure-ai-troubleshooting-toolchain)。告警与 trace 的配置见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)。观测对象与数据流的概念见 [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)。回归集与上线门禁见 [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)。

## 限制

- 本页是通用流程，不替代组织自身的应急预案、合规要求与法律义务。
- 功能范围与告警能力随产品变化，以[Azure Monitor 告警概述](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)为准。

## 参考来源

- [Azure Monitor 告警概述](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)：告警规则、监控信号、动作组与告警状态的说明。
- [安全事件响应策略](https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response)：安全事件的通报联系人、分级、分诊、控制、恢复与复盘建议。
