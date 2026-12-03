---
title: 文档智能快速开始
slug: document-intelligence-quickstart
category: 专用 AI 服务 > 文档与内容理解
type: Post
status: Published
last_synced_at: 2026-11-30
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api
  - https://learn.microsoft.com/en-us/python/api/overview/azure/ai-documentintelligence-readme?view=azure-python
  - https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout
read_scope: 正文已读
content_role: runbook
volatility: high
---

# 文档智能快速开始

使用 Python 和预置版面模型分析一份示例文档，输出每页识别到的文本行。

## 前置条件

- Azure 订阅，以及已创建的 Document Intelligence 单服务资源或 Microsoft Foundry 多服务资源。从资源的“密钥和终结点”页面获取终结点与密钥。
- 已安装 Python 和 pip，运行环境可以访问 Azure 服务。示例文档的 URL 也需可供服务访问。
- 本示例使用密钥进行测试。云端应用优先使用 Microsoft Entra ID 与托管标识；密钥不要写入代码，生产环境应安全保存并定期轮换。

## 步骤

1. 在终端执行 `python -m pip install azure-ai-documentintelligence`。
2. 在运行程序的环境中设置 `DOCUMENTINTELLIGENCE_ENDPOINT` 和 `DOCUMENTINTELLIGENCE_API_KEY`，值分别为资源终结点和密钥。确保启动 Python 的终端能读取这两个变量。
3. 将以下代码保存为 `document_intelligence_quickstart.py`，在同一终端执行 `python document_intelligence_quickstart.py`。

```python
import os

from azure.ai.documentintelligence import DocumentIntelligenceClient
from azure.ai.documentintelligence.models import AnalyzeDocumentRequest
from azure.core.credentials import AzureKeyCredential

endpoint = os.environ["DOCUMENTINTELLIGENCE_ENDPOINT"]
key = os.environ["DOCUMENTINTELLIGENCE_API_KEY"]
client = DocumentIntelligenceClient(endpoint, AzureKeyCredential(key))

sample_url = (
    "https://raw.githubusercontent.com/Azure-Samples/"
    "cognitive-services-REST-api-samples/master/curl/form-recognizer/sample-layout.pdf"
)
poller = client.begin_analyze_document(
    "prebuilt-layout", AnalyzeDocumentRequest(url_source=sample_url)
)
result = poller.result()

for page in result.pages or []:
    print(f"第 {page.page_number} 页")
    for line in page.lines or []:
        print(line.content)
```

`poller.result()` 等待分析完成后返回结果。完整流程与发票模型示例见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api)，选择 Python。

## 验证

运行成功后，终端依次输出页码和识别出的文本行，例如：

```text
第 1 页
<识别出的文本行>
```

文本内容取决于输入文档；如文档没有识别到文本行，页码后不会有文本。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 提示缺少包 | 在运行脚本的 Python 环境中重新安装 `azure-ai-documentintelligence` |
| 提示环境变量不存在或认证失败 | 检查变量是否设置在当前运行环境，终结点与密钥是否属于同一资源 |
| 分析请求失败 | 检查资源访问权限、网络连接，以及服务是否能访问示例文档 URL；根据返回的错误排查 |
| 未识别出文本 | 检查输入格式与图像质量，使用官方示例文档对照 |

## 清理资源

测试结束后删除不再使用的资源或资源组，避免持续计费；不要删除其他应用仍在使用的资源。

## 限制

- 文档格式、大小、语言和模型支持范围见[官方概览](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview)。
- 其他语言与 REST 的完整步骤见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api)，在页面选择对应语言。

## 参考来源

- [Quickstart: Document Intelligence client libraries](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api)：Python 环境、资源、版面分析和发票模型示例。
- [Document layout analysis](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout)：版面分析模型和输出结构。
- [Azure AI Document Intelligence client library for Python](https://learn.microsoft.com/en-us/python/api/overview/azure/ai-documentintelligence-readme?view=azure-python)：客户端、Python 分析操作与结果读取。
