---
section: 64
title: "Data Lakes, ETL & Data Sharing"
part: "Beyond the Course: Containers & Data"
kind: concept
status: done
readingTime: 10
lectures: ["AWS Glue: Data Catalog, crawlers, ETL jobs, job bookmarks", "Glue DataBrew and Glue Data Quality", "Athena advanced: partitioning, columnar formats, workgroups, federated query", "Open table formats: Apache Iceberg and Amazon S3 Tables", "Lake Formation advanced: LF-Tags (TBAC), cross-account sharing", "AWS Clean Rooms", "AWS Data Exchange", "Amazon AppFlow", "AWS Data Pipeline (legacy) and its replacements", "Data lake vs lakehouse vs data warehouse", "Designing batch vs real-time analytics pipelines"]
quiz:
  - question: "A nightly Glue Spark job reads new CSV files from an S3 prefix, but every run reprocesses all files since the first day and creates duplicates. What is the LEAST operational overhead fix?"
    options:
      - "Enable Glue job bookmarks for the job."
      - "Write a Lambda function that moves processed files to an archive prefix."
      - "Run a Glue crawler before each job run."
      - "Switch the job to a Python shell job."
    answer: 0
    explanation: "Job bookmarks store state from earlier runs so the job only reads new data. A Lambda that moves files also works but is custom code to maintain; a crawler only updates the catalog and does not stop reprocessing."
  - question: "Analysts query a large S3 table partitioned by year/month/day/hour. Query planning is slow because the catalog holds hundreds of thousands of partitions, and new partitions must be added every hour. What should you do?"
    options:
      - "Enable Athena partition projection on the table."
      - "Run MSCK REPAIR TABLE every hour."
      - "Convert the data to CSV."
      - "Create one Athena workgroup per analyst."
    answer: 0
    explanation: "Partition projection computes partition values from table properties, so Athena skips the catalog lookup and no partitions need to be added. MSCK REPAIR keeps adding catalog entries, which is the slow part."
  - question: "A central data team must grant 40 consumer accounts read access to every table and column tagged domain=sales, including tables created later. Which approach is MOST scalable?"
    options:
      - "S3 bucket policies per consumer account."
      - "Lake Formation named-resource grants for each table."
      - "Copy the tables into each consumer account with Glue jobs."
      - "Lake Formation LF-Tag based access control with cross-account grants on the tag expression."
    answer: 3
    explanation: "LF-TBAC grants permissions on tag expressions, so new tables tagged domain=sales are covered automatically. Named-resource grants must be repeated for every new table, and bucket policies cannot control columns."
  - question: "A retailer and an advertiser want to measure campaign overlap on their customer lists. Neither may see the other's raw rows, and results must only show aggregates over a minimum group size. Which service fits?"
    options:
      - "AWS Data Exchange"
      - "Lake Formation cross-account sharing"
      - "AWS Clean Rooms with an aggregation analysis rule"
      - "Amazon AppFlow"
    answer: 2
    explanation: "Clean Rooms lets parties run joint queries without copying raw data, and the aggregation analysis rule enforces minimum aggregation thresholds on output. Lake Formation sharing would expose the raw rows to the other account."
  - question: "A company is building a new scheduled ETL pipeline that runs Glue jobs, an EMR step and a Lambda function in order, with retries. They first looked at AWS Data Pipeline. What should they use?"
    options:
      - "AWS Data Pipeline, because it was built for this."
      - "AWS Step Functions (or Glue workflows / Amazon MWAA)."
      - "Amazon AppFlow."
      - "AWS Data Exchange."
    answer: 1
    explanation: "Data Pipeline is no longer available to new customers, and AWS points to Step Functions, Glue and MWAA as replacements. AppFlow moves SaaS data; it does not orchestrate EMR or Glue steps."
---

## What it is

A **data lake** keeps all raw data cheaply in S3 and lets many engines read it. Around it sit tools that **catalog** it (Glue), **clean** it (Glue ETL, DataBrew), **query** it (Athena), **govern** it (Lake Formation) and **share** it (Lake Formation, Clean Rooms, Data Exchange). The basic lab is in [chapter 16](/chapters/16-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/); this chapter adds what the exams ask beyond it.

```mermaid
flowchart LR
  SRC["📥 Sources<br/>(apps, SaaS, DBs)"] --> ING["AppFlow / DMS / Firehose"]
  ING --> RAW["🪣 S3 raw"]
  RAW --> ETL["⚙️ Glue ETL / DataBrew"]
  ETL --> CUR["🪣 S3 curated<br/>(Parquet / Iceberg)"]
  CAT["📚 Glue Data Catalog"] -.-> CUR
  LF["🔒 Lake Formation"] -.-> CAT
  CUR --> ATH["🔎 Athena"]
  CUR --> RS["🏢 Redshift / EMR"]
  CUR --> SHARE["🤝 Clean Rooms / Data Exchange"]
```

*The lake: land raw data, transform it into columnar tables, catalog and govern it, then query or share it.*

Use it when many teams and tools need the same data, in many formats, at low storage cost.

## Key concepts

### AWS Glue: catalog, crawlers, ETL jobs, bookmarks

| Piece | What it does | Exam hook |
|---|---|---|
| **Data Catalog** | Central metadata store (databases, tables, schemas, partitions) | Shared by Athena, EMR, Redshift Spectrum, Lake Formation |
| **Crawler** | Scans a store, infers schema, creates or updates tables | "Discover schema automatically" |
| **ETL job** | Serverless Spark (batch or streaming) or Python shell | "Serverless ETL, no cluster" |
| **Job bookmark** | Saves state from the last run, so the next run reads only new data | "Process only new files / avoid duplicates" |
| **Triggers / workflows** | Run jobs and crawlers on a schedule, on demand, or after another job | Simple ETL chains inside Glue |

- Bookmarks work for JDBC sources and several S3 formats (JSON, CSV, Avro, XML, Parquet, ORC on Glue 1.0+).
- Crawlers cost money each run. If the layout is known, define tables once and use partition projection instead.

### Glue DataBrew and Glue Data Quality

| | **Glue DataBrew** | **Glue Data Quality** |
|---|---|---|
| Who | Analysts, data scientists | Data engineers |
| How | Visual, no code; 250+ built-in transforms, saved as a **recipe** | Rules in **DQDL** (Data Quality Definition Language) |
| Does | Clean, normalize, profile data | Recommend rules, evaluate tables or ETL steps, alert on failures |
| Keyword | "no-code data preparation" | "validate completeness / uniqueness in the pipeline" |

```text
Rules = [ IsComplete "order_id", Uniqueness "order_id" > 0.99, ColumnValues "amount" > 0 ]
```

### Athena advanced

```mermaid
flowchart TD
  Q["SQL query"] --> P{"Partition filter<br/>in WHERE?"}
  P -->|yes| PR["Read only matching<br/>S3 prefixes"]
  P -->|no| ALL["Scan every prefix 💸"]
  PR --> C{"Columnar format?<br/>(Parquet / ORC)"}
  C -->|yes| COL["Read only needed columns"]
  C -->|no| ROW["Read whole rows 💸"]
```

*Athena bills by data scanned: partitions cut rows, columnar formats cut columns.*

- **Partitioning:** store data as `s3://bucket/sales/year=2026/month=12/` and filter on those columns. **Partition projection** lets Athena compute partition values from table properties instead of looking them up in the catalog, so there is nothing to add or repair as new partitions land.
- **Columnar + compression:** Parquet or ORC with compression is the default answer to "reduce Athena cost". Avoid many tiny files; compact them.
- **Workgroups:** separate users or apps, each with its own result location, encryption setting and **data usage controls** (a per-query bytes-scanned cutoff and per-workgroup limits that alarm via SNS).
- **Federated query:** data source connectors run as **Lambda functions** in your account, so Athena can join S3 with DynamoDB, CloudWatch Logs, DocumentDB, Neptune, OpenSearch and others in one SQL statement.

### Open table formats: Apache Iceberg and S3 Tables

Plain Parquet files cannot be updated row by row. **Apache Iceberg** adds a metadata layer on top of files, so engines get **ACID transactions**, `UPDATE`/`DELETE`/`MERGE INTO`, schema evolution and **time travel** (query an older snapshot).

```mermaid
flowchart LR
  subgraph SELF["Self-managed Iceberg"]
    B1["🪣 General purpose bucket"] --> M1["You or Glue table optimizer:<br/>compaction, snapshot expiry"]
  end
  subgraph S3T["Amazon S3 Tables"]
    B2["🗂️ Table bucket<br/>namespaces, tables"] --> M2["S3 runs compaction,<br/>snapshot expiry, cleanup"]
  end
  M1 --> E["Athena, EMR, Redshift,<br/>Glue, Firehose"]
  M2 --> E
```

*S3 Tables is a bucket type made for Iceberg; AWS runs table maintenance for you.*

- **S3 Tables** uses a **table bucket** with namespaces and tables. After you enable the integration with AWS analytics services, each table bucket shows up in the Glue Data Catalog under `s3tablescatalog`, and Athena queries it like any catalog.
- Compaction (merging small files) keeps queries fast; S3 Tables does it automatically, while self-managed Iceberg needs the Glue optimizer or your own jobs.
- Exam keyword: "transactional data lake", "row-level updates/deletes for GDPR", "time travel" → Iceberg; "least maintenance for Iceberg" → S3 Tables.

### Lake Formation advanced: LF-Tags and cross-account sharing

Chapter 16 showed grants on named tables and row-level filters. At scale you use **LF-Tags** (tag-based access control, LF-TBAC).

```mermaid
sequenceDiagram
  participant P as 🏭 Producer account (LF admin)
  participant R as 🔗 AWS RAM
  participant C as 🧑‍💻 Consumer account
  P->>P: Create LF-Tag domain=sales, attach to DB/tables/columns
  P->>R: Grant SELECT on expression domain=sales to consumer
  R-->>C: Resource share invitation
  C->>C: Accept, create resource link
  C->>C: Query with Athena (LF enforces columns/rows)
```

*Cross-account sharing with LF-Tags: one grant on a tag expression covers current and future tagged tables.*

- LF-Tags are not IAM tags; they attach only to catalog databases, tables and columns, and a database tag is inherited by its tables and columns.
- Grants can go to an external account, an AWS Organizations unit or organization, or a specific IAM principal in another account. Sharing uses AWS RAM under the hood.
- The consumer creates a **resource link** to see the shared table in its own catalog. This is the core of a **data mesh**: producers own data, a central account governs it.

### Sharing beyond your organization

| Service | Problem it solves | Key idea |
|---|---|---|
| **AWS Clean Rooms** | Two or more companies analyze combined data without exposing raw rows | A **collaboration**; each member sets an **analysis rule** on its tables: aggregation, list, or custom (approved queries). Data is not copied out of members' accounts. Also supports Spark SQL, PySpark and Clean Rooms ML. |
| **AWS Data Exchange** | Find, subscribe to, or sell third-party data | Products deliver files, APIs, Redshift data shares, S3 data access, or Lake Formation data permissions (preview). Billing and entitlement handled by AWS. |
| **Amazon AppFlow** | Move data between SaaS apps (Salesforce, ServiceNow and more) and AWS | Managed flows run on demand, on a schedule or on events (for some sources), with filtering, mapping and masking; encrypted with KMS. |

### AWS Data Pipeline (legacy) and replacements

**AWS Data Pipeline is no longer available to new customers** (existing users can keep it; it is in maintenance mode). Old exam questions may still name it; for new designs pick:

| Need | Use instead |
|---|---|
| Spark ETL on a schedule | **Glue jobs + triggers/workflows** |
| Orchestrate many AWS services with retries | **Step Functions** (see [chapter 66](/chapters/66-workflows-and-application-integration-deep-dive/)) |
| Teams already writing Airflow DAGs | **Amazon MWAA** (Managed Workflows for Apache Airflow) |

### Data lake vs lakehouse vs data warehouse

| | Data lake | Lakehouse | Data warehouse |
|---|---|---|---|
| Storage | Files in S3, any format | Open tables (Iceberg) on S3 | Engine-managed storage |
| Schema | On read | On read, enforced by table format | On write |
| Updates | Rewrite files | ACID row updates | ACID row updates |
| Typical AWS | S3 + Glue + Athena | S3 Tables / Iceberg + Athena, EMR, Redshift | Redshift ([chapter 63](/chapters/63-data-warehouse-search-and-bi-redshift-opensearch-e/)) |
| Best for | Cheap raw storage, ML, exploration | One copy serving SQL, BI and ML | Fast, complex BI on structured data |

### Batch vs real-time pipelines

```mermaid
flowchart LR
  subgraph BATCH["Batch (minutes to hours)"]
    A1["🪣 S3 / DB export"] --> A2["⚙️ Glue job<br/>(scheduled)"] --> A3["🪣 Parquet / Iceberg"] --> A4["🔎 Athena / Redshift"]
  end
  subgraph RT["Real-time (seconds)"]
    B1["📡 Kinesis / MSK"] --> B2["Flink or Glue streaming"] --> B3["Firehose → S3 / OpenSearch"] --> B4["📊 Dashboards, alerts"]
  end
```

*Batch is simpler and cheaper; real-time costs more but answers in seconds.*

- Choose by the latency the business needs, not by fashion. "Daily report" means batch; "detect fraud within seconds" means streaming.
- Many systems use both: stream into S3 for the lake, and also to a real-time consumer. Streaming services are covered in [chapter 62](/chapters/62-real-time-streaming-kinesis-firehose-flink-and-msk/).

## X vs Y

| Requirement | Pick |
|---|---|
| Infer schema of new S3 data | Glue crawler |
| Process only new data each run | Glue job bookmarks |
| Analysts clean data visually | Glue DataBrew |
| Rule-based checks in ETL | Glue Data Quality |
| Cut Athena cost | Parquet/ORC + partitions + compaction |
| Many partitions, slow planning | Athena partition projection |
| Cap scans per team | Athena workgroup data usage controls |
| SQL across S3 + DynamoDB + others | Athena federated query |
| Row updates, time travel in the lake | Iceberg (S3 Tables for managed maintenance) |
| Govern hundreds of tables across accounts | Lake Formation LF-Tags |
| Joint analysis, no raw data exposure | Clean Rooms |
| Buy or sell third-party datasets | Data Exchange |
| SaaS to S3 without code | AppFlow |

Pick **Lake Formation sharing** when partners are your own accounts and may see the rows. Pick **Clean Rooms** when the other party must never see your rows. Pick **Data Exchange** when the data is a product with subscriptions.

## Job notes

- Store curated data as Parquet or Iceberg, partitioned by the columns people filter on (usually date). Watch for the small-files problem after streaming ingestion.
- Put each team in an Athena workgroup with a per-query scan limit; it stops one bad query from costing a fortune.
- When you turn on Lake Formation, revoke the default `IAMAllowedPrincipals` permissions, or IAM alone still grants access.
- Glue cost traps: crawlers on huge prefixes every hour, and oversized job capacity. Check current pricing.
- Clean Rooms collaborations and Data Exchange subscriptions have their own billing; review them before a proof of concept.

**Exam traps**

- "Avoid reprocessing" → job bookmarks. "Schema discovery" → crawler.
- "No-code data preparation" → DataBrew, not Glue Studio or EMR.
- "Reduce Athena cost / improve performance" → columnar + compressed + partitioned.
- "Thousands of partitions, avoid MSCK REPAIR" → partition projection.
- "ACID / upserts / time travel on S3" → Iceberg; "managed Iceberg" → S3 Tables.
- "Scale permissions / data mesh / many accounts" → LF-Tags + RAM.
- "Partners, no raw data shared" → Clean Rooms. "Third-party data subscription" → Data Exchange.
- "Salesforce to S3" → AppFlow. "Data Pipeline" in a new design → usually the wrong answer.

## Cheat sheet

- Glue: Catalog (metadata), crawler (schema), job (serverless Spark/Python), bookmark (incremental), workflow (chain).
- DataBrew = visual recipes; Data Quality = DQDL rules.
- Athena: partitions + Parquet/ORC; partition projection; workgroups with scan limits; federated query via Lambda connectors.
- Iceberg = ACID, MERGE, time travel; S3 Tables = table buckets with automatic compaction.
- Lake Formation: LF-Tags inherit DB → table → column; cross-account via RAM + resource links.
- Clean Rooms: aggregation / list / custom analysis rules. Data Exchange: third-party data products. AppFlow: SaaS ↔ AWS.
- Data Pipeline: closed to new customers → Step Functions, Glue, MWAA.
- Lake (cheap, any format) vs lakehouse (open tables) vs warehouse (Redshift).

## AWS docs

- [Tracking processed data using job bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)
- [Use partition projection with Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html)
- [Lake Formation: data sharing using tag-based access control](https://docs.aws.amazon.com/lake-formation/latest/dg/cross-account-TBAC.html)
- [Analysis rules in AWS Clean Rooms](https://docs.aws.amazon.com/clean-rooms/latest/userguide/analysis-rules.html)
- [Migrating workloads from AWS Data Pipeline](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/migration.html)
