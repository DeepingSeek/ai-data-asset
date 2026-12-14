---
title: 企业 AI 参考架构
slug: arch-enterprise-ai-reference
category: 架构与选型 > 企业参考架构
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/azure/well-architected/security/
  - https://learn.microsoft.com/en-us/azure/well-architected/pillars
  - https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
read_scope: 正文已读
---

# 企业 AI 参考架构

企业内部 AI 应用的基线由身份、网络、治理与区域四类边界决定。组件职责见 [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant) 的组件表，Foundry 身份与网络的配置步骤见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac) 与 [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)。

## 解决的典型问题

- 上线前如何确定身份、网络、治理与区域边界？见“四类边界”。
- 智能体形态、会话管理与应用托管如何取舍？见“关键决策与权衡”。
- 上线评审需要检查哪些风险？见“失败模式”与“上线评审”。

生产部署前，先确定权限、网络出口、审计和成本基线。

Azure Architecture Center 的 Baseline Microsoft Foundry Chat 参考架构面向通过私有端点隔离服务、单区域内跨可用区的企业聊天场景，其他场景需单独评估。

## 典型条件

适用于需要企业身份、私有网络和审计的内部 AI 聊天或知识应用；Foundry 项目功能与 Agent API 使用私有端点。

不适用于：

- 需要多区域容灾的应用；本参考架构不覆盖多区域部署。
- 个人试用的单点原型。

Foundry 门户网站可从公网访问，但项目功能依赖私有网络。生产环境应限制门户项目访问，并验证内置网页搜索等工具的出站路径。

## 四类边界

边界围绕身份、网络、治理与区域设置：

- **身份**：服务间使用托管标识，按资源与项目拆分。同一项目中的 prompt agent 共用托管标识；Hosted agent 使用独立的 Entra 智能体身份。Foundry Agent Service 不校验会话归属，应用须在每次请求中确认用户拥有该会话。配置见 [身份与 RBAC](https://docs.lunalight.top/article/foundry-identity-rbac)。
- **网络**：互联网入口经带 WAF 的应用网关；Foundry 项目功能、Agent API 与数据存储通过私有终结点访问。内置网页搜索工具可能绕过 Agent 出站子网，外呼路径需单独验证。出站规则见 [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation) 与 [Agent 出站网络与防火墙](https://docs.lunalight.top/article/foundry-agent-network)。
- **治理**：每个模型部署绑定内容过滤策略，模型版本固定。控制项清单见 [安全基线](https://docs.lunalight.top/article/arch-security-baseline)。
- **区域**：单区域内使用可用区，不是多区域方案。部署类型的数据处理范围见 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。

![图：两条外呼路径，内置网页搜索的出站路径需逐项验证](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/arch-enterprise-ai-reference-01.png)

## 责任划分

下表列出平台提供的能力，以及需要客户完成的工作。上线评审前逐项确认归属，没有明确归属的项目不能进入生产。

| 领域 | 平台提供 | 客户需要完成 |
| --- | --- | --- |
| 网络 | 私有终结点、![Application Gateway](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/networking/10076-icon-service-Application-Gateways.svg) 应用网关与 WAF、![Azure Firewall](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/networking/10084-icon-service-Firewalls.svg) Azure Firewall 等组件 | 配置出口规则；逐个验证内置工具的出站路径；限制生产环境的门户项目访问 |
| 身份 | 服务间的托管标识；Hosted agent 的 Entra 智能体身份 | 按资源与项目拆分身份；应用在每次请求中确认用户拥有该会话 |
| 会话与数据 | 服务托管会话时，由服务保存会话 | 选择会话管理方式；为会话库开启连续备份并验证时间点还原；定义保留期限 |
| 检索 | ![Azure AI Search](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/search.svg) Azure AI Search 托管索引与检索 | 按数据源重建索引；把权限字段写到每个块上；维护切块规则 |
| 治理 | 内容过滤策略可绑定到模型部署 | 配置过滤策略；固定模型版本；保留回滚步骤 |
| 运维 | ![Azure Monitor](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/monitor/00001-icon-service-Monitor.svg) 追踪与监控 | 设置告警并对应处置动作；定期清理过期智能体与会话 |

## 请求与状态流

1. 用户请求经过应用网关和 WAF 后到达 Web 应用。
2. Web 应用通过 Microsoft Agent Framework 调用智能体，并以托管标识访问私有 Responses 端点。
3. 智能体经私有端点访问 Azure AI Search 等内部工具；外部工具通过 Azure Firewall。内置网页搜索的出站路径需单独验证。
4. Cosmos DB 保存会话消息和工具调用条目；追踪由 Foundry 或 Azure Monitor / Application Insights 记录。

![来源：Baseline Microsoft Foundry Chat Reference Architecture](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/_images/baseline-microsoft-foundry.svg)

## 关键决策与权衡

选择托管组件时，还要确定智能体形态、会话管理和应用托管方式。

| 维度 | 选项 | 取舍 |
| --- | --- | --- |
| 智能体形态 | Prompt agent（声明式，较简单）或 Hosted agent（容器化，可自定义编排） | Hosted agent 有独立的 Entra 智能体身份，但要承担容器构建与维护 |
| 会话管理 | 服务托管或客户端托管 | 服务托管连续性较好；客户端托管可零保留，但耐久性与治理由团队承担 |
| 智能体数量 | 单智能体或多智能体 | 多智能体隔离与专业化更好，但协调更复杂，延迟增加 |
| 应用托管 | App Service，或 Container Apps / AKS | 后两者适合更复杂的伸缩或网络需求 |

## 成本驱动因素

参考架构的估算把 Cosmos DB、Azure AI Search 和 DDoS 防护列为高成本组件。实际成本还受 App Service、Application Gateway、防火墙、模型调用和工作负载规模影响。

- 模型消耗按用量或预先分配的容量计费。
- 其他项包括 Cosmos DB 的吞吐分配、Azure AI Search 副本、Azure Firewall 层级、跨区域带宽，以及未清理的智能体与会话。

估算方法见 [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)，容量与预算核对见 [不同预算下的部署方案](https://docs.lunalight.top/article/azure-ai-budget-deployment-strategy)。

## 参考实现

- 创建智能体的步骤见 [创建 prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)。
- 安全控制的落地顺序见 [安全基线](https://docs.lunalight.top/article/arch-security-baseline)。
- 可对照的样例仓库见 [开源项目索引](https://docs.lunalight.top/article/samples-open-source-index)。

## 失败模式

上线前应评估以下风险及控制措施。

| 风险 | 触发条件 | 控制 |
| --- | --- | --- |
| 区域故障导致整体中断 | 架构为单区域内跨可用区的方案，没有多区域复制或区域故障转移 | 按可用性要求评估替代设计，区域范围见 [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。模型部署不支持熔断等高级负载均衡与故障转移，参考架构示例用 Azure API Management 构建自定义网关 |
| 灾难恢复只能靠重建 | Foundry Agent Service 没有内置灾难恢复，不提供复制、备份或时间点还原 | 会话库开启连续备份并按时间点还原，保留期限以[参考架构原文](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)为准。智能体定义即代码，检索索引从数据源重建 |
| 出口策略被绕过 | 内置网页搜索工具不经过智能体出口子网 | 逐个测试内置工具的出口路径，不对智能体流量做 TLS 检查 |
| WAF 误报 | 聊天内容触发 WAF 规则 | 按消息正文字段做排除，不关闭规则 |
| 门户访问超出用户权限 | 门户中的项目功能可能通过服务身份访问，暴露超出用户 RBAC 的数据 | 限制生产环境中的门户项目访问，通过基础设施即代码部署；把项目创建视为特权操作 |
| 项目内智能体共享身份 | 同一项目的所有智能体共用一个托管标识 | 按不同访问模式拆分项目 |
| 成本不可预测 | 工具调用的非确定性使用量难以预测 | 只连接多数请求需要的工具；设置输出 token 上限；定期清理过期智能体与会话 |
| 模型自动升级导致行为变化 | 模型版本未固定 | 固定模型版本；回滚时把版本选择器指回旧版本 |

## 上线评审

按可靠性、安全、成本、卓越运营和性能效率五个支柱检查以下项目；未通过项纳入风险清单或设计整改。

**可靠性**

- 目标可用性是否允许单区域中断？若不允许，是否已评估失败模式第一行的替代方案？
- 会话库、智能体定义与检索索引各自的恢复方式与恢复时间是否写明，并做过恢复演练？
- 检索服务的副本数与可用区分布是否与参考架构的设置一致？

**安全**

- 安全控制项见 [安全基线](https://docs.lunalight.top/article/arch-security-baseline)。本参考架构还要求限制生产环境门户项目访问，并逐项验证内置工具的出口路径。

**成本**

- 成本模型是否包含 Cosmos DB、Azure AI Search、DDoS 防护与监控？（方法见[成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)）
- 工具数量是否只保留多数请求需要的？输出 token 是否设置上限？
- 过期智能体与会话是否有定期清理？

**卓越运营**

- 智能体定义是否即代码管理，并纳入部署流水线？
- 模型版本是否固定，回滚步骤是否写入运行手册？
- 告警是否能直接对应处置动作？（可观测性见[可观测性概览](https://docs.lunalight.top/article/foundry-observability-overview)）

**性能效率**

- 模型配额是否按峰值 RPM 与 TPM 核对？（方法见[不同预算下的部署方案](https://docs.lunalight.top/article/azure-ai-budget-deployment-strategy)）
- 检索延迟是否有目标值，并在发布前测量？

## 限制

- 参考架构只覆盖单区域部署；其他可用性目标需另行设计。
- 模型推理的数据处理范围取决于部署类型，见[部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)。
- 配额与区域可用性以[配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)及各服务的官方页面为准。

## 参考来源

- [Baseline Microsoft Foundry Chat 参考架构](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/baseline-microsoft-foundry-chat)：组件、请求路径、网络与身份、会话存储、成本项与各项取舍。
- [安全支柱概述](https://learn.microsoft.com/en-us/azure/well-architected/security/)：安全原则，可与参考架构的安全控制配合阅读。
- [五个支柱概述](https://learn.microsoft.com/en-us/azure/well-architected/pillars)：评审检查的分类依据。
- [Azure OpenAI 配额与限制](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)：模型部署的配额与限制说明，限制节引用此页。
