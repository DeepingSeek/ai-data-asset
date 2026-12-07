---
title: 个人信息检测快速开始
slug: language-pii-quickstart
category: 专用 AI 服务 > 语音、翻译与语言 > 语言服务
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/quickstart
read_scope: 正文已读
---

用 Python 调用 Azure Language 的个人信息（PII）检测功能，识别一段文本中的敏感信息，并输出脱敏后的文本。运行需要 Language 资源的密钥与终结点，以及 Python 环境。

## 前置条件

- Azure 订阅和 Language 资源。创建资源并取得密钥与终结点的步骤见[凭据与端点说明](https://docs.lunalight.top/article/service-credentials-endpoints)。
- 本地已安装 Python。Python 版本要求以[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/quickstart)为准。

## 设置环境变量

示例读取两个环境变量：`LANGUAGE_KEY` 保存资源密钥，`LANGUAGE_ENDPOINT` 保存资源终结点。不要把密钥写进代码。

Windows（命令提示符）：

```console
setx LANGUAGE_KEY your-key
setx LANGUAGE_ENDPOINT your-endpoint
```

Linux 与 macOS（Bash）：

```bash
export LANGUAGE_KEY=your-key
export LANGUAGE_ENDPOINT=your-endpoint
```

`setx` 写入的变量在新打开的终端中生效，已打开的终端需要重新打开。`export` 只对当前终端生效。写入 shell 配置文件的方法见官方快速开始。

## 安装 Python 包

官方快速开始的 Python 示例使用以下客户端库版本：

```console
python -m pip install azure-ai-textanalytics==5.2.0
```

## 最小示例

将代码保存为 `pii_detection.py`，在设置了环境变量的终端中运行 `python pii_detection.py`。代码改编自官方快速开始的 Python 示例。

```python
import os

from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential

# This example requires environment variables named "LANGUAGE_KEY" and "LANGUAGE_ENDPOINT"
language_key = os.environ.get("LANGUAGE_KEY")
language_endpoint = os.environ.get("LANGUAGE_ENDPOINT")

if not language_key or not language_endpoint:
    raise ValueError("Missing LANGUAGE_KEY or LANGUAGE_ENDPOINT environment variables")


# Authenticate the client using your key and endpoint
def authenticate_client():
    ta_credential = AzureKeyCredential(language_key)
    text_analytics_client = TextAnalyticsClient(
        endpoint=language_endpoint,
        credential=ta_credential,
    )
    return text_analytics_client


client = authenticate_client()


# Example method for detecting sensitive information (PII) from text
def pii_recognition_example(client):
    documents = [
        "The employee's SSN is 859-98-0987.",
        "The employee's phone number is 555-555-5555.",
    ]
    response = client.recognize_pii_entities(documents, language="en")
    result = [doc for doc in response if not doc.is_error]
    for doc in result:
        print("Redacted Text: {}".format(doc.redacted_text))
        for entity in doc.entities:
            print("Entity: {}".format(entity.text))
            print("\tCategory: {}".format(entity.category))
            print("\tConfidence Score: {}".format(entity.confidence_score))
            print("\tOffset: {}".format(entity.offset))
            print("\tLength: {}".format(entity.length))


pii_recognition_example(client)
```

## 预期输出

程序对每段输入文本打印一行 `Redacted Text:`，其中的个人信息被替换为 `*`。随后逐条打印该文本中检测到的实体，每条包含 `Entity`（实体文本）、`Category`（类别）、`Confidence Score`（置信度）、`Offset`（起始位置）和 `Length`（长度）。

官方页面的输出样例中，类别包括 `PersonType`、`USSocialSecurityNumber` 和 `PhoneNumber`。实际输出取决于服务返回的结果。

## 排错

| 问题 | 检查点 |
| --- | --- |
| 出现 `ValueError: Missing LANGUAGE_KEY or LANGUAGE_ENDPOINT environment variables` | 两个环境变量是否已在运行程序的终端中设置。设置后重新打开终端。 |
| 认证或连接失败 | `LANGUAGE_KEY` 与 `LANGUAGE_ENDPOINT` 是否来自同一个 Language 资源 |
| 返回 `InvalidLanguage` 错误 | `language` 参数的语言代码（示例中为 `"en"`）是否在[支持的语言](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/language-support)列表中 |
| 某段文本没有出现在输出中 | 示例只打印未出错的文档，出错的文档不会出现在输出中 |

## 清理

不再使用时，删除 Language 资源，或删除其所在的资源组。删除资源组会同时删除组内的其他资源，操作前先确认这些资源不再使用。

## 限制

- 示例使用 API 密钥认证；部署到 Azure 的生产应用可用 Microsoft Entra ID 与托管标识，避免在应用中保存密钥。
- 示例只处理英语文本（`language="en"`）。可识别的个人信息类别与支持的语言以官方页面为准。
- 其他编程语言与 REST API 的调用方式见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/quickstart)。

## 相关页面

- [语言服务快速开始](https://docs.lunalight.top/article/language-quickstart)：语言检测的 Python 示例，使用相同的环境变量。
- [语言服务概览](https://docs.lunalight.top/article/language-overview)：语言服务各功能的范围与快速开始入口。

## 参考来源

- [PII 检测快速开始](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/quickstart)：Python 代码、环境变量、安装命令与输出样例的来源。
