---
title: 从 PoC 到生产：Azure AI 解决方案的工程化差距
slug: fde-poc-to-production-gap
category: FDE企业AI落地与交付 > 生产就绪与上线
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: architecture-playbook
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search
  - https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
read_scope: 仅元数据
---

# 从 PoC 到生产：Azure AI 解决方案的工程化差距

PoC 证明的是一条链路能在样本数据上给出可用答案。进入生产后，同一条链路要在真实身份、真实流量和明确的责任边界下保持可控。从 PoC 进入生产，需要逐项确认九项工程差距：身份与按用户授权、网络隔离与出口、配额与限流及降级、上线门禁、监控与告警、成本预算、环境隔离与发布、版本管理与回滚、用户支持与运维交接。每一项都要在上线评审前有明确结论和负责人。

## 边界

PoC 与生产的差别主要在边界上，下表六个维度都会变化。

| 维度 | PoC 通常的边界 | 生产要求的边界 |
| --- | --- | --- |
| 用户 | 项目组成员或少量测试用户，可能共用账号或密钥 | 真实业务用户，按角色与数据范围授权 |
| 数据 | 样本文档，多为公开或已整理的文件 | 真实业务数据，含个人信息、权限差异和历史版本 |
| 流量 | 偶发调用，超出容量时由人工重试 | 持续流量与业务高峰，需要限流、降级与容量预留 |
| 变更 | 提示词和代码随时修改，没有版本记录 | 每次变更有版本、评测回归和回滚路径 |
| 责任 | 项目组对演示结果负责 | 应用、平台、安全、运维各自对可用性、合规和结果负责 |
| 排查 | 开发者直接查看控制台或本地日志 | 需要追踪、告警、审计留痕和事件响应 |

单个产品的配置步骤不在这里重复。身份与网络的配置入口见 [身份与 RBAC](../../Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-identity-rbac.md)、[网络隔离](../../Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-network-isolation.md) 和 [Azure OpenAI 资源的身份与网络](../../Microsoft%20Foundry%20与模型开发/身份、网络与访问/aoai-identity-network.md)。

## 数据流

生产环境中，一次请求要经过更多组件，每一跳都要保留身份、版本和追踪标识。一次请求的典型路径如下。

![图：生产环境中一次请求经过入口身份、检索权限过滤、模型部署、工具网关的数据流，并标出追踪写入与降级路径（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-poc-to-production-gap-01.png)

1. 用户从业务入口发起请求。入口层完成登录，把用户身份令牌随请求传给应用后端，而不是只传一个应用级密钥。
2. 应用后端检查输入的长度、格式和风险特征，然后决定走问答、检索还是工具调用路径。用户输入与检索内容都按不可信数据处理。
3. 检索层使用用户身份或权限过滤条件查询 Azure AI Search，结果应只包含该用户有权读取的内容，并带有来源标识。具体过滤方式以官方页面为准。
4. 应用把提示词、检索片段和会话历史发送到模型部署。输入与输出经过内容安全与护栏策略检查。
5. 模型请求调用业务系统时，请求先进入工具网关。网关校验参数、用户权限、幂等标识和超时，只有通过校验的调用才发送到业务 API。
6. 应用返回答案和引用来源，或返回拒答、转人工的结果。
7. 每一步的追踪标识、模型部署版本、索引版本、提示词版本和工具调用结果写入追踪与日志。含个人信息的字段按数据边界规则脱敏后保存，并设定留存期限。
8. 任一下游失败时，应用走预先定义的降级路径，例如返回缓存结果、提示用户稍后重试或转人工处理，并把失败计入告警指标。

任何一跳缺失身份或版本信息，故障排查时都无法判断问题出在数据、索引、模型还是工具。

## 关键决策

每项差距对应一个需要在上线前定下的决策。第二列说明 PoC 通常不包含该项的原因。

| 差距 | PoC 通常为什么不包含 | 需要定下的决策 | 决策负责角色 |
| --- | --- | --- | --- |
| 身份与按用户授权 | 共享密钥或开发者账号能快速联通，用户身份不需要透传到检索和工具 | 下游调用使用托管标识、用户令牌还是两者组合；检索与工具是否按用户权限过滤 | 安全负责人、应用负责人 |
| 网络隔离与出口 | 演示阶段在公网端点上验证，网络规则多为放开 | 私有连接的范围；出站流量是否经过统一出口；本地密钥认证是否禁用 | 平台团队、安全负责人 |
| 配额、限流与降级 | 调用量小，偶发限流由人工重试掩盖 | 高峰容量如何预留；限流类错误触发哪种降级路径；重试是否会放大流量 | 平台团队、应用负责人 |
| 上线门禁 | 样本用于展示，结论依赖现场观感 | 回归集由谁维护；门槛由团队定义并记入门禁记录；哪些变更必须重跑回归 | 评测负责人、应用负责人 |
| 监控与告警 | 出问题时开发者直接查看日志 | 哪些指标进入告警（错误、延迟、拒答、成本）；告警接收人与值班安排；阈值由团队定义 | 运维负责人 |
| 成本预算 | 费用由试用额度或少量调用承担，没有按单任务核算 | 项目预算与告警的设置方式；单任务成本的基线；超限时的动作 | 业务负责人、运维负责人 |
| 环境隔离与发布 | 开发与测试在同一环境反复修改，配置直接替换 | 开发、测试、预生产、生产的隔离方式；发布是否灰度；配置与密钥如何分环境管理 | 平台团队、应用负责人 |
| 版本管理与回滚 | 没有版本概念，提示词或索引变更后无法还原 | 模型部署、提示词、索引、工具定义与评测集的版本如何对应；回滚的触发条件和执行人 | 应用负责人、平台团队 |
| 用户支持与运维交接 | 支持对象是项目组，问题直接找开发者 | 支持渠道与工单分级；升级路径；知识库、运维手册和交接清单由谁接收 | 实施工程师、运维负责人 |

门禁的通过标准见 [上线门禁](../../评测与运行治理/应用与智能体评测/eval-release-gates.md)。样本集的来源与脱敏要求见 [评测数据集准备](../../评测与运行治理/应用与智能体评测/eval-dataset-preparation.md)。

## 失败模式

PoC 进入生产时可能出现五种失败模式。

| 失败模式 | 典型表现 | 早期信号 | 对应差距 |
| --- | --- | --- | --- |
| 共享密钥扩散 | 应用使用一个高权限密钥访问全部数据，检索结果包含用户无权读取的片段 | 审计日志无法区分用户；权限测试中出现越权样本 | 身份与按用户授权 |
| 高峰限流后整体不可用 | 业务高峰时大量请求同时失败，重试放大流量，其他功能一并变慢 | 限流类错误比例上升；重试次数异常增长 | 配额、限流与降级 |
| 回归被忽略 | 提示词或索引小改后答案质量下降，没有回归集，用户投诉后才发现 | 同类问题的反馈增加；没有版本对照的评测记录 | 上线门禁、版本管理 |
| 告警无人接收 | 告警发到项目组群，无人值班响应；成本在月末才被发现 | 告警发送记录与处理记录对不上；费用曲线突然上升 | 监控与告警、成本预算 |
| 生产直接改配置 | 测试时直接修改生产的部署或索引，问题出现后无法还原，回滚只能靠记忆 | 生产配置与版本清单不一致；变更没有记录 | 环境隔离与发布、版本管理与回滚 |

失败后的处置流程见 [AI 应用事件处置与回滚](../../评测与运行治理/上线与事件处置/ai-app-incident-response.md)。

## 限制

- 本栏目的阶段与角色划分是本栏目采用的工作方法，不是行业标准。团队可以按自身组织结构调整负责角色。
- 这里只列工程差距与决策点，不给出阈值与容量数字。阈值由团队按业务定义，并记入门禁记录。
- 认证方式、网络配置、配额与限流、监控接入等产品细节以官方页面为准，站内入口见相关页面。
- 合规认证、法律审查与采购流程不属于这套工程差距的范围。

## 相关页面

- [上线门禁](../../评测与运行治理/应用与智能体评测/eval-release-gates.md)：五道上线门禁的顺序与通过标准。
- [身份与 RBAC](../../Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-identity-rbac.md)：角色授权与认证方式的配置入口。
- [网络隔离](../../Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-network-isolation.md)：私有连接与网络边界的配置入口。
- [配额与速率限制](../../Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-quotas-rate-limits.md)：配额与限流的概念与管理入口。
- [处理错误与重试](../../Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-error-handling-retry.md)：限流类错误的处理方式。
- [安全过滤（Security filter）](../../RAG%20与知识工程/Azure%20AI%20Search/权限与网络/search-security-filter.md)：检索结果按权限过滤的方法。
- [可观测性概览](../../评测与运行治理/追踪与监控/foundry-observability-overview.md)：追踪、指标与日志的整体结构。
- [成本估算方法](../../架构与选型/成本与容量/cost-estimation-method.md)：单任务成本与预算的估算方法。
- [Landing zone 与 CAF](../../架构与选型/Landing%20Zone%20与区域/arch-landing-zone-caf.md)：环境划分与治理基线。
- [Prompt Injection 与防护](../../智能体工程/可靠性与安全边界/security-prompt-injection.md)：不可信输入的防护思路。
- [AI 应用事件处置与回滚](../../评测与运行治理/上线与事件处置/ai-app-incident-response.md)：事件分级与回滚处理流程。

## 参考来源

- [Foundry 认证与授权](https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry)：Foundry 的认证与授权概念。
- [Foundry 私有连接配置](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link)：私有连接的配置说明。
- [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：配额与限流的官方说明。
- [Foundry 可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：追踪、指标与日志的概念说明。
- [Azure AI Search 安全过滤](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search)：检索结果按权限过滤的方法。
- [安全事件响应框架](https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response)：安全事件响应的官方框架。
- [生成式 AI 应用评测](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：生成式 AI 应用评测的官方说明。
