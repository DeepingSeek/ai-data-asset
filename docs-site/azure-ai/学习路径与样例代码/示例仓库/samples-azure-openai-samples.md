---
title: Azure-Samples/openai：Azure OpenAI 与 Foundry 样例导览
slug: samples-azure-openai-samples
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: reference-card
volatility: high
sources:
  - https://github.com/Azure-Samples/openai
  - https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples
  - https://github.com/Azure-Samples/openai/tree/main/Basic_Samples
  - https://github.com/Azure-Samples/openai/tree/main/End_to_end_Solutions
  - https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples/sales_analyst
  - https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples/release_manager
  - https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples/document_generator
read_scope: 正文已读（仓库 README、三个样例目录的列表，以及三个重点子项目的 README 与架构图，经网页摘要与图片读取；各子项目的 SETUP.md 与代码未打开，未运行样例）
---

# Azure-Samples/openai：Azure OpenAI 与 Foundry 样例导览

Azure-Samples/openai 收录 Azure OpenAI 服务、Microsoft Foundry 与智能体方案的样例。README 将 `Agent_Based_Samples` 标为推荐，将 `Basic_Samples` 与 `End_to_end_Solutions` 标为旧版。选样例时先按下表确定目录，再进入该目录的 README 确认安装与运行步骤。

## 解决的典型问题

- 三个目录各包含什么，应优先看哪一个？见“目录与状态”。
- 智能体方案需要哪些前提？见“运行前提”。
- 旧版目录中的样例还能参考吗？见“旧版目录”。

## 目录与状态

| 目录 | README 中的状态 | 内容 |
| --- | --- | --- |
| `Agent_Based_Samples` | 推荐 | 智能体方案的起步模板、说明与代码 |
| `Basic_Samples` | 旧版 | 小型代码片段，可加入现有项目 |
| `End_to_end_Solutions` | 旧版 | 面向特定用例与行业场景的完整方案，附工作流与参考架构 |

## 推荐方案：Agent_Based_Samples

| 子目录 | README 中的用途 |
| --- | --- |
| `customer_assist` | 面向客户支持场景的多智能体架构 |
| `release_manager` | 用智能体从多个数据源汇集数据，支持发布管理 |
| `sales_analyst` | 分析销售与营收趋势，找出改进机会 |
| `market_research_analyst` | 面向市场情报的端到端研究方案 |
| `document_generator` | 连接 GitHub Copilot 与组织的知识体系，生成文档 |

## 重点子项目

三个子项目的 README 都附有架构图，并指向各自的 `SETUP.md` 作为安装指南。README 没有列出具体运行步骤，因此下面的组成与数据流依架构图与 README 摘要写出。

### Sales Analyst：销售与营收趋势分析

适用于销售分析员或销售经理提出“哪些区域和产品的营收变化最大，应如何改进”这类问题。README 设定两个角色：全球销售经理可查看美国与印度的数据，国家销售经理只能查看美国的数据。示例数据为合成数据，许可为 CDLA。

组成与数据流：

- Semantic Kernel Agent Framework 编排智能体，Azure OpenAI 提供模型。
- Azure Databricks Genie 访问结构化与非结构化数据，按角色的 RBAC 限定范围。架构图显示 Orchestrator 以 OBO 令牌交换的方式，代表当前用户访问 Databricks。
- Grounding with Bing Search 补充外部市场信息。Foundry Agent Tools 中的 Code Interpreter 与 Bing 检索由 Orchestrator 调用，图表经 Azure Storage 返回前端。
- Azure AI Content Safety 检查输入与输出，Application Insights 记录遥测。

![Sales Analyst 架构图（来源：Azure-Samples/openai 的 Sales Analyst 目录）](https://raw.githubusercontent.com/Azure-Samples/openai/main/Agent_Based_Samples/sales_analyst/src/solution_accelerators/sales_analyst/docs/images/sales_analyst_architecture_diagram.png)

README 说明该样例仅用于公开数据或自有数据，不用于机密的第三方数据。与数据分析场景的对应关系见 [数据分析助手](https://docs.lunalight.top/article/scenario-data-analysis-assistant)。详细案例见 [Sales Analyst：销售数据自然语言分析的实现案例](https://docs.lunalight.top/article/case-sales-analyst-agent)。

### Release Manager Assistant：发布管理

适用于发布经理在同一界面中完成发布计划、就绪评估、依赖映射、干系人通知和发布后分析。

组成与数据流：

- Release Manager Orchestrator 生成并执行计划，调度 JIRA Agent、DevOps Agent、Visualization Agent 与 Notifications Agent。
- 插件层连接 JIRA、DevOps（MySQL 与 API）与 Microsoft Graph，其中 Graph 用于邮件通知。
- Session Manager 维护用户会话与 WebSocket 连接。Azure Redis 保存会话队列与配置。Microsoft Entra ID、Key Vault、Content Safety 与 API Management 提供身份、密钥与安全防护。
- 评估分为端到端的夜间运行与本地评估，两者都使用 Foundry Eval SDK。

![Release Manager Assistant 架构图（来源：Azure-Samples/openai 的 Release Manager 目录）](https://raw.githubusercontent.com/Azure-Samples/openai/main/Agent_Based_Samples/release_manager/src/solution_accelerators/release_manager/ReleaseManagerAssistant_Architecture.png)

运行前提包括 Azure 订阅（含 Azure OpenAI 与 Foundry）、JIRA 实例与 DevOps（MySQL 连接）实例、Python 与 Docker。邮件通知需要单独完成 README 指向的配置文档。

### Document Generator：从工作项与文档生成设计文稿

适用于在 VS Code 的 GitHub Copilot 中生成设计文稿或研讨会材料。开发者或项目经理提出需求后，Copilot 通过 MCP 服务器取回数据，再生成 Markdown 文件。

组成与数据流：

- Azure DevOps MCP Server 获取工作项与提交信息。
- SharePoint MCP Server 通过 Foundry 的 SharePoint 工具检索文档。
- Foundry MCP Server 列出智能体评估器与模型目录。
- Microsoft Learn Docs MCP Server 作为远程服务，检索 Microsoft Learn 文档。
- 运行日志与遥测写入 Log Analytics 与 Application Insights。

![Document Generator 架构图（来源：Azure-Samples/openai 的 Document Generator 目录）](https://raw.githubusercontent.com/Azure-Samples/openai/main/Agent_Based_Samples/document_generator/src/solution_accelerators/document_generator/docs/images/document_generator_architecture.png)

每个数据源的集成都是可选的，按需要的数据源配置即可。

## 运行前提

- Azure 账号。README 链接到免费账号入口，并提示新用户会获得一些免费额度。
- Azure OpenAI 服务的访问权限。README 指向访问申请的说明。
- Azure AI Foundry 资源。智能体方案需要，设置步骤见 Foundry 官方文档。
- 模型部署。README 以 GPT-4、GPT-3.5 Turbo、DALL-E 与 Whisper 为例，可用模型以官方页面为准。
- 开发工具与语言版本。README 未列出，以各方案目录中的安装说明为准。
- 费用与清理。README 未写明，需在各方案目录中确认。

## 旧版目录

两个目录标为旧版，只在需要查找代码片段或参考历史方案时使用。

`Basic_Samples` 的子目录按调用的能力划分，包括 `AAD_Integration`、`Chat`、`Completions`、`DALL-E`、`Data`、`Datastores`、`Embeddings`、`Functions`、`LangChain`、`Whisper`。其中 `DALL-E`、`Datastores`、`Whisper` 下另有 `dotnet/csharp` 子目录。

`End_to_end_Solutions` 的子目录包括 `AOAISearchDemo`、`AOAIVirtualAssistant/src`、`Call_center_intelligence`、`EnterpriseChatGPT_WithAzSearch`、`EnterpriseChatGPT_WithRediSearch`、`Enterprise_logging`、`InsightsGenerator`、`Load Balance and Utilize Quota Limits`、`Speech_to_Speech_Chat`。目录页将其中几项显示为外部链接，进入前需以链接目标为准。

## 限制

- README 自述为 work in progress，内容会频繁更新。
- 智能体样例是加速开发的起步模板。使用前需审查全部资源，并在自身场景中测试智能体行为。部分方案可能受法律或监管要求约束、需要许可，或不适合所有行业。使用者需对由样例生成的智能体与输出负责。
- 上线前参阅微软负责任 AI 指南与原则。
- README 未列出费用说明、清理步骤、支持渠道与 Python、Node.js 版本要求。仓库页标识为 MIT 许可证。
- 目录页的列表有截断，子目录清单可能不完整。

## 相关页面

- [开源项目索引（RAG、Agent、评测）](https://docs.lunalight.top/article/samples-open-source-index)：同一仓库的一行概述，以及其他样例仓库的前置与清理提示。
- [azureai-samples：Azure AI 官方示例仓库导览](https://docs.lunalight.top/article/samples-azureai-samples)：官方示例集合的分组与目录。
- [单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)：对照 `Agent_Based_Samples` 中的多智能体方案。
- [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：对照智能体方案的基础步骤。
- [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)：对照 Release Manager 与 Document Generator 的工具调用方式。
- [评测发布门槛](https://docs.lunalight.top/article/eval-release-gates)：对照方案中的夜间运行与评估环节。
- [Azure AI 官方与社区入口](https://docs.lunalight.top/article/azure-ai-official-search-entries)：官方文档与社区的入口。

## 参考来源

- [Azure-Samples/openai 仓库](https://github.com/Azure-Samples/openai)：仓库简介、三个样例目录的状态标签、免责声明与 MIT 许可证标识。
- [Agent_Based_Samples 目录](https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples)：推荐方案的子目录名称。
- [Basic_Samples 目录](https://github.com/Azure-Samples/openai/tree/main/Basic_Samples)：代码片段的子目录名称。
- [End_to_end_Solutions 目录](https://github.com/Azure-Samples/openai/tree/main/End_to_end_Solutions)：完整方案的子目录名称。
- [Sales Analyst 目录](https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples/sales_analyst)：方案说明、角色与数据设定，以及架构图。
- [Release Manager 目录](https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples/release_manager)：方案说明、组件与前提，以及架构图。
- [Document Generator 目录](https://github.com/Azure-Samples/openai/tree/main/Agent_Based_Samples/document_generator)：方案说明、MCP 服务器组成，以及架构图。
