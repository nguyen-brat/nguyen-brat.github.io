---
section: 72
title: "Governance at Scale: Organizations, Control Tower, Config & Service Catalog"
part: "Beyond the Course: Security & Governance"
kind: concept
status: done
readingTime: 11
lectures: ["Organizations deep dive: OUs, SCPs (deny-list vs allow-list), RCPs, declarative policies", "Management policies: tag, backup, AI opt-out; delegated administrator", "AWS Control Tower: landing zone, Account Factory, controls", "Recommended multi-account OU structure", "AWS RAM sharing", "AWS Config: rules, conformance packs, aggregators, remediation", "AWS Service Catalog", "CloudFormation StackSets", "Tagging strategy, Tag Editor, Resource Groups", "Service Quotas, License Manager", "AWS Health Dashboard, Trusted Advisor", "Well-Architected Framework and Tool; AWS Proton"]
quiz:
  - question: "A security team must ensure that S3 buckets and KMS keys in every member account can only be accessed by principals from inside the organization, even if a developer writes a permissive bucket policy. Which solution has the LEAST operational overhead?"
    options:
      - "Attach an SCP to the root that denies s3:* and kms:* unless aws:PrincipalOrgID matches"
      - "Deploy an AWS Config rule that flags public bucket policies in each account"
      - "Attach an RCP to the root that denies access to S3 and KMS unless aws:PrincipalOrgID matches"
      - "Use StackSets to push a standard bucket policy to every bucket"
    answer: 2
    explanation: "RCPs cap what can be done to resources in your accounts, whoever the caller is, so external principals are blocked too. An SCP only limits principals that belong to your member accounts and cannot stop an outside account that a bucket policy trusts."
  - question: "A company wants every account to keep EC2 instance metadata at IMDSv2 and to block public sharing of AMIs and EBS snapshots. The setting must hold even for service-linked roles and for new APIs that AWS adds later. What should they use?"
    options:
      - "A service control policy with explicit Deny statements"
      - "An AWS Config conformance pack with auto-remediation"
      - "An AWS Organizations declarative policy for EC2"
    answer: 2
    explanation: "Declarative policies set the service configuration itself, apply to service-linked roles and stay in force when new APIs appear. SCPs work at the API level, do not govern service-linked roles and must be updated when new actions are released."
  - question: "Developers must be able to launch an approved, pre-configured EMR stack without having IAM permissions to create EMR clusters, IAM roles or security groups themselves. What is the BEST approach?"
    options:
      - "Grant developers PowerUserAccess and review CloudTrail weekly"
      - "Share the CloudFormation template in an S3 bucket and let developers deploy it"
      - "Publish the stack as an AWS Service Catalog product with a launch constraint role"
    answer: 2
    explanation: "A launch constraint makes Service Catalog assume a role you control to create the resources, so users only need Service Catalog permissions. Sharing the raw template still requires developers to hold the underlying IAM permissions."
  - question: "Every new account added to the Workloads OU must automatically receive a baseline IAM role and a CloudTrail configuration defined in CloudFormation. Which option requires the LEAST ongoing effort?"
    options:
      - "A StackSet with self-managed permissions, updated by hand when accounts are added"
      - "A Lambda function triggered by CreateAccount that runs CreateStack in the new account"
      - "A StackSet with service-managed permissions targeting the OU and automatic deployment turned on"
    answer: 2
    explanation: "Service-managed StackSets use Organizations, create the needed roles for you and can deploy automatically to accounts that join the target OU. Self-managed permissions need the admin and execution roles created in each account and the new account added manually."
  - question: "The compliance team needs one read-only dashboard showing AWS Config rule compliance for all accounts and Regions in the organization. What should they set up?"
    options:
      - "An organization conformance pack"
      - "Amazon CloudWatch cross-account observability"
      - "An AWS Config aggregator for the organization in a delegated administrator account"
    answer: 2
    explanation: "An aggregator collects configuration and compliance data from many accounts and Regions into one view. A conformance pack deploys rules and remediations, but it does not give a central view by itself."
---

## What it is

Governance at scale means you set guardrails once, at the organization level, and they apply to hundreds of accounts without per-account work. The basics (accounts, OUs, SCPs, Identity Center) are in [Multi-account strategy](/chapters/52-multi-account-strategy/); this chapter adds the exam layer on top.

```mermaid
flowchart TB
  ORG["🌳 Organizations: SCP, RCP, declarative policies"] -->|prevent| ACC["🏢 Member accounts"]
  CT["🏗️ Control Tower: landing zone + controls"] --> ORG
  CFG["🔍 Config: rules, conformance packs"] -->|detect + remediate| ACC
  SC["🛒 Service Catalog / StackSets"] -->|provision standard stacks| ACC
  ACC --> ADV["🩺 Health, Trusted Advisor, Well-Architected"]
```
*Prevent with policies, provision with templates, detect with Config, improve with advice.*

Use it when: more than a handful of accounts must follow the same security, cost and tagging rules.

## Key concepts

### Organizations policy types

AWS now groups policies into two categories: **authorization policies** (SCPs, RCPs) and **declarative policies** (everything else). Only the second group also affects the management account.

| | SCP | RCP | Declarative policy (EC2) |
|---|---|---|---|
| Caps | What **principals** in your accounts may do | What can be done **to resources** in your accounts | The **configuration** of a service |
| Works at | API level | API level | Service level, no API actions |
| Governs service-linked roles | No | No | Yes |
| Example | Deny leaving the organization | Allow only HTTPS or only org principals on S3 | IMDSv2 by default, block public AMI sharing |
| Affects management account | No | No | Yes |

```mermaid
flowchart LR
  EXT["👤 External principal"] --> RES["🪣 Bucket in member account"]
  INT["👤 Role in member account"] --> RES
  SCP["🛡️ SCP"] -. caps .-> INT
  RCP["🛡️ RCP"] -. caps .-> RES
```
*SCPs follow the caller; RCPs follow the resource, so they also stop outsiders.*

- **Deny-list vs allow-list SCPs.** Every root, OU and account starts with the AWS managed `FullAWSAccess` SCP. Deny-list strategy: keep it and add `Deny` statements (easy, new services allowed automatically). Allow-list strategy: replace it with SCPs that allow only listed services (strict, new services blocked until added). Attach the allow-list first, then remove `FullAWSAccess`, or everything is blocked.
- RCPs support only some services (S3, STS, KMS, SQS, Secrets Manager and others); check the supported list.
- Limits per node and policy size differ by type: check the [policy types table](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies.html).

### Management (declarative-category) policies and delegated administrator

| Policy | What it does |
|---|---|
| Tag policy | Standardize tag keys, value case and allowed values; can block non-compliant tagging for chosen resource types |
| Backup policy | Push AWS Backup plans to accounts centrally |
| AI services opt-out | Stop AWS AI services from storing or using your content for service improvement |
| Chat applications policy | Control access from Slack and Microsoft Teams |
| Newer types | Security Hub, Amazon Inspector, GuardDuty, Amazon Bedrock (guardrails), S3, upgrade rollout |

- Policies inherit down the tree; for these types you can view the **effective policy** of an account.
- **Delegated administrator**: register a member account (for example Security tooling) to manage a service (Config, GuardDuty, Security Hub, Health, StackSets, Firewall Manager...) for the whole organization. Keep the management account empty of daily work.

### AWS Control Tower

```mermaid
flowchart TD
  M["👑 Management account"] --> SEC["📂 Security OU"]
  SEC --> LA["🗄️ Log Archive"]
  SEC --> AU["🔍 Audit"]
  M --> AF["🏭 Account Factory / AFT"]
  AF --> WL["📂 Workload OUs"]
  CTL["🛡️ Controls"] --> WL
```
*Control Tower builds the landing zone, creates the shared accounts and vends new ones.*

| Control behavior | Implemented with | Status values |
|---|---|---|
| Preventive | SCPs, RCPs, declarative policies | Enforced / not enabled |
| Detective | AWS Config rules | Clear / in violation / not enabled |
| Proactive | CloudFormation Hooks (checks before provisioning) | Pass / fail / skip |

- Guidance levels: **mandatory** (always on), **strongly recommended** and **elective** (optional).
- **Account Factory** vends accounts with a standard baseline from the console. **Account Factory for Terraform (AFT)** does the same as a GitOps pipeline: commit an account request file, AFT provisions it and runs your Terraform customizations.
- Proactive controls only see CloudFormation operations, not direct console or SDK calls.

### Recommended OU structure

```mermaid
flowchart TD
  R["🌳 Root"] --> S["Security"]
  R --> I["Infrastructure"]
  R --> W["Workloads: Prod / Non-prod"]
  R --> SB["Sandbox"]
  R --> PS["Policy Staging"]
  R --> SU["Suspended"]
  R --> EX["Exceptions"]
  R --> D["Deployments"]
```
*Organize by function and shared controls, not by the company org chart.*

- **Security** (log archive, security tooling) and **Infrastructure** (shared network, shared services) are the foundation.
- **Sandbox**: free experimentation, cut off from internal networks. **Policy Staging**: test SCPs and tag policies before production. **Suspended**: closed or quarantined accounts. **Exceptions**: rare accounts that need different SCPs.

### AWS RAM (Resource Access Manager)

- Share resources instead of copying them: VPC subnets, Transit Gateways, Route 53 Resolver rules, managed prefix lists, License Manager configurations and more.
- Turn on **sharing with AWS Organizations** to share with the whole org or an OU without invitations. Without it you can still share with single accounts, which must accept an invitation.
- **VPC sharing**: participant accounts launch resources into subnets owned by a central network account; they cannot change the VPC itself.

### AWS Config at scale

```mermaid
flowchart LR
  REC["📼 Config recorder"] --> RULE["📏 Rule: managed, Lambda or Guard"]
  RULE -->|NON_COMPLIANT| REM["🔧 Remediation: SSM Automation"]
  PACK["📦 Conformance pack"] --> RULE
  RULE --> AGG["📊 Aggregator: all accounts + Regions"]
```
*Rules evaluate, remediation fixes, packs deploy, aggregators report.*

| Feature | Purpose |
|---|---|
| Rule | Evaluates a resource on change or on a schedule. AWS managed, custom Lambda, or custom Guard policy |
| Remediation | Runs a Systems Manager Automation runbook, manually or automatically |
| Conformance pack | Rules + remediation in one YAML package; org-wide deploy from the management or delegated admin account; members cannot modify it |
| Aggregator | Read-only central view of configuration and compliance across accounts and Regions |

### AWS Service Catalog

Admins publish **products** (CloudFormation or Terraform) in **portfolios**, share portfolios with accounts or the organization, and end users launch them self-service.

| Constraint | Effect |
|---|---|
| Launch | Service Catalog uses an IAM role you specify to create resources, so users need no direct permissions |
| Template | Limits parameter values (for example allowed instance types) |
| Notification | Sends stack events to an SNS topic |
| Tag update | Allows or blocks tag changes after launch |
| Stack set | Deploys the product across accounts and Regions with StackSets |

### CloudFormation StackSets

| | Self-managed permissions | Service-managed permissions |
|---|---|---|
| Targets | Any account where you create the roles | Accounts in your organization (by OU) |
| IAM roles | You create admin and execution roles | StackSets creates them |
| New accounts | Add manually | **Automatic deployment** to accounts joining the OU |

- One template → **stack instances** in many accounts × Regions. Control rollout with maximum concurrent accounts and failure tolerance.
- Run it from the management account or a delegated administrator. Basic stacks are in [the CloudFormation lab](/chapters/41-lab-13-infrastructure-as-code-aws-cloudformation/).

### Tagging strategy, Tag Editor, Resource Groups

| Tag category | Example keys |
|---|---|
| Business / cost | `CostCenter`, `Project`, `Owner` |
| Technical | `Environment`, `Application` |
| Automation | `PatchGroup`, `Backup` |
| Security | `DataClassification` |

- Enforce with three layers: tag policies (standard values), SCPs with `aws:RequestTag` conditions (deny create without tag), Config `required-tags` rule (find gaps).
- **Tag Editor** finds and tags resources in bulk across Regions. **Resource Groups** group resources by tag query or by CloudFormation stack; Systems Manager can then act on the group.
- Cost allocation tags must be activated in Billing: see [Cost optimization at scale](/chapters/79-cost-optimization-at-scale/).

### Service Quotas and License Manager

- **Service Quotas**: view applied and default quotas, request increases, and create **CloudWatch alarms** on usage as a percentage of a quota. **Quota request templates** in Organizations request increases automatically for new accounts.
- **License Manager**: define license configurations (vCPUs, cores, sockets or instances) for BYOL software, attach them to AMIs or launch templates, and set a **hard limit** (blocks the launch) or **soft limit** (alerts only). Works across accounts with Organizations.

### AWS Health and Trusted Advisor

| | AWS Health Dashboard | Trusted Advisor |
|---|---|---|
| Answers | Is AWS having an issue that affects **my** resources? Scheduled maintenance? | Am I following best practices (cost, security, resilience, performance, quotas)? |
| Org-wide | **Organizational view** in management or delegated admin account | **Organizational view** report from the management account |
| Automate | Health events on EventBridge | Checks via API (higher plans) |

- Trusted Advisor checks depend on the support plan: Basic and Developer get core security checks and service quota checks; Business Support+, Enterprise and Unified Operations get the full set and the API. **Trusted Advisor Priority** (prioritized, account-team curated) is for Enterprise or Unified Operations.

### Well-Architected and AWS Proton

- **Well-Architected Framework**: six pillars (operational excellence, security, reliability, performance efficiency, cost optimization, sustainability). **Well-Architected Tool**: define a workload, answer the questions per lens, get high and medium risks, save **milestones**, follow the improvement plan.
- **AWS Proton is retired.** Support ended on October 7, 2026; the console and Proton resources are no longer accessible, while deployed infrastructure stays. Older exam questions used it for "platform team publishes environment and service templates for developers". Follow AWS's migration guide; Service Catalog covers the self-service template need.

## X vs Y

| Need | Use |
|---|---|
| Block an action for principals in my accounts | SCP |
| Block access to my resources from anyone, including outsiders | RCP |
| Force a service setting, even for service-linked roles | Declarative policy |
| Stop a non-compliant resource before CloudFormation creates it | Control Tower proactive control / CloudFormation Hook |
| Find and fix non-compliant resources after the fact | Config rule + remediation |
| Same stack in many accounts and Regions | StackSets |
| Self-service, approved products for end users | Service Catalog |
| New, baselined accounts on demand | Control Tower Account Factory / AFT |

Pick **preventive** controls first when the rule is absolute. Pick **detective** controls when you need visibility or exceptions.

## Job notes

- Test every SCP, RCP and tag policy in the Policy Staging OU; an allow-list SCP with a missing service breaks deployments org-wide.
- Run security services from a delegated administrator, not the management account.
- Conformance packs and StackSets need a delegated admin or management account; members cannot edit org-level packs.
- Trusted Advisor checks shown in the org view depend on each member account's own support plan.
- Retired or closed services as of December 2026: AWS Proton (end of support). Check service status pages before choosing older tools.

**Exam traps**
- "External accounts", "data perimeter on resources" → RCP. "Users in member accounts" → SCP.
- "Persist when new APIs launch", "service-linked roles", "IMDSv2 / block public AMI" → declarative policy.
- "Only allow approved services" → allow-list SCP (replace `FullAWSAccess`).
- "Deploy to all current and future accounts" → StackSets service-managed + automatic deployment.
- "Users without permissions launch approved resources" → Service Catalog launch constraint.
- "Central compliance view" → Config aggregator; "deploy rules org-wide" → conformance pack.
- "Notify on AWS outage affecting my account across org" → Health organizational view + EventBridge.
- "Terraform account vending" → AFT.

## Cheat sheet

- Authorization policies: SCP (principals), RCP (resources). Both never grant; neither touches the management account.
- Declarative category: EC2, tag, backup, AI opt-out, chat apps, Security Hub, Inspector, GuardDuty, Bedrock, S3, upgrade rollout; these do affect the management account.
- `FullAWSAccess` = default; deny-list keeps it, allow-list replaces it.
- Control Tower controls: preventive (policies), detective (Config), proactive (Hooks); mandatory / strongly recommended / elective.
- Shared accounts: management, Log Archive, Audit. AFT = Terraform GitOps account vending.
- RAM + Organizations sharing = no invitations. VPC sharing for central networking.
- Config: rule → remediation (SSM Automation); conformance pack = package; aggregator = view.
- Service Catalog constraints: launch, template, notification, tag update, stack set.
- StackSets: self-managed vs service-managed (auto-deploy to new accounts).
- Proton: end of support October 7, 2026.

## AWS docs

- [Managing organization policies (policy types)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies.html)
- [Control Tower control behavior and guidance](https://docs.aws.amazon.com/controltower/latest/controlreference/control-behavior.html)
- [Multi-account multi-Region data aggregation for AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html)
- [Using AWS Service Catalog constraints](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/constraints.html)
- [AWS Proton deprecation and migration guide](https://docs.aws.amazon.com/proton/latest/userguide/proton-end-of-support.html)
