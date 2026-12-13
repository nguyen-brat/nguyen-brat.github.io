---
section: 74
title: "CI/CD, IaC & Deployment Strategies at Scale"
part: "Beyond the Course: Operations, Networking & Storage"
kind: concept
status: done
readingTime: 11
lectures: ["Deployment strategies: all-at-once, rolling, immutable, blue/green, canary, linear", "CodeDeploy deployment configs for EC2, ECS, Lambda", "Lambda alias traffic shifting and API Gateway canary", "Feature flags with AWS AppConfig", "Cross-account and multi-Region CodePipeline", "CodeCommit, CodeArtifact", "DevSecOps: Inspector/ECR scanning gates, AWS Signer, cfn-guard, cdk-nag", "CloudFormation advanced: StackSets, custom resources, macros, modules, Hooks, rollback triggers", "DeletionPolicy and UpdateReplacePolicy", "CDK Pipelines"]
quiz:
  - question: "A team deploys a Lambda function with AWS SAM. They want 10% of traffic on the new version first, the rest 10 minutes later, and an automatic rollback if an error alarm fires. Which option needs the LEAST custom code?"
    options:
      - "Set DeploymentPreference Type to Linear10PercentEvery10Minutes with the error alarm"
      - "Set DeploymentPreference Type to Canary10Percent10Minutes with the error alarm in the SAM template"
      - "Write a Step Functions workflow that updates the alias weights and checks the alarm"
    answer: 1
    explanation: "SAM creates a CodeDeploy deployment with the predefined canary config: 10% first, the remaining 90% after 10 minutes, rolling back on alarm. Linear10PercentEvery10Minutes moves 10% every 10 minutes, so full rollout takes far longer than asked."
  - question: "Product managers want to turn a new checkout feature on for some users, roll it out gradually and roll back automatically if errors rise, all without redeploying code. What should the team use?"
    options:
      - "Lambda environment variables updated by the pipeline"
      - "AWS AppConfig feature flags with a gradual deployment strategy and CloudWatch alarm rollback"
      - "A new API Gateway stage for each feature"
    answer: 1
    explanation: "AppConfig deploys flag changes gradually, watches alarms during bake time and rolls back automatically, with no code deployment. Changing environment variables updates the function configuration, which is a deployment and has no built-in gradual rollout."
  - question: "A pipeline in a central tools account must deploy CloudFormation stacks into a production account. Deployments fail because the production account cannot read the pipeline artifacts. What fixes this?"
    options:
      - "Use the default AWS managed S3 key for the artifact bucket"
      - "Encrypt artifacts with a customer managed KMS key whose policy allows the production account, allow it in the bucket policy, and use a cross-account role in production"
      - "Copy the artifacts to a bucket in the production account with S3 Replication"
    answer: 1
    explanation: "Cross-account pipelines need a customer managed key that the target account can use, plus bucket and role permissions. The key policy of an AWS managed key cannot be edited, so other accounts cannot be granted decrypt access to it."
  - question: "A stack contains an RDS database. The data must survive both stack deletion and any update that would replace the database. What should the template set?"
    options:
      - "A stack policy that denies Update:Replace on the database"
      - "Termination protection on the stack"
      - "DeletionPolicy: Snapshot and UpdateReplacePolicy: Snapshot (or Retain) on the database resource"
    answer: 2
    explanation: "DeletionPolicy covers stack deletion or removal of the resource; UpdateReplacePolicy covers replacement during updates. A stack policy only blocks updates and termination protection only blocks deleting the stack, and neither keeps the data if the operation happens anyway."
  - question: "Security wants to stop any CloudFormation stack in the organization from creating an S3 bucket without encryption, before the resource is provisioned. Which approach meets this with the LEAST effort?"
    options:
      - "An AWS Config rule with automatic remediation"
      - "A weekly cfn-guard scan of the templates stored in S3"
      - "A CloudFormation Guard Hook (or Control Tower proactive control) that fails non-compliant resources"
    answer: 2
    explanation: "Hooks run before create or update and can fail the operation, so non-compliant resources are never created. A Config rule is detective: the bucket exists before it is found and fixed."
---

## What it is

At scale, CI/CD means one pipeline releases safely to many accounts and Regions, with security checks as gates and a deployment strategy that limits blast radius. The basics are in [DevOps services](/chapters/43-aws-devops-services/), the labs ([EC2](/chapters/44-lab-14-ci-cd-part-1-amazon-ec2/), [ALB + ASG blue/green](/chapters/45-lab-14-ci-cd-part-2-alb-and-asg/), [ECS rolling](/chapters/46-lab-14-ci-cd-part-3-amazon-ecs-rolling-update/), [ECS blue/green](/chapters/47-lab-14-ci-cd-part-3-amazon-ecs-blue-green-deployme/)) and IaC in [IaC](/chapters/40-aws-operation-services-iac/), [CloudFormation lab](/chapters/41-lab-13-infrastructure-as-code-aws-cloudformation/), [CDK lab](/chapters/42-lab-13-infrastructure-as-code-aws-cdk/).

```mermaid
flowchart LR
  SRC["📥 Source"] --> B["🔨 Build + unit test"]
  B --> SEC["🛡️ Scan: cfn-guard, cdk-nag, Inspector"]
  SEC --> DEV["🧪 Deploy dev account"]
  DEV --> APR["✋ Approval"]
  APR --> P1["🚀 Prod Region A (canary)"]
  P1 --> P2["🚀 Prod Region B"]
```
*Gates catch problems early; the strategy limits damage in production.*

Use it when: several teams, accounts or Regions receive releases and a bad deploy must not reach everyone at once.

## Key concepts

### Deployment strategies

| Strategy | How | Downtime | Rollback | Extra cost |
|---|---|---|---|---|
| All-at-once | Update every target together | Yes | Redeploy | None |
| Rolling | Update in batches; capacity drops per batch | No (reduced capacity) | Redeploy | None |
| Rolling with extra batch | Add a batch first so capacity stays full | No | Redeploy | Small |
| Immutable | New instances in a temporary group, then swap | No | Terminate new group | Double during deploy |
| Blue/green | Full new environment, switch traffic | No | Switch back fast | Double during deploy |
| Canary | Small % first, then the rest | No | Shift back | Low |
| Linear | Equal % steps at equal intervals | No | Shift back | Low |

```mermaid
flowchart LR
  subgraph Canary
    C1["10%"] --> C2["wait"] --> C3["100%"]
  end
  subgraph Linear
    L1["10%"] --> L2["20%"] --> L3["..."] --> L4["100%"]
  end
```
*Canary has two steps; linear has many equal steps.*

Elastic Beanstalk deployment policies are covered in [Serverless, PaaS, hybrid and edge](/chapters/68-serverless-paas-hybrid-and-edge-compute-deep-dive/).

### CodeDeploy deployment configurations

| Platform | Predefined configs | Notes |
|---|---|---|
| EC2 / on-premises | `CodeDeployDefault.AllAtOnce`, `HalfAtATime`, `OneAtATime` | In-place or blue/green; custom config sets minimum healthy hosts; zonal (per-AZ) configs are custom only |
| ECS | `ECSAllAtOnce`, `ECSLinear10PercentEvery1Minutes`, `ECSLinear10PercentEvery3Minutes`, `ECSCanary10Percent5Minutes`, `ECSCanary10Percent15Minutes` | Blue/green with two target groups; with an NLB only `ECSAllAtOnce` |
| Lambda | `LambdaAllAtOnce`, `LambdaCanary10Percent5/10/15/30Minutes`, `LambdaLinear10PercentEvery1/2/3/10Minutes` | Shifts alias weights between versions |

- All config names start with `CodeDeployDefault.`. You can create custom canary or linear configs (not for CloudFormation-managed ECS blue/green).
- Add CloudWatch alarms to the deployment group for **automatic rollback**; Lambda and ECS also support validation hooks (for example `BeforeAllowTraffic`).

### Lambda alias shifting and API Gateway canary

```mermaid
flowchart LR
  C["👤 Client"] --> A["🏷️ Alias live"]
  A -->|90%| V1["λ version 5"]
  A -->|10%| V2["λ version 6"]
  CD["CodeDeploy"] -. moves weights .-> A
  AL["🚨 Error alarm"] -. rollback .-> CD
```
*Callers always use the alias; only the weights change.*

- A **weighted alias** sends a share of invocations to a second version. Doing it by hand works; SAM `DeploymentPreference` or CodeDeploy automates the steps and rollback. Alias basics are in chapter 68.
- **API Gateway canary release** (REST API stage): a percentage of stage traffic goes to a new deployment, with optional canary stage variables. **Promote** makes the canary the stage deployment and sets canary traffic to 0%; remove the canary settings to turn it off.

### Feature flags with AWS AppConfig

```mermaid
flowchart LR
  F["🚩 Flag / config profile"] --> V["✅ Validators: JSON schema or Lambda"]
  V --> DS["📈 Deployment strategy: linear or exponential"]
  DS --> BT["⏳ Bake time watching CloudWatch alarms"]
  BT -->|alarm| RB["↩️ Automatic rollback"]
  BT --> APP["📦 App reads via AppConfig Agent / Lambda extension"]
```
*Change behavior without a code deployment, gradually and reversibly.*

- Separate **deploy** (code) from **release** (flag on). Validators reject bad config before rollout.
- Deployment strategy = step percentage or growth factor, deployment time, final bake time.

### Cross-account and multi-Region CodePipeline

```mermaid
flowchart LR
  subgraph Tools["Tools account"]
    PL["🔁 Pipeline"] --> S3["🪣 Artifact bucket + customer managed KMS key"]
  end
  subgraph Prod["Prod account"]
    XR["🎭 Cross-account role"] --> CFN["CloudFormation deploy role"]
  end
  PL -->|AssumeRole| XR
  XR -->|read + decrypt| S3
```
*The key, the bucket policy and the role must all trust the target account.*

- **Cross-account**: customer managed KMS key (same Region as the pipeline) that grants the target account; artifact bucket policy for the target account; a role in the target account the pipeline assumes; a CloudFormation execution role there.
- **Cross-Region**: one artifact bucket (and key) per Region that runs actions, in the pipeline account. The console creates them; with CLI/CloudFormation/SDK you supply them. Source, third-party and custom actions cannot be cross-Region.
- Use a pipeline per service, deploying in **waves**: one Region first, then the rest.

### CodeCommit and CodeArtifact

- **CodeCommit** closed to new customers on July 25, 2024 and became **available to new customers again on November 25, 2025**. Many teams still use GitHub, GitLab or Bitbucket through CodeConnections.
- **CodeArtifact**: private package registry (npm, PyPI, Maven, NuGet, RubyGems and more). A **domain** holds repositories; repositories chain through **upstreams**; one repository per public source holds the **external connection** (each repository can have only one). Access via IAM, KMS encryption and VPC endpoints.

### DevSecOps gates

| Gate | Tool | Stage |
|---|---|---|
| Template policy | **cfn-guard** (CloudFormation Guard, policy-as-code rules) | Build, before deploy |
| CDK rules | **cdk-nag** (rule packs such as AWS Solutions, HIPAA, NIST) | `cdk synth` |
| Image vulnerabilities | **Amazon Inspector** CI/CD integration (SBOM Generator + Scan API, plugins incl. CodePipeline) | Build, fail on severity |
| Registry scanning | **ECR enhanced scanning** (Inspector): on push or continuous rescans on new CVEs; basic scanning is the default | After push |
| Artifact integrity | **AWS Signer**: Lambda code signing config with `Enforce`; container images signed with Notation | Build signs, runtime verifies |
| Deploy-time guardrail | **CloudFormation Hooks** | Before create/update/delete |

### CloudFormation advanced

| Feature | What it is |
|---|---|
| **StackSets** | One template to many accounts and Regions; see [Governance at scale](/chapters/72-governance-at-scale-organizations-control-tower-co/) |
| **Custom resource** | `ServiceToken` points to Lambda or SNS; your code handles Create/Update/Delete and must send a response, or the stack waits |
| **Macro** | Transforms the template before processing; `AWS::Include` and `AWS::Serverless` (SAM) are AWS-hosted macros |
| **Module** | Reusable resource fragment registered in the CloudFormation registry and used like a resource type |
| **Hook** | Checks resources, stacks or change sets before provisioning; Guard Hook, Lambda Hook, Control Catalog proactive controls, or custom; warn or fail |
| **Rollback trigger** | CloudWatch alarms monitored during create/update plus a monitoring time; `ALARM` rolls back (treat missing data as breaching to include no-data) |

Drift detection, stack policies, nested and cross-stack references are in the CloudFormation lab.

### DeletionPolicy and UpdateReplacePolicy

| Value | DeletionPolicy (stack delete or resource removed) | UpdateReplacePolicy (update replaces resource) |
|---|---|---|
| `Delete` | Default for most resources | Default |
| `Retain` | Keep resource, remove from stack | Keep old physical resource |
| `Snapshot` | Snapshot, then delete (supported types only) | Snapshot old resource |
| `RetainExceptOnCreate` | Retain, except delete if the creating operation rolls back | Not available |

```yaml
Database:
  Type: AWS::RDS::DBInstance
  DeletionPolicy: Snapshot
  UpdateReplacePolicy: Snapshot
```

- Default `DeletionPolicy` is `Snapshot` for `AWS::RDS::DBCluster` and for `AWS::RDS::DBInstance` without `DBClusterIdentifier`.
- Retained resources keep costing money until you delete them.

### CDK Pipelines

```mermaid
flowchart LR
  S["📥 Source"] --> SY["🔨 Synth"]
  SY --> SM["🔄 Self-mutate"]
  SM --> AS["📦 Publish assets"]
  AS --> D["🧪 Stage: Dev"]
  D --> W["🌊 Wave: Prod eu + Prod us in parallel"]
```
*The pipeline updates itself first, then deploys stages and waves.*

- A CDK construct (`aws-cdk-lib/pipelines`) that builds a CodePipeline for CDK apps. **Self-mutating**: add a stage in code, push, the pipeline reconfigures itself.
- Bootstrap every target environment and trust the pipeline account: `cdk bootstrap --trust <pipeline-account> --cloudformation-execution-policies <policy-arn>`.
- Deploy the pipeline stack once with `cdk deploy`; afterwards Git pushes drive everything.

## X vs Y

| Need | Pick | Instead of |
|---|---|---|
| Instant rollback, no capacity loss | Blue/green | Rolling |
| Test on a little real traffic | Canary | All-at-once |
| Turn features on without deploy | AppConfig feature flags | Environment variables |
| Lambda gradual release | CodeDeploy / SAM `DeploymentPreference` | Manual alias weights |
| REST API gradual release | API Gateway canary on the stage | New stage per version |
| Block bad resources at deploy | CloudFormation Hook | Config rule (detects after) |
| Check templates in CI | cfn-guard / cdk-nag | Manual review |
| ECS blue/green | ECS built-in or CodeDeploy (see chapter 47) | Rolling update |

Pick **canary** when a few minutes of real traffic is enough to judge health. Pick **linear** when you want a steady ramp with alarms checked at every step.

## Job notes

- Always attach CloudWatch alarms to CodeDeploy, AppConfig and rollback triggers; a strategy without alarms will not roll back by itself.
- Cross-account pipeline failing with access denied: check the KMS key policy first, then the bucket policy, then the role trust.
- Put `DeletionPolicy` and `UpdateReplacePolicy` on every stateful resource (databases, buckets, file systems) before the first production deploy.
- Custom resource stuck in progress: the Lambda did not send its response; always send one, even on errors.
- Sign artifacts in the pipeline, verify at runtime: Lambda code signing `Enforce` rejects unsigned code.

**Exam traps**
- "10% then the rest after N minutes" → canary; "10% every N minutes" → linear.
- "Zero downtime, fastest rollback" → blue/green. "Full capacity during rolling" → rolling with additional batch or immutable.
- "Feature toggle without redeploy" → AppConfig.
- "Pipeline deploys to another account" → customer managed KMS key + cross-account role (never the AWS managed key).
- "Pipeline in multiple Regions" → artifact bucket per Region.
- "Prevent non-compliant resources before creation" → CloudFormation Hooks / Control Tower proactive controls.
- "Keep data when stack is deleted" → `DeletionPolicy: Retain/Snapshot`; "when resource is replaced" → `UpdateReplacePolicy`.
- "Only trusted code runs in Lambda" → AWS Signer + code signing config.
- "Rescan images when new CVEs appear" → ECR enhanced scanning (continuous).

## Cheat sheet

- Strategies: all-at-once, rolling, rolling + batch, immutable, blue/green, canary (2 steps), linear (equal steps).
- CodeDeploy EC2: AllAtOnce / HalfAtATime / OneAtATime; ECS and Lambda: canary, linear, all-at-once; NLB = ECSAllAtOnce only.
- Lambda: weighted alias + CodeDeploy; API Gateway: stage canary, promote.
- AppConfig: validators, deployment strategy, bake time, alarm rollback.
- Cross-account pipeline: CMK + bucket policy + roles. Cross-Region: bucket per Region.
- CodeCommit available to new customers again since November 25, 2025. CodeArtifact: domain, upstreams, one external connection per repo.
- Gates: cfn-guard, cdk-nag, Inspector CI/CD, ECR enhanced scanning, Signer, Hooks.
- CloudFormation: custom resources (ServiceToken), macros (Transform), modules (registry), Hooks, rollback triggers.
- DeletionPolicy: Delete, Retain, RetainExceptOnCreate, Snapshot. UpdateReplacePolicy: Delete, Retain, Snapshot.
- CDK Pipelines: self-mutating, waves, `cdk bootstrap --trust`.

## AWS docs

- [Working with deployment configurations in CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html)
- [Create a pipeline that uses resources from another AWS account](https://docs.aws.amazon.com/codepipeline/latest/userguide/pipelines-create-cross-account.html)
- [Integrating Amazon Inspector scans into your CI/CD pipeline](https://docs.aws.amazon.com/inspector/latest/user/scanning-cicd.html)
- [Roll back your stack on alarm breach with rollback triggers](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-rollback-triggers.html)
- [Promote an API Gateway canary release](https://docs.aws.amazon.com/apigateway/latest/developerguide/promote-canary-deployment.html)
