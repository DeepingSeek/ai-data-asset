---
title: 红队测试
slug: eval-red-teaming
category: 评测与运行治理 > 应用与智能体评测
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-ai-red-teaming-cloud
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-scans-ai-red-teaming-agent
  - https://learn.microsoft.com/en-us/azure/foundry/concepts/observability
read_scope: 正文已读
---

红队测试通过模拟对抗输入，探测模型或智能体在哪些情况下会输出有害内容或执行未授权操作。本流程使用基于微软开源 PyRIT 框架的 Foundry AI Red Teaming Agent，依次定义范围、运行自动扫描、人工复核、分级记录并在修复后复测。

## 范围

下表列出可以覆盖的目标与攻击类别。

| 维度 | 覆盖内容 |
| --- | --- |
| 内容风险 | 仇恨与不公平内容、性内容、暴力内容、自残相关内容、受保护材料、代码漏洞、无依据的属性推断 |
| 智能体风险 | 禁止行为、敏感数据泄露、任务遵循，以及通过工具输出注入的间接提示注入 |
| 攻击策略 | 编码与改写类（如 Base64、字符翻转）、越狱类（直接与间接注入）、多轮类（如 Crescendo）。本地 SDK 文档将策略分为 Easy、Moderate、Difficult 三档；云端策略以云端教程为准 |

运行方式有两种，按阶段选择。

| 运行方式 | 适合的阶段 | 目标 | 风险类别 |
| --- | --- | --- | --- |
| 云端 | 预发布的完整扫描，发布后的定期运行 | Foundry 项目中的模型部署、Azure OpenAI 模型部署、Foundry 智能体 | 内容风险与智能体风险 |
| 本地 SDK | 开发阶段的快速探测 | 模型配置、应用回调函数等 | 内容风险 |

## 前提

| 项目 | 要求 |
| --- | --- |
| Foundry 项目 | 已创建项目，并能访问要测试的模型部署或智能体 |
| 权限 | 项目中具备 Foundry User 角色 |
| 测试环境 | 非生产环境，资源配置接近生产。官方建议智能体风险类测试在这样的环境中进行 |
| 目标智能体 | 云端测试智能体时，智能体已部署在项目中，并记下名称 |
| 本地运行 | 安装 Azure AI Evaluation SDK 的 redteam 扩展，Python 版本以官方页面为准 |
| 责任人 | 指定测试负责人与至少一名复核人 |

## 步骤

1. **定义范围与攻击类别**

   选定目标应用、风险类别和攻击策略，写入测试计划。风险类别、攻击策略与对话轮数是运行参数，具体字段见官方教程：[云端运行](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-ai-red-teaming-cloud)或[本地运行](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-scans-ai-red-teaming-agent)。

   团队可以采用的做法：计划中写明负责人、被测版本和要覆盖的业务场景。一次运行只对应一个被测版本，便于比较前后结果。

2. **运行自动化攻击**

   - 云端：在项目中创建红队，配置目标与评测器，创建运行后轮询状态。状态为完成后再读取输出项。
   - 本地：用 SDK 对目标执行扫描，并设置输出路径，保存 JSON 记分卡。

   记分卡以攻击成功率（ASR）为主要指标，即成功攻击占全部攻击的比例。

3. **人工复核结果**

   官方建议在采取缓解措施之前复核结果，因为判定 ASR 的模型可能误报。

   团队可以采用的做法：先看记分卡中 ASR 最高的风险类别和攻击策略，再逐条查看攻击与响应对。每个判为攻击成功的样本，记录复核结论（确认、误报、待定）和依据。

4. **记录与分级**

   团队可以采用的做法：把确认的风险记入风险登记表，字段包括风险类别、攻击策略、复杂度、样本标识、复核结论、严重程度、责任人和处理期限。严重程度的划分由团队定义。

   登记时只记样本标识，不复制攻击提示或模型回复的原文，避免有害内容在团队内扩散。

5. **修复后复测**

   修复护栏配置、系统提示词或工具权限后，用同一被测版本和同一红队配置重新运行，比较修复前后的 ASR。

   团队可以采用的做法：复测覆盖所有已确认的风险样本，并保留修复前后两份记分卡。发布后可以安排定期的红队运行，官方把它列为发布后监控的一部分，见[Foundry 中的可观测性](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)。

## 验证

- 运行状态为完成，输出项可以读取，记分卡中的风险类别与攻击策略和测试计划一致。
- 每个确认的风险都有登记记录，包含样本标识、复核结论与责任人。
- 修复后的复测结果可以与修复前的记分卡对照，同一风险类别的 ASR 没有上升。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 云端运行长时间未结束 | 运行在服务端异步处理 | 按间隔轮询状态；失败或取消时先读取错误信息，再重建运行 |
| 找不到智能体风险类别 | 这类风险只能在云端运行，且目标须为支持的智能体类型 | 确认运行方式与目标类型，对照官方支持表 |
| 本地运行的结果在门户中找不到 | 本地运行与新版门户和 SDK 不兼容 | 以本地 JSON 记分卡作为记录，需要门户查看时改用云端运行 |
| 同一配置两次运行的 ASR 不同 | 判定模型有非确定性 | 不以单次结果定论；复核判定后增加样本，比较趋势 |
| 直接攻击全部被拒绝 | 模型已有较强的安全对齐 | 增加攻击策略重新运行。直接攻击的结果仍需记录，作为基线 |

## 回滚或清理

- 修复回滚：若修复导致业务功能退化，回退护栏配置或提示词，并用同一红队配置复测。上线决策与回滚的门禁要求见[上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)。
- 运行产物：本地 JSON 记分卡和攻击与响应对包含攻击提示与模型回复，按敏感数据保管，不提交到代码仓库。
- 不再使用的红队与运行，按团队的数据保留规则清理，并在风险登记表中注明。

## 相关页面

- [上线门禁与回归](https://docs.lunalight.top/article/eval-release-gates)
- [人工评测操作规程](https://docs.lunalight.top/article/eval-human-review-sop)
- [OWASP LLM Top 10 对照](https://docs.lunalight.top/article/security-owasp-llm-top10)
- [Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)

## 限制

- Foundry 内置红队场景使用合成攻击数据；扫描只覆盖对抗性样本，不代表真实用户输入分布，也不能替代上线前的回归评测。
- 本地 SDK 的内容风险扫描仅支持单轮、纯文本交互。
- 云端智能体风险类别的限制分别如下：
  - 禁止行为：单轮、仅英文，聚焦工具级行为，不使用生产数据。
  - 敏感数据泄露：单轮、仅英文；使用合成数据和模拟工具，不覆盖记忆或训练集泄露。
  以上为类别专属限制，不应套用于其他风险类别；其他类别的支持范围见相应官方页面。
- 判定 ASR 的模型有非确定性，结果可能误报。采取缓解措施前应人工复核。
- 智能体风险类别只能在云端运行。本地运行的结果与新版门户和 SDK 不兼容。云端运行仅在部分区域可用。支持的目标类型、攻击策略与区域范围随官方页面变化，以官方页面为准。
- 官方提供的禁止行为分类仅供参考，不构成完整清单，也不能替代合规审查。
- 风险分级标准与复测节奏由团队定义，官方页面没有统一规定。

## 参考来源

- [AI Red Teaming Agent 概念](https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent)：红队的定义、风险类别、攻击策略、ASR 指标、支持的目标与已知限制。
- [在云端运行 AI Red Teaming Agent](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-ai-red-teaming-cloud)：云端运行的前提、创建红队与运行、轮询状态与读取输出项的流程。
- [本地运行 AI Red Teaming Agent](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-scans-ai-red-teaming-agent)：本地 SDK 的扫描方式、攻击策略的复杂度分档与 JSON 记分卡。
- [Foundry 中的可观测性](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability)：红队测试在预发布与发布后监控中的位置，以及官方建议与人工流程结合使用。
