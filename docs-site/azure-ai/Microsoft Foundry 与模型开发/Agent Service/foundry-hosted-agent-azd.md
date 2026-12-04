---
title: 部署 hosted agent（azd）
slug: foundry-hosted-agent-azd
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-11-28
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-agent
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
read_scope: 正文已读
---

# 部署 hosted agent（azd）

用 Azure Developer CLI（azd）初始化一个基础的托管智能体（hosted agent），完成本地运行、远程部署和调用，并知道如何回滚和删除。托管智能体的逻辑由开发者的代码和框架实现，平台负责托管端点、扩缩容和身份。

本页只覆盖 azd 路径。Python SDK、C#、VS Code 和编码助手路径未展开。

## 前置条件

- 有效的 Azure 订阅。
- 已有 Foundry 项目时，需要项目范围的 Foundry Project Manager 角色。需要新建项目时，需要资源组范围的 Owner 角色。完整的角色矩阵见 [快速入门](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)。
- 已安装 Foundry Dev Pack（包含 azd 和 Foundry 扩展）。没有使用 Dev Pack 时，执行 `azd ext install microsoft.foundry` 安装核心 Foundry 扩展。azd 与扩展的版本要求见 [安装 Azure Developer CLI 的 Foundry 扩展](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/install-cli-foundry-extensions)。
- 已登录 azd，已把 Application Insights 连接到项目，并且有权限读取云端追踪。

```bash
azd version
azd auth login
```

## 步骤

1. **初始化示例。** 在空目录中运行下面的初始化命令，选择“新建 Foundry 项目”或“使用已有项目”。
2. **检查配置。** 确认 `azure.yaml` 中的智能体名称和模型部署。Python 项目需要在服务的 `env` 中加入 `PYTHONNOUSERSITE: "1"`。
3. **预配资源。** 运行 `azd provision`，按 `azure.yaml` 创建缺失的资源，例如模型部署。
4. **本地测试。** 运行 `azd ai agent run`。它会创建虚拟环境、安装依赖、启动 `azure.yaml` 中定义的启动命令，并打开 Agent Inspector。本地服务监听 8088 端口。
5. **部署。** 运行 `azd deploy`。azd 把源码打包为 ZIP 上传，由 Foundry 在远端构建并部署。
6. **远程调用。** 运行 `azd ai agent invoke`。可以再运行 `azd ai agent monitor --follow` 查看容器日志。

```bash
azd ai agent init --template "https://github.com/microsoft-foundry/foundry-samples/blob/main/samples/python/hosted-agents/agent-framework/responses/01-basic/azure.yaml" --deploy-mode code --src .
azd provision
azd ai agent run
azd deploy
azd ai agent invoke "Write a haiku about deploying cloud applications."
azd ai agent monitor --follow
```

初始化时使用 `--src .`。之后所有 azd 命令都在该目录（含 `azure.yaml`）中执行。要复用已有的模型部署，在初始化命令中加入 `--model-deployment <已有部署名>`。

## 参数

| 参数或文件 | 作用 |
| --- | --- |
| `--deploy-mode code` | 以源码方式部署，由 Foundry 构建镜像 |
| `--src .` | 在当前目录初始化。后续命令都在该目录执行 |
| `--model-deployment <名称>` | 复用项目中已有的模型部署 |
| `--agent-name <名称>` | 指定智能体名称 |
| `azure.yaml` | 定义服务、启动命令、环境变量和资源 |

## 验证

| 步骤 | 检查点 |
| --- | --- |
| 初始化 | 当前目录出现 `azure.yaml` 和示例源码 |
| 预配 | 资源创建成功，没有报错 |
| 本地运行 | Agent Inspector 打开，本地对话有回复 |
| 部署 | 输出中有 Agent playground 链接和 Agent endpoint |
| 远程调用 | 返回一段俳句类的回复 |

## 常见问题

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| `azd ai agent init` 失败 | azd 版本低于要求，或扩展没有更新 | 运行 `azd version` 检查版本，按官方要求升级 |
| 认证失败 | 凭据过期 | 运行 `azd auth logout` 后重新 `azd auth login` |
| 远端构建失败 | `main.py` 或 `requirements.txt` 不在上传 zip 的根目录，或模型部署名不存在 | 检查源码结构和模型部署名 |
| 本地端口冲突 | 8088 端口被占用 | 关闭占用端口的进程 |
| Windows ARM64 本地构建失败 | 部分依赖（如 aiohttp、grpcio、cryptography、httptools）没有预编译 wheel | 跳过本地运行，直接 `azd deploy`，然后远程调用 |

## 回滚与删除

每次部署都会生成新的智能体版本，版本自动快照，可以回滚或比较。回滚和删除是两件事：回滚只改变端点指向的版本；删除会移除版本或资源，且不可恢复。

![图：回滚只切换端点指向的版本；禁用端点可停止服务并保留智能体；删除版本或智能体不可恢复；azd down 用于清理环境（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-hosted-agent-azd-01.png)

### 回滚到上一版本

1. 查看智能体当前端点指向的版本，记下上一个已验证的版本号。版本信息可以用 `azd ai agent show` 查看。
2. 把端点的版本选择规则改为该版本，使用一条 `FixedRatio` 规则，流量设为 100%。官方不支持在版本之间按比例拆分流量。
3. 用新会话验证回滚后的行为。正在运行的会话继续使用当前版本；空闲会话恢复时，会切换到端点当时选中的版本。若要让空闲会话继续使用原版本，把端点固定到该版本。

```bash
azd ai agent show
az rest --method PATCH \
    --url "<项目端点>/agents/<智能体名>?api-version=<API 版本，见官方页>" \
    --resource "https://ai.azure.com" \
    --headers "Content-Type=application/merge-patch+json" \
    --body '{"agent_endpoint": {"version_selector": {"version_selection_rules": [{"agent_version": "<上一个版本号>", "traffic_percentage": 100, "type": "FixedRatio"}]}, "protocol_configuration": {"responses": {}}}}'
```

上面的 `protocol_configuration` 需与智能体实际暴露的协议一致。删除版本或智能体不是回滚操作。要重新发布旧代码，恢复本地源码后执行 `azd deploy`，会生成一个新版本。

### 下线而不删除

禁用智能体端点可以让它停止服务，同时保留智能体和所有版本，之后可以重新启用。禁用期间，新请求返回 HTTP 403（错误码 `AgentDisabled`）。禁用和启用目前通过 REST API 或 Python SDK 操作，azd 没有单独的命令。

### 删除版本或整个智能体

```bash
azd ai agent delete <智能体名> --version <版本号>
azd ai agent delete <智能体名>
```

第一条只删除指定版本，第二条删除智能体及其全部版本。两者都会终止活动会话。在非交互环境中，需要加上 `--force` 作为确认，并显式指定 `--no-prompt`。

### 删除整个环境

```bash
azd down
```

- 如果环境是为本教程新建的项目，`azd down` 会删除项目资源组及其全部资源，执行时需要确认。
- 如果选择的是已有项目，`azd down` 不会删除该项目。需要手动删除本次创建的资源。

## 限制

- 本页的 azd 命令和输出描述尚未在真实环境中逐条执行核对。执行前以官方快速入门为准；遇到输出与官方不一致时，同样以官方为准。
- azd 的最低版本、区域、配额和计费，以 [快速入门](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent) 和 [Agent Service 概述](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) 为准。

## 参考来源

- [Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)：azd 路径的初始化、预配、本地运行、部署、调用与排错。
- [Manage hosted agents](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-agent)：版本查看、端点路由、禁用与启用、删除与日志。
- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：托管智能体的定义与平台能力。
