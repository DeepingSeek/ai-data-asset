---
title: fine-tuning：Foundry 微调的两条路径
slug: samples-foundry-fine-tuning
category: 学习路径与样例代码 > 示例仓库
type: Post
status: Published
last_synced_at: 2026-12-09
content_role: decision
volatility: high
sources:
  - https://github.com/microsoft-foundry/fine-tuning
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/fine-tuning-considerations
read_scope: 正文已读（README 的两种训练方式对比、模型与能力说明、仓库结构、注意事项）；托管训练与编程式训练目录内的 notebook 与配方未逐个打开
---

# fine-tuning：Foundry 微调的两条路径

fine-tuning 仓库提供 Microsoft Foundry 微调的示例、数据集与指南，分为托管训练与编程式训练两条路径。微调会改变模型本身的行为，与调整提示词或智能体配置不同。读者应先判断是否需要微调，再选择路径。

## 解决的典型问题

- 什么情况下应该微调，而不是先改提示词或智能体？见“是否需要微调”。
- 托管训练与编程式训练怎样选？见“两条路径的权衡”。
- 训练前后还需要做什么？见“上线前的判断”。

## 是否需要微调

微调适合以下情况：

- 需要模型稳定地遵循某种输出风格或领域行为，提示词难以维持。
- 希望把较大模型的效果迁移到较小模型，即蒸馏。
- 已有足够数量、质量可靠的训练样本，并且能用留出数据评测结果。

以下情况通常不需要微调，应先处理其他环节：

- 提示词、检索或智能体的工具配置还没有调优。
- 缺少高质量样本，或无法定义可衡量的评测标准。
- 需求经常变化，模型训练的周期与成本难以支撑。

判断时可参考官方的[微调考量](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/fine-tuning-considerations)。

![图：微调决策，先判断提示词、检索或智能体配置能否满足需求，再判断样本与评测条件，最后选择托管训练或编程式训练](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/samples-foundry-fine-tuning-01.png)

## 两条路径的权衡

| 比较项 | 托管训练 | 编程式训练 |
| --- | --- | --- |
| 工作方式 | 提交数据与设置，Foundry 运行训练任务 | 编写 Python 训练循环，Foundry 执行训练与采样操作 |
| 适合的人 | 初学者，或偏好预定义流程的 AI 工程师 | 有经验的机器学习从业者，需要自定义训练流程 |
| 可以控制的内容 | 数据、支持的超参数，以及强化微调的评分器 | 损失函数、奖励、rollout、梯度累积、更新与检查点 |
| 训练方法 | 按模型提供的监督微调、偏好优化与强化微调，以及教师模型生成数据的蒸馏 | 监督微调、强化学习、偏好学习、蒸馏与自定义损失的配方 |

编程式训练需要单独申请访问权限，申请与审批流程见仓库的说明。在申请通过前，不要创建训练会话。

## 选择路径

- **第一次微调，或希望减少底层细节**：从托管训练开始。仓库的托管训练指南与学习路径按阶段组织了 notebook，每个示例自带数据与设置模板。
- **需要自定义训练循环**：选择编程式训练，并先阅读仓库中的环境设置、训练概念与排错说明。

两条路径的可用模型并不相同。在开始前，先查看仓库的模型说明与官方的模型可用性页面，再确定路径。

## 上线前的判断

- 训练完成不代表应用质量达标，也不会自动创建推理终结点。上线前需要在留出的数据上评测质量与安全。
- 训练、托管与推理可能分别计费。价格以官方价格页为准，本页不转述价格。
- 模型、数据集与依赖可能有各自的许可条款，使用前逐一确认。
- 实验结束后，清理不再使用的训练任务与部署。

## 限制

- 仓库中的示例用于实验。生产使用前需要独立验证。
- 托管训练的 notebook 通过离线校验，但离线校验不等于云端运行成功。以实际运行结果为准。

## 相关页面

- [模型选择与生命周期](https://docs.lunalight.top/article/foundry-model-selection-lifecycle)：选择模型时需要考虑的因素。
- [部署类型](https://docs.lunalight.top/article/foundry-deployment-types)：训练后的模型以哪种方式部署。
- [评测数据集准备](https://docs.lunalight.top/article/eval-dataset-preparation)：留出数据与评测集的准备方法。
- [评测指标与方法](https://docs.lunalight.top/article/eval-metrics-methods)：衡量微调效果的指标。
- [Microsoft Foundry 组织示例仓库导览](https://docs.lunalight.top/article/samples-microsoft-foundry-overview)：组织内全部仓库的分组。

## 参考来源

- [fine-tuning 仓库](https://github.com/microsoft-foundry/fine-tuning)：两条路径的说明、模型列表与仓库结构。
- [何时进行微调](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/fine-tuning-considerations)：微调的适用判断。
