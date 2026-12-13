---
section: 80
title: "Resilience Engineering & Multi-Region Architecture"
part: "Beyond the Course: Migration, Cost, Resilience & AI"
kind: concept
status: done
readingTime: 11
lectures: ["Static stability, blast radius, cell-based architecture, shuffle sharding", "Multi-AZ vs multi-Region active-passive vs active-active", "Data replication options per service", "Route 53 Application Recovery Controller and zonal shift", "AWS Resilience Hub", "AWS Fault Injection Service", "AWS Elastic Disaster Recovery deep dive", "Multi-cluster container DR (EKS/ECS)", "Graceful degradation, load shedding, health checks", "Testing backups and DR"]
quiz:
  - question: "A web app runs on an ALB with targets in three AZs. Sometimes one AZ suffers a gray failure and errors rise only there. The team wants AWS to move traffic away from an impaired AZ automatically, with the LEAST operational overhead. What should they use?"
    options:
      - "ARC zonal autoshift on the load balancer"
      - "Route 53 failover records with health checks per AZ"
      - "A Lambda function that deregisters targets when CloudWatch alarms fire"
      - "AWS Resilience Hub scheduled assessments"
    answer: 0
    explanation: "Zonal autoshift lets AWS shift traffic out of an impaired AZ based on its internal telemetry, with weekly practice runs to prove the app copes. Route 53 failover works at the Region or endpoint level and does not see AZ gray failures behind one ALB."
  - question: "A company must fail over a multi-tier app to another Region in a fixed order: promote the Aurora global database, scale the EKS pods and Auto Scaling group, then shift DNS. They want one orchestrated, observable runbook. Which service fits best?"
    options:
      - "ARC Region switch plan with execution blocks"
      - "AWS Elastic Disaster Recovery"
      - "AWS Backup restore testing"
      - "AWS Fault Injection Service"
    answer: 0
    explanation: "Region switch plans chain execution blocks (Aurora global database, EKS and ECS scaling, ASG scaling, routing control, Route 53 health checks, Lambda) and run from the recovery Region. Elastic Disaster Recovery replicates and launches servers; it does not orchestrate managed services like Aurora."
  - question: "An on-premises fleet of 200 VMs needs DR in AWS with an RPO of seconds, RTO of minutes, and low cost while idle. Which approach is MOST cost-effective?"
    options:
      - "Warm standby EC2 fleet kept running in AWS"
      - "Nightly AMI exports uploaded to S3"
      - "AWS Backup daily backups copied to another Region"
      - "AWS Elastic Disaster Recovery with continuous replication into a staging area subnet"
    answer: 3
    explanation: "Elastic Disaster Recovery keeps continuous block-level replication on cheap storage and minimal replication servers, then launches recovery instances in minutes. Nightly exports or daily backups give an RPO of up to a day, and a warm fleet costs money all the time."
  - question: "A global table must give an RPO of zero across Regions and strongly consistent reads in every Region. Which configuration meets this?"
    options:
      - "DynamoDB global tables with multi-Region eventual consistency (MREC)"
      - "DynamoDB with point-in-time recovery and cross-Region backup copies"
      - "DynamoDB global tables with multi-Region strong consistency (MRSC)"
      - "S3 Cross-Region Replication with Replication Time Control"
    answer: 2
    explanation: "MRSC replicates writes synchronously to at least one other Region before success, giving RPO zero and strongly consistent reads anywhere. MREC is asynchronous, so its RPO equals the replication delay."
  - question: "Auditors want proof each month that database backups can actually be restored, with the restore time recorded, and no manual work. What should the team use?"
    options:
      - "AWS Backup Vault Lock"
      - "AWS Backup restore testing plans with optional validation"
      - "Cross-Region copy rules in the backup plan"
      - "CloudTrail logs of backup jobs"
    answer: 1
    explanation: "Restore testing runs scheduled restore jobs, records completion time, can validate with Lambda, then deletes the test resources. Vault Lock protects backups from deletion but proves nothing about restoring them."
---

## What it is

**Resilience engineering** is designing a workload so failures stay small, recovery is automatic or rehearsed, and you have evidence it works. Chapter [53](/chapters/53-aws-disaster-recovery/) gave RPO/RTO and the four DR strategies; this chapter adds the patterns and services that SAP-level questions expect.

```mermaid
flowchart LR
  D["🧱 Design<br/>cells, static stability,<br/>multi-AZ / Region"] --> P["🛟 Protect<br/>replication, backups,<br/>DRS"]
  P --> R["🔀 Recover<br/>ARC zonal shift,<br/>Region switch"]
  R --> T["🧪 Test<br/>FIS, restore tests,<br/>drills, Resilience Hub"]
  T --> D
```

*Design limits blast radius; protect keeps data; recover moves traffic; test proves the rest.*

Use it when a single AZ or Region event, a bad deploy, or data loss would break a business promise.

## Key concepts

### Static stability, blast radius, cells, shuffle sharding

```mermaid
flowchart TB
  U["👥 Customers"] --> CR["🧭 Thin cell router"]
  CR --> C1["Cell 1<br/>app + data"]
  CR --> C2["Cell 2<br/>app + data"]
  CR --> C3["Cell 3<br/>app + data"]
```

*A bad deploy or poison request hurts one cell, not everyone.*

| Pattern | Idea | Example |
|---|---|---|
| **Blast radius** | How much breaks when one thing fails | One account, AZ, cell, shard |
| **Static stability** | Keep working with no control-plane changes during failure | Pre-provision capacity for losing one AZ, instead of relying on scaling up during the event |
| **Cell-based architecture** | Many full, isolated copies of the stack; each customer pinned to one cell | Deploy one cell at a time |
| **Shuffle sharding** | Give each customer a random small set of workers, so two customers rarely share all of them | A noisy tenant hurts only its overlap |

- Data plane actions (running instances, DNS answers) are more reliable during an event than control plane actions (create, modify). Prefer recovery that only flips data plane state.
- Cells share no state; shuffle sharding can live inside a cell.

### Multi-AZ vs multi-Region

| | Multi-AZ | Multi-Region active-passive | Multi-Region active-active |
|---|---|---|---|
| Survives | AZ failure | Region failure | Region failure, near-zero RTO |
| Data | Synchronous inside Region | Async replica, promote on failover | Multi-writer or write-forwarding |
| Cost and complexity | $ | $$-$$$ | $$$$ |
| Typical tools | ALB, ASG, RDS Multi-AZ, zonal shift | Aurora Global, Route 53 failover, Region switch | DynamoDB global tables, latency routing |

- Multi-Region adds data-consistency and dependency work (IAM, secrets, AMIs, quotas, certificates in each Region). Start multi-AZ; add Regions only when RTO/RPO or compliance demand it.

### Data replication per service

| Service | Cross-Region option | RPO notes |
|---|---|---|
| S3 | CRR (new objects); Batch Replication for existing | **Replication Time Control**: SLA-backed, most objects in seconds, 99.99% in 15 minutes |
| DynamoDB | Global tables **MREC** (async, last writer wins) or **MRSC** (sync) | MREC: replication delay, usually seconds. MRSC: RPO zero |
| Aurora | Global Database; promote secondary; optional write forwarding | Typically seconds. Labs: [Aurora Global](/chapters/58-lab-17-build-dr-site-on-aws-multi-site-active-acti/) |
| RDS | Cross-Region read replica, promote | Replica lag |
| ElastiCache (Valkey/Redis OSS) | **Global Datastore**, promote a secondary | Typically under one second |
| EFS | EFS replication to another Region | Based on last sync time |
| EBS, EC2, others | AWS Backup cross-Region/cross-account copy | Backup frequency |
| Whole servers | Elastic Disaster Recovery | Seconds |

- Replication copies deletes and corruption too; keep point-in-time backups.

### Amazon Application Recovery Controller (ARC)

ARC (formerly "Route 53 ARC") has multi-AZ and multi-Region tools.

```mermaid
flowchart TB
  ARC["🛟 ARC"] --> AZ["Multi-AZ"]
  ARC --> RG["Multi-Region"]
  AZ --> ZS["Zonal shift<br/>manual, expires (up to 3 days, extendable)"]
  AZ --> ZA["Zonal autoshift<br/>AWS shifts for you +<br/>weekly practice runs"]
  RG --> RS["Region switch<br/>plans + execution blocks"]
  RG --> RC["Routing control<br/>on/off switches +<br/>safety rules"]
```

*Zonal tools evacuate an AZ inside a Region; Region tools move the whole app.*

- **Zonal shift**: you move traffic for a supported resource (for example ALB/NLB) away from one AZ; good for a bad deploy or gray failure.
- **Zonal autoshift**: AWS starts the shift when its telemetry shows AZ impairment. Practice runs (about 30 minutes, weekly) prove you have enough capacity; set blocked windows for peak hours.
- **Routing control**: highly reliable switches that flip Route 53 health checks; **safety rules** stop mistakes such as turning off both Regions.
- **Region switch**: a plan of workflows with **execution blocks** (child plans, EC2 ASG, EKS and ECS scaling, Aurora global database, routing control, Route 53 health checks, Lambda and more). It evaluates plans regularly and runs from the recovery Region. Scaling blocks do not guarantee capacity; reserve it if critical.
- **Readiness check** moved to maintenance on 30 April 2026 (no new customers) and was never meant for the failover path.

### Resilience Hub and Fault Injection Service

| | AWS Resilience Hub | AWS Fault Injection Service (FIS) |
|---|---|---|
| Question it answers | Can this app meet its RTO/RPO on paper? | What really happens when X breaks? |
| Input | App definition (CloudFormation, tags, EKS, etc.) + **resiliency policy** (RTO/RPO per disruption type: app, infra, AZ, Region) | **Experiment template**: actions, targets, **stop conditions** (CloudWatch alarms) |
| Output | Assessment: policy met or breached, estimated RTO/RPO, recommendations, alarms, SOPs, FIS tests | Experiment results and reports |
| Run it | On demand, scheduled, or in CI/CD | Pre-prod first, then prod with tight scope |

- FIS **scenario library**: *AZ Availability: Power Interruption*, *Cross-Region: Connectivity*, *AZ: Application Slowdown*, *Cross-AZ: Traffic Slowdown*, plus EC2/EKS stress scenarios. Scenarios use tags to choose targets.

### AWS Elastic Disaster Recovery (DRS) deep dive

```mermaid
sequenceDiagram
  participant S as 🖥️ Source server
  participant R as 📦 Replication server (staging subnet)
  participant D as 🛟 Recovery subnet
  S->>R: agent sends continuous block-level changes
  Note over R: cheap EBS + small instances,<br/>point-in-time snapshots
  R->>D: launch drill or recovery instance (minutes)
  D-->>S: failback: reverse replication when source is healthy
```

*DRS keeps a cheap, always-current copy and only pays for full compute when you launch.*

- Sources: on-premises, other clouds, or EC2 in another Region (cross-Region DR and failback).
- Launch from the latest state or an earlier point in time (good against ransomware).
- Non-disruptive drills; configure launch templates and right-sizing before you need them.
- Initialize DRS in the primary Region too, so failback has no extra delay.

### Multi-cluster container DR

```mermaid
flowchart LR
  G["📜 Git / IaC"] --> E1["☸️ EKS / ECS<br/>Region A"]
  G --> E2["☸️ EKS / ECS<br/>Region B (scaled down)"]
  E1 -- "AWS Backup<br/>cluster state + PVs" --> V["🔐 Vault copy<br/>Region B"]
  V --> E2
  RS["🛟 Region switch"] -. "scale pods / tasks" .-> E2
```

*Rebuild clusters from code; restore only state and data.*

- Treat clusters as cattle: Git/IaC recreates them; images replicate with ECR replication.
- **AWS Backup for EKS** makes a composite recovery point (cluster state + EBS, EFS, S3 persistent volumes), copyable across Regions and accounts.
- Keep a standby cluster small, then scale with Region switch EKS/ECS blocks. More in [EKS deep dive](/chapters/61-amazon-eks-and-containers-deep-dive/).

### Graceful degradation, load shedding, health checks

| Technique | What it does |
|---|---|
| **Graceful degradation** | Turn hard dependencies into soft ones: serve cached, stale or partial data instead of an error |
| **Load shedding** | Reject excess requests early (fast 503/429) so the accepted ones finish in time |
| **Shallow health check** | Checks the instance itself; use for ALB/ASG replacement so a dependency blip does not kill the fleet |
| **Deep health check** | Checks dependencies; can route around them but risks taking all targets out at once |

- Retries with backoff, jitter and circuit breakers are in [workflows and integration](/chapters/66-workflows-and-application-integration-deep-dive/). Alarms and dashboards are in [observability](/chapters/73-operations-and-observability-deep-dive/).

### Testing backups and DR

- **AWS Backup restore testing**: scheduled restores of chosen or random recovery points, timing recorded, optional Lambda validation, then cleanup.
- DRS drills, FIS experiments, zonal autoshift practice runs, Region switch plan evaluation.
- Game days with a written runbook; measure actual RTO/RPO and feed it back into Resilience Hub.

## X vs Y

| Need | Use |
|---|---|
| Move traffic out of one AZ now | ARC zonal shift |
| Let AWS do that automatically | ARC zonal autoshift |
| Orchestrate a whole Region failover | ARC Region switch |
| Simple DNS active-passive | Route 53 failover records ([lab](/chapters/57-lab-17-build-dr-site-on-aws-warm-standby-strategy/)) |
| Replicate whole servers cheaply | Elastic Disaster Recovery |
| Scheduled, policy-based backups and copies | AWS Backup ([lab](/chapters/55-lab-17-build-dr-site-on-aws-backup-and-restore-str/)) |
| Check design against RTO/RPO | Resilience Hub |
| Break things on purpose | FIS |

Pick **DRS** for lift-and-shift servers and **AWS Backup plus native replication** for managed services; pick **Region switch** when failover has many ordered steps, **Route 53 failover** when DNS alone is enough.

## Job notes

- Write RTO/RPO per app into a Resilience Hub policy, then let assessments in CI/CD flag drift.
- Pre-provision for N-1 AZs; check quotas and capacity in the recovery Region in advance.
- Failover should flip data-plane switches (routing control, zonal shift), not create resources mid-event.
- Run FIS with stop conditions and start small; tag targets clearly.
- Cost traps: idle warm standby, cross-Region transfer, DRS replication servers and staging volumes, unexpired recovery points.

**Exam traps**

- "AZ impairment, automatic, least effort" → **zonal autoshift**.
- "Avoid failing both Regions by mistake" → **routing control safety rules**.
- "Ordered multi-service Region failover" → **Region switch**.
- "RPO seconds, RTO minutes, on-prem servers" → **Elastic Disaster Recovery**.
- "Prove the app meets RTO/RPO" → **Resilience Hub**; "simulate AZ power loss" → **FIS scenario**.
- "RPO zero across Regions" → **DynamoDB MRSC**; "S3 replication with SLA" → **S3 RTC**.
- "Noisy neighbour isolation" → **shuffle sharding / cells**.

## Cheat sheet

- Static stability: survive without control-plane changes; pre-provision.
- Cells = isolated full copies; shuffle sharding = random overlapping worker sets.
- ARC: zonal shift (manual), autoshift (AWS, practice runs), routing control + safety rules, Region switch plans.
- Resilience Hub = assess vs policy; FIS = inject faults with stop conditions.
- DRS = continuous block replication, staging area, PIT launch, drills, failback.
- EKS DR: IaC + AWS Backup composite recovery points + cross-Region copy.
- Shallow checks for replacement; graceful degradation and load shedding for overload.
- Test restores with AWS Backup restore testing.

## AWS docs

- [What is ARC?](https://docs.aws.amazon.com/r53recovery/latest/dg/what-is-route53-recovery.html)
- [Region switch execution blocks](https://docs.aws.amazon.com/r53recovery/latest/dg/working-with-rs-execution-blocks.html)
- [FIS scenarios reference](https://docs.aws.amazon.com/fis/latest/userguide/scenario-library-scenarios.html)
- [Static stability (Fault Isolation Boundaries)](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/static-stability.html)
- [AWS Backup restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html)
