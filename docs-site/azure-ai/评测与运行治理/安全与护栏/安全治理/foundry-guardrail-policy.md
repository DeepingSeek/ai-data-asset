---
title: 护栏策略
slug: foundry-guardrail-policy
category: 评测与运行治理 > 安全与护栏 > 安全治理
type: Post
status: Published
last_synced_at: 2026-11-29
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails
  - https://learn.microsoft.com/en-us/azure/foundry/guardrails/default-safety-policies
  - https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-compliance-security
  - https://ncv.microsoft.com/uEfCgnITdR
  - https://aka.ms/AOAIGovModifyContentFilter
read_scope: 正文已读
content_role: runbook
volatility: high
---

# 护栏策略

在 Foundry 中创建由控制项组成的护栏（每个控制项指定一种风险、检测位置（干预点）与响应动作），并把护栏分配给模型部署或智能体后生效。

## 解决的典型问题

- 护栏在哪里创建，怎样分配给模型或智能体？见“配置与分配”。
- 智能体能使用哪些控制项？见“智能体护栏”与“风险适用范围”。
- 默认护栏开启了哪些检测？见“默认值”。

## 前提

- Azure 订阅、Foundry 项目，以及项目中至少一个模型部署。
- 配置护栏需要 Foundry Account Owner 或更高角色，作用于 Azure AI 资源。该角色的旧名称为 Azure AI Account Owner。

## 配置与分配

1. 进入 Foundry 项目，选择右上角的 Build 菜单，再选择左侧的 Guardrails 页面。
2. 点击右上角的 Create Guardrail。在 Step 1 中选择风险，选择干预点与动作，点击 Add control 加入控制项。
3. 点击 Next 进入 Step 2，点击 Add agents 或 Add models 选择对象，然后点击 Save。
4. 点击 Next 进入 Review，为护栏命名，点击 Create。
5. 用 Playground 测试护栏。分配后护栏立即改变安全行为，测试应使用非生产的模型或智能体。

其他分配方式：

- 在模型或智能体的 Playground 中，于 Guardrails 区域点击 Manage，再选择 Assign a new guardrail。新护栏立即生效。
- 通过 REST 或基础设施即代码配置时，在部署上设置 `raiPolicyName` 属性。护栏在 Azure 资源管理器中以 RAI policy 资源表示。
- 调用时通过 `x-policy-id` 请求头指定护栏，它会覆盖部署级的护栏配置。图像输入场景不支持请求级指定，此时使用默认护栏。

## 智能体护栏

1. 新建护栏并添加控制项。智能体可用的干预点为用户输入、工具调用、工具响应与输出。
2. 智能体的动作只能选择 Annotate and block。
3. 需要检查智能体的任务一致性时，添加 Task Adherence 控制。
4. 把护栏分配给智能体。未分配自定义护栏的智能体继承底层模型部署的护栏；分配自定义护栏后，该护栏完全覆盖模型部署的护栏。
5. 按“验证”一节测试。

![图：智能体护栏的继承与覆盖分支，以及智能体可用的四个干预点](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-guardrail-policy-01.png)

## 验证

- 构造一个示例场景（非官方示例）：用户只要求查看日历事件，但智能体计划调用的是清除事件的工具。预期 Task Adherence 或工具调用控制给出检测结果。
- 检查请求结果：被拦截的输入返回 HTTP 400 且错误码为 `content_filter`；被拦截的输出可能返回 `finish_reason` 为 `content_filter` 的已过滤补全。
- 构造正常请求（如查看日历），结果应为未检测到风险，确认没有误拦。
- 在工具返回的内容中放入一条无关指令，确认工具响应干预点能识别。
- 确认文档攻击控制已显式开启。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 智能体上某些控制项不生效 | 控制项使用的风险对智能体不适用（如 Spotlighting、Groundedness），或智能体仍在使用模型部署的护栏 | 为智能体分配自定义护栏；需要在智能体上生效的检测改用智能体适用的风险 |
| 工具调用或工具返回未被扫描 | 未配置工具调用或工具响应干预点；项目中相关功能未启用 | 补充对应干预点的控制项，并确认项目已启用 Foundry Agent Service 相关功能 |
| 正常调用被误拦 | 阻止级别过高，或分类模型误判 | 调整阻止级别，用正常样本回归测试；持续误报联系 Azure 支持 |
| 文档内注入未被识别 | 文档攻击检测默认关闭 | 显式开启文档攻击控制 |
| 请求返回 InvalidContentFilterPolicy | `x-policy-id` 请求头中的护栏名称不存在 | 在 Guardrails 页面检查名称 |

## 清理与维护

- Microsoft.DefaultV2 不能编辑。需要不同的控制项时，创建自定义护栏。
- 删除护栏前，先把它分配的模型或智能体改为其他护栏，或移除分配。

## 概念与适用范围

| 概念 | 含义 |
| --- | --- |
| 护栏（guardrail） | 一组命名的控制项，可分配给一个或多个模型部署与智能体 |
| 控制项（control） | 一种风险、一组干预点与一个动作 |
| 干预点（intervention point） | 检测风险的位置：用户输入、输出、工具调用与工具响应。工具调用与工具响应只适用于智能体 |

### 风险适用范围

| 风险 | 模型 | 智能体 |
| --- | --- | --- |
| 内容危害（仇恨、性内容、自伤、暴力） | 适用 | 适用 |
| 用户提示攻击 | 适用 | 适用 |
| 间接攻击（文档中的指令） | 适用 | 适用 |
| 受保护材料（文本与代码） | 适用 | 适用 |
| 个人身份信息（PII） | 适用 | 适用 |
| Groundedness（有据性） | 适用 | 不适用 |
| Spotlighting（文档标记） | 适用 | 不适用 |
| Task Adherence（任务一致性） | 适用 | 适用 |

智能体不适用的控制项即使加入护栏，也不对该智能体生效，但仍对使用同一护栏的模型生效。

### 阻止级别与 Off 的审批

内容危害类控制项的阻止级别为 Off、Low、Medium 或 High。各级别的拦截范围见 [阻止级别配置](https://docs.lunalight.top/article/content-safety-block-levels)。

内容危害类控制项在输出侧设为 Off，需要先获批：

1. 通过官方表单申请修改护栏：[Limited Access Review: Modified Guardrails](https://ncv.microsoft.com/uEfCgnITdR)。Azure 政府客户使用 [Azure Government 申请表](https://aka.ms/AOAIGovModifyContentFilter)。
2. 获批后，才能在输出侧把内容危害类控制项设为 Off。未获批时，输出侧不能设为 Off。

### 策略检查

护栏相关的合规要求在 Foundry 门户的 Manage > Compliance 页面中查看。切换到 Policy 页签，再用 Area 筛选条件选择 Safety guardrails。

## 参数

| 设置 | 位置 | 可选值 | 说明 |
| --- | --- | --- | --- |
| 干预点 | 控制项 | 用户输入、输出、工具调用、工具响应 | 工具调用与工具响应只适用于智能体 |
| 动作 | 控制项 | Annotate、Annotate and block | Annotate 只返回检测结果、不过滤内容，只适用于模型；智能体只支持 Annotate and block |
| 阻止级别 | 内容危害类风险 | Off、Low、Medium、High | 见 [阻止级别配置](https://docs.lunalight.top/article/content-safety-block-levels) |

## 默认值

默认护栏 Microsoft.DefaultV2 包含这些设置：

- 四类内容危害（仇恨、性内容、暴力、自伤）的阻止级别为 Medium，同时评估用户输入与模型输出。
- 用户提示攻击检测默认开启，只评估用户输入。
- 受保护材料检测（文本与代码）作用于模型输出。
- 文档攻击检测默认关闭，需要显式开启。

被拦截的输入返回错误响应，被拦截的输出可能返回已过滤的补全内容。

## 相关页面

- 内容安全能力与选型：[内容安全概览](https://docs.lunalight.top/article/content-safety-overview)
- 同组治理页面：[负责任 AI 与内容安全治理](https://docs.lunalight.top/article/responsible-ai-governance)、[OWASP LLM Top 10 对照](https://docs.lunalight.top/article/security-owasp-llm-top10)、[安全基线](https://docs.lunalight.top/article/arch-security-baseline)
- 提示注入的检测范围与边界：[Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)
- 工具盘点与最小权限：[工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection)

## 限制

- 控制项的适用范围、干预点与智能体覆盖范围会变化，以 [护栏概览](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview) 为准。
- Compliance 页面不替代 Azure Policy 的评估。策略的配置、评估与执行仍由相关服务完成，见 [合规页面](https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-compliance-security)。
- 分类模型会产生误报与漏报，见 [默认安全策略](https://learn.microsoft.com/en-us/azure/foundry/guardrails/default-safety-policies)。

## 参考来源

- [Guardrails and controls overview in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview)：风险与干预点的适用范围、动作、智能体护栏的覆盖关系，以及输出侧 Off 的审批要求。
- [How to configure guardrails and controls in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails)：Build 菜单路径、创建与分配步骤、REST 与 raiPolicyName 配置、x-policy-id 的请求级指定，以及删除与默认护栏的规则。
- [Default safety policies in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/guardrails/default-safety-policies)：默认护栏的阻止级别、评估对象与文档攻击检测的默认状态。
- [Monitor AI governance and compliance in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-manage-compliance-security)：Manage > Compliance 页面与 Policy 页签。
- [Limited Access Review: Modified Guardrails](https://ncv.microsoft.com/uEfCgnITdR)：输出侧把内容危害类控制项设为 Off 的获批申请表。
- [Azure Government - Request Modified Content Filtering](https://aka.ms/AOAIGovModifyContentFilter)：Azure 政府客户的获批申请表。
