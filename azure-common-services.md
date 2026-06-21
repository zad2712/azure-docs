# Most Common Azure Services

A high-level reference to the Azure services you'll encounter most often, grouped by category — with a map to help you see how they fit together.

## 1. Compute

| Service | Description | Use Case |
|---------|-------------|----------|
| **Virtual Machines (VM)** | IaaS; full control of OS and software. | Lift-and-shift, custom environments. |
| **VM Scale Sets (VMSS)** | Identical, auto-scaling, load-balanced VMs. | Elastic stateless workloads. |
| **App Service** | PaaS for hosting web apps & APIs. | Websites, REST APIs (managed platform). |
| **Azure Functions** | Serverless, event-driven compute. | Small jobs, triggers, glue logic. |
| **Container Apps** | Serverless containers (built on Kubernetes). | Microservices without managing K8s. |
| **Azure Kubernetes Service (AKS)** | Managed Kubernetes. | Container orchestration at scale. |
| **Container Instances (ACI)** | Single containers on demand. | Quick, isolated container runs. |

## 2. Storage

| Service | Description | Use Case |
|---------|-------------|----------|
| **Blob Storage** | Object storage (unstructured data). | Files, images, backups, data lakes. |
| **File Storage** | Managed SMB/NFS file shares. | Lift-and-shift file shares. |
| **Queue Storage** | Simple message queues. | Decoupling app components. |
| **Table Storage** | NoSQL key-value store. | Simple structured data, cheap. |
| **Managed Disks** | Block storage for VMs. | OS and data disks. |

## 3. Databases

| Service | Description | Use Case |
|---------|-------------|----------|
| **Azure SQL Database** | Managed relational (SQL Server). | Cloud-native relational apps. |
| **Cosmos DB** | Global, multi-model NoSQL. | Low-latency, globally distributed apps. |
| **Database for PostgreSQL / MySQL** | Managed open-source databases. | OSS relational workloads. |
| **Azure Cache for Redis** | In-memory cache. | Caching, session store. |

## 4. Networking

| Service | Description | Use Case |
|---------|-------------|----------|
| **Virtual Network (VNet)** | Private network in Azure. | Foundation for all networking. |
| **Load Balancer** | L4 traffic distribution. | High-performance load balancing. |
| **Application Gateway** | L7 web load balancer + WAF. | Web routing, SSL offload. |
| **Azure Front Door** | Global L7 + CDN + WAF. | Global app acceleration. |
| **VPN Gateway / ExpressRoute** | Hybrid connectivity. | On-prem to Azure. |
| **DNS / Private DNS** | Name resolution. | Public & private DNS. |

## 5. Identity & Security

| Service | Description | Use Case |
|---------|-------------|----------|
| **Microsoft Entra ID** | Identity & access management. | Authentication, SSO, app identities. |
| **Key Vault** | Secrets, keys, certificates store. | Secure credential management. |
| **Azure RBAC** | Role-based authorization. | Least-privilege access control. |
| **Microsoft Defender for Cloud** | Security posture & threat protection. | Compliance, threat detection. |

## 6. Monitoring & Management

| Service | Description | Use Case |
|---------|-------------|----------|
| **Azure Monitor** | Metrics, logs, alerts. | Observability across resources. |
| **Application Insights** | App performance monitoring (APM). | Tracing, telemetry for apps. |
| **Log Analytics** | Query logs with KQL. | Centralized log analysis. |
| **Azure Resource Manager (ARM)** | Deployment & management layer. | Templates, resource grouping. |

## 7. Integration & Messaging

| Service | Description | Use Case |
|---------|-------------|----------|
| **Service Bus** | Enterprise message broker. | Reliable, ordered messaging. |
| **Event Grid** | Event routing (pub/sub). | Reactive, event-driven apps. |
| **Event Hubs** | Big-data streaming ingestion. | Telemetry, IoT, log streams. |
| **Logic Apps** | Low-code workflow automation. | Integrating apps & services. |
| **API Management** | Gateway for publishing APIs. | Secure, govern, throttle APIs. |

## 8. Service Map — Diagram

```mermaid
mindmap
  root((Azure))
    Compute
      Virtual Machines
      App Service
      Azure Functions
      Container Apps
      AKS
    Storage
      Blob
      File
      Queue
      Table
    Databases
      Azure SQL
      Cosmos DB
      PostgreSQL / MySQL
      Redis
    Networking
      VNet
      Load Balancer
      App Gateway
      Front Door
      VPN / ExpressRoute
    Identity & Security
      Entra ID
      Key Vault
      RBAC
      Defender for Cloud
    Monitoring
      Azure Monitor
      App Insights
      Log Analytics
    Integration
      Service Bus
      Event Grid
      Event Hubs
      Logic Apps
      API Management
```

## 9. How They Fit Together — Typical Web App

```mermaid
flowchart LR
    User["Users"] --> FD["Front Door / App Gateway<br/>(+ WAF)"]
    FD --> App["App Service / Container Apps<br/>(web + API)"]

    App --> SQL["Azure SQL Database"]
    App --> Redis["Azure Cache for Redis"]
    App --> Blob["Blob Storage"]
    App --> KV["Key Vault<br/>(secrets)"]

    App --> SB["Service Bus<br/>(async messaging)"]
    SB --> Func["Azure Functions<br/>(background processing)"]
    Func --> Cosmos["Cosmos DB"]

    App --> AI["Application Insights"]
    Func --> AI
    AI --> Mon["Azure Monitor / Log Analytics"]

    Entra["Microsoft Entra ID"] -. "authentication" .-> App

    classDef edge fill:#0078d4,stroke:#004578,color:#fff;
    classDef compute fill:#107c10,stroke:#0b5a0b,color:#fff;
    classDef data fill:#605e5c,stroke:#3b3a39,color:#fff;
    class FD edge;
    class App,Func compute;
    class SQL,Redis,Blob,Cosmos,KV data;
```

## 10. Key Exam Takeaways

- **Compute** ranges from full control (**VMs**) to fully serverless (**Functions**) — pick based on how much you want to manage.
- **App Service** = managed web hosting; **AKS / Container Apps** = containers; **Functions** = event-driven serverless.
- **Blob** = object storage; **Azure SQL** = relational; **Cosmos DB** = global NoSQL; **Redis** = caching.
- **VNet** is the networking foundation; **Front Door** (global) and **App Gateway** (regional) add L7 + WAF.
- **Entra ID** handles identity; **Key Vault** stores secrets; **RBAC** enforces least privilege.
- **Azure Monitor + App Insights + Log Analytics** provide end-to-end observability.
- **Service Bus / Event Grid / Event Hubs** decouple components — messaging, events, and streaming respectively.
