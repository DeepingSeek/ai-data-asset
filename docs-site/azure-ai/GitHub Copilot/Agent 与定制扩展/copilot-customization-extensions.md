---
title: GitHub Copilot 定制与扩展
slug: copilot-customization-extensions
category: GitHub Copilot > Agent 与定制扩展
type: Post
status: Published
last_synced_at: 2026-12-14
content_role: architecture-playbook
read_scope: 正文已读
volatility: high
sources:
  - https://docs.github.com/en/copilot/concepts/customizations/comparing-customizations
  - https://docs.github.com/en/copilot/concepts/customizations/custom-agents
  - https://docs.github.com/en/copilot/concepts/customizations/agent-skills
  - https://docs.github.com/en/copilot/concepts/customizations/mcp
  - https://docs.github.com/en/copilot/concepts/customizations/hooks
  - https://docs.github.com/en/copilot/concepts/customizations/extensions
  - https://docs.github.com/en/copilot/concepts/customizations/plugins
  - https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions
  - https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files
---

# GitHub Copilot 定制与扩展

GitHub Copilot 的定制内容有多种形式，每种回答的问题不同。适合：要为团队统一 Copilot 行为、并把约定沉淀到仓库中的技术负责人与平台工程师。

## 解决的典型问题

- 团队的编码约定应该写成指令、Skill，还是自定义 Agent？参见“按要解决的问题选择”。
- 个人配置与仓库配置冲突时以谁为准？参见“优先级与生效范围”。
- 配置写好以后能保证被遵守吗？参见“限制与安全边界”。

## 定制类型一览

![图：Copilot Agent 运行时读取的各类配置，以及 Prompt files 的弃用状态](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/copilot-customization-extensions-01.png)

![图：Customizations 窗口按类型浏览定制项，左侧分为 Plugins、Skills、Instructions、Agents、Hooks 等分类](https://code.visualstudio.com/assets/docs/agent-customization/customization/agents-window-customizations.png)

来源页面：[Customize agents for your workflow](https://code.visualstudio.com/docs/copilot/customization/overview)

| 类型 | 回答的问题 | 加载方式 | 常见位置 |
| --- | --- | --- | --- |
| 自定义指令 | Copilot 总体应如何回答和编码 | 常驻，或仅对匹配的文件生效 | 仓库、路径级与个人层级，见[添加仓库指令](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) |
| 提示文件 | 某一种反复出现的任务怎样做 | 用户在聊天中选择时调用 | 仓库中的 `.prompt.md` 文件 |
| Skills | 处理某类任务应遵循的步骤与资源 | 与当前任务相关时由 Copilot 按名称与描述加载 | 每个 Skill 为一个含 `SKILL.md` 的文件夹，位于仓库或个人目录 |
| 自定义 Agent | 应以哪种专家角色工作，可用哪些工具 | 在会话中选用，或作为子代理委派 | 以 Markdown 配置文件定义，可在仓库、组织或企业层级共享 |
| MCP 服务器 | 如何连接外部工具与数据 | 按配置连接，Agent 按需调用 | 仓库设置、个人设置，或组织策略下发 |
| Hooks | 在工作流的特定节点执行什么命令 | 事件触发 | 仓库中的 JSON 配置文件 |
| Extensions | 用代码增加工具与斜杠命令 | 随会话启动 | 仓库或个人层级，仅 Copilot app 与 CLI 支持 |
| Plugins | 把相关定制打包一起安装 | 从已添加的 marketplace 浏览安装；添加 marketplace 本身不会安装或启用插件 | 插件清单与其包含的各类定制文件 |

具体目录与文件名以[各类定制的对比页](https://docs.github.com/en/copilot/concepts/customizations/comparing-customizations)为准，不同入口支持的位置并不完全相同。

## 按要解决的问题选择

- 团队希望 Copilot 始终遵守的约定，写成仓库级自定义指令。它会随每次对话发送。
- 只对某类文件生效的约定，用路径级指令，按文件匹配加载，避免无关文件也带上这些约定。
- 某类任务反复需要的步骤和脚本，用 Skill。它只在相关时加载，适合把长说明与资源从常驻指令中拆出来。只需任务指导时，Skill 比自定义 Agent 更简单。
- 需要固定角色、限定工具的专门助手，用自定义 Agent，并决定它是主会话角色，还是子代理。
- 需要读取工单、文档或内部系统，用 MCP 服务器。
- 需要在某个流程节点执行命令，用 Hooks。在 CLI 中，Hooks 的默认超时为 30 秒，可通过 `timeoutSec` 调整，官方说明见 [Hooks 使用说明](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/use-hooks)。
- 要在 CLI 或桌面应用中增加命令或工具，用 Extensions。CLI 的 Extensions 以独立 Node.js 进程运行，权限与当前用户相同。
- 要把以上内容分发给多个仓库或团队，用 Plugins 打包。组织的托管策略优先于插件中的仓库默认值。

## 优先级与生效范围

- 自定义指令的优先级因入口而异。在 GitHub.com 的 Copilot Chat 中，个人指令优先于路径级指令，路径级优先于仓库级，仓库级优先于代理指令文件，最后是组织指令。CLI、VS Code 与 Visual Studio 则合并多层指令，没有总体优先级。
- Pull Request 的代码审查读取的是 head 分支（包含改动的分支）上的指令，因此指令改动可以在同一个 Pull Request 中直接测试，无需先合并。
- 企业托管设置与策略会覆盖个人或仓库的配置。MCP 服务器同名时，仓库级配置优先。

## 限制与安全边界

- 指令是对模型的引导，不是强制规则。需要强制执行的检查，应该用仓库的 CI 实现。
- 云端 Agent 会在委派的工作中自主调用已配置的 MCP 工具，不会逐次请求批准。连接的服务器应当只包含必要的工具。
- Extensions 与 Hooks 都会执行本机命令或代码。只加载可信来源的内容，并在企业环境中由管理员统一审核。
- 早期基于 GitHub App 的 Copilot Extensions 集成已经退役，与本页的 Extensions 不是同一机制。
## 相关页面

先按上面的选择表确定类型，再进入对应的管理与治理页面。

- [GitHub Copilot 概览与能力体系](https://docs.lunalight.top/article/copilot-overview-capabilities)：定制内容在整体能力中的位置。
- [GitHub Copilot Agent 与自主开发](https://docs.lunalight.top/article/copilot-agent-autonomous-dev)：自定义 Agent、委派与审查边界。
- [GitHub Copilot 企业部署与治理](https://docs.lunalight.top/article/copilot-enterprise-deployment-governance)：组织层面如何限制 MCP、插件与策略。

## 参考来源

- [Comparing Copilot customization features - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/comparing-customizations)：对比各类定制回答的问题与适用场景。
- [Custom agents - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/custom-agents)：说明自定义 Agent 的配置格式、共享层级与委派方式。
- [Agent skills - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)：说明 Skill 的文件结构、加载条件与支持范围。
- [Model Context Protocol (MCP) - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/mcp)：说明 MCP 的配置位置、策略限制与自主调用规则。
- [Hooks - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/hooks)：说明 Hooks 的事件、位置与同步执行的影响。
- [Extensions for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/extensions)：说明 CLI 扩展的运行方式与权限范围。
- [Plugins for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/plugins)：说明插件可打包的内容、安装方式与优先级。
- [Custom instructions for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)：说明指令文件的位置、作用范围与优先级。
- [Prompt files for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files)：说明提示文件的结构与调用方式。
