---
title: 对话代理加速器：CLU、CQA 与检索回退的实现案例
slug: case-language-openai-conversational-agent
category: 场景与案例 > 客户服务分析
type: Post
status: Published
last_synced_at: 2026-12-08
content_role: casebook
volatility: high
sources:
  - https://github.com/Azure-Samples/Azure-Language-OpenAI-Conversational-Agent-Accelerator
  - https://learn.microsoft.com/azure/ai-services/language-service/conversational-language-understanding/overview
  - https://learn.microsoft.com/azure/ai-services/language-service/question-answering/overview
  - https://learn.microsoft.com/azure/ai-services/language-service/personally-identifiable-information/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/orchestration-workflow/overview
  - https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview
  - https://azure.microsoft.com/pricing/calculator
  - https://prices.azure.com/api/retail/prices
read_scope: 正文已读（仓库 README、路由与编排代码、基础设施模板与示例数据目录；未部署，未逐文件核对 Semantic Kernel 代理代码）
---

# 对话代理加速器：CLU、CQA 与检索回退的实现案例

Azure-Language-OpenAI-Conversational-Agent-Accelerator 是 Azure 示例仓库。它在聊天应用前面加一层路由：预设问题直接返回固定答案，预定义的意图调用业务函数，其余问题交给检索增强生成（RAG）回答。本案例说明它的路由方式、部署组件和需要改造的部分，帮助团队判断是否以它为起点。仓库目前在 GitHub 上设为只读，不再接收更新。

## 场景

仓库以虚构的户外用品零售商 Contoso Outdoors 作为示例。客户在聊天界面提问，问题大致分三类：

| 问题类型 | 示例 | 适合的处理方式 |
| --- | --- | --- |
| 有固定答案的政策问题 | 退货政策是什么 | 预设问答对（CQA） |
| 可归入预定义意图的业务动作 | 查询订单状态，取消订单，查询退款 | 意图识别（CLU）加业务函数 |
| 其他问题 | 冬季适合哪种帐篷 | 检索产品资料，由模型生成回答 |

仓库指出，只靠 RAG 时，资料里没有的问题需要改写资料才能修正，订单状态这类动态信息也无法靠资料回答。CQA 与 CLU 用来处理这两类问题，RAG 保留为其余问题的回退路径。

## 条件

典型的落地团队具备以下条件：

- 有 Azure 订阅，并能创建资源组、资源和角色分配。README 建议使用订阅的所有者权限，较小的权限也能部署。
- 业务部门提供问答对、意图定义与示例话语，以及产品资料，并负责更新。仓库的示例数据位于 `infra/data` 目录。
- 目标区域有足够的对话模型与嵌入模型配额。配额不足会导致部署失败，README 对此有明确警告。
- 部署环境能访问 GitHub。容器启动时会从 GitHub 拉取仓库，并安装 Node.js 与 Python 依赖。
- 启用个人信息检测时，需要语言服务的个人信息检测能力。部署参数默认只脱敏组织名与人名。
- 应用默认通过公网地址访问。上线前需要按 README 的建议限制访问范围。

## 方案

![图：仓库的编排流程，用户消息经语言服务判断路由，再进入 CLU、CQA 或 RAG 回退（来源：仓库 README）](https://raw.githubusercontent.com/Azure-Samples/Azure-Language-OpenAI-Conversational-Agent-Accelerator/main/docs/images/architecture.png)

### 组件

| 组件 | 职责 |
| --- | --- |
| Azure Container Instances | 运行 Python 后端（FastAPI），并提供已构建的网页前端 |
| Foundry 资源与代理项目 | 承载模型部署与语言能力，并提供代理项目的端点 |
| CLU | 识别用户话语的意图与实体，意图需由业务定义 |
| CQA | 按预设问答对返回答案 |
| 编排项目 | 在 CLU 与 CQA 之间做选择，用于 ORCHESTRATION 路由 |
| 个人信息检测 | 启用时，在内容送入模型前替换人名与组织名 |
| 对话模型与嵌入模型 | 把用户消息拆成多条话语；RAG 回退时生成回答 |
| Azure AI Search | 保存产品资料的索引，供 RAG 回退检索 |
| Azure Storage | 保存资料文件，供建立索引 |
| 托管标识 | 应用访问上述服务的身份，部署时分配所需角色 |

### 路由方式

仓库用 `RouterType` 选择路由策略。部署参数默认使用 ORCHESTRATION。

| 路由值 | 处理方式 |
| --- | --- |
| BYPASS | 不做路由，只调用回退函数 |
| CLU | 只调用 CLU，意图未识别或置信度不足时回退 |
| CQA | 只调用 CQA，无答案或置信度不足时回退 |
| ORCHESTRATION | 由编排项目在 CLU 与 CQA 之间选择 |
| FUNCTION_CALLING | 由模型的函数调用在 CLU 与 CQA 之间选择 |
| TRIAGE_AGENT | 由意图路由代理调用 CLU 与 CQA 工具，代理在 Semantic Kernel 群聊编排中担任调度角色 |

回退路径由 RAG 担任。API 调用失败、置信度不足、CLU 无意图或 CQA 无答案时，都会进入回退。

### 请求处理流程

以 `unified_app.py` 为例，一条用户消息的处理顺序如下：

1. 启用个人信息检测时，先把消息中的人名与组织名替换为占位符。
2. 模型把消息拆成多条话语。拆分结果无法解析时，代码返回固定的拒答文本，不进入路由。
3. 对每条话语，还原占位符，调用语言服务检测语言，再按路由策略处理。
4. CLU 结果：按意图名调用 `clu_hooks.py` 中同名的函数，把识别到的实体传入，返回函数结果。
5. CQA 结果：直接返回答案。
6. 回退：检索 AI Search 中的产品资料，由对话模型生成回答。
7. 返回每条话语的回答列表。

### 部署

仓库通过 Azure Developer CLI（azd）部署。部署会创建 Azure 资源，用示例数据建立语言服务的 CLU、CQA 与编排项目，并建立搜索索引。部署完成后，README 建议再等待几分钟，让应用完成依赖安装。修改示例数据后，需要重新运行部署。

默认应用模式是 Semantic Kernel 代理模式，启动时需要通过代理 ID 检查，缺失时直接报错退出。`UNIFIED` 模式不依赖代理，只使用上面的路由流程。

## 成本模块

价格为 2026-12-08 的 Azure 公开零售价，币种美元，区域为美国东部（eastus），为未税、未折扣的按需价，来源见 [Azure 零售价接口](https://prices.azure.com/api/retail/prices)。用量为示例假设，用于比较各项的量级。实际费用以 [Azure 定价计算器](https://azure.microsoft.com/pricing/calculator) 或合同为准。

![图：对话代理加速器的月成本结构：用量驱动、计费项与未计入项](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/case-language-openai-conversational-agent-02.png)

示例假设如下：

- 每月 30,000 条用户消息，每条平均拆成 2 条话语，即 60,000 条话语。
- 话语中的 30% 进入 RAG 回退，即 18,000 次回退。
- 配置取仓库默认值：路由为 ORCHESTRATION，启用个人信息检测，对话模型为 gpt-4o-mini 全球标准部署，嵌入模型为 text-embedding-ada-002 全球部署。
- 拆分消息时每次输入 300 个 token、输出 60 个；回退时输入 2,000 个 token（含检索片段）、输出 300 个；回退查询的嵌入为 30 个 token。
- 容器实例为 1 vCPU、1 GB，全月运行；AI Search 为 Standard S1 的 1 个单位；资料为 2 GB 的热层存储。
- 语言检测与个人信息检测按标准层的文本记录单价计算。编排调用的计费口径以定价页为准，此处按 CLU 的文本记录单价估算。

| 成本项 | 计量单位 | 单价（美元） | 月用量（示例） | 月费用（美元） |
| --- | --- | --- | --- | --- |
| 语言检测 | 每 1,000 条文本记录 | 1.00 | 60,000 条 | 60.00 |
| 编排调用（按 CLU 单价估算） | 每 1,000 条文本记录 | 2.00 | 60,000 条 | 120.00 |
| 个人信息检测 | 每 1,000 条文本记录 | 1.00 | 30,000 条 | 30.00 |
| 对话模型输入：拆分（gpt-4o-mini，全球标准） | 每 100 万 token | 0.15 | 9 百万 token | 1.35 |
| 对话模型输出：拆分 | 每 100 万 token | 0.60 | 1.8 百万 token | 1.08 |
| 对话模型输入：回退 | 每 100 万 token | 0.15 | 36 百万 token | 5.40 |
| 对话模型输出：回退 | 每 100 万 token | 0.60 | 5.4 百万 token | 3.24 |
| 嵌入（text-embedding-ada-002，全球） | 每 100 万 token | 0.10 | 0.54 百万 token | 0.05 |
| 容器实例 vCPU | 每 vCPU 小时 | 0.0405 | 730 小时 | 29.57 |
| 容器实例内存 | 每 GB 小时 | 0.00445 | 730 小时 | 3.25 |
| AI Search Standard S1 | 每单位每小时 | 0.336 | 730 小时 | 245.28 |
| Blob 存储热层 LRS | 每 GB 每月 | 0.0208 | 2 GB | 0.04 |
| **合计（12 项，取两位小数）** | | | | **499.26** |

以下项目未计入合计：

- 网络出口流量，以及索引建立时一次性的资料嵌入。
- 缓存命中的折扣。价格接口没有返回 gpt-4o-mini 的缓存计量，因此按全额计算，属于上限估算。
- Batch、预留实例与承诺层级。

费用结构：

- AI Search 是最大的单项，占合计的 49.1%。它按单位全月计费，与消息量无关。
- 语言服务合计 210.00 美元，占 42.1%。语言检测与编排调用都按话语计费，话语数是主要驱动。
- 对话模型合计 11.07 美元，占 2.2%。
- 每增加 1,000 条用户消息，语言服务约增加 7.00 美元，按每条消息 2 条话语计。

可以参考的降本方式：

- 减少拆分出的话语数。每条话语都会触发语言检测与编排调用，话语数直接决定语言服务的用量。
- 部署后按实际消息量与话语数替换示例假设，并在 Azure Monitor 中设置预算与告警。

## 结果

仓库提供可部署的参考实现，并附带示例数据。它交付的能力包括：

- 网页聊天界面，以及 README 列出的示例问题：退货政策、订单状态、冬季帐篷、靴子。
- CLU、CQA 与编排项目的示例数据，以及一份示例产品资料的搜索索引。
- 六种路由策略，以及 RAG 回退。
- 可选的个人信息脱敏，以及托管标识的角色分配。
- 两种应用模式：默认的 Semantic Kernel 代理模式与直接调用模式。

仓库没有客户的实测结果，也没有公开的准确率或响应时间数据。业务效果需要在目标环境中测量。建议用真实问题验证以下几点：

- CQA 的预设答案是否对应到原问题，换一种问法是否仍能命中。
- CLU 在一组带标签话语上的识别准确率，以及置信度阈值的取舍。
- 无法识别的问题是否正确回退到 RAG，回退的回答是否依据检索到的资料。
- 启用脱敏时，人名与组织名是否被替换，回答中是否正确还原。
- 每轮对话的模型调用次数与 token 用量，用于估算成本。

评测方法见[运行评测](https://docs.lunalight.top/article/foundry-run-evaluation)，指标定义见[评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)。

## 限制

- 仓库已在 GitHub 上设为只读，不再接收修复与更新。使用前需核对依赖的 SDK 与服务接口，必要时在自己的仓库中维护。
- README 中的部分文件名与当前代码不符。README 提到的 `server.py` 与 `container_group.bicep` 不在仓库中，入口为 `unified_app.py` 或 `semantic_kernel_app.py`，部署模板为 `container_instance.bicep`。
- 订单取消、退款与订单状态的处理是示例逻辑，返回固定文本。接入真实场景需要连接订单系统。
- 个人信息检测的映射固定保存在会话编号 0 下，所有请求共用。并发请求时映射会相互覆盖，可能导致脱敏还原错误。这是按代码推断的结论，未运行验证。单用户顺序测试不会暴露这个问题。
- `unified_app.py` 中，CLU 识别出的意图若没有同名的 hook 函数，代码会抛出异常，且未做捕获。新增意图时需同步添加函数。
- 容器启动时从 GitHub 拉取代码并安装依赖。如需可复现的部署，应固定到具体提交，并自行保存依赖。
- 应用默认经公网访问，需按 README 的建议限制访问。
- 上线前需按仓库的 RAI_FAQ 与所用服务的透明度说明评估风险。
- 本案例基于仓库内容整理，未做部署验证，也未逐文件审计 Semantic Kernel 代理代码。许可证为 MIT，以仓库中的 LICENSE.md 为准。
- Azure AI Language、Azure OpenAI 与 AI Search 的功能、区域、价格与可用状态，以官方页面为准。

## 相关页面

- [SimpleChat 企业知识问答实现案例](https://docs.lunalight.top/article/case-simplechat-knowledge-assistant)：另一个开源的知识问答实现，以文档工作区为主。
- [实时语音客服加速器案例](https://docs.lunalight.top/article/case-realtime-call-center-accelerator)：同类客户服务场景的语音版本。
- [企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)：企业知识问答的数据流与验收。
- [RAG 参考架构](https://docs.lunalight.top/article/rag-reference-architecture)：本案例回退路径所用的检索增强生成。
- [语言服务快速开始](https://docs.lunalight.top/article/language-quickstart)：语言服务的入门步骤。
- [个人信息检测快速开始](https://docs.lunalight.top/article/language-pii-quickstart)：个人信息检测的入门步骤。
- [四类场景的选型对比](https://docs.lunalight.top/article/scenario-comparison)：判断问题属于哪类场景。
- [FDE 交付案例收录规范](https://docs.lunalight.top/article/fde-casebook-admission)：案例的字段与收录要求。

## 参考来源

- [Azure-Language-OpenAI-Conversational-Agent-Accelerator 仓库](https://github.com/Azure-Samples/Azure-Language-OpenAI-Conversational-Agent-Accelerator)：README、路由与编排代码、基础设施模板与示例数据。
- [对话语言理解概述](https://learn.microsoft.com/azure/ai-services/language-service/conversational-language-understanding/overview)：仓库 README 引用的 CLU 产品文档。
- [自定义问答概述](https://learn.microsoft.com/azure/ai-services/language-service/question-answering/overview)：仓库 README 引用的 CQA 产品文档。
- [个人信息检测概述](https://learn.microsoft.com/azure/ai-services/language-service/personally-identifiable-information/overview)：仓库 README 引用的个人信息检测文档。
- [编排工作流概述](https://learn.microsoft.com/en-us/azure/ai-services/language-service/orchestration-workflow/overview)：仓库 README 引用的编排项目文档。
- [托管标识概述](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)：应用访问服务的身份方式。
- [Azure 定价计算器](https://azure.microsoft.com/pricing/calculator)：估算各项资源的费用。
