---
title: 用 Image Analysis 分析图片
slug: image-analysis-howto
category: 专用 AI 服务 > 视觉与其他服务
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/language-support
read_scope: 正文已读
---

使用 Image Analysis Python SDK 为可公开访问的图片生成描述并读取文字。Image Analysis 4.0 已公告退役；既有项目可用这个示例检查当前调用，并参考[迁移选项](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)评估替代方案。

## 适用场景

- 为图片生成描述，或作为替代文本（alt text）辅助搜索与无障碍访问。
- 读取图片中的文字，与描述结果在同一次调用中返回。
- 检测物体、标签与人物，或计算指定比例的裁剪区域。各功能的可用情况不同，见下文“限制”。
- 图片内容审核不在本页范围。新项目的图片内容审核请使用[内容安全](https://docs.lunalight.top/article/content-safety-overview)。

## 前提

- 一个 Azure 订阅，以及在[支持的区域](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis#region-availability)中创建的 Azure Vision in Foundry Tools 资源。
- 资源的终结点（endpoint）与密钥（key）在 Azure 门户中该资源的“密钥和终结点”页面获取，具体步骤见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40)。
- 本地环境：Python 3.x 与 pip。
- 将终结点和密钥分别设置为环境变量 `VISION_ENDPOINT` 与 `VISION_KEY`，不要把密钥写进代码或提交到代码仓库。

## 步骤

1. 安装 SDK：`pip install azure-ai-vision-imageanalysis`。
2. 将以下代码保存为 `image_analysis.py`，在设置好环境变量的终端运行 `python image_analysis.py`。

示例使用 Image Analysis 4.0。图片 URL 来自[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40)。

```python
import os
from azure.ai.vision.imageanalysis import ImageAnalysisClient
from azure.ai.vision.imageanalysis.models import VisualFeatures
from azure.core.credentials import AzureKeyCredential

# 从环境变量读取终结点与密钥
try:
    endpoint = os.environ["VISION_ENDPOINT"]
    key = os.environ["VISION_KEY"]
except KeyError:
    print("Missing environment variable 'VISION_ENDPOINT' or 'VISION_KEY'")
    print("Set them before running this sample.")
    exit()

client = ImageAnalysisClient(
    endpoint=endpoint,
    credential=AzureKeyCredential(key)
)

# 同步调用：获取图片描述与文字（OCR）
result = client.analyze_from_url(
    image_url="https://learn.microsoft.com/azure/ai-services/computer-vision/media/quickstarts/presentation.png",
    visual_features=[VisualFeatures.CAPTION, VisualFeatures.READ],
    gender_neutral_caption=True,  # 可选，默认为 False
)

print("Image analysis results:")
print(" Caption:")
if result.caption is not None:
    print(f"   '{result.caption.text}', Confidence {result.caption.confidence:.4f}")

print(" Read:")
if result.read is not None:
    for block in result.read.blocks:
        for line in block.lines:
            print(f"   Line: '{line.text}', Bounding box {line.bounding_polygon}")
            for word in line.words:
                print(f"     Word: '{word.text}', Bounding polygon {word.bounding_polygon}, Confidence {word.confidence:.4f}")
```

分析本地图片文件或内存中的图片数据，用法见[操作指南](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/call-analyze-image)。

## 预期输出

成功时终端显示 `Image analysis results:`，并在 `Caption:` 下输出描述及置信度，在 `Read:` 下输出识别出的行、词和边界坐标。实际文字、坐标与置信度取决于图片及服务返回结果；未识别到相应内容时，对应部分可以为空。

其他编程语言的 SDK 示例见[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40)。

## 常见问题

- 提示缺少环境变量：确认已设置 `VISION_ENDPOINT` 与 `VISION_KEY`，设置后需重新打开终端。
- 图片无法分析：确认图片 URL 可以被服务访问，且图片格式与大小符合下文“限制”中的要求。
- 某项结果为空或提示不支持：检查该功能的区域与语言可用性，以官方页面为准。

## 限制

- 服务状态：Image Analysis 4.0 退役后调用将失败。可按功能评估 Microsoft Foundry 中的多模态模型、Content Understanding 或文档智能，具体替代与差异见[迁移选项](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)。
- 功能区域：图像描述与智能裁剪仅在部分区域可用，区域清单见官方[区域可用性](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis#region-availability)。
- 功能差异：不同功能的可用情况不同。成人内容标记、品牌识别等功能是否可用，以官方功能对照表为准。成人内容标记不作为新的审核方案。
- 图片格式、大小和尺寸要求见 [Image Analysis 概述](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis)。
- 语言支持因功能而异，见官方[语言支持](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/language-support)页面。
- 数据隐私与合规条款见微软信任中心的相关说明。

## 参考来源

- [Quickstart: Image Analysis（客户端 SDK）](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40)：资源准备、安装命令、Python 示例与输出。
- [What is Image Analysis?](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis)：功能列表、服务状态与退役时间、图片要求、区域可用性。
- [Image Analysis 迁移选项](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)：迁移安排与替代方向。
- [Image Analysis 语言支持](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/language-support)：各功能的语言支持。
- [操作指南：分析图片](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/call-analyze-image)：本地文件与内存数据的调用方式。
