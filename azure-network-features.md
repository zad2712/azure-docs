# Azure Networking — Features Reference

A reference guide to the most common Azure networking services and features.

## 1. Core Networking

| Feature | Purpose |
|---------|---------|
| **Virtual Network (VNet)** | Isolated private network in Azure; foundation for all resources. |
| **Subnet** | Segment of a VNet's address space for organizing/securing resources. |
| **Network Interface (NIC)** | Connects a VM to a subnet, NSG, and public/private IPs. |
| **IP Addresses** | Public (static/dynamic) and private IPs for resources. |
| **Address space (CIDR)** | Defines the IP range for a VNet/subnet. |
| **Service endpoints** | Extend VNet identity to Azure PaaS services over the backbone. |
| **Private endpoints** | Assign a private VNet IP to a PaaS service (via Private Link). |

## 2. Connectivity

| Feature | Purpose |
|---------|---------|
| **VNet Peering** | Connect two VNets (same or cross-region) over the Azure backbone. |
| **VPN Gateway** | Site-to-site, point-to-site, and VNet-to-VNet IPsec tunnels. |
| **ExpressRoute** | Private, dedicated connection from on-premises to Azure (not over public internet). |
| **Virtual WAN** | Unified hub-based global connectivity (branches, VNets, users). |
| **Azure Bastion** | Secure RDP/SSH to VMs through the portal without public IPs. |
| **NAT Gateway** | Outbound-only internet connectivity with stable public IPs (SNAT). |
| **Route Tables (UDR)** | User-defined routes to control traffic flow (e.g., force through a firewall). |

## 3. Load Balancing & Traffic Distribution

| Service | Layer | Scope | Use Case |
|---------|-------|-------|----------|
| **Azure Load Balancer** | L4 (TCP/UDP) | Regional | High-performance internal/public load balancing. |
| **Application Gateway** | L7 (HTTP/S) | Regional | Web traffic routing, SSL offload, WAF, cookie affinity. |
| **Application Gateway for Containers** | L7 (HTTP/S) | Regional | Next-gen ingress for AKS/Kubernetes; dynamic load balancing with near real-time updates. |
| **Azure Front Door** | L7 (HTTP/S) | Global | Global app acceleration, CDN, WAF, failover. |
| **Traffic Manager** | DNS-based | Global | DNS-level routing across regions (priority, weighted, geographic). |

### Application Gateway for Containers

The successor to the **Application Gateway Ingress Controller (AGIC)**, purpose-built for Kubernetes/AKS workloads.

- **Kubernetes-native ingress** — Managed via the **ALB Controller** using `Gateway API` (Gateway, HTTPRoute) or `Ingress` resources.
- **Near real-time updates** — Fast reconciliation of pod/endpoint changes (faster than AGIC).
- **Traffic management** — Path/header-based routing, traffic splitting (weighted), and traffic mirroring for canary/blue-green deployments.
- **TLS** — TLS termination and end-to-end TLS to backend pods.
- **Mutual TLS (mTLS)** — Client certificate authentication.
- **Workload Identity** — Authenticate the ALB Controller using Microsoft Entra Workload Identity.
- **Deployment models** — *Managed by ALB Controller* (lifecycle handled in-cluster) or *bring your own (BYO)* deployment.
- **Scalability** — Automatically scales with workload demand; integrates with private/public frontends.

## 4. Security

| Feature | Purpose |
|---------|---------|
| **Network Security Group (NSG)** | Stateful allow/deny rules on subnets and NICs (by port, protocol, IP). |
| **Application Security Group (ASG)** | Group VMs by workload for simpler NSG rules. |
| **Azure Firewall** | Managed, stateful, cloud network firewall with threat intelligence. |
| **Web Application Firewall (WAF)** | Protects web apps (OWASP rules) on App Gateway / Front Door. |
| **DDoS Protection** | Mitigates distributed denial-of-service attacks. |
| **Service Tags** | Predefined groups of IP ranges for Azure services in NSG/firewall rules. |
| **Private Link** | Private connectivity to PaaS/partner services over the backbone. |

## 5. DNS & Name Resolution

| Feature | Purpose |
|---------|---------|
| **Azure DNS** | Host public DNS domains on Azure's name servers. |
| **Private DNS Zones** | Internal name resolution within/across VNets. |
| **DNS Private Resolver** | Conditional forwarding between on-premises and Azure DNS. |

## 6. Monitoring & Diagnostics

| Feature | Purpose |
|---------|---------|
| **Network Watcher** | Diagnostics: connection troubleshoot, IP flow verify, next hop. |
| **NSG Flow Logs** | Capture traffic data passing through NSGs. |
| **Connection Monitor** | Continuous connectivity and latency monitoring. |
| **Traffic Analytics** | Visualize and analyze network traffic patterns. |

## 7. Common Reference Architectures

- **Hub-and-Spoke** — Central hub VNet (shared services, firewall, gateways) peered with spoke VNets (workloads).
- **DMZ / Perimeter Network** — Azure Firewall or NVA inspecting inbound/outbound traffic.
- **Hybrid Connectivity** — ExpressRoute or VPN Gateway linking on-premises to Azure.
- **Global Web App** — Front Door + WAF in front of regional App Gateways and backends.

---

### Quick Reference: Common `az network` Commands

```bash
# Create a VNet with a subnet
az network vnet create -g <rg> -n <vnet> --address-prefix 10.0.0.0/16 \
  --subnet-name <subnet> --subnet-prefix 10.0.1.0/24

# Create an NSG and a rule
az network nsg create -g <rg> -n <nsg>
az network nsg rule create -g <rg> --nsg-name <nsg> -n AllowHTTP \
  --priority 100 --destination-port-ranges 80 --access Allow --protocol Tcp

# Peer two VNets
az network vnet peering create -g <rg> -n hub-to-spoke \
  --vnet-name <hub-vnet> --remote-vnet <spoke-vnet-id> --allow-vnet-access

# Create a public IP and Load Balancer
az network public-ip create -g <rg> -n <pip> --sku Standard
az network lb create -g <rg> -n <lb> --sku Standard --public-ip-address <pip>

# Create a NAT Gateway
az network nat gateway create -g <rg> -n <natgw> --public-ip-addresses <pip>
```
