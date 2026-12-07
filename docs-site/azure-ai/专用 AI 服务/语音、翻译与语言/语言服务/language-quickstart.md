---
title: 语言服务快速开始
slug: language-quickstart
category: 专用 AI 服务 > 语音、翻译与语言 > 语言服务
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-detection/quickstart
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/quickstart
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/conversational-language-understanding/quickstart
read_scope: 正文已读
---

使用 Azure Language 的 Python SDK 检测一段文本的语言。运行需要 Azure Language 资源、密钥、终结点和 Python 环境。其他功能与编程语言的示例见对应的官方快速开始。

## 前置条件

- Azure 订阅、Language 资源及其密钥与终结点。创建资源和获取凭据的步骤见[语言检测快速开始](https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-detection/quickstart)。
- 按官方快速开始准备 Python 环境，将密钥和终结点分别设置为环境变量 `LANGUAGE_KEY` 与 `LANGUAGE_ENDPOINT`。不要将密钥写入代码。

## 步骤

1. 安装 Python 客户端库：`pip install azure-ai-textanalytics`。
2. 将以下代码保存为 `detect_language.py`，在设置了环境变量的终端中运行 `python detect_language.py`。

### 最小示例（语言检测，Python）

示例改编自官方快速开始 [Quickstart: Detect the language of text](https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-detection/quickstart)。

```python
import os

from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential

client = TextAnalyticsClient(
    endpoint=os.environ["LANGUAGE_ENDPOINT"],
    credential=AzureKeyCredential(os.environ["LANGUAGE_KEY"]),
)

documents = ["Ce document est rédigé en Français."]
response = client.detect_language(documents=documents, country_hint="us")[0]
print("Language: ", response.primary_language.name)
```

## 验证

预期输出：

```console
Language:  French
```

## 功能快速开始

| 功能 | 快速开始 |
| --- | --- |
| 语言检测 | [Quickstart: Detect the language of text](https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-detection/quickstart) |
| 个人信息检测 | [PII 检测快速开始](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/quickstart) |
| 对话语言理解 | [Quickstart: conversational language understanding](https://learn.microsoft.com/en-us/azure/ai-services/language-service/conversational-language-understanding/quickstart) |

其他功能见[语言服务概览](https://docs.lunalight.top/article/language-overview)，完整功能列表见[官方概览页](https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview)。

## 常见问题

- 出现 `KeyError` 时，检查运行程序的终端是否设置了两个环境变量。
- 认证或连接失败时，检查密钥与终结点是否来自同一资源，并查看错误信息。
- 未获得预期结果时，对照[语言检测快速开始](https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-detection/quickstart)检查运行环境和响应。

## 清理资源

不再使用资源时，按[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-detection/quickstart)清理资源，避免继续计费。删除资源组前，确认其中的其他资源也不再使用。

## 限制

- 功能的可用状态、语言支持范围和其他编程语言的调用方式见各功能的官方页面。

## 参考来源

- [What is Azure Language in Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview)：功能范围与接入入口。
- [Quickstart: Detect the language of text](https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-detection/quickstart)：通用步骤与语言检测示例的来源。
- [PII 检测快速开始](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/quickstart)：文本个人信息检测示例。
- [Quickstart: conversational language understanding](https://learn.microsoft.com/en-us/azure/ai-services/language-service/conversational-language-understanding/quickstart)：对话语言理解的快速开始。
