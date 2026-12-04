---
title: 内容理解快速开始
slug: content-understanding-quickstart
category: 专用 AI 服务 > 文档与内容理解
type: Post
status: Published
last_synced_at: 2026-11-30
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/guardrails
  - https://learn.microsoft.com/en-us/python/api/azure-ai-contentunderstanding/azure.ai.contentunderstanding.models.analysisresult?view=azure-python-preview
read_scope: 正文已读
content_role: runbook
volatility: high
---

# 内容理解快速开始

使用 Python 调用预置发票分析器处理一份示例文档，等待分析完成后输出识别出的客户名称和发票日期。

## 前置条件

- Azure 订阅，以及在受支持区域创建的 Microsoft Foundry 资源。从资源的“密钥和终结点”页面获取终结点与密钥。
- 按[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api)为资源配置默认模型部署；可通过 Content Understanding Studio 配置。
- 已安装 Python 和 pip，运行环境可以访问 Azure 服务。示例发票 URL 也需可供服务访问。
- 本示例使用密钥进行测试。密钥不要写入代码，生产环境应安全保存并定期轮换；身份认证选项见官方快速开始。

## 步骤

1. 在终端执行 `python -m pip install --pre azure-ai-contentunderstanding`。该安装方式允许安装预发行版本，SDK 版本与支持状态见官方快速开始。
2. 在运行程序的环境中设置 `CONTENTUNDERSTANDING_ENDPOINT` 和 `CONTENTUNDERSTANDING_KEY`，值分别为资源终结点和密钥。确保启动 Python 的终端能读取这两个变量。
3. 将以下代码保存为 `content_understanding_quickstart.py`，在同一终端执行 `python content_understanding_quickstart.py`。

```python
import os

from azure.ai.contentunderstanding import ContentUnderstandingClient
from azure.ai.contentunderstanding.models import AnalysisInput
from azure.core.credentials import AzureKeyCredential

endpoint = os.environ["CONTENTUNDERSTANDING_ENDPOINT"]
key = os.environ["CONTENTUNDERSTANDING_KEY"]
client = ContentUnderstandingClient(endpoint=endpoint, credential=AzureKeyCredential(key))

invoice_url = (
    "https://raw.githubusercontent.com/Azure-Samples/"
    "azure-ai-content-understanding-assets/main/document/invoice.pdf"
)
poller = client.begin_analyze(
    analyzer_id="prebuilt-invoice",
    inputs=[AnalysisInput(url=invoice_url)],
)
result = poller.result()

if result.warnings:
    print("分析警告:", result.warnings)

if not result.contents:
    print("未返回文档内容")
else:
    fields = result.contents[0].fields or {}
    for name in ("CustomerName", "InvoiceDate"):
        field = fields.get(name)
        print(f"{name}: {field.value if field else '未返回'}")
```

`poller.result()` 通过 SDK 等待异步分析完成，失败时抛出错误。完整示例与配置步骤见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api)，选择 Python。

![图：内容理解快速开始的调用时序：程序提交分析，SDK 等待异步结果，程序读取字段（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/content-understanding-quickstart-01.png)

## 验证

运行成功后，终端输出客户名称和发票日期，例如：

```text
CustomerName: <识别出的客户名称>
InvoiceDate: <识别出的发票日期>
```

字段缺失时显示“未返回”，结果或字段值因文档内容而异。将结果用于自动化流程前，检查分析结果与警告。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 提示缺少包或环境变量 | 在运行脚本的 Python 环境中安装 SDK，并检查当前环境中的变量 |
| 分析请求失败或提示缺少模型 | 检查终结点、密钥、资源区域和默认模型部署，并根据返回的错误排查 |
| 等待后没有字段 | 检查输入文档与分析器配置；字段可能因原文缺失、抽取失败或护栏限制而为空 |
| 需要检查轮询过程 | SDK 的 `poller.result()` 等待结果；REST 的提交、轮询地址和状态说明见官方快速开始 |

## 清理资源

测试结束后删除不再使用的 Foundry 资源或资源组，避免持续计费；不要删除其他应用仍在使用的资源或部署。

## 限制

- 区域、输入格式、模型部署与 SDK 支持状态见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api)。
- 其他语言与 REST 的完整步骤见同一快速开始，在页面选择对应语言。

## 参考来源

- [Quickstart: REST API and SDKs for Content Understanding](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-rest-api)：资源与默认模型部署、Python SDK 安装、分析与结果读取，以及 REST 轮询。
- [Guardrails in Azure Content Understanding](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/guardrails)：警告、字段缺失与护栏阻止时的结果处理。
- [AnalysisResult 类](https://learn.microsoft.com/en-us/python/api/azure-ai-contentunderstanding/azure.ai.contentunderstanding.models.analysisresult?view=azure-python-preview)：Python 分析结果中的内容和警告字段。
