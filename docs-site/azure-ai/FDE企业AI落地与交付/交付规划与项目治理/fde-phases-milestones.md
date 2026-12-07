---
title: 企业 AI 项目的阶段、里程碑与交付物
slug: fde-phases-milestones
category: FDE企业AI落地与交付 > 交付规划与项目治理
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: reference-card
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
read_scope: 仅元数据
---

# 企业 AI 项目的阶段、里程碑与交付物

企业 AI 项目分为六个阶段，每个阶段结束时有一道出口 Gate（阶段结束时的判定点）。Gate 只依据书面产出物判断，证据不全时留在本阶段补齐，或回到上一阶段调整范围。

## 阶段总表

| 阶段 | 核心问题 | 出口 Gate | 责任角色 |
| --- | --- | --- | --- |
| 1 发现与定义 | 业务要解决哪个问题，成功如何判定 | 场景有可判定的成功标准，业务负责人书面确认，数据来源与访问申请已列出 | 业务负责人、FDE |
| 2 方案与契约 | 方案怎么做，交付什么，按什么条件验收 | 交付契约经客户与实施方签字，范围、服务目标、数据边界、验收与回滚条款齐全 | FDE、客户技术负责人、业务负责人 |
| 3 验证 | 技术假设是否成立，真实用户下是否有效 | 主指标达到立项时的门槛，失败样本已分类，进入下一步或终止的决定已记录 | FDE、评测负责人、业务负责人 |
| 4 生产化与上线 | 系统能否安全、稳定、经济地运行 | 上线评审给出上线或有条件上线的结论，上线门禁全部通过 | 应用负责人、运维负责人、安全负责人 |
| 5 移交与 Hypercare | 客户团队能否接管运行，并独立处理问题 | 移交清单逐条签收，Hypercare（上线后的加强观察期）关闭记录已留存 | 运维负责人、承接人、FDE |
| 6 运营与回流 | 运行中的问题如何改进，经验如何复用 | 周期性复盘的结论写入版本计划，可复用资产经审查后入库，客户数据留在客户侧 | 应用负责人、FDE、平台团队 |

## 阶段产出

| 阶段 | 主要产出 | 最低证据要求 |
| --- | --- | --- |
| 1 发现与定义 | 场景定义，现状评估结果，初版数据与权限清单 | 每个场景写明用户、任务、数据来源和结果的判定方式 |
| 2 方案与契约 | 架构草图，阶段范围说明，交付契约，责任分工表初版 | 契约的每条条款有责任角色与验证方式 |
| 3 验证 | 固定测试集，评测报告，失败样本分类，验收结论 | 测试集冻结后再评测，结论与基线对比 |
| 4 生产化与上线 | 生产就绪检查结果，上线评审证据包，回滚计划与演练记录 | 评审证据齐全，缺项按未通过处理 |
| 5 移交与 Hypercare | 运维手册，移交清单，观察期问题清单与关闭记录 | 每项移交标准有对应证据，签字版留存 |
| 6 运营与回流 | 运行指标报告，回归评测结果，可复用资产清单 | 复用资产标明来源项目，并已去除客户敏感信息 |

## Gate 未通过时的处理

| 情况 | 处理方式 |
| --- | --- |
| 证据缺失，或只有口头说明 | 按未通过处理，留在本阶段补齐 |
| 验收结果未达门槛，但原因可以定位 | 在本阶段调整方案后重新验收，不在评审现场修改门槛 |
| 假设不成立，或范围无法在时间盒内完成 | 回到上一阶段调整范围，或终止项目，结论写入记录 |
| 客户要求跳过某个阶段 | 阶段不跳过。无法补做的证据缺口列入契约的风险项，由业务负责人书面接受 |

## 限制

- 六阶段划分与各阶段的 Gate 条件是本栏目采用的工作方法，不是行业标准。团队可以调整阶段名称，但每个阶段都需要出口 Gate。
- 各阶段不设固定周期，时长由立项时的时间盒决定。
- 评测、监控与上线的产品操作以官方页面为准，入口见参考来源。

## 相关页面

- [FDE 与解决方案架构师、实施、平台团队的职责边界](https://docs.lunalight.top/article/fde-roles-boundary)：表中责任角色的分工定义。
- [Demo、PoC、Pilot 与 Production](https://docs.lunalight.top/article/fde-demo-poc-pilot-production)：阶段 3 与阶段 4 之间的进入条件。
- [交付契约：范围、SLO、数据边界、验收与回滚](https://docs.lunalight.top/article/fde-delivery-contract)：阶段 2 产出的契约条款写法。
- [需求变更与范围控制](https://docs.lunalight.top/article/fde-change-control)：阶段之间范围变化的处理方式。
- [上线评审与 Go/No-Go](https://docs.lunalight.top/article/fde-go-live-review)：阶段 4 出口 Gate 的评审流程。
- [移交、Hypercare 与持续运营](https://docs.lunalight.top/article/fde-handover-hypercare)：阶段 5 的移交标准与观察期。

## 参考来源

- [Foundry 评测概述](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview)：阶段 3 的评测概念，用于判定验收结论。
- [Foundry 可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：阶段 4 至阶段 6 上线后的监控与数据来源。
