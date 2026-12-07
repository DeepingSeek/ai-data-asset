---
title: 请求处理与数据流：Graph、Grounding 与语义索引
slug: m365-request-flow
category: Microsoft 365 Copilot 与企业智能体 > 产品体系与架构
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: architecture-playbook
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/microsoftsearch/semantic-index-for-copilot
  - https://learn.microsoft.com/en-us/copilot/plan/architecture-data-protection-auditing
---

# 请求处理与数据流：Graph、Grounding 与语义索引

Microsoft 365 Copilot 回答问题时，先以提问者本人的身份，从 Microsoft Graph（Copilot 读取邮件、聊天、文档、会议、日历等组织数据所经过的接口）和语义索引（用向量表示内容含义、让检索超出关键词精确匹配的索引）中找出其有权访问的内容，再交给大语言模型（LLM，即生成文字的模型）生成回答。这种做法叫 grounding，即以组织内容为依据生成回答，回答因此能回溯到具体材料。适合：需要向管理层或合规团队说明 Copilot 数据从哪里来、经过哪些环节、留下哪些证据的架构师、管理员与安全人员。

## 解决的典型问题

- 回答的数据从哪里来，哪一步决定用户能看到什么：见[数据流](#数据流)
- 每一步有哪些输入、输出和可查证据：见[每一步的输入、输出与证据](#每一步的输入输出与证据)
- 回答缺内容或没有依据时从哪里查：见[失败模式](#失败模式)

## 边界

Copilot 能使用的数据范围由用户权限决定，权限边界的完整说明见[数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)。

| 数据来源 | 条件或说明 |
|---|---|
| 组织数据（邮件、聊天、文档、会议、日历、联系人） | 按提问者权限呈现；能否读取取决于所用版本 |
| 网页搜索 | 从提示中提取词条，发送给 Bing 生成查询 |
| 代理（agent，可按指令完成特定任务的 Copilot 扩展） | 启用后按提问者权限生成查询，权限语义见[数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary) |
| 未自动接入组织数据的版本 | 不能通过 Graph 读取组织数据，需手动上传文件、处理 Outlook 或 Teams 中已打开的内容，或使用代理 |
| 自动接入组织数据的版本 | 自动通过 Graph 等接入组织数据 |

每种 Copilot 体验都依托大语言模型，并结合网页数据、组织数据中的一类或两类；访问范围受用户权限约束。各版本的划分可对照 [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)。

## 数据流

语义索引官方页给出的顺序如下：应用中的提示进入 Copilot，Copilot 访问 Graph 与语义索引；修改后的提示发送给 LLM；回答返回后，Copilot 再次访问 Graph 与语义索引做后处理，最后把回答返回应用。整个过程使用 HTTPS 加密。

1. **提示**：用户在应用中提问，Copilot 接收这次提示。
2. **身份与权限**：Copilot 以提问者身份行事，检索范围限定在该用户有权访问的内容。
3. **基于 Graph 的检索与语义索引**：从 Microsoft Graph 与语义索引中找出候选内容。在自动接入组织数据的版本中，Graph、Work IQ（可开启或关闭的工作数据来源）、Copilot Search（Copilot 的搜索功能）与语义索引共同完成 grounding。
4. **按权限过滤的上下文**：只把提问者有权访问的内容附加到提示中。加密内容的 VIEW 与 EXTRACT 使用权限要求见[数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)。只有 VIEW 时不做总结，只返回可在 Copilot 外打开的链接。
5. **模型生成**：附加上下文后的提示发送给 LLM，实时路由器根据提示调整所用的默认模型。分类器会在模型执行前帮助拦截高风险提示，包括越狱与跨提示注入（XPIA，即借外部内容注入指令、诱导模型偏离用户意图的攻击），但并非在所有 Copilot 场景中都可用。回答返回后，Copilot 再次访问 Graph 与语义索引做后处理。
6. **带引用的回答**：回答返回应用。交互数据中保存提示、回答，以及回答所依据内容的引用。

![Copilot、Microsoft Graph、语义索引与 LLM 之间的数据流示意（来源：Semantic indexing for Microsoft Copilot）](https://learn.microsoft.com/en-us/microsoftsearch/media/copilot-architecture.png)

### 每一步的输入、输出与证据

| 步骤 | 输入 | 输出 | 可观察证据 |
|---|---|---|---|
| 1 提示 | 用户的问题 | 进入 Copilot 的提示 | 提示与回答作为交互数据保存 |
| 2 身份与权限 | 提问者身份 | 可访问范围 | 审计记录谁、何时、何地交互 |
| 3 检索与语义索引 | 提示 | 候选内容 | 审计记录 Copilot 访问的文件、站点或资源 |
| 4 权限过滤 | 候选内容与权限 | 可用上下文 | 审计中的访问对象 |
| 5 模型生成 | 附加上下文的提示 | 模型回答 | 回答进入交互数据，见第 6 步 |
| 6 带引用的回答 | 回答与引用 | 应用中的回答 | 引用随交互数据保存，可经 Content search（内容搜索）或 Purview 查看 |

微软的数据安全与合规平台 Microsoft Purview 中的 Audit 会自动记录 Copilot 交互，但审计记录本身不含提示与回答正文。要查看正文，需使用电子取证检索（eDiscovery）或面向 AI 的数据安全态势管理（DSPM for AI）。

交互数据存放在多处：

- 用户邮箱的隐藏文件夹
- 开启云附件保留策略时，用于保留数据的 Preservation Hold 库（SharePoint 中用于保留内容的库）
- 用户在 Copilot Chat 中上传的文件所在的 OneDrive 文件夹
- 用于承载 Copilot Pages 与 Notebooks 的 SharePoint Embedded 容器（为应用提供存储的 SharePoint 容器）

用户可在 My Account 中删除自己的活动历史，管理员可通过 Content search 或 Purview 查看和保留交互数据。

![Copilot 交互数据的存放位置，以及 Purview 审计、eDiscovery 与保留策略的覆盖范围（来源：Data protection and auditing for Microsoft Copilot）](https://learn.microsoft.com/en-us/copilot/plan/media/copilot-architecture-data-protection-auditing/copilot-auditing-tools.png)

## 关键决策

| 决策点 | 影响 |
|---|---|
| 网页搜索 grounding | 开启后提示词条会发送给 Bing，管理员可通过 Copilot controls（Copilot 的管理控制项）中的网页搜索策略管理 |
| Work IQ | 关闭后回答不基于 Graph 与 Work IQ 的工作数据，但仍可回答 |
| 站点是否从搜索中排除 | 同时影响 Microsoft Search 与语义索引 |
| 权限收紧 | 权限是可见性的前提；已过度共享的内容，可能被任何有权访问的人看到 |

Microsoft 自动启用语义索引，管理员无法关闭。管理员能做的是把某个 SharePoint 站点从搜索结果中排除（官方说明这一操作一般只用于敏感数据），站点需保持可搜索，否则库或文件夹的列元数据信号不可用。

数据用途（含训练）的说明见[数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)，不在此重复。

## 失败模式

### 权限不足

用户无权访问的内容不会出现在回答中，DKE（Double Key Encryption，双密钥加密）保护的内容同样不可访问。排查时检查 SharePoint 权限与加密使用权限。

### 结果缺失

结果缺失可能来自索引未到位或站点被排除。索引时效按来源不同：

- 用户创建的文档在用户邮箱中近实时索引。
- 可被两名及以上用户访问的 SharePoint 站点，新文档每天索引。
- 已索引的文档更新后立即重新索引。

排查时先看文档位置与创建时间，再看站点是否被排除在搜索之外。

### 无结果

检索范围内没有可用内容时，回答就缺少组织数据作为依据。排查时先确认内容对提问者是否可见，再看所用版本是否自动接入组织数据，并检查 Work IQ 是否开启。

## 限制

具体能力与状态以官方页面为准，可参考 [Copilot 概述](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)；索引时效的适用前提见 [语义索引页](https://learn.microsoft.com/en-us/microsoftsearch/semantic-index-for-copilot)。数据流部分只讲主干，不展开语义索引的内部实现；模型托管位置与子处理方细节以 [官方隐私页](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy) 为准。Teams 会议与聊天上的敏感度标签目前不被识别，用户定义权限加密的例外情况也以 [数据保护与审计页](https://learn.microsoft.com/en-us/copilot/plan/architecture-data-protection-auditing) 为准。

## 相关页面

- [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：各 Copilot 体验与数据来源的整体位置
- [数据访问与权限边界](https://docs.lunalight.top/article/m365-data-access-boundary)：第 2 步与第 4 步涉及的权限规则（VIEW 与 EXTRACT、权限来源），以及数据用途（含训练）说明的归属页
- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：不同体验的选择依据
- [中国区 Microsoft 365 Copilot 功能与数据驻留差异](https://docs.lunalight.top/article/m365-china-region)：中国区的功能与数据驻留差异
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：审计、保留与治理相关的环节
- [Microsoft 365 Copilot 技术准备检查清单](https://docs.lunalight.top/article/m365-readiness-checklist)：上线前的数据与权限准备

## 参考来源

- [Data, Privacy, and Security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)：讲 Graph 访问范围、训练说明、交互数据存储、网页搜索与安全防护
- [What is Microsoft Copilot?](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：讲 grounding 来源、各版本接入组织数据的差异、Work IQ 与模型路由
- [Semantic indexing for Microsoft Copilot](https://learn.microsoft.com/en-us/microsoftsearch/semantic-index-for-copilot)：讲语义索引、数据流顺序、索引时效与站点排除
- [Data protection and auditing for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/architecture-data-protection-auditing)：讲权限优先、加密使用权限、Purview 审计与交互数据位置
