---
title: 上线后问题分流与升级：权限、许可、数据、连接器与事件
slug: m365-support-triage
category: Microsoft 365 Copilot 与企业智能体 > 部署、采用与价值衡量
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/security-microsoft-copilot
  - https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options
  - https://learn.microsoft.com/en-us/copilot/implement/copilot-service-diagnostic-tool
  - https://learn.microsoft.com/en-us/purview/ai-m365-copilot
---

# 上线后问题分流与升级：权限、许可、数据、连接器与事件

用户反馈 Copilot“答得不对”时，支持人员按权限、许可、数据、连接器、产品问题的顺序逐层排查，每层确认后再进入下一层。Agent 事件的处置见相关页面。读者是负责上线后一线分流的支持人员、Copilot 管理员和 Agent 责任人。

## 解决的典型问题

- 用户说“答得不对”时先查哪一层：见“前提”下的“排查层级”。
- 普通工单何时升级为 Agent 事件：见“升级为 Agent 事件的条件”。
- 转派或升级前要留存哪些信息：见“需要收集的信息”。

## 前提

- **管理角色**：诊断工具需要 AI Administrator（AI 管理员）权限。Copilot 安全仪表板的查看需要 Global Reader（全局阅读者），修改需要 AI Administrator。
- **审计角色**：在 Microsoft Purview（微软的数据安全与合规平台）中查看提示词与回复详情，需要是 Content Explorer Content Viewer 角色组（用于查看内容详情）的成员。
- **用户信息**：用户的 UPN（user principal name，用户主体名称）、问题发生的时间，以及使用的应用。
- **服务计划**：许可包中可单独分配给用户的功能项。诊断工具以用户为输入，列出该用户已分配的 Copilot 服务计划。
- **分工**：支持人员负责分流与升级，Agent 事件的处置步骤见 [Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident)。

### 排查层级

上一层未排除时，不进入下一层。过度共享（oversharing）指用户能访问的内容超出业务需要。敏感度标签用于给文件标记保护等级。

| 层级 | 检查什么 | 依据 |
|---|---|---|
| 1 权限 | 用户能否直接打开回复引用的文件 | Microsoft Copilot 只访问用户有权限访问的数据 |
| 2 许可 | 账号是否分配了 Copilot 许可及所需服务计划 | 许可需在管理中心分配 |
| 3 数据 | 是否过度共享，是否限制了发现，标签的使用权限是否足够 | 过度共享可能影响 Copilot 结果 |
| 4 连接器 | 连接器相关服务计划是否已分配，策略是否阻断访问路径 | 诊断工具列出服务计划 |
| 5 产品问题 | 前四层排除后，同一账号与条件下仍能复现 | 前四层均已排除 |

![上线后问题分流的五层排查流程：权限、许可、数据、连接器、产品问题依次检查，排除则进入下一层，确认则在本层处理](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-support-triage-01.png)

## 操作步骤

1. **记录反馈**：保存用户的原话、UPN、发生时间，以及使用的应用（如 Microsoft Copilot 应用、Teams 或 Office 应用）。
2. **权限层**：请用户直接打开回复中引用的文件。打不开的，归为权限问题，转给站点或文件的负责人处理授权。
3. **许可层**：管理员在 Microsoft 365 管理中心的 Support > Help and support 中输入 copilot missing，或直接打开诊断工具，输入用户的邮箱或 UPN。
4. **补齐许可**：若缺少对应服务计划，确认许可是否包含该功能，再为用户分配缺失的计划。
5. **数据层**：在 Microsoft 365 管理中心的 Copilot > Overview > Security 中查看安全仪表板，确认是否存在过度共享。检查引用的文件是否带有敏感度标签，并确认所在站点是否启用了 Restricted Content Discovery（站点级设置，限制内容在组织搜索与 Copilot 结果中被发现，但不改变现有权限）。该设置不支持 OneDrive 站点。
6. **连接器层**：确认连接器相关的服务计划已分配，例如 Copilot Studio、Graph connectors、Power Platform connectors。连接器本身的配置与权限转给对应负责人。
7. **产品层**：各层排查都确认后，用同一账号和同一问题复现。仍能复现的，记录复现步骤，升级为产品问题。
8. **升级**：命中“升级为 Agent 事件的条件”中的任一条件时，同时转入 Agent 事件处置。

## 验证

- 用户重新提交同一问题，能打开回复引用的文件，诊断工具也列出了所需的服务计划。
- 在 Purview 门户的 Audit 中检索这次交互，或在 Purview 的 DSPM for AI（AI 数据安全态势管理）的 AI activities 标签中查看。审计记录包含时间、所在服务以及引用的 Microsoft 365 文件，带敏感度标签的文件也会记录。
- 若刚调整了 Restricted Content Discovery，等待索引传播（索引更新到生效的过程）完成后再复测。

## 排错

| 现象 | 先查 | 处理 |
|---|---|---|
| 诊断工具与管理中心显示不一致 | 常见于老账号后加入新服务计划 | 取消勾选该计划并保存，再重新启用，然后重跑诊断 |
| 应用打不开或被阻断 | 代理、防火墙、条件访问、租户限制 | 逐项检查策略，修改后让用户重试 |
| 文件能打开，回复却不引用 | 所在站点是否刚启用 Restricted Content Discovery | 等待索引传播，站点规模越大延迟越长 |
| 加密标签的内容不返回 | 用户是否同时具备 VIEW（查看）与 EXTRACT（提取）两项使用权限 | 由标签管理人补足权限 |
| 站点已限制发现，但 Copilot 仍会处理已打开的文档 | 该设置不影响正在使用的内容 | 属预期行为，记入工单 |
| 连接器服务计划已分配，仍无结果 | 连接器自身的配置与权限 | 转给连接器负责人 |

## 回滚或清理

分流中做的临时改动，逐项还原并写入工单：

- 为排查临时分配的服务计划，结论确定后撤回。撤回前确认该计划不影响用户正在使用的功能。
- 临时启用的 Restricted Content Discovery，关闭时同样记入 Purview 审计日志，并写明理由。
- 临时授予的审计角色或管理角色，排查结束后收回。
- 工单关闭前，记录归属层级、结论与是否已升级。

## 升级为 Agent 事件的条件

满足任一条件时，除分流外同时转入 Agent 事件处置：

- 用户看到了本不应访问的内容，怀疑存在越权或过度共享。
- 回复中包含敏感内容，怀疑内容已外泄，或违反了保护策略。
- 同一功能对多名用户输出大范围的错误结果，且权限、许可、数据三层均已排除。
- Agent 触发了非预期的业务操作。

单个用户缺少许可、单个文件授权不足，按普通工单处理，不升级。

## 需要收集的信息

升级或转派时，附上下列信息：

1. 用户的 UPN 与部门。
2. 发生时间，精确到分钟，便于与审计记录对齐。
3. 原始提示词与回复，或 Purview 审计中的对应记录。
4. 回复引用的文件、所在站点，以及文件的敏感度标签。
5. 诊断工具输出的服务计划列表，以及许可分配的截图。
6. 使用的应用，如 Microsoft Copilot 应用、Teams 或 Office 应用。
7. 相关站点是否启用了 Restricted Content Discovery，以及启用或关闭的时间与理由。
8. 近期的网络、条件访问或租户限制变更记录。
9. 复现步骤、复现次数与受影响的用户数。

## 限制

- 组织可按自身的事件分级与角色分工调整分流顺序、升级条件与收集清单。
- 具体能力、许可条款与状态以官方页面为准：[Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/security-microsoft-copilot)，以及 [License Options for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options)。
- 连接器的权限与同步问题超出分流范围，需按连接器的实际配置另行排查。

## 相关页面

- [Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident)：升级后的事件处置步骤，不在这里展开。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：权限层判断所依据的访问规则。
- [数据边界与权限验证方法：测试用例与判定](https://docs.lunalight.top/article/m365-permission-verification)：用测试用例确认权限层的结论。
- [许可证、计费与容量结构](https://docs.lunalight.top/article/m365-licensing-capacity)：许可层问题的背景。
- [SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)：数据层问题的源头治理。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：审计、标签与保留的设置方法。
- [管理中心职责边界：M365、Power Platform、Entra、Purview、Defender](https://docs.lunalight.top/article/m365-control-plane-boundary)：确定问题应转给哪个管理团队。
- [Agent 知识源选型：SharePoint、连接器还是外部 API](https://docs.lunalight.top/article/m365-knowledge-source-choice)：连接器类问题的上游选择依据。

## 参考来源

- [Security for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/security-microsoft-copilot)：涵盖访问权限沿用、过度共享、安全仪表板入口与网络策略
- [Restrict discovery of SharePoint sites and content - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)：涵盖 Restricted Content Discovery 的范围、生效延迟与审计记录
- [License Options for Microsoft Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options)：涵盖许可分配方式与条款变化
- [Microsoft Copilot service plan diagnostic tool and service plans | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/implement/copilot-service-diagnostic-tool)：涵盖诊断工具的输入、角色、服务计划列表与不同步时的处理
- [Use Microsoft Purview to manage data security & compliance for Microsoft 365 Copilot & Microsoft 365 Copilot Chat | Microsoft Learn](https://learn.microsoft.com/en-us/purview/ai-m365-copilot)：涵盖交互审计内容、标签使用权限与审计检索位置
