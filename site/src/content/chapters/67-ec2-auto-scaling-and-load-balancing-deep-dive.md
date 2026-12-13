---
section: 67
title: "EC2, Auto Scaling & Load Balancing Deep Dive"
part: "Beyond the Course: Integration & Compute"
kind: concept
status: done
readingTime: 11
lectures: ["Placement groups: cluster, spread, partition", "Enhanced networking: ENA and EFA", "Hibernate, instance store, Nitro System and Nitro Enclaves, IMDSv2", "Capacity Reservations and Capacity Blocks", "Reserved Instances: standard vs convertible, regional vs zonal", "Spot: interruptions, Spot Fleet / EC2 Fleet allocation strategies", "Auto Scaling advanced: lifecycle hooks, warm pools, instance refresh, mixed instances, termination policies", "Scaling policy types: target tracking, step, simple, scheduled, predictive", "Application Auto Scaling (ECS, DynamoDB, Aurora replicas, Lambda)", "ELB advanced: cross-zone, SNI, listener rules, stickiness, deregistration delay", "ALB authentication (Cognito/OIDC), X-Forwarded-For, NLB client IP and static IPs"]
quiz:
  - question: "A company runs a self-managed Cassandra cluster of 60 nodes. Replicas must never share racks, and the database must know which rack each node is on. Which EC2 placement strategy fits?"
    options:
      - "Cluster placement group"
      - "Partition placement group"
      - "Spread placement group"
      - "No placement group, just three Availability Zones"
    answer: 1
    explanation: "Partition placement groups put each partition on its own racks, scale to many instances, and expose the partition number to topology-aware apps like Cassandra. A spread group allows only seven running instances per AZ, so it cannot hold 60 nodes in a few AZs."
  - question: "An ML team needs 16 GPU instances for a 10-day training run that starts in three weeks. They want guaranteed capacity and do not want a long-term commitment. What is the MOST cost-effective option?"
    options:
      - "Reserve an EC2 Capacity Block for ML for the dates"
      - "Buy zonal Reserved Instances for the GPU type"
      - "Request Spot Instances with capacity-optimized allocation"
      - "Create an On-Demand Capacity Reservation today and keep it until the run ends"
    answer: 0
    explanation: "Capacity Blocks reserve GPU instances for a future start date and a short duration, and you pay only for the block. Zonal RIs need a one- or three-year term, Spot can be interrupted mid-training, and an On-Demand Capacity Reservation created today is billed from now even while unused."
  - question: "Instances in an Auto Scaling group take 12 minutes to boot and warm their caches, so traffic spikes cause errors before new capacity is ready. Which change gives faster scale-out at the LOWEST cost?"
    options:
      - "Add a warm pool that keeps pre-initialized instances in the Stopped state"
      - "Raise the group's minimum capacity to cover the peak"
      - "Switch from target tracking to simple scaling"
      - "Shorten the health check grace period"
    answer: 0
    explanation: "A warm pool holds instances that already ran their initialization; Stopped instances cost only their EBS storage and start much faster than a fresh launch. Raising the minimum also works but pays for running instances all day."
  - question: "A stateless batch workload runs on Spot across many instance types. The team wants low cost and as few interruptions as possible with no manual tuning. Which allocation strategy should they choose?"
    options:
      - "lowest-price"
      - "diversified"
      - "prioritized"
      - "price-capacity-optimized"
    answer: 3
    explanation: "price-capacity-optimized picks the pools least likely to be interrupted, then the cheapest among them, and AWS recommends it for most Spot workloads. lowest-price is the CLI default but has the highest interruption risk; prioritized is an On-Demand strategy."
  - question: "An internal web app behind an Application Load Balancer must require sign-in with the company's OIDC identity provider. The team wants the LEAST code change in the app. What should they do?"
    options:
      - "Put API Gateway in front and write a Lambda authorizer"
      - "Enable sticky sessions on the target group"
      - "Add an authenticate-oidc action to the HTTPS listener rule before the forward action"
      - "Add an authenticate-oidc action on an HTTP listener on port 80"
    answer: 2
    explanation: "ALB can run the OIDC login flow itself and pass user claims to targets in headers, so the app needs no login code. The authenticate actions work only on HTTPS listeners, so the port-80 option fails; API Gateway adds a new tier and custom code."
---

## What it is

This chapter collects the EC2, Auto Scaling and Elastic Load Balancing details that appear in SAA-C03 and SAP-C03 questions but not in the course. The basics are elsewhere: instances and pricing in [EC2](/chapters/06-aws-compute-services-amazon-ec2/), ELB types, ASGs and scaling policies in [Auto Scaling](/chapters/26-aws-auto-scaling/), and a hands-on ALB in [Lab 01](/chapters/07-lab-01-build-first-3-tiers-web-application-on-amaz/).

```mermaid
flowchart LR
  P["📍 Where it runs<br/>placement, networking"] --> C["💳 How you get capacity<br/>RI, reservations, Spot"]
  C --> A["📈 How many<br/>ASG + App Auto Scaling"]
  A --> L["⚖️ How traffic arrives<br/>ALB / NLB features"]
```
*Exam questions usually test one of these four layers.*

Use it when: a question mentions HPC latency, rack failure, GPU capacity, Spot interruptions, slow boot times, client IPs or login at the load balancer.

## Key concepts

### Placement groups

```mermaid
flowchart TD
  Q{"What matters most?"} -->|"Lowest latency between nodes"| CL["Cluster<br/>one AZ, close together"]
  Q -->|"Few critical nodes, no shared hardware"| SP["Spread<br/>max 7 running per AZ"]
  Q -->|"Big replicated cluster, rack-aware"| PA["Partition<br/>max 7 partitions per AZ"]
  Q -->|"Microsecond clock accuracy"| PT["Precision time"]
```
*Pick the strategy by failure isolation versus network speed.*

| | Cluster | Spread (rack) | Partition |
|---|---|---|---|
| AZs | One only | Several in a Region | Several in a Region |
| Size | Limited by capacity | 7 running instances per AZ per group | 7 partitions per AZ, instances limited only by account quotas |
| Goal | Throughput, low latency (HPC) | Each instance on its own rack | Each partition on its own racks (HDFS, HBase, Cassandra) |
| Watch out | Insufficient capacity errors | Not for Dedicated Instances | Capacity Reservations do not reserve capacity here |

- Cluster tips from the docs: launch all instances in one request, use one instance type, and reserve capacity with an **On-Demand Capacity Reservation** in the group (zonal RIs cannot target a placement group).
- **Host-level spread** exists only on Outposts. **Precision time** placement groups give access to an enhanced Amazon Time Sync source, at no extra charge.

### Enhanced networking: ENA and EFA

| | ENA | EFA |
|---|---|---|
| What | Elastic Network Adapter: high-bandwidth, low-latency IP networking | ENA features plus an **OS-bypass** interface |
| Traffic | Normal TCP/IP | MPI (HPC) and NCCL (ML) via Libfabric, skipping the kernel |
| Scope | Anywhere | OS-bypass traffic stays inside one AZ |
| Exam keyword | "enhanced networking", "higher PPS" | "tightly coupled HPC", "MPI", "distributed training" |

Combine EFA with a **cluster** placement group for the lowest latency.

### Hibernate, instance store, Nitro, IMDSv2

| Feature | Key facts |
|---|---|
| **Hibernate** | Saves RAM to the **encrypted EBS root volume**, then stops. On start, RAM reloads and processes resume. Enable it at launch. RAM must be under 150 GiB (Linux) or 16 GiB or less (Windows). You pay only for EBS while hibernated. |
| **Instance store** | Disks physically attached to the host. Very fast, but data is lost on stop, hibernate or terminate. Use for caches, scratch and replicated data. |
| **Nitro System** | AWS hardware and a light hypervisor that run current instance generations; many features (EFA, Nitro Enclaves, io2 Multi-Attach) need Nitro instances. |
| **Nitro Enclaves** | An isolated VM carved from the parent instance: no persistent storage, no network, no interactive access. Talks to the parent only over **vsock**. KMS can check its **attestation** before decrypting. Use for PII, keys, payment data. |
| **IMDSv2** | Metadata access needs a session token from a `PUT` request; sessions last up to six hours. Set `HttpTokens=required` to turn off IMDSv1 and block SSRF-style credential theft. AL2023 defaults to IMDSv2 only. |

```bash
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

### Capacity Reservations, Capacity Blocks and Reserved Instances

```mermaid
flowchart TD
  Q{"What do you need?"} -->|"Discount only"| D["Savings Plan or regional RI"]
  Q -->|"Capacity in one AZ, any duration, no term"| ODCR["On-Demand Capacity Reservation"]
  Q -->|"GPUs for days or weeks, future date"| CB["Capacity Block for ML"]
  Q -->|"Discount + capacity, 1 or 3 years"| ZRI["Zonal RI"]
  ODCR -.->|"add discount"| D
```
*Reservations buy certainty; Savings Plans and RIs buy price. You can stack them.*

- **On-Demand Capacity Reservation (ODCR)**: reserves capacity in one AZ, no term. Billed at On-Demand rate **whether used or not**. Savings Plans and regional RIs discount it; zonal RIs do not.
- **Capacity Blocks for ML**: reserve GPU or Trainium instances for a future start (up to eight weeks ahead), 1 to 64 instances per block, durations up to six months, paid upfront. Placed in EC2 UltraClusters. Capacity Blocks do not support placement groups.

| RI choice | Option A | Option B |
|---|---|---|
| Offering class | **Standard**: biggest discount, can modify AZ/size, can sell on the RI Marketplace | **Convertible**: smaller discount, can **exchange** for other families, OS, tenancy |
| Scope | **Regional**: discount in any AZ, instance-size flexibility (Linux, default tenancy), **no capacity reservation** | **Zonal**: one AZ, exact type, **reserves capacity** |

For most new commitments, a [Savings Plan](/chapters/06-aws-compute-services-amazon-ec2/) is simpler than RIs.

### Spot interruptions and fleets

```mermaid
sequenceDiagram
  participant EC2 as ☁️ EC2
  participant ASG as 📈 ASG (Capacity Rebalancing)
  participant I as 🖥️ Spot instance
  EC2->>I: rebalance recommendation (elevated risk)
  ASG->>ASG: launch replacement Spot instance
  ASG->>I: deregister from LB, run terminate hook
  EC2-->>I: 2-minute interruption notice (if it still comes)
```
*Capacity Rebalancing acts on the early signal, before the final two-minute notice.*

- Interruption behavior: **terminate** (default), **stop** or **hibernate**.
- Allocation strategies: **price-capacity-optimized** (recommended for most workloads), **capacity-optimized** (and **-prioritized**) for high cost of interruption, **diversified** across all pools, **lowest-price** (not recommended; highest interruption risk, yet the CLI default).
- Fleet choice per AWS: use an **ASG** first; if you self-manage lifecycle, **EC2 Fleet** (`instant` type for one-shot launches). **Spot Fleet** is a legacy API with no planned investment.

### Auto Scaling advanced

Lifecycle hooks, instance refresh and the five scaling policy types (target tracking, step, simple, scheduled, predictive) are covered in [Auto Scaling](/chapters/26-aws-auto-scaling/). New here:

```mermaid
stateDiagram-v2
  [*] --> WarmPool: pre-initialize (user data, hooks)
  WarmPool --> InService: scale out (fast)
  InService --> WarmPool: scale in (ReuseOnScaleIn)
  InService --> Terminated: scale in (default)
  state WarmPool {
    Stopped
    Running
    Hibernated
  }
```
*A warm pool keeps already-initialized instances ready to join the group.*

- **Warm pools**: pool state `Stopped`, `Running` or `Hibernated`. Warm instances do not count toward scaling metrics. Not supported with instance weighting or Spot in mixed groups. If the pool is empty, launches fall back to a cold start.
- **Mixed instances policy**: several instance types (or **attribute-based** selection by vCPU and memory), an **On-Demand base capacity**, then an **On-Demand percentage above base**; the rest is Spot. Fractions round up in favor of On-Demand.
- **Termination policies** (in order you list): `Default`, `AllocationStrategy`, `OldestLaunchTemplate`, `OldestLaunchConfiguration`, `ClosestToNextInstanceHour`, `NewestInstance`, `OldestInstance`, or a **custom Lambda**. The group always balances AZs first. **Instance scale-in protection** keeps chosen instances.

### Application Auto Scaling

The same policy ideas for resources that are not EC2 groups.

| Resource | What scales |
|---|---|
| ECS service | Task count (target tracking, step, scheduled, predictive) |
| DynamoDB table / GSI | Provisioned read and write capacity |
| Aurora | Number of Aurora Replicas |
| Lambda | Provisioned concurrency |
| Others | Spot Fleet, EMR, ElastiCache, Keyspaces, MSK storage, Neptune, SageMaker, WorkSpaces pools, custom resources |

### ELB advanced

| Feature | ALB | NLB | GWLB |
|---|---|---|---|
| Cross-zone default | Always on at LB level; can turn off per target group | Off; turn on (inter-AZ data charges apply) | Off |
| Multiple TLS certs (SNI) | Yes, certificate list | Yes, TLS listener | n/a |
| Stickiness | Duration cookie `AWSALB` or app cookie | Source IP | Flow-based |
| Client IP to target | `X-Forwarded-For` header | Preserved (see below) | Transparent |
| Static IP | No (use NLB in front or Global Accelerator) | One per AZ, Elastic IP allowed | n/a |

- **Listener rules (ALB)**: conditions on host, path, HTTP header, method, query string, source IP (regex matching is available for host, path and header). Actions: `forward` (to one or weighted target groups), `redirect`, `fixed-response`, `authenticate-cognito`, `authenticate-oidc`, `jwt-validation`.
- **Deregistration delay**: draining time before a target is removed, default 300 seconds. Lower it for short requests so deployments finish faster.
- **SNI** lets one HTTPS/TLS listener serve many domains with different certificates; the default certificate is used when the client sends no hostname.

### ALB authentication and client IPs

```mermaid
sequenceDiagram
  participant U as 👤 Browser
  participant A as ⚖️ ALB (HTTPS)
  participant I as 🔑 Cognito / OIDC IdP
  participant T as 🖥️ Target
  U->>A: GET /app (no session cookie)
  A-->>U: redirect to IdP login
  U->>I: sign in
  I-->>A: authorization code
  A->>I: exchange for tokens + user claims
  A->>T: forward with X-Amzn-Oidc-* headers
```
*The ALB runs the login flow; the app reads user claims from headers.*

- Auth actions work only on **HTTPS** listeners. Session cookie default lifetime is 7 days. `OnUnauthenticatedRequest` can be `authenticate`, `allow` or `deny` (401 for AJAX calls). User pools themselves: [identity deep dive](/chapters/69-identity-deep-dive-iam-federation-cognito-and-dire/).
- **X-Forwarded-For** modes on ALB: `append` (default), `preserve`, `remove`. Also `X-Forwarded-Proto` and `X-Forwarded-Port`.
- **NLB client IP preservation**: always on for UDP and QUIC target groups; for TCP/TLS it is **on for instance targets, off for IP targets** by default. If off, use **Proxy Protocol v2**. Not supported through a transit gateway. With it on, target security groups must allow client IPs.

## X vs Y

| Need | ODCR | Capacity Block | Zonal RI | Savings Plan |
|---|---|---|---|---|
| Capacity guarantee | Yes, one AZ | Yes, GPU/Trainium | Yes, one AZ | No |
| Discount | Only via SP or regional RI | Block price | Yes | Yes |
| Term | None | Up to six months | 1 or 3 years | 1 or 3 years |
| Start | Now or scheduled | Future date, up to 8 weeks ahead | Now | Now |

Pick **ODCR** for DR or launch-day capacity, **Capacity Blocks** for short GPU training, **zonal RI** only for steady, fixed-AZ fleets, and **Savings Plans** for discounts without capacity.

| | Warm pool | Higher minimum | Predictive scaling |
|---|---|---|---|
| Fixes | Slow boot | Slow boot and spikes | Known daily cycles |
| Cost | EBS for stopped instances | Full instance cost | None extra |

## Job notes

- Turn on `HttpTokens=required` in every launch template; check the `MetadataNoToken` CloudWatch metric first to find IMDSv1 callers.
- Spot in an ASG: many instance types, all AZs, price-capacity-optimized, Capacity Rebalancing, and a terminate lifecycle hook to drain work.
- `InsufficientInstanceCapacity` in a cluster group: retry later, try one launch with all instances, or stop and start the whole group so it moves to hardware with room.
- Cross-zone on NLB costs inter-AZ data; keep targets balanced per AZ if you leave it off.
- Security groups on targets behind an NLB with client IP preservation must allow the client CIDRs, not just the NLB.
- Quotas (placement groups, Capacity Blocks per account, ODCRs) change; check the current quota.

**Exam traps**

- "Lowest latency between nodes", "HPC", "MPI" → cluster placement group + EFA.
- "Rack-aware", "HDFS/Cassandra/Kafka" → partition. "Small number of critical instances" → spread (7 per AZ).
- "Preserve memory state", "long boot" → hibernate or ASG warm pool (Hibernated/Stopped).
- "Reserve capacity, no commitment" → On-Demand Capacity Reservation; "GPU for a few weeks, future date" → Capacity Blocks.
- "Change instance family later" → Convertible RI (or Compute Savings Plan). "Capacity + discount in one AZ" → zonal RI.
- "Spot, fewest interruptions" → price-capacity-optimized or capacity-optimized, never lowest-price.
- "Phase out old configuration on scale-in" → `OldestLaunchTemplate` termination policy.
- "Scale DynamoDB / ECS / Aurora replicas / Lambda provisioned concurrency" → Application Auto Scaling.
- "Static IP for an HTTP app" → NLB in front of ALB, or Global Accelerator.
- "Client IP over HTTP" → X-Forwarded-For; "client IP over TCP" → NLB preservation or Proxy Protocol v2.
- "Login without app code" → ALB `authenticate-cognito` / `authenticate-oidc` on HTTPS.
- "Many domains, one load balancer" → SNI certificate list.

## Cheat sheet

- Cluster = one AZ, speed. Spread = 7 running per AZ. Partition = 7 partitions per AZ, rack-aware.
- ENA = fast IP networking; EFA = OS-bypass for MPI/NCCL, one AZ.
- Hibernate: encrypted EBS root, RAM under 150 GiB (Linux), enable at launch.
- Instance store: lost on stop, hibernate, terminate.
- Nitro Enclaves: no network, no disk, vsock, KMS attestation.
- IMDSv2: PUT for token, `HttpTokens=required`.
- ODCR: capacity, no term, billed even if idle. Capacity Blocks: GPU, future date, up to 6 months.
- Regional RI = flexible discount, no capacity. Zonal RI = capacity in one AZ.
- Standard RI sells on Marketplace; Convertible RI exchanges.
- Spot: 2-minute notice, rebalance signal first; price-capacity-optimized; Spot Fleet is legacy.
- Warm pool: Stopped / Running / Hibernated, ReuseOnScaleIn.
- Mixed instances: On-Demand base + % above base + Spot.
- Cross-zone: ALB on, NLB and GWLB off.
- Deregistration delay default 300 s; ALB stickiness cookie `AWSALB`.
- ALB auth needs HTTPS; NLB has static/Elastic IPs per AZ.

## AWS docs

- [Placement strategies for your placement groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-strategies.html)
- [Capacity Blocks for ML](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-blocks.html)
- [Allocation strategies for EC2 Fleet and Spot Fleet](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-fleet-allocation-strategy.html)
- [Warm pools for Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [Authenticate users using an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-authenticate-users.html)
