---
title: 移交、Hypercare 与持续运营
slug: fde-handover-hypercare
category: FDE企业AI落地与交付 > 交付规划与项目治理
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: runbook
sources:
  - https://learn.microsoft.com/en-us/azure/service-health/overview
read_scope: 仅元数据
---

# 移交、Hypercare 与持续运营

系统上线后，项目团队把运维责任交给客户承接人，并在约定的 Hypercare 观察期内确认系统稳定。移交签收、观察期关闭和权限回收都要留书面记录。缺任何一项，项目都不算交付完成。

## 前提

| 前提 | 检查方式 | 责任角色 |
| --- | --- | --- |
| 上线评审结论为上线或有条件上线（[上线评审与 Go/No-Go](https://docs.lunalight.top/article/fde-go-live-review)） | 评审纪要或签字记录；有条件上线时，条件、责任人与复审日期已写入交付契约 | 应用负责人 |
| 交付契约写明移交范围、观察期期限与验收条件 | 契约中有对应条款，期限由项目填写 | FDE、业务负责人 |
| 承接人与替补已指定 | 名单经运维负责人签字 | 运维负责人 |
| 监控与告警已接入值班渠道 | 测试告警能送达值班人员 | 运维负责人 |

监控与追踪的采集方式见 [监控与追踪总览](https://docs.lunalight.top/article/foundry-observability-overview)。

## 步骤

1. 确认承接人。运维负责人指定一名主承接人和一名替补，并写明职责：日常运维、变更审批、事件联络。承接人需要参与至少一次完整的上线演练。
2. 交付运维手册。手册包含服务清单、部署与回滚步骤、告警说明、常见故障处理、联系人与升级路径。手册与生产环境的配置保持一致，由 FDE 编写，承接人审阅并签注意见。
3. 培训与知识转移。按角色组织培训，分为运维、业务用户支持、权限管理三类。每场培训留下议程和签到记录。培训结束后，承接人需要独立完成一次模拟操作，例如重新运行一次评测或处理一条模拟告警。
4. 影子运行。签收前，告警、工单和变更仍由 FDE 先处理，承接人同步跟进并记录处理过程。影子运行的结束条件是承接人能独立处理约定比例的常规工单，比例写入交付契约。
5. 移交签收。运维负责人在移交清单上逐条签字。签收后，日常运维责任转给客户，FDE 只保留契约约定的支持范围。
6. 进入 Hypercare 观察期。观察期期限由项目在交付契约中定义。观察期内，团队定期检查运行指标（可用性、错误率、安全触发次数，以及按验收方法核算的延迟与单任务成本）和用户反馈，所有问题进入同一份缺陷清单，按严重程度排序处理。观察期结束时，由业务负责人确认关闭。

![图：移交与 Hypercare 步骤在项目团队、运维承接人、客户负责人三条泳道中的先后顺序，移交签收为责任转移点](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-handover-hypercare-01.png)

## 验证

下表是移交完成标准，每一行都要能找到对应证据。任一项未通过，签收单上注明未通过项与补救日期。

| 编号 | 完成标准 | 证据 | 责任角色 |
| --- | --- | --- | --- |
| H1 | 主承接人与替补已书面确认 | 签字名单 | 运维负责人 |
| H2 | 运维手册已交付，内容与生产配置一致 | 手册与上线记录的对照表 | FDE |
| H3 | 培训完成，承接人独立完成一次模拟操作 | 签到表与操作记录 | 实施工程师 |
| H4 | 测试告警送达承接人的值班渠道 | 测试告警记录 | 运维负责人 |
| H5 | 影子运行的结束条件已达成 | 工单处理记录 | 承接人 |
| H6 | 回滚演练完成一次 | 演练记录 | FDE 与承接人 |
| H7 | 访问权限已按角色授予，且有审批记录 | 权限矩阵与审批单 | 运维负责人 |
| H8 | 移交清单逐条签收 | 签字版移交清单 | 运维负责人 |
| H9 | 观察期期限、指标与关闭条件已写入交付契约 | 契约条款编号 | FDE |
| H10 | 观察期关闭记录已留存 | 关闭记录 | 运维负责人 |

## 排错

| 现象 | 可能原因 | 处理方式 |
| --- | --- | --- |
| 承接人缺席，培训或影子运行无人到场 | 客户排期冲突，承接人调岗 | 启用替补。替补也不可用时，由运维负责人书面指定新承接人，顺延移交日期。不跳过签收步骤。 |
| 告警无人响应 | 值班表未更新，告警路由指向已离职人员，告警过多导致被忽略 | 检查值班表与告警路由，对重复告警降噪。事件按 [AI 应用事件响应](https://docs.lunalight.top/article/ai-app-incident-response) 的分级执行。 |
| 运维手册与生产配置不一致 | 上线后的配置变更没有回写手册 | 以生产配置为准更新手册，并把变更记入变更清单。 |
| 观察期内指标持续超出约定范围 | 真实数据或用户行为与测试集不同 | 按 [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation) 的方法重新评测，确认原因后决定修复、延长观察期或调整契约。 |

## 回滚或清理

- FDE 日常对生产只读。在合同约定的上线窗口与 Hypercare 期内，FDE 可有受控写权限，期满回收，回收操作留有记录。
- 项目期间创建的临时账号、测试凭据和临时密钥全部吊销。凭据的保管位置改为客户的密钥管理服务。
- 回收前，逐项对照权限矩阵。角色与授权模型见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)。
- FDE 保留只读访问与契约约定的支持通道，并设置到期时间。
- 移交后若发现需要回滚的重大缺陷，回滚走上线回滚计划。回滚所需的临时权限由客户承接人审批后开通，事后按上文的回收要求执行。

## 限制

- 本栏目的阶段与角色划分是本栏目采用的工作方法，不是行业标准。观察期的期限、影子运行的比例和指标阈值由每个项目在交付契约中定义。
- 角色名称需按客户的实际组织结构替换。客户的值班与审批制度差异较大，步骤顺序可以调整，但每一步的签收要保留。
- 平台侧的事件通知、权限与告警的产品操作以官方页面为准。[Azure 服务健康概览](https://learn.microsoft.com/en-us/azure/service-health/overview) 说明平台事件的通知方式。

## 相关页面

- [监控与追踪总览](https://docs.lunalight.top/article/foundry-observability-overview)：指标、日志与追踪的采集方式。
- [AI 应用事件响应](https://docs.lunalight.top/article/ai-app-incident-response)：事件分级、升级与响应，移交后的事件处置以此为准。
- [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)：观察期内发现质量问题后的重新评测方法。
- [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)：权限回收时对照的角色与授权模型。
- [企业 AI 应用的运行指标与 SLO](https://docs.lunalight.top/article/fde-operating-slo)：观察期内对照的运行指标。
- [用户反馈闭环：投诉转评测案例](https://docs.lunalight.top/article/fde-feedback-loop)：观察期内用户反馈的处理方式。

## 参考来源

- [Azure 服务健康概览](https://learn.microsoft.com/en-us/azure/service-health/overview)：平台侧事件通知的官方说明。
