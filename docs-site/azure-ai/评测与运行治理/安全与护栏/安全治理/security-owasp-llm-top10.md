---
title: OWASP LLM Top 10 对照
slug: security-owasp-llm-top10
category: 评测与运行治理 > 安全与护栏 > 安全治理
type: Post
status: Published
last_synced_at: 2026-11-30
sources:
  - https://genai.owasp.org/llm-top-10/
  - https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-compliance-security
read_scope: 正文已读
content_role: reference-card
volatility: medium
---

# OWASP LLM Top 10 对照

下表按 OWASP 2025 LLM 应用风险清单列出 LLM01 至 LLM10，并给出简短说明与 Azure 控制的本地对照。相关页面见表后的列表。

## 解决的典型问题

- LLM 应用的主要安全风险有哪些，编号分别是什么？见“条目对照”。
- 每条风险在 Azure 中由哪些控制覆盖？见“条目对照”和“相关页面”。
- 完整定义与缓解建议去哪里查？见“限制”。

## 条目对照

| 编号 | 名称 | 简短说明 | 对应控制或设计要点 |
| --- | --- | --- | --- |
| LLM01 | Prompt Injection | 用户提示改变模型行为的漏洞 | Prompt Shields 的用户提示攻击与文档攻击控制；护栏的输入干预点 |
| LLM02 | Sensitive Information Disclosure | 敏感信息泄露，影响模型及其应用 | 护栏的个人身份信息（PII）控制；Microsoft Purview 的数据安全与治理 |
| LLM03 | Supply Chain | LLM 供应链易受多种漏洞影响 | 模型选择与部署；合规页面中的模型类策略，如批准的模型 |
| LLM04 | Data and Model Poisoning | 预训练、微调或嵌入数据被污染 | 未列出专门的 Azure 控制，见“限制” |
| LLM05 | Improper Output Handling | 对模型输出的验证与清理不足 | 护栏的输出干预点与动作；应用侧对输出做校验后再交给下游 |
| LLM06 | Excessive Agency | 基于 LLM 的系统常被授予一定程度的自主权 | 智能体工具盘点与最小权限；工具调用护栏与 Task Adherence |
| LLM07 | System Prompt Leakage | 系统提示词泄露 | 系统指令与外部内容分开传递，不把不可信内容拼接进系统指令 |
| LLM08 | Vector and Embedding Weaknesses | 向量与嵌入相关的漏洞会带来安全风险 | 检索时的权限过滤必须进入查询，不能只写在提示词中 |
| LLM09 | Misinformation | LLM 输出的错误信息，是依赖模型的应用的核心漏洞 | 有据性（Groundedness）评测 |
| LLM10 | Unbounded Consumption | 大语言模型被过度消耗资源的过程 | 配额与速率限制；容量规划 |

## 相关页面

- LLM01：[提示注入](https://docs.lunalight.top/article/security-prompt-injection)、[护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)
- LLM02：[护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)、[安全基线](https://docs.lunalight.top/article/arch-security-baseline)
- LLM03：[选择部署](https://docs.lunalight.top/article/foundry-choose-deployment)
- LLM05：[护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)
- LLM06：[工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection)、[身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac)
- LLM07：[提示注入](https://docs.lunalight.top/article/security-prompt-injection)
- LLM08：[权限过滤](https://docs.lunalight.top/article/search-security-filter)
- LLM09：[评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)、[RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)
- LLM10：[配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)、[不同预算下的部署方案](https://docs.lunalight.top/article/azure-ai-budget-deployment-strategy)
- 同组页面：[负责任 AI 与内容安全治理](https://docs.lunalight.top/article/responsible-ai-governance)

## 限制

- 上表是各条的简短说明，不是官方的完整定义。完整说明、缓解建议与参考资料见 OWASP 官方页。
- 上表固定对应 OWASP 2025 版。后续版本的编号、名称或风险分类可能变化。
- “对应控制或设计要点”列是本页的对照建议，不是 OWASP 的官方映射。控制的覆盖范围以对应页面为准。
- LLM04 未列出专门的 Azure 控制。需要时参考官方清单与数据治理要求。

## 参考来源

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)：十个条目的编号与名称，以及简短说明。
- [Monitor AI governance and compliance in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-compliance-security)：合规页面中的模型类策略与数据安全治理入口。
