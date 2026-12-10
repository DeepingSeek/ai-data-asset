---
title: 中国与全球区域差异
slug: arch-china-global-regions
category: 架构与选型 > Landing Zone 与区域
type: Post
status: Published
last_synced_at: 2026-12-10
content_role: decision
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/china/overview-operations
  - https://learn.microsoft.com/en-us/azure/china/concepts-service-availability
  - https://learn.microsoft.com/en-us/azure/china/concepts-purchase
  - https://azure.microsoft.com/explore/global-infrastructure/products-by-region/
read_scope: 正文已读；服务可用性页于 2026-11-27 核对，产品级结论以该页与各产品的 sovereign clouds 页面为准
---

# 中国与全球区域差异

Azure 中国区（Microsoft Azure operated by 21Vianet）与全球 Azure 物理隔离，由世纪互联独立运营与交易。选择中国区前，先确认数据驻留、采购或本地运营是否有明确要求；产品级可用性按相应官方页面逐项核对。

## 解决的典型问题

- 选中国区还是全球区？见“选择路径”。
- 立项前需要确认哪些事项？见“选型清单”。
- 全球区的账户、价格与端点能否直接用于中国区？见“核心概念”与“端点与管理对照”。
- 中国区的 AI 服务与全球区功能是否一致？见“AI 与机器学习相关产品”。

运营主体、合同与计费渠道不同，全球区的账户、价格或采购路径不能直接搬到中国区。功能对齐是官方目标，但官方文档仍说明存在功能差距，以当前页面为准。端点与域名也不同，脚本、防火墙规则与应用配置都需要逐项调整。

## 选择路径

按数据驻留、采购方式和本地运营要求选择云实例：

- **适用中国区**

- 数据与用户位于中国大陆，且合规团队要求数据留在境内（驻留要求须与合规团队确认）。
- 采购与发票须经中国区协议路径，例如 OSPA 或 21Vianet Customer Agreement（21VCA-E）。
- 运维团队可以接受中国区门户、命令行的中国云环境参数与独立端点。

- **默认使用全球区**：用户与数据均在境外，依赖全球区较早提供的模型或功能，或团队无法同时维护两套端点、脚本与价格核算。
- **使用中国区**：有明确的数据驻留、采购或本地运营要求，且依赖的服务和模型在中国区可用。产品差异需逐项按下表链接核对。

![图：中国区与全球区的选择顺序，依据驻留、采购和本地运营要求](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/arch-china-global-regions-01.png)

选择中国区前，确认数据处理范围，并在立项时记录。

## 核心概念

| 维度 | 中国区（官方描述） | 对架构的含义 |
| --- | --- | --- |
| 运营主体 | 由世纪互联（21Vianet）独立运营与交易 | 合同、发票与支持路径与全球区不同 |
| 采购协议 | 可选择 OSPA（直接或间接）或 21Vianet Customer Agreement（21VCA-E） | 签约方、付款与支持路径按采购方式确认 |
| 功能对齐 | 目标是与全球服务可用性对齐，存在功能差距 | 具体产品的可用性见下文链接与[按区域的产品](https://azure.microsoft.com/explore/global-infrastructure/products-by-region/) |
| 门户与管理 | 使用中国区门户；命令行需指定中国云环境 | 自动化脚本需改用中国云环境参数 |
| 端点 | 资源端点后缀改为 chinacloudapi.cn、azure.cn 等 | 防火墙、DNS 与应用配置需逐项核对 |
| 价格与市场 | 有独立的价格页面、零售价格 API 与市场 | 价格见中国区官方页面，不能直接套用全球价格 |
| 中国区特有服务 | 如中国区 CDN，选用本地 CDN 厂商；ExpressRoute 免费线路有配对区域与条件 | 线路条件与费用见官方页面 |

## 端点与管理对照

| 项目 | 全球 Azure | 中国区 |
| --- | --- | --- |
| 门户 | portal.azure.com | portal.azure.cn |
| 资源管理 | management.azure.com | management.chinacloudapi.cn |
| 身份登录 | login.microsoftonline.com | login.chinacloudapi.cn |
| ![Key Vault](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/security/10245-icon-service-Key-Vaults.svg) Key Vault | *.vault.azure.net | *.vault.azure.cn |
| Container Apps 默认域名 | *.azurecontainerapps.io | 外部环境无默认域名，需配置自定义域名 |

以上端点取自[中国区服务可用性页](https://learn.microsoft.com/en-us/azure/china/concepts-service-availability)。完整端点列表以该页为准。

## AI 与机器学习相关产品

产品级差异以官方页面为准，本页不展开。

| 产品 | 处理方式 |
| --- | --- |
| ![Azure Machine Learning](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/azure/ai%20%2B%20machine%20learning/038470510-icon-service-Azure-Machine-Learning.svg) Azure Machine Learning | 功能差异见[云域功能对齐页](https://learn.microsoft.com/en-us/azure/machine-learning/reference-machine-learning-cloud-parity#azure-operated-by-21vianet) |
| ![Speech](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/speech.svg) ![Translator](https://raw.githubusercontent.com/DeepingSeek/Azure-Icon-Library/main/icons/learn-ai-services/translator.svg) Azure AI Speech、Translator | 功能与端点差异见 [sovereign clouds 页面](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/sovereign-clouds#microsoft-azure-operated-by-21vianet) 与 [Translator 页面](https://learn.microsoft.com/en-us/azure/ai-services/translator/sovereign-clouds?tabs=china) |
| Azure Managed Grafana | 功能可用性见 [sovereign clouds 说明](https://learn.microsoft.com/en-us/azure/managed-grafana/known-limitations#feature-availability-in-sovereign-clouds) |
| Arc 启用的 Kubernetes 上的 Azure Machine Learning、Defender for Cloud | 官方页面列为中国区不受支持 |
| Azure Container Apps 的 Azure Monitor 集成 | 官方页面列为中国区不受支持 |

Microsoft Foundry 与 Azure OpenAI 的模型、区域与功能可用性以[中国区服务可用性页](https://learn.microsoft.com/en-us/azure/china/concepts-service-availability)及[按区域的产品页](https://azure.microsoft.com/explore/global-infrastructure/products-by-region/)为准。本页不列模型清单；选择模型与部署类型时，两页都需要在立项时核对。

## 选型路径

1. 与合规团队确认驻留要求。没有明确的驻留、采购或本地运营要求时，默认使用全球区。
2. 按[选型清单](#选型清单)核对计划使用的每个服务与模型在中国区的可用性，产品级差异以上文链接为准。
3. 确定采购协议与运营方式，包括门户、命令行、脚本与防火墙规则的改造范围。
4. 用中国区价格重新估算成本，并确认跨区网络的条件。成本方法见[成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)。

## 选型清单

- [ ] 数据驻留与合规要求已与合规团队确认，包括数据、日志与备份的存放位置。
- [ ] 计划使用的每个服务在中国区可用，功能差异已按上表链接逐项核对。
- [ ] 目标模型与部署类型在中国区可用，以产品页为准。
- [ ] 采购协议与发票路径已确定（直接签约或经间接合作伙伴）。
- [ ] 脚本、CI、防火墙与 DNS 规则已改为中国云端点与参数。
- [ ] 成本估算使用中国区价格，不套用全球价格（见[成本估算方法](https://docs.lunalight.top/article/cost-estimation-method)）。
- [ ] 跨区网络（如 ExpressRoute）的线路条件与费用已确认。
- [ ] Azure Policy 的位置类策略已改为中国区区域（见[Landing zone 与 CAF](https://docs.lunalight.top/article/arch-landing-zone-caf)）。

## 限制

- 中国区文档的更新频率与全球区不同，产品可用性以官方页面为准。
- 模型与部署类型以官方产品页为准。
- 中国区价格、折扣、配额与区域数字见中国区官方价格页面。全球定价入口为 [Azure 定价页](https://azure.microsoft.com/pricing/)，中国区独立计价，不能直接套用。
- 数据驻留与合规要求需与合规团队确认。

## 参考来源

- [中国区运营概览](https://learn.microsoft.com/en-us/azure/china/overview-operations)：运营主体、采购协议、门户与端点差异。
- [中国区服务可用性](https://learn.microsoft.com/en-us/azure/china/concepts-service-availability)：产品与功能可用性，以及各产品的差异入口。
- [中国区采购方式](https://learn.microsoft.com/en-us/azure/china/concepts-purchase)：OSPA 与 21VCA-E 的签约和付款路径。
- [按区域的产品](https://azure.microsoft.com/explore/global-infrastructure/products-by-region/)：区域与产品的对应关系。
