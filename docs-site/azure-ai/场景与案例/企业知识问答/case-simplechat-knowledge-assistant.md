---
title: SimpleChat 企业知识问答实现案例
slug: case-simplechat-knowledge-assistant
category: 场景与案例 > 企业知识问答
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: casebook
volatility: high
sources:
  - https://microsoft.github.io/simplechat/
  - https://github.com/microsoft/simplechat
  - https://microsoft.github.io/simplechat/explanation/architecture/
  - https://microsoft.github.io/simplechat/start/deployment-options/
  - https://microsoft.github.io/simplechat/reference/deploy/azd-cli_deploy/
  - https://microsoft.github.io/simplechat/admin/governance/
  - https://microsoft.github.io/simplechat/guides/create-a-file-sync/
  - https://prices.azure.com/api/retail/prices
read_scope: 正文已读
---

# SimpleChat 企业知识问答实现案例

SimpleChat 是开源项目 microsoft/simplechat，部署在企业自己的 Azure 订阅中，支持基于工作区知识的带来源问答。本案例说明它的组件、数据路径、权限边界和部署方式，帮助企业判断它是否适合内部知识问答。

## 场景

员工需要从制度手册、流程文件和常见问题中找到答案，并打开原文核对。不同部门的资料有不同的访问范围，员工只能检索到自己有权查看的内容。

SimpleChat 把知识组织在个人、群组和公开三类工作区中。用户登录后，在有权限的工作区中提问，应用检索相关片段，生成回答并附上来源。公开工作区对已登录的应用用户可见，不对匿名访客开放。

## 条件

典型的落地团队具备以下条件：

- 业务部门确认哪些手册可以导入，并负责更新。
- 技术团队在企业自己的 Azure 订阅中部署和运维应用。
- 安全与数据负责人确认工作区成员、数据访问范围和外部服务调用。
- 部署者具备创建 Azure 资源的权限，并能协调 Microsoft Entra 应用注册；目标区域需有足够配额。

本地工具包括 Azure CLI、Azure Developer CLI、Python 3.12 和 PowerShell 7。前提的完整列表见[部署路径选择](https://microsoft.github.io/simplechat/start/deployment-options/)。

## 方案

### 整体架构

![图：SimpleChat 的 Azure 服务组成（来源：SimpleChat 架构）](https://microsoft.github.io/simplechat/images/slides/azure-services.png)

应用运行在 Azure App Service 中，登录由 Microsoft Entra ID 提供。会话、文档记录与处理状态保存在 Azure Cosmos DB，检索用的切块、向量与元数据保存在 Azure AI Search。存储、内容安全、媒体处理与 Redis 等服务按启用的功能配置，不是每个部署都必需。

| 组件 | 职责 |
| --- | --- |
| Flask 应用（App Service） | 提供对话、文档管理与管理界面，协调其他服务 |
| Microsoft Entra ID | 负责用户登录 |
| Azure Cosmos DB | 保存会话、文档记录、用户、群组与设置 |
| ![Azure AI Search](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/search.svg) Azure AI Search | 保存切块、向量与检索元数据，支持工作区检索 |
| 模型连接 | 按任务提供回答生成与文本嵌入 |
| ![Azure Storage](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/storage/10086-icon-service-Storage-Accounts.svg) Azure Storage | 按配置保存引用用的源文件、派生文件与输出文件 |

### 数据路径

![图：SimpleChat 的数据路径，核心应用数据与工作区数据分开，并与已配置的外部连接分开（来源：SimpleChat 架构）](https://microsoft.github.io/simplechat/images/slides/data-paths.png)

图中的数据路径是逻辑视图，不代表网络拓扑。应用的两条主要路径如下：

1. **导入。** 有上传权限的用户把文档放入指定工作区。应用按文件类型抽取内容，切块、生成嵌入并写入搜索索引。上传被接受不等于已可检索，需等待处理与索引完成。
2. **问答。** 用户在允许的工作区提问。应用检索相关片段，将片段、问题和适用的会话历史交给所选模型，并在回答中展示来源信息。

### 权限与治理

![图：SimpleChat 的应用边界，身份、工作区知识与已配置的 AI 服务位于边界内，可选的外部连接单独标示（来源：SimpleChat 架构）](https://microsoft.github.io/simplechat/images/slides/application-boundaries.png)

- 登录身份、应用角色、工作区成员关系和治理策略分别限定可见范围与可执行的操作。登录成功不等于获得某份文档的访问权限。
- 分类与标签用于组织和筛选文档，不授予访问权限。
- 通过 File Sync 导入的文档遵循工作区权限，应用不会按阅读者逐份重新检查远程数据源的权限。需要与源系统权限保持一致时，应在方案中单独设计同步与撤权流程。
- 功能策略、委派项目策略，以及 MCP 目的地和入站来源的治理配置，用于限制外部连接。接入外部工具前，应分别审查目的地、认证方式和发送内容。

### 部署与运维

项目推荐使用 Azure Developer CLI（azd）完成资源供应、应用打包与部署。也提供 Azure CLI 配合 PowerShell、Bicep、Terraform 与手动路径，团队可按现有的基础设施管理方式选择。详细步骤见[部署路径选择](https://microsoft.github.io/simplechat/start/deployment-options/)。

运维时需要注意以下几点：

- 采用托管标识时，部署运行者与应用的托管标识是两个不同身份。部署后配置使用运行者的 Azure CLI 凭据，因此运行者需要 Cosmos DB 的数据面权限和创建索引所需的 Search 权限；启用 Redis 时还需相应的网络与数据面权限。
- Cosmos DB 开放公共访问时，部署者的网络地址须已被防火墙允许；禁用公共访问时，部署者需要私有终结点连通性。
- 密钥模式需要启用本地认证，Entra 访问失败时不会回退到密钥。
- 多实例运行前需配置共享 Redis 会话。增加 Web 实例不会增加搜索容量或模型配额，搜索与模型容量需单独规划。

## 结果

SimpleChat 提供可部署的开源应用，以及对应的部署、架构和管理文档。应用支持文档导入、工作区检索、带来源的回答和治理配置。本案例不包含客户实测指标；业务上的效果需要实施团队在目标环境中建立基线并测量。

建议用代表性的文档和问题完成以下验证：

- 导入完成后，问题能否检索到对应内容。
- 不同工作区成员是否只能看到获授权的资料。
- 回答中的来源能否打开，并支持回答内容。
- 撤权、模型连接中断和文档更新后，应用的表现是否符合预期。

这些结果可以作为业务验收标准的基础。

## 成本模块

价格为 2026-12-08 的 Azure 公开零售价，币种为美元，区域为美国东部（eastus），为未税、未折扣的按需价，来源见[Azure 零售价接口](https://prices.azure.com/api/retail/prices)。用量为示例假设，用于比较各项的量级。实际费用以 Azure 定价计算器或合同为准。

示例假设如下：

- 问答与文档规模与[企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)的成本模块相同：每月 33,000 次问答，约 20,000 份文档，文本约 40 GB。
- 资源规格取 azd 部署的默认配置：App Service P1 v3（Linux）、AI Search Standard S1，以及 Cosmos DB 预配的自动扩缩吞吐量。
- Cosmos DB 按最大 1,000 RU/s 全月计，属于上限估算。
- 模型以 GPT-5.4 mini 全球标准部署为示例。SimpleChat 文档不指定模型，实际以所选模型为准。每次问答使用 3,600 个输入 token，其中 2,400 个命中缓存，输出 600 个 token。
- 语义排序与日志摄入均按全额计算，不扣减免费额度。

| 成本项 | 计量单位 | 单价（美元） | 月用量（示例） | 月费用（美元） |
| --- | --- | --- | --- | --- |
| App Service P1 v3（Linux，1 个实例） | 每实例每小时 | 0.155 | 730 小时 | 113.15 |
| Cosmos DB 自动扩缩吞吐量 | 每 100 RU/s 每小时 | 0.012 | 10 个单位（1,000 RU/s），730 小时 | 87.60 |
| Cosmos DB 数据存储 | 每 GB 每月 | 0.25 | 2 GB | 0.50 |
| AI Search Standard S1（1 个分区、1 个副本） | 每单位每小时 | 0.336 | 730 小时 | 245.28 |
| AI Search 语义排序器 | 每 1,000 次查询 | 1.00 | 33,000 次 | 33.00 |
| Blob 存储热层 LRS | 每 GB 每月 | 0.0208 | 40 GB | 0.83 |
| Log Analytics 分析日志摄入 | 每 GB | 2.30 | 10 GB | 23.00 |
| 容器镜像仓库 Basic | 每单位每天 | 0.1666 | 30.42 天 | 5.07 |
| 模型输入，非缓存（GPT-5.4 mini，全球标准） | 每 100 万 token | 0.75 | 39.6 百万 token（33,000 × 1,200） | 29.70 |
| 模型输入，缓存命中 | 每 100 万 token | 0.075 | 79.2 百万 token（33,000 × 2,400） | 5.94 |
| 模型输出 | 每 100 万 token | 4.50 | 19.8 百万 token（33,000 × 600） | 89.10 |
| 嵌入（text-embedding-3-small，全球） | 每 100 万 token | 0.02 | 4.65 百万 token（查询 1.65 + 增量 3.00） | 0.09 |
| **合计（12 项，取整）** | | | | **633** |

以下项目未计入合计：

- 可选的内容安全文本审核。启用后约 24.75 美元，按 66,000 条记录计。
- Redis 缓存、应用网关、防火墙和私有终结点等网络组件。
- 文档抽取服务（Document Intelligence 或 Content Understanding），按所选抽取路径另计。
- Cosmos DB 备份与数据增长，以及预留实例和承诺折扣。

费用结构：

- AI Search 是最大的单项，占合计的 43.9%。azd 默认选用 S1，项目文档说明这一默认值用于避免常见的文档检索与语义配额问题。
- 模型推理合计 124.74 美元，占 19.7%。
- App Service 与 Cosmos DB 分别占 17.9% 与 13.9%。

可以参考的降本方式：

- 将 Cosmos DB 的吞吐量上限从 1,000 RU/s 降到 400 RU/s，月费用从 87.60 美元降至 35.04 美元。降低前需用实际负载压测确认。
- serverless Cosmos DB 与免费层搜索需要修改 Bicep 参数，项目文档说明它们适用于短期 MVP 或评估，不作为生产默认。
- 部署前先估算所选规格；部署后 30 天复核实际利用率，再调整层级。同时在 Azure Monitor 中设置预算与告警。

## 限制

- 本案例的场景与条件是典型的落地方式，不是某家客户的项目记录。
- 项目功能、部署方式和服务依赖会变化，最新信息以[项目文档](https://microsoft.github.io/simplechat/)为准。
- 检索准确性、引用质量、权限效果与内容安全取决于实际配置，部署完成不等于生产验收通过。
- 本案例基于项目公开文档整理，未经代码审计，也未做部署验证。许可证以仓库中的 LICENSE 文件为准。

## 相关页面

- [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：企业知识问答的数据流、关键决策与验收。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：检索增强生成的组件与数据路径。
- [安全过滤（权限感知检索）](https://docs.lunalight.top/article/search-security-filter)：检索时的身份与权限边界。
- [FDE 交付案例收录规范](https://docs.lunalight.top/article/fde-casebook-admission)：案例的字段与收录要求。

## 参考来源

- [SimpleChat 项目文档](https://microsoft.github.io/simplechat/)：功能、架构、部署与管理的总入口。
- [SimpleChat 项目仓库](https://github.com/microsoft/simplechat)：源码、发布信息与许可证文件。
- [SimpleChat 架构](https://microsoft.github.io/simplechat/explanation/architecture/)：组件、数据路径、安全边界与架构图。
- [部署路径选择](https://microsoft.github.io/simplechat/start/deployment-options/)：可用部署方式与前提条件。
- [Azure Developer CLI 部署指南](https://microsoft.github.io/simplechat/reference/deploy/azd-cli_deploy/)：部署与部署后配置的身份、权限和网络要求。
- [治理设置](https://microsoft.github.io/simplechat/admin/governance/)：功能、委派项目与 MCP 治理策略。
- [创建文件同步](https://microsoft.github.io/simplechat/guides/create-a-file-sync/)：远程数据源导入与工作区权限的边界。
