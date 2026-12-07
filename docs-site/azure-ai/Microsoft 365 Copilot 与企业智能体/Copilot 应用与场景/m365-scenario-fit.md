---
title: "场景适配判断：Copilot 直接用、Agent 与人工流程的分界"
slug: m365-scenario-fit
category: Microsoft 365 Copilot 与企业智能体 > Copilot 应用与场景
type: Post
status: Published
last_synced_at: 2026-12-04
content_role: decision
read_scope: 正文已读
volatility: high
sources:
  - https://learn.microsoft.com/en-us/copilot/plan/copilot-overview
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio
  - https://learn.microsoft.com/en-us/plugins/agents-overview
  - https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-overview
  - https://learn.microsoft.com/en-us/power-automate/desktop-flows/introduction
  - https://adoption.microsoft.com/copilot/
---

# 场景适配判断：Copilot 直接用、Agent 与人工流程的分界

一个任务该直接交给 Copilot、做成 Agent（能按指令、知识源和工具替人执行任务的助手），还是保留人工流程，取决于四个问题的答案：任务多久发生一次，数据有多敏感，结果能否由人快速复核，以及是否需要替人执行动作。这四项标准只判断任务本身，数据等级的开放规则与输出验收分别在相关页面展开。适合：为业务部门筛选 Copilot 场景的项目负责人，或判断已有机器人（RPA，即用软件机器人模拟人在界面上操作的自动化）流程该保留还是迁移的人员。

## 解决的典型问题

- 重复出现的任务该用 Copilot 直接做，还是做成 Agent：见“适用与不适用”一节。
- 已有机器人与 RPA 流程是保留还是迁移：见“已有机器人与 RPA 的保留或迁移”一节。
- 哪些场景在试点前就不应上线：见“不应上线的情况”一节。

## 适用与不适用

判断一项任务时，看四点。

- 任务频次：同类任务多久出现一次。低频任务通常直接用 Copilot，高频且可复用的任务才值得做成 Agent。
- 数据敏感度：数据等级越高，越要先按数据分级规则决定是否开放。
- 结果可复核性：人能否在合理时间内判断结果对错。
- 是否需要执行动作：只生成内容，还是要写入系统、发送消息或触发其他流程。

四项标准可划分出三类任务：

| 类别 | 典型任务 | 判断信号 |
|---|---|---|
| 直接用 Copilot | 会议要点整理、邮件起草、长文件摘要 | 一次性或低频，人能逐条核对，不执行动作 |
| 用 Agent | 每周重复的资料汇总、按固定规则回答制度问题、按流程提交申请 | 高频可复用，有固定指令与知识源，需要调用动作或定时触发 |
| 保留人工流程 | 合同条款定稿、付款审批、涉及人事决定的结论 | 结果影响重大且难以复核，需要责任人做判断 |

![场景适配判断流程：依次按复核性、数据敏感度、频次与执行动作分支，终点为直接用 Copilot、用 Agent、保留人工流程](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/m365-scenario-fit-01.png)

## 权衡或对比

基础版 Copilot Chat 的回答基于公开网页数据，不能通过 Microsoft Graph（访问 Microsoft 365 数据的统一接口）使用组织数据。企业内容需要用户上传文件、使用 Outlook 或 Teams 中已打开的内容，或借助可访问组织内容的按量付费 Agent。

Microsoft 365 Copilot（Premium 版）通过 Microsoft Graph 取得组织上下文，用户无需手动上传文件。两者的回答范围都受用户权限约束。

Agent 分两类。声明式 Agent（Declarative agent）用指令、知识源和动作配置，运行在 Copilot 编排器（orchestrator，决定调用哪些模型与动作的运行组件）之上。自定义引擎 Agent（Custom engine agent）自带编排器与模型。

Agent flow 是 Copilot Studio（用于构建 agent 与 workflow 的低代码工作室）中按确定规则运行的流程，桌面流则属于 Power Automate 的 RPA 能力。

| 方式 | 优势 | 代价 |
|---|---|---|
| Copilot 直接用 | 无需搭建，直接使用 | 基础版 Chat 的企业内容需用户提供 |
| 声明式 Agent | 低代码配置，继承 Microsoft 365 合规与安全 | 面向个人使用，不支持主动触发 |
| 自定义引擎 Agent | 适合复杂业务逻辑、多系统集成、群组协作和主动流程 | 需额外托管，合规与负责任 AI 由构建方负责 |
| Agent flow | 规则固定、同样输入得到同样输出，可定时或事件触发，可插入审批 | 每个动作消耗容量，环境容量用尽时新的运行可能被阻止 |
| 桌面流（RPA） | 可操作旧应用、Excel、文件和网页 | 依赖界面元素、图像或坐标定位 |

## 已有机器人与 RPA 的保留或迁移

为避免把所有机器人一次性替换成 Agent，已有机器人按下列方式处理。

- 保留 RPA：任务以操作旧应用、Excel、文件或网页界面为主，规则稳定。桌面流面向工作站上基于规则的任务，通过界面元素、图像或坐标驱动，适合继续留在 RPA 中。
- 评估迁移到 agent flow：流程需要定时或事件触发、人工审批，或通过连接器（让流程访问其他系统的接口）调用外部服务时，可以评估迁移。现有 Power Automate 云流（在云端运行的自动化流程）可以转换为 agent flow，但转换是单向的，并会改变计费，迁移前要先算清成本。
- 拆分处理：流程中需要理解自然语言或处理非结构化内容的环节交给 Copilot 或 Agent，固定步骤留在 agent flow 或 RPA 中。
- 并行验证：迁移前让新旧流程并行运行一段时间，比对结果后再切换。

## 选择路径

按下列顺序执行。

1. 为每个候选任务记录四项判断标准的答案。
2. 低频、人能逐条核对且不执行动作的任务，直接用 Copilot。
3. 高频、需要固定指令或知识源、或需要调用业务动作的任务，评估 Agent。在 Microsoft 365 应用内工作的个人场景可先用声明式 Agent；需要复杂逻辑、多系统集成、群组协作或无人触发的主动流程时，改选自定义引擎 Agent，见[Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)。
4. 已有机器人或 RPA 的任务，按上一节判断保留、拆分或迁移。
5. 结果影响重大或难以复核的环节保留人工，并在流程中加入审批步骤。

## 不应上线的情况

试点前应先处理下列情况。

- 结果无法在合理时间内由人复核，且错误会直接影响客户、资金或法律结论。
- 任务会删除数据、付款或对外发送内容，却没有人工审批步骤。
- 需要群组协作或无人触发的主动流程，却用声明式 Agent 实现。声明式 Agent 面向个人使用，且不支持主动触发。
- 客户对话场景没有转人工的路径。Customer Conversation harness（客户对话类 Agent 的运行框架）适合带转人工的客户聊天与语音，这类场景在设计阶段就应留出转接。
- 数据来源的权限尚未整理。回答范围受用户权限约束，权限过宽时，结果可能带出超出业务需要的内容。应先完成[SharePoint 与 OneDrive 过度共享风险评估](https://docs.lunalight.top/article/m365-oversharing-assessment)。
- 没有责任人，也没有验收标准。责任人与生命周期规则见[Agent 注册、清单、责任人与生命周期治理](https://docs.lunalight.top/article/m365-agent-lifecycle)，验收口径见[场景输出的验收口径：会议纪要、项目报告与客户简报](https://docs.lunalight.top/article/m365-scenario-acceptance)。

## 限制

- 四项判断标准、三类分界、迁移顺序与不应上线的情况不是官方给出的结论。官方页面没有给出任务频次、数据敏感度的判定标准，也没有涉及 Copilot Agent 与 RPA 的迁移指引。
- Cowork（可代用户跨 Microsoft 365 执行任务的功能）按用量计费，可用性因组织和地区而异。
- 具体能力与状态以官方页面为准：[What is Microsoft Copilot? | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)。

## 相关页面

- [Copilot 场景按数据敏感度分级开放](https://docs.lunalight.top/article/m365-scenario-data-tiers)：数据等级与开放规则。
- [场景输出的验收口径：会议纪要、项目报告与客户简报](https://docs.lunalight.top/article/m365-scenario-acceptance)：输出如何验收。
- [Copilot Chat、Microsoft 365 Copilot、Copilot Studio 与 Foundry Agent Service 如何选](https://docs.lunalight.top/article/m365-chat-vs-copilot-studio)：产品入口的选择。
- [Declarative Agent 与 Custom Engine Agent 如何选](https://docs.lunalight.top/article/m365-declarative-vs-custom)：两类 Agent 的构建选择。
- [Agent 调用业务动作：确认、重试、超时、权限与 M365 控制点](https://docs.lunalight.top/article/m365-agent-actions)：Agent 执行动作时的控制设计。
- [许可证、计费与容量结构](https://docs.lunalight.top/article/m365-licensing-capacity)：Agent flow 与 Copilot 的计费口径。

## 参考来源

- [What is Microsoft Copilot? | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview)：讲 Copilot Chat 与 Microsoft 365 Copilot 的数据来源和权限约束、Agent 的定义，以及 Cowork 的任务范围
- [Overview - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)：讲 Copilot Studio 中 Agent 的组成、workflow 的人在回路控制，以及不同 harness 适合的对话类型
- [Compare declarative and custom engine agents | Microsoft Learn](https://learn.microsoft.com/en-us/plugins/agents-overview)：讲声明式与自定义引擎 Agent 的能力、责任与适用场景
- [Agent flows overview - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-overview)：讲 agent flow 的确定性、触发方式、审批步骤、容量消耗与云流转换
- [Introduction to desktop flows - Power Automate | Microsoft Learn](https://learn.microsoft.com/en-us/power-automate/desktop-flows/introduction)：讲桌面流的 RPA 定位与适用的应用类型
- [Microsoft Copilot - Microsoft Adoption](https://adoption.microsoft.com/copilot/)：讲 Cowork 的用量计费，以及可用性随组织和地区变化的情况
