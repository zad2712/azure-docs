# Azure Private Endpoint — How It Works

A reference guide to Azure **Private Endpoint** and **Private Link**: what they are, how traffic flows, and how DNS resolution works.

## 1. What Is a Private Endpoint?

A **Private Endpoint** is a network interface (NIC) that assigns a **private IP address** from your VNet subnet to an Azure PaaS service (or your own service behind a Standard Load Balancer). It uses **Azure Private Link** technology to connect to the service privately over the Microsoft backbone — **traffic never traverses the public internet**.

| Concept | Description |
|---------|-------------|
| **Private Endpoint** | A NIC with a private IP in your subnet that maps to a specific PaaS resource. |
| **Private Link Service** | The provider side; exposes your own service (behind a Standard LB) for private consumption. |
| **Private Link** | The underlying technology enabling private, backbone-only connectivity. |
| **Sub-resource (group ID)** | The specific target of the endpoint (e.g., `blob`, `sqlServer`, `vault`). |
| **NIC private IP** | The address consumers use to reach the service privately. |

## 2. Why Use It?

- **Private connectivity** — Reach PaaS services using a private IP; no public exposure.
- **Data exfiltration protection** — The endpoint maps to a *specific* resource (e.g., one storage account), not the whole service.
- **On-premises access** — Reachable from on-prem via VPN/ExpressRoute private peering.
- **Cross-region & cross-VNet** — A private endpoint can connect to a service in another region or VNet.
- **No VNet address overlap concerns** — Uses a single private IP per endpoint.

## 3. Private Endpoint vs Service Endpoint

| Aspect | Private Endpoint | Service Endpoint |
|--------|------------------|------------------|
| **IP used** | Private IP from your subnet | Keeps service's public IP (optimized route) |
| **Scope** | Specific resource instance | Entire service (e.g., all of Storage) |
| **On-prem access** | Yes (VPN/ExpressRoute) | No |
| **Cost** | Charged (per endpoint + data) | Free |
| **Data exfiltration control** | Strong (resource-scoped) | Weaker (service-scoped) |
| **Direction** | Inbound to the PaaS resource | Outbound from VNet to service |

## 4. How Traffic Flows

1. A client in the VNet resolves the service FQDN (e.g., `mystorage.blob.core.windows.net`).
2. **Private DNS** returns the **private IP** of the private endpoint (instead of the public IP).
3. The client connects to that private IP — the NIC in the subnet.
4. Private Link tunnels the traffic over the **Microsoft backbone** to the target PaaS resource.
5. The PaaS resource can be configured to **deny all public access**, accepting only the private endpoint.

## 5. DNS Is Critical

Private Endpoint **only works correctly with proper DNS**. The public FQDN must resolve to the private IP.

- Azure creates a CNAME from the public FQDN to a **privatelink** zone FQDN (e.g., `mystorage.privatelink.blob.core.windows.net`).
- A **Private DNS Zone** (e.g., `privatelink.blob.core.windows.net`) holds the A record → private IP.
- Link the Private DNS Zone to your VNet(s) so clients resolve the private IP automatically.
- For on-premises, forward DNS queries to an Azure DNS resolver / DNS forwarder so they resolve the privatelink zone too.

### Common Private DNS Zones

| Service | Private DNS Zone |
|---------|------------------|
| Blob Storage | `privatelink.blob.core.windows.net` |
| Azure SQL | `privatelink.database.windows.net` |
| Key Vault | `privatelink.vaultcore.azure.net` |
| Cosmos DB (SQL) | `privatelink.documents.azure.com` |
| App Service | `privatelink.azurewebsites.net` |

## 6. Diagram

```mermaid
flowchart LR
    subgraph OnPrem["On-Premises"]
        Client2["Client / Server"]
    end

    subgraph Azure["Azure Backbone (Private Link)"]
        direction TB
        subgraph VNet["Virtual Network (10.0.0.0/16)"]
            direction TB
            subgraph Subnet["Subnet 10.0.1.0/24"]
                VM["VM / App<br/>10.0.1.4"]
                PE["Private Endpoint NIC<br/>10.0.1.5"]
            end
            DNS["Private DNS Zone<br/>privatelink.blob.core.windows.net<br/>A record → 10.0.1.5"]
        end

        PaaS["Azure PaaS Resource<br/>(e.g. Storage Account)<br/>Public access: Denied"]
    end

    Client2 -- "VPN / ExpressRoute" --> VNet
    VM -- "1. Resolve FQDN" --> DNS
    DNS -- "2. Returns private IP 10.0.1.5" --> VM
    VM -- "3. Connect to private IP" --> PE
    PE == "4. Private Link (backbone only)" ==> PaaS

    classDef paas fill:#0078d4,stroke:#004578,color:#fff;
    classDef pe fill:#107c10,stroke:#0b5a0b,color:#fff;
    classDef dns fill:#605e5c,stroke:#3b3a39,color:#fff;
    class PaaS paas;
    class PE pe;
    class DNS dns;
```

## 7. Key Exam Takeaways

- A Private Endpoint = **a private IP (NIC) in your subnet** mapped to one PaaS resource via **Private Link**.
- Traffic stays on the **Microsoft backbone** — never the public internet.
- **DNS must resolve the public FQDN to the private IP** — use a **Private DNS Zone** linked to the VNet.
- It is **resource-scoped** (strong data-exfiltration protection), unlike service endpoints (service-scoped).
- Accessible from **on-premises** over VPN/ExpressRoute; service endpoints are not.
- You can set the PaaS resource firewall to **deny all public access** and allow only the private endpoint.
