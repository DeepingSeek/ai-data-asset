---
title: 安全基线
slug: arch-security-baseline
category: 评测与运行治理 > 安全与护栏 > 安全治理
type: Post
status: Published
last_synced_at: 2026-12-10
sources:
  - https://learn.microsoft.com/en-us/azure/well-architected/security/
  - https://learn.microsoft.com/en-us/azure/well-architected/security/establish-baseline
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
read_scope: 正文已读
content_role: architecture-playbook
volatility: high
---

# 安全基线

安全基线是组织对工作负载的最低安全要求文档，规定必须具备的控制项、流程与责任。本页是 Well-Architected Framework 安全支柱中基线要素的速查表，并列出参考架构中 AI 工作负载的控制项。身份、网络与 Azure Policy 相关的具体控制见对应的架构页与 Foundry 页。

## 解决的典型问题

- 安全基线应该覆盖哪些类别？见“基线的组成”。
- 基线如何落到 AI 工作负载的具体控制项？见“AI 工作负载的对应控制项”。
- 基线怎样避免只停留在文档中？见“失败模式”。

## 基线的组成

| 类别 | 应包含的内容 |
| --- | --- |
| 监管合规 | 按行业与地域要求评估工作负载；用 Microsoft Defender for Cloud 的监管合规面板发现不合规项 |
| 架构组件 | 网络、身份、计算、数据的技术控制；参考平台基线并补齐缺失项。Azure Policy 与区域控制见 [Landing Zone 与 CAF](https://docs.lunalight.top/article/arch-landing-zone-caf)，身份与访问见 [身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac)，网络见 [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) |
| 开发流程 | 系统分级、允许使用的资源类型、资源跟踪、策略强制；威胁建模、静态检查、漏洞扫描的频率 |
| 运维 | 威胁检测与告警、事件响应流程、备份与恢复计划、数据泄露预案 |
| 培训 | 基础安全培训与角色培训，演练参与情况纳入基线 |

## 安全支柱的设计原则

| 原则（页面名称） | 含义 |
| --- | --- |
| Plan your security readiness | 规划安全就绪度 |
| Design to protect confidentiality | 设计上保护机密性 |
| Design to protect integrity | 设计上保护完整性 |
| Design to protect availability | 设计上保护可用性 |
| Sustain and evolve your security posture | 持续维护并演进安全态势 |

## 制定基线的步骤

| 步骤 | 产出 |
| --- | --- |
| 资产清单 | 资产、责任人、安全目标与分级 |
| 风险评估 | 每类资产的风险与优先级 |
| 合规要求 | 法规与行业标准映射到资产 |
| 配置标准 | 每类资产的安全配置，尽量模板化、自动化 |
| 访问控制与认证 | 角色分配与认证要求，从最小权限起步；Foundry 中的角色见[身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac) |
| 补丁管理 | 各资源类型的版本与补丁节奏 |
| 文档与沟通 | 配置、策略、流程文档，并通知相关方 |
| 执行与问责 | 不合规的处理机制与责任人 |
| 持续监控 | 通过可观测性评估基线效果并迭代 |

参考框架包括 Microsoft cloud security benchmark（MCSB）、CIS Azure Foundations Benchmark 与 NIST Cybersecurity Framework。这些框架是起点，基线还需叠加业务要求与风险。

![来源：Architecture strategies for establishing a security baseline](https://learn.microsoft.com/en-us/azure/well-architected/security/images/baseline/security-baseline.svg)

## AI 工作负载的对应控制项

以下控制项取自 Baseline Microsoft Foundry Chat 参考架构的安全章节，可作为基线条目的示例。它们是参考架构的做法，不是对所有场景的强制要求。

| 控制项 | 参考架构中的做法 | 细节 |
| --- | --- | --- |
| 身份与访问 | 托管标识按资源与项目拆分；连接尽量项目级并优先使用 Entra ID；最小权限角色，高风险工具调用要求审批 | [身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac) |
| 内容安全 | 为每个模型部署绑定内容过滤策略（护栏），自定义策略以代码管理 | [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)；[内容安全概览](https://docs.lunalight.top/article/content-safety-overview) |
| 会话归属校验 | 应用每次请求都校验会话归属，不信任客户端传入的会话 ID | 应用层控制，本页不展开 |
| Azure Policy | 禁用本地认证，要求私有端点与 NSG，要求客户管理密钥，限制区域与资源类型 | [Landing Zone 与 CAF](https://docs.lunalight.top/article/arch-landing-zone-caf) |
| 网络隔离 | 私有端点与出站控制 | [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) |
| Microsoft Purview | 可选；提供审计与敏感数据分类。应用层 DLP 拦截需另配 Purview Policy Middleware | 见参考架构的 Microsoft Purview 说明 |
| WAF 调优 | 对聊天正文字段做排除，不整体关闭规则 | 应用网关层控制 |
| ![DDoS Protection](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/networking/10072-icon-service-DDoS-Protection-Plans.svg) DDoS 防护 | 建议在 Application Gateway 公网 IP 上启用 | 网络层控制 |

![图：AI 工作负载的参考架构控制项，包括身份与访问、内容安全、会话归属校验、Azure Policy、网络隔离、Microsoft Purview、WAF 与 DDoS 防护](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/arch-security-baseline-01.png)

## 失败模式

下表归纳 WAF「建立安全基线」页面的建议，便于检查基线是否完整。

| 失败模式 | 触发条件 | 应对 |
| --- | --- | --- |
| 基线临时拼凑 | 基线未经业务与技术负责人形成共识，在项目中途才编写 | 在架构设计开始前发布基线，把它作为设计的要求 |
| 基线只有技术控制 | 只列出网络、身份等技术控制，缺少运维、事件响应、备份与培训 | 基线同时覆盖运维流程、备份恢复计划、数据泄露预案与角色培训 |
| 基线只存在于文档 | 没有护栏，合规依赖人工遵守 | 尽量把基线写成策略即代码，用 Azure Policy 或内置计划强制执行 |
| 基线与架构脱节 | 架构变化后基线没有同步，控制项逐渐失效 | 定期把现有设计与基线对照，基线变更须走正式变更流程 |
| 基线未公开 | 团队不了解安全期望，控制项在实施中被遗漏 | 在组织内广泛发布基线，并定期检查是否出现偏离 |

## 相关页面

- Foundry 安全基线参考架构：[Baseline Microsoft Foundry Chat](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)
- 负责任 AI 与内容安全治理：[负责任 AI 与内容安全治理](https://docs.lunalight.top/article/responsible-ai-governance)
- 风险清单与 Azure 控制映射：[OWASP LLM Top 10 对照](https://docs.lunalight.top/article/security-owasp-llm-top10)

## 限制

- 合规项编号、评分阈值与基准条目见 [Microsoft cloud security benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/) 与 Defender for Cloud 的官方页面。
- Azure Policy 内置计划的版本与覆盖范围，见 [Azure Policy 内置策略定义](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)。
- 上表的 AI 控制项是参考架构的做法，不代表对所有场景的强制要求。

## 参考来源

- [安全支柱概述](https://learn.microsoft.com/en-us/azure/well-architected/security/)：安全支柱的原则与结构。
- [建立安全基线](https://learn.microsoft.com/en-us/azure/well-architected/security/establish-baseline)：基线的组成与制定步骤。
- [Baseline Microsoft Foundry Chat 参考架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：AI 工作负载的安全控制项。
