---
title: 视觉服务概览
slug: vision-overview
category: 专用 AI 服务 > 视觉与其他服务
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis
  - https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options
  - https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/computer-vision/limited-access-identity
  - https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services
  - https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/immersive-reader/overview
  - https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview
read_scope: 正文已读
---

![Vision 图标，来源：What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/reusable-content/ce-skilling/azure/media/ai-services/vision.svg)

新项目需要图片描述、标签或物体识别时，可评估 Microsoft Foundry 中的多模态模型或 Content Understanding；需要提取文字或审核图片时，分别考虑文档智能和内容安全。Image Analysis 4.0 已公告退役，不宜作为新项目的长期依赖；既有调用应按功能评估替代方案。

## 解决的典型问题

- 为图片生成标签、描述或关键词，见“与相邻能力的边界”。
- 从照片或票据中提取文字，见“与相邻能力的边界”。
- 使用人脸识别或隐私打码，见“服务组成”与“限制”。
- 按自有图片定制识别，或帮助用户阅读文本，见“同组其他服务”。

## 服务组成

| 服务 | 用途 | 状态 |
| --- | --- | --- |
| Face | 检测、识别和分析人脸，可用于身份识别、无接触门禁、隐私打码 | 身份识别与验证为受限访问，见“限制” |
| Image Analysis | 检测物体、生成图片描述、读取图片文字等 | Image Analysis 4.0 已公告退役；替代方案按功能评估 |
| OCR | 提取印刷体与手写文字 | Azure Vision OCR 标为 legacy；新项目评估文档智能 |

既有 Image Analysis 调用可参考[官方快速开始](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40)；按功能迁移时参考[官方迁移选项](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)。

## 同组其他服务

| 服务 | 用途 | 状态与指向 |
| --- | --- | --- |
| Custom Vision | 为业务按自有图片定制图像分类与物体检测模型 | 已公告退役，新项目应先评估迁移路径，见[官方概述](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview) |
| Immersive Reader | 帮助新读者、语言学习者与有阅读学习差异的人理解文本，可朗读、翻译、拆分音节 | 见[官方概述](https://learn.microsoft.com/en-us/azure/ai-services/immersive-reader/overview) |

## 典型场景：数字资产管理（DAM）

- 按可见的标志、人脸、物体、颜色对图片分组。
- 为图片自动生成描述并附加关键词，使其可搜索。
- 官方给出的参考资源包括 GitHub 上的知识挖掘解决方案加速器，以及 Azure Vision 解决方案模板仓库。

## 与相邻能力的边界

| 需求 | 更合适的方向 |
| --- | --- |
| 图片标签、描述、物体识别 | 评估 Foundry 多模态模型或 Content Understanding；既有 Image Analysis 应规划迁移 |
| 图片或文档中的 OCR 文字 | [文档智能](https://docs.lunalight.top/article/document-intelligence-overview) |
| 图片内容审核 | 按审核需求评估[内容安全](https://docs.lunalight.top/article/content-safety-overview)；迁移指南未明确指定审核替代服务 |
| 结构化提取票据、表单 | [文档智能](https://docs.lunalight.top/article/document-intelligence-overview) |

### 成人内容口径

- Image Analysis 3.2 的成人内容检测可返回分类置信度并配置阈值。新项目选择内容审核方案时，应根据需求评估内容安全；不要把 Image Analysis 成人内容标记当作新的审核方案。
- Image Analysis 的迁移指南列出其他图像处理替代方向，没有指定图片内容审核的直接替代服务。

## 限制

- Image Analysis 4.0 及 Custom Vision 已公告退役；替代服务的输入、输出与能力不一定一一对应，迁移时按场景验证。图片格式、语言与功能区域见 [Image Analysis 概述](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis)。
- Face 的身份识别与验证需申请受限访问，且仅在付费层可用；人脸检测无需注册。允许与禁止的场景见[受限访问功能页](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/computer-vision/limited-access-identity)。
- 各子服务的语言支持与数据隐私条款以各自官方页面为准。

## 参考来源

- [What is Azure Vision in Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview)：服务组成、典型场景、隐私说明入口。
- [What is Image Analysis?](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis)：版本功能对照、弃用与退役时间、图片要求、区域可用性。
- [Image Analysis 迁移选项](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)：按 OCR、Face 与生成式图像处理等场景选择替代能力。
- [What is Azure Content Understanding in Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview)：内容理解的输入与结构化输出。
- [Limited Access features of Face](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/computer-vision/limited-access-identity)：Face 受限访问范围与注册条件。
- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)：服务总表与分组。
- [What is Custom Vision?](https://learn.microsoft.com/en-us/azure/ai-services/custom-vision-service/overview)：退役公告与迁移指引。
- [What is Azure AI Immersive Reader?](https://learn.microsoft.com/en-us/azure/ai-services/immersive-reader/overview)：功能概述。
