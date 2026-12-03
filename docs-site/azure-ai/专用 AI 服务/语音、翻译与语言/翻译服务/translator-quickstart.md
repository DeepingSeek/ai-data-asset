---
title: 翻译快速开始
slug: translator-quickstart
category: 专用 AI 服务 > 语音、翻译与语言 > 翻译服务
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/quickstart/rest-api
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/how-to/migrate-to-2026-06-06
  - https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/reference/v3/reference
read_scope: 正文已读
---

使用 Python 调用 Translator 的经典文本翻译 REST 接口，将一句英文同时译为法语和祖鲁语。准备 Translator 资源、密钥以及运行 Python 的环境后，即可发送请求并检查返回的译文。

## 解决的典型问题

- 第一次调用 Translator 要准备哪些资源与密钥？见“前置条件”。
- 用 Python 发出一次翻译请求，请求应该怎么写？见“步骤（Python）”。
- 调用失败或结果不符合预期时，先查哪里？见“预期结果”与“常见问题”。

## 前置条件

| 项 | 要求 | 备注 |
| --- | --- | --- |
| Azure 订阅 | 必需 | 可免费创建 |
| Translator 资源 | 在 Azure 门户创建 | 学习阶段可用免费层，生产环境的价格层级见[翻译概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview) |
| 密钥与终结点 | 资源部署后在 Keys and Endpoint 页面获取 | 不要把密钥提交到公开仓库 |
| 区域 | 多服务或区域资源必须提供 | 单服务全局资源可省略 |
| 本地环境 | Python 与 pip | 安装 `requests` 依赖 |

![在 Translator 资源的 Keys and Endpoint 页面获取密钥、区域与终结点（来源：Quickstart: translate text programmatically）](https://learn.microsoft.com/en-us/azure/ai-services/translator/media/quickstarts/keys-and-endpoint-portal.png)

请求头：

| 请求头 | 要求 |
| --- | --- |
| Ocp-Apim-Subscription-Key | 必需，填入资源密钥 |
| Ocp-Apim-Subscription-Region | 多服务或区域资源必需；单服务全局资源可选 |
| Content-Type | 必需，值为 application/json |

## 步骤（Python）

1. 安装依赖：`pip install requests`。`uuid` 是 Python 标准库模块，无需单独安装。
2. 在终端设置环境变量 `TRANSLATOR_KEY`，填写资源密钥。多服务或区域资源还需设置 `TRANSLATOR_REGION`；单服务全局资源可不设置。不要把密钥写入代码或提交到仓库。
3. 将以下代码保存为 `translator-app.py`，在设置好环境变量的终端运行 `python translator-app.py`。

示例中的 API 版本为运行所需，以[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/quickstart/rest-api)为准。它使用经典接口与共享终结点，不能只替换版本号来迁移到新接口。使用虚拟网络或自定义终结点时，请按[接口参考](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/reference/v3/reference)配置请求路径与认证。

```python
import json
import os
import uuid

import requests

key = os.environ["TRANSLATOR_KEY"]
endpoint = "https://api.cognitive.microsofttranslator.com"
location = os.environ.get("TRANSLATOR_REGION")

params = {
    "api-version": "3.0",
    "from": "en",
    "to": ["fr", "zu"],
}
headers = {
    "Ocp-Apim-Subscription-Key": key,
    "Content-Type": "application/json",
    "X-ClientTraceId": str(uuid.uuid4()),
}
if location:
    headers["Ocp-Apim-Subscription-Region"] = location

body = [{"text": "I would really like to drive your car around the block a few times!"}]

response = requests.post(endpoint + "/translate", params=params, headers=headers, json=body, timeout=30)
response.raise_for_status()
print(json.dumps(response.json(), ensure_ascii=False, indent=4))
```

## 预期结果

成功时输出 JSON 数组，数组元素的 `translations` 列表包含两条译文：`to` 分别为 `fr` 和 `zu`，`text` 为对应译文。实际译文可能不同。

## 版本说明

示例使用经典文本翻译接口。新版接口的请求和响应结构不同；迁移时需要调整代码，具体格式和功能差异见[迁移指南](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/how-to/migrate-to-2026-06-06)。

## 常见问题

| 问题 | 检查点 |
| --- | --- |
| 缺少环境变量 | 当前终端是否已设置密钥 |
| 认证失败 | 密钥与区域是否来自同一个资源 |
| 区域相关报错 | 使用多服务或区域资源时是否填写了区域 |
| 请求格式错误 | 请求体是否为数组，Content-Type 是否为 application/json |

## 清理资源

使用完毕后，可在门户中删除该 Translator 资源或其所在的资源组，避免继续计费。具体操作见[快速开始](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/quickstart/rest-api)。

## 限制

- 请求限制与定价层级见[翻译概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview)中链接的服务限额页。
- 本页只演示 Python 样例，其他语言的写法见[快速开始](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/quickstart/rest-api)。

## 参考来源

- [文本翻译快速开始（REST API）](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/quickstart/rest-api)：资源准备、请求头、Python 请求示例与返回结果。
- [Azure Translator 概览](https://learn.microsoft.com/en-us/azure/ai-services/translator/overview)：服务范围与限额入口。
- [文本翻译迁移指南](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/how-to/migrate-to-2026-06-06)：版本对应关系。
- [经典接口参考](https://learn.microsoft.com/en-us/azure/ai-services/translator/text-translation/reference/v3/reference)：终结点与认证方式。
