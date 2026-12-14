---
title: 为 agent 添加工具
slug: foundry-add-agent-tools
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/toolbox
  - https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview
  - https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol
read_scope: 正文已读
---

# 为 agent 添加工具

为 Foundry 智能体添加工具有两种途径。多个智能体共用一批工具时，使用 Toolbox。只给一个智能体加一个远程 MCP 服务器时，直接添加。函数调用的通用流程和安全要求，见 [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)。

## 前提

- 有 Foundry 项目。创建和测试智能体需要 Foundry User 角色。创建 MCP 项目连接还需要 Foundry Project Manager 角色。
- 已安装 Azure Developer CLI 和 Foundry 扩展（Toolbox 步骤需要）。安装方式和 azd 版本要求见 [安装 Azure Developer CLI 的 Foundry 扩展](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/install-cli-foundry-extensions)。
- 已确认所用区域对该工具和模型的支持情况，见官方页面。

## 选择方式

| 项目 | 方式一：Toolbox | 方式二：直接添加 MCP 工具 |
| --- | --- | --- |
| 复用 | 多个智能体共用同一个消费端点 | 绑定在单个智能体上 |
| 配置入口 | 工具集版本，可用 azd、SDK、REST 或 VS Code 扩展 | 智能体的工具配置 |
| 版本 | 新版本测试后手动提升为默认版本，智能体代码无需改动 | 随智能体定义变化 |
| 认证 | 集中在工具集中配置，支持 Entra 和 OAuth 身份透传等 | 通过项目连接配置 |
| 适用 | 多个智能体共用，需要集中治理 | 单个智能体，快速试用 |

判断规则：工具要被多个智能体共用、需要集中治理时，用 Toolbox。只有一个智能体使用时，直接添加。函数调用在客户端执行，不能放入 Toolbox，应按智能体工程中的函数调用说明实现。

![图：为智能体添加工具时，需要多个智能体共用、集中治理的用 Toolbox，只供单个智能体使用的直接添加远程 MCP 服务器；函数调用在客户端执行，不能放入 Toolbox](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-add-agent-tools-01.png)

## 方式一：Toolbox（适合共用）

![图：Toolbox 将工具、技能与智能体整理为一个兼容 MCP 的统一端点，左侧为智能体框架与运行环境，右侧为可接入的协议与工具类型，并提供发现与治理能力（来源：What is Toolbox in Microsoft Foundry?）](https://learn.microsoft.com/en-us/azure/foundry/agents/media/tools/toolbox/toolbox-architecture.png)

1. 为工具引用的凭据创建项目连接。每个凭据记录一次调用，参数随认证类型不同，见官方页面。
2. 编写工具集定义文件（YAML）。连接按名称引用，文件中不写凭据。
3. 创建工具集。第一个版本自动成为默认版本。
4. 复制消费端点，在托管智能体中以 MCP 工具接入。消费端点始终指向默认版本。端点格式见官方页面。
5. 验证：列出的工具与预期一致，并发送一条会触发目标工具的请求。

```bash
azd ext install microsoft.foundry
azd ai project set <项目端点>
azd ai connection create <连接名> <认证参数，见官方页面>
azd ai toolbox create <工具集名> --from-file ./toolbox.yaml
azd ai toolbox show <工具集名> --output json
```

`show` 的输出中包含所选版本的端点。新版本的测试和提升为默认版本的步骤，见 [Toolbox 与工具](https://docs.lunalight.top/article/foundry-toolbox)。

## 方式二：直接添加远程 MCP 服务器

1. 明确要接入的服务器和所需的工具。只选必要的子集。
2. 在智能体的工具配置中（门户的 Add Tools 目录）添加远程 MCP 服务器，填写端点。公有端点直接填写。私有端点需要私有网络和专用的 MCP 子网，见 [Agent 出站网络与防火墙](https://docs.lunalight.top/article/foundry-agent-network)。
3. 选择认证方式。凭据保存在项目连接中，不写入代码或文档。支持的认证类型见官方 MCP 页面。
4. 只勾选允许智能体使用的工具。`allowed_tools` 为空列表时表示允许全部工具，而不是不允许任何工具。
5. 对会写入、发送或删除数据的工具，把审批策略设为 `always`（`require_approval`）。收到 `mcp_approval_request` 后，核对服务器、工具和参数，再在同一会话中提交审批响应。自定义客户端需要实现这段交互。
6. 在 playground 中测试连通性、权限和行为，确认后再发布。

| 参数 | 说明 | 取值 |
| --- | --- | --- |
| 端点 | 远程 MCP 服务器的地址 | 公有或私有端点，要求见官方 MCP 页面 |
| 认证方式 | 通过项目连接配置凭据 | 支持的类型见官方 MCP 页面，包括密钥、Microsoft Entra 和 OAuth 身份透传 |
| 工具子集 | 允许智能体调用的工具（`allowed_tools`） | 按需勾选。空列表表示全部工具 |
| 审批策略 | 工具调用前是否需要人工确认（`require_approval`） | 高风险工具设为 `always` |

## 认证配置示例

两种示例都用 `azd ai connection create` 在项目中创建 `remote-tool` 类型的连接，工具通过连接名引用它。写法取自官方 [MCP 工具页面](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol) 的 `azd` 示例。

密钥认证（`custom-keys`），请求头 `Authorization` 携带令牌：

```bash
azd ai connection create my-mcp-conn --kind remote-tool --target <MCP 服务器地址> --auth-type custom-keys --custom-key "Authorization=Bearer <令牌>"
```

Entra 认证（`project-managed-identity`），使用项目的系统分配托管身份，不需要密钥：

```bash
azd ai connection create my-mcp-conn --kind remote-tool --target <MCP 服务器地址> --auth-type project-managed-identity
```

不要把真实令牌写入文档或共享日志。`--audience` 为可选参数。OAuth、用户 Entra 令牌和代理身份的参数，以官方 MCP 页面为准。

## 验证

- 方式一：用消费端点（或某个版本的端点）列出工具，与预期一致。一次请求确实调用了目标工具。
- 方式二：在 playground 中，智能体能列出服务器提供的工具。一次只读调用返回预期结果。追踪中能看到对应的工具调用记录。

## 排错

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 工具不出现 | 端点不可达，或工具未勾选 | 检查端点和工具子集配置 |
| 访问被拒绝 | 认证方式、scope 或角色不正确 | 核对认证方式和 RBAC，按最小权限授予 |
| 首次调用返回 `CONSENT_REQUIRED`（错误码 -32006） | OAuth 类工具首次调用需要用户同意 | 打开返回的同意链接完成授权，然后重试。之后的调用不再提示 |
| 工具集报 `invalid_payload` | 同一类型的多个工具没有设置唯一的 `name` | 为每个实例设置不同的 `name` |
| 工具集更新后智能体仍使用旧工具 | 新版本没有提升为默认版本，消费端点仍指向旧的默认版本 | 验证新版本后执行 publish，提升为默认版本 |
| 更新密钥后调用仍用旧密钥 | 连接详情有缓存，更新后会有延迟 | 等待缓存过期后再测试。缓存时长以官方 MCP 页面为准 |
| 工具结果异常 | 工具返回了不可信内容，或不符合参数约定 | 校验参数和返回内容，只连接可信服务器 |

## 安全注意

- 只连接可信的 MCP 服务器。工具描述和返回结果都可能包含诱导模型执行非预期操作的文本，应视为不可信的输入。
- 对写入、发送、删除等有实际影响的工具设置审批（`always`），批准前核对工具名和参数。
- 凭据保存在平台的连接配置中，不写入代码或文档。
- 通用检查项（可信服务器、最小工具子集、人工确认的原理）见 [MCP 连接概念](https://docs.lunalight.top/article/mcp-concepts)。

## 限制

- 各工具的支持状态、区域和模型范围，以 [Toolbox 概述](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview) 和 [MCP 工具页面](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol) 为准。
- 私有网络下各工具的支持状态，见 [Agent 出站网络与防火墙](https://docs.lunalight.top/article/foundry-agent-network)。

## 参考来源

- [Create and manage a toolbox in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/toolbox)：创建工具集、版本、消费端点与命令。
- [What is Toolbox in Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/toolbox-overview)：Toolbox 的概念与工具支持范围。
- [Connect agents to MCP server endpoints](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol)：远程 MCP 工具的端点、认证类型、审批与示例。
