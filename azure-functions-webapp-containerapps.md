# Azure Functions, Web Apps & Container Apps

A reference guide to three of Azure's most common application hosting platforms — **Azure Functions**, **App Service (Web Apps)**, and **Container Apps** — and how to choose between them.

## 1. Quick Comparison

| Aspect | App Service (Web App) | Azure Functions | Container Apps |
|--------|-----------------------|-----------------|----------------|
| **Model** | PaaS web hosting | Serverless functions (FaaS) | Serverless containers |
| **Best for** | Web apps & REST APIs | Event-driven, short tasks | Microservices, event-driven containers |
| **Unit** | App / site | Function (trigger-based) | Container (any language/runtime) |
| **Scaling** | Manual / autoscale rules | Automatic (per execution) | Automatic (KEDA, scale to zero) |
| **Containers** | Optional (Web App for Containers) | Optional (custom handlers) | Always (container-native) |
| **Orchestration** | None (managed) | None (managed) | Built on Kubernetes (managed, no K8s ops) |
| **State** | Stateless (typically) | Stateless (Durable for stateful) | Stateless (Dapr for state) |

## 2. App Service (Web Apps)

A fully managed **PaaS** for hosting web applications, REST APIs, and backends — no server management.

- **Languages** — .NET, Java, Node.js, Python, PHP, Ruby; or **Web App for Containers**.
- **App Service Plan** — Defines the compute (region, VM size, instance count) shared by apps in it.
- **Deployment slots** — Staging/production slots with **swap** for zero-downtime releases.
- **Built-in features** — Custom domains, TLS, auth (Easy Auth), autoscale, CI/CD integration.
- **Scaling** — **Scale up** (bigger plan) or **scale out** (more instances, manual or autoscale).

### App Service Plan Tiers

| Tier | Use Case |
|------|----------|
| **Free / Shared** | Dev/test, no SLA. |
| **Basic** | Small production, manual scale. |
| **Standard** | Production: autoscale, slots, daily backups. |
| **Premium (Pv3)** | High performance, more instances, VNet integration. |
| **Isolated (ASE)** | Single-tenant, network isolation, compliance. |

## 3. Azure Functions

**Serverless, event-driven** compute that runs small pieces of code ("functions") in response to triggers — you focus on code, not infrastructure.

- **Triggers** — What starts a function: HTTP, Timer, Queue, Blob, Service Bus, Event Grid, Cosmos DB, etc.
- **Bindings** — Declarative input/output connections to services (reduce boilerplate).
- **Pay-per-use** — Billed by executions, time, and memory (Consumption plan).
- **Durable Functions** — Extension for stateful orchestrations (chaining, fan-out/in, human interaction).
- **Languages** — C#, JavaScript/TypeScript, Python, Java, PowerShell.

### Hosting Plans

| Plan | Description |
|------|-------------|
| **Consumption** | True serverless; **scale to zero**; pay per execution; cold starts. |
| **Flex Consumption** | Serverless with faster scaling, VNet, always-ready instances. |
| **Premium** | Pre-warmed instances (no cold start), VNet, longer runs. |
| **Dedicated (App Service Plan)** | Runs on existing App Service plan; predictable cost. |

## 4. Container Apps

A **serverless container** platform built on **Kubernetes** + **KEDA** + **Dapr** — run containers without managing the orchestrator.

- **Container-native** — Run any language/runtime packaged as a container.
- **Serverless scaling** — Event-driven autoscale via **KEDA**, including **scale to zero**.
- **Microservices** — Built-in service discovery, traffic splitting, revisions for blue/green.
- **Dapr integration** — Distributed Application Runtime for state, pub/sub, service invocation.
- **Ingress** — Built-in HTTPS ingress with traffic management across revisions.
- **No Kubernetes ops** — Managed control plane; you don't touch nodes or the API server.

### Container Apps vs AKS

| Aspect | Container Apps | AKS |
|--------|----------------|-----|
| **Control** | Managed, opinionated | Full Kubernetes control |
| **Ops burden** | Minimal | You manage cluster/nodes |
| **Scale to zero** | Yes (KEDA) | Not by default |
| **Best for** | Microservices without K8s expertise | Full control, complex orchestration |

## 5. Choosing the Right Platform

```mermaid
flowchart TD
    Start([What are you hosting?]) --> Q1{Event-driven<br/>or short tasks?}

    Q1 -- "Yes, small functions<br/>+ triggers/bindings" --> Func["Azure Functions"]
    Q1 -- "No" --> Q2{Packaged as<br/>containers?}

    Q2 -- "No, standard<br/>web app / API" --> WebApp["App Service<br/>(Web App)"]
    Q2 -- "Yes" --> Q3{Need full<br/>Kubernetes control?}

    Q3 -- "No, just run<br/>containers + autoscale" --> ACA["Container Apps"]
    Q3 -- "Yes, complex<br/>orchestration" --> AKS["Azure Kubernetes<br/>Service (AKS)"]

    classDef func fill:#7c4dff,stroke:#4a148c,color:#fff;
    classDef web fill:#0078d4,stroke:#004578,color:#fff;
    classDef aca fill:#107c10,stroke:#0b5a0b,color:#fff;
    classDef aks fill:#605e5c,stroke:#3b3a39,color:#fff;
    class Func func;
    class WebApp web;
    class ACA aca;
    class AKS aks;
```

## 6. Where They Sit — Abstraction vs Control

```mermaid
flowchart LR
    subgraph More["More Control / More Ops"]
        VM["Virtual Machines<br/>(IaaS)"]
        AKS2["AKS<br/>(managed K8s)"]
    end

    subgraph Less["Less Ops / More Managed"]
        ACA2["Container Apps<br/>(serverless containers)"]
        Web2["App Service<br/>(managed web)"]
        Func2["Azure Functions<br/>(serverless FaaS)"]
    end

    VM --> AKS2 --> ACA2 --> Web2 --> Func2

    classDef iaas fill:#605e5c,stroke:#3b3a39,color:#fff;
    classDef paas fill:#0078d4,stroke:#004578,color:#fff;
    classDef faas fill:#7c4dff,stroke:#4a148c,color:#fff;
    class VM,AKS2 iaas;
    class ACA2,Web2 paas;
    class Func2 faas;
```

## 7. Example Architecture — Combined

```mermaid
flowchart LR
    User["Users"] --> Web["App Service<br/>(web frontend + API)"]

    Web --> SB["Service Bus<br/>(queue)"]
    SB --> Func["Azure Functions<br/>(process orders)"]

    Web --> ACA["Container Apps<br/>(microservices)"]
    ACA --> Cosmos["Cosmos DB"]
    Func --> SQL["Azure SQL"]

    Web --> KV["Key Vault"]
    Func --> KV

    classDef web fill:#0078d4,stroke:#004578,color:#fff;
    classDef func fill:#7c4dff,stroke:#4a148c,color:#fff;
    classDef aca fill:#107c10,stroke:#0b5a0b,color:#fff;
    classDef data fill:#605e5c,stroke:#3b3a39,color:#fff;
    class Web web;
    class Func func;
    class ACA aca;
    class Cosmos,SQL,KV data;
```

## 8. Key Exam Takeaways

- **App Service (Web App)** = managed PaaS for web apps/APIs; uses an **App Service Plan**; supports **deployment slots** for zero-downtime swaps.
- **Azure Functions** = serverless, **event-driven** (triggers + bindings); **Consumption** plan scales to zero and bills per execution; **Durable Functions** add state.
- **Container Apps** = serverless **containers** on managed Kubernetes with **KEDA** (scale to zero) and **Dapr**; great for microservices without K8s ops.
- Use **AKS** only when you need full Kubernetes control; otherwise **Container Apps** is simpler.
- Rule of thumb: **Functions** for events/short tasks, **Web App** for standard web/API, **Container Apps** for containerized microservices.
- All three are **managed** — you trade some control for far less operational overhead.
