---
title: Demo、PoC、Pilot 与 Production：目标、范围和退出条件
slug: fde-demo-poc-pilot-production
category: FDE企业AI落地与交付 > 方案验证与价值评估
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: decision
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview
read_scope: 仅元数据
---

# Demo、PoC、Pilot 与 Production：目标、范围和退出条件

四个阶段各只回答一个核心问题：Demo 回答核心体验能否展示，PoC 回答技术假设是否成立，Pilot 回答真实用户和真实数据下是否有效，Production 回答能否安全、稳定、经济地长期运行。进入下一阶段前，当前阶段的退出条件必须全部满足，否则停留在本阶段补证据，或回到上一阶段调整范围。

## 适用与不适用

四阶段路径适用于企业客户的新 AI 场景，团队第一次在该类任务上使用 Azure AI 服务。场景已有同类生产系统、只是功能增量时，可以直接从 Pilot 开始，但仍需写明退出条件。

| 情况 | 建议路径 | 理由 |
| --- | --- | --- |
| 客户想先看效果，业务场景还没有定下来 | 只做 Demo，不作为验收依据 | 体验演示可以定方向，不能证明方案成立 |
| 关键技术假设未知，例如文档能否被准确检索 | 进入 PoC | 用样本数据验证假设，成本低于直接上线试用 |
| 技术假设已成立，剩下的问题是用户是否愿意用 | 进入 Pilot | 只有真实用户与真实流程能暴露数据质量和工作习惯的问题 |
| 需要正式服务，并承担可用性或责任归属 | 进入 Production 准备 | 身份、网络、监控、回滚都需要工程化落地 |
| 只有界面或精选样例，没有客户真实数据 | 不宜作为 PoC 结论 | 结果无法迁移到客户环境 |
| 业务价值无法用任何指标描述 | 回到需求发现 | 没有可判定的目标，任何阶段都无法退出 |

## 对照表

六阶段中的位置：Demo 属于阶段 2（方案与签约），PoC 与 Pilot 属于阶段 3（验证与试点），Production 属于阶段 4（上线部署）。

| 阶段 | 核心问题 | 数据 | 用户 | 范围 | 退出条件 |
| --- | --- | --- | --- | --- | --- |
| Demo | 核心体验能否展示 | 精选样本或脱敏示例，可以人工准备 | 项目团队与少数业务代表 | 一条主流程，不接入生产系统 | 业务代表确认流程和输出形式可以理解，并同意进入验证 |
| PoC | 技术假设是否成立 | 客户提供的代表性样本，测试集固定 | 项目团队与少量领域专家 | 只覆盖关键假设，不做界面完善 | 关键指标达到立项时定义的门槛，失败样本已分类 |
| Pilot | 真实用户和数据下是否有效 | 客户生产数据的受控子集，保留权限与脱敏要求 | 真实业务用户，有明确分组和对照 | 一个部门或一条流程，接入真实工作流 | 任务完成、采用和人工转接指标达到目标，运行问题可在约定时间内处理 |
| Production | 能否安全、稳定、经济地长期运行 | 全量数据，按数据边界治理 | 全部目标用户，并有运维负责人 | 完整功能与支持流程 | 通过上线评审，具备监控、告警、回滚和移交安排 |

Pilot 的指标门槛与验收方法见 [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)。Production 的差距清单见 [从 PoC 到生产：Azure AI 解决方案的工程化差距](https://docs.lunalight.top/article/fde-poc-to-production-gap)。

## 权衡

推进过快和过度验证都会增加成本。

| 风险 | 表现 | 后果 | 控制方式 |
| --- | --- | --- | --- |
| 推进过快 | Demo 直接转 Production，或 PoC 没有定义门槛就进入 Pilot | 真实用户先发现问题，返工成本高，业务信任受损 | 每个阶段写明退出条件，由业务负责人确认后才进入下一阶段 |
| 过度验证 | 同一假设反复做 PoC，范围持续扩大，Pilot 迟迟不启动 | 投入持续增加，客户耐心耗尽，窗口期错过 | 设定时间盒，到期只能选择继续、调整或终止 |

推进过快的代价集中在 Pilot 阶段：问题在真实用户面前出现，修复成本与信任成本都高于 PoC 阶段。过度验证的代价集中在 PoC 阶段：团队不断补充证据，却没有新的判断依据。

## 选择路径

每次进入下一阶段前，FDE（前线部署工程师）与业务负责人共同确认进入条件。条件不满足时，按下表的处理方式执行。

![图：Demo、PoC、Pilot、Production 四个阶段的退出条件，以及不满足时的回退去向](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-demo-poc-pilot-production-01.png)

| 进入阶段 | 进入条件 | 不满足时 |
| --- | --- | --- |
| 进入 PoC | 业务价值假设已书面化并经业务负责人确认，样本授权已批准，时间盒与退出条件已写入立项文件 | 回到需求发现，不启动 PoC |
| 进入 Pilot | PoC 退出条件已满足；测试集、验收标准和失败样本分类已存在；数据使用权限已批准 | 留在 PoC 补证据，或缩小假设范围 |
| 进入 Production | Pilot 退出条件已满足；评测结果可作为上线门禁；身份、网络、监控、回滚的差距已列出清单 | 留在 Pilot，把差距列为上线前必须完成的工作 |

上线门禁的评测要求见 [上线门禁](https://docs.lunalight.top/article/eval-release-gates)。生产就绪的检查项见 [企业 AI 应用生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)。

## 限制

- 四阶段划分是本栏目采用的工作方法，并非行业标准。团队可以调整阶段名称，但每个阶段都需要保留退出条件。
- 各阶段不设固定周期，时长由立项时的时间盒决定。
- Azure 产品能力、评测工具和上线门禁的细节以官方页面为准，站内入口见相关页面。

## 相关页面

- [企业 AI PoC 的范围控制与时间盒](https://docs.lunalight.top/article/fde-poc-scope-timebox)：PoC 阶段的范围、样本与时间盒做法。
- [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)：Pilot 与 Production 的指标与验收方法。
- [企业 RAG PoC：从样本文档到可验证答案](https://docs.lunalight.top/article/fde-rag-poc)：检索类场景的 PoC 验收示例。
- [从 PoC 到生产：Azure AI 解决方案的工程化差距](https://docs.lunalight.top/article/fde-poc-to-production-gap)：Production 阶段的工程化差距。
- [企业 AI 应用生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)：Production 前的检查项。
- [上线门禁](https://docs.lunalight.top/article/eval-release-gates)：上线门禁的评测要求。

## 参考来源

- [Foundry 评测概述](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview)：官方评测概念，说明评测结果如何支持阶段判断。
