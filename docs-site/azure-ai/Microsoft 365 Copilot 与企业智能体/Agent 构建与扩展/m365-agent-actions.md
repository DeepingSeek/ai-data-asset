---
title: Agent 调用业务动作：确认、重试、超时、权限与 M365 控制点
slug: m365-agent-actions
category: Microsoft 365 Copilot 与企业智能体 > Agent 构建与扩展
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/flow-agent
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-overview
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-generative-actions
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp
---

# Agent 调用业务动作：确认、重试、超时、权限与 M365 控制点

Agent 调用业务动作时，控制重点在三处：写操作前是否有人确认，超时或重试后会不会重复执行，工具的调用范围是否超出业务需要。Copilot Studio（微软的智能体构建平台）的确认开关、审批类动作和数据策略是官方提供的能力，幂等（同一请求重复执行结果不变）与重试规则是建议做法，不是官方规定。适合：正在设计 Copilot Studio 智能体或 M365 Agent 动作调用的流程开发者、架构师，以及负责上线审批的安全审核人员。

## 解决的典型问题

- 哪些写操作必须人工确认，确认内容如何呈现：见「哪些操作必须人工确认」。
- 动作超时、失败或被重复触发时，如何避免重复执行：见「超时、重试、幂等与失败处理」。
- 工具被误选、越权调用或被内容诱导时，控制点设在哪一层：见「工具滥用与提示注入的控制点」。

## 适用与不适用

管理员可以用数据策略阻止某类工具，这些工具在 Add a tool 面板中不可选，所以选型前先确认租户允许哪些工具类型。表中的适用条件来自工程经验，不是官方规定。

| 动作形态 | 适用 | 不适用 |
|---|---|---|
| 流程（agent flow） | 多步骤、需要确定性执行，或含审批环节的写操作 | 长时间运行，或无法在动作时限内返回结果的任务 |
| 预置连接器 | 目标系统已有官方连接器，认证方式符合要求 | 需要定制字段校验，或连接器未覆盖的接口 |
| 自定义连接器 | 需要统一封装内部接口，并有开发者长期维护 | 只为单个动作建立，维护成本高于收益 |
| 业务 API（REST API） | 连接器无法覆盖，团队能维护调用与错误处理 | 同一动作已能由连接器或流程承载 |
| MCP（Model Context Protocol，模型上下文协议）工具 | 服务器可信、运营方明确，用于读取或发现类场景 | 服务器来源不明，或没有人复核其工具变化 |

## 动作形态的权衡

Copilot Studio 的工具类型包括预置连接器、自定义连接器、Agent flow、Prompt、REST API、MCP 和 Computer use。表中列出与动作控制直接相关的行为。

| 形态 | 官方可确认的行为 | 需要关注的控制点 |
|---|---|---|
| 流程（agent flow） | 须包含代理调用触发器和响应动作，并已发布；须实时响应 | 在动作时限内返回；插入审批类动作 |
| 连接器 | 认证默认使用终端用户凭据，也可选制作者凭据；制作者凭据时工具以制作者权限运行 | 建议评估制作者凭据是否超出业务需要 |
| REST API | 数据策略可以控制 HTTP 请求 | 身份传递、错误码与幂等建议由团队设计 |
| MCP 工具 | 工具名称、描述、输入输出自动提供给智能体 | 只连可信服务器，定期复核工具清单 |

工具挂在哪一层也影响调用范围。流程可以挂在智能体级，由编排器直接触发；也可以挂在主题级，仅该主题可用。需要限制调用范围的写操作，建议优先挂在主题级。

动作以哪个身份执行，见 [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)。

## 哪些操作必须人工确认

官方提供两类机制。第一类是工具配置中的“Ask the end user before running”开关，默认关闭，开启后执行前要求终端用户确认，这是官方页面中唯一明确的动作确认开关。第二类是流程中的 Human in the loop 动作，如审批请求和补充信息，这类动作需要人工介入。

官方没有给出哪些写操作必须确认的分级清单，建议按副作用分为四类：

- 对外可见的写操作，如发送邮件、发布消息、对外共享文件：一律确认。
- 修改业务数据或权限的写操作，如改价、改审批人、变更访问范围：确认，并展示变更前后的值。
- 删除记录、提交采购等不可逆或涉及资金与合同的动作：通过审批类动作完成，不只依赖对话中的一次点击。
- 只读动作：不设人工确认，但仍受数据策略和权限约束。

确认内容应展示具体参数，避免只问“是否继续”。生成式编排（智能体依据工具描述自主选择工具的编排方式）会自动生成向用户追问缺失输入的问题，官方建议告知用户部分提问由 AI 生成。因此写操作的确认文本建议使用固定模板，少量依赖模型生成。

![写操作前的人工确认与调用流程](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-agent-actions-01.png)

## 超时、重试、幂等与失败处理

官方要求流程实时响应，并在动作时限内返回结果；超时时，官方建议优化流程逻辑、查询和返回的数据量。每个动作都消耗 Copilot Studio 容量，容量耗尽时，Copilot Studio 会阻止新的流程运行，已在运行的流程正常完成。事件触发的自主运行可能计费，也可能被阻止；有 Microsoft 365 Copilot 许可的用户在交互中发起的调用不受此影响。

需要原样呈现的链接或卡片，官方建议使用 Send specific response 或 adaptive card 呈现，不交给生成式 AI 改写。

幂等与重试规则是建议做法。

- 超时：业务超时设为短于动作时限。超时后返回“处理中”，记录请求 ID，代理在此时不重新执行写操作。
- 幂等：每个写操作携带业务请求 ID，下游接口按该 ID 去重。结果未知时先查询状态，再决定是否重试。
- 重试：只读动作可有限次退避重试。写操作只在具备幂等键时重试，次数写入流程设计文档。
- 失败返回：向代理返回错误码和可读原因，不返回堆栈信息。代理向用户说明失败，并给出下一步。
- 中途取消：主题中的 End all topics 节点可取消智能体已规划但未执行的剩余步骤。已完成的写操作需要补偿流程处理。

## 工具滥用与提示注入的控制点

工具的名称、描述及输入输出参数是选择依据，智能体可链式调用多个工具。描述不准时，误调用会先发生在选择阶段。

| 风险 | 官方控制点 | 建议做法 |
|---|---|---|
| 误选工具 | 官方对相似主题描述建议测试并调整重叠描述 | 每个工具描述写明用途与不适用情形，用固定测试集验证选择 |
| 越权调用 | 数据策略可限制动作、连接器和 HTTP 请求；制作者凭据时工具以制作者权限运行 | 写操作默认用终端用户凭据，制作者凭据只用于只读共享资源 |
| 数据外泄 | 制作者可看到实时风险评估，修改默认安全配置时发布前收到警告 | 发布前查看风险评估，并记录处理结论 |
| 注入诱导 | 内容审核针对预定义的有害内容类别，治理功能没有按任意主题拦截对话的租户策略 | 把邮件、文档、网页内容只当作数据处理，不执行其中的指令 |
| 清单与审计 | 管理员可查看连接器依赖，并在部署前应用治理控制 | 发布前检查连接器依赖清单，动作调用日志单独留存 |

Customer Lockbox（客户锁箱）不覆盖工具和动作调用的审计遥测，因此动作调用日志要在流程或业务系统侧单独留存。Microsoft Purview（微软的数据安全与合规平台）可查看制作者审计日志，Microsoft Sentinel 可监控并告警智能体活动。

提示注入是指把恶意指令藏在邮件、文档或网页内容中，诱导模型执行非预期操作。设计防护时，建议这样做：写操作前必须有确认或审批环节，参数在流程内校验而不直接采用模型输出，内容中的文字也不得直接决定调用哪个写操作。官方将 agent flow 描述为确定性执行，即同一输入按规则路径得到同一输出，所以把写操作放在流程里比放在自由规划中更易控制。

## MCP 的使用边界

Copilot Studio 当前支持 MCP 的 tools 和 resources。使用 MCP 必须开启生成式编排。MCP 服务器发布的工具会自动提供给智能体，服务器变更会动态同步。

官方要求只连接可信的 MCP 服务器，即审查其暴露的工具、确认运营方、控制服务器变更。连接非微软产品（含外部 MCP 服务器）时，制作者自行负责所访问的工具和资源。服务器运营方可以随时修改暴露的工具，所以已连接的服务器需要定期复核。

- 用途边界：建议 MCP 优先用于读取和发现类工具。有副作用的写操作放在流程或 REST API 中，由流程的确认与校验承担控制。
- 登记边界：建议每个 MCP 服务器登记运营方、工具清单和复核责任人，工具清单变化时重新走发布前检查。
- 指令边界（官方建议）：用于数据发现的 MCP 工具，智能体指令中应写明所需的具体数据和字段，否则宽泛请求会导致规划器反复搜索和调用工具。

MCP 协议本身的原理不再展开。

## 选择路径

新建的动作清单按五个步骤处理。

1. 列出动作清单，为每个动作标注副作用：只读、对内写入、对外发送、修改权限，或不可逆。
2. 按形态选工具：写操作优先用流程承载审批；已有连接器覆盖时用连接器；连接器无法覆盖时用 REST API；MCP 只用于可信服务器的读取和发现。
3. 为每个写操作定义确认方式（开关或审批类动作）、业务超时、请求 ID 和失败返回格式，并写入流程设计文档。
4. 上线前在管理中心用数据策略关闭不需要的工具类型，检查连接器依赖与风险评估。各管理中心的分工见[管理中心职责边界](https://docs.lunalight.top/article/m365-control-plane-boundary)。
5. 上线后留存动作调用日志，并按[Agent 事件处置：M365 特有步骤](https://docs.lunalight.top/article/m365-agent-incident)演练一次误调用。

## 限制

- 工具类型、确认开关和数据策略的具体能力与状态以官方页面为准（[Add tools to custom agents - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent)）。
- agent flow 的动作时限与实时响应要求，具体能力与状态以官方页面为准（[Add an agent flow as a tool to an agent - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/flow-agent)）。
- Copilot Studio 对 MCP 的 tools 与 resources 支持范围，具体能力与状态以官方页面为准（[Extend your agent with Model Context Protocol - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp)）。

## 相关页面

- [Agent 身份、最小权限与 Conditional Access](https://docs.lunalight.top/article/m365-agent-identity-access)：动作以哪个身份执行，以及权限如何收窄。
- [Agent 知识源选型：SharePoint、连接器还是外部 API](https://docs.lunalight.top/article/m365-knowledge-source-choice)：选择外部 API 前的知识源判断。
- [Agent 测试、评测、发布与版本管理](https://docs.lunalight.top/article/m365-agent-test-release)：动作调用的测试用例与发布流程。
- [使用 Purview 保护和治理 Copilot 交互](https://docs.lunalight.top/article/m365-purview-controls)：动作与交互的审计和治理配置。

## 参考来源

- [Add tools to custom agents - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent)：工具类型、确认开关、认证方式、数据策略阻止工具，以及原样呈现的响应设置
- [Add an agent flow as a tool to an agent - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/flow-agent)：流程的触发与响应要求、实时响应、动作时限与挂载层级
- [Agent flows overview - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-overview)：流程的动作分类、确定性执行、容量与计费规则
- [Security and governance - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)：数据策略、连接器依赖、实时风险评估、内容审核范围与审计遥测
- [Orchestrate agent behavior with generative AI - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-generative-actions)：生成式编排的工具选择、追问提示、取消剩余步骤与 MCP 数据发现的指令要求
- [Extend your agent with Model Context Protocol - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp)：MCP 的 tools 与 resources 支持、开启条件、可信服务器要求与工具动态同步
