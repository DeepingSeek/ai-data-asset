---
title: 上线门禁与回归
slug: eval-release-gates
category: 评测与运行治理 > 应用与智能体评测
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network
read_scope: 正文已读
---

上线门禁决定应用或 agent 的新版本能否开放给用户：依次通过回归评测、人工复核、安全与护栏、上线记录和上线后监控五道门禁，任一项未通过就不上线。

## 解决的典型问题

- 评测分数够不够上线？见“通过标准”。
- 改了提示词或工具后，怎样确认没有退化？见“样例集准备”与“上线门禁”。
- 上线后质量下降，怎样回滚？见“回滚与上线决策”。

## 适用场景

- 新应用或新 agent 首次上线前。
- 提示词、工具定义、模型部署或数据发生变更后的再次上线。

## 前提

| 项目 | 要求 |
| --- | --- |
| 评测能力 | 已能在 Foundry 中运行评测，见 [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation) |
| 回归集 | 已有版本化的测试数据集（CSV 或 JSONL） |
| 监控 | 已连接 Application Insights，能查看 trace 与仪表板，见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) |
| 门禁记录 | 团队已留存门禁记录，用于记录门槛、评测版本、复核结论与决策 |

## 通过标准

通过标准分三层：运行是否完成，评测分数是否达到门槛，人工复核是否确认。门槛由团队在上线前定义，并记入门禁记录。

| 检查项 | 通过条件 | 未通过时 |
| --- | --- | --- |
| 运行状态 | 状态为已完成（Completed） | 部分完成（Partial）或失败（Failed）不作为通过依据，先查错误信息 |
| 质量评测器 | 连贯性、有据性（Groundedness）、相关性等分数达到团队定义的门槛，且与上一版本比较无退化 | 分析低分样本，修改后重跑回归集 |
| 风险与安全评测器 | 无未处置的失败样本 | 逐条复核，修复后重跑；不以整体均值掩盖单条失败 |
| Agent 评测器 | 工具选择与调用准确性、意图解析、任务遵循无退化（按单轮评测）；按整段对话评测时，Task Completion 与 Customer Satisfaction 也无退化 | 对照上一版本定位退化的步骤 |
| 人工复核 | 人工结论与评分解释一致 | 调整评测器配置，重跑并复核 |

上一版本的评测结果作为比较基线。基线与每次结果都记录所用的样例集版本。

## 样例集准备

回归评测的结果只有在样例集稳定、可追溯时才可比较。准备样例集时按下表处理。

| 要求 | 做法 |
| --- | --- |
| 来源 | 生产中的失败会话、人工评测发现的问题、边缘场景，以及安全测试用例。使用生产数据前，先确认数据的使用范围与授权。 |
| 脱敏 | 入集前删除或替换个人信息、客户标识、密钥与内部地址。脱敏方法记入版本说明。 |
| 版本 | 每个样例集带版本号与变更说明。评测结果记录所用版本，以便追溯每次结论来自哪一版数据。 |
| 样本量 | 由团队定义，并在门禁记录中写明覆盖的场景与风险类别。 |

字段映射要求见 [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation) 的步骤 6。

删除样本时记录原因。失败样本不因某次评测未通过而删除，修复后保留，用于验证修复结果。维护节奏由团队定义并记录。

## 人工评测

人工复核的工作规程、双人标注、分歧裁决与 judge 校准步骤见[人工评测操作规程](https://docs.lunalight.top/article/eval-human-review-sop)。本节只定义门禁要求。

| 环节 | 通过条件 |
| --- | --- |
| 复核 | 抽样复核完成，未解决的分歧已裁决。 |
| 评审模型校准 | 人工结论与评审模型（judge）的评分已对照；发现系统性偏差时，修正评测器或评测提示并重跑。 |
| 记录 | 保存样本标识、样例集版本、人工结论与处理方式。 |

## 上线门禁

上线需要按顺序通过下表的五道门禁。任一门禁未通过，不进入下一项。

| 门禁 | 检查内容 | 负责角色 | 未通过时 |
| --- | --- | --- | --- |
| 1. 回归评测 | 回归集评测完成，并通过“通过标准”中的各项检查 | 应用负责人 | 修复后重跑回归集 |
| 2. 人工复核 | 抽样复核完成，没有未解决的分歧 | 评测负责人 | 补充复核，或修复后重跑 |
| 3. 安全与护栏 | 内容安全与护栏配置完成，风险类评测无未处置的失败样本，见 [内容安全概览](https://docs.lunalight.top/article/content-safety-overview) | 安全负责人 | 修复护栏配置后重跑风险类评测 |
| 4. 上线记录 | 门槛、评测版本、复核结论与决策人已登记 | 应用负责人 | 不上线 |
| 5. 上线后监控 | 持续评测与告警已设置，仪表板可以看到数据，见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring) | 运维负责人 | 不上线 |

![图：上线门禁的五道顺序检查，任一门禁未通过则不上线，并按该门禁的处理方式修复后重跑，通过后形成上线、有条件上线或不上线的决策](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/eval-release-gates-01.png)

## 验证

- 已留存本次上线的门槛、样例集版本、复核结论与决策记录。
- 上线后的持续评测与告警已启用，仪表板中能看到数据。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 同一数据集多次运行结果差异大 | judge 模型的输出有非确定性；样本量不足 | 增加样本，以目标区间而非单次结果判断；检查判分模型配置 |
| 评测部分完成 | 部分评测器失败 | 查看错误信息，修复字段映射或配额后重跑 |
| 回归集通过，线上仍然失败 | 回归集未覆盖真实场景 | 把线上失败样本加入回归集后重跑 |

评测超时与运行慢的排错见 [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation) 的“排错”。

## 回滚与上线决策

回滚后必须重新跑回归集，确认结果回到基线。回滚的触发、定位与处置步骤见 [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response)。

上线决策根据门禁结果作出，并在上线记录中登记决策人。

| 决策 | 条件 | 后续 |
| --- | --- | --- |
| 上线 | 所有门禁通过 | 开放流量，启用持续评测与告警 |
| 有条件上线 | 门禁通过，但存在已知限制 | 限定使用范围，记录限制与监控重点 |
| 不上线 | 任一门禁未通过 | 修复后从回归评测重新开始 |

## 限制

- judge 模型类评测器的结论会有波动，需要人工复核对照。
- 评测器名称与可用范围随官方页面变化，以官方页面为准。
- 区域支持、速率限制与行数限制见 [评测区域、限制与虚拟网络](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network)。

## 参考来源

- [可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：评测、监控与追踪的生命周期，持续评测、定期评测与告警。
- [评估生成式 AI 应用](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：评测对象与数据来源、字段映射、评测状态与保存数据集版本的建议。
- [评测区域、限制与虚拟网络](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-regions-limits-virtual-network)：评测的行数、行大小与速率限制。
