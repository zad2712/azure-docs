# Azure Kubernetes Service (AKS) — Most Common Features

A reference guide to the most commonly used features of Azure Kubernetes Service (AKS).

## 1. Cluster Management

- **Managed control plane** — Azure manages the Kubernetes control plane (API server, etcd, scheduler) for free; you only pay for the worker nodes.
- **Multiple node pools** — Group nodes with different VM sizes/OS into separate pools (e.g., a system pool and user pools).
- **System vs. user node pools** — System pools host critical system pods (CoreDNS, metrics-server); user pools host application workloads.
- **Cluster upgrades** — In-place Kubernetes version upgrades with surge nodes to minimize downtime.
- **Node image upgrades** — Keep node OS and runtime patched (auto-upgrade channels available).

## 2. Scaling

- **Cluster Autoscaler** — Automatically adds/removes nodes based on pending pods and resource pressure.
- **Horizontal Pod Autoscaler (HPA)** — Scales pod replicas based on CPU/memory or custom metrics.
- **Vertical Pod Autoscaler (VPA)** — Recommends/adjusts pod CPU & memory requests and limits.
- **KEDA (Kubernetes Event-Driven Autoscaling)** — Scales workloads based on event sources (queues, topics, metrics).
- **Node Autoprovisioning (Karpenter-based)** — Dynamically provisions optimal node types on demand.
- **Spot node pools** — Run interruptible workloads on discounted spot VMs.

## 3. Networking

- **Azure CNI** — Pods get IPs from the VNet for full network integration.
- **Azure CNI Overlay** — Pods use a separate overlay network to conserve VNet IP space.
- **Kubenet** — Basic networking with NAT (legacy, fewer IPs consumed).
- **Network Policies** — Control pod-to-pod traffic (Azure, Calico, or Cilium policies).
- **Ingress controllers** — Manage HTTP(S) routing (e.g., Application Gateway Ingress Controller, NGINX, Web Application Routing add-on).
- **Private clusters** — API server exposed only on a private endpoint.
- **Load Balancer & Internal Load Balancer** — Expose services publicly or within the VNet.

## 4. Security & Identity

- **Microsoft Entra ID integration** — Authenticate users against Entra ID.
- **Azure RBAC for Kubernetes** — Use Azure roles to govern cluster and namespace access.
- **Kubernetes RBAC** — Native role-based access control inside the cluster.
- **Workload Identity** — Pods access Azure resources using federated identity (replaces pod-managed identity).
- **Managed identities** — Cluster uses managed identity instead of service principals.
- **Azure Key Vault Provider for Secrets Store CSI Driver** — Mount secrets, keys, and certs directly into pods.
- **Azure Policy for AKS** — Enforce governance and compliance guardrails.
- **Microsoft Defender for Containers** — Threat detection and vulnerability scanning.
- **Private Container Registry (ACR) integration** — Pull images securely from Azure Container Registry.

## 5. Storage

- **Azure Disks (CSI)** — ReadWriteOnce block storage for stateful pods.
- **Azure Files (CSI)** — ReadWriteMany SMB/NFS shared file storage.
- **Azure Blob (CSI)** — Mount blob containers as storage.
- **Azure NetApp Files** — High-performance file storage for demanding workloads.
- **Persistent Volumes & Storage Classes** — Dynamic provisioning of storage on demand.

## 6. Observability & Monitoring

- **Azure Monitor / Container Insights** — Collect node and container metrics and logs.
- **Managed Prometheus** — Azure Monitor managed service for Prometheus metrics.
- **Managed Grafana** — Visualize metrics with hosted Grafana dashboards.
- **Log Analytics** — Query logs with KQL.
- **Diagnostic settings** — Stream control plane logs to Log Analytics, Storage, or Event Hubs.

## 7. Deployment & DevOps

- **GitOps (Flux)** — Declarative, Git-driven cluster configuration and app deployment.
- **Helm** — Package and deploy applications via charts.
- **Azure DevOps & GitHub Actions** — CI/CD pipelines for building and deploying to AKS.
- **Draft & Bridge to Kubernetes** — Developer tooling for containerizing and debugging.
- **Deployment Safeguards** — Best-practice enforcement on deployments.

## 8. Reliability & Availability

- **Availability Zones** — Spread nodes across zones for resilience.
- **Uptime SLA / Standard tier** — Financially backed control plane SLA.
- **Pod Disruption Budgets** — Maintain availability during voluntary disruptions.
- **Multi-region / fleet management** — Manage many clusters with Azure Kubernetes Fleet Manager.

## 9. Cost Optimization

- **Spot node pools** — Large discounts for fault-tolerant workloads.
- **Cluster Autoscaler & scale-to-zero** — Avoid paying for idle nodes.
- **Start/Stop cluster** — Stop non-production clusters when not in use.
- **AKS Cost Analysis add-on** — Break down cluster costs by namespace and workload.
- **Free vs. Standard vs. Premium tiers** — Choose the control plane tier that fits your SLA needs.

## 10. Add-ons & Extensions

- **HTTP Application Routing / Web Application Routing** — Managed ingress with NGINX.
- **Open Service Mesh / Istio-based service mesh add-on** — Traffic management, mTLS, and observability.
- **KEDA add-on** — Event-driven autoscaling.
- **Dapr extension** — Distributed application runtime building blocks.
- **GPU node pools** — Run ML/AI and compute-intensive workloads.

---

### Quick Reference: Common `az aks` Commands

```bash
# Create a cluster
az aks create -g <resource-group> -n <cluster-name> --node-count 3 --enable-managed-identity

# Get credentials for kubectl
az aks get-credentials -g <resource-group> -n <cluster-name>

# Scale node pool
az aks scale -g <resource-group> -n <cluster-name> --node-count 5

# Upgrade cluster
az aks upgrade -g <resource-group> -n <cluster-name> --kubernetes-version <version>

# Add a node pool
az aks nodepool add -g <resource-group> --cluster-name <cluster-name> -n userpool --node-count 2

# Enable cluster autoscaler
az aks update -g <resource-group> -n <cluster-name> --enable-cluster-autoscaler --min-count 1 --max-count 5

# Stop / start cluster
az aks stop -g <resource-group> -n <cluster-name>
az aks start -g <resource-group> -n <cluster-name>
```
