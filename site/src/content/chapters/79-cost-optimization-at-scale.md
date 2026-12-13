---
section: 79
title: "Cost Optimization at Scale"
part: "Beyond the Course: Migration, Cost, Resilience & AI"
kind: concept
status: done
readingTime: 11
lectures: ["Cost Explorer and forecasting", "AWS Budgets and Budget Actions", "Cost and Usage Report / Data Exports", "Cost allocation tags and Cost Categories", "Consolidated billing: RI/SP sharing and volume tiers", "Savings Plans types vs Reserved Instances", "Spot strategies", "Compute Optimizer and rightsizing", "Cost Anomaly Detection, Pricing Calculator, Billing Conductor", "Storage and data transfer cost levers", "Cost-effective observability", "AI/ML cost: Bedrock on-demand vs batch vs provisioned, prompt caching, SageMaker Savings Plans"]
quiz:
  - question: "A company has 40 accounts in AWS Organizations. Finance wants shared networking and support costs spread across business units in proportion to each unit's spend, visible in Cost Explorer. Which option needs the LEAST operational overhead?"
    options:
      - "Create a Cost Category per business unit and add a split charge rule with the proportional method"
      - "Export CUR 2.0 to S3 and write Athena queries that allocate the shared costs"
      - "Tag every shared resource with all business unit names"
      - "Move shared resources into each business unit's account"
    answer: 0
    explanation: "Cost Categories group accounts, tags and services into business units, and split charge rules allocate shared costs proportionally, evenly or by fixed percentages, all inside Billing and Cost Management. The Athena approach works but is custom code you must maintain."
  - question: "A development team keeps overspending. When their monthly budget hits 100%, the company wants new EC2 launches in that account blocked automatically, without writing code. What should a solutions architect configure?"
    options:
      - "A CloudWatch billing alarm that sends an SNS email"
      - "Cost Anomaly Detection with an alert subscription"
      - "A Lambda function that runs daily and terminates instances"
      - "An AWS Budgets action that applies a restrictive SCP to the account when the threshold is crossed"
    answer: 3
    explanation: "Budget actions can apply an IAM policy or SCP, or stop EC2 and RDS instances, automatically or after approval. A billing alarm or anomaly alert only notifies; nobody is blocked."
  - question: "A company runs steady EC2 workloads that will move from x86 to Graviton next year, and some services will move to Fargate and Lambda. Which commitment gives savings with the MOST flexibility?"
    options:
      - "Standard Reserved Instances, 3-year, All Upfront"
      - "EC2 Instance Savings Plans"
      - "Zonal Reserved Instances"
      - "Compute Savings Plans"
    answer: 3
    explanation: "Compute Savings Plans apply across instance family, size, Region, OS and tenancy, and also to Fargate and Lambda. EC2 Instance Savings Plans lock you to one instance family in one Region, so the Graviton and Fargate moves would fall outside the plan."
  - question: "A nightly job sends 2 million documents to a Bedrock model for summaries. Results are needed by the next morning. Which option is MOST cost-effective?"
    options:
      - "On-demand InvokeModel calls with the Priority service tier"
      - "Provisioned Throughput with a 6-month commitment"
      - "Bedrock batch inference with JSONL input and output in S3"
      - "A SageMaker AI real-time endpoint running the same model"
    answer: 2
    explanation: "Batch inference processes a JSONL file from S3 asynchronously at a lower per-token rate than on-demand for supported models, which fits a deadline of hours. Provisioned Throughput bills every hour of the term, so it wastes money on a job that runs once a night."
  - question: "Thousands of chat requests per hour send the same 20-page policy document plus a short question to a Bedrock model. How can the team cut input token cost and latency with the LEAST change?"
    options:
      - "Switch to the Flex service tier"
      - "Turn on prompt caching with a cache checkpoint after the shared document"
      - "Fine-tune a custom model on the document"
      - "Store the document in a knowledge base and re-index it hourly"
    answer: 1
    explanation: "Prompt caching reuses the repeated prefix, so cache reads are billed at a reduced rate and skip recomputation. Flex lowers price but adds latency, and fine-tuning needs Provisioned Throughput plus training effort."
---

## What it is

Cost optimization at scale means seeing who spends what, stopping surprises early, and paying less for the same work, across many accounts. The tools sit in **AWS Billing and Cost Management**; the savings come from commitments, Spot, rightsizing, and smart storage, transfer and AI choices.

```mermaid
flowchart LR
  S["👀 See<br/>Cost Explorer, CUR 2.0,<br/>tags, Cost Categories"] --> C["🚦 Control<br/>Budgets, actions,<br/>Anomaly Detection"]
  C --> O["✂️ Optimize<br/>SP/RI, Spot, rightsizing,<br/>storage, AI tiers"]
  O --> S
```

*The FinOps loop: visibility first, guardrails second, savings third, then measure again.*

Use it when spend grows faster than the business, or when finance asks "which team spent this?".

Basics already covered: pricing models in [EC2](/chapters/06-aws-compute-services-amazon-ec2/), Database Savings Plans in [caching and migration](/chapters/24-aws-database-caching-and-migration/), transfer cost in [data transfer](/chapters/34-aws-data-transfer/), a first budget in [account setup](/chapters/03-create-and-setup-your-aws-account/), Compute Optimizer and Trusted Advisor in [Lambda and containers](/chapters/08-aws-computes-aws-lambda-and-containers/).

## Key concepts

### See: Cost Explorer, CUR 2.0, tags and Cost Categories

```mermaid
graph LR
  B["🧾 Billing data"] --> CE["📊 Cost Explorer<br/>charts + forecast"]
  B --> DE["📤 Data Exports<br/>CUR 2.0 (SQL select)"]
  DE --> S3["🪣 S3"] --> A["🔎 Athena / QuickSight"]
  T["🏷️ Cost allocation tags"] --> CC["🗂️ Cost Categories<br/>+ split charges"]
  CC --> CE
  CC --> DE
```

*Cost Explorer for quick answers, CUR 2.0 for line-item analysis; tags and Cost Categories label both.*

| Tool | What it gives you | Remember |
|---|---|---|
| **Cost Explorer** | Charts by service, account, tag; forecasts | Forecast uses an 80% prediction interval and needs about one billing cycle of history. Hourly granularity (last 14 days) is a paid option. |
| **Data Exports: CUR 2.0** | Line items (hourly, daily or monthly) delivered to S3 | Fixed schema, nested `resource_tags` and `cost_category` columns, basic SQL to pick columns and filter rows. Extra columns such as `line_item_usage_account_name`. |
| **Cost allocation tags** | Tag keys as cost dimensions | User-defined tag keys must be **activated** in the management account before they appear in billing tools. |
| **Cost Categories** | Rules that map accounts, tags, services to business units | **Split charges** spread shared costs: proportional, fixed %, or even split. |

### Control: Budgets, Budget Actions, Anomaly Detection

```mermaid
sequenceDiagram
  participant B as 💰 AWS Budgets
  participant R as 🔑 Budgets role
  participant O as 🏢 Organizations / IAM
  participant E as 🖥️ EC2 / RDS
  B->>B: actual or forecast crosses threshold
  B->>R: assume role (auto or after approval)
  R->>O: attach deny SCP or IAM policy
  R->>E: or stop instances / run SSM Automation
```

*A budget action turns an alert into a guardrail.*

- **Budget types**: cost, usage, RI utilization or coverage, Savings Plans utilization or coverage. Filter by account, tag, Cost Category, service.
- **Budget actions**: apply an IAM policy, apply an SCP, or target EC2/RDS instances (stop). Run automatically or wait for approval.
- **Cost Anomaly Detection**: machine learning learns normal daily spend per monitor (services, accounts, tags, Cost Categories) and alerts on spikes with root causes. You set alert thresholds in $ and/or %, not the anomaly rule itself.

### Consolidated billing and commitment sharing

```mermaid
flowchart TB
  M["🏦 Management account<br/>one bill"] --- A1["Account A<br/>owns a Savings Plan"]
  M --- A2["Account B"]
  M --- A3["Account C<br/>sharing off"]
  A1 -- "unused discount" --> A2
  A1 -. "not shared" .-x A3
```

*Usage is added up for volume tiers; unused RI/SP discounts flow to other accounts with sharing on.*

- **Volume tiers**: usage from all accounts is combined, so the organization reaches cheaper tiers (for example S3 storage tiers) sooner.
- **Sharing**: on by default. A commitment helps its owner first, then other sharing-enabled accounts, largest discount first. Both owner and receiver need sharing on.
- **Sharing modes** (management account, Billing preferences): open (organization-wide), **prioritized** (a defined group first, then everyone), **restricted** (only the group). Restricting can lower total savings.
- **AWS Billing Conductor**: builds a **pro forma** bill per billing group with your own pricing plans (markup or discount rules) for showback/chargeback. It does not change what AWS charges you.

### Savings Plans vs Reserved Instances

| Commitment | Applies to | Max discount (docs) |
|---|---|---|
| **Compute SP** | EC2 any family, size, Region, OS, tenancy + Fargate + Lambda | up to 66% |
| **EC2 Instance SP** | One instance family in one Region, any size/OS/tenancy | up to 72% |
| **Database SP** | Aurora, RDS, DynamoDB, ElastiCache, DocumentDB, Neptune, Keyspaces, Timestream, DMS, OpenSearch Service (latest generations, also serverless) | up to 35% |
| **SageMaker AI SP** | SageMaker AI instances any family, size, Region, component (notebook, training, inference) | up to 64% |
| **Standard RI** | Fixed instance attributes; can modify AZ, scope, size in family | highest RI discount; can sell on RI Marketplace |
| **Convertible RI** | Exchange for another family, OS, tenancy of equal or higher value | lower; cannot be sold |

- **Zonal RI** = discount plus a capacity reservation in one AZ. **Regional RI** = no reservation, but AZ and size flexibility.
- Need capacity without a commitment? Use **On-Demand Capacity Reservations**, and cover them with a Savings Plan for the discount.
- SP terms cannot change after purchase; buy in layers. Dedicated Instance per-Region fees are not discounted by SP.

### Spot strategies

- Diversify: many instance types (attribute-based selection) across all AZs in an Auto Scaling group **mixed instances policy**.
- Allocation strategy **price-capacity-optimized**: picks low-price pools with the most spare capacity, so fewer interruptions. **lowest-price** ignores capacity and interrupts more.
- **Capacity Rebalancing**: on an EC2 *rebalance recommendation*, start a replacement before the two-minute interruption notice.
- Keep a small On-Demand base (`OnDemandBaseCapacity`) for the minimum the app needs; run the rest on Spot. Deep dive in [Auto Scaling and load balancing](/chapters/67-ec2-auto-scaling-and-load-balancing-deep-dive/).

### Rightsizing, estimating and recommendations

| Tool | Use it for |
|---|---|
| **Compute Optimizer** | Right size and **idle** recommendations (EC2, Auto Scaling groups, EBS, Lambda, ECS on Fargate and more) |
| **Cost Optimization Hub** | One prioritized list across accounts and Regions: rightsizing, idle, SP/RI; removes double-counted savings |
| **Pricing Calculator** | **Workload estimate** (new design, any account) or **bill estimate** (whole org bill including your existing SP/RI) |
| **Savings Plans Purchase Analyzer** | Model coverage and utilization for a chosen hourly commitment |

- Order of work: delete idle, rightsize, then commit. Committing first locks in waste.

### Storage, data transfer and observability levers

| Lever | Why it saves | More |
|---|---|---|
| S3 Lifecycle and Intelligent-Tiering | Move cold objects to cheaper classes automatically | [S3](/chapters/14-aws-storage-services-amazon-s3/), [storage deep dive](/chapters/77-storage-deep-dive-for-the-exams/) |
| gp2 to gp3, delete unattached volumes and old snapshots | Pay for performance you set, not for size | [EBS](/chapters/10-aws-storage-services-aws-ebs/) |
| S3/DynamoDB gateway endpoints instead of NAT | No NAT per-GB processing | [Data transfer](/chapters/34-aws-data-transfer/) |
| Keep chatty tiers in one AZ where HA allows, CloudFront for egress | Cross-AZ and internet egress are billed per GB | [Data transfer](/chapters/34-aws-data-transfer/) |
| CloudWatch Logs **Infrequent Access** log class | Lower ingestion price; no Live Tail, metric filters, subscription filters | [Observability](/chapters/73-operations-and-observability-deep-dive/) |
| Log **retention** set per log group | Default is never expire | |
| Sample traces, drop debug logs in prod, fewer high-cardinality custom metrics | Each custom metric and GB ingested costs money | |

- The log class is chosen at creation; you cannot switch an existing log group.

### AI/ML cost

```mermaid
flowchart TD
  Q{"Bedrock workload?"} -->|"Results can wait hours"| B["📦 Batch inference<br/>JSONL in S3"]
  Q -->|"Interactive, spiky"| OD{"Latency need?"}
  OD -->|"Can wait a bit"| F["Flex tier"]
  OD -->|"Normal"| S["Standard tier"]
  OD -->|"Customer-facing, fast"| P["Priority tier"]
  Q -->|"Steady, mission-critical"| R["Reserved tier<br/>1 or 3 months"]
  Q -->|"Custom / fine-tuned model"| PT["Provisioned Throughput<br/>model units"]
```

*Match the inference option to how urgent and how steady the traffic is.*

| Lever | What it does |
|---|---|
| **Service tiers** | Flex (discount, slower), Standard (default), Priority (premium, fastest), Reserved (reserved tokens-per-minute, 1 or 3 months, overflow to Standard). Set `service_tier` per request. |
| **Batch inference** | Async job over S3 input at a lower per-token rate than on-demand for supported models. |
| **Provisioned Throughput** | Hourly billed model units; no commitment, 1-month or 6-month terms. Required for custom models. Billing runs until you delete it. |
| **Prompt caching** | Cached prefix read at a reduced rate; cache writes can cost more than normal input. Model-specific minimum tokens per checkpoint. |
| **Cross-Region inference** | Geographic or global profiles add throughput at no routing charge; priced from the source Region. |
| **Application inference profiles** | Tag a profile per team or app; tags flow to Cost Explorer and CUR. |
| **SageMaker AI** | SageMaker AI Savings Plans; serverless or async endpoints (async scales to zero) for idle-heavy traffic. See [GenAI architectures](/chapters/81-generative-ai-and-ml-architectures/). |

- Also cheaper: a smaller model when quality allows, shorter prompts, capped output tokens. Check [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) for current rates.

## X vs Y

| Need | Cost Explorer | AWS Budgets | Cost Anomaly Detection | CUR 2.0 |
|---|---|---|---|---|
| Ad hoc "what did we spend" | ✅ | | | ✅ (SQL) |
| Alert at a fixed $ or % of plan | | ✅ | | |
| Automatic enforcement | | ✅ (actions) | | |
| Spot unusual spikes without thresholds | | | ✅ | |
| Line-item detail for BI and chargeback | | | | ✅ |

| | Savings Plans | Reserved Instances |
|---|---|---|
| Commit to | $/hour | instance attributes |
| Flexibility | Compute SP is widest | Convertible exchange only |
| Capacity reservation | No | Zonal RI only |
| Covers Lambda/Fargate | Compute SP | No |
| Resell | No | Standard RI on Marketplace |

Pick **Savings Plans** for most new compute commitments. Pick **zonal RIs** or **Capacity Reservations** when you must guarantee capacity in an AZ, and RIs for services that SP do not cover (check the docs per service).

## Job notes

- Turn on Cost Explorer, activate tag keys and enable Compute Optimizer for the whole organization on day one; history makes later recommendations possible.
- Put an SCP or tag policy in place so new resources carry `cost-center` and `owner` tags.
- Buy commitments centrally in the management or a dedicated account and watch utilization and coverage budgets.
- Cost traps: forgotten Provisioned Throughput, NAT data processing, idle load balancers, unexpired snapshots, never-expire log groups, cross-Region replication you no longer need.

**Exam traps**

- "Chargeback / showback with custom rates" → **Billing Conductor**.
- "Shared cost split across teams" → **Cost Categories split charges**.
- "Block spend when budget exceeded" → **Budget actions** (SCP/IAM policy, stop EC2/RDS).
- "Unexpected spike, no fixed threshold" → **Cost Anomaly Detection**.
- "Line-item analysis in Athena" → **Data Exports CUR 2.0** to S3.
- "Workload moves between EC2, Fargate, Lambda" → **Compute Savings Plans**.
- "Must reserve capacity in an AZ" → **zonal RI** or **On-Demand Capacity Reservation**, not Savings Plans.
- "Stateless, fault-tolerant, cheapest" → **Spot** with price-capacity-optimized and many types.
- "Overnight Bedrock job" → **batch inference**; "repeated long context" → **prompt caching**.

## Cheat sheet

- See: Cost Explorer (forecast), CUR 2.0 via Data Exports, activated tags, Cost Categories.
- Control: Budgets (cost, usage, RI/SP utilization and coverage), Budget actions, Anomaly Detection.
- Org: combined volume tiers; RI/SP sharing on by default; open, prioritized or restricted modes.
- SP types: Compute 66%, EC2 Instance 72%, Database 35%, SageMaker AI 64% (max, per docs).
- RI: Standard (sell, modify) vs Convertible (exchange). Zonal = capacity.
- Spot: diversify, price-capacity-optimized, Capacity Rebalancing.
- Order: kill idle, rightsize, then commit.
- Bedrock: Flex/Standard/Priority/Reserved tiers, batch, Provisioned Throughput, prompt caching, application inference profiles for tags.

## AWS docs

- [Savings Plans types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html)
- [Reserved Instances and Savings Plans discount sharing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ri-turn-off.html)
- [Migrating from CUR to Data Exports CUR 2.0](https://docs.aws.amazon.com/cur/latest/userguide/dataexports-migrate.html)
- [Bedrock service tiers](https://docs.aws.amazon.com/bedrock/latest/userguide/service-tiers-inference.html)
- [Bedrock Provisioned Throughput](https://docs.aws.amazon.com/bedrock/latest/userguide/prov-throughput.html)
