# Azure Event Grid & Event Hubs

A reference guide to two of Azure's core event/messaging services — **Event Grid** (event routing) and **Event Hubs** (big-data streaming) — including how they differ and when to use each.

## 1. Messaging vs Events — The Big Picture

Azure has three main "messaging" services that solve different problems:

| Service | Type | Pattern | Best For |
|---------|------|---------|----------|
| **Event Grid** | Event (discrete) | Pub/Sub reactive routing | "Something happened" notifications. |
| **Event Hubs** | Event (streaming) | High-throughput ingestion | Telemetry, logs, big-data streams. |
| **Service Bus** | Message (commands) | Reliable enterprise messaging | Orders, transactions, workflows. |

> **Event vs Message:** An **event** is a lightweight notification of a state change (publisher doesn't care what happens next). A **message** is data with an expectation of processing (a command/contract).

## 2. Azure Event Grid

A fully managed **event routing** service using a **publish-subscribe** model. Reacts to events in near real-time.

- **Reactive / push-based** — Pushes events to subscribers as they happen.
- **Discrete events** — Each event describes one thing that happened (e.g., "blob created").
- **Massive fan-out** — Many subscribers can react to the same event.
- **Filtering** — Subscribers filter by event type, subject, or advanced properties.
- **Built-in sources** — Storage, Resource Groups, Subscriptions, Event Hubs, IoT Hub, custom topics.
- **Handlers** — Functions, Logic Apps, Webhooks, Service Bus, Event Hubs, etc.
- **Reliability** — Retries with exponential backoff + dead-lettering.

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Event** | The smallest unit of information about a change. |
| **Publisher / Source** | Where events originate (e.g., a storage account). |
| **Topic** | Endpoint where publishers send events (system or custom). |
| **Event Subscription** | Routes events (with filters) to a handler. |
| **Event Handler / Subscriber** | The app/service that reacts to the event. |

## 3. Azure Event Hubs

A **big-data streaming** platform and event ingestion service — capable of receiving and processing **millions of events per second**.

- **High throughput** — Ingest massive streams (telemetry, logs, clickstreams, IoT).
- **Streaming / pull-based** — Consumers read at their own pace from a retained log.
- **Partitions** — Parallelism unit; events distributed across partitions for scale.
- **Consumer groups** — Independent views of the stream for multiple consumers.
- **Retention** — Events stored for a configurable period (replayable).
- **Capture** — Auto-archive streams to Blob Storage / Data Lake.
- **Kafka-compatible** — Works with the Apache Kafka protocol.

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Event Hub** | The stream (like a Kafka topic). |
| **Partition** | Ordered sequence of events; enables parallel processing. |
| **Producer** | Sends events into the hub. |
| **Consumer Group** | A label for a set of consumers reading the stream independently. |
| **Offset / Checkpoint** | Marks a consumer's position in a partition. |
| **Throughput Unit / PU** | Capacity unit for ingress/egress. |

## 4. Event Grid vs Event Hubs

| Aspect | Event Grid | Event Hubs |
|--------|------------|------------|
| **Purpose** | Route discrete events (reactive) | Ingest high-volume streams |
| **Model** | Push (pub/sub) | Pull (streaming log) |
| **Volume** | Many event types, moderate volume | Millions of events/sec |
| **Ordering** | Not guaranteed | Per-partition ordering |
| **Retention** | Transient (retry then dead-letter) | Configurable retention (replayable) |
| **Typical use** | "Blob created → run a Function" | "IoT telemetry → analytics pipeline" |
| **Consumers** | Many handlers react per event | Consumer groups read the stream |

## 5. Event Grid — Pub/Sub Flow

```mermaid
flowchart LR
    subgraph Publishers["Event Sources"]
        Blob["Blob Storage"]
        RG["Resource Groups"]
        Custom["Custom App<br/>(custom topic)"]
    end

    Topic["Event Grid Topic"]
    Blob --> Topic
    RG --> Topic
    Custom --> Topic

    Topic --> Sub1{"Event<br/>Subscription<br/>+ filters"}

    Sub1 --> Func["Azure Functions"]
    Sub1 --> Logic["Logic Apps"]
    Sub1 --> Hook["Webhook"]
    Sub1 --> SB["Service Bus"]

    classDef src fill:#605e5c,stroke:#3b3a39,color:#fff;
    classDef topic fill:#7c4dff,stroke:#4a148c,color:#fff;
    classDef handler fill:#107c10,stroke:#0b5a0b,color:#fff;
    class Blob,RG,Custom src;
    class Topic topic;
    class Func,Logic,Hook,SB handler;
```

## 6. Event Hubs — Streaming Flow

```mermaid
flowchart LR
    subgraph Producers["Producers"]
        IoT["IoT Devices"]
        App["Apps / Logs"]
    end

    IoT --> EH
    App --> EH

    subgraph EH["Event Hub"]
        direction TB
        P0["Partition 0"]
        P1["Partition 1"]
        P2["Partition 2"]
    end

    subgraph CG["Consumer Groups"]
        CGa["Consumer Group: analytics"]
        CGb["Consumer Group: storage"]
    end

    EH --> CGa
    EH --> CGb

    CGa --> Stream["Stream Analytics / Spark"]
    CGb --> Capture["Capture → Blob / Data Lake"]

    classDef prod fill:#605e5c,stroke:#3b3a39,color:#fff;
    classDef part fill:#0078d4,stroke:#004578,color:#fff;
    classDef cons fill:#107c10,stroke:#0b5a0b,color:#fff;
    class IoT,App prod;
    class P0,P1,P2 part;
    class CGa,CGb,Stream,Capture cons;
```

## 7. They Work Together

A common pattern: **Event Hubs** ingests a high-volume stream, and **Event Grid** signals when something noteworthy needs a reactive action.

```mermaid
flowchart LR
    Devices["IoT Devices"] --> EH["Event Hubs<br/>(ingest stream)"]
    EH --> Proc["Stream Processing<br/>(Functions / Stream Analytics)"]
    Proc --> Store["Storage / Database"]
    Store -- "blob created event" --> EG["Event Grid"]
    EG --> React["Azure Functions<br/>(reactive action)"]

    classDef stream fill:#0078d4,stroke:#004578,color:#fff;
    classDef grid fill:#7c4dff,stroke:#4a148c,color:#fff;
    classDef compute fill:#107c10,stroke:#0b5a0b,color:#fff;
    class EH stream;
    class EG grid;
    class Proc,React compute;
```

## 8. Key Exam Takeaways

- **Event Grid** = reactive **event routing** (pub/sub, push); great for "something happened → do X".
- **Event Hubs** = high-throughput **streaming ingestion** (pull, partitions, millions/sec); great for telemetry/big data.
- **Service Bus** = reliable **enterprise messaging** (commands, ordering, transactions) — different from both.
- Event Grid has **no ordering/retention** (retry + dead-letter); Event Hubs offers **per-partition ordering** and **replayable retention**.
- Event Hubs scales with **partitions** and is read via **consumer groups** with **checkpoints/offsets**; it's **Kafka-compatible**.
- **Capture** auto-archives Event Hubs streams to Blob/Data Lake.
- They're complementary: **Event Hubs ingests the firehose; Event Grid reacts to discrete events.**
