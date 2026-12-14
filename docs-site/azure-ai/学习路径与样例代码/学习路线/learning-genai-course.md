---
title: 学习路线：生成式 AI 课程与智能体课程
slug: learning-genai-course
category: 学习路径与样例代码 > 学习路线
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: reference-card
volatility: high
sources:
  - https://github.com/microsoft/generative-ai-for-beginners
  - https://github.com/microsoft/ai-agents-for-beginners
read_scope: 正文已读
---

# 学习路线：生成式 AI 课程与智能体课程

这条学习路线先介绍生成式 AI 基础，再进入智能体。第一阶段选用 generative-ai-for-beginners（下称 genai 课程）的 L00–L06；第二阶段选用 ai-agents-for-beginners（下称 agents 课程）中与智能体有关的课。每课的详细内容和代码见对应课程仓库。

## 两门课程的共同信息

- **课程目录**：genai 课程和 agents 课程均在 README 中列出各课编号与主题；课程顺序以各仓库当前目录为准。
- **学习前提**：genai 课程指出 Python 或 TypeScript 基础有帮助，完全初学者可先学 README 指向的入门课程；README 列出 Azure OpenAI、Microsoft Foundry Models、OpenAI API 或 Foundry Local 等运行方式，并要求 GitHub 账号。agents 课程将 Microsoft Foundry 标为需要 Azure 账号，并建议首次开发生成式 AI 应用的读者先学 genai 课程。
- **语言与许可**：genai 课程以 Python 与 TypeScript 为主，其他语言版本位于独立仓库；agents 课程包含 Python 代码示例，使用 Microsoft Agent Framework 与 Microsoft Foundry。两门仓库页面均标注 MIT 许可证。
- **关联内容**：“开始”模块讲术语与第一次调用；相关页面见[第一次调用模型与创建 agent](https://docs.lunalight.top/article/first-model-and-agent)。
- **维护状态**：agents 课程的 README 未标注内容更新日期。两门课程的维护状态以仓库 README 为准。

## 第一阶段：生成式 AI 基础（genai 课程 L00–L06）

| 课程 | 主题（原题） | 关联页面 |
| --- | --- | --- |
| L00 | 课程环境设置（Course Setup） | [第一次调用模型与创建 agent](https://docs.lunalight.top/article/first-model-and-agent) |
| L01 | 生成式 AI 与大语言模型入门（Introduction to Generative AI and LLMs） | — |
| L02 | 探索与比较不同的 LLM（Exploring and Comparing Different LLMs） | [选择部署](https://docs.lunalight.top/article/foundry-choose-deployment) |
| L03 | 负责任地使用生成式 AI（Using Generative AI Responsibly） | [负责任 AI 与内容安全治理](https://docs.lunalight.top/article/responsible-ai-governance) |
| L04 | 提示工程基础（Understanding Prompt Engineering Fundamentals） | — |
| L05 | 进阶提示设计（Creating Advanced Prompts） | — |
| L06 | 构建文本生成应用（Building Text Generation Applications） | [用 Responses API 完成第一次模型调用](https://docs.lunalight.top/article/aoai-first-call) |

“—”表示暂无直接对应的页面。L07 及之后的 genai 课程不在这条学习路线中，读者可按各课 README 选读。

## 第二阶段：智能体（agents 课程）

第二阶段的课程对应智能体工程主题；标注“产品侧”的链接指向 Microsoft Foundry 产品页面。

- **第 01 课**（AI 智能体入门与应用场景）：[智能体的组成与执行循环](https://docs.lunalight.top/article/agents-anatomy-loop)。
- **第 02 课**（探索智能体框架）：[Agent 类型对比](https://docs.lunalight.top/article/foundry-agent-types)（产品侧）。
- **第 03 课**（智能体设计模式）与 **第 08 课**（多智能体模式）：[单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)。
- **第 04 课**（工具使用模式）：[工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)；[MCP 概念](https://docs.lunalight.top/article/mcp-concepts)。
- **第 06 课**（构建可信赖的智能体）：[Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)。
- **第 10 课**（生产环境中的智能体）与 **第 16 课**（部署可扩展的智能体）：[Quickstart: Deploy your first hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)（产品侧）。
- **第 11 课**（智能体协议：MCP、A2A 与 NLWeb）：[MCP 概念](https://docs.lunalight.top/article/mcp-concepts)。
- **第 18 课**（智能体安全）：[工具滥用防护](https://docs.lunalight.top/article/security-tool-abuse-protection)；[Prompt Injection 与防护](https://docs.lunalight.top/article/security-prompt-injection)。

第 05、07、09、12–15、17 课在站内暂无直接对应页面，按各课 README 阅读。

## 限制

- 课程是教学材料，不作为产品行为的依据。
- 课程中的 SDK、产品名与模型名可能滞后，引用前对照 Microsoft Learn 的当前名称。
- genai 课程第 15 课与 agents 课程中使用的 RAG、智能体框架，需查看各课 README 确认。

## 参考来源

- [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)：课程仓库首页，含各课 README、学习前提与许可证。
- [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners)：课程仓库首页，含 18 课目录、学习前提与许可证。
