---
title: 关于本文档
slug: about
category: ""
type: Page
status: Published
last_synced_at: 2026-12-03
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
  - https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services
  - https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code
read_scope: 正文已读
---

这个文档站用中文整理 Azure AI 的服务选型、Microsoft Foundry 开发、RAG、智能体、评测与治理，以及企业 AI 项目的交付方法。不确定从哪里读时，按角色选一条阅读路径，路径中的每一步都是已发布的页面。

## 常见问题

- 第一次使用 Azure AI，先看哪个服务：[如何选择 Azure AI 服务](开始/选择适合的%20Azure%20AI%20能力/choose-azure-ai-service.md)
- 模型部署和容量怎么定：[部署类型与区域范围](Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-deployment-types.md)
- AI 项目怎样从 PoC 走到上线：[Demo、PoC、Pilot 与 Production](FDE企业AI落地与交付/方案验证与价值评估/fde-demo-poc-pilot-production.md)

## 阅读路径

路径只决定阅读顺序。每一步都附一句说明，便于判断要不要读。

### Azure AI 新手路径

1. [如何选择 Azure AI 服务](开始/选择适合的%20Azure%20AI%20能力/choose-azure-ai-service.md)：先判断要解决的问题属于哪类能力。
2. [平台概览与能力地图](Microsoft%20Foundry%20与模型开发/平台概览/foundry-platform-overview.md)：了解 Microsoft Foundry 的组成与能力范围。
3. [用 Responses API 完成第一次模型调用](Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-first-call.md)：完成第一次调用并看到结果。

### AI Engineer 路径

1. [用 Responses API 完成第一次模型调用](Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-first-call.md)：确认环境并完成第一次调用。
2. [选择部署](Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-choose-deployment.md)：决定模型的部署方式。
3. [部署类型与区域范围](Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-deployment-types.md)：核对各部署类型的范围与限制。
4. [Responses API](Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-responses-api.md)：查阅接口的参数与用法。
5. [函数调用](Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-function-calling.md)：让模型调用自己的函数。

### Cloud Architect 路径

1. [企业 AI 参考架构](架构与选型/企业参考架构/arch-enterprise-ai-reference.md)：了解企业级 AI 系统的组件与分层。
2. [安全基线](评测与运行治理/安全与护栏/安全治理/arch-security-baseline.md)：确定安全的起点。
3. [Landing zone 与 CAF](架构与选型/Landing%20Zone%20与区域/arch-landing-zone-caf.md)：规划订阅、区域与环境。
4. [网络隔离](Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-network-isolation.md)：设计私有网络访问。
5. [不同预算下的部署方案](架构与选型/成本与容量/azure-ai-budget-deployment-strategy.md)：按预算比较部署方案。

### 企业 RAG 路径

1. [RAG 参考架构](RAG%20与知识工程/RAG%20架构/rag-reference-architecture.md)：了解检索增强生成的组件与数据流。
2. [分块方案对比](RAG%20与知识工程/数据准备/rag-chunking-comparison.md)：选择文档切分方式。
3. [安全过滤（权限感知检索）](RAG%20与知识工程/Azure%20AI%20Search/权限与网络/search-security-filter.md)：让检索结果遵守用户权限。
4. [RAG 评测指标](RAG%20与知识工程/检索质量优化/rag-evaluation-metrics.md)：定义检索与答案的质量指标。
5. [企业知识助手](场景与案例/企业知识问答/scenario-enterprise-knowledge-assistant.md)：对照一个完整场景。

### Agent 开发路径

1. [单 Agent 与多 Agent 选型](智能体工程/编排与多智能体/agents-single-vs-multi.md)：判断是否需要多个智能体。
2. [Agent 类型对比](Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-agent-types.md)：比较不同 Agent 类型的能力。
3. [创建 prompt agent](Microsoft%20Foundry%20与模型开发/Agent%20Service/foundry-prompt-agent-tutorial.md)：完成第一个提示词智能体。
4. [智能体的组成与执行循环](智能体工程/Agent%20设计与运行循环/agents-anatomy-loop.md)：理解智能体的运行机制。
5. [MCP 概念](智能体工程/MCP、A2A%20与%20Skills/mcp-concepts.md)：了解工具与上下文的接入协议。
6. [Agent 评测方法](评测与运行治理/应用与智能体评测/eval-agent-methods.md)：为智能体设计评测。

### 安全与治理路径

1. [Prompt Injection 与防护](智能体工程/可靠性与安全边界/security-prompt-injection.md)：识别不可信输入带来的风险。
2. [工具滥用防护](智能体工程/可靠性与安全边界/security-tool-abuse-protection.md)：限制智能体的工具调用范围。
3. [负责任 AI 与内容安全治理](评测与运行治理/安全与护栏/安全治理/responsible-ai-governance.md)：建立治理框架。
4. [OWASP LLM Top 10 对照](评测与运行治理/安全与护栏/安全治理/security-owasp-llm-top10.md)：对照常见风险清单。
5. [护栏策略](评测与运行治理/安全与护栏/安全治理/foundry-guardrail-policy.md)：配置护栏规则。
6. [身份、RBAC 与策略](Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-identity-rbac.md)：设计身份与权限。
7. [网络隔离](Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-network-isolation.md)：设计网络边界。

### 成本与容量路径

1. [计费与成本](Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-billing-cost.md)：了解计费方式。
2. [不同预算下的部署方案](架构与选型/成本与容量/azure-ai-budget-deployment-strategy.md)：按预算比较方案。
3. [成本估算方法](架构与选型/成本与容量/cost-estimation-method.md)：估算项目成本。
4. [配额与速率限制](Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-quotas-rate-limits.md)：确认容量上限。

### FDE 项目路径

面向 FDE、解决方案架构师、实施团队和客户技术负责人。先读 [FDE 是什么](FDE企业AI落地与交付/FDE%20方法与角色/fde-what-is-fde.md)、[什么时候适合 FDE 模式](FDE企业AI落地与交付/FDE%20方法与角色/fde-when-to-use.md) 和 [FDE 与相邻角色的职责边界](FDE企业AI落地与交付/FDE%20方法与角色/fde-roles-boundary.md)，确定适用范围与分工，然后按项目阶段阅读：

1. [需求发现方法](FDE企业AI落地与交付/需求发现与场景定义/fde-discovery-method.md)：先看业务流程，再定场景。
2. [企业 AI 场景筛选：价值、可行性与风险评分](FDE企业AI落地与交付/需求发现与场景定义/fde-use-case-scoring.md)：用六个维度排出候选场景的先后。
3. [什么时候不应该使用生成式 AI、RAG 或 Agent](FDE企业AI落地与交付/需求发现与场景定义/fde-when-not-ai.md)：先排除规则、搜索或报表就能解决的需求。
4. [AI 项目启动前的现状评估清单](FDE企业AI落地与交付/需求发现与场景定义/fde-readiness-assessment.md)：检查启动前的身份、数据、网络与预算条件。
5. [Demo、PoC、Pilot 与 Production](FDE企业AI落地与交付/方案验证与价值评估/fde-demo-poc-pilot-production.md)：四个阶段各自的目标与退出条件。
6. [企业 AI PoC 的范围控制与时间盒](FDE企业AI落地与交付/方案验证与价值评估/fde-poc-scope-timebox.md)：把 PoC 限制在关键假设上。
7. [AI 项目的成功指标与验收标准](FDE企业AI落地与交付/方案验证与价值评估/fde-success-metrics-acceptance.md)：用固定测试集与基线对比做验收。
8. [企业 RAG PoC：从样本文档到可验证答案](FDE企业AI落地与交付/方案验证与价值评估/fde-rag-poc.md)：验证检索命中、引用与权限。
9. [从 PoC 到生产：Azure AI 解决方案的工程化差距](FDE企业AI落地与交付/生产就绪与上线/fde-poc-to-production-gap.md)：逐项确认进入生产前的工程差距。
10. [企业 AI 应用生产就绪检查清单](FDE企业AI落地与交付/生产就绪与上线/fde-production-readiness-checklist.md)：用十四项条目判断能否进入上线评审。
11. [上线评审与 Go/No-Go](FDE企业AI落地与交付/生产就绪与上线/fde-go-live-review.md)：按门禁顺序做上线决定。
12. [移交、Hypercare 与持续运营](FDE企业AI落地与交付/交付规划与项目治理/fde-handover-hypercare.md)：把运维责任交给客户承接人。

上线后进入运营阶段。[企业 AI 应用的运行指标与 SLO](FDE企业AI落地与交付/运营优化与持续改进/fde-operating-slo.md) 定义系统状态的判断口径，用户反馈与回归评测见 [用户反馈闭环](FDE企业AI落地与交付/运营优化与持续改进/fde-feedback-loop.md)。

## 目录结构

本文档站按十个一级组织内容。每个一级下有若干二级目录，二级下是具体页面。

| 一级 | 内容 | 入口页面 |
| --- | --- | --- |
| 开始 | 选择适合的 Azure AI 能力，三步跑通第一次调用 | [如何选择 Azure AI 服务](开始/选择适合的%20Azure%20AI%20能力/choose-azure-ai-service.md) |
| Microsoft Foundry 与模型开发 | 平台概览、模型选择与部署、模型调用与 API、Agent Service、资源与身份网络 | [平台概览与能力地图](Microsoft%20Foundry%20与模型开发/平台概览/foundry-platform-overview.md) |
| RAG 与知识工程 | 数据准备、RAG 架构、检索质量优化，以及 Azure AI Search 的索引、检索、权限与运维 | [RAG 参考架构](RAG%20与知识工程/RAG%20架构/rag-reference-architecture.md) |
| 智能体工程 | 智能体的组成与运行循环、工具调用、编排、MCP 与 Skills、可靠性与安全边界 | [智能体的组成与执行循环](智能体工程/Agent%20设计与运行循环/agents-anatomy-loop.md) |
| 专用 AI 服务 | 语音、翻译与语言、视觉、文档与内容理解 | [语音服务概览](专用%20AI%20服务/语音、翻译与语言/语音服务/speech-overview.md) |
| 评测与运行治理 | 应用与智能体评测、追踪与监控、安全与护栏、上线与事件处置 | [评测指标与方法](评测与运行治理/应用与智能体评测/eval-metrics-methods.md) |
| 架构与选型 | 企业参考架构、Landing Zone 与区域、成本与容量 | [企业参考架构](架构与选型/企业参考架构/arch-enterprise-ai-reference.md) |
| FDE企业AI落地与交付 | FDE 方法与角色、需求发现、方案验证、生产就绪与上线、交付规划与项目治理、运营优化与持续改进、交付模板与工具箱 | [FDE 是什么](FDE企业AI落地与交付/FDE%20方法与角色/fde-what-is-fde.md) |
| 场景与案例 | 企业知识问答、数据分析与自然语言查询、智能文档处理、客户服务分析、场景对比；FDE 交付案例的收录规范 | [企业知识助手](场景与案例/企业知识问答/scenario-enterprise-knowledge-assistant.md) |
| MVP 实验室与资源 | 学习路线、示例仓库、官方与社区入口 | [学习路线（genai 课程）](MVP%20实验室与资源/学习路线/learning-genai-course.md) |

## 页面角色

每个页面的元数据标明它的角色，便于判断应该怎样阅读：

| 角色 | 用途 |
| --- | --- |
| 决策 | 帮助判断选哪个服务或哪种方案，并说明适用与不适用的条件 |
| 操作路线 | 按步骤完成一个任务，每步有预期结果 |
| 架构手册 | 说明场景或系统的组件、流程、失败模式与验收标准 |
| 参考卡 | 服务地图、参数、限制等可查阅的内容 |
| 案例 | 带条件、做法与结果的实践记录 |
| 现场笔记 | 记录具体环境中的问题与处理方式 |

## 常用查阅入口

- [配额与速率限制](Microsoft%20Foundry%20与模型开发/模型选择与部署/aoai-quotas-rate-limits.md)（Azure OpenAI）
- [部署类型与区域范围](Microsoft%20Foundry%20与模型开发/模型选择与部署/foundry-deployment-types.md)（Microsoft Foundry）
- [Responses API](Microsoft%20Foundry%20与模型开发/模型调用与%20API/aoai-responses-api.md)（Azure OpenAI）
- [SDK 与项目](Microsoft%20Foundry%20与模型开发/资源与开发工具/foundry-sdk-projects.md)（Microsoft Foundry）
- [护栏策略](评测与运行治理/安全与护栏/安全治理/foundry-guardrail-policy.md)（Microsoft Foundry）
- [网络与身份](RAG%20与知识工程/Azure%20AI%20Search/权限与网络/search-network-identity.md)（Azure AI Search）
- [检索性能与测量](RAG%20与知识工程/Azure%20AI%20Search/性能与运维/search-performance-tuning.md)（Azure AI Search）
- [安全基线](评测与运行治理/安全与护栏/安全治理/arch-security-baseline.md)（架构与选型）
- [成本估算方法](架构与选型/成本与容量/cost-estimation-method.md)（架构与选型）
- [评测指标与方法](评测与运行治理/应用与智能体评测/eval-metrics-methods.md)（评测与运行治理）
- [OWASP LLM Top 10 对照](评测与运行治理/安全与护栏/安全治理/security-owasp-llm-top10.md)（评测与运行治理）
- [RAG 评测指标](RAG%20与知识工程/检索质量优化/rag-evaluation-metrics.md)（RAG 与知识工程）
- [FDE 与相邻角色的职责边界](FDE企业AI落地与交付/FDE%20方法与角色/fde-roles-boundary.md)（FDE 企业AI落地与交付）
- [生产就绪检查清单](FDE企业AI落地与交付/生产就绪与上线/fde-production-readiness-checklist.md)（FDE 企业AI落地与交付）
- [运行指标与 SLO](FDE企业AI落地与交付/运营优化与持续改进/fde-operating-slo.md)（FDE 企业AI落地与交付）
- [发现阶段模板包](FDE企业AI落地与交付/交付模板与工具箱/fde-template-discovery.md)（FDE 企业AI落地与交付）
- [开源项目索引（RAG、Agent、评测）](MVP%20实验室与资源/示例仓库/samples-open-source-index.md)（MVP 实验室与资源）
- [学习路线](MVP%20实验室与资源/学习路线/learning-genai-course.md)（MVP 实验室与资源）
- [Azure AI 官方与社区入口](MVP%20实验室与资源/官方与社区入口/azure-ai-official-search-entries.md)（MVP 实验室与资源）
- [模型、区域与配额入口](MVP%20实验室与资源/官方与社区入口/azure-ai-models-region-quota-pricing-entries.md)（MVP 实验室与资源）
- [Azure AI 项目常用门户与工具](MVP%20实验室与资源/官方与社区入口/azure-ai-portals-and-tools.md)（MVP 实验室与资源）

## 写作约定

- 正文以中文为主，产品名与 API 名称保留英文。
- 每页末尾的“参考来源”只列公开链接，并说明各链接覆盖的内容。站内相关页面放在“相关页面”一节。
- 数字、价格、配额与区域等具体取值不在站内列出，以官方页面当期内容为准。
- 页面之间可以使用站内相对链接，指向同站的其他页面。
- 图片可以引用官方页面中的架构图或界面截图，并注明来源页面。站内自绘的图注明“（自绘）”。

## 版本与更新

- 最近更新：2026-12-03，新增「FDE企业AI落地与交付」一级，并同步更新目录与阅读路径。
- 官方产品名、SDK 版本与门户入口变化较快。发现与官方页面不一致时，以官方页面为准。

## 参考来源

- [What is Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)：平台定位与产品关系。
- [Foundry Tools 概述](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：服务范围与计费方式。
- [Foundry 快速入门（代码）](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code)：SDK 与项目的接入方式。
