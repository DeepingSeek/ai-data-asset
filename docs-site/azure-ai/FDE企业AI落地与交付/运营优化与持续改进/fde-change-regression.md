---
title: Prompt、模型、知识库变化后的回归评测
slug: fde-change-regression
category: FDE企业AI落地与交付 > 运营优化与持续改进
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: runbook
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators
read_scope: 仅元数据
---

# Prompt、模型、知识库变化后的回归评测

提示词、模型版本、知识库或工具定义发生变化后，团队在上线前用回归集比较新旧版本，判断是否退化。退化的判定标准和处置方式在变更前写定。

## 前提

- 回归集已建立，覆盖主要场景和此前的失败案例，见[评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)。
- 生产版本有完整记录：提示词版本、模型部署及其版本、索引版本、工具定义版本。
- 生产版本在同一回归集上的评测结果已保存，作为基线。
- 基线与候选版本使用相同的评测器、阈值和运行参数。
- 变更已按[需求变更与范围控制](https://docs.lunalight.top/article/fde-change-control)登记。

## 触发矩阵

| 变化类型 | 必跑的回归 | 重点指标 |
| --- | --- | --- |
| 提示词 | 全量回归集，重点看格式和拒答类案例 | 任务完成率、有据率、安全触发率 |
| 模型版本或部署变更 | 全量回归集，加上工具调用和长上下文案例 | 全部质量指标、P95 延迟、单任务成本 |
| 知识库（新增文档、分块规则、嵌入模型或权限变化） | 检索相关案例、依赖引用的案例、权限类案例 | 有据率、检索命中情况、安全触发率 |
| 工具定义（参数、描述或返回结构变化） | 工具调用案例，以及权限与失败路径案例 | 工具成功率、安全触发率 |

同一次发布包含多类变化时，先分别回归，再合并回归。无法分开时，在报告中写明无法归因到具体变化。

## 比较基线

1. 固定回归集版本与评测器配置，新旧版本使用同一份数据。
2. 在相同的运行参数下分别运行生产版本和候选版本。
3. 按场景、难度和风险等级分别汇总，不只看总分。
4. 统计两类样本数：从通过变为失败的样本，以及从失败变为通过的样本。两个数字要同时看。
5. 抽样复核退化的样本，确认是评测器误判还是真实退化，复核方法见[人工评测操作规程](https://docs.lunalight.top/article/eval-human-review-sop)。

## 退化的判定

| 判定 | 条件 | 处置 |
| --- | --- | --- |
| 通过 | 门禁指标达到团队写定的阈值，且没有重要类别退化 | 进入下一步发布 |
| 有条件通过 | 总体指标达标，但某个非核心类别下降，且有修复计划 | 记录风险与接受人，设定复审日期 |
| 退化 | 任一门禁指标低于阈值，或高风险类别出现新失败 | 不发布，回退到变更前版本，或修正后重新回归 |
| 无法判定 | 评测器误判率高，或样本量不足以区分 | 补充样本或人工复核，不以总分替代判断 |

## 处置

1. 归类退化样本，判断由哪一类变化导致：提示词、模型、知识库或工具定义。
2. 若可以回退，恢复上一版本的提示词、部署或索引，重新运行回归，确认结果回到基线。
3. 若需要修正，修改后按同一流程重跑全量回归，不沿用修改前的结果。
4. 若接受退化，写明退化类别、影响范围、接受人和复审日期，并记入[上线评审与 Go/No-Go](https://docs.lunalight.top/article/fde-go-live-review)的审批材料。

## 验证

- 回归报告包含回归集版本、生产版本与候选版本的标识、分类汇总、两类样本数和复核结论。
- 回退后，同一回归集上的结果与基线一致，或在评测随机性范围内。

## 排错

| 现象 | 常见原因 | 处理 |
| --- | --- | --- |
| 新旧版本结果差异大，但变化很小 | 评测器不稳定，或运行参数不一致 | 固定评测器与参数，重复运行后比较 |
| 总分持平，某类样本明显下降 | 总分掩盖了类别退化 | 按类别汇总，检查该类别的样本 |
| 知识库更新后有据率下降 | 新文档分块不合理，或旧引用失效 | 检查检索命中记录，核验引用 |
| 工具定义变更后大量调用失败 | 工具描述与实际参数不一致 | 对照工具定义与实际调用参数，修正描述 |
| 回归集全部通过，线上反馈变差 | 回归集未覆盖线上真实输入 | 把线上反馈补入回归集，见[用户反馈闭环](https://docs.lunalight.top/article/fde-feedback-loop) |

## 回滚或清理

- 回滚：提示词、部署、索引和工具定义各自回退到上一版本。回滚后保留候选版本的回归报告，用于复盘。
- 清理：候选部署和试验索引在结论确定后删除，只保留版本记录。

## 限制

- 本栏目采用的工作方法：触发矩阵、判定分类和处置顺序是本栏目的做法，不是行业标准。
- 回归集的规模、阈值和接受人由团队决定，本栏目不给数字。
- 评测器、评测运行和指标的具体配置以官方页面为准。

## 相关页面

- [上线门禁](https://docs.lunalight.top/article/eval-release-gates)：门禁指标与阈值的写法，判定规则应与其中的门禁指标一致。
- [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)：在平台中运行评测并比较结果的操作入口。
- [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)：回归集的样本来源、字段与版本管理。
- [上线评审与 Go/No-Go](https://docs.lunalight.top/article/fde-go-live-review)：有条件通过或接受退化的结论进入上线评审的方式。
- [用户反馈闭环](https://docs.lunalight.top/article/fde-feedback-loop)：线上投诉如何转为回归案例。

## 参考来源

- [Foundry 评测概览](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview)：评测的基本概念与评测类型。
- [RAG 评测器](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators)：检索增强生成的评测指标，可用于知识库变化后的有据率与检索相关指标。
- [生成式 AI 应用评测](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：评测运行的官方步骤。
