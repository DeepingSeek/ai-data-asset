---
title: 数据、隐私与内容过滤
slug: foundry-data-privacy-filtering
category: Microsoft Foundry 与模型开发 > 身份、网络与访问
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: architecture-playbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy
  - https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/abuse-monitoring
  - https://learn.microsoft.com/en-us/azure/foundry-classic/foundry-models/concepts/content-filter
read_scope: 正文已读
---

提示和输出是否保存、是否用于训练，取决于所用功能。未经客户许可或指示，提示、补全、嵌入和训练数据不会用于训练生成式基础模型，也不会用于改进提供方的模型或服务。Responses API、Assistants 线程、存储补全、上传的文件和批处理等有状态功能会在服务端保存数据。

内容过滤模型可以检查提示和输出。对于 Foundry Models（classic）的 completions API，提示被拦截时返回 HTTP 400，补全被过滤时通过 `finish_reason` 标记；过滤系统未成功执行时，响应会在 `content_filter_results` 中返回错误。

## 保留与存储

有状态功能保存的数据位于客户的 Foundry 资源中，与资源位于同一地理区域，默认使用 AES-256 加密。客户可以改用客户管理的密钥，也可以删除这些数据。客户管理密钥的支持范围见官方说明。

推理请求的处理位置取决于部署类型：

| 部署类型 | 推理处理位置 | 静态数据存储位置 |
| --- | --- | --- |
| 标准部署 | 所选地理区域内，可在该区域内跨区域处理 | 资源所在地理区域 |
| Global | 模型部署所在的任意地理区域 | 客户指定的地理区域 |
| DataZone | 所选数据区域内的任意地理区域 | 客户指定的地理区域 |

![图：推理请求经输入与输出两道内容过滤；被标记的提示与输出由自动审核检查，人工审核仅限授权人员；有状态数据保存在客户资源](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-data-privacy-filtering-01.png)

滥用监控默认由自动审核检查被标记的提示与输出。自动审核不存储这些内容，也不用于训练模型。被标记需要人工审核的内容，只有经授权的 Microsoft 员工可以访问，访问需要请求 ID、安全访问工作站和即时访问批准。

已获批准的客户可以申请修改滥用监控。获批后，系统不再存储提示与输出用于人工审核，但仍会进行自动审核。申请需要满足有限访问（Limited Access）的资格条件，并通过官方申请表提交。

获批的客户可以在资源概览页的 JSON 视图中，或用 `az cognitiveservices account show` 命令，查看 Capabilities 中的 `ContentLogging` 属性。属性值为 `false` 时，表示滥用监控的数据存储已关闭；属性不存在时，表示没有关闭。

修改滥用监控的适用范围有变化。2026 年 11 月 1 日前发布的模型，已获批准的客户可以继续使用。2026 年 11 月 1 日起发布的模型，修改滥用监控不再适用，停止日期由官方另行公布，且会提前通知。

## 训练与使用

- 提示、输出、嵌入和训练数据对其他客户不可见，提供方也不能访问。
- 基础模型是无状态的，提示和补全不会存入模型。
- 微调模型只供创建它的客户使用，训练数据不用于训练任何基础模型。
- 模型不与 OpenAI 或 ChatGPT 等提供方的服务交互。
- 内容过滤不存储提示或补全，也不用它们训练过滤模型。

## 内容过滤

过滤器按四类有害内容（仇恨、性内容、暴力、自残）和四个严重程度（safe、low、medium、high）工作。严重程度为 safe 的内容只做标注，不过滤，也不能配置。阈值的可选项以官方页面为准。

| 模式 | 效果 |
| --- | --- |
| 按阈值拦截 | 达到所选严重程度的内容被拦截 |
| 仅标注（Annotate only） | 运行检测并返回标注，不拦截内容 |
| 无过滤 | 不拦截也不标注，需要单独获得批准（仅适用于 Azure OpenAI 模型） |

可选过滤器还包括提示攻击（Prompt Shields）、受保护材料、接地性（Groundedness）和个人身份信息（PII）检测，各自的适用条件以官方页面为准。

配置过滤器的步骤如下：

1. 在 Foundry (classic) 门户中进入项目，打开 Guardrails + controls，在 Content filters 标签页创建过滤器。
2. 在输入过滤和输出过滤页面设置阈值。输出过滤可以开启流式模式，按片段实时过滤。
3. 打开 Models + endpoints，编辑部署，选择该过滤器并保存。
4. 也可以用 REST API 创建和更新过滤器。过滤器可以关联到一个或多个部署。

嵌入模型和 Whisper 等音频模型不经过内容过滤系统。

### 读取过滤结果

| 情况 | HTTP 状态 | 返回内容 |
| --- | --- | --- |
| 提示被拦截 | 400 | 错误码 `content_filter` |
| 非流式补全被过滤 | 200 | `finish_reason` 为 `content_filter`，通常不返回内容 |
| 流式补全被过滤 | 200 | 被过滤的候选在最后一段返回 `finish_reason` 为 `content_filter` |
| 多个候选中有被过滤项 | 200 | 被过滤候选的 `finish_reason` 为 `content_filter` |
| 过滤系统不可用 | 200 | `content_filter_results` 中有 `error` 对象，请求未经过滤 |

应用代码需要做两件事：每次都检查 `finish_reason`；检查 `content_filter_results` 中是否有 `error` 对象，以确认过滤确实运行。被过滤的内容如何展示给用户，由应用决定。

## 限制

- 服务端保存数据的保留期限，以官方页面为准。
- 不同功能的数据处理条款可能不同，适用范围以对应官方页面和服务条款为准。
- 门户菜单路径沿用 Foundry (classic) 的名称；新门户的入口以当前官方界面为准。
- 过滤结果字段适用于 Foundry Models (classic) 的 completions API。Responses API 的字段以对应 API 页面为准。

## 相关页面

- [安全治理：护栏策略](https://docs.lunalight.top/article/foundry-guardrail-policy)
- [内容安全概览](https://docs.lunalight.top/article/content-safety-overview)
- [Responses API](https://docs.lunalight.top/article/aoai-responses-api)，其中的内容过滤结果字段与拦截请求的返回形式
- [部署类型与数据处理范围](https://docs.lunalight.top/article/foundry-deployment-types)
- [资源、项目与部署的关系](https://docs.lunalight.top/article/foundry-resource-project-deployment)
- [新特性与动态](https://docs.lunalight.top/article/foundry-updates-timeline)

## 参考来源

- [Data, privacy, and security for Foundry Models sold by Azure](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)：数据使用承诺、存储与加密、部署类型的处理位置、滥用监控的审核与修改申请、修改滥用监控的变化。
- [Foundry Models sold by Azure abuse monitoring](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/abuse-monitoring)：滥用监控的组成部分、自动审核与人工审核，修改滥用监控的申请条件。
- [Content filtering for Microsoft Foundry Models (classic)](https://learn.microsoft.com/en-us/azure/foundry-classic/foundry-models/concepts/content-filter)：过滤类别与严重程度、过滤器的配置步骤、拦截与过滤结果的返回形式。
