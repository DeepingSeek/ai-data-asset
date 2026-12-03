---
title: Skills 概念
slug: skills-concepts
category: 智能体工程 > MCP、A2A 与 Skills
type: Post
status: Published
last_synced_at: 2026-11-29
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/prompt-agents
  - https://learn.microsoft.com/en-us/azure/foundry/agents/overview
read_scope: 正文已读
---

# Skills 概念

Skill 是打包好的、可复用的专门能力，通常包含指令、脚本与资源文件，让智能体或编码助手按既定做法完成某类任务。Skill 补充的是“怎么做”，工具（tool）提供的是“能做什么”。

## 解决的典型问题

- 同一类任务的固定步骤，能否在多个智能体之间复用？见本节下方段落。
- Skill、工具与 MCP 服务器各负责什么？见“与相邻概念对比”。
- 设计 Skill 时要注意什么？见“设计要点”。

同一类任务（例如部署、评测、排错）往往需要固定的步骤、检查项与文件约定。把这些内容打包为 Skill，可以在多个智能体或编码会话中复用，减少重复描述，也便于版本管理。

## 与相邻概念对比

| 概念 | 主要内容 | 解决的问题 |
| --- | --- | --- |
| Skill | 指令、脚本、资源 | 这类任务应该按什么步骤做 |
| Tool | 可调用的函数或服务 | 智能体现在能执行什么动作 |
| MCP 服务器 | 通过标准协议提供的 tools、resources、prompts | 外部系统的工具与数据如何接入 |

## 在智能体中的位置

- Foundry Agent Service 的三类智能体（prompt agent、语音 prompt agent 与 hosted agent）都支持 Skill。见 [Foundry 智能体概览](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)。
- prompt agent 的定义中包含 Skills，用于打包智能体可使用的指令、脚本与资源。见 [Prompt agent 概念](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/prompt-agents)。
- 编码助手使用的 Skill 是开发期的另一类用法，指导编码助手完成开发工作。Foundry 的编码助手 Skill 见 [Foundry 编码助手 Skill](../../Microsoft%20Foundry%20与模型开发/资源与开发工具/foundry-coding-assistant-skill.md)。

## 设计要点

- 一个 Skill 只覆盖一类任务。描述中写清适用场景与不适用场景，便于按需加载。
- 指令中写明每步的检查项与停止条件，避免无限执行。
- 有副作用的步骤要明确标注，执行前需要确认。
- 不在 Skill 文件中保存密钥。凭据通过环境变量或身份机制提供。
- 对 Skill 做版本管理，变更后用固定任务做回归测试。

## 失败模式

- 描述过宽导致误触发：Skill 的描述覆盖多类任务，智能体在不相关的任务中加载它，其中的步骤干扰原有流程。应拆成范围更窄的 Skill，并在描述中写明不适用场景。
- Skill 指令与工具权限不一致：指令要求执行写入或删除等操作，但绑定的工具没有对应权限，或权限大于指令所需。应让指令中的每一步与工具权限对应，有副作用的步骤单独标注（见上文“设计要点”）。
- Skill 随依赖变化而过期：Skill 引用的命令、接口或资源已经变更，但 Skill 未更新，智能体按旧步骤执行并失败。变更时按上文“设计要点”中的版本管理与回归测试做法更新。

## 限制

- “Skill”的通用定义是概括。各平台的字段、加载方式与支持范围不同，以各平台文档为准。

## 参考来源

- [Prompt agent 概念](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/prompt-agents)：prompt agent 的组成项，包括 Skills 等配置。
- [Foundry 智能体概览](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)：Foundry 智能体的整体形态。
