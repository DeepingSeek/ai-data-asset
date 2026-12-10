---
title: 文档处理
slug: scenario-document-processing
category: 场景与案例 > 智能文档处理
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/pricing-explainer
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview
  - https://azure.microsoft.com/pricing/details/document-intelligence/
  - https://azure.microsoft.com/pricing/details/content-understanding/
  - https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/
  - https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/
  - https://azure.microsoft.com/zh-cn/pricing/details/storage/blobs/
  - https://azure.microsoft.com/pricing/details/storage/queues/
  - https://azure.microsoft.com/zh-cn/pricing/details/cosmos-db/
  - https://azure.microsoft.com/pricing/
  - https://prices.azure.com/api/retail/prices
  - https://github.com/microsoft/content-processing-solution-accelerator
read_scope: 正文已读（架构参考页、内容理解计费说明与概述、文档智能定价页、参考实现仓库概述）；成本模块单价取自 Azure 零售价接口（2026-12-04），定价页仅作入口，页面价格未直接读取
---

# 文档处理

合同、发票或理赔材料要抽取固定字段并写入业务系统时，用置信度分流：达到阈值的结果自动入库，未达到的进入人工复核。标准单据先用文档智能预置模型；版式多样、字段需要自定义、又必须保留复核流程的，才用本页的流水线。

## 解决的典型问题

- 理赔与合同材料靠人工录入，耗时且易错。怎样自动抽取？见“数据流”。
- 抽取结果格式不统一，下游系统无法直接解析。怎样输出固定结构？见“数据流”第 4 步与“关键决策与权衡”。
- 全自动入库会放大错误。怎样控制风险？见“人工复核流程”与“失败模式与验收”。

## 示意场景（假设）

以下是一家假设的保险公司，用于说明决策与成本测算，不对应真实客户。

- 每月处理约 30,000 份理赔材料，每份平均 8 页，按页数计约 40% 为扫描件。
- 每份材料需要抽取约 20 个自定义字段，写入理赔系统。
- 赔付金额和保单号出错会直接影响赔付，因此低置信结果必须人工复核。

这个场景决定了两个选择。理赔材料的版式多样，字段不在任何预置模型的字段列表中，所以走本页的自定义路径。同一公司的标准发票版式稳定，改用预置模型处理，计费口径也不同（见“成本模块”）。

## 典型条件

适用于版式多样、需要按固定 schema 抽取字段、字段错误会带来业务后果的文档。团队还要能定义字段的验收标准，并安排人员复核。

不适用于：

- 标准单据且版式稳定，预置模型已覆盖所需字段。直接使用预置模型，见“关键决策与权衡”。
- 只需要回答开放问题，不需要结构化字段。这类需求见[企业知识助手](https://docs.lunalight.top/article/scenario-enterprise-knowledge-assistant)。
- 要求全部自动入库，不接受人工复核。本流水线依赖复核处理低置信结果。

## 数据流

1. 用户在前端上传文档、图片、合同或发票，并指定处理要求与目标 schema。前端与处理 API 运行在 Container Apps 中。
2. 处理 API 为文件选择流水线，并把任务放入 Queue Storage。工作进程从队列取出任务，异步执行。
3. Content Understanding 完成 OCR、版面与表格抽取，输出规范化文本。
4. Azure OpenAI 模型部署按 schema 映射字段，输出带置信度的 JSON。
5. 每个结果按阈值分流：达到阈值的自动入库，未达到的进入复核队列。
6. 复核员修正字段后，修正结果与修正记录写入 Cosmos DB。
7. 源文件与中间产物存入 Blob Storage；结果、置信度与处理历史存入 Cosmos DB；Power BI 展示成功率、单据类型分布、置信度趋势与修正模式。

![非结构化内容抽取与映射的参考架构图（来源：Extract and Map Information from Unstructured Content - Azure Architecture Center）](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/_images/multi-modal-content-processing.svg)

## 关键决策与权衡

### 字段抽取用预置模型还是自定义 schema

预置模型面向发票、收据等格式固定的单据，字段由微软定义，上线快。自定义 schema 由团队定义字段，适合理赔、合同这类版式多样的材料。本页的流水线用内容理解做版面抽取，再由模型部署按自定义 schema 映射字段，需要维护更多代码与字段验证。

两种路径可以并存。标准发票走预置模型，理赔材料走自定义路径，两者的成本项不同，见“成本模块”。

### 是否保留人工复核

全自动入库省人工，但低置信字段的错误会直接进入赔付系统。在示意场景中，赔付错误的代价高于复核工时，因此保留复核。若结果只用于查询与统计，阈值可以放宽，复核比例随之下降。

## 人工复核流程

复核由三类角色完成：

- 复核员：修正低置信结果的字段，并添加备注。通常由熟悉单据业务的录入或理赔人员担任。
- 质检员：从自动入库的结果中抽样审计。质检员不复核自己修正过的结果。
- 场景负责人：定义阈值、抽检比例与验收上限，处理复核积压，并批准 schema 变更。

![置信度分流与复核回流：达到阈值的结果自动入库并抽检，未达到的进入复核队列，修正结果回流到阈值校准](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/scenario-document-processing-01.png)

抽检比例的确定方法：

1. 按单据类型与版式分组，建立固定样本集，由质检员标注正确值。
2. 对自动入库的结果做分层抽样，按字段统计错误率。
3. 某组的错误率超过验收上限时，提高该组的抽检比例，并校准阈值或补充样本。
4. 错误率连续多个周期达标后，再逐步降低抽检比例。新单据类型或新版式上线初期，使用较高的初始抽检比例。

复核结果回流：

1. 每次修正记录字段、单据类型、版式与修正原因。
2. 同一字段反复被修正，说明 schema 描述或字段映射需要调整。
3. 修正结果与抽检样本加入固定评测集，用于下一次阈值校准与回归测试。
4. 阈值只在校准结果支持时调整，每次调整记录原因与生效时间。

## 成本模块

价格为 2026-12-04 的 Azure 公开零售价，币种为美元，取美国东部（eastus）区域口径，不含税、折扣与协议价。模型按全球标准部署计价。单价取自 [Azure 零售价接口](https://prices.azure.com/api/retail/prices)，各项定价页见参考来源。用量为示意假设，对应上文的示意场景。实际费用以官方定价页或 Azure 定价计算器为准。

| 成本项 | 计量单位 | 单价（美元） | 月用量（假设） | 月费用（美元） |
| --- | --- | --- | --- | --- |
| 文档抽取，数字页（Content Understanding，Minimal 档） | 每 1,000 页 | 0.01 | 144,000 页（240,000 × 60%） | 1.44 |
| 文档抽取，扫描页（Content Understanding，Standard 档，版面分析） | 每 1,000 页 | 5.00 | 96,000 页（240,000 × 40%） | 480.00 |
| 模型输入（GPT-5.4 mini，全球标准部署） | 每 100 万输入 token | 0.75 | 12 亿 token（每页 5,000） | 900.00 |
| 模型输出（GPT-5.4 mini，全球标准部署） | 每 100 万输出 token | 4.50 | 7,200 万 token（每页 300） | 324.00 |
| 队列操作（Queue Storage，LRS） | 每 10,000 次操作 | 0.004 | 150,000 次（每份 5 次，30,000 份） | 0.06 |
| ![Azure Storage](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/storage/10086-icon-service-Storage-Accounts.svg) 存储（Blob Storage，热层，LRS） | 每 GB 每月 | 0.0208 | 100 GB（原始文件与中间产物） | 2.08 |
| ![Azure Cosmos DB](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/databases/10121-icon-service-Azure-Cosmos-DB.svg) 结果库（Cosmos DB，无服务器 RU） | 每 100 万 RU | 0.25 | 1,000 万 RU | 2.50 |
| **合计** | | | | **1,710** |

未计入：Cosmos DB 无服务器存储（单价未取得）与 Container Apps（实例数未确定），以官方定价页为准；上下文化默认不启用；文档智能预置抽取是可选路径，单价 1.50 美元/千页，仅作对照，不计入合计；人工复核按工时计，不计 Azure 费用。

主要驱动与降本做法：

- 模型输入 token 是最大驱动项，占合计的 52.6%（900.00 美元）。页数与每页输入 token 相乘即得输入费用。
- 扫描页版面分析占 28.1%（480.00 美元）。扫描页比例每增加 10 个百分点（即 24,000 页），该项约增加 120 美元。
- 把每页输入 token 从 5,000 降至 3,000（只送入与 schema 字段相关的文本，并用样本验证字段准确率），模型输入费用由 900.00 美元降至 540.00 美元（240,000 × 3,000 ÷ 1,000,000 × 0.75），月合计降至约 1,350 美元，减少约 21%。

![文档处理的成本结构与驱动变量：五类成本项、驱动变量与月用量费用公式](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/scenario-document-processing-02.png)

## 失败模式与验收

| 风险 | 表现 | 检查方法 |
| --- | --- | --- |
| 抽取错误 | 字段值与原文不一致 | 按字段类型抽样对账，统计字段级错误率 |
| 置信度失真 | 高置信结果仍有错误 | 按单据类型校准阈值，抽样审计高置信结果 |
| schema 变更 | 下游解析失败 | schema 版本化，变更前用固定样本回归 |
| 版式变化 | 同类单据的新版式准确率下降 | 按版式分组建立样本，分组评测 |
| 复核积压 | 低置信结果堆积，结果延迟 | 监控复核队列长度与等待时长，超过阈值时增加复核人力或调整分流 |

验收标准：

- 每类字段都有准确率目标，目标由业务方设定。
- 高置信自动入库的结果经抽样审计，错误率低于约定上限。
- 复核后的结果可追溯到原始文件与处理版本。

## 限制

- 参考架构展示典型组件，实际方案需按工作负载调整并验证。
- 其他分析器工作流可能比标准工作流消耗更多模型 token。本页的测算只按标准工作流。
- 单价、承诺层级与区域差异以官方定价页为准。

## 相关页面

- [文档智能概览](https://docs.lunalight.top/article/document-intelligence-overview)：预置模型的适用单据与输入限制。
- [内容理解概览](https://docs.lunalight.top/article/content-understanding-overview)：分析器、置信度与来源定位。
- [文档智能快速开始](https://docs.lunalight.top/article/document-intelligence-quickstart)：预置发票模型的调用示例。
- [内容理解快速开始](https://docs.lunalight.top/article/content-understanding-quickstart)：用 REST 接口调用预置分析器。
- [成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)：成本模型的建立步骤与对账方法。
- [Forgebook 配方集](https://docs.lunalight.top/article/samples-forgebook)：多模态配方，包含基于置信度的人工复核。
- [Text2SQL 与图表理解实现案例](https://docs.lunalight.top/article/case-text2sql-image-processing-ai-search)：开源实现，用 Document Intelligence 版面分析与图表描述处理含图表的文档。

## 参考来源

- [Extract and Map Information from Unstructured Content - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing)：参考架构图、组件与数据流、预置模型与自定义 schema 的替代方案，以及成本说明。
- [Azure Content Understanding 定价说明](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/pricing-explainer)：计费类别（内容抽取、上下文处理、模型 token）、文档按处理档计费的规则，以及只做抽取时不产生生成式费用。
- [What is Azure Content Understanding in Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview)：组件、置信度与来源定位的输出形式。
- [Azure Document Intelligence 定价](https://azure.microsoft.com/pricing/details/document-intelligence/)：按每 1,000 页计费的口径、承诺层级与训练按小时计费。成本模块中预置抽取的对照单价取自该页的零售价接口。
- [content-processing-solution-accelerator](https://github.com/microsoft/content-processing-solution-accelerator)：参考实现，包含抽取、映射、评估与保存阶段，评估结果用于引导人工复核。
- [Azure 零售价接口](https://prices.azure.com/api/retail/prices)：成本模块所有单价的数值来源，区域为美国东部（eastus），币种为美元，核对日期为 2026-12-04。
- [Azure Content Understanding 定价](https://azure.microsoft.com/pricing/details/content-understanding/)：文档抽取计费档的定价入口。
- [Azure OpenAI 定价](https://azure.microsoft.com/zh-cn/pricing/details/azure-openai/)：所选模型的输入与输出单价入口。
- [Azure Queue Storage 定价](https://azure.microsoft.com/pricing/details/storage/queues/)：队列操作单价入口。
- [Azure Blob Storage 定价](https://azure.microsoft.com/zh-cn/pricing/details/storage/blobs/)：热层存储单价入口。
- [Azure Cosmos DB 定价](https://azure.microsoft.com/zh-cn/pricing/details/cosmos-db/)：无服务器 RU 单价入口。
