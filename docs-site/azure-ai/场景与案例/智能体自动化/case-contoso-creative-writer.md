---
title: Contoso Creative Writer：多智能体写作助手的实现案例
slug: case-contoso-creative-writer
category: 场景与案例 > 智能体自动化
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: casebook
volatility: high
sources:
  - https://github.com/Azure-Samples/contoso-creative-writer
read_scope: 正文已读（仓库 README 与架构图，经网页摘要与图片读取；未运行样例，未打开源代码与 evaluate 脚本）
---

# Contoso Creative Writer：多智能体写作助手的实现案例

Contoso Creative Writer 是 Azure-Samples 中的多智能体写作参考实现。它按主题和写作要求生成产品相关文章，由研究、产品、写作和编辑四个代理依次完成，并让用户查看每个代理的输出。本案例说明它的场景、条件与分工，供设计类似流水线时参考。

## 解决的典型问题

- 多个代理如何分工并传递结果？见“方案”。
- 运行前需要哪些模型部署与服务？见“条件”。
- 样例自带哪些质量检查？见“方案”中的技术组成。

## 场景

示例场景（非真实客户）：营销团队要围绕一个产品主题写出文章。文章既要结合网络上的最新研究，又要与产品目录中的事实一致。

## 条件

| 条件 | 说明 |
| --- | --- |
| Azure 订阅 | 需要账号与订阅，并能部署 Azure OpenAI 资源 |
| 模型部署 | 需要两个聊天模型部署，README 以 gpt-4o 与 gpt-4o-mini 为例。区域与配额以官方页面为准 |
| 检索与研究服务 | Bing Grounding，以及 Azure AI Search（用于产品目录索引） |
| 本地工具 | Azure Developer CLI、Python、Docker Desktop、Git；运行 Web 前端需要 Node.js |
| 示例数据 | 仓库提供示例产品目录 |

## 方案

### 代理流程

用户在 Web 前端或 API 中提交主题与写作要求，编排器依次运行四个代理：

1. 研究代理：用 Bing Grounding 搜索主题相关的研究与报道。
2. 产品代理：在 Azure AI Search 的产品索引中做语义相似度检索。
3. 写作代理：合并研究结果与产品信息，写出文章。
4. 编辑代理：修订文章后返回结果。

Web 前端的“Creative Team”页面可以查看每个代理的输出。

![多智能体写作助手架构图（来源：contoso-creative-writer 仓库 README）](https://raw.githubusercontent.com/Azure-Samples/contoso-creative-writer/main/images/Creative_writing_aca.png)

### 技术组成

- 后端：FastAPI，提供 `/get_article` 接口，并运行代理流程。
- 提示词：由 Prompty 管理，存放在 `.prompty` 文件中。
- 前端：Node 应用，提供创作团队页面。
- 评估：`evaluate.py` 按连贯性、流畅性、相关性与依据性为结果打分。

### 运行路径摘要

1. 在 Codespaces、Dev Container 或本地打开项目。
2. 执行 `azd auth login` 与 `az login` 登录，再执行 `azd up` 部署。
3. 在 `src/api` 中启动 API，在 `src/web` 中安装依赖并启动前端。
4. 也可以直接运行编排器模块。

完整步骤以 README 为准。

## 结果

本案例交付的是一个可运行的多代理参考实现，包含四个代理的分工、用 Prompty 管理的提示词、可逐代理查看输出的界面，以及评估脚本。仓库没有提供评估分数或耗时数据，本案例也不写这些数字。

## 限制

- README 没有清理（删除资源）步骤，使用后需自行确认删除资源。
- 研究代理依赖网络搜索，结果随网络内容变化，文章中的事实需要人工核对来源。
- 本案例依据 README 与架构图整理，未运行样例，也未核对源代码与评估脚本。
- README 未列出许可证，使用前以仓库的许可证文件为准。

## 相关页面

- [多智能体自动化加速器：计划审批与人工澄清的实现案例](https://docs.lunalight.top/article/case-multi-agent-custom-automation-engine)：另一种多代理流程的实现，含人工审批环节。
- [单 Agent 与多 Agent 选型](https://docs.lunalight.top/article/agents-single-vs-multi)：判断是否需要拆分多个代理。
- [工具调用与结构化输出](https://docs.lunalight.top/article/agents-tool-calling)：代理调用检索与搜索工具的方式。
- [应用与智能体评测](https://docs.lunalight.top/article/eval-agent-methods)：评估代理输出的方法。
- [样例仓库导览](https://docs.lunalight.top/article/samples-azureai-samples)：本样例在官方示例集合中的位置。

## 参考来源

- [contoso-creative-writer 仓库](https://github.com/Azure-Samples/contoso-creative-writer)：代理分工、组件、运行步骤与评估脚本的说明。
