---
section: 77
title: "Storage Deep Dive for the Exams"
part: "Beyond the Course: Operations, Networking & Storage"
kind: concept
status: done
readingTime: 11
lectures: ["S3 performance: prefixes, multipart, byte-range fetches", "S3 Intelligent-Tiering and Glacier retrieval options", "S3 Event Notifications vs EventBridge", "S3 Batch Operations, Inventory, Storage Lens", "Requester Pays, CORS, Object Lambda, S3 Express One Zone", "S3 Replication Time Control", "EBS advanced: io2 Block Express, snapshots archive, Fast Snapshot Restore, Recycle Bin", "Amazon Data Lifecycle Manager", "EFS: storage classes, lifecycle, throughput modes, access points, replication", "FSx: Windows File Server, Lustre, NetApp ONTAP, OpenZFS", "Storage Gateway: S3 File, FSx File, Volume, Tape", "AWS Backup advanced: cross-account/Region copy, Audit Manager, legal hold", "Choosing storage by access pattern"]
quiz:
  - question: "An analytics fleet reads 20,000 objects per second, all under the key prefix logs/today/. Clients get HTTP 503 SlowDown errors. What is the MOST effective change?"
    options:
      - "Spread the objects across several prefixes and read them in parallel."
      - "Enable S3 Transfer Acceleration on the bucket."
      - "Move the objects to S3 Standard-IA."
      - "Turn on S3 Intelligent-Tiering."
    answer: 0
    explanation: "S3 scales request rates per prefix (at least 5,500 GET/HEAD per second each), so more prefixes give more total throughput. Transfer Acceleration speeds long-distance transfers over the AWS edge network; it does not raise the per-prefix request rate."
  - question: "A media company stores millions of objects (mostly 5-50 MB) with unknown and changing access patterns. It wants to cut storage cost with no retrieval fees and the LEAST operational overhead. Which option fits?"
    options:
      - "S3 Standard-IA with a lifecycle rule after 30 days."
      - "S3 Glacier Flexible Retrieval."
      - "S3 One Zone-IA."
      - "S3 Intelligent-Tiering."
    answer: 3
    explanation: "Intelligent-Tiering moves each object between access tiers by itself and charges no retrieval fee; objects of 128 KB or more are auto-tiered. Standard-IA charges per-GB retrieval fees, so it gets expensive when objects turn hot again."
  - question: "A regulator requires that new objects reach the DR Region within 15 minutes, with alerts when they do not. What should the architect configure?"
    options:
      - "Cross-Region Replication without extra options."
      - "A nightly S3 Batch Replication job."
      - "Cross-Region Replication with S3 Replication Time Control."
      - "AWS DataSync on a 15-minute schedule."
    answer: 2
    explanation: "RTC adds an SLA-backed 15-minute replication target, replication metrics and missed-threshold events. Plain CRR is asynchronous with no time guarantee, and nightly Batch Replication cannot meet a 15-minute target."
  - question: "Every morning a VDI team creates 40 EBS volumes from one golden snapshot. Users complain of slow first reads. How do they get full performance right after creation?"
    options:
      - "Switch the volumes to io2 Block Express."
      - "Enable Fast Snapshot Restore on the snapshot in the needed AZs."
      - "Move the snapshot to the archive tier."
      - "Create the volumes with Data Lifecycle Manager."
    answer: 1
    explanation: "Volumes from an FSR-enabled snapshot are fully initialized at creation, so there is no first-read penalty (within the snapshot's credit bucket per AZ). A faster volume type still loads blocks from S3 lazily on first access."
  - question: "After a ransomware drill, security wants backups that nobody, not even an admin with full IAM rights, can delete, and that can be restored from a separate recovery account if the main account is compromised. Which design fits BEST?"
    options:
      - "A standard backup vault with Vault Lock in governance mode."
      - "A logically air-gapped vault shared with the recovery account through AWS RAM."
      - "S3 Cross-Region Replication of exported backups."
      - "A legal hold on today's recovery points."
    answer: 1
    explanation: "A logically air-gapped vault is always locked in compliance mode and can be shared through RAM so another account restores directly. Governance mode can be removed by users with the right IAM permissions, so it does not stop a compromised admin."
---

## What it is

This chapter collects the storage features that SAA-C03 and SAP-C03 test but the course chapters only touch: S3 performance and management tools, advanced EBS, EFS replication, FSx details, Storage Gateway types and advanced AWS Backup. Basics live in [EBS](/chapters/10-aws-storage-services-aws-ebs/), [EFS and FSx](/chapters/12-aws-storage-services-amazon-efs-and-fsx/), [S3](/chapters/14-aws-storage-services-amazon-s3/) and [S3 Files](/chapters/18-amazon-s3-files-new/).

```mermaid
flowchart LR
  Q{"How is the data used?"} -->|"objects over HTTP"| S3["🪣 S3 (+ Express One Zone)"]
  Q -->|"block disk for one instance"| EBS["💽 EBS"]
  Q -->|"shared Linux NFS"| EFS["📁 EFS"]
  Q -->|"SMB / Lustre / ONTAP / ZFS"| FSX["📁 FSx"]
  Q -->|"on-prem apps keep local protocols"| SGW["🏠 Storage Gateway"]
  ALL["🛡️ AWS Backup"] -.->|"protects"| EBS & EFS & FSX & S3
```
*Pick the service by access pattern, then protect it centrally with AWS Backup.*

Use it when: you know the basics and want the keyword-level details exam scenarios hinge on.

## Key concepts

### S3 performance: prefixes, multipart, byte-range fetches

```mermaid
flowchart LR
  APP["🖥️ App"] -->|"GET logs/a/"| P1["prefix a: 5,500 GET/s"]
  APP -->|"GET logs/b/"| P2["prefix b: 5,500 GET/s"]
  APP -->|"Range: bytes=0-8MB, 8-16MB..."| BIG["📦 one large object"]
  P1 & P2 --> B["🪣 Bucket"]
```
*Scale out across prefixes for request rate; split one big object into ranges for throughput.*

| Lever | What it does |
|---|---|
| Prefixes | At least 3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD per second **per prefix**; no limit on prefix count |
| 503 SlowDown | S3 is re-partitioning for a new rate; retry with backoff, spread keys |
| Multipart upload | Parallel parts for big uploads ([basics](/chapters/14-aws-storage-services-amazon-s3/)) |
| Byte-range fetch | `Range` header GETs parts of one object over parallel connections; typical 8-16 MB; faster retries |
| Edge help | CloudFront or ElastiCache for hot reads; Transfer Acceleration for long distance |

- Random hashed key names are no longer needed; just use several prefixes.
- With SSE-KMS, every request also calls KMS, so KMS request quotas can become the limit.

### S3 Intelligent-Tiering and Glacier retrieval options

```mermaid
stateDiagram-v2
  [*] --> Frequent
  Frequent --> Infrequent: 30 days no access
  Infrequent --> ArchiveInstant: 90 days no access
  ArchiveInstant --> Frequent: accessed
  Infrequent --> Frequent: accessed
  ArchiveInstant --> ArchiveAccess: opt-in, 90+ days
  ArchiveAccess --> DeepArchiveAccess: opt-in, 180+ days
  DeepArchiveAccess --> Frequent: RestoreObject
```
*The three automatic tiers are instant; the two opt-in archive tiers need a restore.*

- No retrieval fees, small monthly monitoring fee per object.
- Objects **under 128 KB** are never auto-tiered: always billed as Frequent, no monitoring fee.
- Opt-in archive thresholds can be extended up to 730 days.

| Class | Retrieval option | Typical time |
|---|---|---|
| Glacier Instant Retrieval | n/a | Milliseconds |
| Glacier Flexible Retrieval | Expedited / Standard / Bulk (free) | 1-5 min / 3-5 h / 5-12 h |
| Glacier Deep Archive | Standard / Bulk | Within 12 h / within 48 h |

- Standard restores started through **S3 Batch Operations** begin faster (within minutes for Flexible Retrieval). Provisioned capacity for Expedited is in [chapter 14](/chapters/14-aws-storage-services-amazon-s3/).

### S3 Event Notifications vs EventBridge

| | Direct Event Notifications | Through EventBridge |
|---|---|---|
| Targets | SNS, SQS, Lambda | Any EventBridge target (Step Functions, Kinesis, API destinations...) |
| Filtering | Prefix / suffix | Rich rules: object size, key, metadata, time |
| Fan-out | One destination per event type and overlapping filter | Many rules on the same event |
| Extras | None | Archive and replay, cross-account buses |

- Turn on EventBridge with one bucket setting; S3 then sends all events to the default bus. Deeper EventBridge patterns: [chapter 66](/chapters/66-workflows-and-application-integration-deep-dive/).

### S3 Batch Operations, Inventory, Storage Lens

```mermaid
flowchart LR
  INV["📋 S3 Inventory report (CSV)"] --> JOB["⚙️ Batch Operations job"]
  CSV["📄 Your CSV list"] --> JOB
  JOB -->|"copy, tag, restore, invoke Lambda, replicate"| OBJ["🪣 Billions of objects"]
  JOB --> REP["✅ Completion report"]
  SL["🔭 Storage Lens"] -.->|"org-wide metrics"| OBJ
```
*Inventory lists objects, Batch Operations acts on the list, Storage Lens shows trends.*

| Tool | Job | Exam keyword |
|---|---|---|
| **Inventory** | Scheduled report of objects and their metadata (class, encryption, replication status) | "list all unencrypted objects" |
| **Batch Operations** | One job runs an action on a manifest, with retries and a completion report | "billions of existing objects" |
| **Storage Lens** | Organization-wide usage and activity dashboards | "visibility across all accounts" |

- Storage Lens **free metrics**: queryable for 14 days. **Advanced metrics and recommendations** (extra cost): 15 months, activity and detailed status-code metrics.
- With a versioned bucket, put version IDs in the manifest; jobs act on the latest version otherwise.

### Requester Pays, CORS, Object Lambda, S3 Express One Zone

| Feature | What to know |
|---|---|
| **Requester Pays** | Caller pays request and download costs; owner still pays storage. Callers must send `x-amz-request-payer: requester`; anonymous access is disabled |
| **CORS** | Bucket rules (allowed origins, methods, headers) let browser code on another origin call the bucket |
| **Object Lambda** | Lambda transforms GET/LIST/HEAD responses. **Since 7 Nov 2025, only for existing customers** (and select partners); alternatives: CloudFront + Lambda, API Gateway or function URLs |
| **S3 Express One Zone** | Storage class for **directory buckets** in one AZ you choose; single-digit ms latency; session auth via `CreateSession`; name ends in `--zone-id--x-s3`; designed for 99.95% availability |

```json
{"CORSRules":[{"AllowedOrigins":["https://app.example.com"],"AllowedMethods":["GET","HEAD"],"AllowedHeaders":["Authorization"]}]}
```

- Express One Zone: co-locate with EC2, EKS or ECS in the same AZ for ML training or analytics scratch; no AZ resilience.

### S3 Replication Time Control

- Add RTC to a replication rule: most objects replicate in seconds, with an SLA of 99.9% within 15 minutes per billing month.
- RTC turns on **replication metrics** (pending bytes, pending operations, latency) and **events** `OperationMissedThreshold` and `OperationReplicatedAfterThreshold`.
- Extra charge per GB plus metrics at CloudWatch custom-metric rates. Replication basics: [chapter 14](/chapters/14-aws-storage-services-amazon-s3/).

### EBS advanced: io2 Block Express, archive, FSR, Recycle Bin

| Feature | Key facts |
|---|---|
| **io2 Block Express** | All io2 volumes created since 21 Nov 2023; up to 64 TiB, 256,000 IOPS, 4,000 MB/s, 1,000 IOPS per GiB; sub-ms latency; 99.999% durability; Nitro instances |
| **Snapshot archive** | Cheap tier for rarely restored snapshots ([details](/chapters/10-aws-storage-services-aws-ebs/)) |
| **Fast Snapshot Restore (FSR)** | Volumes from the snapshot are fully initialized at creation. Enabled per snapshot **per AZ**; a credit bucket per AZ limits how many fast volumes you get; extra cost |
| **Recycle Bin** | Retention rules keep deleted **EBS volumes, snapshots and EBS-backed AMIs** for a period so you can recover them |

- **Rule lock**: a locked Region-level rule cannot be edited or deleted, even by admins, until an **unlock delay of 7-30 days** passes. Tag-level rules cannot be locked.
- Without FSR, restored volumes load blocks lazily from S3; first reads are slow.

### Amazon Data Lifecycle Manager

```mermaid
flowchart LR
  T["🏷️ Tag: backup=daily"] --> P["📜 DLM policy"]
  P -->|"create + retain N"| S["📸 Snapshots / AMIs"]
  P -->|"copy"| R["🌍 Other Region"]
  S -->|"shared"| X["👥 Other account"]
  X --> E["Cross-account copy event policy"]
```
*DLM automates EBS snapshots and AMIs by tag; AWS Backup covers many more services.*

- Policy types: custom EBS snapshot, custom EBS-backed AMI (deregisters old AMIs and deletes their snapshots), cross-account copy event, default policies for snapshots and AMIs, Multi-AZ snapshot policy.
- Pick DLM for EBS-only automation inside EC2; pick AWS Backup for many services, vaults and compliance.

### EFS: what chapter 12 does not cover

Classes, lifecycle, throughput modes and access points are in [chapter 12](/chapters/12-aws-storage-services-amazon-efs-and-fsx/). The extra exam topic is **replication**:

- Copies a file system to another Region or AZ, in the same or **another account**; RPO of 15 minutes for most file systems.
- The replica is **read-only** until you fail over (delete the replication); then it is writable. Failback copies only changes.
- The replica can use its own, cheaper lifecycle settings.

### FSx: exam-level differences

| Type | Remember for the exam |
|---|---|
| Windows File Server | SMB + Active Directory; Multi-AZ for HA; for lift-and-shift Windows shares |
| Lustre | HPC/ML; **data repository association** with S3 lazy-loads objects and exports results; Scratch = temporary, no backups; Persistent = replicated |
| NetApp ONTAP | NFS + SMB + iSCSI; SSD tier plus elastic **capacity pool**; tiering policies (Auto, Snapshot only, All, None); SnapMirror |
| OpenZFS | NFS, low latency, snapshots and clones; move existing ZFS/Linux NAS |

### Storage Gateway types

| Type | Local protocol | Backed by | Status (Dec 2026) |
|---|---|---|---|
| S3 File Gateway | NFS, SMB | S3 objects | Available |
| FSx File Gateway | SMB | FSx for Windows File Server | **Not available to new customers since 28 Oct 2024** |
| Volume Gateway | iSCSI | S3 with EBS snapshots (cached or stored) | Available |
| Tape Gateway | iSCSI VTL | S3 / Glacier classes | Available |

- New designs needing low-latency SMB near users: S3 File Gateway, or FSx for Windows reached over VPN or Direct Connect.

### AWS Backup advanced

```mermaid
flowchart LR
  SRC["🖥️ Workload account"] -->|"backup plan"| V1["🔐 Vault, Region A"]
  V1 -->|"cross-Region copy"| V2["🔐 Vault, Region B"]
  V1 -->|"cross-account copy (same Org)"| V3["🔐 Vault, backup account"]
  V3 -->|"or"| LAG["🧊 Logically air-gapped vault"]
  LAG -->|"RAM share"| REC["🚑 Recovery account restores"]
```
*Copies leave the blast radius of the source Region and account.*

| Feature | What it gives |
|---|---|
| Cross-Region / cross-account copy | Copy rules in the backup plan; cross-account needs accounts in the **same AWS Organization**; non-Backup-managed resources need a customer managed KMS key |
| **Vault Lock** | Governance mode (removable with IAM rights) or compliance mode (nobody can change it after the grace time) |
| **Logically air-gapped vault** | Always compliance-locked; AWS-owned or customer managed key; share via RAM (even other organizations); Multi-party approval for recovery if the owner account is lost |
| **Legal hold** | Blocks deletion of chosen recovery points indefinitely until released; does not travel with copies; not for continuous backups |
| **Backup Audit Manager** | Frameworks of controls (e.g. "resources are backed up", "copies exist") and daily compliance reports, org-wide |

- Lab walkthrough of Backup: [chapter 55](/chapters/55-lab-17-build-dr-site-on-aws-backup-and-restore-str/). S3 Object Lock and encryption: [chapter 70](/chapters/70-data-protection-kms-cloudhsm-secrets-and-encryptio/).

## X vs Y

### Choosing storage by access pattern

| Access pattern | Best fit |
|---|---|
| Unknown or changing, objects ≥128 KB | S3 Intelligent-Tiering |
| Hot, latency-critical object reads in one AZ | S3 Express One Zone |
| Rarely read, ms access needed | Glacier Instant Retrieval |
| Archive, hours OK | Glacier Flexible / Deep Archive |
| Database block storage, extreme IOPS | EBS io2 Block Express |
| Many Linux instances share files | EFS (Regional) |
| Windows SMB + AD | FSx for Windows File Server |
| HPC scratch over an S3 dataset | FSx for Lustre (Scratch + DRA) |
| On-prem NAS move with NFS+SMB+iSCSI | FSx for NetApp ONTAP |
| On-prem apps keep local NFS/SMB to S3 | S3 File Gateway |
| Replace physical tapes | Tape Gateway |

Pick **DLM** when only EBS snapshots/AMIs need scheduling; pick **AWS Backup** for multiple services, vault locks and audit reports. Pick **Event Notifications** for one simple SQS/SNS/Lambda target; pick **EventBridge** for rich filters or many targets.

## Job notes

- Measure before tuning: Storage Lens shows which buckets grow, which have no lifecycle rule and where incomplete multipart uploads hide.
- For huge one-off changes (re-tag, restore, copy to a new key layout), use Batch Operations, not a home-made script.
- Lock Recycle Bin rules and use Backup Vault Lock in compliance mode only after testing: they are designed to be hard to undo.
- Cost traps: FSR, RTC and advanced Storage Lens each bill extra; Intelligent-Tiering monitoring costs more than it saves on many tiny objects.

**Exam traps**

- "503 SlowDown" / "high request rate" → more prefixes, parallel requests.
- "download part of a large object" / "faster retries" → byte-range fetch.
- "unknown access pattern" + "no retrieval fees" → Intelligent-Tiering.
- "many targets" / "filter on object size" → S3 to EventBridge.
- "15 minutes" + "replication SLA" → Replication Time Control.
- "full performance immediately after restore" → Fast Snapshot Restore.
- "accidentally deleted snapshot or AMI" → Recycle Bin.
- "existing objects" + "one job" → Batch Operations (Batch Replication for replication).
- "customer pays for downloads" → Requester Pays.
- "immutable backup even from root" → Vault Lock compliance mode or logically air-gapped vault.
- "keep backup for litigation" → legal hold.
- Option mentions FSx File Gateway or S3 Object Lambda for a new customer → likely the wrong answer today.

## Cheat sheet

- S3: 3,500 writes and 5,500 reads per second per prefix; scale with prefixes.
- Byte-range GET: parallel parts of one object, 8-16 MB typical.
- Intelligent-Tiering: 30 d → IA, 90 d → Archive Instant; opt-in Archive (90 d+) and Deep Archive (180 d+); <128 KB never tiered.
- Glacier Flexible: 1-5 min / 3-5 h / 5-12 h. Deep Archive: 12 h / 48 h.
- EventBridge = rich filters, many targets, replay.
- Inventory lists, Batch Operations acts, Storage Lens observes (free 14 d, advanced 15 months).
- Express One Zone = directory bucket, one AZ, `CreateSession`.
- Object Lambda and FSx File Gateway: closed to new customers.
- RTC: 15 minutes, SLA 99.9%, metrics and missed-threshold events.
- io2 Block Express: 64 TiB, 256,000 IOPS, 4,000 MB/s, 99.999%.
- FSR per snapshot per AZ; Recycle Bin rule lock 7-30 day unlock delay.
- EFS replication: RPO 15 min, read-only replica, cross-account possible.
- Backup: cross-account copy needs same Organization; legal hold per recovery point; Audit Manager reports.

## AWS docs

- [Performance guidelines for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance-guidelines.html)
- [S3 Replication Time Control](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-time-control.html)
- [Amazon S3 Object Lambda availability change](https://docs.aws.amazon.com/AmazonS3/latest/userguide/amazons3-ol-change.html)
- [Recycle Bin](https://docs.aws.amazon.com/ebs/latest/userguide/recycle-bin.html)
- [AWS Backup logically air-gapped vault](https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html)
