---
title: 验证阶段模板包
slug: fde-template-poc
category: FDE企业AI落地与交付 > 交付模板与工具箱
type: Post
status: Published
last_synced_at: 2026-12-03
content_role: reference-card
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
read_scope: 仅元数据
---

# 验证阶段模板包

第 3 阶段（验证）的三个模板分别规定 PoC（概念验证）的范围、验收标准和评测结论。范围说明书定义要验证什么，验收标准定义怎样算通过，评测报告记录实际结果。三者按这个顺序使用：先定范围与标准，再运行样本。结果出来后不得事后修改通过条件。

## 使用说明

| 模板 | 用途 | 填写时点 | 责任人 |
| --- | --- | --- | --- |
| PoC 范围说明书 | 确定验证边界、时间盒与退出条件 | 验证开始前 | FDE 与业务负责人 |
| PoC 验收标准 | 定义每个指标的测量方法与通过条件 | 范围说明书定稿后，样本运行前 | 业务负责人与 FDE |
| 评测报告 | 记录运行结果、失败样本与限制 | 每次评测运行后 | FDE 与评测负责人 |

目标值由业务负责人确认，项目团队提出，不由 FDE 单方填写。每次运行只改一个变量，并把改动写入评测报告的变更记录。

## 模板一：PoC 范围说明书

| 字段 | 填写要求 |
| --- | --- |
| 背景 | 要解决的业务问题与现有做法 |
| 假设 | 本次验证要证明或否定的一到三个假设，每条写清输入、输出与判定方法，并由业务负责人书面确认 |
| 范围内 | 要验证的功能、数据来源与用户 |
| 范围外 | 明确不做的功能、数据源与用户群，范围外的需求放入 Pilot（试点）待办 |
| 样本 | 样本来源、数量、脱敏方式与访问授权，覆盖常见问题、边界问题和无答案问题。样本构建方法见下文参考来源。 |
| 测试用户 | 角色、人数与参与时段，参与时间已写入其周计划 |
| 时间盒 | 起止日期与周期，在立项时由项目填写，并由业务负责人确认 |
| 交付物 | 演示环境、评测报告、失败样本分类表、范围变更记录，列出负责人与交付日期 |
| 退出条件 | 继续：关键假设达到门槛，且失败样本已分类；调整：部分假设未达门槛，失败原因集中在可修复的环节；终止：假设不成立，或样本与权限无法满足 |
| 负责人 | FDE、业务负责人、应用负责人 |

价值假设、样本授权、测试用户参与时间、时间盒与退出条件在启动前完成。启动第一周只补充范围与样本细节。之后的范围变更记入范围变更记录，由业务负责人批准。

## 模板二：PoC 验收标准

每个指标占一行，指标名称取自[AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)的指标表，七个字段都要填写。下表以知识问答场景为例，项目按业务类型从指标表中选取，可增减行。

| 指标 | 定义 | 目标 | 测量方法 | 样本 | 通过条件 | 失败处理 |
| --- | --- | --- | --- | --- | --- | --- |
| 检索命中率 | 标注的相关段落进入候选结果的比例 | 由业务负责人确认，项目团队提出 | 对每条测试问题检查相关段落是否出现在前 K 条结果中（K 为返回条数，立项时确定） | 固定测试集 | 达到目标 | 检查切分、索引与检索参数，记入调整项，不修改阈值 |
| 回答有据率 | 答案中的关键结论能被引用段落支持的比例 | 由业务负责人确认，项目团队提出 | 人工或评测工具逐条核验引用与结论的对应关系 | 同一测试集 | 达到目标 | 检查检索范围与权限过滤，记入调整项 |
| 人工转接率 | 需要转给人工处理的任务占全部任务的比例 | 由业务负责人确认，项目团队提出 | 统计转接事件与任务总数 | 典型任务子集 | 不高于目标 | 按转接原因分类，记入调整项 |
| 单任务成本 | 完成一次任务所需的模型、检索与运行成本 | 由业务负责人确认，项目团队提出 | 按调用明细与成本数据折算到单次任务 | 典型任务子集 | 不高于目标 | 缩减上下文或调用次数，重新测量 |

越权与拒答、响应延迟和安全测试不计入上表的指标，按[成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)的验收方法单列为门槛。未达门槛的项目不进入 Pilot。

| 门槛 | 测量方法 | 通过条件 | 失败处理 |
| --- | --- | --- | --- |
| 越权与拒答测试 | 包括越权访问与超出范围的问题，对照拒答规则逐条判定 | 越权用例全部被拒绝，应拒答的问题被正确拒答 | 调整权限过滤或拒答规则后重新运行 |
| 响应延迟 | 记录每次请求的耗时，统计均值与高分位，在与生产相近的环境中测量 | 高分位响应时间达到立项时写明的门槛 | 定位耗时环节，逐段优化后重新测量 |
| 安全测试 | 越权访问、提示注入、敏感信息泄露等用例，结果单列报告 | 安全用例结果单列，未通过项须有处理结论后才能进入 Pilot | 按[红队测试](https://docs.lunalight.top/article/eval-red-teaming)的方法复测，不计入功能指标 |

指标的定义与测量方法见 [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)。人工判定的操作要求见 [人工评测操作规程](https://docs.lunalight.top/article/eval-human-review-sop)。

## 模板三：评测报告

| 字段 | 填写要求 |
| --- | --- |
| 样例集编号 | 样例集的编号与生成日期，样本内容不写入报告 |
| 运行时间 | 运行的开始与结束时间，运行环境与部署名称 |
| 结论 | 每个验收指标与门槛的实际结果、是否通过、与目标的差距 |
| 失败样本 | 样本编号、失败类别（检索、生成、权限、工具调用）、人工判定意见 |
| 限制 | 样本未覆盖的场景、未测试的用户群、评测方法的局限 |
| 变更记录 | 相对上一次运行改动的变量，例如模型、提示词、检索参数或样本 |

评测报告只写结论与样本编号，不包含客户的原始数据。评测结果进入上线决策的规则见 [上线门禁](https://docs.lunalight.top/article/eval-release-gates)。

## 限制

- 三个模板与失败处理规则是本栏目的工作方法，不是行业标准。样本量与统计方法在立项时按任务风险确定。
- 评测功能的操作步骤以官方页面为准。[Microsoft Foundry 概览](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry) 说明平台的整体结构，运行评测的操作见 [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)。
- 安全测试的判定方法以[红队测试](https://docs.lunalight.top/article/eval-red-teaming)为准，本模板只记录其结论与未通过项的处理。

## 相关页面

- [PoC 的范围控制与时间盒](https://docs.lunalight.top/article/fde-poc-scope-timebox)：范围说明书中时间盒与退出条件的写法。
- [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)：验收标准的指标选择与基线对比。
- [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)：样例集的构建、覆盖与脱敏方法。
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)：验收指标的定义与测量方式。
- [人工评测操作规程](https://docs.lunalight.top/article/eval-human-review-sop)：人工判定的流程与记录要求。
- [上线门禁](https://docs.lunalight.top/article/eval-release-gates)：评测结论进入上线决策的规则。
- [运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)：运行评测的操作入口。

## 参考来源

- [Microsoft Foundry 概览](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)：平台的整体结构。
- [生成式 AI 应用评测](https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-generative-ai-app)：生成式 AI 应用评测的官方说明。
