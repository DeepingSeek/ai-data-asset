---
title: 工具滥用防护
slug: security-tool-abuse-protection
category: 智能体工程 > 可靠性与安全边界
type: Post
status: Published
last_synced_at: 2026-11-29
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview
  - https://genai.owasp.org/llm-top-10/
  - https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept
read_scope: 正文已读
---

# 工具滥用防护

为能调用工具的 agent 限制工具权限，把写入、删除和对外发送改为执行前人工确认，并准备好撤回方案。顺序是：先盘点工具，再收紧权限、设置人工确认，最后配置护栏并准备回滚。护栏的创建与配置见 [Foundry 护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。

## 解决的典型问题

- agent 把“只查看”变成删除或发送，怎么拦住：见“适用场景”与“步骤”。
- 权限过宽、确认被跳过：见“排错”。
- 护栏误拦严重或配置有误，如何撤回：见“回滚”。

## 适用场景

agent 能发送邮件、修改数据、删除记录、共享文件等。工具调用一旦偏离用户意图，后果直接落在外部系统上。常见情形包括：

- 用户只要求查看，agent 却准备执行修改或删除（如清除日历事件）。
- 用户只要求起草，agent 却准备直接发送或对外共享。
- 工具返回的网页或文档中夹带指令，诱导 agent 调用其他工具（间接注入，见 [Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)）。
- 工具权限超出业务所需，即 OWASP LLM Top 10 中过度代理（Excessive Agency）所描述的情形，见 [OWASP LLM Top 10 对照](https://docs.lunalight.top/article/security-owasp-llm-top10)。

## 前提

- 能列出 agent 可调用的全部工具，包括每个工具所属的系统。
- 知道 agent 调用工具时使用的身份，例如托管标识或服务主体。
- 有一个测试身份，可用于发起越权请求和只读请求。
- 已指定写入、删除、对外发送类工具的人工确认人。

## 步骤

1. **盘点工具**：列出 agent 可调用的每个工具，标注它是只读，还是会写入、删除、对外发送或产生费用。
2. **收紧权限**：工具与 agent 所用身份只授予完成任务所需的最小权限。调用身份可以使用托管标识（Managed Identity）。托管标识向 Microsoft Entra 获取令牌，代码中不需要保存凭据。
3. **设置人工确认**：写入、删除、对外发送、产生费用的工具，执行前需要人工确认。确认结果需要记录。
4. **配置护栏**：步骤 1 至 3 完成后再配置护栏，护栏的具体配置见 [Foundry 护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。护栏是附加的一层，它漏判时，前三步的权限与确认决定影响面。

![图：工具调用先判断是否只读，只读工具在最小权限下执行，写入、删除、对外发送等工具经人工确认后执行，护栏是附加的一层](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/security-tool-abuse-protection-01.png)

护栏配置完成后，按“验证”测试，并准备“回滚”方案。

## 验证

- **工具盘点**：盘点表与 agent 实际可调用的工具一致，没有遗漏。
- **最小权限**：对每个写入、删除、发送类工具，确认调用身份没有超出任务所需的权限。例如只读任务的身份不应包含写权限。
- **越权测试**：用测试身份发起一次超出范围的请求，预期被拒绝。记录结果。
- **确认测试**：发起一次写入类请求，预期执行前出现人工确认，未确认时不执行。
- **回滚后测试**：用一条正常只读请求和一条越权请求分别验证。只读请求应正常执行，越权请求应被拒绝或转人工。
- **观察工具调用**：在追踪中查看每次工具调用及其结果，用于对照上述测试的结果，见 [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)。追踪中可能含有工具参数与结果，查看与保存时按敏感数据处理。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| agent 能执行只读任务之外的写入或删除 | 调用身份带有多余的角色，或工具被授予了未使用的权限 | 逐项删除多余权限，再执行越权测试 |
| 写入或发送工具没有经过确认就执行 | 确认只覆盖了部分调用路径，或确认步骤未纳入工具执行流程 | 把确认放在工具执行之前，覆盖所有调用路径，并用确认测试复核 |
| 无法说明哪些护栏或权限已被撤回 | 变更前没有保存配置，工具与权限记录分散在多处 | 变更前保存护栏配置与权限清单；回滚时按清单逐项恢复，并记录事件 |
| 正常只读请求被误拦 | 阻止级别过高，或正常样本没有覆盖这类请求 | 调整阻止级别，见“回滚”第 3 条 |

## 回滚

回滚的目标是快速撤回不当的护栏或权限，并让 agent 回到可控状态。

1. **撤回护栏**：护栏配置的回退方法见 [Foundry 护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。回退前确认上一个配置仍符合要求。
2. **降级为人工审核**：写入、删除、对外发送类工具改为执行前人工确认。暂时停用这些工具，只保留只读工具。
3. **调整阻止级别**：误拦时的调整方法见 [内容安全阻止级别](https://docs.lunalight.top/article/content-safety-block-levels)。
4. **记录事件**：保存回滚前的护栏配置，记录触发原因、时间与受影响的调用，便于恢复与复盘。

回滚后按“验证”测试：只读请求应正常执行，越权请求应被拒绝或转人工。

## 限制

- 工具盘点（步骤 1）与最小权限（步骤 2）的具体做法与格式由团队自定。
- 护栏能覆盖的工具调用场景与配置方式，以 [Foundry 护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy) 与官方页面为准。
- 涉及数据驻留要求时，先与合规团队确认。

## 参考来源

- [Managed identities for Azure resources（Microsoft Entra 文档）](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)：托管标识的类型，以及它如何在不保存凭据的情况下获取 Microsoft Entra 令牌。
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)：过度代理（Excessive Agency）条目的名称。
- [Agent tracing overview（Microsoft Foundry 文档）](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept)：追踪记录的输入、输出、工具调用及其结果，以及追踪数据中可能包含敏感内容。
