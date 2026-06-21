# Azure Virtual Machines & Scaling

A reference guide to Azure **Virtual Machines (VMs)**, **Scale Sets**, and the scaling options that keep workloads performant and cost-efficient.

## 1. Virtual Machine Basics

| Concept | Description |
|---------|-------------|
| **Virtual Machine (VM)** | An on-demand, scalable compute resource (IaaS) running Windows or Linux. |
| **VM Size / SKU** | Defines vCPUs, memory, disk, and networking capacity (e.g., `Standard_D4s_v5`). |
| **VM Series / Family** | Grouping by workload type (General Purpose, Compute, Memory, GPU, etc.). |
| **Image** | OS + config template used to create the VM (Marketplace, custom, or gallery). |
| **Managed Disk** | Azure-managed block storage (OS + data disks): Standard HDD, Standard SSD, Premium SSD, Ultra. |
| **Availability** | Mechanisms (sets, zones, scale sets) that protect against failures. |

## 2. VM Series (Families)

| Family | Optimized For | Example Sizes | Use Case |
|--------|---------------|---------------|----------|
| **B-series** | Burstable | B1s, B2ms | Dev/test, low-traffic web servers (cheap, credit-based). |
| **D-series** | General purpose | D2s_v5, D8s_v5 | Balanced CPU/memory; web apps, small DBs. |
| **F-series** | Compute | F4s_v2 | High CPU-to-memory; batch, gaming, analytics. |
| **E-series** | Memory | E16s_v5 | In-memory DBs, caching, SAP. |
| **L-series** | Storage | L8s_v3 | High disk throughput; NoSQL, data warehousing. |
| **N-series** | GPU | NC, ND, NV | ML/AI training, rendering, visualization. |
| **H-series** | High Performance (HPC) | HB, HC | Simulations, modeling, large compute clusters. |

## 3. High Availability Concepts

| Feature | Protects Against | SLA Notes |
|---------|------------------|-----------|
| **Availability Set** | Hardware/rack failures within a datacenter | Uses **Fault Domains** + **Update Domains**. |
| **Availability Zone** | Whole datacenter failure within a region | Physically separate zones (min. 3 per supported region). |
| **VM Scale Set (VMSS)** | Failures + demand spikes | Spreads instances across zones/fault domains. |
| **Region Pairs** | Region-wide outage | Cross-region replication & disaster recovery. |

- **Fault Domain (FD)** — Group of VMs sharing power & network (a rack). Spreading across FDs avoids a single hardware failure taking everything down.
- **Update Domain (UD)** — Group of VMs rebooted together during maintenance. Spreading across UDs avoids simultaneous downtime.

## 4. Scaling Concepts

There are two fundamental ways to scale:

| Type | Direction | What Changes | Example |
|------|-----------|--------------|---------|
| **Vertical (Scale Up/Down)** | Resize the VM | More/less CPU, RAM on a single VM | `D2s_v5` → `D8s_v5` (requires restart). |
| **Horizontal (Scale Out/In)** | Add/remove VMs | Number of instances | 2 VMs → 10 VMs behind a load balancer. |

> **Rule of thumb:** Vertical scaling has a hard ceiling (max VM size) and causes downtime. Horizontal scaling is more resilient and elastic — the cloud-native approach.

## 5. Virtual Machine Scale Sets (VMSS)

A **VM Scale Set** lets you deploy and manage a group of identical, load-balanced VMs that **automatically scale out/in** based on demand or schedule.

- **Identical instances** — All VMs created from the same configuration/image.
- **Automatic scaling** — Add/remove instances based on metrics or schedules.
- **Integrated load balancing** — Works with Azure Load Balancer or Application Gateway.
- **Zone redundancy** — Spread instances across Availability Zones.
- **Large scale** — Up to 1,000 VMs per scale set (more with custom images / Flexible orchestration).
- **Rolling upgrades** — Update instances in batches without full downtime.

### Orchestration Modes

| Mode | Description |
|------|-------------|
| **Uniform** | Optimized for large, identical stateless workloads; VMs managed as a unit. |
| **Flexible** | Mix VM sizes/types, manage VMs individually; better for high availability + flexibility (recommended default). |

## 6. Autoscale

**Azure Autoscale** (via Azure Monitor) automatically adjusts the number of VMSS instances.

| Scaling Rule Type | Trigger | Example |
|-------------------|---------|---------|
| **Metric-based** | Performance metric crosses a threshold | CPU > 70% for 10 min → add 2 instances. |
| **Schedule-based** | Time/date | Scale to 10 instances every weekday 8 AM. |
| **Predictive** | ML forecasts demand | Pre-scale before anticipated traffic spikes. |

**Best practices:**
- Set **min**, **max**, and **default** instance counts.
- Scale **out** aggressively, scale **in** conservatively (avoid flapping).
- Use a **cool-down period** between scaling actions.
- Combine metric + schedule rules for predictable patterns.

## 7. Vertical vs Horizontal Scaling — Diagram

```mermaid
flowchart TB
    subgraph Vertical["Vertical Scaling (Scale Up / Down)"]
        direction LR
        V1["VM<br/>2 vCPU / 8 GB"] -- "Resize (restart)" --> V2["VM<br/>8 vCPU / 32 GB"]
    end

    subgraph Horizontal["Horizontal Scaling (Scale Out / In)"]
        direction TB
        LB["Load Balancer"]
        H1["VM 1"]
        H2["VM 2"]
        H3["VM 3"]
        Hn["VM N (added on demand)"]
        LB --> H1
        LB --> H2
        LB --> H3
        LB -. "scale out" .-> Hn
    end

    classDef up fill:#0078d4,stroke:#004578,color:#fff;
    classDef out fill:#107c10,stroke:#0b5a0b,color:#fff;
    class V1,V2 up;
    class H1,H2,H3,Hn out;
```

## 8. VMSS Autoscale Flow — Diagram

```mermaid
flowchart LR
    Users["Users / Traffic"] --> LB["Load Balancer"]

    subgraph VMSS["VM Scale Set"]
        direction TB
        I1["Instance 1"]
        I2["Instance 2"]
        I3["Instance 3"]
    end

    LB --> I1
    LB --> I2
    LB --> I3

    Monitor["Azure Monitor<br/>(metrics: CPU, memory)"]
    I1 -- "emit metrics" --> Monitor
    I2 -- "emit metrics" --> Monitor
    I3 -- "emit metrics" --> Monitor

    Monitor -- "CPU > 70%?" --> Autoscale{"Autoscale<br/>Rules"}
    Autoscale -- "Scale Out<br/>(add instance)" --> VMSS
    Autoscale -- "Scale In<br/>(remove instance)" --> VMSS

    classDef mon fill:#605e5c,stroke:#3b3a39,color:#fff;
    classDef inst fill:#107c10,stroke:#0b5a0b,color:#fff;
    classDef rule fill:#0078d4,stroke:#004578,color:#fff;
    class Monitor mon;
    class I1,I2,I3 inst;
    class Autoscale rule;
```

## 9. Key Exam Takeaways

- **Vertical scaling** = resize one VM (more CPU/RAM); has a ceiling and needs a restart.
- **Horizontal scaling** = add/remove identical VMs; elastic, resilient, cloud-native.
- **VM Scale Sets (VMSS)** deliver identical, load-balanced VMs with automatic scaling.
- **Flexible orchestration** is the recommended default (mixes sizes, individual VM control).
- **Autoscale** uses Azure Monitor rules: metric-based, schedule-based, or predictive.
- **Availability Set** = FD + UD within a datacenter; **Availability Zone** = datacenter-level redundancy.
- Scale **out fast, in slow**, and always use a **cool-down period** to prevent flapping.
