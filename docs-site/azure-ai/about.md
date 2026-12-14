---
title: 关于本文档
slug: about
category: ""
type: Page
status: Published
last_synced_at: 2026-12-10
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
  - https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services
  - https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code
read_scope: 正文已读
---

这个文档站用中文整理 Azure AI 的服务选型、Microsoft Foundry 开发、RAG、智能体、评测与治理，以及企业 AI 项目的交付方法，并包含 Microsoft 365 Copilot 与企业智能体的独立分支。不确定从哪里读时，按角色选一条阅读路径，路径中的每一步都是已发布的页面。

## 常见问题

- 第一次使用 Azure AI，先看哪个服务：[如何选择 Azure AI 服务](https://docs.lunalight.top/article/choose-azure-ai-service)
- 模型部署和容量怎么定：[部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)
- AI 项目怎样从 PoC 走到上线：[Demo、PoC、Pilot 与 Production](https://docs.lunalight.top/article/fde-demo-poc-pilot-production)

## 阅读路径

路径只决定阅读顺序。每一步都附一句说明，便于判断要不要读。

### Azure AI 新手路径

1. [如何选择 Azure AI 服务](https://docs.lunalight.top/article/choose-azure-ai-service)：先判断要解决的问题属于哪类能力。
2. [平台概览与能力地图](https://docs.lunalight.top/article/foundry-platform-overview)：了解 Microsoft Foundry 的组成与能力范围。
3. [用 Responses API 完成第一次模型调用](https://docs.lunalight.top/article/aoai-first-call)：完成第一次调用并看到结果。

### AI Engineer 路径

1. [用 Responses API 完成第一次模型调用](https://docs.lunalight.top/article/aoai-first-call)：确认环境并完成第一次调用。
2. [选择部署](https://docs.lunalight.top/article/foundry-choose-deployment)：决定模型的部署方式。
3. [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)：核对各部署类型的范围与限制。
4. [Responses API](https://docs.lunalight.top/article/aoai-responses-api)：查阅接口的参数与用法。
5. [函数调用](https://docs.lunalight.top/article/aoai-function-calling)：让模型调用自己的函数。

### Cloud Architect 路径

1. [企业 AI 参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)：了解企业级 AI 系统的组件与分层。
2. [安全基线](https://docs.lunalight.top/article/arch-security-baseline)：确定安全的起点。
3. [Landing zone 与 CAF](https://docs.lunalight.top/article/arch-landing-zone-caf)：规划订阅、区域与环境。
4. [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)：设计私有网络访问。
5. [不同预算下的部署方案](https://docs.lunalight.top/article/azure-ai-budget-deployment-strategy)：按预算比较部署方案。

### 企业 RAG 路径

1. [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：了解检索增强生成的组件与数据流。
2. [分块方案对比](https://docs.lunalight.top/article/rag-chunking-comparison)：选择文档切分方式。
3. [安全过滤（权限感知检索）](https://docs.lunalight.top/article/search-security-filter)：让检索结果遵守用户权限。
4. [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)：定义检索与答案的质量指标。
5. [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：对照一个完整场景。
6. [SimpleChat 企业知识问答实现案例](https://docs.lunalight.top/article/case-simplechat-knowledge-assistant)：查看开源项目的架构与部署路径。

### Agent 开发路径

1. [单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)：判断是否需要多个智能体。
2. [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)：比较不同 Agent 类型的能力。
3. [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：官方快速入门，完成第一个提示词智能体。
4. [智能体的组成与执行循环](https://docs.lunalight.top/article/agents-anatomy-loop)：理解智能体的运行机制。
5. [MCP 概念](https://docs.lunalight.top/article/mcp-concepts)：了解工具与上下文的接入协议。
6. [Agent 评测方法](https://docs.lunalight.top/article/eval-agent-methods)：为智能体设计评测。

### 安全与治理路径

1. [Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)：识别不可信输入带来的风险。
2. [工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection)：限制智能体的工具调用范围。
3. [负责任 AI 与内容安全治理](https://docs.lunalight.top/article/responsible-ai-governance)：建立治理框架。
4. [OWASP LLM Top 10 对照](https://docs.lunalight.top/article/security-owasp-llm-top10)：对照常见风险清单。
5. [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)：配置护栏规则。
6. [身份、RBAC 与策略](https://docs.lunalight.top/article/foundry-identity-rbac)：设计身份与权限。
7. [网络隔离](https://docs.lunalight.top/article/foundry-network-isolation)：设计网络边界。

### 成本与容量路径

1. [计费与成本](https://docs.lunalight.top/article/foundry-billing-cost)：了解计费方式。
2. [四类场景的成本与落地对比](https://docs.lunalight.top/article/scenario-comparison)：比较四类场景的成本结构、降本杠杆与落地复杂度。
3. [不同预算下的部署方案](https://docs.lunalight.top/article/azure-ai-budget-deployment-strategy)：按预算比较方案。
4. [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)：估算项目成本。
5. [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)：确认容量上限。

### FDE 项目路径

面向 FDE、解决方案架构师、实施团队和客户技术负责人。先读 [FDE 是什么](https://docs.lunalight.top/article/fde-what-is-fde)、[什么时候适合 FDE 模式](https://docs.lunalight.top/article/fde-when-to-use) 和 [FDE 与相邻角色的职责边界](https://docs.lunalight.top/article/fde-roles-boundary)，确定适用范围与分工，然后按项目阶段阅读：

1. [需求发现方法](https://docs.lunalight.top/article/fde-discovery-method)：先看业务流程，再定场景。
2. [企业 AI 场景筛选：价值、可行性与风险评分](https://docs.lunalight.top/article/fde-use-case-scoring)：用六个维度排出候选场景的先后。
3. [什么时候不应该使用生成式 AI、RAG 或 Agent](https://docs.lunalight.top/article/fde-when-not-ai)：先排除规则、搜索或报表就能解决的需求。
4. [AI 项目启动前的现状评估清单](https://docs.lunalight.top/article/fde-readiness-assessment)：检查启动前的身份、数据、网络与预算条件。
5. [Demo、PoC、Pilot 与 Production](https://docs.lunalight.top/article/fde-demo-poc-pilot-production)：四个阶段各自的目标与退出条件。
6. [企业 AI PoC 的范围控制与时间盒](https://docs.lunalight.top/article/fde-poc-scope-timebox)：把 PoC 限制在关键假设上。
7. [AI 项目的成功指标与验收标准](https://docs.lunalight.top/article/fde-success-metrics-acceptance)：用固定测试集与基线对比做验收。
8. [企业 RAG PoC：从样本文档到可验证答案](https://docs.lunalight.top/article/fde-rag-poc)：验证检索命中、引用与权限。
9. [从 PoC 到生产：Azure AI 解决方案的工程化差距](https://docs.lunalight.top/article/fde-poc-to-production-gap)：逐项确认进入生产前的工程差距。
10. [企业 AI 应用生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)：用十四项条目判断能否进入上线评审。
11. [上线评审与 Go/No-Go](https://docs.lunalight.top/article/fde-go-live-review)：按门禁顺序做上线决定。
12. [移交、Hypercare 与持续运营](https://docs.lunalight.top/article/fde-handover-hypercare)：把运维责任交给客户承接人。

上线后进入运营阶段。[企业 AI 应用的运行指标与 SLO](https://docs.lunalight.top/article/fde-operating-slo) 定义系统状态的判断口径，用户反馈与回归评测见 [用户反馈闭环](https://docs.lunalight.top/article/fde-feedback-loop)。

### 企业 AI 成熟度诊断路径

面向售前顾问、解决方案架构师和管理层，用于判断客户企业当前所处的位置，并决定下一步做什么：

1. [企业 AI 能力与成熟度诊断框架](https://docs.lunalight.top/article/fde-ai-maturity-framework)：三条主线与两项横向机制的总览。
2. [企业 AI 能力诊断的执行步骤与报告](https://docs.lunalight.top/article/fde-ai-maturity-diagnosis)：一级快速诊断、二级评估与证据要求。
3. [Agent 等级与能力矩阵](https://docs.lunalight.top/article/fde-agent-capability-levels)：判断 Agent 处于哪一级，依据是什么。
4. [使用者 AI 驾驭等级 H0 至 H5](https://docs.lunalight.top/article/fde-human-ai-proficiency-levels)：判断人员的使用能力。
5. [企业 AI 成熟度等级 E1 至 E5](https://docs.lunalight.top/article/fde-enterprise-ai-maturity-levels)：判断组织所处的阶段。
6. [AI 风险治理与生产准入](https://docs.lunalight.top/article/fde-ai-governance-production-gate)：判断场景能否进入生产。
7. [AI 业务价值与投资回报计算](https://docs.lunalight.top/article/fde-ai-value-roi)：判断投入是否值得继续。

### 售前与管理层路径

面向售前顾问与客户管理层，用于首次交流时的讲解。

1. [如何选择 Azure AI 服务](https://docs.lunalight.top/article/choose-azure-ai-service)：先判断需求属于哪类能力。
2. [什么时候不应该使用生成式 AI、RAG 或 Agent](https://docs.lunalight.top/article/fde-when-not-ai)：先排除不需要 AI 的需求。
3. [平台概览与能力地图](https://docs.lunalight.top/article/foundry-platform-overview)：了解 Microsoft Foundry 的组成与能力范围。
4. [概览与可用服务](https://docs.lunalight.top/article/foundry-tools-overview)：按类别查看预构建 AI 服务的服务地图，并找到对应的站内概览。
5. [FDE 与相邻角色的职责边界](https://docs.lunalight.top/article/fde-roles-boundary)：明确售前可以描述什么、不承诺什么。
6. [企业 AI 参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference)：查看四类边界与平台、客户的责任划分。
7. [Demo、PoC、Pilot 与 Production](https://docs.lunalight.top/article/fde-demo-poc-pilot-production)：四个阶段的目标与退出条件。
8. [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map)：客户问到 Copilot 时，区分购买 Copilot、Copilot Studio 与 Foundry 三条路径。

## 目录结构

本文档站按十一个一级组织内容。每个一级下有若干二级目录，二级下是具体页面。

| 一级 | 内容 | 入口页面 |
| --- | --- | --- |
| 开始 | 选择适合的 Azure AI 能力，三步跑通第一次调用 | [如何选择 Azure AI 服务](https://docs.lunalight.top/article/choose-azure-ai-service) |
| Microsoft Foundry 与模型开发 | 平台概览、模型选择与部署、模型调用与 API、Agent Service、资源与身份网络 | [平台概览与能力地图](https://docs.lunalight.top/article/foundry-platform-overview) |
| RAG 与知识工程 | 数据准备、RAG 架构、检索质量优化，以及 Azure AI Search 的索引、检索、权限与运维 | [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture) |
| 智能体工程 | 智能体的组成与运行循环、工具调用、编排、MCP 与 Skills、可靠性与安全边界 | [智能体的组成与执行循环](https://docs.lunalight.top/article/agents-anatomy-loop) |
| 专用 AI 服务 | 语音、翻译与语言、视觉、文档与内容理解 | [语音服务概览](https://docs.lunalight.top/article/speech-overview) |
| 评测与运行治理 | 应用与智能体评测、追踪与监控、安全与护栏、上线与事件处置 | [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods) |
| 架构与选型 | 企业参考架构、Landing Zone 与区域、成本与容量 | [企业参考架构](https://docs.lunalight.top/article/arch-enterprise-ai-reference) |
| FDE企业AI落地与交付 | FDE 方法与角色、需求发现、方案验证、生产就绪与上线、交付规划与项目治理、运营优化与持续改进、交付模板与工具箱 | [FDE 是什么](https://docs.lunalight.top/article/fde-what-is-fde) |
| 场景与案例 | 企业知识问答、数据分析、智能文档处理、客户服务分析、智能体自动化、场景对比与项目案例 | [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant) |
| 学习路径与样例代码 | 学习路线、示例仓库、官方与社区入口 | [学习路线（genai 课程）](https://docs.lunalight.top/article/learning-genai-course) |
| Microsoft 365 Copilot 与企业智能体 | 产品体系、数据准备、应用与智能体、安全治理、部署与采用 | [Microsoft 365 Copilot 产品体系与能力地图](https://docs.lunalight.top/article/m365-product-map) |

## 页面角色

每个页面的元数据标明它的角色，便于判断应该怎样阅读：

| 角色 | 用途 |
| --- | --- |
| 决策 | 帮助判断选哪个服务或哪种方案，并说明适用与不适用的条件 |
| 操作路线 | 按步骤完成一个任务，每步有预期结果 |
| 架构手册 | 说明场景或系统的组件、流程、失败模式与验收标准 |
| 参考卡 | 服务地图、参数、限制等可查阅的内容 |
| 案例 | 项目交付或开源实现的场景、条件、做法与有依据的结果 |
| 现场笔记 | 记录具体环境中的问题与处理方式 |

## 常用查阅入口

- [配额与速率限制](https://docs.lunalight.top/article/aoai-quotas-rate-limits)（Azure OpenAI）
- [部署类型与区域范围](https://docs.lunalight.top/article/foundry-deployment-types)（Microsoft Foundry）
- [Responses API](https://docs.lunalight.top/article/aoai-responses-api)（Azure OpenAI）
- [SDK 与项目](https://docs.lunalight.top/article/foundry-sdk-projects)（Microsoft Foundry）
- [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)（Microsoft Foundry）
- [网络与身份](https://docs.lunalight.top/article/search-network-identity)（Azure AI Search）
- [检索性能与测量](https://docs.lunalight.top/article/search-performance-tuning)（Azure AI Search）
- [安全基线](https://docs.lunalight.top/article/arch-security-baseline)（架构与选型）
- [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)（架构与选型）
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)（评测与运行治理）
- [OWASP LLM Top 10 对照](https://docs.lunalight.top/article/security-owasp-llm-top10)（评测与运行治理）
- [RAG 评测指标](https://docs.lunalight.top/article/rag-evaluation-metrics)（RAG 与知识工程）
- [FDE 与相邻角色的职责边界](https://docs.lunalight.top/article/fde-roles-boundary)（FDE 企业AI落地与交付）
- [生产就绪检查清单](https://docs.lunalight.top/article/fde-production-readiness-checklist)（FDE 企业AI落地与交付）
- [企业 AI 能力与成熟度诊断框架](https://docs.lunalight.top/article/fde-ai-maturity-framework)（FDE 企业AI落地与交付）
- [运行指标与 SLO](https://docs.lunalight.top/article/fde-operating-slo)（FDE 企业AI落地与交付）
- [发现阶段模板包](https://docs.lunalight.top/article/fde-template-discovery)（FDE 企业AI落地与交付）
- [开源项目索引（RAG、Agent、评测）](https://docs.lunalight.top/article/samples-open-source-index)（学习路径与样例代码）
- [azureai-samples：Azure AI 官方示例仓库导览](https://docs.lunalight.top/article/samples-azureai-samples)（学习路径与样例代码）
- [Azure-Samples/openai：Azure OpenAI 与 Foundry 样例导览](https://docs.lunalight.top/article/samples-azure-openai-samples)（学习路径与样例代码）
- [PhiCookBook：Phi 小型语言模型的实践样例导览](https://docs.lunalight.top/article/samples-phi-cookbook)（学习路径与样例代码）
- [openai-cookbook：OpenAI 官方示例与 Azure OpenAI 对照导览](https://docs.lunalight.top/article/samples-openai-cookbook)（学习路径与样例代码）
- [azure-search-openai-demo：RAG 聊天应用的实现案例](https://docs.lunalight.top/article/case-azure-search-rag-demo)（场景与案例 > 企业知识问答）
- [Contoso Creative Writer：多智能体写作助手的实现案例](https://docs.lunalight.top/article/case-contoso-creative-writer)（场景与案例 > 智能体自动化）
- [Sales Analyst：销售数据自然语言分析的实现案例](https://docs.lunalight.top/article/case-sales-analyst-agent)（场景与案例 > 数据分析与自然语言查询）
- [get-started-with-ai-agents：文件问答智能体的实现案例](https://docs.lunalight.top/article/case-get-started-ai-agents)（场景与案例 > 企业知识问答）
- [学习路线](https://docs.lunalight.top/article/learning-genai-course)（学习路径与样例代码）
- [Azure AI 官方与社区入口](https://docs.lunalight.top/article/azure-ai-official-search-entries)（学习路径与样例代码）
- [模型、区域与配额入口](https://docs.lunalight.top/article/azure-ai-models-region-quota-pricing-entries)（学习路径与样例代码）
- [Azure AI 项目常用门户与工具](https://docs.lunalight.top/article/azure-ai-portals-and-tools)（学习路径与样例代码）

## 版本与更新

- 最近更新：2026-12-10，新增售前与管理层阅读路径，入口页改为面向客户的导览；企业 AI 参考架构增加平台与客户的责任划分。
- 2026-12-08：新增企业 AI 能力与成熟度诊断框架，企业 RAG 阅读路径增加 SimpleChat 开源实现案例。
- 官方产品名、SDK 版本与门户入口变化较快。发现与官方页面不一致时，以官方页面为准。

## 参考来源

- [What is Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry)：平台定位与产品关系。
- [Foundry Tools 概述](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：服务范围与计费方式。
- [Foundry 快速入门（代码）](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code)：SDK 与项目的接入方式。
