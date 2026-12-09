---
title: Microsoft Foundry 组织示例仓库导览
slug: samples-microsoft-foundry-overview
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-09
content_role: reference-card
volatility: high
sources:
  - https://github.com/microsoft-foundry
  - https://github.com/microsoft-foundry/foundry-samples
  - https://github.com/microsoft-foundry/Foundry-Local-Lab
  - https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab
  - https://github.com/microsoft-foundry/foundry-agent-webapp
  - https://github.com/microsoft-foundry/fine-tuning
  - https://github.com/microsoft-foundry/agent-optimization-workshop
  - https://github.com/microsoft-foundry/mcp-foundry
read_scope: 正文已读（组织仓库列表的名称、简介、归档与更新信息；6 个重点仓库的 README；foundry-samples 的顶层目录）
---

# Microsoft Foundry 组织示例仓库导览

[microsoft-foundry](https://github.com/microsoft-foundry) 是 Microsoft Foundry 开发者社区的 GitHub 组织，下面有 28 个仓库，包括示例代码、研讨会、模型发布跟踪、活动资料与社区入口。本页先列出值得单独阅读的重点项目，再把其余仓库按用途归类。

## 解决的典型问题

- 想找官方平台示例，从哪里开始？见“重点项目”。
- 想动手学习，应选哪个研讨会？见“重点项目”与“研讨会与实验”。
- 组织里哪些仓库已迁移或停止维护，不应再参考？见“已迁移与停止维护”。

## 重点项目

| 项目 | 类型 | 适合的读者 | 详细页 |
| --- | --- | --- | --- |
| foundry-samples | 官方示例总库 | 需要按语言查找平台示例的开发者 | [foundry-samples 导览](https://docs.lunalight.top/article/samples-foundry-samples) |
| Foundry-Local-Lab | 研讨会 | 想在本机运行模型，构建 RAG 与智能体应用的开发者 | [Foundry-Local-Lab 研讨会](https://docs.lunalight.top/article/samples-foundry-local-lab) |
| Foundry_Toolkit_for_VSCode_Lab | 研讨会 | 想在 VS Code 中构建并部署托管智能体的开发者 | [VS Code 托管智能体研讨会](https://docs.lunalight.top/article/samples-foundry-toolkit-vscode-lab) |
| foundry-agent-webapp | 应用模板 | 需要带 Entra ID 登录的智能体 Web 应用的团队 | [智能体 Web 应用模板](https://docs.lunalight.top/article/samples-foundry-agent-webapp) |
| fine-tuning | 示例与指南 | 正在判断是否需要微调的团队 | [微调两条路径](https://docs.lunalight.top/article/samples-foundry-fine-tuning) |
| agent-optimization-workshop | 研讨会 | 需要观测、评测与优化智能体的团队 | [智能体观测与优化研讨会](https://docs.lunalight.top/article/samples-agent-optimization-workshop) |

## 研讨会与实验

| 仓库 | 内容 |
| --- | --- |
| model-mastery | 2026 年 Model Mastery 研讨会系列的材料，涉及 Foundry 合作伙伴模型 |
| foundry-agent-service-workshop | Foundry Agent Service 研讨会材料 |
| claude-in-microsoft-foundry | 在 Foundry 上体验 Claude 模型的研讨会材料 |

## 示例与应用

| 仓库 | 内容 |
| --- | --- |
| Foundry-Agent-Lab | 由简单到复杂的智能体示例，附演示脚本与运行原理说明 |
| Model-Router-Auto-Evaluation | 对模型路由与基线模型做质量、成本与延迟的自动评测 |
| foundry-models-accelerator | 模型升级的发现、评估、迁移与分批上线流程 |
| voicelive-samples | 语音服务实时（Voice Live）API 的示例 |
| voicelive-evaluation | 仓库简介未填写，内容以仓库页为准 |
| microsoft-ai-samples | 使用微软 AI 模型的现成代码与资源 |

## SDK、模型与工具

| 仓库 | 内容 |
| --- | --- |
| model-releases | 跟踪 Foundry 上的模型发布，按发布方分类，每个发布附可运行示例 |
| SpeechSDK | 语音 SDK 的开源版本 |
| foundry-mcp-playground | MCP 相关的实验性项目 |

## 活动资料与社区

| 仓库 | 内容 |
| --- | --- |
| ignite-2026-demos | Microsoft Ignite 2026 的 Foundry 演示与演示文稿 |
| build-2026-demos | 演示资料，仓库简介未填写，内容以仓库页为准 |
| microsoft-ignite-25-demos | 演示资料，仓库简介未填写，内容以仓库页为准 |
| discussions | 论坛问答，用于交流排错与最佳实践 |
| new-foundry-portal | 对新版 Foundry 门户的反馈渠道 |
| .github | 组织级的社区通用文件 |

## 已迁移与停止维护

- **mcp-foundry** 的说明页写明已迁移到云端，应改用新的 Foundry MCP Server。关于 MCP 的概念与选型见 [MCP 概念](https://docs.lunalight.top/article/mcp-concepts)，新入口以仓库说明页为准。
- **ai-tutorials** 已停止维护，适合作为历史参考，不宜作为当前实现的依据。
- **build-2025-demos** 已停止维护，内容仅作历史参考。

## 使用前的确认项

- 仓库热度不代表适用性。选择前先看仓库的目标读者、前置条件与最近更新时间。
- 大多数仓库会调用 Azure 资源，可能产生费用。清理方式以各仓库说明为准。
- 仓库内容随平台变化。运行前以仓库当前的 README 为准。

## 限制

- 本组织的仓库是示例、研讨会与演示材料，不构成产品承诺。
- 生产使用前，需要审查代码并完成安全加固、评测与权限配置。

## 相关页面

- [azureai-samples 导览](https://docs.lunalight.top/article/samples-azureai-samples)：Azure-Samples 组织的样例入口。
- [Forgebook 配方集](https://docs.lunalight.top/article/samples-forgebook)：单任务的 notebook 配方。
- [开源项目索引（RAG、Agent、评测）](https://docs.lunalight.top/article/samples-open-source-index)：按场景列出的样例仓库。
- [学习路径与样例代码导览](https://docs.lunalight.top/article/mvp-lab-overview)：学习路线与其他资源的入口。

## 参考来源

- [microsoft-foundry 组织页](https://github.com/microsoft-foundry)：仓库列表、简介、归档与更新信息。
- [foundry-samples 仓库](https://github.com/microsoft-foundry/foundry-samples)：官方文档示例的组织方式与贡献说明。
- [Foundry-Local-Lab 仓库](https://github.com/microsoft-foundry/Foundry-Local-Lab)：本机运行模型的研讨会。
- [Foundry_Toolkit_for_VSCode_Lab 仓库](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)：VS Code 中的托管智能体研讨会。
- [foundry-agent-webapp 仓库](https://github.com/microsoft-foundry/foundry-agent-webapp)：带 Entra ID 登录的智能体 Web 应用模板。
- [fine-tuning 仓库](https://github.com/microsoft-foundry/fine-tuning)：微调的两条路径与示例。
- [agent-optimization-workshop 仓库](https://github.com/microsoft-foundry/agent-optimization-workshop)：智能体的观测、评测与优化实验。
- [mcp-foundry 仓库](https://github.com/microsoft-foundry/mcp-foundry)：迁移说明。
