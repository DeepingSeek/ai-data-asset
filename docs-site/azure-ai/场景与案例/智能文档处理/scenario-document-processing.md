---
title: 文档处理
slug: scenario-document-processing
category: 场景与案例 > 智能文档处理
type: Post
status: Published
last_synced_at: 2026-12-01
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing
  - https://github.com/microsoft/content-processing-solution-accelerator
read_scope: 正文已读
---

# 文档处理

合同、发票或理赔材料需要抽取字段并写入业务系统时，可采用置信度分流：高置信结果进入自动处理，低置信结果交由人工复核。标准单据先评估[文档智能概览](../../专用%20AI%20服务/文档与内容理解/document-intelligence-overview.md)中的预置模型；需要自定义 schema 或纳入人工复核流程时，再考虑本方案的内容处理流水线。

## 解决的典型问题

- 合同、发票与理赔单据靠人工录入，耗时且易错，怎样自动抽取？见“数据流”。
- 抽取结果格式不统一，下游系统无法直接使用，怎样输出固定结构？见“关键决策与权衡”。
- 只追求全自动会放大错误，怎样控制风险？见“人工复核流程”与“失败模式与验收”。

## 典型条件

适用于版式多样、需按固定 schema 抽取字段的非结构化文档。字段错误会带来业务后果时，需要人工复核与审计；团队也要能定义字段验收标准并安排复核人员。

不适用于：

- 标准单据且版式稳定，预置模型已覆盖所需字段。直接使用预置模型即可。
- 只需要回答开放问题，不需要结构化字段。这类需求见[企业知识助手](../企业知识问答/scenario-enterprise-knowledge-assistant.md)。
- 要求全部自动入库，又不接受人工复核。此流水线依赖人工复核来处理低置信结果。

## 组件与边界

| 概念 | 要解决的问题 | 参考方案中的对应组件 |
| --- | --- | --- |
| 内容上传与入口 | 接收文件，并附带处理要求与目标结构 | 前端网站（Container Apps） |
| 处理编排 | 选择处理流水线，协调各服务 | 处理 API 与编排代码（Container Apps）；替代方案为 Logic Apps 与 Azure Functions，适合流程简单、偏好低代码的团队 |
| 文字与版面抽取 | 识别图像、表格、图表中的文字 | [Content Understanding 概览](../../专用%20AI%20服务/文档与内容理解/content-understanding-overview.md)（Foundry Tools） |
| 结构映射与置信度 | 按自定义或行业 schema 生成结构化 JSON，并给出置信度 | 模型部署（Azure OpenAI 模型） |
| 异步事件 | 解耦上传、处理与结果写入 | Azure Queue Storage |
| 源文件与产物 | 保存原始文件、中间结果与最终输出 | Azure Blob Storage |
| 结果与审计 | 保存结构化结果、置信度与历史，便于审计与优化 | Azure Cosmos DB |
| 人工复核 | 查看结果、修正、添加备注并保存 | 监控网站 |
| 指标看板 | 展示成功率、单据类型分布、置信度趋势、人工修正模式 | Power BI |

## 数据流

1. 用户在前端上传文档、图片、合同或发票，并指定处理要求与目标 schema。
2. 处理 API 为文件选择流水线，并通过异步事件发起内容分析工作流。
3. 内容理解完成 OCR、版面与表格抽取，输出规范化文本。
4. 模型按 schema 映射字段，输出带置信度的 JSON。
5. 每个结果按置信度与阈值分流：达到阈值的自动入库，未达到的进入复核队列。
6. 复核员修正字段后，修正后的结果与修正记录写入结果存储。
7. 原始文件、中间结果、最终结果与处理指标分别保存，供审计与看板使用。

## 关键决策与权衡

字段抽取可走文档智能预置模型，或采用内容理解与生成式模型按 schema 映射字段。预置模型面向发票、收据和表单等格式明确的常见单据，能较快上线；自定义 schema 或多模态抽取需求可考虑本方案的内容处理流水线，需承担更多自定义代码与质量验证工作。

团队也可组合不同路径：标准单据使用预置模型，其他文档按版式选择自定义模型或通用模型抽取。模型选择的条件与代价见[文档智能概览](../../专用%20AI%20服务/文档与内容理解/document-intelligence-overview.md)。

## 人工复核流程

复核流程由三类角色完成：

- 复核员：修正低置信结果的字段，并添加备注。通常由熟悉单据业务的录入或理赔人员担任。
- 质检员：从自动入库的结果中抽样审计。质检员不复核自己修正过的结果。
- 场景负责人：定义阈值、抽检比例与验收上限，处理复核积压，并批准 schema 变更。

![图：置信度分流与复核回流：达到阈值的结果自动入库并抽检，未达到的进入复核队列，修正结果回流到阈值校准（自绘）](../../../../assets/diagrams/export/scenario-document-processing-01.png)

抽检比例的确定方法：

1. 按单据类型与版式分组，建立固定样本集，由质检员标注正确值。
2. 对自动入库的结果做分层抽样，按字段统计错误率。
3. 某组的错误率超过团队定义的验收上限时，提高该组的抽检比例，并校准阈值或补充样本。
4. 错误率连续多个周期达标后，再逐步降低抽检比例。新单据类型或新版式上线初期，使用初始的较高抽检比例。

复核结果回流：

1. 每次修正记录字段、单据类型、版式与修正原因。
2. 按类型汇总修正记录。同一字段反复被修正，说明 schema 描述或字段映射需要调整。
3. 修正结果与抽检样本加入固定评测集，用于下一次阈值校准与回归测试。
4. 采用自定义模型时，修正后的样本加入标注数据，用于重新训练。
5. 阈值只在校准结果支持时调整，每次调整记录调整原因与生效时间。

## 成本驱动因素

- 文档量，以及单份文档的页数与大小：决定抽取与处理的用量。
- 每份文档的模型调用次数与输入、输出 token 量：决定模型用量；按文档样本测量不同抽取路径的成本。
- 低置信比例：决定人工复核的工时。
- 抽检比例与审计频率：直接决定质检工时。
- 版式数量与模型重训频率：自定义模型的标注与训练成本随之增长。
- 原始文件、中间结果与审计记录的保留期：决定存储规模。

估算方法见[成本估算方法](../../架构与选型/成本与容量/cost-estimation-method.md)。

## 参考实现

- [多模态内容处理方案](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing)：对照组件与数据流，并查看文档智能预置模型替代选项。
- [content-processing-solution-accelerator](https://github.com/microsoft/content-processing-solution-accelerator)：参考实现仓库，可对照上文的组件边界与数据流。
- [文档智能快速开始](../../专用%20AI%20服务/文档与内容理解/document-intelligence-quickstart.md)：预置发票模型的调用示例。
- [内容理解快速开始](../../专用%20AI%20服务/文档与内容理解/content-understanding-quickstart.md)：用 REST 接口调用预置分析器处理发票。
- [Forgebook 配方集](../../MVP%20实验室与资源/示例仓库/samples-forgebook.md)：多模态配方，包含基于置信度的人工复核。

## 失败模式与验收

| 风险 | 表现 | 检查方法 |
| --- | --- | --- |
| 抽取错误 | 字段值与原文不一致 | 按字段类型抽样对账，统计字段级错误率 |
| 置信度失真 | 高置信结果仍有错误 | 按单据类型校准阈值，抽样审计高置信结果 |
| schema 变更 | 下游解析失败 | schema 版本化；变更前用固定样本回归 |
| 版式变化 | 同类单据的新版式准确率下降 | 按版式分组建立样本，分组评测 |
| 复核积压 | 低置信结果堆积，结果延迟 | 监控复核队列长度与等待时长，超出阈值时增加复核人力或调整分流 |

验收标准：

- 每类字段都有准确率目标，目标由业务方设定。
- 高置信自动入库的结果经抽样审计，错误率低于约定上限。
- 复核后的结果可追溯到原始文件与处理版本。

## 架构图

![非结构化内容抽取与映射的架构图](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/_images/multi-modal-content-processing.svg)

架构图来源：[Extract and Map Information from Unstructured Content - Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing)。

## 限制

- 内容处理参考架构展示典型实现组件，实际方案需按工作负载要求调整并验证。
- 组件的输入格式与服务限制，见[文档智能概览](../../专用%20AI%20服务/文档与内容理解/document-intelligence-overview.md)与[内容理解概览](../../专用%20AI%20服务/文档与内容理解/content-understanding-overview.md)。

## 参考来源

- [多模态内容处理方案](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/idea/multi-modal-content-processing)：方案组件与数据流，以及文档智能预置模型与自定义 schema 抽取的取舍。
- [content-processing-solution-accelerator](https://github.com/microsoft/content-processing-solution-accelerator)：参考实现仓库。
