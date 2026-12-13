---
section: 61
title: "Amazon EKS & Containers Deep Dive"
part: "Beyond the Course: Containers & Data"
kind: concept
status: done
readingTime: 11
lectures: ["EKS architecture: control plane and data plane", "Node options: managed node groups, self-managed nodes, Fargate profiles, EKS Auto Mode", "Scaling pods and nodes: HPA, Karpenter, Cluster Autoscaler", "Ingress with the AWS Load Balancer Controller (ALB/NLB)", "Pod permissions: EKS Pod Identity vs IRSA", "Persistent storage for pods: EBS and EFS CSI drivers", "Hybrid containers: EKS Anywhere, EKS Distro, EKS Hybrid Nodes, ECS Anywhere", "Service-to-service: ECS Service Connect and Amazon VPC Lattice", "Amazon ECR: image scanning, lifecycle policies, replication, signing", "AWS App Runner", "Container Insights monitoring", "Multi-cluster HA and DR for containers", "ECS vs EKS vs App Runner vs Lambda"]
quiz:
  - question: "A platform team runs 40 EKS clusters and wants pods to get AWS credentials without creating an IAM OIDC provider per cluster or editing role trust policies each time a cluster is added. What should they use?"
    options:
      - "EKS Pod Identity associations"
      - "IAM roles for service accounts (IRSA)"
      - "The node instance role with IMDS open to pods"
      - "Long-lived access keys stored in Kubernetes Secrets"
    answer: 0
    explanation: "Pod Identity trusts the pods.eks.amazonaws.com service principal once, so the same role works in every cluster with no OIDC provider. IRSA needs an OIDC provider per cluster and a trust-policy update for each new cluster, which is the overhead they want to avoid."
  - question: "An EKS workload's nodes are added slowly and many node groups exist only to offer different instance types. The team wants faster, cheaper node scaling with LEAST node-group management. What should they adopt?"
    options:
      - "Cluster Autoscaler with one more node group per instance type"
      - "Horizontal Pod Autoscaler only"
      - "A scheduled scaling action on each Auto Scaling group"
      - "Karpenter (or EKS Auto Mode, which runs a managed Karpenter)"
    answer: 3
    explanation: "Karpenter launches right-sized instances directly from pending pod needs, with no node groups to maintain. Cluster Autoscaler only adjusts the desired count of existing Auto Scaling groups, so it keeps the node-group sprawl."
  - question: "Pods on EKS Fargate in three AZs must share the same files with read-write access. Which storage works?"
    options:
      - "Amazon EBS volumes through the EBS CSI driver"
      - "Instance store volumes"
      - "Amazon EFS through the EFS CSI driver"
      - "An EBS Multi-Attach io2 volume"
    answer: 2
    explanation: "EFS is a regional, multi-AZ file system that many pods can mount at once, and it works with Fargate pods. EBS volumes cannot be mounted to Fargate pods and are tied to one AZ."
  - question: "A company must run Kubernetes on servers in its own data center, while AWS manages the Kubernetes control plane. Which option fits?"
    options:
      - "Amazon EKS Anywhere"
      - "Amazon EKS Hybrid Nodes"
      - "Amazon EKS Distro"
      - "Amazon ECS Anywhere"
    answer: 1
    explanation: "Hybrid Nodes attach on-premises machines as nodes of an EKS cluster whose control plane runs in AWS. With EKS Anywhere the customer hosts and manages the control plane on premises, which the requirement rules out."
  - question: "A new team wants to deploy a containerized web API with HTTPS, a load balancer and auto scaling, with the LEAST operational overhead, starting today. What should they use?"
    options:
      - "AWS App Runner"
      - "Amazon ECS Express Mode on Fargate"
      - "A self-managed Kubernetes cluster on EC2"
      - "Amazon EKS with self-managed nodes"
    answer: 1
    explanation: "ECS Express Mode needs only an image and two roles, then creates the Fargate service, ALB with HTTPS, and auto scaling. App Runner stopped accepting new customers on April 30, 2026, so a new team cannot sign up."
---

## What it is

**Amazon EKS** runs the Kubernetes **control plane** for you (API server, scheduler, etcd). You choose how to run the **data plane**: the worker nodes where pods run. This chapter goes past the ECS vs EKS basics in [chapter 8](/chapters/08-aws-computes-aws-lambda-and-containers/) and the ECS lab in [chapter 9](/chapters/09-lab-02-build-your-first-container-cluster-with-ama/).

```mermaid
flowchart LR
  U["👤 kubectl / CI"] --> API["EKS API endpoint (NLB)"]
  subgraph AWS_VPC["EKS-managed VPC"]
    API --> CP["API servers (2+ AZs)"]
    CP --> ETCD["etcd (3 AZs)"]
  end
  CP -->|"ENIs in your subnets"| DP
  subgraph DP["Your VPC: data plane"]
    N1["🖥️ EC2 nodes"]
    N2["Fargate pods"]
    N3["Auto Mode nodes"]
  end
```

*AWS runs a single-tenant control plane across AZs; your pods run on nodes in your VPC.*

Use it when you want Kubernetes APIs and tools (Helm, operators, GitOps) or need to run the same platform in many places.

## Key concepts

### Architecture

- The control plane is per cluster: at least two API server nodes in different AZs and etcd across three AZs. AWS replaces unhealthy control-plane nodes.
- The API endpoint can be **public**, **private** (reached through EKS-managed ENIs in your VPC), or both.
- You pay a per-cluster fee plus the compute for nodes. Check the [EKS pricing page](https://aws.amazon.com/eks/pricing/).

### Node options

| Option | Who manages nodes | Good for | Watch out |
|---|---|---|---|
| **Managed node groups** | EKS creates an ASG, picks EKS AMIs, does rolling updates and drains | Default EC2 choice | Only part of the launch template can be customized |
| **Self-managed nodes** | You: AMI, bootstrap, upgrades | Custom kernels, special AMIs | You own patching and lifecycle hooks |
| **Fargate profiles** | AWS, each pod in its own compute boundary | No nodes at all, small teams | No DaemonSets, no privileged pods, no EBS volumes |
| **EKS Auto Mode** | AWS: compute, storage, load balancers, OS patching | Least operations on EC2 | Extra charge per managed instance on top of EC2 (check pricing); nodes are replaced on a max lifetime |

- **Auto Mode** bundles managed versions of Karpenter, the VPC CNI, CoreDNS, the EBS CSI controller and the AWS Load Balancer Controller. Nodes are immutable and patched by AWS (default max lifetime 14 days, configurable up to 21 per the launch blog).
- A **Fargate profile** selects pods by namespace and labels; matching pods run on Fargate.

### Scaling pods and nodes

```mermaid
flowchart LR
  M["📈 CPU / custom metric"] --> HPA["HPA: more pod replicas"]
  HPA --> P["⏳ Pending pods"]
  P --> K["Karpenter: launch right-sized EC2"]
  P --> CA["Cluster Autoscaler: raise ASG desired"]
  K --> N["🖥️ New node"]
  CA --> N
```

*HPA scales pods; Karpenter or Cluster Autoscaler adds nodes when pods cannot be scheduled.*

| Tool | Scales | How |
|---|---|---|
| **HPA** (Horizontal Pod Autoscaler) | Pod replicas | Kubernetes object, watches metrics (needs Metrics Server) |
| **Cluster Autoscaler** | Nodes | Changes the desired count of existing ASGs within their min/max |
| **Karpenter** | Nodes | No node groups; reads pending pods and calls EC2 directly with many instance types, Spot and On-Demand |

- Karpenter bin-packs and consolidates, so it usually saves money and avoids node-group sprawl. Auto Mode runs it for you.

### Ingress with the AWS Load Balancer Controller

| Kubernetes object | AWS load balancer created |
|---|---|
| `Ingress` | Application Load Balancer (HTTP routing by path/host) |
| `Service` type `LoadBalancer` | Network Load Balancer (TCP/UDP) |
| `Gateway` (Gateway API, controller 2.14.0+) | Application Load Balancer |

- Target type **IP** sends traffic straight to pod IPs; it is required for Fargate pods. **Instance** targets go through node ports.
- `TargetGroupBinding` attaches pods to an ALB/NLB target group you created outside Kubernetes (useful for blue/green).

### Pod permissions: Pod Identity vs IRSA

```mermaid
sequenceDiagram
  participant Pod as 📦 Pod (service account)
  participant Agent as Pod Identity Agent
  participant EKS as EKS Auth API
  participant STS as AWS STS
  Pod->>Agent: SDK asks for credentials
  Agent->>EKS: AssumeRoleForPodIdentity
  EKS->>STS: assume mapped IAM role
  STS-->>Pod: temporary credentials
```

*Pod Identity: an association maps (cluster, namespace, service account) to an IAM role.*

| | IRSA | EKS Pod Identity |
|---|---|---|
| Trust | OIDC provider per cluster in the role trust policy | Service principal `pods.eks.amazonaws.com`, set once |
| New cluster | Update every role trust policy | Create an association; role unchanged |
| Session tags | No | Yes (one role, ABAC by tags) |

- Both beat the node role: block pod access to IMDS so pods cannot borrow node credentials.

### Persistent storage: CSI drivers

| Driver | Storage | Access | AZ | Fargate |
|---|---|---|---|---|
| **EBS CSI** | Block volume | One node (ReadWriteOnce) | Single AZ | No |
| **EFS CSI** | NFS file system | Many pods (ReadWriteMany) | Multi-AZ | Yes |

- Auto Mode includes its own EBS provisioner (`ebs.csi.eks.amazonaws.com`); you do not install the EBS CSI add-on there.
- A pod with an EBS volume is pinned to that volume's AZ. Use EFS when pods move across AZs or share files.

### Hybrid containers

```mermaid
flowchart TD
  Q{"Where is the control plane?"} -->|"AWS Region"| HN["EKS Hybrid Nodes: your servers join an EKS cluster"]
  Q -->|"Your data center"| EA["EKS Anywhere: AWS-supported tooling, you run everything"]
  Q -->|"DIY anywhere"| ED["EKS Distro: the open-source Kubernetes build EKS uses"]
  Q2{"ECS shop?"} --> ECSA["ECS Anywhere: register on-prem servers to an ECS cluster"]
```

*Pick by who runs the control plane and which orchestrator you already use.*

- **Hybrid Nodes**: billed per vCPU-hour while attached; needs network connectivity (VPN or Direct Connect) to the Region. EBS CSI does not work on hybrid nodes.
- **EKS on Outposts**: AWS-managed hardware on premises with EKS on top.

### Service-to-service traffic

| | ECS Service Connect | Amazon VPC Lattice |
|---|---|---|
| Scope | ECS services, same or other clusters/VPCs in one Region | Any compute (EC2, ECS, EKS, Lambda) across VPCs and accounts |
| How | Short names + an agent in each task; ECS handles discovery | Service network; managed L7 proxy, path/header routing, weighted targets |
| Auth | Network-level | IAM auth policies per service and service network; share via AWS RAM |
| Cost | Check pricing | Separate VPC Lattice charges; check pricing |

### Amazon ECR

- **Scanning:** *Basic* (on push or manual) or *Enhanced* (Amazon Inspector, continuous or on push; findings update as new CVEs appear). Scan events go to EventBridge.
- **Lifecycle policies:** expire images by age or count, e.g. keep the last 20 tagged images.
- **Replication:** cross-Region and cross-account, with filters by repository prefix. Pull from a local copy for DR and speed.
- **Signing:** with AWS Signer. *Managed signing* signs on push automatically; *manual signing* uses the Notation CLI. Verify at deploy time (for example with an admission controller).

### AWS App Runner (status change)

- App Runner deployed source code or an image to a scaled HTTPS web service. As of **April 30, 2026 it accepts no new customers**; existing services keep running but get no new features.
- AWS recommends **Amazon ECS Express Mode**: give an image, a task execution role and an infrastructure role, and ECS creates a Fargate service, ALB with HTTPS, auto scaling, alarms and logs.

### Container Insights

- CloudWatch **Container Insights** collects CPU, memory, disk, network and restart metrics for ECS, EKS and Fargate.
- **Enhanced observability** adds container-level metrics, kube-state and control-plane metrics. On EKS install the **CloudWatch Observability add-on**; on ECS flip a cluster or account setting.

### Multi-cluster HA and DR

```mermaid
flowchart LR
  R53["🌐 Route 53 / Global Accelerator"] --> A["EKS cluster A (Region 1)"]
  R53 --> B["EKS cluster B (Region 2)"]
  GIT["📜 Git (GitOps)"] --> A
  GIT --> B
  ECR1["ECR Region 1"] -.->|replication| ECR2["ECR Region 2"]
  BK["AWS Backup: cluster state + PVs"] -.->|cross-Region copy| B
```

*Treat clusters as cattle: rebuild from code, replicate images, back up state.*

- Inside a Region: spread nodes over 3 AZs, set pod topology spread and PodDisruptionBudgets.
- Across Regions: deploy the same manifests to two clusters, replicate ECR, and fail over with DNS. Data stores need their own replication (see [chapter 53](/chapters/53-aws-disaster-recovery/)).
- **AWS Backup** supports EKS: one composite recovery point holds cluster state and persistent volumes (EBS, EFS, S3), and can be copied across Regions and accounts.

## X vs Y

| | ECS (Fargate) | EKS | App Runner | Lambda |
|---|---|---|---|---|
| API | AWS-native | Kubernetes | Simple service | Functions |
| Ops effort | Low | Medium-high (Auto Mode lowers it) | Lowest, but closed to new customers | Lowest |
| Portability | AWS only | Any Kubernetes | AWS only | AWS only |
| Long-running / any port | Yes | Yes | HTTP only | Max 15 min, event-driven |
| Typical exam keyword | "least overhead containers" | "already use Kubernetes", "hybrid/multi-cloud" | (legacy) | "event-driven, short tasks" |

Pick **ECS on Fargate** for AWS-only containers with the least ops. Pick **EKS** when the team already uses Kubernetes or must run the same platform on premises. Pick **Lambda** for short, event-driven code. For a brand-new simple web app, use **ECS Express Mode** instead of App Runner.

## Job notes

- Start new clusters with **Auto Mode** or **Karpenter**, **Pod Identity**, and the **Load Balancer Controller**; add Container Insights on day one.
- Upgrades: each Kubernetes version has a limited standard support window, then extended support at extra cost. Upgrade one minor version at a time; check the EKS version calendar and pricing.
- IP exhaustion: the VPC CNI gives pods IP addresses from your VPC subnets. Size subnets generously.
- Cost: Spot for stateless pods via Karpenter; ECR lifecycle policies so old images do not pile up.
- Security: private API endpoint, IMDSv2 with hop limit 1 on nodes, enhanced ECR scanning, signed images.
- CI/CD for ECS is in [chapters 46](/chapters/46-lab-14-ci-cd-part-3-amazon-ecs-rolling-update/) and [47](/chapters/47-lab-14-ci-cd-part-3-amazon-ecs-blue-green-deployme/).

### Exam traps

- "Kubernetes on premises, AWS manages control plane" → **EKS Hybrid Nodes**. "Fully on premises, no AWS connection needed" → **EKS Anywhere**.
- "ECS tasks on on-prem servers" → **ECS Anywhere**.
- "Pods need AWS permissions, many clusters" → **Pod Identity**; "OIDC" in the stem → IRSA.
- "Shared storage across AZs for pods / Fargate" → **EFS CSI**; "block, single AZ" → EBS CSI.
- "Scale nodes fast, diverse instance types, Spot" → **Karpenter**.
- "Expose pods with ALB" → **Load Balancer Controller + Ingress**; Fargate needs **IP targets**.
- "Service-to-service across accounts with IAM auth" → **VPC Lattice**; "ECS services by short name" → **Service Connect**.
- "Find CVEs continuously in images" → **ECR enhanced scanning (Inspector)**.

## Cheat sheet

- Control plane: AWS, multi-AZ, per-cluster fee. Data plane: managed node groups, self-managed, Fargate, Auto Mode.
- HPA = pods; Cluster Autoscaler = ASG desired count; Karpenter = direct EC2, no node groups.
- Ingress → ALB; Service LoadBalancer → NLB; IP targets for Fargate.
- Pod Identity > IRSA for new work (no OIDC provider, session tags).
- EBS CSI: one AZ, no Fargate. EFS CSI: multi-AZ, shared, Fargate OK.
- Hybrid Nodes (AWS control plane), EKS Anywhere (your control plane), EKS Distro (DIY), ECS Anywhere.
- ECR: basic/enhanced scan, lifecycle, cross-Region/account replication, Signer signing.
- App Runner closed to new customers (April 30, 2026) → ECS Express Mode.
- DR: GitOps + ECR replication + AWS Backup for EKS + Route 53 failover.

## AWS docs

- [Amazon EKS Hybrid Nodes overview](https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-overview.html)
- [Route internet traffic with AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)
- [Use Kubernetes volume storage with Amazon EBS](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html)
- [Sign images in Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-signing.html)
- [Resources created by Amazon ECS Express Mode services](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-work.html)
