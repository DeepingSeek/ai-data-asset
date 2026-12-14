---
title: 托管智能体（hosted agent）
slug: foundry-hosted-agent
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
  - https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent
read_scope: 正文已读
---

# 托管智能体（hosted agent）

托管智能体是你用代码（打包为容器）实现的智能体，运行在 Foundry Agent Service 上。智能体的逻辑和框架由你决定；端点、身份、扩缩容、会话状态和可观测性由平台托管。

## 为什么需要托管智能体

用开源框架构建智能体时，除了智能体逻辑，还要处理一批横切问题：容器化、Web 服务、安全、记忆持久化、扩缩容、埋点和版本回滚。在多云或异构环境里，这些工作更难。

托管智能体把这些工作交给平台。模型仍然来自 Foundry 模型目录，负责推理；编排由你的代码完成。这样开发者可以把精力放在智能体的行为上，而不是运行环境上。

## 什么时候选托管智能体

提示词智能体只通过指令、模型和工具配置定义，适合快速上线。下列需求出现时，应选择托管智能体：

- **自带代码**：使用 Agent Framework、LangGraph、Semantic Kernel 或自有代码，而不是只写提示词。
- **自定义协议**：接收 webhook，或处理非 OpenAI 格式的请求负载。
- **控制计算资源**：为智能体的沙箱指定 CPU 和内存。
- **有状态的工作负载**：文件和状态要跨多轮保留，通过 `$HOME` 和 `/files` 持久化。
- **长时间运行的任务**：处理中的工作在进程中断后仍能保留，并能把流式结果回放给重新连接的客户端。

各类智能体的对比见 [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)。

## 工作方式

![图：托管智能体的职责划分。客户端通过专属端点调用智能体（Responses、Invocations、Invocations（WebSocket）或 Activity 协议），经 Microsoft Entra ID 认证；沙箱内的代码由开发者负责，端点、身份、扩缩容和会话状态由平台负责（来源：Hosted agents in Foundry Agent Service）](https://learn.microsoft.com/en-us/azure/foundry/agents/media/hosted-agents/hosted-agent-architecture.svg)

部署时，你把智能体打包为容器镜像并推送到 Azure Container Registry。平台拉取镜像，为智能体分配专属的 Microsoft Entra ID（智能体身份），并暴露专属端点。

运行时，平台为每个会话分配计算资源，把请求路由到你的容器。容器内的代码可以用智能体身份调用 Foundry 模型、Toolbox 工具和下游 Azure 服务。

## 关键概念

### 会话、对话与状态存储

- **会话（session）**：带持久状态的逻辑会话，包括 `$HOME` 中的内容和通过 `/files` 端点上传的文件。平台按需分配计算资源；会话空闲后释放计算、保存状态，再次使用时恢复。
- **空闲超时**：每个智能体版本可设置 2 到 240 分钟，默认 15 分钟。会话超过 30 天没有活动，平台会永久删除它。
- **对话（conversation）**：Responses 协议下保存在 Foundry 中的对话历史（消息、工具调用和响应）。它独立于计算状态，同一对话可以从门户、API 或已发布的渠道访问。
- **状态存储（state store）**：平台不替你管理的应用状态，是一个持久的键值存储。它的条目在容器崩溃、重启或计算空闲释放后仍然保留。框架的检查点（如 LangGraph）也可以放在这里。

![图：一次请求的流程。客户端携带会话或对话 ID 发起请求，平台经 Microsoft Entra ID 认证并分配计算；沙箱恢复 $HOME 和 /files；空闲超时后平台释放计算并保存会话状态，下次请求时恢复到新的计算上（来源：Hosted agents in Foundry Agent Service）](https://learn.microsoft.com/en-us/azure/foundry/agents/media/hosted-agents/hosted-agent-request-flow.svg)

### 协议

托管智能体的容器可以提供 Responses、Invocations、Invocations（WebSocket）或原生 Activity 协议。一个智能体可以同时支持多个协议。

- 聊天、多轮问答和后台任务，优先用 **Responses**。平台负责对话历史、流式事件和会话生命周期。
- Webhook、非对话的批处理或抽取、自定义流式协议（如 AG-UI）用 **Invocations**。
- 实时语音用 **Invocations（WebSocket）**，建立一条持久的双向连接。
- 发布到 Teams 或 Microsoft 365 渠道时，用 **Activity** 处理渠道事件和卡片操作。

不确定时从 Responses 开始，之后可以再加 Invocations 端点。

![图：协议选择的决策树。聊天用 Responses，实时语音用 Invocations（WebSocket），渠道事件用 Activity，其他工作负载用 Invocations（来源：Hosted agents in Foundry Agent Service）](https://learn.microsoft.com/en-us/azure/foundry/agents/media/hosted-agents/hosted-agent-protocol-choice.svg)

### 身份

- 每个托管智能体在部署时自动获得专属的 Microsoft Entra ID（智能体身份）。运行时，智能体用它访问模型、工具和下游服务。
- 项目的托管身份由平台用于基础设施操作，例如从容器注册表拉取镜像。它不是智能体的运行身份。
- 智能体访问项目之外的资源（例如你自己的存储账户）时，需要手动为智能体身份分配 RBAC 角色。

### 版本

每次创建版本都会生成一个不可变的版本快照，包括镜像、资源分配、环境变量和协议配置。要更新智能体，需要部署新版本。端点一次只服务一个版本，所有流量都指向它，不支持在版本之间拆分流量。

### 可观测性与工具

- 平台会把 Application Insights 连接字符串注入容器。使用协议库的智能体默认输出 OpenTelemetry 追踪。
- 工具通过 Toolbox 的 MCP 端点接入，而不是直接写进智能体定义。见 [Toolbox 与工具](https://docs.lunalight.top/article/foundry-toolbox)。

## 计费与安全要点

- **按分配计费，不按实际使用计费**：运行时费用按每个活动会话分配的 CPU 和内存计算，而不是代码实际用掉的量。每个会话都是独立的沙箱，并发会话越多，费用越高。模型和工具的用量另计。
- **空闲时间仍计费**：在平台暂停沙箱之前，空闲的计算仍然计费。需要时可以手动停止会话，缩短计费时间。
- **安全**：不要把密钥放进镜像或环境变量，使用托管标识和连接，密钥放在托管的密钥存储中。非微软的工具或服务可能接收到数据，需要按它们的数据共享和保留政策评估。
- **上传与可信文件分开**：上传的文件写在会话的 `$HOME` 中。如果上传方不可信，不要从上传可写的路径自动加载代码或指令。

## 实操

官方教程按目录分组，以下入口按同样的分类列出，只做跳转，操作步骤以官方页面为准。



**快速入门（Quickstarts）**

- [Deploy your first agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)：部署第一个托管智能体。
- [Build and use a toolbox](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-toolbox-agent)：构建并使用工具箱。
- [Add Foundry IQ with a toolbox](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-foundry-iq-hosted-agent)：通过工具箱接入 Foundry IQ。
- [Add persistent memory](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-memory-hosted-agent)：添加持久记忆。
- [Evaluate an agent](https://learn.microsoft.com/en-us/azure/foundry/observability/quickstarts/quickstart-evaluate-hosted-agent)：评测智能体。
- [Optimize a hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-optimize-hosted-agent)：优化托管智能体。
- [Trace an agent](https://learn.microsoft.com/en-us/azure/foundry/observability/quickstarts/quickstart-tracing-hosted-agent)：追踪智能体。
- [Deploy your own code](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-deploy-own-code)：部署自有代码。
- [Continuous integration and deployment](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/set-up-cicd-hosted-agent)：接入 CI/CD。

**开发（Develop）**

- [Set up a project](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/init-agent-project)：初始化项目。
- [Author azure.yaml](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/author-azure-yaml)：编写 azure.yaml。
- [Host Microsoft Agent Framework agents](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/framework-hosted-agents)：托管 Agent Framework 智能体。
- [Host LangGraph agents](https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/langchain-hosted-agents)：托管 LangGraph 智能体。
- [Add a protocol adapter](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/add-protocol-adapter)：添加协议适配器。
- [Use a toolbox with a hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-hosted-agent)：在托管智能体中使用工具箱。
- [Set the model](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/update-hosted-agent-model)：设置模型。
- [Configure environment variables](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-hosted-agent-env-variables)：配置环境变量。
- [Deploy from source code](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-code)：从源代码部署。

**本地运行、测试与调试（Run, test, and debug）**

- [Run locally](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/run-hosted-agent-locally)：本地运行。
- [Invoke](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/invoke-hosted-agent)：调用智能体。
- [Test](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/test-hosted-agent)：测试。
- [Debug](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/debug-hosted-agent)：调试。
- [View logs](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/monitor-hosted-agent-logs)：查看日志。
- [Monitor agents in the dashboard](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/how-to-monitor-agents-dashboard)：在仪表板中监控。
- [Export telemetry with OpenTelemetry](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-hosted-agent-telemetry)：用 OpenTelemetry 导出遥测。
- [Isolate sessions per user](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/isolate-sessions-per-user)：按用户隔离会话。

**优化延迟（Optimize latency）**

- [Reduce startup latency](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/optimize-hosted-agent-latency)：降低启动延迟。
- [Enable memory snapshots](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-hosted-agent-memory-snapshots)：启用内存快照。

**构建长时间运行的智能体（Build long-running agents）**

- [Deploy a crash-resilient long-running agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-resilient-agent)：部署抗崩溃的长时间运行智能体。
- [Stream with reconnect](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/stream-with-reconnect)：断线重连的流式输出。
- [Add human-in-the-loop approval](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/add-human-in-the-loop)：加入人工审批。
- [Manage durable state](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-task-state)：管理持久状态。

**部署与运维（Deploy and operate）**

- [Deploy](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent)：部署。
- [Add hosted agent guardrails](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/add-hosted-agent-guardrails)：添加护栏。
- [Manage lifecycle](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-agent)：管理生命周期。
- [Sessions](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-sessions)：会话管理。
- [Manage costs](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-agent-costs)：费用管理。

**上线生产（Ship to production）**

- [Set up CI/CD](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/set-up-ci-cd-cli)：设置 CI/CD。
- [Deploy with Terraform](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-terraform)：用 Terraform 部署。
- [Promote releases and roll out versions](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-production)：发布与版本推进。
- [Deploy with a private container registry (ACR)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-private-azure-container-registry)：使用私有容器注册表部署。



## 相关页面

- [Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)：提示词、语音与托管智能体的选择。
- [Toolbox 与工具](https://docs.lunalight.top/article/foundry-toolbox)：托管智能体如何接入工具。
- [Agent 出站网络与防火墙](https://docs.lunalight.top/article/foundry-agent-network)：托管智能体的网络注入与出站控制。

## 参考来源

- [Hosted agents in Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents)：托管智能体的概念、协议、身份、会话状态、版本、计费与限制。
- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：三类智能体的定位与平台能力。
- [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)：azd 路径的部署与调用步骤。
