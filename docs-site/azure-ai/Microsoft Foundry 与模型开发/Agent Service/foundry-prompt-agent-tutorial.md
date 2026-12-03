---
title: 创建 prompt agent
slug: foundry-prompt-agent-tutorial
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
read_scope: 正文已读
---

# 创建 prompt agent

用 Python SDK 创建一个提示词智能体，并完成一次多轮对话。提示词智能体由指令、模型和工具声明式定义，由平台运行，无需维护应用代码或容器。

## 前置条件

- 一个 Foundry 项目，并且项目中已部署一个可用的模型。示例中的模型部署名需与项目中的实际部署一致。
- 项目已连接 Application Insights，并且你有权限读取追踪数据。连接步骤见 [官方快速入门](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)。
- 已安装 Python，并能运行 `pip` 和 `az` 命令。
- 对项目具有 Foundry User 角色，创建和调用智能体需要它。

## 步骤

1. 在 Foundry 门户的欢迎页复制项目端点，格式为 `https://<资源名>.services.ai.azure.com/api/projects/<项目名>`。
2. 安装 `azure-ai-projects` 和 `azure-identity`。SDK 兼容要求见官方快速入门。
3. 运行 `az login`，让 `DefaultAzureCredential` 使用当前登录身份。
4. 在代码示例中填入项目端点、智能体名称（例如 `MyAgent`）和模型部署名。
5. 调用 `create_version` 创建智能体版本，在 `definition` 中设置模型和指令（instructions）。
6. 创建会话（conversation），发送第一条问题，再在同一会话中发送追问。第二轮应能延续上一轮的上下文。

```bash
pip install azure-ai-projects azure-identity
az login
```

## 代码示例

示例改编自官方快速入门 [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent) 的 Python 创建和多轮对话部分。

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import PromptAgentDefinition

# Format: "https://resource_name.services.ai.azure.com/api/projects/project_name"
FOUNDRY_PROJECT_ENDPOINT = "your_project_endpoint"
FOUNDRY_AGENT_NAME = "your-agent-name"

# Create project client to call Foundry API
project = AIProjectClient(
    endpoint=FOUNDRY_PROJECT_ENDPOINT,
    credential=DefaultAzureCredential(),
)

# Create an agent with a model and instructions
agent = project.agents.create_version(
    agent_name=FOUNDRY_AGENT_NAME,
    definition=PromptAgentDefinition(
        model="gpt-5-mini",  # supports all Foundry direct models
        instructions="You are a helpful assistant that answers general questions",
    ),
)
print(f"Agent created (id: {agent.id}, name: {agent.name}, version: {agent.version})")

# Create a conversation and continue it with a follow-up question
openai = project.get_openai_client(agent_name=FOUNDRY_AGENT_NAME)
conversation = openai.conversations.create()

first_response = openai.responses.create(
    conversation=conversation.id,
    input="What is the size of France in square miles?",
)
print(first_response.output_text)

follow_up = openai.responses.create(
    conversation=conversation.id,
    input="And what is the capital city?",
)
print(follow_up.output_text)
```

运行前把 `your_project_endpoint` 和 `your-agent-name` 替换为实际值。官方示例把它们写成文件顶部的常量，不读取环境变量。`model` 填项目中已部署的模型部署名。

## 门户路径

不想写代码，可以在门户创建同一个提示词智能体：打开目标项目的 Agents 页面，选择 Build an agent，在创建对话框中指定模型和指令（例如“你是一个回答通用问题的助手”），然后创建智能体。创建后，可以看到智能体的名称和版本号。

## 参数

| 参数 | 含义 | 示例 |
| --- | --- | --- |
| 项目端点 | 指向 Foundry 项目的 API 地址 | `https://<资源名>.services.ai.azure.com/api/projects/<项目名>` |
| agent_name | 智能体名称。同名创建会生成新版本 | `MyAgent` |
| model | 项目中已部署的模型部署名 | 与门户“模型”页面中的部署名一致 |
| instructions | 智能体的行为指令 | “你是一个乐于助人的助手” |

## 验证

- 控制台输出智能体的 id、名称和版本号。
- 门户路径创建的智能体出现在 Agents 列表中。
- 第一轮回答针对首个问题。
- 第二轮追问（例如“那首都是哪里？”这类依赖上一轮的问题）能得到基于上下文的回答。
- 门户的追踪页面能看到本次调用记录。

## 常见问题

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 调用时出现接口不存在或参数不匹配的错误 | SDK 版本与示例不兼容 | 按官方快速入门安装兼容的 `azure-ai-projects` 版本 |
| 认证失败 | 未登录，或登录身份没有 Foundry User 角色 | 运行 `az login`，确认已分配 Foundry User 角色 |
| 找不到模型部署 | 模型部署名与脚本中的不一致 | 在门户的“模型”页面核对部署名 |
| 端点格式错误 | 误用了门户地址或资源地址 | 按 `api/projects/<项目名>` 格式重新复制 |
| 门户看不到追踪 | 未连接 Application Insights，或没有读取权限 | 完成 Application Insights 连接，并检查读取权限 |

## 清理

- 删除不再需要的会话和智能体版本，避免版本堆积。SDK 的删除方法见官方示例。
- 若资源组仅包含该示例创建的资源，可在 Azure 门户删除它。删除会移除组内全部资源，包括项目、模型部署和 Application Insights。

## 限制

- 本页只覆盖 Python SDK 和门户路径。C#、TypeScript、Java 和 REST 的步骤见 [官方快速入门](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)。

## 参考来源

- [Quickstart: Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)：前置条件、Python 步骤、示例代码、清理与排错。
- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：提示词智能体的定义与平台能力。
