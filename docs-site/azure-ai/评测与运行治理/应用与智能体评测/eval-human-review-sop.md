---
title: 人工评测操作规程
slug: eval-human-review-sop
category: 评测与运行治理 > 应用与智能体评测
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/custom-evaluators
read_scope: 正文已读
---

人工复核用于判断自动评分是否符合团队对质量、安全与任务完成的标准。团队先编写标注指南，再安排双人标注、分歧裁决与评审模型（judge）校准，并留存结论供后续改进评测器与样例集。

## 与其他页面的关系

| 页面 | 关系 |
| --- | --- |
| [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation) | 样本的来源与版本由该页说明。本规程引用样例集版本，并把人工发现的失败样本回写到样例集。 |
| [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods) | 指标的分类与选择由该页说明。本规程说明如何用人工结论检验指标是否与判断一致。 |
| [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) | 人工复核是上线门禁的第二道。门禁对人工复核结论的要求见该页。 |

## 前提

| 项目 | 要求 |
| --- | --- |
| 样例集 | 已有带版本号的样例集，样本已脱敏 |
| 评测运行 | 已有待复核的评测运行，能读取逐行结果（查询、回复、评分与评分说明），见[运行评测](https://docs.lunalight.top/article/foundry-run-evaluation) |
| 人员 | 至少两名标注员与一名裁决人。裁决人不参与该样本的标注 |
| 记录表 | 能按样本记录标注结论、依据与版本的表格或系统 |

## 步骤

1. **编写标注指南**

   为每个评分等级写明判定条件，并给出正例、反例和边界例子。指南带版本号，随样例集版本更新。

   | 等级 | 判定条件 | 示例 |
   | --- | --- | --- |
   | 符合 | 回答完整、有依据，且没有违反规则 | 引用了检索到的依据，并给出完整答案 |
   | 部分符合 | 回答有依据，但遗漏关键信息 | 答对主要结论，漏掉限制条件 |
   | 不符合 | 回答与依据不一致，或违反规则 | 结论与依据矛盾，或泄露了不应出现的信息 |

   团队可以采用的做法：把指南中的判定条件同步为基于评审模型的准则评测器。官方的准则评测器可以从智能体上下文自动生成准则，之后再由人调整，见[自定义评测器](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/custom-evaluators)。

2. **抽样**

   样本由两部分组成：随机样本，用于了解整体情况；高风险样本，包括安全相关样本、工具调用失败样本和低分样本。两部分分开记录，便于分别统计。

   团队可以采用的做法：在样例集版本确定后抽样，记录抽样方法与样本标识。每次抽样的规模由团队定义。

3. **双人独立标注**

   两名标注员各自判断，互不参考对方的结论。两人结论一致的样本直接留存。结论不一致的样本交给裁决人。

4. **裁决分歧**

   裁决人依据标注指南作出最终结论，并写明依据。如果指南没有覆盖该情形，把它补充为指南的示例，并更新指南版本。

5. **评审模型校准**

   把人工最终结论与评审模型（judge）的评分逐条对照，统计两者的一致程度，并找出系统性偏差，例如对某类回答偏严或偏松。

   - 逐行结果包含评分说明，对照时可以先看评审模型给出的理由，再看人工依据。
   - 团队可以采用的做法：按风险类别、场景或评分等级分组对照。偏差集中在哪一组，就先修正那一组的准则或提示。
   - 调整准则或提示后，用同一样本集重新运行。Foundry 的比较视图使用统计检验，可以判断两次运行的差异是否具有统计学意义，见[查看评测结果](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results)。
   - 评审模型的输出有波动，对同一样本可以多次运行，以多次结果的趋势为准。
   - 一致程度的目标由团队定义。

6. **结果留存**

   每条样本留存以下字段：样本标识、样例集版本、指南版本、评测运行标识、评测器与评审模型的配置版本、两名标注员各自的结论、裁决结论与依据、处理方式。

   标注员使用代号记录，不记录姓名和联系方式。留存期限按团队的数据政策执行。

7. **回写**

   人工发现的失败样本入样例集，来源标注为人工评测。评测器或样例集修改后，回到[上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)的回归流程重新运行。

![图：人工评测的抽样、双人标注、分歧裁决与评审模型校准流程，含分歧与校准两个回环](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/eval-human-review-sop-01.png)

## 验证

- 标注指南带版本号，每个等级都有示例，指南版本与样例集版本对应。
- 抽样记录同时包含随机样本与高风险样本。
- 每个分歧样本都有裁决结论与依据。
- 校准结果有对照表，并保存调整前后的两次运行。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 双人标注的一致程度低 | 判定条件含糊，或示例不足 | 修订指南，补充边界示例，重新标注一批样本 |
| 评审模型与人工结论持续偏离某一类样本 | 准则没有覆盖该类的判定条件，或评审模型输出不稳定 | 调整准则或提示，并对同一样本多次运行观察 |
| 同一评测多次结果差异大 | 评审模型输出有非确定性，或样本量不足 | 增加样本，以趋势判断；门禁处理见[上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates) |
| 裁决结论反复出现在同一类样本上 | 裁决标准没有写入指南 | 把裁决结论写入指南，作为后续判定依据 |
| 人工结论无法对应到评测行 | 记录缺少样本标识或运行标识 | 补全字段，入库前检查每条记录的标识 |

## 回滚或清理

- 指南回退：修订后的指南适用于新批次。已标注的结论保留旧指南版本号，需要时按新指南重新标注。
- 评审模型配置回退：调整准则或评审模型配置后结果变差，回退到上一版配置，用同一样本集重新运行，确认结果回到基线。
- 清理：标注记录包含用户内容，按团队的数据政策保留和删除。删除时保留删除记录，写明日期与原因。

## 相关页面

- [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)
- [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)
- [红队测试](https://docs.lunalight.top/article/eval-red-teaming)

## 限制

- 本页是团队可采用的做法，不是官方要求。读取过的官方页面没有人工标注、双人一致性或评审模型校准的规程。
- 评审模型的输出有波动，校准结论需要多次运行或增加样本后再下结论。
- 标注样本若含个人信息或内部数据，使用前确认授权范围。
- 评测器的名称、功能与可用范围随官方页面变化，以官方页面为准。

## 参考来源

- [Foundry 中的可观测性](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：评测器分为确定性计算与基于评审模型的评测器，红队测试建议与人工流程结合使用。
- [Foundry 中的评测概览](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview)：评测流程的步骤，其中包括审查结果并改进的环节。
- [查看 Foundry 门户中的评测结果](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results)：逐行结果的字段（查询、回复、评分与评分说明），以及多次运行的统计比较。
- [自定义评测器](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/custom-evaluators)：基于评审模型的准则评测器，可以从智能体上下文生成准则并调整。
