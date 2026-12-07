---
title: 上线评审与 Go/No-Go
slug: fde-go-live-review
category: FDE企业AI落地与交付 > 生产就绪与上线
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: runbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response
read_scope: 仅元数据
---

# 上线评审与 Go/No-Go

上线评审决定一个版本能否开放给用户，结论只有三种：上线、有条件上线、不上线。评审依据是一份完整的证据包，五道门禁按固定顺序逐项核对，任一门禁未通过就不进入下一道。

## 前提

评审开始前，证据包必须齐全。缺项按未通过处理，不以口头说明替代。

| 证据 | 内容 | 责任角色 |
| --- | --- | --- |
| 回归评测报告 | 回归集版本、各评测器结果、与上一版本的比较 | 评测负责人 |
| 人工复核记录 | 抽样范围、分歧与裁决、复核人 | 评测负责人 |
| 安全与护栏记录 | 内容安全策略、风险类评测结果、已接受的风险与审批 | 安全负责人 |
| 架构、数据流与权限矩阵 | 与上线版本一致的架构图、数据流图、身份与角色清单 | 应用负责人、平台团队 |
| 版本清单 | 模型部署、提示词、索引、工具定义与评测集的版本，并确认当前模型与接口版本未进入退役计划 | 应用负责人 |
| 监控与告警配置 | 仪表板、告警规则、接收人与值班安排 | 运维负责人 |
| 回滚计划与演练记录 | 触发条件、执行人、回滚步骤、演练结果 | 应用负责人、运维负责人 |
| 成本估算与预算告警 | 单任务成本基线、预算与超限动作 | 业务负责人 |
| 用户支持与交接安排 | 支持渠道、升级路径、知识转移清单 | 实施工程师 |
| 生产就绪检查结果 | 检查项的结论与未通过项的处理方式，见 [生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist) | 应用负责人 |

## 步骤

![图：五道门禁按固定顺序核对，任一未通过即停在该门禁并判定不上线（例外见排错），结论三选一](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-go-live-review-01.png)

1. 组织评审。应用负责人担任召集人，参会角色包括评测负责人、安全负责人、平台团队、运维负责人和业务负责人。决策人在评审前指定，并写入评审记录。证据包在评审前发给全体参会人。
2. 按门禁顺序逐项核对。每道门禁由对应负责人说明证据并给出结论。门禁的通过标准在 [上线门禁](https://docs.lunalight.top/article/eval-release-gates) 中定义，此处只说明评审流程。

| 顺序 | 门禁 | 评审时要看的证据 | 负责人 |
| --- | --- | --- | --- |
| 1 | 回归评测 | 回归集评测完成，各项检查达到团队定义的门槛，与上一版本无未解释的退化 | 应用负责人 |
| 2 | 人工复核 | 抽样复核完成，分歧已裁决，评审模型与人工结论已对照 | 评测负责人 |
| 3 | 安全与护栏 | 策略配置完成，风险类评测无未处置的失败样本 | 安全负责人 |
| 4 | 上线记录 | 门槛、评测版本与复核结论在决定前已登记；决策人在作出决定时登记 | 应用负责人 |
| 5 | 上线后监控 | 监控与告警已设置，告警规则与接收人已确定 | 运维负责人 |

任一门禁未通过时，评审停在该门禁，不再核对后续门禁。门禁全部通过后，再核对生产就绪检查清单中的必须项、回滚计划和用户支持安排。

3. 形成结论。评审组根据门禁结果和未通过项的处理方式，从下表选择一种结论。

| 结论 | 适用条件 | 后续动作 |
| --- | --- | --- |
| 上线 | 五道门禁全部通过，必须检查项全部通过，回滚计划已演练 | 按发布计划开放用户，并记录决策人 |
| 有条件上线 | 五道门禁全部通过，必须检查项全部通过，仅剩建议项或非门禁的遗留问题 | 限定用户范围或功能范围，写明条件、责任人与复审日期；到期前完成条件或收回范围 |
| 不上线 | 任一门禁未通过，必须检查项未通过，证据包不完整，或回滚计划未完成 | 退回对应环节修复，修复后重新评审 |

4. 登记结论与决策人。决定作出时，记录结论、决策人、未通过项的处理方式，以及有条件上线的条件和复审日期。门禁登记项（门槛、评测版本、复核结论）在决定前已完成。本步骤的记录与门禁登记项一起存入证据包，构成第 4 道门禁的上线记录。

## 验证

上线后按下表检查评审结论是否被正确执行。

| 验证项 | 通过条件 | 检查方式 |
| --- | --- | --- |
| 版本一致 | 生产环境实际运行的模型部署、提示词、索引与工具定义版本，与上线记录一致 | 对照版本清单与生产配置导出 |
| 监控可见 | 上线后仪表板已有请求数据，告警完成过一次触发测试并被接收人确认 | 查看仪表板与告警测试记录 |
| 回滚可执行 | 回滚步骤在预生产或等效环境演练过，演练结果在证据包中 | 查看演练记录 |
| 决策可追溯 | 结论、决策人、条件与复审日期在记录中一致，不存在只口头说明的结论 | 对照评审记录与证据包 |

初次开放按灰度范围进行，扩大范围的条件写入上线记录。验证项未通过时，暂停扩大范围，并按 [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response) 处理。

## 排错

| 问题 | 处理方式 |
| --- | --- |
| 门禁争议：评测结果接近门槛，业务方要求先上线 | 以门禁记录中预先定义的门槛为准，不在评审现场临时修改门槛。需要例外时，结论为有条件上线，或由决策人书面接受风险，并写明风险内容、影响范围和复审日期。安全与护栏门禁的例外须由安全负责人书面同意。 |
| 证据不全：某项证据缺失，或只有口头说明 | 缺失证据按未通过处理。缺失的是建议项证据，可作为有条件上线的遗留项记录；缺失的是门禁或必须项证据，结论为不上线，补齐后重新评审。 |
| 评审中发现新风险：例如新增数据源未经过数据边界检查 | 暂停结论，回到对应环节补做检查。风险等级和影响范围未评估前，不以“下次处理”记入遗留项。 |
| 上线后质量下降，但评测结果为通过 | 按事件处置流程处理，并对照回归集是否覆盖该类问题。把新出现的失败样本脱敏后纳入回归集，见 [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)。 |

## 回滚或清理

回滚计划必须在评审前完成。评审时只检查计划是否存在、是否可执行、是否演练过，不在评审现场编写回滚步骤。

- 回滚计划包含触发条件（团队定义的指标或事件）、执行人与替补人、回滚步骤，以及回滚后的验证方法。
- 回滚范围覆盖模型部署、提示词、索引、工具定义与功能开关。索引需要重建或回退时，单独写明数据来源和所需时间的估计。
- 回滚演练在预生产或等效环境完成，演练记录进入证据包。
- 评审结束后，清理评审期间创建的测试账号、临时索引、测试密钥与临时资源，并在上线记录中登记清理结果。

## 限制

- 评审流程是本栏目采用的工作方法，不是行业标准。已有的变更委员会或合规审批可以与本流程合并，但不能替代其法律或合同要求。
- 门禁的通过标准在 [上线门禁](https://docs.lunalight.top/article/eval-release-gates) 中定义，此处不重复门槛数值。
- 监控、告警与发布的产品操作以官方页面为准，站内入口见相关页面。
- 评审不替代事故响应。上线后出现的事件按 [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response) 处理。

## 相关页面

- [上线门禁](https://docs.lunalight.top/article/eval-release-gates)：五道上线门禁的顺序与通过标准。
- [人工评测操作规程](https://docs.lunalight.top/article/eval-human-review-sop)：人工复核与裁决的工作规程。
- [内容安全概览](https://docs.lunalight.top/article/content-safety-overview)：安全与护栏门禁的基础配置。
- [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)：上线后监控的数据来源。
- [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)：追踪与仪表板的配置入口。
- [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response)：上线后事件与回滚的处理流程。
- [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)：回归集的来源与脱敏要求。
- [生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)：上线评审前的检查项与证据要求。
- [Agent 上线前的工具权限、人工确认与审计评审](https://docs.lunalight.top/article/fde-agent-prelaunch-review)：Agent 类系统的上线前评审清单。
- [生产发布、灰度验证与回滚](https://docs.lunalight.top/article/fde-release-canary-rollback)：通过评审后的发布过程与回滚演练。

## 参考来源

- [评估生成式 AI 应用](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：生成式 AI 应用评测的官方说明。
- [Foundry 可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：上线后监控的概念与数据来源。
- [安全事件响应框架](https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response)：安全事件响应的官方框架。
