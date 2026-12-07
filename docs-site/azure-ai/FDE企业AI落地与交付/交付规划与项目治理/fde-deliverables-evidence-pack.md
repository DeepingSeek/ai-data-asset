---
title: 交付物清单与证据包
slug: fde-deliverables-evidence-pack
category: FDE企业AI落地与交付 > 交付规划与项目治理
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: reference-card
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response
  - https://genai.owasp.org/llm-top-10/
read_scope: 仅元数据
---

# 交付物清单与证据包

企业 AI 项目的证据包是一组可核对的文件，覆盖从需求发现到运营回流的六个阶段。下表按阶段列出每项交付物的责任角色与证据形式。“进入上线评审”列标明该项是否属于上线评审前提表所列的证据，评审的判定流程见相关页面中的上线评审页。阶段名称与职责边界页一致。

## 1 需求发现

| 交付物 | 责任角色 | 证据形式 | 进入上线评审 |
| --- | --- | --- | --- |
| 场景定义 | FDE 主责，业务负责人确认 | 用户、任务、数据、动作、约束与结果的书面描述，附业务负责人签字 | 否 |
| 现状评估表 | FDE 编制，数据负责人与运维负责人确认 | 身份、网络、数据源、安全、监控与预算等项目的结论表 | 否 |
| 场景评分表 | FDE 编制，业务负责人批准 | 六个维度的评分与依据 | 否 |
| 数据源清单 | 数据负责人 | 数据源、字段级权限、读取方式与脱敏规则，附数据负责人签收 | 否 |

## 2 方案与签约

| 交付物 | 责任角色 | 证据形式 | 进入上线评审 |
| --- | --- | --- | --- |
| 架构图 | 解决方案架构师主责，平台团队与应用负责人确认 | 与上线版本一致的架构图，标明版本 | 是 |
| 数据流图 | 解决方案架构师主责，数据负责人与安全负责人确认 | 数据从源头进入模型、索引与日志的路径，标明敏感字段与脱敏点 | 是 |
| 权限矩阵 | 平台团队编制，安全负责人批准 | 角色、资源、权限、审批人、有效期与回收条件 | 是 |
| 威胁模型 | 安全负责人主责，应用负责人参与 | 资产、攻击入口、风险类别与缓解措施。风险类别可对照 OWASP LLM 应用十大风险 | 否 |
| 交付契约 | FDE 主责，业务负责人签字 | 范围、服务目标、数据边界、验收与回滚条款，条款有编号 | 否 |
| 成本估算 | 解决方案架构师编制，业务负责人批准 | 单任务成本估算表、预算与超限动作 | 是 |

## 3 验证与试点

| 交付物 | 责任角色 | 证据形式 | 进入上线评审 |
| --- | --- | --- | --- |
| PoC 范围说明书 | FDE 编制，业务负责人批准 | 待验证的假设、样本数据、测试用户与退出条件 | 否 |
| 验收标准 | FDE 编制，业务负责人与评测负责人批准 | 指标、门槛、基线与测试集版本 | 否 |
| 评测报告 | 评测负责人签收，FDE 编制 | 回归集版本、各评测器结果、与上一版本的比较、失败样本摘要 | 是 |
| 人工复核记录 | 评测负责人 | 抽样范围、分歧与裁决、复核人 | 是 |
| 失败样本说明 | FDE | 失败样本的分类、根因与处置，样本脱敏后引用 | 否 |

## 4 上线部署

| 交付物 | 责任角色 | 证据形式 | 进入上线评审 |
| --- | --- | --- | --- |
| 生产就绪评审表 | 应用负责人与 FDE | 十四项检查的结论，每项附证据引用 | 是 |
| 安全与护栏记录 | 安全负责人 | 内容安全策略配置、风险类评测结果、已接受风险与审批 | 是 |
| 版本清单 | 应用负责人 | 模型部署、提示词、索引、工具定义与评测集的版本 | 是 |
| 监控与告警配置 | 运维负责人 | 仪表板、告警规则、接收人与值班安排 | 是 |
| 上线与回滚计划 | FDE 编制，应用负责人与运维负责人批准 | 上线步骤、回滚触发条件、回滚验证与演练记录 | 是 |
| 用户支持方案 | 实施工程师与运维负责人 | 支持渠道、工单分级、升级路径与知识转移清单 | 是 |
| 运维手册 | FDE 编写，运维负责人审阅 | 服务清单、部署与回滚步骤、告警说明、故障处理与联系人 | 否 |
| 上线决议 | 应用负责人召集，决策人签字 | 结论（上线、有条件上线、不上线）、决策人、条件与复审日期 | 否 |

## 5 移交与上线观察

| 交付物 | 责任角色 | 证据形式 | 进入上线评审 |
| --- | --- | --- | --- |
| 移交清单 | 运维负责人签收，FDE 与承接人确认 | H1 至 H10 逐条签收的清单 | 否 |
| 培训记录 | 实施工程师 | 议程、签到表与承接人的模拟操作记录 | 否 |
| 观察期缺陷清单 | FDE 与运维负责人 | 观察期内的问题，按严重程度排序，附处理状态 | 否 |
| 观察期关闭记录 | 业务负责人确认，运维负责人留存 | 关闭条件的对照、关闭日期与签字 | 否 |

## 6 运营与经验回流

| 交付物 | 责任角色 | 证据形式 | 进入上线评审 |
| --- | --- | --- | --- |
| 运行指标报告 | 运维负责人 | 可用性、错误率、安全触发次数、延迟与单任务成本的周期报告 | 否 |
| 回流记录 | FDE | 运行问题的来源、进入的资产（模板、评测集、产品需求）及其版本 | 否 |

## 限制

- 交付物清单与证据形式是本栏目采用的工作方法，不是行业标准。项目可以增加交付物，但不删除“进入上线评审”列为“是”的证据。
- 证据的载体（文档、截图、导出文件或测试记录）由客户的审计要求决定。

## 相关页面

- [上线评审与 Go/No-Go](https://docs.lunalight.top/article/fde-go-live-review)：上线评审前提表的证据要求，本页的“进入上线评审”列与之对应。
- [生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)：生产就绪评审表十四项检查的判定细节。
- [上线与移交模板包](https://docs.lunalight.top/article/fde-template-go-live)：生产就绪评审表、上线与回滚计划、权限矩阵、移交清单与交付包目录规范的模板。
- [验证阶段模板包](https://docs.lunalight.top/article/fde-template-poc)：PoC 范围说明书与验收标准的模板。
- [企业 AI 项目的阶段、里程碑与交付物](https://docs.lunalight.top/article/fde-phases-milestones)：每个阶段的产出与 Gate，本页的阶段划分与之对应。
- [交付契约：范围、SLO、数据边界、验收与回滚](https://docs.lunalight.top/article/fde-delivery-contract)：交付契约的条款要求，对应本页的交付契约行。
- [移交、Hypercare 与持续运营](https://docs.lunalight.top/article/fde-handover-hypercare)：移交清单 H1 至 H10 的完成标准与观察期要求。
- [RAID 日志](https://docs.lunalight.top/article/fde-raid-log)：风险、问题与依赖的登记方式，关闭时需要的证据。
- [FDE 与相邻角色的职责边界](https://docs.lunalight.top/article/fde-roles-boundary)：各阶段交接物的输入与接收方。
- [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)：成本估算表的依据。
- [AI 应用事件响应](https://docs.lunalight.top/article/ai-app-incident-response)：运维手册中故障处理与升级路径的依据。

## 参考来源

- [评估概览](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-overview)：评测报告的内容范围。
- [Foundry 可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：监控与告警配置的概念与数据来源。
- [安全事件响应框架](https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response)：运维手册中安全事件处置部分的参考框架。
- [OWASP LLM 应用十大风险](https://genai.owasp.org/llm-top-10/)：威胁模型中风险类别的对照清单。
