---
title: Toolbox 与工具
slug: foundry-toolbox
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-11-27
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/toolbox
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
read_scope: 正文已读
---

# Toolbox 与工具

Toolbox 将一组智能体工具集中定义，并通过一个 MCP 兼容端点提供给多个智能体。多个智能体需要复用工具时，可比较 Toolbox、直接集成与函数调用的边界。创建和接入的步骤见 [为 agent 添加工具](https://docs.lunalight.top/article/foundry-add-agent-tools)。

## 问题背景

每个智能体各自接入工具时，工具定义、凭据、刷新逻辑和治理规则都要重复配置。智能体增多后，容易出现重复实现和不一致。同一个智能体如果同时接入知识库、REST API、长时间运行的智能体、技能和 MCP 服务器，就会有多套认证方式和负责团队，维护成本很高。

![Toolbox 集成前：每个智能体各自接入工具（来源：What is Toolbox in Microsoft Foundry?）](https://learn.microsoft.com/en-us/azure/foundry/agents/media/tools/toolbox/toolbox-before.png)

Toolbox 把工具集定义一次。多个智能体通过同一个端点接入：

![Toolbox 架构：多个智能体通过同一个 MCP 兼容端点接入工具（来源：What is Toolbox in Microsoft Foundry?）](https://learn.microsoft.com/en-us/azure/foundry/agents/media/tools/toolbox/toolbox-architecture.png)

## 核心概念

| 概念 | 说明 |
| --- | --- |
| 工具集（Toolbox） | 一组经过挑选的工具，对外暴露为单一的 MCP 兼容端点 |
| 消费端点（consumer endpoint） | 智能体连接的地址，始终指向工具集的默认版本 |
| 开发端点（developer endpoint） | 指向某个指定版本的地址，用于提升为默认版本之前的测试 |
| 版本（version） | 每次创建都生成一个不可变的快照。新建工具集的第一个版本自动成为默认版本，之后的版本需要手动提升 |
| 工具搜索（Tool search） | 默认隐藏工具定义，只暴露 `tool_search` 和 `call_tool` 两个元工具，减少上下文占用 |
| 技能（Skills） | 把可复用的多步骤流程打包为可调用的能力。技能版本不可变 |

## 生命周期

| 环节 | 作用 |
| --- | --- |
| 构建 | 创建可复用的工具集和技能，集中配置认证，团队之间共享 |
| 发现 | 工具搜索让智能体在运行时找到相关工具，减少无关工具占用的 token |
| 消费 | 智能体连接同一个 MCP 端点，无需为每个智能体写集成代码 |
| 治理 | 在工具集级别统一设置认证、授权、护栏、观测和版本管理 |

## 认证方式

| 方式 | 说明 |
| --- | --- |
| 密钥认证 | 适用于通过密钥访问的工具 |
| Microsoft Entra（智能体或项目的托管标识） | 运行时由工具集注入凭据，并刷新令牌 |
| OAuth 身份透传（On-Behalf-Of） | 以发起请求的用户身份访问下游资源 |
| 无认证 | 只在合适的场景使用 |

## 选择方式

三种接入方式各有边界。判断顺序是：工具能否放进 Toolbox，是否需要被多个智能体共用，工具是否必须在应用本地执行。

| 场景 | 选择 | 理由 | 不适用或需要权衡的情况 |
| --- | --- | --- | --- |
| 多个智能体共用同一批工具，需要集中认证、治理和版本管理 | Toolbox | 一个端点。提升默认版本后，智能体代码和部署无需改动 | 工具须为 Toolbox 支持的类型。默认版本的变更会影响所有使用该端点的智能体 |
| 只有一个智能体使用一个工具，或工具只能直接集成 | 直接集成（智能体的工具配置） | 配置少，见效快 | 凭据和配置由每个智能体各自维护。多个智能体时容易不一致 |
| 工具逻辑在应用本地执行，例如查询内部系统或做计算 | 函数调用（客户端执行） | 执行在应用内，不需要把工具放到平台侧 | 函数不能放入 Toolbox。函数定义随智能体定义维护。通用流程见 [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling) |

工具越多，每个工具定义消耗的输入 token 越多，占用模型的上下文，选择的准确率也会下降。Toolbox 的工具搜索通过隐藏定义、只暴露两个元工具来缓解这一问题。它适合工具较多、又需要多个智能体共用的场景。

## 版本与发布

1. 在工具集中创建新版本。
2. 用该版本的开发端点测试工具列表和一次调用。
3. 测试通过后，把该版本提升为默认版本。消费端点自动指向新的默认版本，智能体代码和部署无需改动。
4. 出现问题时，把之前的版本重新 publish 为默认版本即可回退。

```bash
azd ai toolbox versions list <工具集名>
azd ai toolbox publish <工具集名> <版本号> --no-prompt
```

当前的默认版本不能直接删除。需要先把另一个版本提升为默认版本。

## 工具支持范围

支持的工具清单，以及每个工具能否放入 Toolbox、能否直接集成到智能体，以官方页面的“Supported tools”一节为准，见 [What is Toolbox in Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview)。

函数调用（客户端执行）不能放入 Toolbox，见上一节的选择方式。

## 限制

- 工具集、工具搜索、技能及各工具的区域和模型支持范围，以官方页面为准。
- 配额、价格，以及工具集治理和护栏的细节，以官方页面为准。

## 参考来源

- [What is Toolbox in Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview)：Toolbox 的核心概念、生命周期、认证方式与工具支持范围。
- [Create and manage a toolbox in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/toolbox)：版本创建、提升与回退的命令和 SDK 步骤。
- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：工具与工具集在 Agent Service 中的位置。
