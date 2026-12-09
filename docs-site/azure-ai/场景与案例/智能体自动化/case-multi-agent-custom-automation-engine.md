---
title: 多智能体自动化加速器：计划审批与人工澄清的实现案例
slug: case-multi-agent-custom-automation-engine
category: 场景与案例 > 智能体自动化
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: casebook
volatility: high
sources:
  - https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator
  - https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/DeploymentGuide.md
  - https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/ADR/002-foundry-iq-file-search-over-azure-ai-search.md
  - https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/ADR/003-reasoning-model-for-orchestrator-manager.md
  - https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/TRANSPARENCY_FAQ.md
  - https://learn.microsoft.com/en-us/agent-framework/
  - https://learn.microsoft.com/en-us/azure/ai-foundry/
  - https://learn.microsoft.com/azure/container-apps/
  - https://learn.microsoft.com/azure/cosmos-db/
  - https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview
  - https://prices.azure.com/api/retail/prices
read_scope: 正文已读（仓库 README、部署模板、团队配置、编排与工具代码、两份 ADR；未部署，未运行端到端测试，未逐文件审计）
---

# 多智能体自动化加速器：计划审批与人工澄清的实现案例

Multi-Agent-Custom-Automation-Engine-Solution-Accelerator 是微软开源的解决方案加速器。管理者智能体把用户的任务拆成计划，交给领域智能体执行。过程中有两个人工介入点：计划执行前由用户审批，智能体需要补充信息时向用户提问。本案例说明它的编排方式、人工介入点、数据接入与部署组件，帮助团队判断是否以它为起点。

## 场景

仓库面向跨部门的流程协作。README 归纳的问题有三类：多个部门之间的任务难以协调，复杂流程靠人工编排耗时，手工协调容易出错。仓库给出六个用例：营销发布计划、新员工入职、零售客户补救、RFP 评审、合同合规审查、营销内容生成。

以合同合规审查为例（示例）：法务或合规人员提交一份合同。摘要、风险与合规三个智能体分别读取合同和合规指引，管理者汇总结论。遇到信息不全的条款时，智能体向提交人提问，提交人在网页上回答后流程继续。

## 条件

典型的落地团队具备以下条件：

- 有 Azure 订阅，部署者能创建资源组和资源，并能做角色分配。README 指向 Azure 账户准备说明。
- 目标区域支持所用的模型服务、Azure AI Search 与语义排序，并有足够的模型配额。配额检查步骤见仓库的配额检查说明。
- 业务部门提供各团队智能体的职责、系统指令与数据文件。仓库示例的数据格式包括 CSV、JSON、PDF 与 DOCX。团队配置以 JSON 维护。
- 有人负责审批计划，并回答智能体的澄清问题。这些人需要熟悉业务规则。
- 上线前，安全团队应确定公网访问范围。仓库首页提醒，部分租户的安全策略会阻断公网访问，导致应用停止工作。遇到这种情况，可以改用仓库提供的 WAF 版本部署。
- 输入与输出只支持英文（见仓库的免责声明）。

## 方案

### 整体架构

![图：仓库的部署架构，包括前端网页、后端 API、MCP 服务、Foundry 模型与智能体服务、Foundry IQ、Azure AI Search、Cosmos DB 与存储（来源：仓库 README）](https://raw.githubusercontent.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/main/docs/images/readme/architecture.png)

| 组件 | 职责 |
| --- | --- |
| 前端网页（App Service） | 提供任务输入、计划审批与澄清问答的界面，通过 WebSocket 与后端通信 |
| 后端 API（Container Apps） | 运行编排流程，管理会话、团队配置与计划记录 |
| MCP 服务（Container Apps） | 提供智能体可调用的工具 |
| Foundry 项目与模型 | 承载聊天模型与推理模型，供智能体与管理者调用 |
| 文件检索与 Foundry IQ | 把文件放入向量存储，或通过知识库检索资料 |
| Azure AI Search | 部署模板中保留的搜索资源，供知识库与检索使用 |
| Azure Cosmos DB | 保存团队配置、计划与任务结果 |
| Azure Storage | 保存示例数据文件，供建立索引时读取 |
| Azure Container Registry | 保存前端与后端的容器镜像 |
| 托管标识 | 应用访问各项服务的身份，部署时分配所需角色 |

### 编排流程

仓库使用 Microsoft Agent Framework 的 Magentic 编排。一次任务的处理顺序如下：

1. 范围判断：制定计划之前，一个独立的分类调用判断任务是否属于当前团队的职责。超出范围时，管理者只生成一个待用户确认的步骤。确认后，流程直接返回超出范围的说明，不调用任何智能体。分类调用无法完成时，流程按正常路径继续。
2. 生成计划：管理者根据团队中各智能体的名称与职责拆出步骤。
3. 计划审批：计划先发送给用户。用户批准后执行；用户拒绝时，该计划从存储中删除，不会执行。
4. 逐步执行：管理者根据进度选择下一位发言的智能体。代码中的轮次上限默认为 30，停滞计数上限为 5。
5. 汇总：管理者判断请求是否已满足，并给出最终回答。

管理者可以使用与领域智能体分开配置的推理模型（见关键取舍）。推理模型初始化失败时，管理者回退到团队的模型，并记录一条警告。

### 人工介入点

- 计划审批：对应上文第 3 步。审批请求通过 WebSocket 发送到网页，用户的选择返回后端。
- 澄清提问：需要补充信息的智能体调用 `request_user_clarification` 工具。该工具设置为执行前需要审批，框架会暂停执行，后端把问题推送给用户。用户回答后，答案先写入后端，再批准工具调用，工具读取答案并返回给智能体。
- 其他工具审批：同一机制可用于设置了执行前审批的其他工具。

### 数据接入

团队配置决定每个智能体能访问哪些数据。同一团队里的智能体可以访问不同的数据：

| 接入方式 | 配置项 | 说明 |
| --- | --- | --- |
| 文件检索 | `use_file_search`、`vector_store_name` | 文件放入命名的向量存储，由文件检索工具查询 |
| 知识库 | `use_knowledge_base`、`knowledge_base_name` | 通过 MCP 工具访问 Foundry 知识库 |
| 工具箱 | `use_toolbox` | 把一组工具交给智能体使用 |
| 代码执行 | `coding_tools` | 启用代码解释器工具 |

仓库的两份文档对检索方式的描述不一致。README 仍把 Azure AI Search 作为向量检索组件。ADR-002 记录了一个更早的决定：用文件检索替换直接调用 AI Search 索引的做法，并从零售团队开始推广。当前团队配置中两种方式并存。以团队配置和代码为准。

### 团队与示例数据

仓库包含七个示例团队包，每个包有团队配置和示例数据：

| 团队包 | 智能体 | 数据 |
| --- | --- | --- |
| 零售客户成功 | CustomerDataAgent、OrderDataAgent、AnalysisRecommendationAgent | 客户资料、订单与退货记录等合成数据 |
| 合同合规审查 | ContractSummaryAgent、ContractRiskAgent、ContractComplianceAgent | 合规指引与合同样本 |
| RFP 评审 | RfpSummaryAgent、RfpRiskAgent、RfpComplianceAgent | RFP 合规指引、风险指引与应答样本 |
| 零售营销内容生成 | 六个智能体，含分诊、规划、研究、文案、图像与合规 | 产品数据与产品图片 |
| 人力资源 | HRHelperAgent、TechnicalSupportAgent | 未附示例数据，需按自身资料配置 |
| 产品营销 | ProductAgent、MarketingAgent | 未附示例数据，需按自身资料配置 |
| 示例包（书籍推荐） | TriageAgent、ResearcherAgent | 书籍示例数据 |

团队包可以替换。新增团队时，需要同时写团队配置、智能体的系统指令与数据。

### 部署

部署使用 Azure Developer CLI（azd）。仓库的部署入口包括 GitHub Codespaces、Dev Containers、VS Code Web 与本地环境。部署模板有 Bicep 与 AVM 两种实现，AVM 还分为标准版与 WAF 版。WAF 版默认开启监控、私有网络、扩展与冗余。

前端部署在 App Service，后端与 MCP 服务部署在 Container Apps。部署后的脚本会上传团队配置、建立向量存储并写入示例数据。

### 关键取舍

- 澄清方式：早期版本用代理智能体（UserInteractionAgent 加 MCP 提问工具）转交问题。当前版本改为在各领域智能体上挂一个审批工具。代码注释说明，这样可以减少跨智能体的历史记录泄露，也减少了组件数量。
- 管理者模型：ADR-003 记录，管理者与团队共用模型时，偶尔没有把问题转给澄清智能体，导致流程挂起，或在信息不足时继续执行并编造数据。决定为管理者单独配置推理模型，理由是多步条件路由与结构化 JSON 输出更稳定。ADR 没有给出改进前后的对比数据。
- 检索方式：文件检索省去了搜索资源和索引结构的单独配置，但需要验证文件检索在目标区域与数据量下的表现。

## 结果

仓库交付的是可部署的参考应用，不包含客户的运行数据。它提供的能力包括：

- 多智能体编排：计划生成、计划审批、逐步执行与汇总。
- 人工介入：计划审批与澄清提问，均在网页上完成。
- 范围判断：超出团队职责的请求在执行前被拦下。
- 数据接入：文件检索与知识库两种方式，按智能体配置。
- 七个示例团队包、示例数据与部署模板，可用于评估和改造。

仓库没有公开的准确率、耗时或成本数据。建议用业务中的真实任务验证以下几点：

- 生成的计划步骤是否覆盖实际流程，审批被拒绝后的处理是否符合预期。
- 澄清问题的数量是否合理，回答是否被正确用于后续步骤。
- 超出范围的请求能否被识别，误判的比例是多少。
- 检索结果与最终回答是否一致，来源能否核对。
- 每个任务的轮次、耗时与模型调用次数，用于估算成本。

## 成本模块

价格为 2026-12-08 的 Azure 公开零售价，币种美元，区域为美国东部（eastus），未税、未折扣的按需价，来源为 [Azure 零售价接口](https://prices.azure.com/api/retail/prices)。用量为示例假设，用于比较各项的量级。实际费用以 [Azure 定价计算器](https://azure.microsoft.com/pricing/calculator) 或合同为准。

示例假设如下：

- 每月 2,000 个任务。每个任务由管理者调用 10 次（计划 1 次、进度判断 8 次、汇总 1 次），每次输入 4,000 个 token，输出 1,200 个 token（输出含推理 token）。
- 每个任务调用领域智能体 6 次，每次输入 6,000 个 token（含检索片段），输出 600 个 token。每个任务检索 4 次，共 8,000 次语义排序查询。
- 管理者使用默认的 gpt-5.4-mini，领域智能体使用示例团队配置中的 gpt-5.4-mini。不计缓存命中，属于上限估算。
- 后端与 MCP 服务各为 2 vCPU、4 GiB，最小副本数为 1，全月运行。Container Apps 按全月活跃计费，属于上限估算；空闲时段的单价较低，实际费用低于此估算。
- 前端 App Service 为 B3（Linux）1 个实例，全月运行。
- AI Search 为 Basic 1 个单位。部署模板的语义排序默认为 free，超出免费额度的查询需改为标准计划，本估算按标准计划计算，每月前 1,000 次查询免费，其余 7,000 次计费。
- Cosmos DB 无服务器计费，每月 200 万 RU，即每个任务约 1,000 RU。
- Blob 热层存储 5 GB，容器注册表为 Basic 1 个，存储 5 GB，日志摄入 5 GB（未扣减每账户的免费额度）。

| 成本项 | 计量单位 | 单价（美元） | 月用量（示例） | 月费用（美元） |
| --- | --- | --- | --- | --- |
| 管理者模型输入（gpt-5.4-mini，全球标准） | 每 100 万 token | 0.75 | 80 百万 token | 60.00 |
| 管理者模型输出（gpt-5.4-mini，全球标准） | 每 100 万 token | 4.50 | 24 百万 token | 108.00 |
| 领域智能体模型输入（gpt-5.4-mini，全球标准） | 每 100 万 token | 0.75 | 72 百万 token | 54.00 |
| 领域智能体模型输出（gpt-5.4-mini，全球标准） | 每 100 万 token | 4.50 | 7.2 百万 token | 32.40 |
| 前端 App Service B3（Linux，1 实例） | 每小时 | 0.067 | 730 小时 | 48.91 |
| 后端 Container Apps vCPU（活跃） | 每 vCPU 秒 | 0.000024 | 5,256,000 vCPU 秒 | 126.14 |
| 后端 Container Apps 内存（活跃） | 每 GiB 秒 | 0.000003 | 10,512,000 GiB 秒 | 31.54 |
| MCP 服务 Container Apps vCPU（活跃） | 每 vCPU 秒 | 0.000024 | 5,256,000 vCPU 秒 | 126.14 |
| MCP 服务 Container Apps 内存（活跃） | 每 GiB 秒 | 0.000003 | 10,512,000 GiB 秒 | 31.54 |
| Container Apps 请求 | 每 100 万次请求 | 0.40 | 0.2 百万次 | 0.08 |
| AI Search Basic（1 单位） | 每单位每小时 | 0.101 | 730 小时 | 73.73 |
| AI Search 语义排序（标准计划） | 每 1,000 次查询 | 1.00 | 7,000 次计费查询 | 7.00 |
| Cosmos DB 无服务器请求单位 | 每 100 万 RU | 0.25 | 2 百万 RU | 0.50 |
| 容器注册表 Basic | 每单位每天 | 0.1666 | 30.42 天 | 5.07 |
| 容器注册表存储 | 每 GB 每月 | 0.10 | 5 GB | 0.50 |
| Blob 存储热层 LRS | 每 GB 每月 | 0.0208 | 5 GB | 0.10 |
| 日志分析摄入 | 每 GB | 2.30 | 5 GB | 11.50 |
| **合计（17 项，取两位小数）** | | | | **717.15** |

费用结构：

- 模型调用合计 254.40 美元，占 35.5%。管理者的输出占管理者费用的 64%，这部分与轮次数和计划长度直接相关。
- 后端与 MCP 容器应用合计 315.44 美元，占 44.0%。它是上限估算，受空闲时长影响最大。
- AI Search 合计 80.73 美元，占 11.3%，按单位全月计费，与任务数关系较小。
- 前端 App Service 为 48.91 美元，占 6.8%。
- 其余项合计 17.67 美元，占 2.5%。

敏感性：

- 每增加 1,000 个任务，费用约增加 131.45 美元，其中模型 127.20 美元、语义排序 4.00 美元、Cosmos DB 0.25 美元。
- 若领域智能体改用 GPT-5.4（全球标准，输入 2.50、输出 15.00 美元每 100 万 token），模型费用增加约 201.60 美元，合计约 918.75 美元。

以下项目未计入合计：

- 文件检索的向量存储。仓库使用的文件检索在价格接口中有 0.10 美元每 GB 每天的计量，但它是否适用于本案例的代理调用，应以定价页为准。按 1 GB 估算，约为每月 3 美元，量级很小。
- 图像生成模型。只有营销内容生成团队的图像智能体会调用，本估算未计入。
- 代码中另有一个 gpt-5.4 部署，本估算未计其调用量。
- Cosmos DB 无服务器存储、网络出口流量、备份，以及超出默认保留期的日志费用。
- 预留实例、承诺折扣与协议价。

可以参考的降本方式：

- 管理者的输出 token 占模型费用的较大部分。限制轮次上限（代码默认 30）与计划步骤数，可直接减少这部分。
- 领域智能体的输入主要来自检索片段。减少每次返回的片段数，可以降低输入费用。
- 把后端与 MCP 服务的最小副本数设为 0，空闲时段不计费，但首次请求会有冷启动延迟。改动前需测试对网页会话的影响。
- 部署后按实际任务数与 token 替换示例假设，并在成本管理中设置预算与告警。

## 限制

- 仓库声明本版本为概念验证，不用于商业用途或分发，不保证质量、性能与可用性。
- 仓库的数据为合成数据，输出需由人工判断。README 的免责声明对此有完整说明。
- 检索方式在 README 与 ADR 中的描述不一致，以当前代码与团队配置为准。
- 编排的检查点与澄清答案保存在进程内存中。容器重启或多实例运行时，进行中的任务可能丢失或无法继续。这是按代码推断的结论，未运行验证。
- 范围判断失败时流程继续执行，此时超出范围的请求可能进入计划阶段。
- 代码中有对框架的补丁（`patches` 目录）。升级 Agent Framework 时，需要重新核对这些补丁是否仍然需要。
- 部署在公网访问下运行。如果租户策略阻断公网访问，应按部署指南选择网络方案。
- 本案例基于仓库内容整理，未部署，未运行端到端测试，也未逐文件审计。
- 上线前，按仓库的[透明度说明](https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/TRANSPARENCY_FAQ.md) 与 Agent 服务的透明度说明评估风险。

## 相关页面

- [单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)：判断任务是否需要多个智能体。
- [MCP 概念](https://docs.lunalight.top/article/mcp-concepts)：仓库中 MCP 服务与知识库工具的背景。
- [智能体工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection)：工具权限与审批的防护思路。
- [智能体可靠性运行手册](https://docs.lunalight.top/article/agents-reliability-runbook)：重试、失败处理与排错。
- [FDE 智能体概念验证](https://docs.lunalight.top/article/fde-agent-poc)：在客户环境中验证智能体的方法。
- [FDE 智能体上线前评审](https://docs.lunalight.top/article/fde-agent-prelaunch-review)：上线前的检查项。
- [评测人工复核操作规程](https://docs.lunalight.top/article/eval-human-review-sop)：人工审核的做法。
- [追踪与监控](https://docs.lunalight.top/article/foundry-tracing-monitoring)：观察多智能体运行过程的手段。
- [对话代理加速器案例](https://docs.lunalight.top/article/case-language-openai-conversational-agent)：同类客户服务场景的路由实现。
- [四类场景的选型对比](https://docs.lunalight.top/article/scenario-comparison)：判断问题属于哪类场景。
- [FDE 交付案例收录规范](https://docs.lunalight.top/article/fde-casebook-admission)：案例的字段与收录要求。

## 参考来源

- [仓库 README](https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator)：场景、用例、部署入口与免责声明。
- [部署指南](https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/DeploymentGuide.md)：部署入口与部署方式的选择。
- [ADR-002：文件检索替换 AI Search 直接调用](https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/ADR/002-foundry-iq-file-search-over-azure-ai-search.md)：检索方式的决定与推广范围。
- [ADR-003：管理者使用单独的推理模型](https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/ADR/003-reasoning-model-for-orchestrator-manager.md)：管理者模型的决定与回退方式。
- [透明度说明](https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/blob/main/docs/TRANSPARENCY_FAQ.md)：仓库的负责任 AI 说明。
- [Agent Framework 文档](https://learn.microsoft.com/en-us/agent-framework/)：编排与工具调用的框架背景。
- [Azure AI Foundry 文档](https://learn.microsoft.com/en-us/azure/ai-foundry/)：模型、知识库与智能体服务。
- [Azure Container Apps 文档](https://learn.microsoft.com/azure/container-apps/)：后端与 MCP 服务的托管方式。
- [Azure Cosmos DB 文档](https://learn.microsoft.com/azure/cosmos-db/)：团队配置与计划记录的存储。
- [托管标识概述](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)：应用访问服务的身份方式。
- [Azure 零售价接口](https://prices.azure.com/api/retail/prices)：成本模块的价格来源。
