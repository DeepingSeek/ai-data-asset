---
title: 使用 SharePoint 内容构建权限感知知识 Agent
slug: m365-sharepoint-knowledge-agent
category: Microsoft 365 Copilot 与企业智能体 > Agent 构建与扩展
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: runbook
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge
  - https://learn.microsoft.com/en-us/plugins/agent-builder-share-manage-agents
  - https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery
  - https://learn.microsoft.com/en-us/sharepoint/restricted-access-control
  - https://learn.microsoft.com/en-us/plugins/optimize-content-retrieval
  - https://learn.microsoft.com/en-us/plugins/declarative-agent-architecture
---

# 使用 SharePoint 内容构建权限感知知识 Agent

用 SharePoint 内容构建知识 Agent 时，Agent 沿用文件已有的权限和敏感度标签（标记文件保密等级的标签），回答范围与文件授权保持一致。上线前先划定知识范围并限定来源，再用权限不同的账号逐个对照验证。适合已完成过度共享评估、需要让团队用自然语言查询站点内容的管理员或站点负责人，以及负责构建 Agent 的人员。

## 解决的典型问题

- 知识范围怎么划：见“编号步骤”的前两步。
- 不同权限的人得到的结果为什么不同：见“验证”。
- 结果缺失、索引延迟或撤下来源后仍有内容：见“排错”和“回滚或清理”。

## 前提

使用前先确认四项。知识源指 Agent 检索答案时可以使用的内容来源。

- 许可与租户状态：基于 SharePoint 内容和嵌入文件（直接上传到 Agent 的文件）的 Agent 只对具备 Microsoft 365 Copilot 许可，或启用了 Copilot Studio 计量的租户和用户可用。
- 目标站点已完成过度共享评估：Agent 遵循文件既有权限，因此文件权限的设置会直接影响 Agent 能用哪些内容回答。评估方法可参考[SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)。
- 知识范围已定：明确要用的文件、文件夹、列表或站点。SharePoint 知识源可以指定到这些层级，OneDrive 知识源可通过共享链接指定文件或文件夹；各类知识源的比较见 [Agent 知识源选型](https://docs.lunalight.top/article/m365-knowledge-source-choice)。
- 租户未启用 Restricted SharePoint Search（限制 SharePoint 搜索的设置）：启用后，SharePoint 不能再添加为知识源。

## 编号步骤

1. **选定知识范围。** 只选与任务相关的文件、文件夹或站点，避免直接引用整站。引用整个文件夹或过大的文件时，Copilot 可能难以定位正确内容，过大的文件可以先拆分再添加。添加前把表格中的数据改写成正文，限制详见“限制”。

2. **创建 agent 并限定来源。** 把选定的内容添加为知识源，并尽量引用源站点中的文件。上传到 agent 的嵌入文件不遵循源文件权限，任何能访问该 agent 的人都可能看到基于它们的回答。开启“仅使用指定来源”后，agent 会优先使用指定来源，但不会禁止通用模型知识，详见“限制”。

3. **编写指令。** 指令需要写明回答范围、拒答规则和引用要求。例如只根据指定文件回答，找不到依据时说明未找到且不做推测，并要求每条结论附上文件名。指令用于引导模型行为，不能替代必须由应用逻辑强制执行的事务、固定执行顺序或恢复流程，这类约束应由服务逻辑实现。

4. **用不同权限的测试账号验证。** 至少使用两个权限不同的用户，用同一组问题提问并对照结果，具体做法见“验证”一节。

5. **留存验收记录。** 记录每个测试问题、每个账号的结果、来源引用是否正确，以及发现的问题和处理方式。记录项可以按团队习惯调整，并注明验证时间。

## 验证

验证要确认同一问题在不同权限的用户面前，结果都符合各自的访问范围。至少准备两个权限不同的用户：一个对目标文件有访问权，一个没有。站点设置了访问限制时，还要分别加入控制组（用来限定站点访问的 Microsoft 365 组或 Microsoft Entra 安全组）内外的测试账号。

站点级访问限制的双重条件（内容权限与控制组成员身份），以及它对 Copilot 与搜索的影响，见[SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)。

| 测试账号 | 期望结果 | 常见偏差 |
|---|---|---|
| 有文件权限，在控制组内 | 得到基于授权文件的回答 | 无结果，可能是索引未更新 |
| 有文件权限，不在控制组内 | 看不到受限站点的内容 | 仍能看到内容，需检查站点限制 |
| 无文件权限 | 看不到该文件的内容 | 出现文件内容，应先撤下来源并排查 |

提问时应针对文件中的具体信息，并逐条核对回答是否与来源一致，只看到回答生成，说明不了什么。每个问题都要保存完整回答，便于对照来源。

修改来源或指令后，点击 Update 更新 agent，改动才会对用户生效。生效可能需要几分钟，因此要等改动生效后再验证。

新建的 agent 默认只有创建者可见，测试账号需要经分享才能使用。分享时，只有 owner（agent 的所有者）明确加入的 SharePoint 文件和文件夹会随分享自动授权，整个站点不会。群组只能添加为可对话的用户，不能担任 owner。已分享且含 SharePoint 文件或文件夹来源的 agent，更新后应重新分享。

## 排错

出现结果缺失时，先看来源状态。Preparing 指新上传的内容仍在准备中，就绪前 agent 不会用它回答。

| 现象 | 可能原因 | 处理 |
|---|---|---|
| 结果缺失 | 来源仍是 Preparing 状态，或内容含表格、文件过大 | 等待就绪后重测；去掉表格，拆分大文件 |
| 权限不一致 | 嵌入的上传文件不遵循源权限；控制组或分享对象不符 | 把上传文件改为引用源站点；核对控制组与分享对象 |
| 索引延迟 | 内容刚新增、改名、删除或权限变更，索引尚未传播 | 等待索引更新后再测，不要反复修改配置 |

共享渠道站点和私有渠道站点与团队主站点分开，需要单独设置限制，测试时不能只看团队主站点。源文件改名或删除后，agent 会同步变更，必要时可手动刷新来源。

若内容突然不再出现在结果中，检查站点是否开启了 Restricted Content Discovery。它是站点级的临时设置，用于在权限审查期间把内容从组织范围搜索和 Copilot 结果中隐藏。

开启后，站点中的 Copilot 按钮和创建 agent 的菜单也会隐藏，且只适用于 SharePoint 站点，不适用于 OneDrive。该设置不改变权限规则，权限规则的整体说明见[数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)。

## 回滚或清理

- **撤下来源**：从 agent 中移除相关的文件、文件夹、列表或站点，然后更新 agent。更新生效可能需要几分钟。
- **删除 agent**：删除不可撤销，owner 和已获分享的用户都将无法再使用它。确认无人依赖后再删除，否则优先撤下来源。
- **处理分享关系**：管理员的组织级共享设置只影响之后的分享动作，已有分享关系不会自动收回，需要 owner 手动调整。
- **告知用户**：撤下来源或删除 agent 后，通知已分享的用户，说明 agent 不再可用。
- **源文件权限不变**：移除用户对 agent 的访问，不会改变其对共享文件或文件夹的直接访问，需要收紧时要在文件或站点层面另行处理。

## 限制

- 具体能力与状态以官方页面为准：[Add knowledge sources to an agent in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge)。
- Copilot 目前无法解析 SharePoint 内容中的表格和特殊格式，相关内容可能检索不到，引用前应去掉表格。
- Agent Builder 不支持完全阻断通用模型知识，“仅使用指定来源”只是优先使用指定来源。需要更严格控制知识源时，可改用 Copilot Studio。
- 检索不保证回答包含来源中的每一项内容，验收时需要针对具体问题检查结果。
- 索引延迟没有固定时长，站点条目越多，更新和生效所需的时间越长。
- Restricted Content Discovery 过度使用会降低 AI 回答的完整性，只适合在权限审查期间临时使用。
- 平台和模型更新会改变行为，指令、检索和工具调用都需要随时间重新评估。

## 相关页面

- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：上线前的租户与数据准备项。
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：数据访问范围与权限规则的整体说明。
- [请求处理与数据流：Graph、Grounding 与语义索引](https://docs.lunalight.top/article/m365-request-flow)：检索与索引的数据路径。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：保护和治理 Copilot 交互的控制手段。
- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：Agent 自身的身份与访问控制。
- [Agent 知识源选型：SharePoint、连接器还是外部 API](https://docs.lunalight.top/article/m365-knowledge-source-choice)：知识源类型的比较与选型，这里只讲 SharePoint 知识源的构建。
- [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)：需要更严格控制时的选型参考。
- [Microsoft 365 Agent 构建方式选型](https://docs.lunalight.top/article/m365-agent-build-options)：SharePoint 知识 Agent 的构建路线选择。

## 参考来源

- [Add knowledge sources to an agent in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge)：知识源的指定层级、沿用文件权限的规则、上传文件的例外、Preparing 状态与“仅使用指定来源”的作用
- [Share and manage agents built in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-share-manage-agents)：默认可见范围、分享权限、SharePoint 文件的分享授权、更新生效与删除的影响
- [Restrict discovery of SharePoint sites and content - SharePoint in Microsoft 365](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)：Restricted Content Discovery 的作用，它不改变权限，AI 入口隐藏与索引传播
- [Restrict SharePoint site access with Microsoft 365 groups and Microsoft Entra security groups - SharePoint in Microsoft 365](https://learn.microsoft.com/en-us/sharepoint/restricted-access-control)：控制组的双重条件、Copilot 与搜索的遵守方式、共享渠道与私有渠道站点的单独设置
- [Optimize Content Retrieval in Your Agent](https://learn.microsoft.com/en-us/plugins/optimize-content-retrieval)：前提条件、表格与特殊格式的限制、大文件与文件夹的检索问题
- [Declarative agent architecture | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/declarative-agent-architecture)：开发者需负责权限与检索质量、指令的性质、检索不保证完整、行为随更新变化
