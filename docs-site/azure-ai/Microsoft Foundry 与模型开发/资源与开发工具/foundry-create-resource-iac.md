---
title: 用 IaC 创建 Foundry 资源
slug: foundry-create-resource-iac
category: Microsoft Foundry 与模型开发 > 资源与开发工具
type: Post
status: Published
last_synced_at: 2026-11-30
content_role: runbook
volatility: high
sources:
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/create-resource-template?tabs=cli
  - https://learn.microsoft.com/en-us/azure/foundry/how-to/create-resource-terraform?tabs=azapi
  - https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
  - https://learn.microsoft.com/en-us/cli/azure/deployment/group#az-deployment-group-what-if
  - https://github.com/microsoft-foundry/foundry-samples/tree/main/infrastructure/infrastructure-setup-bicep
  - https://github.com/microsoft-foundry/foundry-samples/tree/main/infrastructure/infrastructure-setup-terraform
read_scope: 正文已读
---

# 用 IaC 创建 Foundry 资源

用 Terraform（AzAPI 提供程序）或 Bicep，在订阅中创建 Foundry 资源、项目和模型部署。主示例使用 Terraform。Bicep 的对应命令见“部署与预检”。

## 解决的典型问题

- 想用代码一次部署资源和项目，并在多个环境中复用：见“主示例”。
- 部署前想知道会创建、修改或删除哪些资源：见“部署与预检”。
- 门户中已有资源，想转成代码并纳入版本管理：见“导出与导入”。

## 前提

| 项目 | 要求 |
| --- | --- |
| 角色 | 订阅或资源组上的角色，用于创建 Foundry 资源并完成角色分配。Bicep 页面要求 Owner；Terraform 页面要求 Foundry Account Owner 或 Foundry Owner |
| 角色更名 | Foundry 角色近期更名，门户中可能仍显示旧名称（如 Azure AI Owner）。角色 ID 和核心权限未变 |
| 命令行 | 已安装 Azure CLI，并执行 `az login`。用 `az account show` 确认当前订阅 |
| 工具 | 按所选路径安装 Terraform 或 Bicep CLI，安装指南见官方文档 |

## 提供程序与数据处理范围

| 项目 | AzAPI | AzureRM |
| --- | --- | --- |
| 资源组、Foundry 资源、部署、项目、知识与工具连接 | 支持 | 支持 |
| 为自带资源（BYO）配置 capability host | 支持 | 不支持，需使用 AzAPI |
| 可访问的控制面配置 | 全部 | 核心管理能力 |
| 示例中的部署 SKU | `Standard`：推理数据在所选 Azure 地理区域内处理 | `GlobalStandard`：推理数据可在任意 Azure 区域处理 |

两种提供程序创建资源的位置都由 `location` 变量决定，区别在于推理数据的处理范围。部署类型决定推理数据的处理位置。静态数据在两种类型下都保留在所选 Azure 地理区域内，见 [部署类型](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)。

因此，不要把 AzureRM 示例中的 `GlobalStandard` 直接用到有地理合规要求的 AzAPI 配置中，反之亦然。

## 主示例：Terraform（AzAPI）

示例中的版本号、API 版本和 SKU 是运行所需的值，以官方页面为准。

1. 新建一个空目录作为工作目录，并进入该目录。
2. 按下面四个文件写入配置：`versions.tf`、`providers.tf`、`variables.tf`、`main.tf`。
3. 设置变量。把 `<目标区域>` 替换为支持的区域：

    ```console
    export TF_VAR_subscription_id=$(az account show --query id --output tsv)
    export TF_VAR_location=<目标区域>
    ```

4. 初始化：`terraform init -upgrade`。`-upgrade` 会把提供程序插件升级到满足版本约束的最新版本。
5. 生成并保存执行计划：`terraform plan -out main.tfplan`。
6. 应用同一份计划：`terraform apply main.tfplan`。

`versions.tf`：

```terraform
terraform {
    required_providers {
        azapi = {
            source  = "Azure/azapi"
            version = "~> 2.5"
        }
        random = {
            source  = "hashicorp/random"
            version = "~> 3.6"
        }
    }
}
```

`providers.tf`：

```terraform
# Setup providers
provider "azapi" {
  subscription_id = var.subscription_id
}
```

`variables.tf`：

```terraform
variable "location" {
  description = "The name of the location to provision the resources to"
  type        = string
}

variable "subscription_id" {
  type = string
}
```

`main.tf`：

```terraform
## Create a random string
##
resource "random_string" "unique" {
  length      = 5
  min_numeric = 5
  numeric     = true
  special     = false
  lower       = true
  upper       = false
}

## Create a resource group for the resources to be stored in
##
resource "azapi_resource" "rg" {
  type      = "Microsoft.Resources/resourceGroups@2021-04-01"
  name      = "tf-319-basic"
  location  = var.location
}

## Create the Foundry resource
##
resource "azapi_resource" "ai_foundry" {
  type                      = "Microsoft.CognitiveServices/accounts@2025-06-01"
  name                      = "aifoundry${random_string.unique.result}"
  parent_id                 = azapi_resource.rg.id
  location                  = var.location
  schema_validation_enabled = false

  body = {
    kind = "AIServices"
    sku = {
      name = "S0"
    }
    identity = {
      type = "SystemAssigned"
    }

    properties = {
      # Support both Entra ID and API Key authentication for Cognitive Services account
      disableLocalAuth = false

      # Specifies that this is a Foundry resource
      allowProjectManagement = true

      # Custom subdomain name for the DNS names created for this Foundry resource
      customSubDomainName = "aifoundry${random_string.unique.result}"
    }
  }
}

## Create a model deployment in the Foundry resource
##
resource "azapi_resource" "aifoundry_deployment_gpt_4o" {
  type      = "Microsoft.CognitiveServices/accounts/deployments@2023-05-01"
  name      = "gpt-4o"
  parent_id = azapi_resource.ai_foundry.id
  depends_on = [
    azapi_resource.ai_foundry
  ]

  body = {
    sku = {
      name     = "Standard"
      capacity = 1
    }
    properties = {
      model = {
        format  = "OpenAI"
        name    = "gpt-4o"
        version = "2024-11-20"
      }
    }
  }
}

## Create the Foundry project
##
resource "azapi_resource" "ai_foundry_project" {
  type                      = "Microsoft.CognitiveServices/accounts/projects@2025-06-01"
  name                      = "project${random_string.unique.result}"
  parent_id                 = azapi_resource.ai_foundry.id
  location                  = var.location
  schema_validation_enabled = false

  body = {
    sku = {
      name = "S0"
    }
    identity = {
      type = "SystemAssigned"
    }

    properties = {
      displayName = "project"
      description = "My first project"
    }
  }
}
```

代码中的 API 版本、模型版本和提供程序版本约束以示例为准。升级前对照提供程序文档核对。

AzureRM 的写法见示例仓库（见“示例仓库”）。两种写法的 `variables.tf` 相同，`providers.tf` 与 `main.tf` 不同。

## 部署与预检

**Terraform**：`terraform plan -out` 只计算需要执行的变更，不修改资源。用 `-out` 保存的计划，可以保证 apply 的内容与审阅的计划一致。不使用 `-out` 时，apply 的内容无法保证与审阅的一致。

**Bicep**：先获取示例文件，进入 00-basic 目录，再执行以下命令。

```azurecli
git clone https://github.com/microsoft-foundry/foundry-samples
cd foundry-samples/infrastructure/infrastructure-setup-bicep/00-basic
az group create --name <资源组> --location <目标区域>
az deployment group what-if --resource-group <资源组> --template-file main.bicep --parameters aiFoundryName=<资源名> aiProjectName=<项目名>
```

[`az deployment group what-if`](https://learn.microsoft.com/en-us/cli/azure/deployment/group#az-deployment-group-what-if) 检查资源组的部署变更，列出将创建、修改或删除的资源。预检结果符合预期后，再部署：

```azurecli
az deployment group create --resource-group <资源组> --template-file main.bicep --parameters aiFoundryName=<资源名> aiProjectName=<项目名> location=<目标区域>
```

![图：IaC 部署中预检、执行与失败处理的顺序](https://raw.githubusercontent.com/DeepingSeek/ai-data-asset/main/assets/diagrams/export/foundry-create-resource-iac-01.png)

`az deployment group validate` 只检查模板是否有效。默认的校验级别（Provider）还会检查部署主体对模板中资源的权限。Template 级别只做静态校验，不检查权限。

## 部署前的权限

官方 Bicep 页面说明：如果模板设置了 Agent 能力设置，部署主体除创建 Foundry 资源的权限外，还需要：

- 对模板引用的每个 Azure 存储账户拥有 Storage Blob Data Contributor 角色；
- 对模板引用的每个 Azure Cosmos DB 账户拥有 Cosmos DB Operator 角色。

Azure AI Search 不需要调用方角色即可完成能力设置的预配。Terraform 页面没有单列此项。Terraform 模板若设置了相同的能力设置，应做同样的检查。

预配权限与运行时权限是分开的。部署成功后，还需要为项目的托管标识授予各引用资源的数据面角色，并确认智能体可以读写。各资源所需的角色见 [标准智能体设置](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/standard-agent-setup)。

查看部署主体当前的角色分配：

```azurecli
az role assignment list --assignee <principal-id> --all --output table
```

## 导出与导入

1. 在 Azure 门户中打开 Foundry 资源，展开左侧菜单的 **Automation**，选择 **Export template**。
2. 选择 **Bicep** 标签页；或选择 **Terraform** 标签页，再选择 **AzureRM** 或 **AzApi** 子标签页。
3. 选择 **Download** 保存，**Open in VS Code** 直接编辑，或 **Copy** 复制代码。

导出可能因部分资源类型不支持完整导出而带有警告。检查输出，并手动补全缺失的属性。

将已存在的资源导入 Terraform 状态（以 AzAPI 为例）：

```terraform
terraform import azapi_resource.example <resource-id>
```

`<resource-id>` 是导出文件中的完整 Azure 资源 ID，形如 `/subscriptions/.../providers/Microsoft.CognitiveServices/accounts/<名称>`。AzureRM 导出文件的导入方式，按导出文件中的资源块名称与类型填写。

复用导出的配置前：

- 把硬编码的订阅 ID、资源组名和资源 ID 替换为 Bicep 参数或 Terraform 变量；
- 删除不需要的属性，以及引用了部署范围之外资源的属性；
- 按组织的安全要求补充或调整配置（见下节）。

导入后执行 plan 仍显示大量变更时，对照导出文件与当前资源属性，删除未导出或不需要的属性，再重新 plan。

## 安全配置

按治理要求，可以在模板或配置中加入以下设置：

| 控制项 | 适用情形 | 官方参考 |
| --- | --- | --- |
| 专用终结点（网络隔离） | 组织禁止公共终结点，或合规要求（如 HIPAA、PCI、FedRAMP）把流量留在虚拟网络内 | [配置专用终结点](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link) |
| 客户管理密钥（CMK） | 需要自行控制加密密钥的生命周期、轮换或吊销 | [Foundry 客户管理密钥加密](https://learn.microsoft.com/en-us/azure/foundry/concepts/customer-managed-keys) |
| 基于角色的访问控制（RBAC） | 需要区分构建者与管理员的最小权限，或多个团队共用一个 Foundry 资源 | [配置 Foundry 的 RBAC](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry) |
| Agent 能力设置 | 智能体的状态、向量数据和文件需要保存在自有的 Azure 资源中 | [配置 Agent 能力设置](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-capability-settings) |
| 自定义 Azure Policy 定义 | 平台团队要求所有 Foundry 资源遵守统一的安全基线 | [创建自定义 Azure Policy 定义](https://learn.microsoft.com/en-us/azure/foundry/how-to/custom-policy-definition) |

Terraform 状态文件可能包含敏感值。团队场景应使用安全的远程后端，并限制对状态文件的访问。

社区维护的 Azure Verified Modules 可作为企业级参考：

- [Cognitive Services 账户模块](https://registry.terraform.io/modules/Azure/avm-res-cognitiveservices-account/azurerm/latest)：Foundry、Azure OpenAI、Azure Speech 与 Azure Language 共用的资源模块。
- [Foundry 参考模式](https://registry.terraform.io/modules/Azure/avm-ptn-aiml-ai-foundry/azurerm/latest)：Foundry 的参考实现。
- [AI 与 ML 落地区模式](https://registry.terraform.io/modules/Azure/avm-ptn-aiml-landing-zone/azurerm/latest)：Foundry 通常一并创建的资源，适合端到端示例。

## 示例仓库

官方示例仓库提供 Terraform 和 Bicep 的场景配置，类别包括：基础、连接与存储、DNS 与策略、私有网络、身份、客户管理密钥、Agent 设置与模型。选取最接近的场景后改造，比从零编写更稳妥。

## 清理

Terraform：先生成销毁计划，再应用。

```console
terraform plan -destroy -out main.destroy.tfplan
terraform apply main.destroy.tfplan
```

销毁只针对当前状态中由该配置管理的资源。

Bicep 或门户创建的资源组：

```azurecli
az group delete --name <资源组>
```

删除资源组会删除其中的全部资源，包括与 Foundry 无关的资源。执行前先确认资源组名称。

## 排错

| 现象 | 处理 |
| --- | --- |
| 创建 Foundry 资源时权限不足 | 确认在订阅或资源组上拥有 Foundry Account Owner 或 Foundry Owner（Bicep 路径为 Owner）。角色更名后，门户中可能仍显示旧名称 |
| 部署中途因存储或 Cosmos DB 权限失败 | 按“部署前的权限”为部署主体补齐角色，然后重新部署 |
| 资源创建到了错误的订阅 | 执行 `az account show` 确认，然后重新设置 `TF_VAR_subscription_id` |
| 需要 capability host，但 AzureRM 无法配置 | 改用 AzAPI 提供程序 |
| 部署结果的数据处理范围与预期不符 | 对照“提供程序与数据处理范围”，统一为所需的部署类型 |
| 预检或 plan 显示意外的删除或替换 | 不要执行 apply。核对资源名称、位置和参数，修正后重新预检 |
| Bicep 部署报 `ServiceModelDeprecating` | 模板中的模型部署引用了已退役或即将退役的模型版本。注释掉该模型部署，或改为当前可用的模型名与版本。可用 `az cognitiveservices model list --location <区域>` 查询 |
| 错误信息只显示 "The content for this response was already consumed" | 某些 Azure CLI 版本的已知问题会隐藏真实错误。加 `--debug` 重新执行，在输出中搜索 `Exception Details:` |
| Bicep 部署报 `AccountNameInvalid` | `aiFoundryName` 须全局唯一，长度为 2 到 64 个字符，只能包含小写字母、数字和连字符 |
| Bicep 资源部署到的区域与资源组不同 | 模板的 `location` 参数有默认值，应在 `--parameters` 中显式传入 |
| 状态文件中出现敏感值 | 使用加密的远程后端，并限制对状态文件的访问 |
| 导入后 plan 仍显示大量变更 | 对照导出文件，删除未导出或不需要的属性，再重新 plan |

## 限制

- 主示例覆盖资源组、账户、一个模型部署和项目。Bicep 的基础示例（00-basic）只创建账户和项目。改用含模型部署的模板时，部署可能因模型版本退役而失败，见排错表。
- 托管智能体的数据面注册不在本页范围内，见 [使用 Terraform 部署托管智能体](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent-terraform)。
- 提供程序版本约束和 API 版本以示例代码为准，升级前对照提供程序文档。
- 模型与功能可用性、配额和计费，以官方页面为准。

## 相关页面

- [平台概览与能力地图](https://docs.lunalight.top/article/foundry-platform-overview)
- [从 Azure OpenAI 资源升级到 Foundry](https://docs.lunalight.top/article/aoai-upgrade-to-foundry)
- [部署类型与数据处理范围](https://docs.lunalight.top/article/foundry-deployment-types)

## 参考来源

- [Quickstart: Deploy a Foundry resource by using Bicep](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-resource-template?tabs=cli)：Bicep 部署、门户导出、部署前权限、清理与排错。
- [Use Terraform to create Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-resource-terraform?tabs=azapi)：提供程序对比、主示例、plan 与 apply、导出与导入、安全配置、清理与排错。
- [Understanding deployment types in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)：部署类型与数据处理范围。
- [az deployment group](https://learn.microsoft.com/en-us/cli/azure/deployment/group#az-deployment-group-what-if)：what-if 与 validate 的用途和校验级别。
- [infrastructure-setup-bicep](https://github.com/microsoft-foundry/foundry-samples/tree/main/infrastructure/infrastructure-setup-bicep) 与 [infrastructure-setup-terraform](https://github.com/microsoft-foundry/foundry-samples/tree/main/infrastructure/infrastructure-setup-terraform)：示例仓库目录入口。
