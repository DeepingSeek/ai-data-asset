---
title: 凭据与端点说明
slug: service-credentials-endpoints
category: 开始 > 开发者入门路线
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: reference-card
volatility: medium
sources:
  - https://learn.microsoft.com/en-us/azure/ai-services/authentication
read_scope: 正文已读
---

# 凭据与端点说明

每个 Foundry Tools 请求都要携带认证凭据。可使用资源密钥、访问令牌或 Microsoft Entra ID。开发时可先用资源密钥；部署在 Azure 上的应用可用托管标识获取 Entra ID 令牌，避免在应用中保存凭据。

## 三种认证方式

| 方式 | 请求头 | 适用 | 风险与注意 |
| --- | --- | --- | --- |
| 资源密钥 | `Ocp-Apim-Subscription-Key` | 本地试用与单机开发；站内快速开始默认使用 | 密钥是访问凭据，泄露后他人即可调用。资源提供两个密钥，可交替使用以便轮换 |
| 访问令牌 | `Authorization: Bearer <令牌>` | 仅部分服务支持，需先用资源密钥换取令牌 | 令牌短期有效，需要重新换取；支持令牌的服务会变化，使用前查看对应服务的参考文档 |
| Microsoft Entra ID | `Authorization: Bearer <令牌>` | 生产环境，需要基于角色的访问控制（RBAC）、不希望在应用中保存密钥的场景 | 需要资源配置自定义子域；区域终结点不支持此方式 |

使用多服务 Foundry 资源密钥调用翻译服务时，还需要设置区域请求头，见[官方认证说明](https://learn.microsoft.com/en-us/azure/ai-services/authentication)。

![图：按运行环境、组织要求与密钥保存方式选择认证方式（自绘）](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/service-credentials-endpoints-01.png)

## 生产环境的选择

- 应用运行在 Azure 资源上时，使用托管标识获取 Entra ID 令牌，应用代码中不保存凭据。托管标识与角色分配见[身份、RBAC 与访问控制](../../Microsoft%20Foundry%20与模型开发/身份、网络与访问/foundry-identity-rbac.md)。
- 组织统一使用 Entra ID 认证时，官方建议禁用本地认证（密钥），使调用方必须经过 Entra ID。
- 必须保存密钥时，使用 Azure Key Vault 等受控凭据存储；不要将密钥放在代码、笔记本或仓库中。

## 资源终结点与区域终结点

| 类型 | 含义 | 使用注意 |
| --- | --- | --- |
| 资源终结点 | 绑定到具体资源的终结点，在资源的“密钥和终结点”页面查看 | 站内快速开始使用此类终结点；Entra ID 认证依赖资源的自定义子域 |
| 区域终结点 | 按区域划分的通用终结点 | 不支持 Entra ID 认证，只能使用资源密钥或令牌 |

各服务的终结点形式以官方页面为准。

## 环境变量命名约定

下表是站内各快速开始使用的变量名。这些名称是各页面示例代码通过 `os.environ` 读取的约定，Azure 没有统一规定。同一服务在不同快速开始中的名称可能不同，以各页面为准。

| 服务 | 密钥变量 | 终结点变量 | 补充变量 | 对应页面 |
| --- | --- | --- | --- | --- |
| 语音服务 | `SPEECH_KEY` | `ENDPOINT` | 无 | [语音转文字快速开始](../../专用%20AI%20服务/语音、翻译与语言/语音服务/speech-to-text-quickstart.md) |
| 语言服务 | `LANGUAGE_KEY` | `LANGUAGE_ENDPOINT` | 无 | [语言快速开始](../../专用%20AI%20服务/语音、翻译与语言/语言服务/language-quickstart.md) |
| 图像分析 | `VISION_KEY` | `VISION_ENDPOINT` | 无 | [图像分析操作指南](../../专用%20AI%20服务/视觉与其他服务/image-analysis-howto.md) |
| 翻译服务 | `TRANSLATOR_KEY` | 无 | `TRANSLATOR_REGION`，仅多服务或区域资源需要 | [翻译快速开始](../../专用%20AI%20服务/语音、翻译与语言/翻译服务/translator-quickstart.md) |
| 文档智能 | `DOCUMENTINTELLIGENCE_API_KEY` | `DOCUMENTINTELLIGENCE_ENDPOINT` | 无 | [文档智能快速开始](../../专用%20AI%20服务/文档与内容理解/document-intelligence-quickstart.md) |
| 内容理解 | `CONTENTUNDERSTANDING_KEY` | `CONTENTUNDERSTANDING_ENDPOINT` | 无 | [内容理解快速开始](../../专用%20AI%20服务/文档与内容理解/content-understanding-quickstart.md) |

设置环境变量后，需要重新打开运行 Python 的终端，新变量才会生效。

## 密钥的保管

- 不把密钥写进代码、示例或提交到仓库。
- 密钥泄露时，在资源中重新生成密钥，并更新所有使用该密钥的应用。
- 轮换时先将应用切换到另一个密钥，再重新生成旧密钥；之后再按同样方式轮换另一把密钥。

## 限制

- 各认证方式支持的服务、令牌的有效期与区域范围，以[官方认证说明](https://learn.microsoft.com/en-us/azure/ai-services/authentication)为准。
- 本页不列出各服务的终结点域名模板，以各服务的官方页面为准。

## 参考来源

- [Authentication in Foundry Tools](https://learn.microsoft.com/en-us/azure/ai-services/authentication)：三种认证方式、请求头、令牌与 Entra ID 的要求，以及托管标识与密钥保管的说明。
