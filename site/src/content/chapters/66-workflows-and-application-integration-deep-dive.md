---
section: 66
title: "Workflows & Application Integration Deep Dive"
part: "Beyond the Course: Integration & Compute"
kind: concept
status: done
readingTime: 11
lectures: ["AWS Step Functions: Standard vs Express, Retry/Catch, service integrations", "Step Functions wait-for-task-token and human approval", "AWS Lambda durable functions", "EventBridge advanced: buses, cross-account, input transformation, archive and replay, schema registry", "EventBridge Pipes and EventBridge Scheduler", "SQS advanced: visibility timeout, DLQ and redrive, long polling, delay queues, large messages", "SNS advanced: FIFO topics, filtering, retries, DLQ", "Amazon MQ (ActiveMQ/RabbitMQ)", "AWS AppSync (GraphQL, real-time)", "Amazon SES", "Resilience patterns: retries with backoff and jitter, idempotency, circuit breaker, bulkhead, throttling", "Choreography vs orchestration"]
quiz:
  - question: "An IoT backend must run a 3-step transformation for 50,000 events per second; each run finishes in under 2 seconds and the steps are idempotent. Which option is MOST cost-effective?"
    options:
      - "Step Functions Standard workflows"
      - "Step Functions Express workflows"
      - "One SQS queue per step with EC2 workers"
      - "AWS Data Pipeline"
    answer: 1
    explanation: "Express workflows are built for high-volume, short (up to 5 minutes) event processing and are billed by requests and duration. Standard workflows bill per state transition and suit long, exactly-once flows, which would cost far more at this volume."
  - question: "An order workflow must pause until a manager clicks Approve in an email, which may take up to 3 days, without paying for idle compute. What is the LEAST operational overhead design?"
    options:
      - "A Step Functions Standard workflow task using .waitForTaskToken; the approval link calls SendTaskSuccess."
      - "A Lambda function that polls a DynamoDB flag every minute."
      - "An Express workflow with a Wait state of 3 days."
      - "An SQS delay queue with a 3-day delay."
    answer: 0
    explanation: "The callback pattern pauses the Standard execution until the token is returned, for up to the one-year execution limit. Express workflows cannot run longer than 5 minutes or use callbacks, and SQS delay maxes out at 15 minutes."
  - question: "A bug corrupted orders processed by a consumer over the last 6 hours. After the fix, the team wants to reprocess those exact events from the EventBridge custom bus. What should have been configured?"
    options:
      - "A dead-letter queue on the rule target."
      - "The schema registry with discovery enabled."
      - "An input transformer on the rule."
      - "An EventBridge archive on the bus, then start a replay for the time window."
    answer: 3
    explanation: "Archives keep events from a bus and a replay resends a chosen time window to the source bus. A DLQ only holds events that failed delivery, but these events were delivered successfully and processed wrongly."
  - question: "A company wants to move an on-premises Java application that uses JMS with ActiveMQ to AWS without changing messaging code. Which service fits?"
    options:
      - "Amazon SQS"
      - "Amazon SNS"
      - "Amazon EventBridge"
      - "Amazon MQ for ActiveMQ"
    answer: 3
    explanation: "Amazon MQ runs managed ActiveMQ and RabbitMQ brokers that speak standard protocols like JMS/OpenWire, AMQP, MQTT and STOMP. SQS is cheaper and more scalable for new apps but would require rewriting the messaging layer."
  - question: "Each item from a DynamoDB stream must be filtered, enriched by an API call, and sent to a Step Functions workflow, with as little custom code as possible. Which service fits?"
    options:
      - "EventBridge Scheduler"
      - "An SNS FIFO topic"
      - "EventBridge Pipes with a filter, an enrichment step and Step Functions as the target"
      - "A Lambda function that does everything"
    answer: 2
    explanation: "Pipes connect one source (like a DynamoDB stream) to one target with built-in filtering and enrichment. A custom Lambda also works but is the glue code Pipes removes, and Scheduler runs on time, not on stream records."
---

## What it is

Application integration is how services talk without being glued together. **Orchestrators** (Step Functions, Lambda durable functions) run a defined sequence; **event routers and queues** (EventBridge, SNS, SQS, Amazon MQ) pass messages; **API and email services** (AppSync, SES) talk to clients and people. The basics of SQS, SNS and EventBridge are in [chapter 37](/chapters/37-aws-serverless-services-messaging-services/); this chapter adds what the exams test beyond them.

```mermaid
flowchart LR
  subgraph ORCH["Orchestration"]
    SF["🔀 Step Functions"]
    DF["λ Durable functions"]
  end
  subgraph EVT["Events and messages"]
    EB["🚌 EventBridge<br/>(bus, Pipes, Scheduler)"]
    SNS["📣 SNS"]
    SQS["📬 SQS"]
    MQ["🐇 Amazon MQ"]
  end
  subgraph EDGE["Clients and people"]
    AS["🔗 AppSync"]
    SES["📧 SES"]
  end
  ORCH --> EVT
  EDGE --> EVT
```

*Three families: orchestrate steps, route messages, reach clients and inboxes.*

Use these services when a process has several steps, several consumers, or must survive slow and failing parts.

## Key concepts

### Step Functions: Standard vs Express, Retry/Catch, integrations

| | **Standard** | **Express** |
|---|---|---|
| Max duration | 1 year | 5 minutes |
| Execution model | Exactly-once (unless you add Retry) | At-least-once (asynchronous) |
| History | In Step Functions, 90 days after completion | CloudWatch Logs |
| Billing | Per state transition | Per request and duration |
| `.sync` and `.waitForTaskToken` | Yes | No |
| Fits | Long, auditable business flows | High-volume, short event processing |

The type is chosen at creation and cannot be changed.

**Service integration patterns:**

- **Request Response** (default): call the API, move on.
- **Run a Job** (`.sync`): start a Glue job, ECS task, etc., and wait for it to finish.
- **Wait for Callback** (`.waitForTaskToken`): pause until someone returns a token.

**Error handling** is declared per state:

```json
"Retry": [{ "ErrorEquals": ["States.Timeout"], "IntervalSeconds": 3,
            "MaxAttempts": 3, "BackoffRate": 2, "MaxDelaySeconds": 30,
            "JitterStrategy": "FULL" }],
"Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "NotifyFailure" }]
```

- `Retry` repeats the state with exponential backoff; `Catch` sends the error to a fallback state (compensation, alert).
- `States.ALL` matches any error and must come last.

### Wait-for-task-token and human approval

```mermaid
sequenceDiagram
  participant SF as 🔀 Step Functions (Standard)
  participant L as λ Notify
  participant M as 👤 Manager
  participant API as 🚪 API Gateway + λ
  SF->>L: invoke with $$.Task.Token
  L->>M: email with Approve / Reject links (SES)
  Note over SF: paused, no compute billed
  M->>API: clicks Approve
  API->>SF: SendTaskSuccess(token)
  SF->>SF: continue to Fulfil
```

*The callback pattern: hand a token out, wait, resume when it comes back.*

- Use `SendTaskFailure` for rejection and a `HeartbeatSeconds` timeout so stuck tasks fail.
- Tokens must be returned by a principal in the same account.

### Lambda durable functions

**Lambda durable functions** let you write a multi-step workflow as normal code inside one Lambda function. The runtime **checkpoints** each step; on a wait or failure the function stops, then **replays** from the start using saved results, so finished steps do not run again.

| | Step Functions | Lambda durable functions |
|---|---|---|
| Define workflow in | Amazon States Language / visual designer | Your code (JavaScript/TypeScript, Python) |
| Max duration | 1 year (Standard) | Up to 1 year |
| Best at | Orchestrating many AWS services, visual audit | Lambda-centric business logic, tight code coupling |
| Waiting cost | No compute while waiting | No compute charge during waits |

- Code must be **deterministic** on replay: put random numbers, timestamps and side effects inside steps.
- Exam angle: "developers want to keep workflow in code, mostly Lambda" → durable functions; "coordinate many AWS services, visual" → Step Functions.

### EventBridge advanced

```mermaid
flowchart LR
  subgraph A["Account A"]
    APP["📦 App"] --> BUSA["🚌 Custom bus"]
    BUSA --> R["📏 Rule + input transformer"]
    BUSA -.-> ARC["🗄️ Archive"]
    ARC -. replay .-> BUSA
  end
  subgraph B["Account B"]
    BUSB["🚌 Bus<br/>(resource policy)"]
    Q["📬 SQS<br/>(resource policy)"]
  end
  R --> BUSB
  R --> Q
```

*Rules can send to a bus or directly to a target in another account; archives let you replay history.*

| Feature | What to remember |
|---|---|
| **Buses** | Default (AWS events), custom (your apps), partner (SaaS) |
| **Cross-account** | Receiver bus policy allows the sender; sender rule targets that bus (with an IAM role). Rules can also target SQS, SNS, Lambda, Kinesis or API Gateway in another account directly, if the target has a resource policy. Sender pays for cross-account events |
| **Input transformer** | Input paths pick fields; an input template builds a new payload (e.g. a readable SNS message) |
| **Archive and replay** | Archive all or filtered events with a retention period; replay a time window back to the **source bus** only |
| **Schema registry** | Stores event schemas; discovery infers them from a bus; download **code bindings** (Java, Python, TypeScript, Go) |

### EventBridge Pipes and Scheduler

```mermaid
flowchart LR
  S["📥 Source<br/>SQS, Kinesis, DynamoDB stream,<br/>MSK, Kafka, Amazon MQ"] --> F["🔍 Filter"] --> E["➕ Enrich<br/>(Lambda, Step Functions,<br/>API Gateway, API destination)"] --> T["🎯 One target"]
```

*A pipe is point-to-point: one source, optional filter and enrichment, one target.*

| | Rule on a bus | Pipe | Scheduler |
|---|---|---|---|
| Trigger | Event matches pattern | Record arrives in a polled source | Time (one-time, rate, cron) |
| Fan-out | Several targets per rule | One target | One target per schedule |
| Typical use | Route events between services | Replace "glue Lambda" between a stream/queue and a service | Run jobs at scale, with time zones |

Scheduler is covered hands-on in [chapter 38](/chapters/38-lab-12-automation-with-amazon-eventbridge-schedule/). Prefer it over scheduled rules for new work.

### SQS advanced

Visibility timeout, long polling, delay queues and DLQs are explained in [chapter 37](/chapters/37-aws-serverless-services-messaging-services/). Additions:

- **DLQ redrive:** move messages from the DLQ back to the source queue (or another queue) with system-optimized or custom velocity. A **redrive allow policy** controls which queues may use a queue as DLQ. `maxReceiveCount` can go up to 1,000.
- **Large messages:** the queue max is 1 MiB. For bigger payloads use the **Extended Client Library** (Java, Python), which stores the body in S3 and sends a pointer, up to 2 GiB.
- **Visibility timeout tuning:** for Lambda consumers set it to at least six times the function timeout; long jobs can extend it with `ChangeMessageVisibility`.
- Delay queues cap at 15 minutes; for longer waits use Scheduler or Step Functions.

### SNS advanced

| Feature | What to remember |
|---|---|
| **FIFO topics** | Ordered per message group, deduplicated; subscribers are SQS queues (FIFO or standard) |
| **Archive and replay (FIFO)** | Topic owner keeps messages up to 365 days; a subscriber replays a time window |
| **Filtering** | Filter policy on message attributes or body, per subscription |
| **Retries** | A delivery policy per protocol retries in phases (immediate, minimum delay, backoff, maximum delay); HTTP/S retry policy is customizable |
| **DLQ** | An SQS queue attached to a **subscription** catches messages after retries are exhausted; otherwise they are dropped |

### Amazon MQ, AppSync, SES

| Service | What it is | Pick it when |
|---|---|---|
| **Amazon MQ** | Managed **ActiveMQ** or **RabbitMQ** brokers; standard protocols (JMS/OpenWire, AMQP, MQTT, STOMP); single-instance or active/standby | Migrating existing broker apps without rewriting. New cloud-native apps → SQS/SNS |
| **AWS AppSync** | Managed **GraphQL** API; resolvers reach DynamoDB, Lambda, HTTP and more; **subscriptions** push real-time updates over WebSocket. **AppSync Events** offers plain WebSocket pub/sub channels | Mobile/web apps needing one API over many sources, offline or live updates. Auth: API key, Cognito user pools, IAM, Lambda |
| **Amazon SES** | Email sending service (transactional and bulk) | App emails, notifications. New accounts start in the **sandbox** per Region: only verified recipients, 200 messages per 24 h, 1 per second; request production access. From addresses must always be verified |

### Resilience patterns

```mermaid
stateDiagram-v2
  [*] --> Closed
  Closed --> Open: failures exceed threshold
  Open --> HalfOpen: after cool-down
  HalfOpen --> Closed: trial call succeeds
  HalfOpen --> Open: trial call fails
```

*Circuit breaker: stop calling a failing dependency, then test it carefully before trusting it again.*

| Pattern | Idea | AWS building blocks |
|---|---|---|
| **Retry with backoff + jitter** | Wait longer after each failure, add randomness so clients do not retry in sync | AWS SDK retry modes, Step Functions `BackoffRate` + `JitterStrategy` |
| **Idempotency** | Same request twice = same result once | Idempotency key stored in DynamoDB (conditional write); SQS FIFO dedup ID |
| **Circuit breaker** | Fail fast when a dependency is down | Step Functions state with DynamoDB status flag, or library in code |
| **Bulkhead** | Isolate resources so one failure cannot sink all | Separate queues per consumer, Lambda reserved concurrency, separate accounts |
| **Throttling / load leveling** | Limit incoming rate, buffer the rest | API Gateway throttling and usage plans, SQS buffer in front of workers |

Multi-Region resilience is in [chapter 80](/chapters/80-resilience-engineering-and-multi-region-architectu/).

### Choreography vs orchestration

```mermaid
flowchart LR
  subgraph CH["Choreography"]
    O1["🛒 Orders"] -->|OrderPlaced| BUS["🚌 EventBridge"]
    BUS --> P1["💳 Payments"]
    BUS --> S1["📦 Shipping"]
  end
  subgraph OR["Orchestration"]
    SFN["🔀 Step Functions"] --> P2["💳 Payments"]
    SFN --> S2["📦 Shipping"]
    SFN -->|"on error"| C2["↩️ Refund (saga)"]
  end
```

*Choreography: services react to events. Orchestration: one controller calls each step and handles failure.*

| | Choreography | Orchestration |
|---|---|---|
| Coupling | Loose; add consumers freely | Central definition knows every step |
| Visibility | Spread over many logs | One execution history |
| Error handling | Each service compensates itself | Central Retry/Catch, saga compensation |
| AWS | EventBridge, SNS, SQS | Step Functions, durable functions |

## X vs Y

| Requirement | Pick |
|---|---|
| Long business process, audit, human step | Step Functions Standard |
| Very high volume, short, idempotent | Step Functions Express |
| Workflow as code in Lambda | Lambda durable functions |
| Route events by content to many targets | EventBridge rule |
| Stream/queue → one target with filter and enrich | EventBridge Pipes |
| Run something at a time | EventBridge Scheduler |
| Buffer work for consumers | SQS |
| Push one message to many subscribers | SNS (+ SQS fan-out) |
| Existing JMS/AMQP/MQTT app | Amazon MQ |
| GraphQL or real-time to clients | AppSync |
| Send email | SES |

Pick **orchestration** when the order of steps and rollback matter and you need one place to see status. Pick **choreography** when teams own services independently and new consumers keep appearing. Most systems combine both.

## Job notes

- Give every async path a DLQ and an alarm: SQS redrive policy, SNS subscription DLQ, EventBridge target DLQ, Lambda on-failure destination.
- Make consumers idempotent; at-least-once delivery is the norm (SQS standard, Express workflows, EventBridge).
- Turn on EventBridge archives for important buses before you need them; replay cannot recover events never archived.
- Standard workflows with chatty loops get expensive per transition; move hot inner loops to Express or code.
- SES: set up domain verification and bounce/complaint handling before requesting production access.

**Exam traps**

- "Up to 1 year / human approval / exactly once" → Standard + `.waitForTaskToken`. "5 minutes, massive volume" → Express.
- "Wait for a Glue/ECS job to finish" → `.sync`.
- "Reprocess past events" → EventBridge archive and replay (or SNS FIFO replay).
- "Reshape event for target" → input transformer.
- "Connect DynamoDB stream to Step Functions, no code" → Pipes.
- "Message over 1 MiB" → S3 + pointer / Extended Client Library.
- "Migrate RabbitMQ/ActiveMQ, no code changes" → Amazon MQ.
- "GraphQL, real-time subscriptions" → AppSync.
- "SES emails only reach some users" → still in sandbox.
- "Retry storms" → exponential backoff with jitter.

## Cheat sheet

- Step Functions: Standard (1 yr, exactly-once, per transition) vs Express (5 min, at-least-once, per request/duration).
- Patterns: Request Response, `.sync`, `.waitForTaskToken` (+ heartbeat). Retry (backoff, jitter) and Catch.
- Durable functions: workflow in Lambda code, checkpoint and replay, up to 1 year.
- EventBridge: archive/replay to source bus, schema registry with code bindings, input transformer, cross-account via policies.
- Pipes: one source → filter → enrich → one target. Scheduler: time-based.
- SQS: 1 MiB max (Extended Client to 2 GiB), DLQ redrive, delay up to 15 min.
- SNS: FIFO → SQS only, archive up to 365 days, subscription DLQ, retry phases.
- Amazon MQ = lift-and-shift brokers; AppSync = GraphQL + real-time; SES = email (sandbox first).
- Resilience: backoff + jitter, idempotency, circuit breaker, bulkhead, throttling.

## AWS docs

- [Discover service integration patterns in Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html)
- [Lambda durable functions or Step Functions](https://docs.aws.amazon.com/lambda/latest/dg/durable-step-functions.html)
- [Archiving and replaying events in Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive.html)
- [Amazon EventBridge Pipes sources](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes-event-source.html)
- [Amazon SNS message delivery retries](https://docs.aws.amazon.com/sns/latest/dg/sns-message-delivery-retries.html)
