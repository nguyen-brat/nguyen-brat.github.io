---
section: 78
title: "Migration & Modernization"
part: "Beyond the Course: Migration, Cost, Resilience & AI"
kind: concept
status: done
readingTime: 10
lectures: ["The 7 Rs migration strategies", "Migration phases: assess, mobilize, migrate and modernize", "Migration Hub, Migration Evaluator, Application Discovery Service", "AWS Transform MGN (Application Migration Service)", "AWS Transform", "DMS advanced: full load + CDC, SCT, DMS Schema Conversion", "Large data transfer: Snowball Edge, Data Transfer Terminal, DataSync, Transfer Family, Direct Connect", "VMware Cloud on AWS", "Modernization paths and the strangler fig pattern", "Wave planning and migration landing zone"]
quiz:
  - question: "A company must move 400 Linux and Windows servers from its data center to EC2 within three months, with minimal downtime and no code changes. Which approach has the LEAST operational overhead?"
    options:
      - "Rehost with AWS Transform MGN using continuous replication, test launches, then cutover"
      - "Refactor each application into containers before moving"
      - "Export VM images and import them one by one"
      - "Use AWS DMS for every server"
    answer: 0
    explanation: "AWS Transform MGN (previously AWS Application Migration Service) replicates whole servers continuously and launches test and cutover instances on EC2, so downtime is a short cutover. DMS moves databases, not whole servers."
  - question: "An Oracle database must move to Aurora PostgreSQL while the application keeps writing to the source until a short cutover window. What should the team use?"
    options:
      - "DMS full load only, then stop the application for the whole copy"
      - "AWS DataSync to copy the database files"
      - "AWS Transform MGN to replicate the database server"
      - "DMS Schema Conversion (or AWS SCT) for the schema, then a DMS full load plus CDC task"
    answer: 3
    explanation: "Different engines need schema and code conversion first; then full load plus CDC copies existing data and keeps replaying changes until cutover. MGN would rehost the Oracle server as-is, not change the engine."
  - question: "A new AWS customer needs to move 500 TB from a site with a slow internet link. Snowball Edge devices are not offered to them. What should they consider?"
    options:
      - "S3 Transfer Acceleration over the existing link"
      - "AWS Transfer Family SFTP endpoint"
      - "AWS Data Transfer Terminal, bringing their own storage devices to an AWS facility, or a partner offline-transfer service"
      - "A Snowmobile order"
    answer: 2
    explanation: "Snowball Edge is no longer available to new customers; AWS points to Data Transfer Terminal for physical transfers, DataSync for online ones, and partner solutions. Transfer Acceleration and Transfer Family still depend on the slow link."
  - question: "Leadership wants a data-driven business case comparing current on-premises costs with projected AWS costs before approving a migration. Which service fits?"
    options:
      - "AWS Transform MGN"
      - "AWS DMS"
      - "Migration Evaluator"
      - "AWS DataSync"
    answer: 2
    explanation: "Migration Evaluator (formerly TSO Logic) builds a business case from measured on-premises usage and projects AWS costs. MGN performs the rehost; it does not build a business case."
  - question: "A team wants to replace a monolith feature by feature, with no big-bang cutover, while users keep one URL. Which pattern fits?"
    options:
      - "Rehost the monolith and stop"
      - "Strangler fig: a routing layer sends migrated paths to new services and the rest to the monolith"
      - "Repurchase a SaaS product"
      - "Blue/green deployment of the whole monolith"
    answer: 1
    explanation: "The strangler fig pattern migrates a monolith incrementally behind a proxy or router, so risk stays small. Blue/green swaps the whole application at once, which is the big-bang cutover they want to avoid."
---

## What it is

A migration moves existing workloads to AWS; modernization changes them to use cloud-native services. AWS runs large migrations in three phases and picks a strategy (one of the **7 Rs**) per application. The tooling changed a lot in 2025-2026: **AWS Transform** is now the main entry point, and **AWS Transform MGN** is the new name of AWS Application Migration Service.

```mermaid
flowchart LR
  A["1 Assess: discover, business case"] --> M["2 Mobilize: landing zone, wave plan, pilot"]
  M --> MM["3 Migrate and modernize: waves, cutover, optimize"]
  A -.- T1["Migration Evaluator, AWS Transform assessment"]
  M -.- T2["Control Tower, AWS Transform landing zone"]
  MM -.- T3["Transform MGN, DMS, DataSync"]
```
*Three phases; each has its own tools.*

Use this chapter when a question says "data center exit", "business case", "lift and shift", "minimal downtime" or "modernize a monolith".

## Key concepts

### The 7 Rs

| Strategy | What you do | Typical tool | Example |
|---|---|---|---|
| Retire | Switch it off | None | Unused reporting app |
| Retain | Keep on premises for now | None | Mainframe with a 2-year contract |
| Rehost | Lift and shift to EC2, no changes | AWS Transform MGN | Windows app servers |
| Relocate | Move a hypervisor-level platform as-is | Amazon EVS (VMware), VMware Cloud on AWS | vSphere cluster |
| Repurchase | Replace with SaaS | Marketplace | On-prem CRM to a SaaS CRM |
| Replatform | Small changes to use managed services | RDS, Elastic Beanstalk, DMS | Self-managed MySQL to RDS |
| Refactor / re-architect | Rebuild cloud-native | Lambda, ECS/EKS, DynamoDB | Monolith to microservices |

```mermaid
flowchart TD
  Q1{"Still needed?"} -->|"No"| RET["Retire"]
  Q1 -->|"Yes"| Q2{"Can it move now?"}
  Q2 -->|"No"| RTN["Retain"]
  Q2 -->|"Yes"| Q3{"SaaS replacement exists?"}
  Q3 -->|"Yes"| RP["Repurchase"]
  Q3 -->|"No"| Q4{"Change code or platform?"}
  Q4 -->|"No change, VMware"| RL["Relocate"]
  Q4 -->|"No change"| RH["Rehost"]
  Q4 -->|"Small change"| PL["Replatform"]
  Q4 -->|"Rebuild"| RF["Refactor"]
```
*Decide per application, not per data center.*

- AWS guidance for large migrations: prefer rehost, replatform, relocate and retire; modernize **after** the move. Refactor during a large migration is the hardest to manage.

### Migration phases

| Phase | Goal | Outputs |
|---|---|---|
| Assess | Know what you have and why to move | Inventory, business case, readiness assessment, 7R per app |
| Mobilize | Get ready to move at scale | Landing zone, operating model, cloud center of excellence, wave plan, pilot migrations |
| Migrate and modernize | Move and improve each app | Migrated waves, validated cutovers, then optimisation |

### Migration Hub, Migration Evaluator, Application Discovery Service

| Service | What it does | Status (Dec 2026) |
|---|---|---|
| AWS Migration Hub | One place to track migrations, strategy and EC2 recommendations | Closed to new customers since 7 Nov 2025; retires 31 Mar 2027. Use AWS Transform |
| AWS Application Discovery Service | Collects server inventory, utilization and network dependencies | Retires with Migration Hub on 31 Mar 2027 |
| Migration Evaluator (formerly TSO Logic) | Free business case: measured on-prem usage to projected AWS cost, license options | Available |

ADS collection methods, still asked on exams:

| | Agentless Collector | Discovery Agent |
|---|---|---|
| Install | One VM per vCenter | On each server |
| Servers | VMware VMs | VMware VMs and physical servers |
| Running processes | No | Yes |
| Collection interval | About 60 minutes | About 15 seconds |
| Database inventory | Yes (Oracle, SQL Server, MySQL, PostgreSQL) | No |

The older Discovery Connector stopped working on 17 Nov 2025.

### AWS Transform MGN (previously AWS Application Migration Service)

```mermaid
sequenceDiagram
  participant S as 🖥️ Source server (agent)
  participant R as Replication servers (staging subnet)
  participant M as Transform MGN
  participant E as EC2 in target subnet
  S->>R: continuous block-level replication (TCP 1500)
  M->>E: launch test instance
  Note over E: test, then mark ready for cutover
  M->>E: launch cutover instance
  M->>R: finalize cutover: replication stops
```
*Replicate continuously, test as often as you like, cut over in minutes.*

- Install the replication agent on each source server; lightweight replication servers in a staging subnet receive the data.
- A **replication template** sets replication server type, storage and security groups; an **EC2 launch template** per server decides how test and cutover instances launch.
- Post-launch actions can automate steps on the new instance.
- Two ways to drive it: the **MGN console** (hands-on) or the **AWS Transform** agentic workflow (it configures MGN for you).
- The same replication technology powers AWS Elastic Disaster Recovery (see [Resilience engineering](/chapters/80-resilience-engineering-and-multi-region-architectu/)).

### AWS Transform

An agentic AI service for migration and modernization. AWS launched it in May 2025 as the successor to Migration Hub.

| Area | What the agents do |
|---|---|
| Migrations (including VMware) | Discovery (ADS collectors, Export for vCenter, imports), translate the source network into a VPC design, group apps into waves, rehost to EC2 via MGN |
| Landing zone | Design foundation and workload accounts from the migration plan |
| Windows / .NET | Port .NET Framework apps toward cross-platform .NET (Linux-ready) |
| Mainframe | Analyze, decompose and refactor legacy code |
| Custom | Code, API and framework transformations |

Migration Hub's strategy recommendations, EC2 recommendations, Journeys and Orchestrator now live in AWS Transform.

### DMS advanced

Basics (homogeneous vs heterogeneous, task types) are in [Caching and migration](/chapters/24-aws-database-caching-and-migration/).

```mermaid
stateDiagram-v2
  [*] --> SchemaConversion: heterogeneous only
  SchemaConversion --> FullLoad
  [*] --> FullLoad: homogeneous
  FullLoad --> CDC: apply cached changes, then ongoing
  CDC --> Validate
  Validate --> Cutover: lag near zero
  Cutover --> [*]
```
*Full load plus CDC keeps the target in sync until you switch the app.*

| | AWS SCT | DMS Schema Conversion |
|---|---|---|
| Form | Desktop app (Windows, Linux) and CLI | Managed, in the DMS console |
| Pieces | Project, data extraction agents (data warehouses to Redshift) | Instance profile, data providers, migration project |
| Extra | Converts app SQL, large warehouse migrations | Optional generative AI conversion of objects that rules cannot convert |

- **Data validation:** DMS compares source and target rows; a **validation-only** task checks without moving data.
- CDC needs source logging turned on (for example binary logs on MySQL); plan this before the window.

### Large data transfer

| Option | Type | Use when | Notes |
|---|---|---|---|
| DataSync | Online | Files or objects from NFS, SMB, HDFS, object storage to S3/EFS/FSx | One task can fill a 10 Gbps link; verifies data |
| Transfer Family | Online | Partners push via SFTP, FTPS, FTP, AS2 | Managed endpoint in front of S3 or EFS |
| Direct Connect | Network | Steady, large, repeated transfers | Weeks to provision; see [Hybrid connectivity](/chapters/75-hybrid-connectivity-and-dns-deep-dive/) |
| Data Transfer Terminal | Physical | Bring your own drives to an AWS facility with a fast link | Reserve in the console; currently for Enterprise Support customers |
| Snowball Edge | Physical | Existing customers only | No longer available to new customers |

Quick maths: 100 TB over a fully used 1 Gbps link takes about 9 days (100 × 8 × 10^12 bits ÷ 10^9 bits/s ≈ 800,000 s). Real links rarely run at 100%, so add margin. More on storage targets in [Storage deep dive](/chapters/77-storage-deep-dive-for-the-exams/) and [Data transfer](/chapters/34-aws-data-transfer/).

### VMware Cloud on AWS

| Option | What it is | Status |
|---|---|---|
| VMware Cloud on AWS | VMware-run SDDC on AWS hardware | No longer resold by AWS or partners since 30 Apr 2024; sold by Broadcom |
| Amazon Elastic VMware Service (EVS) | VMware Cloud Foundation in **your** VPC on EC2 bare metal | AWS service; check Region availability |
| Rehost to EC2 | Leave the hypervisor | AWS Transform for VMware + MGN |

Exam questions may still say "VMware Cloud on AWS" for the **relocate** strategy: same tools, no re-platforming, keep IPs.

### Modernization paths and the strangler fig pattern

```mermaid
flowchart LR
  U["👤 Users (one URL)"] --> P["Router: ALB or API Gateway"]
  P -->|"/orders (migrated)"| N["New service: ECS or Lambda"]
  P -->|"everything else"| MONO["Monolith on EC2"]
  N --> DB["DynamoDB / Aurora"]
  MONO --> LDB["Legacy DB"]
```
*Move one path at a time; when nothing routes to the monolith, retire it.*

| Path | Moves toward |
|---|---|
| Containers | ECS, EKS, Fargate ([EKS deep dive](/chapters/61-amazon-eks-and-containers-deep-dive/)) |
| Serverless | Lambda, API Gateway, Step Functions, EventBridge |
| Managed data | RDS, Aurora, DynamoDB instead of self-run databases |
| Open source / license | Windows to Linux, commercial DB to Aurora PostgreSQL |

- Strangler fig keeps risk low: each step is small and reversible. The hard parts are shared data and API contracts.

### Wave planning and migration landing zone

```mermaid
flowchart LR
  P["Pilot wave: 2-5 simple apps"] --> W1["Wave 1"] --> W2["Wave 2"] --> WN["Wave N"]
  D["Dependency data (ADS, Transform)"] --> P
  LZ["Landing zone: accounts, network, guardrails"] --> P
```
*Group dependent apps into the same wave; prove the factory on a pilot first.*

- **Wave:** a set of apps, with their dependencies, that move together in one cutover window.
- **Landing zone:** a secure multi-account baseline built before wave 1. Migration-specific choices: enough bandwidth (DX or VPN) for replication, an account strategy for migrated workloads, and security controls ready on day one. See [Multi-account strategy](/chapters/52-multi-account-strategy/) and [Governance at scale](/chapters/72-governance-at-scale-organizations-control-tower-co/).

## X vs Y

| Moving | Use | Not |
|---|---|---|
| Whole servers, no changes | AWS Transform MGN | DMS (databases only) |
| A database, engine stays or changes | DMS (+ SCT or DMS Schema Conversion) | MGN (copies the server, keeps the engine) |
| Files and objects | DataSync | Transfer Family (that is for partners' SFTP) |
| VMware estate, keep vSphere | Amazon EVS | MGN (changes the hypervisor to EC2) |
| Planning and business case | AWS Transform, Migration Evaluator | Migration Hub (closed to new customers) |

Pick **rehost** to hit a deadline, then **modernize** with the strangler fig. Pick **replatform** when a managed service removes real toil for little change.

## Job notes

- Discovery first: undocumented dependencies (a cron job calling another server) break cutovers.
- Run test launches early and often in MGN; they catch boot, driver and licensing issues before cutover.
- Lower DNS TTLs days before cutover so traffic moves quickly.
- Check replication bandwidth: MGN, DMS and DataSync all share the same link. Throttle during business hours.
- AWS and partners run large migrations with the Migration Acceleration Program (MAP), which uses the same three phases; ask your account team early.
- Never treat a retiring service (Migration Hub, ADS, Snowball Edge for new customers) as the answer for a new project.

**Exam traps**

- "Lift and shift, minimal downtime, many servers" → AWS Transform MGN (old name AWS Application Migration Service, MGN).
- "Different database engine" → schema conversion first, then DMS full load + CDC.
- "Keep source DB online during migration" → DMS with CDC.
- "Business case, TCO" → Migration Evaluator.
- "Discover dependencies and processes" → Discovery Agent, not the Agentless Collector.
- "Petabytes, little bandwidth" → Data Transfer Terminal or partners for new customers; Snowball Edge only if they already use it.
- "VMware, no changes" → relocate (EVS, or VMware Cloud on AWS in older questions).
- "Gradually replace a monolith" → strangler fig.
- "Large migration strategy" → rehost/replatform first, refactor later.

## Cheat sheet

- 7 Rs: retire, retain, rehost, relocate, repurchase, replatform, refactor.
- Phases: assess → mobilize → migrate and modernize.
- Migration Hub and ADS: closed/retiring (31 Mar 2027); use AWS Transform. Migration Evaluator: business case.
- AWS Transform MGN = Application Migration Service renamed; agent → replication servers → test → cutover.
- AWS Transform: agentic AI for VMware, Windows/.NET, mainframe, custom code, landing zones.
- DMS: full load + CDC + validation; SCT (desktop) or DMS Schema Conversion (managed, gen AI option).
- Data: DataSync online, Transfer Family for partners, DX for steady volume, Data Transfer Terminal for physical, Snowball Edge not for new customers.
- VMware: VMC on AWS sold by Broadcom; Amazon EVS is the AWS-native relocate path.
- Modernize: strangler fig behind ALB or API Gateway.
- Waves: pilot first, group by dependency; landing zone before wave 1.

## AWS docs

- [About the migration strategies (7 Rs)](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html)
- [AWS Migration Hub availability change](https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html)
- [AWS Transform: migrations (including VMware)](https://docs.aws.amazon.com/transform/latest/userguide/transform-app-vmware.html)
- [AWS Snowball Edge availability change](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html)
- [Strangler fig pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html)
