---
section: 73
title: "Operations & Observability Deep Dive"
part: "Beyond the Course: Operations, Networking & Storage"
kind: concept
status: done
readingTime: 11
lectures: ["Systems Manager: Run Command, State Manager, Inventory, Fleet Manager", "Patch Manager and maintenance windows", "Automation runbooks, OpsCenter, Incident Manager", "CloudWatch Logs advanced: Logs Insights, metric filters, subscription filters, log classes, retention", "CloudWatch metrics and alarms advanced: EMF, high resolution, composite alarms, anomaly detection, metric streams", "CloudWatch Synthetics and RUM", "Container Insights, Lambda Insights, Application Signals, Contributor Insights", "Cross-account observability", "AWS X-Ray and AWS Distro for OpenTelemetry", "Amazon Managed Service for Prometheus and Amazon Managed Grafana", "CloudTrail advanced: organization trail, data events, Insights, Lake, log file validation", "Event-driven auto-remediation", "Cost-effective observability"]
quiz:
  - question: "A company runs 2,000 EC2 instances (Linux and Windows) across 40 accounts in AWS Organizations. They need scheduled OS patching with compliance reporting in every account and Region. Which option has the LEAST operational overhead?"
    options:
      - "Create a Systems Manager Quick Setup patch policy that targets the organization"
      - "Write a Run Command script and run it from each account with EventBridge Scheduler"
      - "Bake new AMIs monthly and replace every instance manually"
    answer: 0
    explanation: "Patch policies in Quick Setup are the recommended way to patch across accounts and Regions with one configuration and central compliance. Per-account Run Command scripts work but must be built, scheduled and reported on in every account and Region."
  - question: "An application writes 5 TB of debug logs per month. They are kept for one year for audits and queried a few times a month with Logs Insights; no alarms or real-time processing are needed. How can ingestion cost be reduced with the LEAST change?"
    options:
      - "Create new log groups with the Essentials (formerly Infrequent Access) log class and send the logs there"
      - "Switch the existing log groups to the Essentials log class"
      - "Turn on high-resolution metrics for the log groups"
    answer: 0
    explanation: "Essentials has a lower ingestion price and still supports Logs Insights, which fits audit-only logs. The class is chosen when a log group is created and cannot be changed later, so existing groups cannot be switched."
  - question: "Operations engineers need to search metrics, logs and traces from 60 workload accounts in one central account, and new accounts should be included automatically. What should they do?"
    options:
      - "Set up CloudWatch cross-account observability with a monitoring account and link source accounts through AWS Organizations"
      - "Create subscription filters in every account that stream logs to a Kinesis data stream in the central account"
      - "Export all logs to a central S3 bucket and query them with Athena"
    answer: 0
    explanation: "Cross-account observability links source accounts to a sink in a monitoring account and covers metrics, logs and traces; linking through Organizations includes new accounts. Subscription filters move only logs and need setup in each account."
  - question: "Auditors require proof that CloudTrail log files delivered to S3 were not modified or deleted after delivery. What should the team enable?"
    options:
      - "CloudTrail log file integrity validation"
      - "S3 Versioning on the trail bucket"
      - "CloudTrail Insights events"
    answer: 0
    explanation: "Integrity validation writes signed hourly digest files with hashes of each log file, so you can prove whether a file changed or is missing. Versioning keeps old copies but proves nothing about tampering, and Insights detects unusual API activity."
  - question: "Security groups that allow SSH from 0.0.0.0/0 must be fixed automatically in all accounts, and the team wants a compliance history. Which solution has the LEAST operational overhead?"
    options:
      - "A nightly Lambda function in each account that scans and edits security groups"
      - "An AWS Config managed rule for unrestricted SSH, deployed in a conformance pack with automatic remediation using a Systems Manager Automation runbook"
      - "A CloudWatch alarm on VPC Flow Logs that emails the network team"
    answer: 1
    explanation: "Config detects the change, records compliance over time and runs the remediation runbook automatically; a conformance pack deploys it org-wide. A nightly Lambda is custom code, leaves a gap of hours and keeps no compliance history."
---

## What it is

Operations and observability is how you **see** a running system (metrics, logs, traces, audit events) and **act** on it (patch, fix, remediate) across many accounts. The basics (metrics, alarms, logs, the agent, CloudTrail event history) are in [CloudWatch and CloudTrail](/chapters/28-aws-monitoring-amazon-cloudwatch-and-aws-cloudtrai/); Session Manager is in [EC2](/chapters/06-aws-compute-services-amazon-ec2/).

```mermaid
flowchart LR
  APP["📦 Apps + hosts"] -->|"agent / ADOT"| CW["📈 CloudWatch metrics + logs"]
  APP -->|traces| XR["🧵 X-Ray"]
  APP -->|Prometheus| AMP["🔥 Managed Prometheus"]
  API["🕵️ CloudTrail"] --> EB["⚡ EventBridge"]
  CW -->|alarm| EB
  EB --> SSM["🔧 SSM Automation"]
  AMP --> AMG["📊 Managed Grafana"]
```
*Collect, store, analyze, then act automatically.*

Use it when: you run production and must detect, explain and fix problems before users notice.

## Key concepts

### Systems Manager for fleets

Prerequisites for a **managed node**: SSM Agent, an instance profile with `AmazonSSMManagedInstanceCore`, and a network path to Systems Manager (internet or VPC endpoints). On-premises servers join through hybrid activations.

| Capability | Does | Example |
|---|---|---|
| Run Command | Runs a document on many nodes now, with rate and error limits | Restart a service on 300 instances |
| State Manager | Keeps nodes in a defined state on a schedule | Agent always installed and configured |
| Inventory | Collects software, files, network config | Which hosts run an old OpenSSL? |
| Fleet Manager | Console UI for nodes: files, processes, users, logs | Browse a server without SSH |
| Session Manager | Shell without inbound ports | See chapter 06 |

### Patch Manager and maintenance windows

```mermaid
flowchart LR
  BL["📋 Patch baseline"] --> POL["🗂️ Patch policy (Quick Setup)"]
  POL --> MW["⏰ Schedule / maintenance window"]
  MW --> RUN["AWS-RunPatchBaseline: Scan or Install"]
  RUN --> COMP["✅ Patch compliance report"]
```
*Baseline says which patches; the policy says where and when.*

- **Patch baseline**: approval rules (for example classification and days after release), approved or rejected patch lists. AWS provides default baselines per OS.
- **Patch policies** (Quick Setup) are the AWS-recommended way: one policy targets the whole organization, OUs, Regions or tags. The older method uses patch groups (a tag) plus maintenance windows.
- **Maintenance window**: a schedule, a duration and a cutoff time; register targets and tasks (Run Command, Automation, Lambda, Step Functions). Use separate windows so not all servers reboot at once.

### Automation, OpsCenter, Incident Manager

- **Automation runbooks**: multi-step documents (AWS-owned such as `AWS-CreateImage`, `AWS-ResizeInstance`, or your own). Can include approval steps, run across accounts and Regions, and are the remediation engine for Config.
- **OpsCenter**: collects **OpsItems** from CloudWatch alarms, EventBridge and Config, shows related resources, and lets you run the associated runbook from the item.
- **Incident Manager**: closed to new customers since November 7, 2025, with no new features; existing customers keep using it. Change Manager was moved to maintenance on the same date. Do not design new solutions on them.

### CloudWatch Logs advanced

```mermaid
flowchart LR
  LG["📜 Log group"] --> MF["Metric filter → alarm"]
  LG --> SF["Subscription filter"]
  SF --> KDS["Kinesis Data Streams"]
  SF --> FH["Firehose → S3 / OpenSearch"]
  SF --> L["λ Lambda"]
  SF --> X["Cross-account destination"]
  LG --> LI["🔎 Logs Insights"]
  LG --> S3["🪣 Export to S3 (batch)"]
```
*Metric filters create numbers, subscription filters stream events in near real time.*

| Log class | Standard | Essentials (formerly Infrequent Access) |
|---|---|---|
| Ingestion price | Higher | Lower (check pricing) |
| Logs Insights, KMS, cross-account | Yes | Yes |
| Metric filters, subscription filters, Live Tail, export | Yes | No |
| Change later | Class is fixed at log group creation | Same |

- API values `INFREQUENT_ACCESS` and `ESSENTIALS` both work; read APIs return `ESSENTIALS` from December 2026.
- **Retention** is per log group, from 1 day to 10 years, or never expire (the default).
- Account-level subscription filter policies can stream every log group in an account to a central destination.

### Metrics and alarms advanced

| Feature | What it gives you |
|---|---|
| **EMF** (embedded metric format) | Write structured JSON logs; CloudWatch extracts metrics. No `PutMetricData` calls, good for Lambda |
| **High resolution** | Custom metrics stored at 1 second; alarms at 10 s or 30 s periods cost more |
| **Composite alarm** | AND / OR / NOT of other alarms: one page instead of ten. **Action suppression** mutes it during maintenance |
| **Anomaly detection** | Model learns a band of expected values; alarm when outside the band |
| **Metric streams** | Near-real-time stream of metrics through Firehose to S3 or a partner tool |

```mermaid
flowchart LR
  A1["CPU > 80%"] --> C{"Composite: A1 AND A2"}
  A2["p99 latency > 1 s"] --> C
  C -->|ALARM| SNS["📧 One page"]
```
*Composite alarms cut noise by paging only when symptoms combine.*

### Synthetics, RUM and the Insights family

| Tool | Watches | How |
|---|---|---|
| **Synthetics canaries** | Endpoints and APIs, even with no traffic | Scheduled scripts that act like a user |
| **RUM** | Real browser sessions | JavaScript snippet in your web app: load time, errors |
| **Container Insights** | ECS, EKS, Kubernetes on EC2 | Cluster, service, task and pod metrics and logs |
| **Lambda Insights** | Lambda system metrics (memory, CPU, cold starts) | Lambda extension layer |
| **Application Signals** | APM: latency, errors, faults, call volume, service map, **SLOs** | Auto-instrumentation via CloudWatch agent / ADOT; Java, Python, Node.js, .NET on EKS, ECS, EC2 |
| **Contributor Insights** | Top-N contributors in logs (top IPs, worst URLs) | Rules on log groups; charged per matched event |

### Cross-account observability

```mermaid
flowchart LR
  S1["🏢 Source account A"] -->|link| SINK["🔗 Sink"]
  S2["🏢 Source account B"] -->|link| SINK
  SINK --> MON["📊 Monitoring account"]
```
*Source accounts own links; the monitoring account owns the sink (one per Region).*

- Shares metrics (all or chosen namespaces), log groups (all or filtered), X-Ray traces, Application Signals services and SLOs, Application Insights apps, Internet Monitor monitors.
- Works **within a Region**; link through Organizations so new accounts join automatically. API name: Observability Access Manager (OAM).

### X-Ray and AWS Distro for OpenTelemetry

- **X-Ray** stores traces (segments, subsegments), draws the service map and finds slow or failing calls. Sampling controls cost.
- The **X-Ray SDKs and daemon entered maintenance mode on February 25, 2026** (security fixes only). The X-Ray service itself stays supported. New instrumentation should use **OpenTelemetry**: **ADOT** (AWS Distro for OpenTelemetry) SDKs and collector, or the CloudWatch agent.
- ADOT collector can send traces to X-Ray, metrics to CloudWatch or Managed Prometheus: one agent, many backends.

### Managed Prometheus and Managed Grafana

| | Amazon Managed Service for Prometheus | Amazon Managed Grafana |
|---|---|---|
| Is | Prometheus-compatible metrics store | Managed Grafana dashboards |
| Ingest / query | Remote write from Prometheus or ADOT; query with PromQL | Data sources: Managed Prometheus, CloudWatch, X-Ray, OpenSearch and more |
| Typical | EKS and Kubernetes metrics | Shared dashboards across teams and accounts |
| Users | IAM | IAM Identity Center or SAML IdP |

### CloudTrail advanced

| Feature | Key facts |
|---|---|
| **Organization trail** | Created in management (or delegated admin) account; logs every member account; members cannot change it |
| **Data events** | S3 object, Lambda invoke, DynamoDB item level and more; opt-in, filter with advanced event selectors |
| **Insights events** | Unusual **write** API call rate or API **error** rate versus baseline; first events can take up to 36 hours |
| **CloudTrail Lake** | SQL over event data stores. **Closed to new customers since May 31, 2026**; AWS recommends CloudWatch for new setups |
| **Log file integrity validation** | Hourly signed **digest files** with hashes; verify with `aws cloudtrail validate-logs` |

Trails, Insights and aggregated events are not affected by the Lake change.

### Event-driven auto-remediation

```mermaid
sequenceDiagram
  participant U as 👤 User
  participant CT as CloudTrail
  participant EB as EventBridge rule
  participant SSM as SSM Automation
  participant SNS as SNS
  U->>CT: AuthorizeSecurityGroupIngress 0.0.0.0/0
  CT->>EB: API event
  EB->>SSM: Start remediation runbook
  SSM->>SSM: Revoke the rule
  SSM->>SNS: Notify security team
```
*Detect from the API event, fix in seconds, tell a human.*

- Sources: CloudTrail API events, Config compliance changes, GuardDuty findings, Health events, alarms.
- Targets: SSM Automation (no code), Lambda (custom logic), Step Functions (multi-step with approval).
- Config rule + automatic remediation adds a compliance history; see [Governance at scale](/chapters/72-governance-at-scale-organizations-control-tower-co/).

### Cost-effective observability

- Set retention on every log group; use Essentials for audit-only logs; archive to S3 for years.
- Prefer EMF or metric filters over thousands of `PutMetricData` calls; avoid high resolution unless sub-minute matters.
- Sample traces; scope Logs Insights queries to the needed groups and time range.
- Enable CloudTrail data events only for the buckets and functions you must audit; the first copy of management events is free.
- More levers in [Cost optimization at scale](/chapters/79-cost-optimization-at-scale/).

## X vs Y

| Need | Pick | Not |
|---|---|---|
| Logs to another system in near real time | Subscription filter | Export to S3 (batch) |
| Alert only when several symptoms combine | Composite alarm | Many single alarms |
| Seasonal metric, no fixed threshold | Anomaly detection | Static threshold |
| Test a login flow every 5 minutes | Synthetics canary | RUM (needs real users) |
| Real user page load times | RUM | Canary |
| Kubernetes metrics in PromQL | Managed Prometheus + Grafana | Container Insights alone |
| APM with SLOs, no code changes | Application Signals | Hand-written X-Ray SDK code |
| One pane for many accounts | Cross-account observability | Per-account dashboards |

Pick **CloudWatch-native** tools when you want least overhead on AWS. Pick **Prometheus/Grafana/OpenTelemetry** when teams already use open-source tooling or run multi-cloud.

## Job notes

- Missing managed node? Check agent, instance profile and outbound route (or `ssm`, `ssmmessages`, `ec2messages` endpoints).
- Patch in waves: dev first, then production in a separate window.
- Every alarm needs an owner and an SNS topic; use composite alarms to stop alert fatigue.
- Put the organization trail bucket in the Log Archive account with validation on and a restrictive bucket policy.
- Retired or closed as of December 2026: Incident Manager and Change Manager (no new customers), CloudTrail Lake (no new customers), X-Ray SDKs/daemon (maintenance).

**Exam traps**
- "Patch across organization, least effort" → Patch Manager patch policy (Quick Setup).
- "Run a script on many instances, no SSH" → Run Command; "keep configuration enforced" → State Manager.
- "Real-time log processing / ship to OpenSearch or another account" → subscription filter; "cheap, rarely queried logs" → Essentials class at creation.
- "Sub-minute metrics" → high-resolution custom metric. "Reduce alarm noise" → composite alarm.
- "Prove logs not tampered" → log file integrity validation.
- "Unusual API activity" → CloudTrail Insights (not GuardDuty, which is threat detection).
- "Central monitoring account" → cross-account observability (OAM).
- "Automatically fix non-compliant resource" → Config rule + SSM Automation remediation, or EventBridge → Automation.

## Cheat sheet

- SSM: Run Command (now), State Manager (always), Inventory (what is installed), Fleet Manager (UI), Patch Manager (baselines + patch policies), Automation (runbooks), OpsCenter (OpsItems).
- Logs: Insights = query; metric filter = numbers; subscription filter = stream (Kinesis, Firehose, Lambda, cross-account).
- Log classes: Standard vs Essentials (formerly Infrequent Access), fixed at creation.
- Metrics: EMF, 1 s high resolution, composite alarms, anomaly detection, metric streams.
- Synthetics = robots; RUM = real users; Application Signals = APM + SLOs.
- Cross-account observability: source → link → sink → monitoring account, per Region.
- X-Ray SDKs in maintenance; use ADOT / OpenTelemetry.
- AMP = PromQL store; AMG = Grafana with Identity Center.
- CloudTrail: org trail, data events opt-in, Insights, digest-file validation; Lake closed to new customers.

## AWS docs

- [Patch policy configurations in Quick Setup](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager-policies.html)
- [CloudWatch Logs log classes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html)
- [CloudWatch cross-account observability](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account.html)
- [Migrating from X-Ray instrumentation to OpenTelemetry](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html)
- [CloudTrail Lake availability change](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html)
