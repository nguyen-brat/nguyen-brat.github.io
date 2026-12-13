---
section: 68
title: "Serverless, PaaS, Hybrid & Edge Compute Deep Dive"
part: "Beyond the Course: Integration & Compute"
kind: concept
status: done
readingTime: 11
lectures: ["Lambda advanced: reserved vs provisioned concurrency, SnapStart, VPC access", "Lambda destinations, DLQ, event source mappings, versions and aliases", "API Gateway advanced: REST vs HTTP vs WebSocket, endpoint types, private APIs", "API Gateway authorizers, usage plans, throttling, stages and canary", "AWS Elastic Beanstalk deployment policies and worker environments", "AWS Batch", "AWS SAM and Serverless Application Repository", "AWS Amplify", "Amazon Lightsail", "AWS Outposts, Local Zones, Wavelength, VMware Cloud on AWS", "End-user computing: Amazon WorkSpaces, AppStream 2.0; AWS Device Farm"]
quiz:
  - question: "A Java 21 Lambda function behind an API has multi-second cold starts after deployments and traffic spikes. Traffic is unpredictable and the team wants the LOWEST cost fix with no code redesign. What should they do?"
    options:
      - "Configure provisioned concurrency sized for peak traffic."
      - "Turn on Lambda SnapStart and invoke the function through a published version or alias."
      - "Increase the function memory to the maximum."
      - "Move the function into a VPC."
    answer: 1
    explanation: "SnapStart restores a cached snapshot of the initialized environment, which targets Java init time without paying for idle pre-warmed environments. Provisioned concurrency also removes cold starts but is billed all the time it is configured, which is costly for unpredictable traffic."
  - question: "An order function is invoked asynchronously by EventBridge. Operations wants every failed event kept together with the error message and stack trace, with the LEAST custom code. What should they configure?"
    options:
      - "A dead-letter queue on the function."
      - "An on-failure destination (for example an SQS queue) on the function."
      - "Reserved concurrency of 1."
      - "A try/catch block that writes to CloudWatch Logs."
    answer: 1
    explanation: "An on-failure destination receives an invocation record that includes the request and the function's response details such as the error. A DLQ keeps only the original event, without the error context, so it does not meet the requirement."
  - question: "A company sells API access to partners in Bronze, Silver and Gold tiers with different request rates and monthly quotas. Partners must also be authenticated securely. Which design fits?"
    options:
      - "REST API with usage plans and API keys for metering, plus a Cognito user pool or Lambda authorizer for authentication."
      - "HTTP API with API keys used for both identification and authentication."
      - "REST API with a single stage-level throttle for everyone."
      - "WebSocket API with a $connect route per partner."
    answer: 0
    explanation: "Usage plans and API keys are a REST API feature that sets per-client throttling and quotas, and AWS says not to use API keys alone for authentication. HTTP APIs have no usage plans, and a stage-level throttle cannot give each tier its own limits."
  - question: "An Elastic Beanstalk web app must deploy a new version at full capacity, and if the new version fails health checks the running instances must be left untouched. Which deployment policy?"
    options:
      - "All at once."
      - "Rolling."
      - "Rolling with additional batch."
      - "Immutable."
    answer: 3
    explanation: "Immutable launches a full new set of instances in a separate Auto Scaling group and terminates them if they fail health checks, leaving the original fleet unchanged. Rolling with additional batch keeps capacity but still updates the existing instances batch by batch, so a failure leaves a mixed fleet that needs a redeploy."
  - question: "A game studio needs single-digit-millisecond latency for players on a telecom carrier's 5G network, while keeping the backend in a Region. Which option fits BEST?"
    options:
      - "AWS Local Zones."
      - "Amazon CloudFront."
      - "AWS Wavelength Zones with a carrier gateway."
      - "AWS Outposts servers."
    answer: 2
    explanation: "Wavelength places EC2 inside the carrier's 5G network, and a carrier gateway connects devices on that network to the instances. A Local Zone is close to a metro area but traffic from mobile devices still leaves the carrier network, and CloudFront only caches content."
---

## What it is

This chapter covers the compute options beyond plain EC2 and basic Lambda: advanced Lambda and API Gateway features, platforms that run your code for you (Elastic Beanstalk, Amplify, Lightsail, Batch), compute placed outside a Region (Outposts, Local Zones, Wavelength, VMware), and desktops streamed to users. Basics live in [Lambda and containers](/chapters/08-aws-computes-aws-lambda-and-containers/), [API Gateway](/chapters/35-aws-serverless-services-lambda-and-dynamodb-and-ap/), [Elastic Beanstalk intro](/chapters/40-aws-operation-services-iac/) and [edge services](/chapters/48-aws-edge-services/).

```mermaid
flowchart TD
  Q{"What do you need to run?"} -->|"Short event-driven code"| L["λ Lambda (+ API Gateway)"]
  Q -->|"Web app, no infra skills"| P{"How simple?"}
  P -->|"Fixed monthly price, small site"| LS["Lightsail"]
  P -->|"Frontend + backend in Git"| AM["Amplify"]
  P -->|"Standard web app or worker"| EB["Elastic Beanstalk"]
  Q -->|"Many long jobs from a queue"| BA["AWS Batch"]
  Q -->|"Compute outside a Region"| H{"Where?"}
  H -->|"Your data center"| OP["Outposts"]
  H -->|"Near a big city"| LZ["Local Zone"]
  H -->|"Inside a 5G network"| WL["Wavelength"]
  Q -->|"A desktop or app for users"| EUC["WorkSpaces family"]
```
*Exam questions usually hide the answer in one keyword of the scenario.*

Use it when: an exam scenario says "least operational overhead", "on premises", "5G" or "virtual desktop", or a job needs more than plain EC2.

## Key concepts

### Lambda: concurrency, SnapStart and VPC access

| Feature | What it does | Costs | Exam keyword |
|---|---|---|---|
| Reserved concurrency | Guarantees and caps concurrency for one function | Free | "protect the database", "stop one function starving others" |
| Provisioned concurrency | Keeps environments initialized | Paid while configured | "no cold starts", "predictable latency" |
| SnapStart | Restores a cached snapshot of the initialized environment | Check pricing | "Java/Python/.NET slow init", "cheapest cold-start fix" |

- **SnapStart** supports Java 11+, Python 3.12+ and .NET 8+ managed runtimes. It works only on published versions and aliases, not `$LATEST`. It cannot be combined with provisioned concurrency, EFS or ephemeral storage above 512 MB.
- Provisioned concurrency can be scaled by **Application Auto Scaling** (scheduled or target tracking on `LambdaProvisionedConcurrencyUtilization`) on an alias.
- **VPC access**: the function still runs in the Lambda service VPC and reaches your subnets through a shared **Hyperplane ENI**, one per unique subnet + security group combination. ENIs are created when you configure the function, not at cold start.
- A VPC-attached function has **no internet access** by default. Route private subnets to a **NAT gateway**, or use VPC endpoints for AWS services. Putting it in a public subnet does not help.

### Lambda: invocation models, failure handling, versions

```mermaid
flowchart LR
  subgraph A["Asynchronous (S3, SNS, EventBridge)"]
    E1["Event"] --> Q1["Lambda internal queue"] --> F1["λ"]
    F1 -->|"success"| OS["On-success destination"]
    F1 -->|"fails after retries / too old"| OF["On-failure destination or DLQ"]
  end
  subgraph S["Event source mapping (poll)"]
    SRC["SQS, Kinesis, DynamoDB Streams, MSK, Kafka, MQ, DocumentDB"] --> P["Lambda poller"] --> F2["λ"]
    F2 -->|"discarded batch"| OF2["On-failure destination"]
  end
```
*Push sources queue events for Lambda; poll sources are read by a Lambda-managed poller.*

| | Asynchronous invoke | Event source mapping (streams) |
|---|---|---|
| Retries | 0-2 (default 2) | Default: until the record expires |
| Max age | 60 s to 6 hours | Configurable record age |
| Failure target | DLQ (SQS or SNS) or on-failure destination | On-failure destination |
| Extra controls | On-success destination | Bisect batch on error, partial batch response, parallelization factor (Kinesis/DynamoDB) |

- **Destinations vs DLQ**: a destination gets an invocation record with response details such as the error and stack trace; a DLQ holds only the original event. Destinations targets: SQS, SNS, EventBridge, another Lambda, and S3 (on-failure only). Prefer destinations for new designs.
- For **SQS** sources, failed messages return to the queue; use the queue's own redrive policy to a DLQ. Advanced queue patterns are in [chapter 66](/chapters/66-workflows-and-application-integration-deep-dive/).
- **Versions** are immutable snapshots of code and config. An **alias** (`prod`) points to a version and can split traffic between **two** versions with weights. Both must be published (not `$LATEST`) and share the same role and DLQ config.
- Automated canary or linear traffic shifting on an alias uses CodeDeploy; see [deployment strategies](/chapters/74-ci-cd-iac-and-deployment-strategies-at-scale/).

### API Gateway: API types, endpoints and private APIs

REST vs HTTP vs WebSocket features and edge vs Regional endpoints are in [chapter 35](/chapters/35-aws-serverless-services-lambda-and-dynamodb-and-ap/). What the exam adds:

| Limit or feature | REST API | HTTP API | WebSocket API |
|---|---|---|---|
| Integration timeout | 50 ms-29 s default; raise above 29 s by quota request (Regional and private only, may lower throttle quota) | Up to 30 s | 50 ms-29 s, fixed |
| Endpoint types | Edge-optimized, Regional, **private** | Regional | Regional |
| Usage plans, API keys, caching | Yes | No | No |
| Connection limits | n/a | n/a | 2 h max connection, 10 min idle timeout, 128 KB message (32 KB frames) |

- **Private REST API**: reachable only from a VPC through an **interface VPC endpoint** for `execute-api`. Add a **resource policy** that allows `execute-api:Invoke` only from your endpoint (`aws:sourceVpce`), including endpoints in other accounts.
- Long work (over 29-30 s) should not wait on the API: return `202`, push to SQS or Step Functions, and let the client poll or receive a WebSocket message.

### API Gateway: authorizers, usage plans, throttling, canary

```mermaid
sequenceDiagram
  participant C as 👤 Client
  participant G as 🚪 API Gateway stage
  participant A as 🔒 Authorizer
  participant B as λ Backend
  C->>G: request + token / API key
  G->>G: throttle check (usage plan, method, stage, account)
  G->>A: IAM SigV4, Cognito, JWT or Lambda authorizer
  A-->>G: allow / deny (can be cached)
  G->>B: integration (canary % goes to new deployment)
  B-->>C: response or 429 / 403 / 504
```
*Throttling and auth run before your backend is ever called.*

| Authorizer | Works on | Use when |
|---|---|---|
| IAM (SigV4) | REST, HTTP, WebSocket | Callers are AWS roles or users, cross-account services |
| Cognito user pool (`COGNITO_USER_POOLS`) | REST | App users sign in with Cognito ([chapter 69](/chapters/69-identity-deep-dive-iam-federation-cognito-and-dire/)) |
| JWT authorizer | HTTP | Any OIDC/OAuth 2.0 issuer, including Cognito |
| Lambda authorizer | REST, HTTP, WebSocket | Custom tokens, third-party IdP, header logic |

- **Usage plan** = throttle (rate + burst) + quota (per day, week or month) per **API key** on chosen stages. AWS says API keys are for metering, **not** for authentication; clients can exceed quotas, so do not rely on them for cost control.
- **Account throttle**: 10,000 requests per second with a 5,000-request burst bucket per Region by default (lower in some newer Regions); can be raised. Over limit returns `429`.
- **Stages** have their own settings and **stage variables**. A **canary release** on a REST stage sends a percentage (0-100) of traffic to a new deployment, with separate canary logs and metrics; you then promote or discard it.

### Elastic Beanstalk: deployment policies and worker environments

| Policy | Capacity during deploy | Failure impact | Speed | Rollback |
|---|---|---|---|---|
| All at once (default) | Drops to zero | Downtime | Fastest | Redeploy |
| Rolling | Reduced by one batch | Mixed fleet | Medium | Redeploy |
| Rolling with additional batch | Full (extra batch first) | Mixed fleet | Medium | Redeploy |
| Immutable | Full + new ASG | None: new instances terminated | Slow | Terminate new ASG |
| Traffic splitting | Full + new instances | Only the canary % sees it | Slow | Shift traffic back |
| Blue/green (not a policy) | Two environments | None | Slow | Swap URLs back |

- **Blue/green** = clone the environment, deploy, then **Swap environment URLs** (a CNAME swap). Keep the database outside the environment, or it is tied to one side.
- **Worker environment**: Beanstalk creates an SQS queue (or uses yours), and a daemon on each instance POSTs each message to your app on localhost. `cron.yaml` adds **periodic tasks**; not supported with a FIFO queue.
- Beanstalk now has two modes: **Standard** (EC2 and Auto Scaling, the classic) and **Cluster** (containers on an EKS cluster that Beanstalk runs; rolling uses `max-surge`/`max-unavailable`).

### AWS Batch

- Submit **jobs** (containers with vCPU and memory needs, defined by a **job definition**) to a **job queue**; Batch places them on **compute environments** and scales capacity up and down.
- Managed compute environments: EC2 On-Demand or **Spot**, **Fargate / Fargate Spot**, ECS Managed Instances, or EKS. Unmanaged: you supply the instances.
- **Array jobs** run the same job over many inputs; **job dependencies** chain stages; **multi-node parallel** jobs span instances for tightly coupled HPC (with EFA).
- Pick Batch over Lambda when jobs run longer than 15 minutes or need GPUs or big memory.

### AWS SAM and Serverless Application Repository

- **SAM** is a CloudFormation extension: `Transform: AWS::Serverless-2016-10-31` plus short resource types (`AWS::Serverless::Function`, `::Api`, `::Application`). The SAM CLI builds, tests locally and deploys.
- `AutoPublishAlias` + `DeploymentPreference` (for example `Canary10Percent10Minutes`) gives **gradual Lambda deployments** through an auto-created CodeDeploy setup, with alarms and pre/post-traffic hooks for rollback.
- **Serverless Application Repository (SAR)**: publish and share packaged SAM apps (privately, cross-account or publicly) and nest them with `AWS::Serverless::Application`; they deploy as nested stacks.

### Amplify and Lightsail

| | AWS Amplify | Amazon Lightsail |
|---|---|---|
| What | Git-based hosting for web frontends plus a code-first backend (**Gen 2**: auth, data, storage defined in TypeScript) | Simple VPS-style instances, containers, managed databases, load balancers |
| Pricing | Pay as you go | Fixed monthly bundles |
| Fits | React/Next.js/Vue apps, mobile backends, branch previews | WordPress, small sites, devs new to AWS |
| Limits | Less control over infra | Reaches resources in your AWS VPCs only through **VPC peering with the default VPC** of that Region |

### Hybrid and edge compute

```mermaid
flowchart LR
  R["☁️ AWS Region"] --- LZ["📍 Local Zone<br/>metro, AWS-run"]
  R --- WL["📶 Wavelength Zone<br/>inside carrier 5G"]
  R ---|"service link"| OP["🏭 Outposts<br/>your site"]
  R --- EVS["🖥️ Amazon EVS / VMware Cloud on AWS<br/>VMware on EC2 bare metal"]
  WL --- PH["📱 5G devices"]
  LZ --- U["👤 City users"]
```
*All of them extend a Region and are managed from its control plane.*

| Option | Where it runs | Pick it for |
|---|---|---|
| **Outposts racks** | 42U racks in your data center, installed by AWS | Data residency, local processing; runs EC2, EBS, S3 on Outposts, ECS, EKS, RDS, ALB and more |
| **Outposts servers** | 1U or 2U servers you install | Stores, branches, factories; EC2, ECS, IoT Greengrass |
| **Local Zones** | AWS sites in big metros, opt-in subnet in your VPC | Single-digit-ms latency to city users, local data rules |
| **Wavelength Zones** | Carrier 5G networks; **carrier gateway** does NAT to carrier IPs | Ultra-low latency to mobile devices |
| **VMware Cloud on AWS** | vSphere, vSAN, NSX on EC2 bare metal, delivered with VMware | Lift VMware VMs with the same tools |
| **Amazon EVS** | VMware Cloud Foundation on EC2 bare metal **in your own VPC** | You keep full control of the VMware stack, bring your VCF subscription |

### End-user computing and Device Farm

| Service | Delivers | Persistent? | Keyword |
|---|---|---|---|
| **WorkSpaces Personal** | Full virtual desktop per user | Yes | "persistent desktop for remote staff" |
| **WorkSpaces Pools** | Shared pool of desktops | No, fresh at each sign-in | "call center, training lab" |
| **WorkSpaces Applications** (formerly **AppStream 2.0**) | Streams single apps to a browser or client | Session-based | "stream one app, no full desktop" |
| **WorkSpaces Secure Browser** | Isolated browser for internal web apps | No | "contractors, no data on device" |
| **WorkSpaces Thin Client** | Low-cost device for the above | n/a | "hardware endpoint" |
| **AWS Device Farm** | Tests on real phones and tablets, and desktop browsers (Selenium) | n/a | "test mobile app on many real devices" |

## X vs Y

| | Lambda | Elastic Beanstalk | AWS Batch | Lightsail | Amplify |
|---|---|---|---|---|---|
| Unit | Function | Web or worker environment | Job | Instance bundle | App + branch |
| Max run time | 15 min | Unlimited | Unlimited | Unlimited | n/a (hosting) |
| Scaling | Automatic per request | Auto Scaling group | Job queue drives capacity | Manual | Managed hosting |
| You manage | Code | Code + config | Job definition | Server OS | Code |
| Exam phrase | "event-driven, pay per use" | "deploy app quickly, LEAST overhead, keep EC2 access" | "thousands of batch jobs, Spot" | "simple, predictable price" | "full-stack web/mobile from Git" |

Pick **Lambda** for short events, **Beanstalk** for a classic web app or SQS worker, **Batch** for queued long or HPC jobs, **Lightsail** for a small fixed-price site, **Amplify** for a frontend team deploying from Git.

## Job notes

- Set `MaximumEventAgeInSeconds` and `MaximumRetryAttempts` on async functions that must not process stale or duplicate events.
- For streams, always set an on-failure destination and bisect-on-error, or one bad record blocks the shard.
- On API Gateway, a `504` means integration timeout; a `429` means throttling; a `403` with a private API usually means the resource policy or endpoint policy.
- Beanstalk: keep RDS outside the environment, store config in `.ebextensions` or saved configurations, and use immutable or traffic splitting for production.

```mermaid
flowchart LR
  C["git push"] --> B["sam build"] --> D["sam deploy"]
  D --> V["New version + alias 'live'"]
  V --> CD["CodeDeploy canary 10%"]
  CD -->|"alarm"| RB["Roll back"]
  CD -->|"healthy"| ALL["100% traffic"]
```
*A SAM gradual deployment: alarms decide promote or rollback.*

**Exam traps**

- "Java cold start, cheapest" → SnapStart. "Cold start must be zero, any runtime" → provisioned concurrency.
- "Keep one function from overwhelming RDS" → reserved concurrency (or RDS Proxy).
- "Failed async event with error details" → on-failure destination, not DLQ.
- "API only reachable from our VPC" → private REST API + interface endpoint + resource policy.
- "Per-customer rate limits and quotas" → REST API usage plans + API keys, never keys alone for auth.
- "Integration needs more than 29 s" → Regional/private REST API quota increase, or go async.
- "Zero-downtime Beanstalk, safest rollback" → immutable or blue/green (URL swap).
- "Background tasks from a queue on Beanstalk" → worker environment (+ `cron.yaml`).
- "On-premises, same AWS APIs, data must stay" → Outposts. "5G" → Wavelength. "Metro latency" → Local Zones.
- "Move VMware VMs without re-platforming" → VMware Cloud on AWS or Amazon EVS.
- "Stream one desktop app to browsers" → WorkSpaces Applications (AppStream 2.0).

## Cheat sheet

- Reserved = cap + guarantee, free. Provisioned = pre-warmed, paid. SnapStart = snapshot, Java/Python/.NET, versions only, no provisioned concurrency.
- Lambda in VPC: Hyperplane ENI per subnet+SG; internet needs NAT.
- Async: 0-2 retries, max age up to 6 h; destinations (success/failure) beat DLQ.
- REST timeout 29 s (raisable for Regional/private); HTTP 30 s; WebSocket 2 h connection, 10 min idle.
- Private API = interface endpoint + resource policy.
- Beanstalk: all at once, rolling, rolling + batch, immutable, traffic splitting; blue/green by URL swap.
- Batch = job definitions + queues + compute environments (EC2, Spot, Fargate, EKS).
- SAM = CloudFormation shorthand + CodeDeploy gradual deploys; SAR = share SAM apps.
- Outposts (your site), Local Zones (metro), Wavelength (5G), EVS / VMware Cloud on AWS (VMware).
- WorkSpaces Personal/Pools = desktops; WorkSpaces Applications = app streaming; Device Farm = real-device tests.

## AWS docs

- [Improving startup performance with Lambda SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html)
- [Implement Lambda canary deployments using a weighted alias](https://docs.aws.amazon.com/lambda/latest/dg/configuring-alias-routing.html)
- [Amazon API Gateway quotas](https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html)
- [Usage plans and API keys for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html)
- [Elastic Beanstalk deployment policies and settings](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.rolling-version-deploy.html)
