---
title: 使用者 AI 驾驭等级 H0 至 H5
slug: fde-human-ai-proficiency-levels
category: FDE企业AI落地与交付 > 需求发现与场景定义
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
read_scope: 正文已读
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/
---

使用者 AI 驾驭分为 H0 至 H5 六级，描述的是个人或团队能否安全、有效地使用 AI。H3 之后有三条互不排名的发展路径。

## 解决的典型问题

- 员工或团队现在处于哪一级。
- 普通知识工作者应当培训到哪一级。
- H4 和 H5 是否只属于技术专家。

## 驾驭能力的定义

使用者 AI 驾驭能力指个人或团队能否安全、有效地使用 AI，并把它转化为工作成果。评估的重点是能否正确选择、使用、控制、验证和改进 AI 辅助的工作方式。

下列能力不直接决定等级：会写复杂提示词、使用过多少 AI 工具、会不会编程、了解多少模型原理。

## 等级表

| 等级 | 名称 | 典型行为 | 发展重点 |
| --- | --- | --- | --- |
| H0 | 初识级 | 了解 AI 的基本用途和局限，尚不能稳定完成实际任务 | 基础认知、数据安全意识 |
| H1 | 会话级 | 用自然语言完成总结、翻译、修改文案等简单任务 | 结果核验，敏感数据保护 |
| H2 | 熟练级 | 结合工作背景、参考材料和输出要求稳定完成具体任务，并核验来源 | 场景化应用，多轮修正，风险识别 |
| H3 | 工作流级 | 把 AI 融入可复用的重复工作，使用批准的 Agent、模板或低代码自动化 | 流程复用与异常处理 |
| H4 | 设计级 | 判断哪些任务适合 AI，设计人机分工，识别风险节点，制定验收标准 | 方案设计与业务价值 |
| H5 | 优化级 | 基于业务指标持续评估与优化 AI 工作方式，推动跨团队复用 | 规模化运营与创新 |

H0 不代表能力差。部分岗位因业务要求、系统权限或合规限制而不使用 AI，这类情况不应被直接判定为能力不足。对普通知识工作者，H2 通常是合适的培训目标。

## H3 之后的三条发展路径

H4 与 H5 不只属于技术专家。三条路径属于不同的专业方向，互不排名：

- **应用构建路径。** H3 构建基础自动化，H4 设计 Agent 应用架构，H5 优化可靠性、成本与效果。
- **业务应用路径。** H3 复用 AI 工作流，H4 设计业务人机协作方案，H5 持续优化业务绩效。
- **治理管理路径。** H3 执行 AI 使用规范，H4 设计风险与审批机制，H5 持续优化治理体系。

例如，财务经理可以通过业务应用路径达到 H5，解决方案架构师可以通过应用构建路径达到 H5，安全负责人可以通过治理管理路径达到 H5。

![图：H0 至 H2 为通用的使用能力，H3 至 H5 分为应用构建、业务应用、治理管理三条路径](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/fde-human-ai-proficiency-levels-01.png)

## 相关页面

- [企业 AI 能力与成熟度诊断框架](https://docs.lunalight.top/article/fde-ai-maturity-framework)：三条主线的总览。
- [FDE 五层能力模型](https://docs.lunalight.top/article/fde-capability-model)：衡量 FDE 团队成员自身能力的模型。本页衡量的是客户的使用者，两者衡量的对象不同。
- [FDE 与相邻角色的职责边界](https://docs.lunalight.top/article/fde-roles-boundary)：项目中各角色的分工。
- [企业 AI 成熟度等级](https://docs.lunalight.top/article/fde-enterprise-ai-maturity-levels)：组织层面的采用与治理。

## 限制

驾驭等级描述的是工作方式上的能力，用于培训规划与岗位分工，不替代岗位绩效评估。等级的判断依据应记录在评估证据中，不以自我描述为准。

## 参考来源

- [AI adoption（Cloud Adoption Framework）](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/)：覆盖员工访问已批准的 AI 能力，并配合培训使用的组织做法，以及领导层推动采用的基础。本页的使用者分层以此为背景。
