---
title: 企业 AI 应用生产就绪检查清单
slug: fde-production-readiness-checklist
category: FDE企业AI落地与交付 > 生产就绪与上线
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: reference-card
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
  - https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search
  - https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response
  - https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/cost-model
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection
  - https://genai.owasp.org/llm-top-10/
read_scope: 仅元数据
---

# 企业 AI 应用生产就绪检查清单

生产就绪检查清单用十四项条目判断 AI 应用能否进入上线评审。每项写明通过标准、需留存的证据和责任角色。检查结果是上线评审的输入。

## 检查清单

| 检查项 | 通过标准 | 证据 | 责任角色 |
| --- | --- | --- | --- |
| 1 身份认证 | 服务与模型调用使用托管标识或 Entra ID 令牌，生产环境不以共享密钥作为唯一认证方式。配置入口见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac) | 服务身份清单；认证配置导出；本地认证禁用记录 | 平台团队 |
| 2 最小权限 | 每个身份只获得所需的角色与资源范围，不使用订阅级或资源组级的宽泛角色 | 权限矩阵（身份、角色、范围、理由）；权限审查记录 | 平台团队、安全负责人 |
| 3 网络隔离 | 模型、检索与存储依赖使用私有连接，出站流量经过统一出口。配置入口见 [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) | 网络拓扑图；私有端点与防火墙规则清单；连通性测试记录 | 平台团队 |
| 4 数据边界 | 明确哪些数据可以进入模型与索引，个人信息和密钥已脱敏或排除，数据驻留要求已确认。规则见 [数据、隐私与内容过滤](https://docs.lunalight.top/article/foundry-data-privacy-filtering) | 数据分类表；数据流图；脱敏规则与授权记录 | 应用负责人、安全负责人 |
| 5 内容安全 | 输入与输出按风险等级配置内容安全策略，放宽或关闭的策略有审批记录。见 [内容安全概览](https://docs.lunalight.top/article/content-safety-overview) | 策略配置导出；风险类评测结果；例外审批记录 | 安全负责人 |
| 6 Prompt 注入防护 | 用户输入与检索内容按不可信数据处理，工具调用前完成参数与权限校验，注入类样本纳入回归集。见 [Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection) | 注入样本测试结果；工具网关校验规则；回归集版本记录 | 应用负责人、安全负责人 |
| 7 上线门禁 | 回归集达到团队定义的门槛，人工复核无未解决的分歧，门禁记录完整。见 [上线门禁](https://docs.lunalight.top/article/eval-release-gates) | 评测报告；门禁记录；人工复核结论 | 评测负责人、应用负责人 |
| 8 配额与限流 | 容量已按峰值估算并预留，限流类错误有明确处理路径，高峰流量有压测记录。见 [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits) | 容量估算表；压测报告；配额申请记录 | 平台团队、应用负责人 |
| 9 重试与熔断 | 重试次数、退避方式与熔断条件由团队定义，重试不会放大限流，降级路径经过演练。见 [处理错误与重试](https://docs.lunalight.top/article/aoai-error-handling-retry) | 重试与熔断配置；故障演练记录 | 应用负责人 |
| 10 日志与告警 | 请求追踪、指标与审计日志已接入，告警有接收人和响应安排，日志字段符合数据边界规则。见 [可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview) | 仪表板导出；告警规则清单；值班表；日志留存规则 | 运维负责人 |
| 11 成本预算 | 项目预算与超限告警已设置，单任务成本有基线，超限动作已定义。估算方法见 [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method) | 预算配置；单任务成本估算表；告警测试记录 | 业务负责人、运维负责人 |
| 12 灾难恢复 | 关键组件的恢复目标与备份范围已定义，恢复步骤经过演练 | 恢复方案；演练记录；索引与配置的备份记录 | 平台团队 |
| 13 回滚方案 | 模型部署、提示词、索引与工具定义均可回退到上一版本，回滚步骤已演练。事件与回滚流程见 [AI 应用事件处置与回滚](https://docs.lunalight.top/article/ai-app-incident-response) | 回滚计划；版本清单；回滚演练记录 | 应用负责人、运维负责人 |
| 14 用户支持 | 支持渠道、工单分级、升级路径与知识库已建立，支持人员完成培训 | 支持流程图；工单分级表；培训记录 | 实施工程师、运维负责人 |

## 使用方式

项目启动时，团队决定每项是必须项还是建议项。下表是本栏目给出的起点，团队可以调整。

| 类别 | 条目 | 未通过时 | 记录要求 |
| --- | --- | --- | --- |
| 必须项 | 身份认证、最小权限、数据边界、内容安全、上线门禁、回滚方案 | 不进入上线结论，修复后重新检查 | 证据链接与责任人 |
| 建议项 | 灾难恢复、重试与熔断、成本预算、用户支持等可在上线后补齐的条目 | 上线评审可以接受，但需要写明风险、接受人、范围和复审日期 | 风险描述、接受人、复审日期 |

证据统一放入证据包。缺失的证据按未通过处理，不以口头说明替代。检查结果在上线评审前完成，评审流程见 [上线评审与 Go/No-Go](https://docs.lunalight.top/article/fde-go-live-review)。风险等级为 R3 及以上的场景，还需对照 [风险治理与生产准入](https://docs.lunalight.top/article/fde-ai-governance-production-gate) 中的审批、审计与回滚要求。

## 限制

- 这份清单是本栏目采用的工作方法，不是行业标准或认证要求。
- 通过标准中的门槛由团队定义，这里不给出数字阈值。
- 产品能力、配额、接口与区域支持以官方页面为准，站内入口见相关页面。
- 清单不替代安全审计、合规认证或法律审查。

## 参考来源

- [Foundry 认证与授权](https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry)：Foundry 的认证与授权概念。
- [Foundry 私有连接配置](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link)：私有连接的配置说明。
- [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：配额与限流的官方说明。
- [Foundry 可观测性概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：Foundry 可观测性概念。
- [Azure AI Search 安全过滤](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search)：安全过滤方法。
- [安全事件响应框架](https://learn.microsoft.com/en-us/azure/well-architected/security/incident-response)：安全事件响应的官方框架。
- [成本模型](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/cost-model)：成本模型的官方说明。
- [生成式 AI 应用评测](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：生成式 AI 应用评测的官方说明。
- [越狱检测](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection)：越狱检测的官方说明。
- [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/)：OWASP 大语言模型应用十大风险。
