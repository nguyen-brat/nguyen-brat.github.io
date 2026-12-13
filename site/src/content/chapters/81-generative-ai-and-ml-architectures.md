---
section: 81
title: "Generative AI & ML Architectures"
part: "Beyond the Course: Migration, Cost, Resilience & AI"
kind: concept
status: done
readingTime: 12
lectures: ["Amazon Bedrock: models, on-demand vs batch vs provisioned throughput, cross-Region inference", "Bedrock Knowledge Bases and RAG design (vector stores)", "Bedrock Agents and Amazon Bedrock AgentCore", "Bedrock Guardrails and responsible AI controls", "Bedrock Evaluations and monitoring AI workloads", "Multi-account and private-network GenAI patterns", "SageMaker AI inference: real-time, serverless, asynchronous, batch transform", "AI services map: Comprehend, Rekognition, Textract, Transcribe, Polly, Translate, Lex, Kendra, Personalize", "Human-in-the-loop approval for AI with Step Functions"]
quiz:
  - question: "A chatbot in eu-west-1 is throttled at peak on a Bedrock model. Data must stay inside the EU. Which change raises throughput with the LEAST effort?"
    options:
      - "Use the global cross-Region inference profile"
      - "Call the model through the EU geographic cross-Region inference profile"
      - "Deploy the same model on a SageMaker AI real-time endpoint"
      - "Buy Provisioned Throughput with a 6-month term"
    answer: 1
    explanation: "A geographic inference profile routes requests across Regions inside the EU at no extra routing charge, so capacity rises while data stays in the geography. A global profile can send requests to any commercial Region, which breaks the residency rule."
  - question: "A company builds RAG over millions of rarely queried documents and wants the lowest-cost vector store that Bedrock Knowledge Bases manages natively. Which store fits?"
    options:
      - "Amazon S3 Vectors"
      - "Amazon OpenSearch Serverless"
      - "Amazon Neptune Analytics"
      - "A self-managed vector DB on EC2"
    answer: 0
    explanation: "S3 Vectors is a supported, cost-optimized vector store for knowledge bases and suits large, infrequently queried data. OpenSearch Serverless gives lower latency and hybrid search but has always-on capacity cost."
  - question: "Security wants every Bedrock model call in 30 member accounts to apply the same PII-masking guardrail, even if developers forget to pass a guardrail ID. What should the architect do?"
    options:
      - "Attach an SCP that denies InvokeModel without a guardrail"
      - "Ask each team to call ApplyGuardrail before every request"
      - "Enable model invocation logging and review logs weekly"
      - "Use Guardrails enforcement with an Amazon Bedrock policy in AWS Organizations"
    answer: 3
    explanation: "Organization-level guardrail enforcement applies a chosen guardrail to all model invocations in the target accounts or OUs. Asking teams to call ApplyGuardrail relies on every developer remembering it, and logging only detects problems later."
  - question: "Users upload 500 MB video files for ML analysis that takes up to 20 minutes per file. Traffic is bursty with long idle periods. Which SageMaker AI inference option is MOST cost-effective?"
    options:
      - "Real-time inference"
      - "Serverless inference"
      - "Asynchronous inference with scale to zero"
      - "Batch transform triggered per upload"
    answer: 2
    explanation: "Asynchronous inference queues requests, accepts payloads up to 1 GB, allows long processing, and can scale to zero when idle. Serverless inference limits payloads to 4 MB and processing to 60 seconds."
  - question: "An AI agent drafts refunds. Refunds over $1,000 must wait for a manager's approval, possibly for days, before money moves. Which design is simplest?"
    options:
      - "A Lambda function that polls a DynamoDB table every minute"
      - "SageMaker AI Augmented AI (A2I) human review loop"
      - "Step Functions task with .waitForTaskToken; the approval app calls SendTaskSuccess or SendTaskFailure"
      - "An SQS queue with a 14-day retention period"
    answer: 2
    explanation: "The callback pattern pauses the workflow until the token comes back, for up to a year, with no polling code. A2I moved to maintenance in 2026 and is for ML prediction review, not business approvals."
---

## What it is

A generative AI (GenAI) architecture wraps a **foundation model** (FM: a large pre-trained model) with your data, tools, safety controls and operations. On AWS the usual building blocks are **Amazon Bedrock** (models via API, Knowledge Bases, Guardrails, Evaluations), **Amazon Bedrock AgentCore** (run agents) and **SageMaker AI** (host your own models). The service intro is in [chapter 50](/chapters/50-aws-ml-ai-services/) and a RAG build in [Lab 16](/chapters/51-lab-16-build-rag-system-with-amazon-bedrock/).

```mermaid
flowchart TB
  U["👤 User / app"] --> AG["🤖 Agent<br/>(AgentCore)"]
  AG --> GR["🛡️ Guardrails"]
  GR --> FM["🧠 Bedrock model<br/>(inference profile)"]
  AG --> KB["📚 Knowledge Base<br/>(vector store)"]
  AG --> GW["🔌 Gateway tools<br/>(Lambda, APIs, MCP)"]
  AG --> SF["⏸️ Step Functions<br/>human approval"]
  FM -.-> OBS["📈 CloudWatch, logs,<br/>Evaluations"]
```

*Model in the middle; data, tools, safety and monitoring around it.*

Use it when a model must answer from your data, take actions, or both, under enterprise controls.

## Key concepts

### Bedrock models and inference options

| Option | When | Note |
|---|---|---|
| **On-demand** (Standard tier) | Default, pay per token | Shared quota with Priority and Flex |
| **Priority / Flex tiers** | Faster for a premium / cheaper but slower | Set `service_tier` per request; not every model supports every tier |
| **Reserved tier** | Mission-critical steady load | Reserved tokens-per-minute, 1 or 3 months; overflow goes to Standard |
| **Batch inference** | Large offline jobs | JSONL in S3, results to S3, lower per-token rate; no chat or tool calls |
| **Provisioned Throughput** | Custom (fine-tuned) models, fixed capacity | Model units, hourly; no commitment, 1 or 6 months |
| **Cross-Region inference** | More throughput, fewer throttles | **Geographic** profile (US, EU, APAC) or **global** profile; billed at source Region price |

```mermaid
flowchart LR
  A["📍 App in eu-west-1"] --> P["🧭 EU inference profile"]
  P --> R1["eu-west-1"]
  P --> R2["eu-central-1"]
  P --> R3["eu-west-3"]
```

*An inference profile spreads requests over Regions inside its geography (example Regions only).*

- CloudTrail logs the call in the source Region; the actual Region is in `additionalEventData.inferenceRegion`.
- Provisioned Throughput is not supported through inference profiles. Cost levers (prompt caching, tiers) are in [cost optimization](/chapters/79-cost-optimization-at-scale/).

### Knowledge Bases and RAG design

```mermaid
graph LR
  S["🪣 S3 / connectors"] --> C["✂️ Parse + chunk"]
  C --> E["🔢 Embedding model"]
  E --> V["🗄️ Vector store"]
  Q["❓ Question"] --> R["🔎 Retrieve (+ rerank)"]
  V --> R
  R --> G["🧠 Generate with sources"]
```

*Ingestion fills the vector store; each question retrieves chunks and grounds the answer.*

| Vector store (customer-managed KB) | Pick it when |
|---|---|
| **Amazon S3 Vectors** | Large, cost-sensitive, infrequently queried corpora |
| **OpenSearch Serverless** (default quick create) or **OpenSearch managed cluster** | Low latency, hybrid keyword + vector search |
| **Aurora PostgreSQL** (pgvector) | You already run Postgres and want SQL next to vectors |
| **Neptune Analytics** | GraphRAG: relationships between entities |
| Pinecone, Redis Enterprise Cloud, MongoDB Atlas | Existing third-party standard |

- A **Bedrock Managed** knowledge base manages the vector store for you (least control, least work); a **customer-managed** one uses a store you choose.
- **Structured data** KBs answer natural-language questions over Amazon Redshift (text-to-SQL).
- Design knobs: chunking strategy, metadata filters, reranking, and citations. Deleting a KB does not delete your vector store. Vector search detail: [OpenSearch](/chapters/63-data-warehouse-search-and-bi-redshift-opensearch-e/).

### Bedrock Agents and AgentCore

**Bedrock Agents** (2023 version) is now **Agents Classic**: in maintenance, closed to new customers from 30 July 2026. AWS recommends **AgentCore**; existing Knowledge Bases and Guardrails keep working.

| AgentCore service | Job |
|---|---|
| **Harness** | Managed agent loop: model + prompt + tools in one API call (closest to Agents Classic) |
| **Runtime** | Serverless, session-isolated hosting for agents built with any framework (Strands, LangGraph, CrewAI...) and any model |
| **Memory** | Short-term and long-term memory |
| **Gateway** | Turns Lambda, OpenAPI/Smithy APIs and MCP servers into MCP tools |
| **Identity** | Agent identity; inbound auth and outbound credentials with existing IdPs |
| **Policy** | Deterministic Cedar-compatible rules on every Gateway tool call |
| **Code Interpreter / Browser** | Sandboxed code execution / managed web browser |
| **Observability / Evaluations** | OpenTelemetry traces in CloudWatch / quality scoring of agent sessions |
| Also | Registry (catalog), Optimization (A/B tests), Payments |

### Guardrails and responsible AI

| Policy | Blocks or fixes |
|---|---|
| Content filters | Hate, insults, sexual, violence, misconduct, **prompt attacks** (text and images) |
| Denied topics | Subjects you define, such as investment advice |
| Word filters | Exact words, profanity, competitor names |
| Sensitive information | Block or **mask** PII; custom regex |
| Contextual grounding | Answers not grounded in the source or not relevant (hallucination) |
| Automated Reasoning checks | Verify claims against a formal policy and explain |

- Attach to model calls, agents and KBs, or call `ApplyGuardrail` on any text, including output from models outside Bedrock.
- **Guardrails enforcement**: an Amazon Bedrock policy in AWS Organizations applies a guardrail to every invocation in chosen accounts/OUs (Automated Reasoning is not supported there).

### Evaluations and monitoring

- **Bedrock Evaluations**: programmatic metrics, **LLM-as-a-judge**, human workers, and **RAG evaluations** of a KB (retrieval and generation) against ground truth. Run before choosing a model or changing prompts.
- **AgentCore Evaluations** score agent sessions and traces.
- **CloudWatch metrics**: `Invocations`, `InvocationLatency`, `InvocationThrottles`, `InputTokenCount`, `OutputTokenCount`, `TimeToFirstToken`.
- **Model invocation logging** (off by default) stores full prompts and responses in CloudWatch Logs or S3: needed for audit, and sensitive, so encrypt and restrict it. More in [observability](/chapters/73-operations-and-observability-deep-dive/).

### Multi-account and private-network patterns

```mermaid
flowchart LR
  subgraph W["🏢 Workload account (GenAI OU)"]
    L["λ App in private subnet"] --> EP["🔒 Interface endpoint<br/>bedrock-runtime"]
  end
  EP --> BR["🧠 Bedrock"]
  ORG["🏛️ Organizations"] -. "SCP: allowed models<br/>Bedrock policy: guardrail" .-> W
  W -. "logs" .-> LOG["📦 Log archive account"]
```

*Private path in, central rules down, logs out.*

- **PrivateLink**: interface VPC endpoints for Bedrock (`bedrock-runtime`, `bedrock-agent-runtime` and others) and AgentCore; add an **endpoint policy** to limit actions. See [PrivateLink](/chapters/33-aws-networking-services-aws-privatelink/).
- **SCPs** allowlist models with `NotResource` on foundation-model ARNs. The old Model access page is no longer the control point; use SCP and IAM.
- **Managed entitlements**: subscribe to AWS Marketplace models once centrally and share access via AWS License Manager.
- Use a GenAI OU, central guardrails, invocation logs to a log archive account, and application inference profiles per team for cost tags.

### SageMaker AI inference options

| Option | Best for | Limits (docs) |
|---|---|---|
| **Real-time** | Low latency, steady traffic, persistent endpoint | Check current payload and timeout limits |
| **Serverless** | Intermittent traffic, no instances to manage | Up to 4 MB payload, 60 s processing; no GPU |
| **Asynchronous** | Large payloads, long processing, queue-based | Up to 1 GB, up to 1 hour; scale to zero |
| **Batch transform** | Offline scoring of a whole dataset | GB-size datasets, no persistent endpoint |

- Choose Bedrock first for FMs it offers; use SageMaker AI for your own or open models needing custom containers or GPUs.

### AI services map

| Need | Service |
|---|---|
| Sentiment, entities, PII in text | Comprehend |
| Objects, faces, moderation in images/video | Rekognition |
| Text, forms, tables from documents | Textract |
| Speech to text / text to speech | Transcribe / Polly |
| Translation | Translate |
| Voice and chat bots | Lex |
| Recommendations | Personalize |
| Enterprise search | Kendra: maintenance, closed to new customers from 30 July 2026; new builds use Bedrock Knowledge Bases |

### Human-in-the-loop with Step Functions

```mermaid
sequenceDiagram
  participant SF as ⏸️ Step Functions
  participant M as 🧠 Bedrock
  participant N as 📧 SNS / app
  participant H as 👩‍💼 Approver
  SF->>M: generate draft (InvokeModel)
  SF->>N: send draft + task token (.waitForTaskToken)
  N->>H: approve / reject link
  H->>SF: SendTaskSuccess or SendTaskFailure
  SF->>SF: continue or stop
```

*The workflow sleeps on a task token until a person answers.*

- A callback can wait until the execution's one-year limit; add a heartbeat or timeout and an escalation path.
- Task tokens must be returned by principals in the same account.
- Step Functions also calls Bedrock directly (optimized integration), so no Lambda is needed for the model step.

## X vs Y

| | Bedrock | SageMaker AI | AI services |
|---|---|---|---|
| You manage | Prompts, data, guardrails | Model, container, endpoint | Almost nothing |
| Models | Many FMs via one API | Any (yours or open) | Fixed task models |
| Scales to zero | Yes (on-demand) | Serverless, async | Yes |
| Pick when | GenAI with listed FMs | Custom training or hosting | A standard task fits |

| | Knowledge Base (RAG) | Fine-tuning |
|---|---|---|
| Fresh data | Re-sync, minutes | Retrain |
| Citations | Yes | No |
| Cost shape | Vector store + tokens | Training + Provisioned Throughput |

Pick **RAG** for changing facts and citations; pick **fine-tuning** for style or a narrow task the base model does badly.

## Job notes

- Start with a small Evaluations dataset; rerun it on every prompt or model change.
- Turn on invocation logging, encrypt with KMS, keep it out of developers' reach.
- Handle `ThrottlingException` with backoff, inference profiles, and quota requests before launch.
- Keep KB source data access-controlled; use metadata filters per tenant.

**Exam traps**

- "Data must stay in the EU, more throughput" → **geographic inference profile**, not global.
- "Fine-tuned model in production" → **Provisioned Throughput**.
- "Cheapest vector store, rarely queried" → **S3 Vectors**; "hybrid search, low latency" → **OpenSearch**.
- "Block PII / hallucination" → **Guardrails** (sensitive info / contextual grounding).
- "Same guardrail for all accounts" → **Guardrails enforcement** via Organizations.
- "Bedrock without internet" → **interface VPC endpoint**.
- "Payload 1 GB, minutes to process" → **SageMaker async**.
- "Approval before action" → **Step Functions waitForTaskToken**.
- "Enterprise search, new build" → **Bedrock Knowledge Bases** (Kendra is in maintenance).

## Cheat sheet

- Bedrock tiers: Standard, Priority, Flex, Reserved; plus batch, Provisioned Throughput, cross-Region profiles.
- KB stores: S3 Vectors, OpenSearch (Serverless/managed), Aurora PG, Neptune Analytics, partners.
- Agents Classic in maintenance → AgentCore (Harness, Runtime, Memory, Gateway, Identity, Policy, Observability, Evaluations).
- Guardrails: content, topics, words, PII, grounding, Automated Reasoning; org enforcement.
- Evaluations: programmatic, LLM judge, human, RAG.
- Private: PrivateLink + endpoint policy; SCP model allowlist.
- SageMaker AI: real-time, serverless (4 MB), async (1 GB, 1 h), batch transform.
- HITL: Step Functions task token.

## AWS docs

- [What is Amazon Bedrock AgentCore?](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Bedrock Agents Classic maintenance mode](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html)
- [Guardrails enforcements across accounts](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html)
- [Bedrock interface VPC endpoints](https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html)
- [SageMaker AI inference options](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model-options.html)
