---
section: 62
title: "Real-time Streaming: Kinesis, Firehose, Flink & MSK"
part: "Beyond the Course: Containers & Data"
kind: concept
status: done
readingTime: 10
lectures: ["Kinesis Data Streams: shards, capacity modes, retention, partition keys", "Producers and consumers: KPL, KCL, Lambda, enhanced fan-out", "Amazon Data Firehose: destinations, buffering, Lambda transform, format conversion", "Amazon Managed Service for Apache Flink", "Amazon MSK: provisioned vs Serverless, MSK Connect", "Amazon Kinesis Video Streams", "AWS IoT Core basics", "Serverless streaming pipeline pattern (Kinesis to S3 to Athena)", "SQS vs SNS vs EventBridge vs Kinesis vs MSK"]
quiz:
  - question: "Clickstream events must land in Amazon S3 as Parquet files for Athena, with no servers or custom consumer code to manage. What is the MOST operationally efficient solution?"
    options:
      - "Amazon Data Firehose with record format conversion using a Glue Data Catalog schema"
      - "Kinesis Data Streams with a KCL application on EC2 that writes Parquet"
      - "Amazon SQS with a Lambda function that writes each message to S3"
      - "Amazon MSK with a self-managed Kafka Connect cluster"
    answer: 0
    explanation: "Firehose converts JSON to Parquet on the fly using a Glue table schema and delivers to S3 with no code. A KCL app on EC2 works but adds servers, scaling and checkpointing to run."
  - question: "Five analytics applications read the same Kinesis data stream and see read throttling and growing latency. Each must keep up independently. What fixes this with the least redesign?"
    options:
      - "Increase the retention period to 7 days"
      - "Move the producers to the Kinesis Producer Library"
      - "Switch all consumers to a single Lambda function"
      - "Register the applications as enhanced fan-out consumers"
    answer: 3
    explanation: "Enhanced fan-out gives each registered consumer its own 2 MB/s per shard, pushed over SubscribeToShard, so readers stop sharing the 2 MB/s shard limit. Longer retention does not add read throughput."
  - question: "Records for each customer must be processed in order, and one hot customer is causing write throttling on a provisioned stream. What is the most likely cause?"
    options:
      - "The retention period is too short"
      - "Enhanced fan-out is not enabled"
      - "The partition key is the customer ID, so one shard receives most traffic"
      - "The stream is encrypted with KMS"
    answer: 2
    explanation: "All records with the same partition key hash to the same shard, which accepts about 1 MB/s or 1,000 records/s. Enhanced fan-out only helps reads, not writes."
  - question: "A company is moving an on-premises Apache Kafka workload to AWS. Traffic is spiky and the team does not want to size brokers or storage. Clients can use IAM authentication. Which option is MOST suitable?"
    options:
      - "Amazon MSK provisioned with Standard brokers"
      - "Amazon Kinesis Data Streams in provisioned mode"
      - "Amazon MSK Serverless"
      - "Self-managed Kafka on EC2 Auto Scaling"
    answer: 2
    explanation: "MSK Serverless keeps the Kafka APIs and scales capacity automatically, and it requires IAM access control. Kinesis would force a rewrite away from Kafka clients, and Standard brokers need sizing."
  - question: "A security company streams video from thousands of cameras and needs to run face detection and play back recordings. Which service ingests the video?"
    options:
      - "Amazon Kinesis Data Streams"
      - "Amazon Kinesis Video Streams"
      - "Amazon Data Firehose"
      - "AWS IoT Core"
    answer: 1
    explanation: "Kinesis Video Streams ingests, stores and indexes media from devices, supports playback, and integrates with Amazon Rekognition Video. Kinesis Data Streams is for data records, not video fragments with playback."
---

## What it is

**Streaming** means data arrives continuously (clicks, logs, sensor readings) and you process it within seconds instead of waiting for a nightly batch. AWS gives you a **stream store** (Kinesis Data Streams or MSK), a **no-code delivery pipe** (Firehose), and a **stream processor** (Managed Service for Apache Flink).

```mermaid
flowchart LR
  P["📱 Apps / 🌡️ IoT / 📜 logs"] --> KDS["Kinesis Data Streams or MSK"]
  KDS --> FL["Flink: windows, joins"]
  KDS --> L["λ Lambda"]
  KDS --> FH["Firehose"]
  FL --> FH
  FH --> S3["🪣 S3 / Redshift / OpenSearch"]
```

*Store the stream, process it, deliver it.*

Use it when you need near-real-time dashboards, alerts, or many consumers replaying the same ordered data. For simple job queues and fan-out, the messaging services in [chapter 37](/chapters/37-aws-serverless-services-messaging-services/) are cheaper and simpler.

## Key concepts

### Kinesis Data Streams: shards, modes, retention, keys

```mermaid
flowchart LR
  PR["Producer"] -->|"PutRecord(partitionKey)"| H["MD5 hash of key"]
  H --> S1["Shard 1"]
  H --> S2["Shard 2"]
  H --> S3["Shard 3"]
  S1 --> C["Consumers read in order per shard"]
  S2 --> C
  S3 --> C
```

*The partition key decides the shard; order is kept only inside a shard.*

| Item | Value (per docs) |
|---|---|
| Shard write | 1 MB/s or 1,000 records/s |
| Shard read (shared) | 2 MB/s, split across all standard consumers |
| Retention | 24 hours default, up to 8,760 hours (365 days) |
| Max record size | 1 MiB default, configurable up to 10 MiB per stream |
| Mode switch | On-demand ↔ provisioned twice per 24 hours |

| Capacity mode | How it scales | Pick when |
|---|---|---|
| **Provisioned** | You set the shard count; reshard with `UpdateShardCount` | Traffic is predictable; cheapest at steady load |
| **On-demand Standard** | AWS manages shards; scales to double the recent peak | Unknown or spiky traffic |
| **On-demand Advantage** | Account-level setting for all on-demand streams in a Region: lower per-GB price, no per-stream charge, warm throughput, up to 50 EFO consumers | Large accounts; commits to a minimum of 25 MiB/s ingest and retrieval |

- **Hot shard:** a key with too much traffic (one customer, one device) throttles one shard. Use a key with many distinct values, or add a random suffix if strict per-key order is not needed.
- Shard math for provisioned: shards = max(write MB/s ÷ 1, read MB/s ÷ 2).

### Producers and consumers

| Piece | What it does |
|---|---|
| **SDK `PutRecords`** | Up to 500 records per call; simple |
| **KPL** (Kinesis Producer Library) | Batches and aggregates many small records into one, with retries; higher throughput |
| **KCL** (Kinesis Client Library) | Consumer framework: shares shards among workers, checkpoints progress in a DynamoDB table (one table per app) |
| **Lambda** | Event source mapping polls shards; batch size, batch window, **parallelization factor** (several batches per shard), bisect on error |
| **Enhanced fan-out (EFO)** | Each registered consumer gets its own 2 MB/s per shard, pushed over `SubscribeToShard`; up to 20 per stream (50 with On-demand Advantage) |
| **Firehose / Flink** | Managed consumers, no code to host |

```mermaid
sequenceDiagram
  participant S as Shard
  participant A as Consumer A (shared)
  participant B as Consumer B (shared)
  participant E as Consumer C (EFO)
  A->>S: GetRecords (poll)
  B->>S: GetRecords (poll)
  Note over A,B: share 2 MB/s per shard
  S-->>E: push via SubscribeToShard
  Note over E: own 2 MB/s per shard
```

*Use EFO when more than a couple of consumers must read the same stream with low latency.*

- Lambda lagging? Watch `IteratorAge`; raise the parallelization factor or add shards.

### Amazon Data Firehose

Firehose (formerly Kinesis Data Firehose) is a fully managed delivery pipe: no shards, no consumers to write.

```mermaid
flowchart LR
  SRC["Direct PUT / Kinesis stream / MSK"] --> BUF["Buffer: size MB or interval s"]
  BUF --> TR["λ transform (optional)"]
  TR --> CONV["JSON → Parquet/ORC (Glue schema)"]
  CONV --> DP["Dynamic partitioning by key"]
  DP --> D["🪣 S3 / Iceberg / Redshift / OpenSearch / Splunk / HTTP / Snowflake"]
```

*Firehose buffers, optionally transforms, converts and partitions, then delivers.*

- **Buffering:** delivers when the size **or** the interval is reached first. Defaults in the API are 5 MiB and 300 s; a zero-second interval exists only for some destinations (check the docs). It is near-real-time, not real-time.
- **Lambda transform:** clean or enrich records; also turn CSV into JSON before format conversion.
- **Format conversion:** JSON to Parquet or ORC using a schema from the Glue Data Catalog. S3 is then the only destination.
- **Destinations:** S3, Apache Iceberg tables, Redshift (loaded via S3 + COPY), OpenSearch Service and Serverless, Splunk, Snowflake, HTTP endpoints and partner tools (Datadog, New Relic and others).
- Failed records go to an S3 backup/error prefix.

### Amazon Managed Service for Apache Flink

- Formerly **Kinesis Data Analytics for Apache Flink**. Runs Flink apps in Java, Scala, Python or SQL.
- Use it for **stateful** stream processing: time windows ("orders per minute"), joins between streams, anomaly detection, exactly-once state with checkpoints.
- Sources/sinks include Kinesis Data Streams, MSK and S3. **Studio notebooks** (Zeppelin) let you run SQL interactively on a live stream.

### Amazon MSK

**Amazon MSK** is managed Apache Kafka. Choose it when you already use Kafka clients, Kafka Connect, or need Kafka features.

| | MSK provisioned (Standard brokers) | MSK provisioned (Express brokers) | MSK Serverless |
|---|---|---|---|
| You size | Brokers and storage | Brokers only; storage is elastic | Nothing; throughput-based pricing |
| Scaling | Add brokers, expand storage | Up to 20x faster scaling than Standard | Automatic |
| Auth | IAM or Kafka-native options | IAM or Kafka-native options | **IAM only** (no Kafka ACLs) |
| Fit | Full control, tuning | High throughput with less ops | Spiky or new workloads |

- **MSK Connect** runs Kafka Connect connectors (source and sink, e.g. a database CDC source or S3 sink) as a managed service, with an IAM execution role.
- **MSK Replicator** copies topics between clusters for DR (general multi-Region DR patterns: [chapter 80](/chapters/80-resilience-engineering-and-multi-region-architectu/)).

### Amazon Kinesis Video Streams

- Ingests, stores, encrypts and indexes **video and audio** from devices (cameras, doorbells).
- Supports live and on-demand **playback**, **WebRTC** for two-way low-latency media, and hot/warm storage tiers.
- Integrates with **Amazon Rekognition Video** for face and object detection.

### AWS IoT Core basics

```mermaid
flowchart LR
  D["🌡️ Device (X.509 cert)"] -->|"MQTT / MQTT over WSS / HTTPS"| GW["Device gateway + message broker"]
  GW --> SH["Device Shadow: desired vs reported state"]
  GW --> RE["Rules engine (SQL)"]
  RE --> KDS["Kinesis / Firehose"]
  RE --> L["λ Lambda"]
  RE --> DDB["🗄️ DynamoDB / S3"]
```

*Devices publish to topics; rules route messages to AWS services.*

- **Device Shadow** stores the last reported and the desired state, so apps can send commands to offline devices.
- Exam pattern: IoT Core rule → Firehose → S3 for cheap sensor history.

### Serverless streaming pipeline (Kinesis → S3 → Athena)

```mermaid
flowchart LR
  A["📱 Producers"] --> K["Kinesis Data Streams (on-demand)"]
  K --> F["Firehose: Parquet + dynamic partitions"]
  F --> S3["🪣 S3 data lake"]
  S3 --> G["Glue Data Catalog"]
  G --> AT["Athena SQL"]
  AT --> Q["📊 Quick Sight dashboard"]
```

*Fully serverless: pay per GB, no clusters.*

1. Producers write to an on-demand stream (or straight to Firehose if no other consumer needs the stream).
2. Firehose converts to Parquet and partitions by date or key.
3. Athena queries S3 through the Glue Data Catalog. Athena and Glue basics are in [chapter 16](/chapters/16-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/); advanced lake topics in [chapter 64](/chapters/64-data-lakes-etl-and-data-sharing/).

## X vs Y

| | SQS | SNS | EventBridge | Kinesis Data Streams | MSK |
|---|---|---|---|---|---|
| Model | Queue | Pub/sub push | Event router | Ordered log (shards) | Ordered log (Kafka partitions) |
| Replay old data | No (deleted after processing) | No | Archive and replay | Yes, within retention (up to 365 days) | Yes, within topic retention |
| Ordering | FIFO queues | FIFO topics | No | Per shard | Per partition |
| Many readers of the same data | No (competing consumers) | Yes | Yes | Yes (EFO) | Yes (consumer groups) |
| Ops | None | None | None | Low | Medium (Serverless: low) |
| Pick for | Decouple work | Fan-out notifications | Route by content, SaaS/AWS events | Real-time analytics, AWS-native | Existing Kafka, Kafka ecosystem |

Pick **Kinesis Data Streams** for AWS-native real-time data with replay. Pick **MSK** when the stem says Kafka, topics, or Kafka Connect. Pick **Firehose** when the goal is "load streaming data into S3/Redshift/OpenSearch with no code". Pick **SQS/SNS/EventBridge** when there is no need for ordered replay.

## Job notes

- Alarm on `WriteProvisionedThroughputExceeded`, `ReadProvisionedThroughputExceeded` and consumer `IteratorAge`.
- Start new streams **on-demand**; move steady, large streams to provisioned or turn on On-demand Advantage after you see the bill.
- Firehose small-file problem: tiny buffers create many small S3 objects, slowing Athena. Use bigger buffers or Iceberg tables.
- Make consumers idempotent: Kinesis and Lambda retries can deliver a record more than once.
- Encrypt streams with KMS; use VPC interface endpoints so producers in private subnets do not need NAT.

### Exam traps

- "Real-time, multiple consumers, replay" → **Kinesis Data Streams**. "Near-real-time into S3/Redshift, no code" → **Firehose**.
- "Convert to Parquet/ORC before S3" → **Firehose format conversion** (+ Glue schema).
- "Throttling on one shard" → bad **partition key**; "consumers compete for reads" → **enhanced fan-out**.
- "Unpredictable stream traffic, no capacity planning" → **on-demand mode**.
- "SQL/windowed aggregation on a stream" → **Managed Service for Apache Flink**.
- "Kafka", "topics", "Kafka Connect" → **MSK** / **MSK Connect**; "no broker sizing" → **MSK Serverless**.
- "Video from cameras" → **Kinesis Video Streams**; "MQTT devices" → **IoT Core**.
- "Keep data 1 year in the stream" → retention up to 365 days (extra cost); otherwise land it in S3.

## Cheat sheet

- Shard: 1 MB/s or 1,000 rec/s in, 2 MB/s out (shared). EFO: 2 MB/s out per consumer per shard.
- Retention 24 h default, max 365 days. Records up to 10 MiB if configured (1 MiB default).
- Modes: provisioned, on-demand Standard, on-demand Advantage (account commitment).
- KPL = batch/aggregate writes; KCL = consumer with DynamoDB checkpoints; Lambda = event source mapping.
- Firehose: buffer size/interval, Lambda transform, Parquet/ORC to S3, dynamic partitioning, many destinations.
- Flink = stateful SQL/Java/Python stream processing (ex-Kinesis Data Analytics).
- MSK provisioned (Standard/Express), MSK Serverless (IAM auth only), MSK Connect (managed Kafka Connect).
- KVS = video; IoT Core = MQTT broker, shadows, rules engine.

## AWS docs

- [Change the data retention period (Kinesis Data Streams)](https://docs.aws.amazon.com/streams/latest/dev/kinesis-extended-retention.html)
- [Choose the right mode to stream in](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html)
- [Convert input data format in Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/record-format-conversion.html)
- [What is MSK Serverless?](https://docs.aws.amazon.com/msk/latest/developerguide/serverless.html)
- [How AWS IoT works](https://docs.aws.amazon.com/iot/latest/developerguide/aws-iot-how-it-works.html)
