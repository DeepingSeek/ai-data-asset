---
title: AI 风险治理与生产准入
slug: fde-ai-governance-production-gate
category: FDE企业AI落地与交付 > 需求发现与场景定义
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: decision
read_scope: 正文已读
volatility: medium
sources:
  - https://www.nist.gov/itl/ai-risk-management-framework
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/
---

本页用于判断一个 AI 场景能否进入生产，以及它当前处于哪个准入状态。风险等级与能力等级分开判断。

## 适用与不适用

**适用：**

- 需要决定某个 Agent 或 AI 应用能否进入生产。
- 需要决定是否扩大 Agent 的工具权限或数据范围。
- 需要为上线评审准备风险等级与准入状态的依据。

**不适用：**

- 只需要了解 AI 系统的能力水平，应查阅 [Agent 等级与能力矩阵](https://docs.lunalight.top/article/fde-agent-capability-levels)。
- 只需要判断场景是否值得做，应使用 [场景筛选与评分](https://docs.lunalight.top/article/fde-use-case-scoring)。

## 权衡：风险先于能力

能力等级高的系统不一定适合生产环境。一个 A5 Agent 不一定比 A2 Agent 更适合上线。风险准入是前置条件，不能被高业务价值抵消。

风险等级依据实际影响、可逆性、数据敏感性和适用法规确定。同一能力等级的 Agent，在不同风险等级下的控制要求不同。

## 风险等级

| 等级 | 场景特征 | 示例 | 基本控制 |
| --- | --- | --- | --- |
| R1 低风险 | 信息生成、只读、易于核验 | 文档摘要、公开资料查询 | 基础权限与输出校验 |
| R2 中风险 | 内部数据处理，有限的业务动作 | 内部报表、工单创建 | 权限隔离、日志、必要的审批 |
| R3 高风险 | 敏感数据，重要的业务写操作 | 合同修改、财务数据更新 | 强审批、测试、审计、回滚 |
| R4 关键风险 | 可能产生重大财务、法律或安全影响 | 资金划转、生产控制、关键权限变更 | 严格限制自治，独立授权，强化监督 |

## 生产准入状态

准入状态是生命周期状态，不代表技术能力高低。

| 状态 | 含义 |
| --- | --- |
| P0 未评估 | 尚未完成风险与能力评估 |
| P1 实验验证 | 仅用于实验验证 |
| P2 受控试点 | 获准在受控范围内使用 |
| P3 生产准入 | 依据场景的测试证据，通过上线评审 |
| P4 持续运营验证 | 生产运行中持续验证效果与风险 |

![图：风险等级 R1 至 R4 决定控制要求，准入状态从 P0 未评估逐级推进到 P4 持续运营验证](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-ai-governance-production-gate-01.png)

报告时使用“主等级 / 风险等级 / 准入状态”的写法。例如 A4 / R3 / P2 表示：具备编排级能力，场景属于高风险，目前只获准在受控试点中使用。

## 治理控制清单

- 身份认证与最小权限
- 数据分类与访问控制
- 工具与 Skill 的授权
- 敏感操作的审批
- 提示注入与恶意输入防护
- 任务与调用审计
- 运行成本与调用限额
- 超时、重试与幂等控制
- 人工接管与紧急停止
- 版本管理、评测与回滚
- 事件响应与责任归属
- 第三方模型、工具和供应商风险

## 选择路径

1. **确定风险等级。** 依据实际影响、可逆性、数据敏感性和适用法规，确定 R1 至 R4。
2. **对照控制清单。** 按风险等级确认每一项控制是否已经落实，未落实的列为上线前的待办。
3. **进入受控试点（P2）。** 先在限定的用户与数据范围内运行，收集测试证据。
4. **申请生产准入（P3）。** 依据场景的测试证据，使用 [生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist) 与上线评审完成判断。
5. **进入持续运营验证（P4）。** 按 [运行指标与 SLO](https://docs.lunalight.top/article/fde-operating-slo) 持续监控效果与风险。

## 相关页面

- [生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)：从 P2 进入 P3 前的检查项。
- [上线评审与 Go/No-Go](https://docs.lunalight.top/article/fde-go-live-review)：上线决定的评审顺序。
- [Agent 上线前的工具权限、人工确认与审计评审](https://docs.lunalight.top/article/fde-agent-prelaunch-review)：Agent 类场景的专项评审。
- [企业 AI 场景筛选：价值、可行性与风险评分](https://docs.lunalight.top/article/fde-use-case-scoring)：场景层面的风险评分。
- [负责任 AI 与内容安全治理](https://docs.lunalight.top/article/responsible-ai-governance)：治理框架与内容安全的基础。

## 限制

R1 至 R4 与 P0 至 P4 是本框架的自定义分类，不是 NIST 或 ISO 的官方等级。ISO/IEC 42001 是组织 AI 管理体系的要求，本页将其作为治理设计的参考，不代表认证结论。准入状态不是合规认证，具体法规下的合规判断以相应机构和法务意见为准。

## 参考来源

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)：覆盖 AI 风险管理框架的定位，以及 Govern、Map、Measure、Manage 四项功能名。治理控制清单的组织层面设计以此为参考。
- [AI adoption（Cloud Adoption Framework）](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/)：覆盖 AI 的治理、安全与管理阶段，包括为 AI 工作负载建立治理、安全与管理标准。
