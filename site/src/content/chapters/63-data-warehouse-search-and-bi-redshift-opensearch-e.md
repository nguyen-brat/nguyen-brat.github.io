---
section: 63
title: "Data Warehouse, Search & BI: Redshift, OpenSearch, EMR, Quick"
part: "Beyond the Course: Containers & Data"
kind: concept
status: done
readingTime: 11
lectures: ["Amazon Redshift architecture: leader/compute nodes, RA3, Redshift Serverless", "Loading and tuning Redshift: COPY, distribution and sort keys", "Redshift Spectrum and lakehouse queries", "Concurrency Scaling, data sharing, zero-ETL integrations", "Redshift snapshots and cross-Region copy", "Amazon OpenSearch Service: domains, OpenSearch Serverless, storage tiers", "OpenSearch use cases: log analytics, full-text search, vector search", "Amazon EMR: on EC2, on EKS, Serverless; node types and Spot", "Amazon QuickSight / Amazon Quick: SPICE, dashboards, row-level security", "Athena vs Redshift vs EMR vs OpenSearch"]
quiz:
  - question: "An analytics team runs a few unpredictable Redshift queries a day, sometimes none for days. They want to pay nothing for compute while idle and manage no clusters. What should they use?"
    options:
      - "Amazon Redshift Serverless with a maximum RPU-hours limit"
      - "A provisioned RA3 cluster with Reserved Instances"
      - "A provisioned cluster with Concurrency Scaling turned on"
      - "Amazon EMR on EC2 with Spot task nodes"
    answer: 0
    explanation: "Redshift Serverless bills RPU-hours only while queries run and has no nodes to manage; a usage limit caps spend. Reserved Instances commit you to paying for an always-on cluster, which is waste for sporadic use."
  - question: "A large fact table is joined to a large customer table on customer_id, and queries spend most time redistributing data between nodes. What change helps MOST?"
    options:
      - "Set DISTSTYLE ALL on both large tables"
      - "Add an interleaved sort key on every column"
      - "Load the tables with INSERT statements instead of COPY"
      - "Set DISTSTYLE KEY on customer_id for both tables"
    answer: 3
    explanation: "KEY distribution on the join column places matching rows on the same slice, so the join runs locally. ALL copies the whole table to every node, which is meant for small dimension tables and would multiply storage for big ones."
  - question: "A finance cluster must give the marketing team's separate Redshift warehouse in another account read access to live tables, with no copies and no impact on finance query performance. What should be used?"
    options:
      - "Nightly UNLOAD to S3 and COPY into the marketing warehouse"
      - "Cross-Region snapshot copy"
      - "Concurrency Scaling on the finance cluster"
      - "Redshift data sharing to the marketing account"
    answer: 3
    explanation: "Data sharing exposes live data to consumer warehouses across accounts without copying, and consumer queries use the consumer's compute. UNLOAD/COPY creates stale copies and pipelines to maintain."
  - question: "Application logs must be searchable for 14 days with fast queries, and kept queryable for 1 year at the lowest cost on the same OpenSearch Service domain. What design fits?"
    options:
      - "Keep all data on hot nodes with larger EBS volumes"
      - "Export old indices to DynamoDB"
      - "Use Index State Management to move indices from hot to UltraWarm and then to cold storage"
      - "Create a second domain for each month"
    answer: 2
    explanation: "ISM policies move aging indices to UltraWarm and cold storage, both backed by S3, which cost far less than hot storage while staying queryable. Keeping everything hot is the expensive option the question rules out."
  - question: "A Spark batch job on Amazon EMR on EC2 must finish faster at the LOWEST cost, and losing some capacity mid-job is acceptable. Where should Spot Instances go?"
    options:
      - "Primary node"
      - "Task nodes"
      - "Core nodes"
      - "All nodes including primary"
    answer: 1
    explanation: "Task nodes do not store HDFS data, so losing a Spot task node does not lose data. Core nodes hold HDFS, so a Spot interruption there can lose data or fail the job."
---

## What it is

This chapter covers the **analytics engines** you point at data after it lands: **Redshift** (SQL data warehouse), **OpenSearch** (search and log analytics), **EMR** (big-data frameworks like Spark), and **Quick Sight** (dashboards). Athena and Glue basics are in [chapter 16](/chapters/16-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/); lake formats and ETL in [chapter 64](/chapters/64-data-lakes-etl-and-data-sharing/).

```mermaid
flowchart LR
  SRC["🗄️ OLTP DBs / 📜 logs / 📱 streams"] --> S3["🪣 S3 data lake"]
  SRC -->|zero-ETL| RS["Redshift"]
  SRC --> OS["OpenSearch"]
  S3 --> RS
  S3 --> EMR["EMR (Spark)"]
  S3 --> ATH["Athena"]
  RS --> QS["📊 Quick Sight"]
  ATH --> QS
  OS --> DB["OpenSearch Dashboards"]
```

*Each engine reads from the lake or its own storage; Quick Sight sits on top.*

Use it when you must choose the engine that matches the query: SQL reports, text search, custom Spark processing, or business dashboards.

## Key concepts

### Redshift architecture

```mermaid
flowchart TD
  C["👤 BI tool / SQL client"] --> L["Leader node: parse, plan, aggregate"]
  L --> N1["Compute node: slices"]
  L --> N2["Compute node: slices"]
  N1 --> RMS["Redshift Managed Storage (SSD cache + S3)"]
  N2 --> RMS
```

*The leader plans; compute nodes run in parallel (MPP) over managed storage.*

| Option | Compute | Storage | Billing | Pick when |
|---|---|---|---|---|
| **Provisioned RA3** | Fixed node count | Managed storage, scales separately | Per node-hour (Reserved Instances available) | Steady 24/7 load |
| **Provisioned RG** (new, Graviton, 2026) | Fixed node count | Managed storage | Per node-hour; AWS quotes lower price per vCPU than RA3 | New provisioned clusters; built-in data lake engine |
| **Redshift Serverless** | RPUs scale automatically | Managed storage | RPU-hours per second, only while queries run, plus storage | Spiky, unpredictable or new workloads |

- **Serverless:** a *namespace* holds data and users; a *workgroup* holds compute and network settings. Base capacity defaults to 128 RPUs (range 4 to 512). Set a **maximum RPU-hours** limit per day/week/month to cap cost.
- DC2/DS2 are older node types; RA3 or RG is the recommended path. Redshift stops supporting Python UDFs after June 30, 2026.

### Loading and tuning

- **COPY** from S3 is the fast way to load: it reads many files in parallel. Split data into files of similar size (1 MB to 1 GB compressed) and make the file count a multiple of the cluster's slices. Avoid row-by-row `INSERT`.
- `UNLOAD` writes query results back to S3.

| Distribution style | What happens | Use for |
|---|---|---|
| **AUTO** (default) | Redshift picks and changes the style as the table grows | Most tables |
| **KEY** | Rows with the same key value go to the same slice | Large tables joined on that column |
| **ALL** | Full copy on every node | Small, slowly changing dimension tables |
| **EVEN** | Round-robin | Tables not joined, no clear key |

- **Sort keys** order data on disk so Redshift skips blocks (zone maps). **Compound** sort keys fit most workloads (filter on leading columns, e.g. date). **Interleaved** gives equal weight to several columns but costs more to maintain.
- Automatic table optimization can choose sort and distribution keys for you.

### Spectrum and lakehouse queries

- **Redshift Spectrum** queries files in S3 through an **external schema** (Glue Data Catalog, Lake Formation or Hive metastore) and joins them with local tables. You pay per TB scanned, like Athena.
- On RA3 the S3 data must be in the **same Region** as the cluster. **RG** runs an integrated data lake engine on the cluster itself (no separate Spectrum fleet or per-TB charge) and can query S3 in other Regions.
- Pattern: hot, recent data in Redshift tables; years of history in S3 as Parquet/Iceberg, queried with the same SQL.

### Concurrency Scaling, data sharing, zero-ETL

```mermaid
flowchart LR
  subgraph P["Producer warehouse (ETL)"]
    T["Tables"]
  end
  T -->|"datashare, live, no copy"| C1["Consumer: BI warehouse"]
  T -->|"cross-account / Region"| C2["Consumer: other team"]
  AUR["Aurora / RDS / DynamoDB / SaaS"] -->|zero-ETL replication| P
  Q["Query burst"] --> CS["Concurrency Scaling clusters"]
  CS -.-> P
```

*Zero-ETL fills the warehouse, data sharing spreads it, Concurrency Scaling absorbs bursts.*

| Feature | What it does | Notes |
|---|---|---|
| **Concurrency Scaling** | Adds temporary cluster capacity when many queries queue | Up to 1 hour of free credits per cluster per day; then billed per second |
| **Data sharing** | Consumers query the producer's live data without copying | Consumers use their own compute; works across accounts and Regions; needs managed storage (RA3/RG) or Serverless |
| **Zero-ETL integrations** | AWS replicates source data into Redshift continuously | Sources include Aurora MySQL/PostgreSQL, RDS for MySQL/PostgreSQL/Oracle, DynamoDB, some SaaS apps |

### Snapshots and cross-Region copy

- **Automated snapshots** are incremental and expire after the retention period; **manual snapshots** are kept until you delete them (or for a set 1 to 3,653 days).
- **Cross-Region snapshot copy** sends snapshots to a second Region for DR. For a KMS-encrypted cluster, create a **snapshot copy grant** in the destination Region so Redshift can encrypt there (the console does this for you).
- Restore = new cluster from a snapshot; you can also restore single tables.

### Amazon OpenSearch Service

| Mode | You manage | Pick when |
|---|---|---|
| **Managed domain** | Instance types, node count, storage tiers, versions | Large steady log or search clusters, full control |
| **OpenSearch Serverless** | Only *collections*; capacity scales in OCUs | Spiky or unknown load, no cluster tuning |

```mermaid
stateDiagram-v2
  [*] --> Hot: new index (fast, EBS)
  Hot --> UltraWarm: ISM after N days (S3-backed, read-only)
  UltraWarm --> Cold: detach (S3, no compute)
  Cold --> UltraWarm: attach to query
  Cold --> [*]: delete
```

*Index State Management moves log indices to cheaper S3-backed tiers as they age.*

- **Domains:** use 3 AZs and 3 dedicated master (cluster manager) nodes. **Multi-AZ with Standby** keeps one AZ's capacity idle as standby for higher availability.
- **Serverless collection types:** *time series* (logs), *search* (full text), *vector search* (embeddings). The type is fixed at creation.

### OpenSearch use cases

- **Log analytics:** CloudWatch Logs subscription, Firehose, or **OpenSearch Ingestion** pipelines feed indices; OpenSearch Dashboards visualize them.
- **Full-text search:** product catalogs, document search, autocomplete, relevance scoring. DynamoDB or RDS are the source of truth; OpenSearch is the search index.
- **Vector search:** k-NN on embeddings for semantic search and RAG. It is a common vector store for Bedrock Knowledge Bases ([chapter 51](/chapters/51-lab-16-build-rag-system-with-amazon-bedrock/)).

### Amazon EMR

| Deployment | What you get | Pick when |
|---|---|---|
| **EMR on EC2** | Clusters you size: Spark, Hive, Trino, HBase, Flink, Hadoop | Long-running clusters, many frameworks, custom setups |
| **EMR on EKS** | Spark jobs as pods on your EKS cluster (virtual cluster per namespace) | You already run EKS and want to share capacity |
| **EMR Serverless** | Submit Spark/Hive jobs; capacity scales automatically | Least ops for batch jobs |

```mermaid
flowchart LR
  PR["Primary node (On-Demand)"] --> CO["Core nodes: HDFS + tasks (On-Demand)"]
  PR --> TA["Task nodes: compute only (Spot)"]
```

*Put Spot on task nodes: they hold no HDFS data.*

- Use **S3 (EMRFS)** as storage instead of HDFS so clusters can be **transient**: start, run the job, terminate.
- Instance fleets mix several instance types and Spot/On-Demand; managed scaling resizes clusters.

### Quick Sight (formerly Amazon QuickSight)

- AWS renamed QuickSight to **Quick Sight**, the BI part of **Amazon Quick** (docs also say "AWS Quick"). The SAA-C03 guide lists "Amazon Quick"; older questions say QuickSight. Same service.
- **SPICE** is the in-memory engine: import data for fast dashboards instead of querying the source live. Capacity is bought **per Region**.
- **Row-level security** (Enterprise edition): a rules dataset maps users or groups to the rows they can see; tag-based rules secure embedded dashboards for anonymous users. Column-level security also exists.
- Sources: Redshift, Athena, RDS/Aurora, S3, on-prem databases, SaaS. Pay per user; check the pricing page.

## X vs Y

| | Athena | Redshift | EMR | OpenSearch |
|---|---|---|---|---|
| Best for | Ad hoc SQL on S3 | Repeated complex SQL, BI, joins at scale | Custom Spark/Hadoop processing, ML prep | Text search, logs, vectors |
| Storage | S3 only | Managed storage (+ S3 via Spectrum) | S3 or HDFS | Indices (EBS, UltraWarm/cold on S3) |
| Servers | None | Provisioned or Serverless | Clusters, EKS, or Serverless | Domain or Serverless |
| Billing | Per TB scanned | Node-hours or RPU-hours | Instance-hours + EMR fee | Instance-hours or OCU-hours |
| Exam keyword | "ad hoc", "serverless SQL on S3" | "data warehouse", "complex joins", "BI dashboards" | "Hadoop/Spark", "migrate on-prem big data" | "search", "log analytics", "k-NN" |

Pick **Athena** for occasional SQL on S3 with no infrastructure. Pick **Redshift** for a warehouse that many BI users hit all day. Pick **EMR** when you need Spark/Hadoop code or are lifting an on-prem Hadoop cluster. Pick **OpenSearch** for search relevance, log exploration and vector search.

## Job notes

- Redshift: start with Serverless and a usage limit; move steady workloads to provisioned RG/RA3 with Reserved Instances once usage is known.
- Keep distribution and sort keys on AUTO unless a slow join proves otherwise; check `SVV_ALTER_TABLE_RECOMMENDATIONS`.
- Enable cross-Region snapshot copy on production warehouses; test a restore.
- OpenSearch: size shards sensibly, use ISM from day one, put domains in a VPC, turn on fine-grained access control.
- EMR: prefer transient clusters or EMR Serverless; idle EMR clusters are a classic cost leak.
- Quick Sight: SPICE refresh schedules decide how fresh dashboards are; RLS before sharing with readers.

### Exam traps

- "Petabyte data warehouse, complex SQL, BI" → **Redshift**. "Occasional queries, pay only when used" → **Redshift Serverless** or **Athena**.
- "Query S3 data from Redshift without loading" → **Spectrum** (same Region on RA3).
- "Many concurrent BI users at peak" → **Concurrency Scaling**.
- "Share live data between warehouses/accounts, no copies" → **data sharing**.
- "Analytics on Aurora/DynamoDB without building ETL" → **zero-ETL integration**.
- "Redshift DR in another Region" → **cross-Region snapshot copy** (+ snapshot copy grant for KMS).
- "Full-text search", "log analytics", "k-NN" → **OpenSearch**; "old logs cheaper but searchable" → **UltraWarm / cold**.
- "Spark/Hadoop", "cheapest" → **EMR with Spot task nodes** or **EMR Serverless**.
- "Dashboards for business users", "each user sees only their region's rows" → **Quick Sight + RLS**.

## Cheat sheet

- Redshift = leader + compute nodes (MPP). RA3/RG separate compute and managed storage. Serverless = RPUs, pay per second while querying.
- Load with COPY from many equal files; DISTSTYLE AUTO/KEY/ALL/EVEN; compound sort key on filter columns.
- Spectrum = S3 external tables; RG has a built-in data lake engine.
- Concurrency Scaling (1 free hour/day/cluster), data sharing (live, cross-account/Region), zero-ETL (Aurora, RDS, DynamoDB, SaaS).
- Snapshots: automated + manual; cross-Region copy needs a snapshot copy grant for KMS.
- OpenSearch: domain or Serverless; hot → UltraWarm → cold via ISM; logs, search, vectors.
- EMR: on EC2 / on EKS / Serverless; primary, core (HDFS), task (Spot).
- QuickSight → Quick Sight in Amazon Quick; SPICE per Region; RLS in Enterprise edition.

## AWS docs

- [Amazon Redshift provisioned clusters](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-clusters.html)
- [Compute capacity for Amazon Redshift Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html)
- [Distribution styles](https://docs.aws.amazon.com/redshift/latest/dg/c_choosing_dist_sort.html)
- [What is Amazon OpenSearch Serverless?](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- [Understand node types in Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-master-core-task-nodes.html)
