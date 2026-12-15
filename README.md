# Terraform Provider for Azure (AzureRM): Source Code

This repository holds a copy of the source code of the official
**[HashiCorp AzureRM Terraform Provider](https://github.com/hashicorp/terraform-provider-azurerm)**
at version **5.0.1** (synced August 2026).
All credit goes to **HashiCorp and the open-source contributors**. The code is licensed under the **Mozilla Public License 2.0** (see `LICENSE`).

---

## What is it?

Terraform is an **Infrastructure as Code (IaC)** tool: you describe cloud resources in `.tf` files and Terraform creates them for you.
A **provider** is the plugin that lets Terraform talk to one cloud. This provider, written in **Go**, connects Terraform to **Microsoft Azure Resource Manager**. It manages resources such as resource groups, virtual networks, VMs, App Services, AKS, storage accounts and databases.

```
 .tf files ──► Terraform Core ──► AzureRM Provider (this code) ──► Azure APIs ──► Azure resources
```

## Repository Structure

```
terraform-provider-azurerm/
├── main.go                 # provider entry point
├── internal/services/      # one folder per Azure service (~130 services)
├── examples/               # ready-to-use Terraform examples (~55 topics)
├── website/docs/           # documentation for every resource
├── vendor/                 # vendored Go dependencies
├── scripts/, helpers/      # build and dev tooling
├── GNUmakefile             # build / test / lint commands
└── LICENSE                 # MPL 2.0
```

---

## Using the Provider (no build needed)

You do **not** need to compile this code to use Azure with Terraform. `terraform init` downloads the official provider automatically.

**Prerequisites:** [Terraform](https://developer.hashicorp.com/terraform/install), [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) and an Azure subscription.

```bash
az login
```

`main.tf`:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 5.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "demo-rg"
  location = "Central India"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "demo-vnet"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}
```

```bash
terraform init      # downloads the AzureRM provider
terraform plan      # preview changes
terraform apply     # create resources
terraform destroy   # delete everything (avoids charges)
```

## Examples

The `examples/` folder has working configurations for many services, including:

`app-service` · `kubernetes` · `container-registry` · `container-instance` · `storage` · `mssql` · `cosmos-db` · `redis-cache` · `log-analytics` · `private-endpoint` · `servicebus` · `eventhub`

```bash
cd examples/app-service/<example-name>
terraform init && terraform apply
```

---

## Building from Source (for contributors)

**Requirements:** Go **1.26.5** (see `.go-version`) and GNU Make.

```bash
go build -o terraform-provider-azurerm .   # compile the provider binary
make test                                  # unit tests
make lint                                  # linters
```

To make Terraform use your local build, add this to `~/.terraformrc`:

```hcl
provider_installation {
  dev_overrides {
    "hashicorp/azurerm" = "/path/to/folder/containing/binary"
  }
  direct {}
}
```

**Acceptance tests** create real Azure resources, which **cost money**. They need a service principal:

```bash
export ARM_SUBSCRIPTION_ID=... ARM_TENANT_ID=... ARM_CLIENT_ID=... ARM_CLIENT_SECRET=...
make testacc TEST=./internal/services/resource
```

For full developer guidance, see `DEVELOPER.md` and the `contributing/` folder.

---

## Useful Links

- Official repo: https://github.com/hashicorp/terraform-provider-azurerm
- Provider docs: https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs
- Terraform on Azure tutorial: https://developer.hashicorp.com/terraform/tutorials/azure-get-started

## License

Copyright (c) 2017 HashiCorp, Inc. Licensed under the [Mozilla Public License 2.0](LICENSE).
