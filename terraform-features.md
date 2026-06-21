# Terraform — Features & Concepts

A reference guide to **Terraform**, the open-source Infrastructure as Code (IaC) tool by HashiCorp, with a focus on how it works and how to use it with Azure.

## 1. What Is Terraform?

**Terraform** lets you define cloud and on-prem infrastructure as declarative configuration files, then provisions and manages it through a consistent workflow.

- **Declarative** — You describe the *desired end state*; Terraform figures out *how* to get there.
- **Provider-based** — Plugins (Azure, AWS, GCP, Kubernetes, etc.) translate config into API calls.
- **Stateful** — Tracks managed resources in a **state file** to map config to real-world infrastructure.
- **Idempotent** — Running the same config repeatedly converges to the same result.
- **Cloud-agnostic** — One tool and language (HCL) across many providers.

## 2. Core Concepts

| Concept | Description |
|---------|-------------|
| **HCL** | HashiCorp Configuration Language — the human-readable syntax for `.tf` files. |
| **Provider** | Plugin that interacts with an API (e.g., `azurerm` for Azure). |
| **Resource** | A piece of infrastructure (VM, storage account, VNet). |
| **Data Source** | Reads existing/external info without managing it. |
| **Variable** | Input parameter to make config reusable. |
| **Output** | Returns values after apply (e.g., a public IP). |
| **State** | Snapshot mapping config to real resources (`terraform.tfstate`). |
| **Module** | Reusable, encapsulated group of resources. |
| **Backend** | Where state is stored (local, Azure Storage, Terraform Cloud). |
| **Provisioner** | Runs scripts on a resource (use sparingly, last resort). |

## 3. Core Workflow

| Command | Purpose |
|---------|---------|
| **`terraform init`** | Initialize working dir; download providers & modules; configure backend. |
| **`terraform validate`** | Check config syntax and internal consistency. |
| **`terraform plan`** | Preview changes (create/update/destroy) before applying. |
| **`terraform apply`** | Execute the plan to reach the desired state. |
| **`terraform destroy`** | Tear down all managed resources. |
| **`terraform fmt`** | Auto-format `.tf` files to canonical style. |
| **`terraform state`** | Inspect/modify the state file (advanced). |
| **`terraform import`** | Bring existing infrastructure under Terraform management. |

```mermaid
flowchart LR
    Write["Write<br/>.tf config (HCL)"] --> Init["terraform init"]
    Init --> Plan["terraform plan<br/>(preview changes)"]
    Plan --> Apply["terraform apply<br/>(provision)"]
    Apply --> State[("State File<br/>terraform.tfstate")]
    Apply --> Infra["Real Infrastructure<br/>(Azure / AWS / ...)"]
    Plan -. "compares" .-> State
    State -. "reflects" .-> Infra
    Apply --> Destroy["terraform destroy<br/>(tear down)"]

    classDef cmd fill:#7c4dff,stroke:#4a148c,color:#fff;
    classDef store fill:#605e5c,stroke:#3b3a39,color:#fff;
    classDef infra fill:#0078d4,stroke:#004578,color:#fff;
    class Init,Plan,Apply,Destroy cmd;
    class State store;
    class Infra infra;
```

## 4. State Management

The **state file** is how Terraform knows what it manages. It is critical and sensitive.

- **Tracks resources** — Maps config to real resource IDs.
- **Detects drift** — Compares desired config vs actual infrastructure.
- **Performance** — Caches metadata to speed up planning.
- **Sensitive data** — May contain secrets → keep it secure, never commit to Git.

### Local vs Remote State

| Aspect | Local State | Remote State |
|--------|-------------|--------------|
| **Location** | `terraform.tfstate` on disk | Azure Storage, Terraform Cloud, S3, etc. |
| **Team use** | Poor (no sharing) | Good (shared, central) |
| **Locking** | None | **State locking** prevents concurrent applies. |
| **Security** | Risk of local exposure | Encrypted at rest, access-controlled. |

> **Best practice on Azure:** store state in an **Azure Storage Account** backend with blob leasing for **state locking**.

## 5. Modules

**Modules** package resources into reusable, composable units.

- **Root module** — Your main working directory `.tf` files.
- **Child module** — Called by another module via a `module` block.
- **Sources** — Local path, **Terraform Registry**, Git, etc.
- **Benefits** — Reuse, consistency, abstraction, easier maintenance.

```mermaid
flowchart TB
    Root["Root Module<br/>(main.tf)"]
    Root --> Net["Module: network<br/>VNet + Subnets"]
    Root --> Compute["Module: compute<br/>VMSS + LB"]
    Root --> Data["Module: data<br/>SQL + Storage"]

    Registry[("Terraform Registry<br/>/ Git source")]
    Registry -. "reused by" .-> Net
    Registry -. "reused by" .-> Compute

    classDef root fill:#7c4dff,stroke:#4a148c,color:#fff;
    classDef mod fill:#0078d4,stroke:#004578,color:#fff;
    class Root root;
    class Net,Compute,Data mod;
```

## 6. Variables & Outputs

| Element | Purpose | Example |
|---------|---------|---------|
| **Input variable** | Parameterize config | `variable "location" { default = "westeurope" }` |
| **Variable types** | string, number, bool, list, map, object | `list(string)`, `map(any)` |
| **`.tfvars` file** | Supply variable values | `terraform apply -var-file="prod.tfvars"` |
| **Output** | Expose values after apply | `output "ip" { value = azurerm_public_ip.pip.ip_address }` |
| **Locals** | Reusable computed values | `locals { name = "app-${var.env}" }` |

### Variable Block — Arguments

A `variable` block accepts several optional arguments that shape its behavior:

| Argument | Purpose | Example |
|----------|---------|---------|
| **`type`** | Constrain the value's data type. | `type = string` |
| **`default`** | Fallback value (makes the variable optional). | `default = "westeurope"` |
| **`description`** | Document the variable's intent. | `description = "Azure region"` |
| **`sensitive`** | Hide the value in CLI output/logs. | `sensitive = true` |
| **`nullable`** | Allow/disallow `null` as a value. | `nullable = false` |
| **`validation`** | Enforce custom rules on the input. | see below |

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"
  default     = "dev"

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Environment must be dev, test, or prod."
  }
}

variable "admin_password" {
  type      = string
  sensitive = true
}
```

### Variable Types

| Category | Types | Example |
|----------|-------|---------|
| **Primitive** | `string`, `number`, `bool` | `type = number` |
| **Collection** | `list(...)`, `set(...)`, `map(...)` | `type = list(string)` |
| **Structural** | `object({...})`, `tuple([...])` | `type = object({ name = string, size = number })` |
| **Special** | `any` (no constraint) | `type = any` |

```hcl
variable "tags" {
  type = map(string)
  default = {
    env   = "prod"
    owner = "team-a"
  }
}

variable "vm_config" {
  type = object({
    size  = string
    count = number
  })
}
```

### How to Assign Values (Precedence — highest wins)

| Order | Source | Example |
|-------|--------|---------|
| 1 | **CLI `-var`** | `terraform apply -var="env=prod"` |
| 2 | **CLI `-var-file`** | `terraform apply -var-file="prod.tfvars"` |
| 3 | **`*.auto.tfvars`** (alphabetical) | `common.auto.tfvars` |
| 4 | **`terraform.tfvars`** | auto-loaded if present |
| 5 | **Environment variables** | `TF_VAR_env=prod` |
| 6 | **`default`** in the variable block | fallback |

### Most Commonly Used Blocks

| Block | What It Defines |
|-------|-----------------|
| **`terraform {}`** | Settings: required version, providers, backend. |
| **`provider {}`** | Configures a provider (e.g., `azurerm`). |
| **`resource {}`** | Creates & manages an infrastructure object. |
| **`data {}`** | Reads existing/external data (read-only). |
| **`variable {}`** | Declares an input variable. |
| **`output {}`** | Exposes a value after apply. |
| **`locals {}`** | Defines local computed values. |
| **`module {}`** | Calls a reusable child module. |
| **`provisioner {}`** | Runs scripts on a resource (last resort). |

### Referencing Values

| Reference | Syntax | Example |
|-----------|--------|---------|
| **Variable** | `var.<name>` | `var.location` |
| **Local** | `local.<name>` | `local.name_prefix` |
| **Resource attribute** | `<type>.<name>.<attr>` | `azurerm_resource_group.rg.id` |
| **Data source** | `data.<type>.<name>.<attr>` | `data.azurerm_client_config.current.tenant_id` |
| **Module output** | `module.<name>.<output>` | `module.network.subnet_id` |

## 7. Meta-Arguments & Expressions

| Feature | Purpose |
|---------|---------|
| **`count`** | Create N copies of a resource. |
| **`for_each`** | Create resources from a map/set (keyed, safer than count). |
| **`depends_on`** | Declare explicit dependencies. |
| **`lifecycle`** | Control behavior (`create_before_destroy`, `prevent_destroy`, `ignore_changes`). |
| **`dynamic` block** | Generate nested blocks programmatically. |
| **Functions** | Built-in helpers (`join`, `lookup`, `cidrsubnet`, `merge`, ...). |

### Other Common Keywords & Arguments

| Keyword | What It's For | Example |
|---------|---------------|---------|
| **`alias`** | Define **multiple configurations of the same provider** (e.g., two Azure regions/subscriptions). You then point a resource at one via `provider = azurerm.<alias>`. | see below |
| **`provider` (in resource)** | Selects which (aliased) provider config a resource uses. | `provider = azurerm.europe` |
| **`source`** | Where a provider or module comes from. | `source = "hashicorp/azurerm"` |
| **`version`** | Pin a provider/module version constraint. | `version = "~> 4.0"` |
| **`sensitive`** | Mask a value in plan/apply output. | `sensitive = true` |
| **`for` expression** | Transform/filter lists and maps. | `[for s in var.subnets : upper(s)]` |
| **Splat `[*]`** | Grab an attribute from all instances. | `azurerm_subnet.this[*].id` |
| **Ternary `? :`** | Inline conditional. | `var.env == "prod" ? 3 : 1` |
| **`terraform_data` / `null_resource`** | Trigger actions or hold arbitrary values. | glue logic, triggers |
| **`moved` block** | Refactor/rename resources without destroying them. | preserves state |

#### `alias` — Multiple Provider Configurations

`alias` lets one provider have several named configurations. The default (unaliased) config is used unless a resource explicitly opts into an alias.

```hcl
# Default provider configuration
provider "azurerm" {
  features {}
  subscription_id = var.sub_primary
}

# Aliased configuration (e.g., a second subscription or region)
provider "azurerm" {
  alias           = "secondary"
  features {}
  subscription_id = var.sub_secondary
}

# This resource uses the aliased provider
resource "azurerm_resource_group" "dr" {
  provider = azurerm.secondary
  name     = "rg-dr"
  location = "northeurope"
}
```

> **Common use cases for `alias`:** deploying to multiple regions, multiple subscriptions/tenants, or hub-and-spoke topologies from a single configuration.

## 8. Terraform with Azure

- **Provider:** `azurerm` (the official Azure Resource Manager provider).
- **Authentication:** Azure CLI, Service Principal, or **Managed Identity** (preferred for pipelines).
- **Backend:** Azure Storage Account for remote state + locking.
- **Tooling:** Azure Verified Modules (AVM) provide opinionated, supported modules.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstate001"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-app-prod"
  location = "westeurope"
}
```

## 9. Terraform vs Bicep/ARM

| Aspect | Terraform | Bicep / ARM |
|--------|-----------|-------------|
| **Scope** | Multi-cloud | Azure only |
| **Language** | HCL | Bicep DSL / JSON |
| **State** | Explicit state file | Stateless (ARM tracks in Azure) |
| **Maturity** | Large ecosystem & modules | Native Azure, no extra tooling |
| **Best when** | Multi-cloud or existing Terraform skills | Azure-only, deep ARM integration |

## 10. Key Exam Takeaways

- Terraform is **declarative** and **idempotent** — you define desired state; it reconciles reality.
- The core loop is **init → plan → apply** (and **destroy** to tear down).
- The **state file** maps config to real resources, detects drift, and may hold secrets — store it **remotely** with **locking** (Azure Storage backend).
- **Modules** enable reuse; **variables/outputs** make configs parameterized and composable.
- Use **`for_each`** over **`count`** for keyed, stable resource sets.
- On Azure, use the **`azurerm`** provider; prefer **Managed Identity** for pipeline auth.
- Choose **Terraform** for multi-cloud; **Bicep/ARM** for Azure-native, stateless deployments.
