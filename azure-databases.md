# Azure Databases

A reference guide to the database services in Azure — relational, NoSQL, in-memory, and analytics — plus how to choose between them.

## 1. Database Categories

| Category | Description | Azure Services |
|----------|-------------|----------------|
| **Relational (SQL)** | Structured data, tables, ACID transactions, schema-on-write. | Azure SQL Database, SQL Managed Instance, PostgreSQL, MySQL, MariaDB |
| **NoSQL** | Flexible schema; document, key-value, graph, column-family. | Azure Cosmos DB, Table Storage |
| **In-Memory / Cache** | Ultra-low-latency reads/writes held in memory. | Azure Cache for Redis, Azure Managed Redis |
| **Analytics / Warehouse** | Large-scale analytical queries (OLAP). | Azure Synapse Analytics, Microsoft Fabric, Data Explorer |

## 2. Relational Database Options

| Service | Description | Best For |
|---------|-------------|----------|
| **Azure SQL Database** | Fully managed PaaS SQL Server engine. | Modern cloud apps; minimal admin. |
| **SQL Managed Instance** | Near 100% SQL Server compatibility (PaaS). | Lift-and-shift migrations needing instance-level features. |
| **SQL Server on Azure VM** | SQL Server on IaaS; full OS/engine control. | Apps needing OS access or unsupported features. |
| **Azure Database for PostgreSQL** | Managed PostgreSQL (Flexible Server). | Open-source relational workloads. |
| **Azure Database for MySQL** | Managed MySQL (Flexible Server). | Web apps, LAMP stack, open-source. |

### Azure SQL Database — Deployment & Purchasing Models

| Model | Options |
|-------|---------|
| **Deployment** | **Single Database**, **Elastic Pool** (share resources across DBs), Managed Instance. |
| **Purchasing** | **DTU-based** (bundled compute+storage) or **vCore-based** (independent scaling, Hyperscale, reserved capacity). |
| **Service Tiers (vCore)** | **General Purpose**, **Business Critical**, **Hyperscale** (up to 100 TB, fast scaling). |
| **Compute Tiers** | **Provisioned** (always on) or **Serverless** (auto-pause/scale by usage). |

## 3. Azure Cosmos DB (NoSQL)

A globally distributed, multi-model NoSQL database with single-digit-millisecond latency.

- **Global distribution** — Turnkey multi-region replication; add/remove regions live.
- **Multiple APIs** — NoSQL (Core), MongoDB, Cassandra, Gremlin (graph), Table.
- **Elastic scale** — Throughput (**RU/s**) and storage scale independently; autoscale supported.
- **5 consistency levels** — Strong, Bounded Staleness, Session, Consistent Prefix, Eventual.
- **SLA-backed** — Latency, throughput, availability, and consistency guarantees.
- **Serverless or provisioned** throughput options.

### Consistency Levels (Strong → Eventual)

| Level | Trade-off |
|-------|-----------|
| **Strong** | Always reads latest write; highest latency/cost. |
| **Bounded Staleness** | Lag bounded by time or versions. |
| **Session** | Consistent within a client session (default, most common). |
| **Consistent Prefix** | Reads never see out-of-order writes. |
| **Eventual** | Lowest latency; reads may be stale. |

## 4. In-Memory & Caching

| Service | Description |
|---------|-------------|
| **Azure Cache for Redis** | Managed Redis for caching, session store, message broker. |
| **Azure Managed Redis** | Next-gen, higher-performance managed Redis (Enterprise tiers). |

**Common patterns:** cache-aside, session storage, leaderboards, pub/sub messaging, rate limiting.

## 5. Analytics & Data Warehousing

| Service | Description |
|---------|-------------|
| **Azure Synapse Analytics** | Unified analytics: data warehousing + big data (Spark, SQL pools). |
| **Microsoft Fabric** | SaaS analytics platform unifying data engineering, warehousing, BI. |
| **Azure Data Explorer** | Fast log & telemetry analytics with KQL. |
| **Azure Databricks** | Apache Spark-based analytics & ML. |

## 6. Choosing the Right Database

```mermaid
flowchart TD
    Start([What kind of data?]) --> Q1{Structured &<br/>relational?}

    Q1 -- "Yes" --> Q2{Need full SQL Server<br/>instance features?}
    Q2 -- "Yes, lift & shift" --> MI["SQL Managed Instance"]
    Q2 -- "No, cloud-native" --> Q3{Open-source<br/>engine?}
    Q3 -- "Yes" --> OSS["PostgreSQL / MySQL"]
    Q3 -- "No" --> SQLDB["Azure SQL Database"]

    Q1 -- "No" --> Q4{Access pattern?}
    Q4 -- "Document / key-value /<br/>graph, global scale" --> Cosmos["Azure Cosmos DB"]
    Q4 -- "Ultra-low-latency<br/>cache" --> Redis["Azure Cache for Redis"]
    Q4 -- "Large-scale<br/>analytics / OLAP" --> Synapse["Synapse / Fabric"]

    classDef sql fill:#0078d4,stroke:#004578,color:#fff;
    classDef nosql fill:#107c10,stroke:#0b5a0b,color:#fff;
    classDef other fill:#605e5c,stroke:#3b3a39,color:#fff;
    class SQLDB,MI,OSS sql;
    class Cosmos nosql;
    class Redis,Synapse other;
```

## 7. Azure SQL Database Tiers — Diagram

```mermaid
flowchart TB
    SQLDB["Azure SQL Database"]

    SQLDB --> Purchasing{Purchasing Model}
    Purchasing --> DTU["DTU-based<br/>(bundled compute + storage)"]
    Purchasing --> vCore["vCore-based<br/>(independent scaling)"]

    vCore --> GP["General Purpose<br/>(balanced, budget)"]
    vCore --> BC["Business Critical<br/>(low latency, HA replicas)"]
    vCore --> HS["Hyperscale<br/>(up to 100 TB, fast scale)"]

    vCore --> Compute{Compute Tier}
    Compute --> Prov["Provisioned<br/>(always on)"]
    Compute --> Serv["Serverless<br/>(auto-pause / auto-scale)"]

    classDef root fill:#0078d4,stroke:#004578,color:#fff;
    classDef tier fill:#107c10,stroke:#0b5a0b,color:#fff;
    class SQLDB root;
    class GP,BC,HS,Prov,Serv tier;
```

## 8. Key Exam Takeaways

- **Relational = SQL** (structured, ACID): Azure SQL Database, Managed Instance, PostgreSQL, MySQL.
- **Managed Instance** = best SQL Server compatibility for lift-and-shift; **SQL Database** = cloud-native PaaS.
- **Cosmos DB** = globally distributed, multi-model NoSQL with **5 consistency levels** and **RU/s** throughput.
- **Hyperscale** scales to 100 TB; **Serverless** auto-pauses to save cost on intermittent workloads.
- **Elastic Pool** shares resources across many databases with variable usage.
- **Redis** = in-memory caching/session store; **Synapse / Fabric** = large-scale analytics (OLAP).
- Choose **DTU** for simple bundled pricing, **vCore** for independent compute/storage scaling and reserved capacity.
