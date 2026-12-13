---
section: 65
title: "Purpose-built Databases & Advanced Database Patterns"
part: "Beyond the Course: Containers & Data"
kind: concept
status: done
readingTime: 11
lectures: ["Amazon DocumentDB", "Amazon Neptune", "Amazon Keyspaces", "Amazon Timestream", "Amazon MemoryDB vs ElastiCache", "ElastiCache deep dive: cluster mode, replication, Global Datastore, Memcached", "DynamoDB advanced: Streams, DAX, PITR and backups, export to S3, auto scaling", "Aurora advanced: cloning, Backtrack, I/O-Optimized, Global Database, Blue/Green Deployments", "RDS advanced: RDS Proxy, IAM DB auth, encrypted snapshot sharing, cross-Region replicas, RDS Custom", "Multi-tenant data isolation: silo, pool, bridge, row-level security", "Choosing a database by data model and access pattern"]
quiz:
  - question: "A company runs self-managed Apache Cassandra on EC2 and wants to stop patching and scaling nodes while keeping its CQL application code. Which option has the LEAST operational overhead?"
    options:
      - "Amazon DynamoDB"
      - "Amazon Keyspaces (for Apache Cassandra)"
      - "Amazon DocumentDB"
      - "Cassandra on larger EC2 instances with Auto Scaling"
    answer: 1
    explanation: "Keyspaces is serverless and speaks CQL, so the code and drivers stay the same. DynamoDB is also serverless but would need the data access layer rewritten."
  - question: "A microservice needs a Redis-compatible store that is the primary database (no other database behind it), with microsecond reads and no data loss if a node fails. Which service fits?"
    options:
      - "Amazon MemoryDB"
      - "ElastiCache for Valkey with cluster mode disabled"
      - "ElastiCache for Memcached"
      - "DynamoDB with DAX"
    answer: 0
    explanation: "MemoryDB keeps all data in memory and writes it to a Multi-AZ transactional log, so it can be a durable primary database. ElastiCache is a cache: replication is asynchronous and it is not designed as the system of record."
  - question: "A team must upgrade an RDS for MySQL major version with minimal downtime and the ability to test the new version on production data first. What is the MOST suitable approach?"
    options:
      - "Take a snapshot, restore it on the new version, and repoint the app."
      - "Create a cross-Region read replica and promote it."
      - "Modify the instance in place during the maintenance window."
      - "Use Amazon RDS Blue/Green Deployments and switch over."
    answer: 3
    explanation: "Blue/Green creates a synced staging copy using logical replication, lets you upgrade and test it, then switches over with guardrails. Snapshot-restore loses writes made after the snapshot, and in-place upgrades cannot be tested first."
  - question: "You must share an encrypted RDS snapshot with an audit account. The snapshot uses the default aws/rds KMS key. What must you do?"
    options:
      - "Share the snapshot and grant the audit account access to the aws/rds key."
      - "Make the snapshot public for a short time."
      - "Copy the snapshot with a customer managed KMS key, share the key with the audit account, then share the copy."
      - "Disable encryption on the snapshot, then share it."
    answer: 2
    explanation: "Snapshots encrypted with the account's default KMS key cannot be shared, and you cannot change that key's policy. Re-encrypt by copying with a customer managed key, allow the other account to use it, then share. Encrypted snapshots can never be public."
  - question: "A SaaS product stores all tenants in one DynamoDB table using tenant ID as the partition key prefix. How do you stop one tenant's code from reading another tenant's items with the LEAST custom code?"
    options:
      - "Create one table per tenant."
      - "Filter results in the application after reading."
      - "Use IAM policies with the dynamodb:LeadingKeys condition scoped to the tenant ID."
      - "Put DAX in front of the table."
    answer: 2
    explanation: "A pooled table with LeadingKeys conditions lets IAM enforce that a tenant's credentials can only touch items whose partition key starts with its ID. A table per tenant (silo) works but adds operational overhead; filtering after reading is not isolation."
---

## What it is

AWS offers a database for each **data model**: relational, key-value, document, wide-column, graph, time series, in-memory. Picking the one that matches your access pattern beats forcing everything into one engine. The basics of RDS, Aurora, DynamoDB and caching are in chapters [20](/chapters/20-aws-database-services-amazon-rds/), [21](/chapters/21-aws-database-services-amazon-aurora/), [23](/chapters/23-aws-database-services-amazon-dynamodb/) and [24](/chapters/24-aws-database-caching-and-migration/); this chapter adds the other engines and the advanced features exams love.

```mermaid
flowchart LR
  REL["🗄️ Relational<br/>RDS, Aurora"]
  KV["🔑 Key-value<br/>DynamoDB"]
  DOC["📄 Document<br/>DocumentDB"]
  WC["🧱 Wide-column<br/>Keyspaces"]
  GR["🕸️ Graph<br/>Neptune"]
  TS["⏱️ Time series<br/>Timestream"]
  MEM["⚡ In-memory<br/>ElastiCache, MemoryDB"]
```

*One data model per engine; the exam gives you the model and expects the service.*

Use a purpose-built database when the data shape (documents, relationships, time points) or the scale (millions of requests per second) is a poor fit for a relational engine.

## Key concepts

### The other engines at a glance

| Service | Model and API | Key facts | Exam keyword |
|---|---|---|---|
| **DocumentDB** | JSON documents, MongoDB-compatible | Instance-based clusters (storage like Aurora) or **elastic clusters** (sharded); **global clusters** add read-only secondary Regions (check the current limit) | "MongoDB workload, managed" |
| **Neptune** | Graph: property graph (Gremlin, openCypher) or RDF (SPARQL) | **Neptune Database** for transactional graph queries; **Neptune Analytics** loads graphs in memory for algorithms and vector search | "social network, fraud rings, knowledge graph, relationships" |
| **Keyspaces** | Wide-column, Apache Cassandra (CQL) | Serverless; on-demand (default) or provisioned capacity with auto scaling; multi-Region replication | "migrate Cassandra, no servers" |
| **Timestream** | Time series | **Timestream for LiveAnalytics is closed to new customers** (since June 2025); AWS points new work to **Timestream for InfluxDB** | "IoT metrics, time series, InfluxDB" |

- Neptune property-graph data is queried with Gremlin or openCypher, RDF data only with SPARQL.
- Older exam material describes Timestream as serverless with memory and magnetic tiers; that is LiveAnalytics. For a new design today, answer Timestream for InfluxDB.

### MemoryDB vs ElastiCache

```mermaid
flowchart LR
  subgraph EC["ElastiCache (cache)"]
    A1["App"] --> C1["⚡ Cache"]
    A1 --> DB1[("🗄️ Real database")]
  end
  subgraph MDB["MemoryDB (primary DB)"]
    A2["App"] --> M2["⚡ In-memory data"]
    M2 --> LOG["📜 Multi-AZ<br/>transaction log"]
  end
```

*ElastiCache speeds up another database; MemoryDB is the database, made durable by a Multi-AZ log.*

| | ElastiCache (Valkey / Redis OSS / Memcached) | MemoryDB (Valkey / Redis OSS) |
|---|---|---|
| Role | Cache in front of a database | Durable primary database |
| Durability | Async replication; recent writes can be lost on failover | Writes committed to a Multi-AZ transactional log |
| Latency | Microsecond reads and writes | Microsecond reads, single-digit ms writes |
| Pick when | Speed up reads, sessions, leaderboards with a source of truth elsewhere | You want Redis data structures without a separate database |

### ElastiCache deep dive

```mermaid
flowchart TB
  subgraph CMD["Cluster mode disabled"]
    P1["Primary"] --> R1["Replica x0-5"]
  end
  subgraph CME["Cluster mode enabled"]
    S1["Shard 1: primary + replicas"]
    S2["Shard 2: primary + replicas"]
    S3["Shard N (up to 500)"]
  end
  CME -. "Global Datastore<br/>(async)" .-> SEC["🌍 Secondary Region<br/>read-only cluster"]
```

*Cluster mode spreads keys over shards to scale writes; Global Datastore copies a cluster to other Regions.*

- **Cluster mode disabled:** one shard, 0 to 5 replicas; scale reads with replicas, scale up the node type for more memory.
- **Cluster mode enabled:** data partitioned across up to 500 shards, each with 0 to 5 replicas; scales writes and memory out. Backups make one `.rdb` file per shard.
- **Multi-AZ with auto failover** needs at least one replica. No replica means a node failure loses that shard's data.
- **Global Datastore** (Valkey/Redis OSS): one primary cluster takes writes, secondary clusters in other Regions serve local reads; promote a secondary for DR.
- **Memcached:** multi-threaded, simple key-value, no replication, no persistence, no Global Datastore. Pick it only for a plain, disposable cache.

### DynamoDB advanced

Streams, DAX, global tables, PITR and on-demand backups are introduced in [chapter 23](/chapters/23-aws-database-services-amazon-dynamodb/). What exams add:

| Feature | Detail to remember |
|---|---|
| **Streams** | Item-level change log; trigger Lambda for audit, replication, or fan-out via EventBridge Pipes |
| **DAX** | Read-through cache for eventually consistent reads; does not help write-heavy or strongly consistent reads |
| **PITR** | Restore to any second in the window (up to 35 days) into a **new table** |
| **Export to S3** | Full or incremental export from the PITR window; needs PITR on, uses **no read capacity**, output in DynamoDB JSON or Ion for Athena/Glue; can target another account or Region |
| **Auto scaling** | Provisioned mode only; target tracking on consumed capacity via Application Auto Scaling. Spiky, unknown traffic → on-demand instead |

### Aurora advanced

[Chapter 21](/chapters/21-aws-database-services-amazon-aurora/) introduced cloning, Backtrack, I/O-Optimized and Global Database. The exam details:

| Feature | What to remember |
|---|---|
| **Cloning** | Copy-on-write; fast, cheap test copy of production. Not a backup. |
| **Backtrack** | Aurora MySQL only, window up to 72 hours, rewinds the **whole cluster** in place, must be enabled at creation (or restore), not with binlog replication |
| **I/O-Optimized** | No per-I/O charge; consider when I/O is a big share (about 25%+) of Aurora spend |
| **Global Database** | Up to 10 secondary Regions; **switchover** (planned, RPO 0) vs **failover** (unplanned, RPO = replication lag); optional **write forwarding** from secondaries |
| **Blue/Green Deployments** | Green copy kept in sync by logical replication; change engine version, schema or parameters there; switchover blocks writes briefly with guardrails |

```mermaid
sequenceDiagram
  participant App as 🖥️ App
  participant Blue as 🔵 Blue (prod)
  participant Green as 🟢 Green (staging)
  Blue->>Green: logical replication
  Note over Green: upgrade engine, test
  App->>Blue: traffic continues
  Note over Blue,Green: Switchover: block writes,<br/>catch up, rename endpoints
  App->>Green: same endpoint, new version
```

*Blue/Green: test the change on a synced copy, then switch with minimal downtime (RDS and Aurora).*

### RDS advanced

| Feature | What to remember |
|---|---|
| **RDS Proxy** | Connection pooling (Lambda), faster failover; clients can use IAM auth while the proxy uses Secrets Manager (see [chapter 20](/chapters/20-aws-database-services-amazon-rds/)) |
| **IAM DB auth** | MySQL, MariaDB, PostgreSQL; a signed token valid **15 minutes** replaces the password; TLS required |
| **Encrypted snapshot sharing** | Cannot share snapshots encrypted with the **default** KMS key, nor make encrypted snapshots public. Copy with a customer managed key, grant the target account on the key, share. Encryption details: [chapter 70](/chapters/70-data-protection-kms-cloudhsm-secrets-and-encryptio/) |
| **Cross-Region read replica** | Async copy in another Region for DR or local reads; promote to standalone |
| **RDS Custom** | Managed RDS **with OS and database access** for apps that need custom agents or settings. **RDS Custom for SQL Server** continues; **RDS Custom for Oracle reaches end of support on March 31, 2027** (move to EC2 or RDS for Oracle) |

### Multi-tenant data isolation

```mermaid
flowchart LR
  subgraph SILO["Silo"]
    T1["Tenant A"] --> D1[("DB A")]
    T2["Tenant B"] --> D2[("DB B")]
  end
  subgraph BRIDGE["Bridge"]
    T3["A, B"] --> D3[("One DB<br/>schema per tenant")]
  end
  subgraph POOL["Pool"]
    T4["A, B, C..."] --> D4[("Shared tables<br/>tenant_id column")]
  end
```

*Isolation goes down and efficiency goes up from silo to pool.*

| Model | Isolation | Cost / ops | Enforce with |
|---|---|---|---|
| **Silo** | Strongest; separate DB or account | Highest; one stack per tenant | Separate credentials, accounts |
| **Bridge** | Medium; schema per tenant | Medium; schema migrations per tenant | DB users per schema |
| **Pool** | Weakest by default | Lowest | **PostgreSQL row-level security** (policy on `tenant_id` from a session variable); DynamoDB **`dynamodb:LeadingKeys`** IAM condition |

- RLS moves the tenant filter from every `WHERE` clause into the database, so a forgotten filter cannot leak data.
- Mix models: pool for small tenants, silo for regulated or very large ones.

### Choosing a database by access pattern

```mermaid
flowchart TD
  A{"Data shape?"} -->|"Tables, joins, transactions"| R{"Scale / features?"}
  R -->|"Standard"| RDS["RDS"]
  R -->|"High performance, global, fast clones"| AUR["Aurora"]
  A -->|"Key lookups at any scale"| DDB["DynamoDB"]
  A -->|"JSON documents, MongoDB API"| DOC["DocumentDB"]
  A -->|"Cassandra / CQL"| KS["Keyspaces"]
  A -->|"Relationships, traversals"| NEP["Neptune"]
  A -->|"Time-stamped metrics"| TS["Timestream for InfluxDB"]
  A -->|"Sub-ms, Redis API"| M{"Source of truth?"}
  M -->|"Elsewhere"| EC["ElastiCache"]
  M -->|"Itself"| MDB["MemoryDB"]
```

*Start from the data model, then refine by scale, API compatibility and durability.*

## X vs Y

| Need | Pick | Not |
|---|---|---|
| Durable Redis-compatible primary DB | MemoryDB | ElastiCache |
| Cross-Region cache reads | ElastiCache Global Datastore | Self-built replication |
| Cross-Region relational DR, RPO seconds | Aurora Global Database | RDS snapshots copied nightly |
| Multi-active writes in several Regions, key-value | DynamoDB global tables | Aurora Global Database (one writer Region) |
| Undo a bad write quickly on Aurora MySQL | Backtrack | Restore from snapshot |
| Test copy of a 10 TB Aurora DB in minutes | Clone | Snapshot restore |
| Analytics on DynamoDB without hurting the table | Export to S3 + Athena | Scan |
| OS access on a managed DB | RDS Custom (SQL Server) | Standard RDS |

Pick **Aurora Global Database** for a relational app that needs fast cross-Region DR with one write Region. Pick **DynamoDB global tables** when every Region must accept writes. Pick **MemoryDB** over ElastiCache whenever losing the in-memory data is unacceptable.

## Job notes

- Prove the access patterns first, then choose the engine. Migrating databases later is expensive.
- Global features (Aurora Global Database, Global Datastore, global tables) bill cross-Region transfer. Check current pricing.
- Test Blue/Green switchover in staging; long-running transactions and replication errors can trigger guardrail timeouts.
- Keep a runbook for Aurora Global Database switchover vs failover; know which loses data.
- For SaaS, record the isolation model per tenant tier and test cross-tenant access in CI.
- If you see Timestream for LiveAnalytics or RDS Custom for Oracle in a design, raise the availability change early.

**Exam traps**

- "MongoDB" → DocumentDB. "Cassandra/CQL" → Keyspaces. "Graph, relationships, fraud ring" → Neptune.
- "Durable in-memory, Redis API, primary DB" → MemoryDB.
- "Scale Redis writes beyond one node" → cluster mode enabled.
- "Analytics on DynamoDB, no RCU impact" → export to S3 (PITR required).
- "Rewind Aurora MySQL minutes" → Backtrack. "Quick test copy" → clone.
- "Major upgrade, minimal downtime" → Blue/Green.
- "Lambda exhausts DB connections" → RDS Proxy. "No passwords in code" → IAM DB auth (or Secrets Manager).
- "Share encrypted snapshot" → re-encrypt with a customer managed key and share the key.
- "Tenant isolation, shared tables" → RLS or LeadingKeys.

## Cheat sheet

- DocumentDB = MongoDB API; elastic clusters for sharding; global clusters for DR.
- Neptune = graph (Gremlin, openCypher, SPARQL); Analytics for in-memory algorithms.
- Keyspaces = serverless Cassandra (CQL). Timestream: use InfluxDB edition for new work.
- MemoryDB = durable primary; ElastiCache = cache. Cluster mode: up to 500 shards, 0-5 replicas each.
- DynamoDB: export to S3 needs PITR, no RCU; auto scaling only in provisioned mode.
- Aurora: clone (copy-on-write), Backtrack (MySQL, 72 h), Global Database (10 secondaries, switchover RPO 0), Blue/Green.
- RDS: Proxy, IAM auth tokens (15 min), share encrypted snapshot via customer managed key, RDS Custom (Oracle ends 2027-03-31).
- Tenancy: silo > bridge > pool in isolation; pool + RLS / LeadingKeys.

## AWS docs

- [Replication across AWS Regions using global datastores](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Redis-Global-Datastore.html)
- [DynamoDB data export to Amazon S3: how it works](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html)
- [Using switchover or failover in Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)
- [Sharing encrypted snapshots for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/share-encrypted-snapshot.html)
- [Amazon Timestream for LiveAnalytics availability change](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html)
