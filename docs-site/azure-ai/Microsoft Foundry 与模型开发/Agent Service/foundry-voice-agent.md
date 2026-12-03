---
title: 语音 agent
slug: foundry-voice-agent
category: Microsoft Foundry 与模型开发 > Agent Service
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: critical
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
read_scope: 正文已读
---

# 语音 agent

在 Foundry Agent Service 中创建语音提示词智能体（voice-based prompt agent），并在门户 playground 完成一次语音对话。创建时要选定语音交互模式；创建后不能更改。

## 适用场景

- 需要实时口语交互，例如客服、呼叫中心或语音助手。
- 不想自己托管语音识别、回合检测和语音合成的编排服务。

## 前提

- 一个 Foundry 项目，并且对项目具有 Foundry User 角色。
- 项目中有可用的语音模型（托管模型，或符合条件的自部署模型）。在门户的“模型”页面确认。
- 门户路径需要支持麦克风和扬声器的浏览器。SDK 路径需要准备官方快速入门要求的 Python 环境，并已运行 `az login`。
- 项目所在区域和所选模型可用。可用性取决于资源区域、模型、语音和订阅，以门户为准。

## 步骤（门户）

1. 登录 Microsoft Foundry 门户，打开目标项目。
2. 选择“构建智能体”（Build an agent），输入唯一的智能体名称。
3. 在“交互模式”（Interaction mode）中选择“语音”。创建后不能更改交互模式，需要文本智能体时另建一个。
4. 选择“创建智能体并打开 playground”（Create agent and open playground）。
5. 在 playground 中审阅并修改指令，检查模型、语音、问候语和工具设置。
6. 启动语音会话，允许浏览器访问麦克风，完成一轮对话，确认能听到语音回复。

## 步骤（SDK，Python）

1. 按[官方快速入门](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent)安装语音 SDK，并准备 Python 环境和 Azure CLI 登录。Python 与 SDK 的版本要求以快速入门为准。

```bash
python -m pip install "azure-ai-projects[voice]"
az login
```

2. 某些 SDK 操作需要启用功能标记。调用这些操作或使用内联子智能体时，按[官方快速入门](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent)设置请求头或 WebSocket 查询参数。部分 SDK 辅助方法会自动添加请求头。
3. 按官方示例创建语音智能体定义，并建立实时会话。SDK 代码见官方快速入门。

## 配置项

| 配置项 | 说明 |
| --- | --- |
| 指令（Instructions） | 定义智能体的行为和话术 |
| AI 模型 | 原生语音模型，或文本模型加语音链路。可用托管模型，也可用符合条件的自部署模型 |
| 音频 | 默认音频格式可在门户中查看。参数见 [快速入门](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent) |
| 转写与语言 | 通过 Foundry Tools 中的 Speech 完成转写，可配置语言和短语列表 |
| 语音与头像 | 选择语音。头像只在浏览器中提供视觉输出 |
| 回合检测 | 决定何时判定用户说完 |
| 工具 | 与文本智能体相同，可以添加工具 |

## 验证

- 门户 playground 中能完成语音对话：输入被转写，回复完整，并能听到语音输出。
- 语音会话的监控卡片和连接延迟图表，需要连接 Application Insights。语音追踪使用单一的追踪视图，不同于文本智能体的响应追踪。

## 常见问题

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 交互模式中看不到“语音” | 项目、资源、订阅或区域不支持语音智能体 | 按 [官方快速入门](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent) 确认可用性 |
| 模型列表为空 | 资源权限、区域或模型可用性不满足 | 检查权限和区域，刷新页面 |
| 无法启动会话 | 浏览器未授权麦克风，或设备被其他应用独占 | 为门户站点允许麦克风访问，并关闭占用设备的应用 |
| `azd ai agent invoke` 返回错误 | 语音智能体不通过 invoke 进行语音对话 | 使用门户 playground 测试 |

## 清理

1. 如果添加了电话绑定，先断开绑定，再删除智能体。
2. 删除已存储的会话和不再需要的智能体。在门户的 Agents 页面删除智能体不会删除项目。
3. 如果使用 azd 创建了智能体，在项目目录中运行：

```powershell
azd ai agent delete <智能体名>
```

4. 如果为演示创建了专用项目，删除其资源组会移除项目、模型部署、语音资源和 Application Insights 等全部资源。先核对资源组中的资源再删除。

## 限制

- 电话、头像、追踪与评测支持范围以 [Agent Service 概述](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) 为准。
- 区域、模型、语音、定价和电话渠道的可用性，以门户和官方页面为准。

## 参考来源

- [Quickstart: Create a voice-based prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-voice-agent)：前置条件、门户步骤、SDK 示例、清理与排错。
- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：语音功能、电话、头像、追踪与评测的支持边界。
