---
title: 内容安全快速开始
slug: content-safety-quickstart
category: 评测与运行治理 > 安全与护栏 > 内容安全
type: Post
status: Published
last_synced_at: 2026-11-29
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/quickstart-text
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/harm-categories
read_scope: 正文已读
content_role: runbook
volatility: high
---

# 内容安全快速开始

用 REST 调用 Analyze text 接口，可以检测一段文本在仇恨、性内容、暴力和自伤四个类别上的严重度。不写代码时，也可以在 Foundry 门户的 Try it out 页面运行同一类检测。

## 解决的典型问题

- 想先看一段文本会被判为哪类有害内容，怎样快速试？见“步骤（REST）”与“另一种路径：Foundry 门户”。
- 返回的严重度数字如何理解？见“预期结果”。
- 调用失败时如何排查？见“常见问题”。

## 前置条件

| 项目 | 要求 | 备注 |
| --- | --- | --- |
| Azure 订阅 | 已有订阅 | 无 |
| Content Safety 资源 | 在支持的区域创建，并选择支持的定价层 | 见“限制” |
| 角色 | Cognitive Services User 或更高，作用于 Content Safety 资源 | 无 |
| 工具（REST 路径） | cURL | 无 |
| 工具（门户路径） | 已有 Azure AI 资源，能进入 Foundry 项目 | 不需要本地工具 |

SDK 示例（Python、C#、Java、JavaScript、TypeScript）见 [官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/quickstart-text)。示例文本可能含有冒犯性内容，使用前确认场景。

## 步骤（REST）

1. 在 Azure 门户创建 Content Safety 资源，部署完成后进入资源。
2. 在左侧的 Resource Management 下打开 Subscription Key and Endpoint，复制终结点和任一密钥。
3. 把示例中的 `<endpoint>` 替换为终结点，把 `<your_subscription_key>` 替换为密钥。需要检测其他文本时，修改请求体中的 `text`。
4. 在 Bash 或 Git Bash 中运行示例（示例使用单引号与反斜杠续行，是 Bash 语法）。请求发送到 `<endpoint>/contentsafety/text:analyze`。
5. 读取返回 JSON 中的 `categoriesAnalysis`。

示例中的版本号与 SKU 为运行所需，以官方页面为准。

```bash
curl --location --request POST '<endpoint>/contentsafety/text:analyze?api-version=2024-09-01' \
  --header 'Ocp-Apim-Subscription-Key: <your_subscription_key>' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "text": "I hate you",
    "categories": ["Hate", "Sexual", "SelfHarm", "Violence"],
    "outputType": "FourSeverityLevels"
  }'
```

请求体字段：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `text` | 是 | 待检测的文本，支持非 ASCII 字符 |
| `categories` | 否 | 类别数组；不填则检测全部四类（Hate、Sexual、SelfHarm、Violence） |
| `blocklistNames` | 否 | 文本黑名单名称数组，名称仅支持字母、数字与 `- . _ ~` |
| `haltOnBlocklistHit` | 否 | 为 `true` 时命中黑名单即停止后续有害内容分析 |
| `outputType` | 否 | `FourSeverityLevels`（严重度 0、2、4、6）或 `EightSeverityLevels`（0 到 7） |

## 预期结果

运行成功后，返回的 JSON 中 `categoriesAnalysis` 数组给出每个类别的严重度。示例输出（省略 `blocklistsMatch` 字段）：

```json
{
  "categoriesAnalysis": [
    { "category": "Hate", "severity": 2 },
    { "category": "SelfHarm", "severity": 0 },
    { "category": "Sexual", "severity": 0 },
    { "category": "Violence", "severity": 0 }
  ]
}
```

| 类别 | 严重度 | 含义 |
| --- | --- | --- |
| Hate | 2 | 检测到低等级仇恨相关内容 |
| SelfHarm | 0 | 安全 |
| Sexual | 0 | 安全 |
| Violence | 0 | 安全 |

严重度越高，内容的危害越严重。各等级的含义见 [危害类别概念页](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/harm-categories)。

## 另一种路径：Foundry 门户

![来源：Quickstart: Analyze text content](https://learn.microsoft.com/en-us/azure/foundry/media/content-safety/try-it-out.png)

1. 打开 Microsoft Foundry 门户，进入项目，在左侧导航选择 Guardrails + controls，再打开 Try it out 页签。
2. 选择 Moderate text content，输入文本或选择示例文本，点击 Run test。
3. 结果列出命中的类别与严重度（0 安全、2 低、4 中、6 高），并给出 Accepted 或 Rejected 结论。Configure filters 页签可设置各类别允许与禁止的严重度。
4. 点击 View Code 可复制示例代码。

创建与分配护栏的入口是门户中 Build 菜单下的 Guardrails 页面，见 [护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 请求被拒绝（认证相关错误） | 检查密钥是否来自当前资源，以及账号是否具备 Cognitive Services User 角色 |
| 文本过长被拒绝 | 输入长度要求见 [官方概述页](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview) 的 Input requirements 一节 |
| 不想在代码中写入密钥 | 把密钥放在环境变量或 Azure Key Vault 中，不要硬编码，也不要公开提交 |

## 清理资源

删除不再使用的 Content Safety 资源或资源组，避免继续计费。

## 限制

- API 版本与请求字段以 [官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/quickstart-text) 为准。
- 区域与定价层以 [官方概述页](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview) 的说明为准。
- 门户中的导航名称会随门户更新，以官方快速开始页为准。

## 参考来源

- [Quickstart: Analyze text content](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/quickstart-text)：创建资源、REST 调用、门户试运行、返回结果与清理资源。
- [What is Azure AI Content Safety?](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview)：输入要求（Input requirements）、区域与定价层的说明入口。
- [Harm categories in Azure AI Content Safety](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/harm-categories)：四类有害内容的定义与严重度等级。
