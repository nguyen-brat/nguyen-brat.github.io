---
section: 82
title: "Exam Map: SAA-C03 & SAP-C03 Coverage"
part: "Beyond the Course: Migration, Cost, Resilience & AI"
kind: intro
status: done
readingTime: 8
lectures: ["SAA-C03 domains and weights","SAP-C03 domains and weights (SAP-C02 retired 2026-11-16)","Every in-scope service mapped to a chapter","Study order for SAA then SAP"]
quiz:
  - question: "You plan to sit the Solutions Architect Professional exam in January 2027. Which exam guide should you study from?"
    options:
      - "SAP-C02, because most practice tests still use it"
      - "SAA-C03, because Professional reuses the Associate guide"
      - "SAP-C03, because it replaced SAP-C02 on 17 November 2026"
    answer: 2
    explanation: "SAP-C02 was used until 16 November 2026 and SAP-C03 from 17 November 2026. Old SAP-C02 practice tests still help with core design, but they miss the new AI/ML, Cloud WAN, VPC Lattice and resilience-testing topics."
  - question: "Which SAA-C03 domain carries the most weight, so a weak score there hurts most?"
    options:
      - "Design Cost-Optimized Architectures"
      - "Design High-Performing Architectures"
      - "Design Secure Architectures"
    answer: 2
    explanation: "Design Secure Architectures is 30% of scored content, ahead of Resilient (26%), High-Performing (24%) and Cost-Optimized (20%)."
  - question: "A friend studying for SAP-C03 spends a week on AWS IoT Greengrass and Amazon WorkSpaces. What do you tell them?"
    options:
      - "Good choice, they are new on SAP-C03"
      - "They are only tested as multiple-response questions"
      - "Those were removed from the SAP-C03 in-scope list; spend the time on Bedrock, multi-account governance and resilience instead"
    answer: 2
    explanation: "SAP-C03 dropped the IoT, end-user computing and media categories. It added Bedrock, SageMaker AI as a parent entry, Cloud WAN, VPC Lattice, Resilience Hub and Fault Injection Service."
---

## What it is

This page is your checklist. Chapters 1–60 follow the Udemy course. Chapters 61–81 add what the course skips but the exams test. The table below maps every in-scope service from the official SAA-C03 and SAP-C03 exam guides to the chapters that teach it.

```mermaid
flowchart LR
  C["Course chapters 1-60"] --> SAA["SAA-C03 (Associate)"]
  X["Beyond the course 61-81"] --> SAA
  SAA --> SAP["SAP-C03 (Professional)"]
  X --> SAP
```
*Course chapters give the base. Chapters 61-81 cover what the course does not, for both exams.*

## Key concepts

### The two exams at a glance

| | SAA-C03 (Associate) | SAP-C03 (Professional) |
|---|---|---|
| Scored questions | 50 (+15 unscored) | 65 (+10 unscored) |
| Passing score | 720 / 1000 | 750 / 1000 |
| Domains | Secure 30%, Resilient 26%, High-performing 24%, Cost-optimized 20% | Cloud-built architecture and AI 25%, Security, compliance and governance 25%, Cost 15%, Resilience, migration and continuity 15%, Operational excellence and automation 20% |
| Question style | One service picks the answer | Several services are right; pick the one that best fits every constraint |

```mermaid
pie title SAP-C03 domain weights
  "Architecture & AI" : 25
  "Security & governance" : 25
  "Operations & automation" : 20
  "Cost" : 15
  "Resilience & migration" : 15
```
*Security and governance now weigh as much as design.*

### What changed from SAP-C02 to SAP-C03

- **Added:** Bedrock, SageMaker AI (as the parent of the AI services), MemoryDB, Security Lake, Verified Permissions, Verified Access, VPC Lattice, Cloud WAN, Application Auto Scaling, CDK, CodeCommit, Clean Rooms, Cost Categories, Reserved Instances, Data Transfer Terminal, Distro for OpenTelemetry, Fault Injection Service, Local Zones, Resilience Hub, AWS Transform, Data Lifecycle Manager.
- **Removed:** all IoT services, WorkSpaces, AppStream 2.0, Elastic Transcoder, Kinesis Video Streams, Lightsail, Pinpoint, SES, Amplify, App Runner, Batch, CodeArtifact, CodeGuru, Data Exchange, Device Farm, Health Dashboard, License Manager, Proton, Service Catalog, Wavelength. Most of these are still on SAA-C03, so they still have short sections here.
- **New task themes:** serverless data pipelines, durable workflows, service mesh, multi-tenant isolation, RAG and AI agents, IPv6 migration, lakehouse, post-quantum crypto, observability cost, synthetic and real-user monitoring, safe auto-remediation.

### Service to chapter map

### Analytics

| Service | Exam | Read |
|---|---|---|
| Athena | SAA + SAP | [16](/chapters/16-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/), [64](/chapters/64-data-lakes-etl-and-data-sharing/) |
| Glue (Data Catalog, ETL, DataBrew) | SAA + SAP | [16](/chapters/16-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/), [64](/chapters/64-data-lakes-etl-and-data-sharing/) |
| Lake Formation | SAA + SAP | [16](/chapters/16-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/), [64](/chapters/64-data-lakes-etl-and-data-sharing/) |
| EMR | SAA + SAP | [63](/chapters/63-data-warehouse-search-and-bi-redshift-opensearch-e/) |
| Redshift (+ Spectrum) | SAA + SAP | [63](/chapters/63-data-warehouse-search-and-bi-redshift-opensearch-e/) |
| OpenSearch Service | SAA + SAP | [63](/chapters/63-data-warehouse-search-and-bi-redshift-opensearch-e/) |
| Amazon Quick / QuickSight | SAA + SAP | [63](/chapters/63-data-warehouse-search-and-bi-redshift-opensearch-e/) |
| Kinesis Data Streams | SAA + SAP | [62](/chapters/62-real-time-streaming-kinesis-firehose-flink-and-msk/) |
| Data Firehose, Managed Service for Apache Flink, Kinesis Video Streams | SAA | [62](/chapters/62-real-time-streaming-kinesis-firehose-flink-and-msk/) |
| MSK (Kafka) | SAA + SAP | [62](/chapters/62-real-time-streaming-kinesis-firehose-flink-and-msk/) |
| AppFlow | SAA + SAP | [64](/chapters/64-data-lakes-etl-and-data-sharing/) |
| Clean Rooms | SAP | [64](/chapters/64-data-lakes-etl-and-data-sharing/) |
| Data Exchange, Data Pipeline | SAA | [64](/chapters/64-data-lakes-etl-and-data-sharing/) |

### Application integration

| Service | Exam | Read |
|---|---|---|
| SQS, SNS | SAA + SAP | [37](/chapters/37-aws-serverless-services-messaging-services/), [66](/chapters/66-workflows-and-application-integration-deep-dive/) |
| EventBridge (+ Pipes, Scheduler) | SAA + SAP | [37](/chapters/37-aws-serverless-services-messaging-services/), [38](/chapters/38-lab-12-automation-with-amazon-eventbridge-schedule/), [66](/chapters/66-workflows-and-application-integration-deep-dive/) |
| Step Functions | SAA + SAP | [66](/chapters/66-workflows-and-application-integration-deep-dive/) |
| Amazon MQ | SAA + SAP | [66](/chapters/66-workflows-and-application-integration-deep-dive/) |
| AppSync | SAA | [66](/chapters/66-workflows-and-application-integration-deep-dive/) |
| SES | SAA | [66](/chapters/66-workflows-and-application-integration-deep-dive/) |

### Cost management

| Service | Exam | Read |
|---|---|---|
| Budgets, Cost Explorer, CUR / Data Exports | SAA + SAP | [3](/chapters/03-create-and-setup-your-aws-account/), [79](/chapters/79-cost-optimization-at-scale/) |
| Cost Categories | SAP | [79](/chapters/79-cost-optimization-at-scale/) |
| Savings Plans, Reserved Instances | SAA + SAP | [6](/chapters/06-aws-compute-services-amazon-ec2/), [24](/chapters/24-aws-database-caching-and-migration/), [79](/chapters/79-cost-optimization-at-scale/) |

### Compute

| Service | Exam | Read |
|---|---|---|
| EC2 (types, pricing, placement, Nitro) | SAA + SAP | [6](/chapters/06-aws-compute-services-amazon-ec2/), [67](/chapters/67-ec2-auto-scaling-and-load-balancing-deep-dive/) |
| EC2 Auto Scaling, Application Auto Scaling | SAA + SAP | [26](/chapters/26-aws-auto-scaling/), [27](/chapters/27-lab-10-auto-scaling/), [67](/chapters/67-ec2-auto-scaling-and-load-balancing-deep-dive/) |
| Elastic Load Balancing | SAA + SAP | [7](/chapters/07-lab-01-build-first-3-tiers-web-application-on-amaz/), [26](/chapters/26-aws-auto-scaling/), [67](/chapters/67-ec2-auto-scaling-and-load-balancing-deep-dive/) |
| Lambda | SAA + SAP | [8](/chapters/08-aws-computes-aws-lambda-and-containers/), [35](/chapters/35-aws-serverless-services-lambda-and-dynamodb-and-ap/), [68](/chapters/68-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| Fargate | SAA + SAP | [9](/chapters/09-lab-02-build-your-first-container-cluster-with-ama/), [61](/chapters/61-amazon-eks-and-containers-deep-dive/) |
| Elastic Beanstalk | SAA + SAP | [40](/chapters/40-aws-operation-services-iac/), [68](/chapters/68-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| Batch, Lightsail, Serverless Application Repository | SAA | [68](/chapters/68-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| Outposts, Local Zones, Wavelength, VMware Cloud on AWS | SAA + SAP | [48](/chapters/48-aws-edge-services/), [68](/chapters/68-serverless-paas-hybrid-and-edge-compute-deep-dive/) |

### Containers

| Service | Exam | Read |
|---|---|---|
| ECS, ECR | SAA + SAP | [9](/chapters/09-lab-02-build-your-first-container-cluster-with-ama/), [46](/chapters/46-lab-14-ci-cd-part-3-amazon-ecs-rolling-update/), [47](/chapters/47-lab-14-ci-cd-part-3-amazon-ecs-blue-green-deployme/), [61](/chapters/61-amazon-eks-and-containers-deep-dive/) |
| EKS, EKS Anywhere, EKS Distro, ECS Anywhere | SAA + SAP | [8](/chapters/08-aws-computes-aws-lambda-and-containers/), [61](/chapters/61-amazon-eks-and-containers-deep-dive/) |
| App Runner | SAA | [61](/chapters/61-amazon-eks-and-containers-deep-dive/) |

### Database

| Service | Exam | Read |
|---|---|---|
| RDS | SAA + SAP | [20](/chapters/20-aws-database-services-amazon-rds/), [65](/chapters/65-purpose-built-databases-and-advanced-database-patt/) |
| Aurora (+ Serverless, Global Database) | SAA + SAP | [21](/chapters/21-aws-database-services-amazon-aurora/), [65](/chapters/65-purpose-built-databases-and-advanced-database-patt/) |
| DynamoDB (+ DAX, Streams, global tables) | SAA + SAP | [23](/chapters/23-aws-database-services-amazon-dynamodb/), [65](/chapters/65-purpose-built-databases-and-advanced-database-patt/) |
| ElastiCache, MemoryDB | SAA + SAP | [24](/chapters/24-aws-database-caching-and-migration/), [65](/chapters/65-purpose-built-databases-and-advanced-database-patt/) |
| DocumentDB, Neptune, Keyspaces, Timestream | SAA + SAP | [19](/chapters/19-aws-database-services-intro/), [65](/chapters/65-purpose-built-databases-and-advanced-database-patt/) |

### Developer tools & IaC

| Service | Exam | Read |
|---|---|---|
| CloudFormation, CDK | SAA + SAP | [41](/chapters/41-lab-13-infrastructure-as-code-aws-cloudformation/), [42](/chapters/42-lab-13-infrastructure-as-code-aws-cdk/), [74](/chapters/74-ci-cd-iac-and-deployment-strategies-at-scale/) |
| CodeBuild, CodeDeploy, CodePipeline, CodeCommit | SAP | [44](/chapters/44-lab-14-ci-cd-part-1-amazon-ec2/), [45](/chapters/45-lab-14-ci-cd-part-2-alb-and-asg/), [46](/chapters/46-lab-14-ci-cd-part-3-amazon-ecs-rolling-update/), [47](/chapters/47-lab-14-ci-cd-part-3-amazon-ecs-blue-green-deployme/), [74](/chapters/74-ci-cd-iac-and-deployment-strategies-at-scale/) |
| X-Ray, Distro for OpenTelemetry | SAA + SAP | [73](/chapters/73-operations-and-observability-deep-dive/) |

### Front-end, end-user, media

| Service | Exam | Read |
|---|---|---|
| API Gateway | SAA + SAP | [35](/chapters/35-aws-serverless-services-lambda-and-dynamodb-and-ap/), [68](/chapters/68-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| Amplify, Device Farm | SAA | [68](/chapters/68-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| WorkSpaces, AppStream 2.0 (SAP-C02 only) | older SAP-C02 | [68](/chapters/68-serverless-paas-hybrid-and-edge-compute-deep-dive/) |

### Machine learning & AI

| Service | Exam | Read |
|---|---|---|
| Bedrock (Knowledge Bases, Agents, AgentCore, Guardrails) | SAP | [50](/chapters/50-aws-ml-ai-services/), [51](/chapters/51-lab-16-build-rag-system-with-amazon-bedrock/), [81](/chapters/81-generative-ai-and-ml-architectures/) |
| SageMaker AI | SAA + SAP | [50](/chapters/50-aws-ml-ai-services/), [81](/chapters/81-generative-ai-and-ml-architectures/) |
| Comprehend, Lex, Polly, Rekognition, Textract, Transcribe, Translate | SAA | [50](/chapters/50-aws-ml-ai-services/), [81](/chapters/81-generative-ai-and-ml-architectures/) |

### Management & governance

| Service | Exam | Read |
|---|---|---|
| CloudWatch | SAA + SAP | [28](/chapters/28-aws-monitoring-amazon-cloudwatch-and-aws-cloudtrai/), [73](/chapters/73-operations-and-observability-deep-dive/) |
| CloudTrail | SAA + SAP | [28](/chapters/28-aws-monitoring-amazon-cloudwatch-and-aws-cloudtrai/), [73](/chapters/73-operations-and-observability-deep-dive/) |
| Config | SAA + SAP | [72](/chapters/72-governance-at-scale-organizations-control-tower-co/) |
| Organizations, Control Tower | SAA + SAP | [52](/chapters/52-multi-account-strategy/), [72](/chapters/72-governance-at-scale-organizations-control-tower-co/) |
| RAM | SAA + SAP | [72](/chapters/72-governance-at-scale-organizations-control-tower-co/), [76](/chapters/76-multi-vpc-edge-and-global-network-design/) |
| Systems Manager | SAA + SAP | [6](/chapters/06-aws-compute-services-amazon-ec2/), [73](/chapters/73-operations-and-observability-deep-dive/) |
| Compute Optimizer, Trusted Advisor | SAA + SAP | [8](/chapters/08-aws-computes-aws-lambda-and-containers/), [79](/chapters/79-cost-optimization-at-scale/) |
| Service Catalog, License Manager, Health Dashboard, Proton, Well-Architected Tool | SAA | [72](/chapters/72-governance-at-scale-organizations-control-tower-co/) |
| Service Quotas | SAP | [72](/chapters/72-governance-at-scale-organizations-control-tower-co/) |
| Managed Grafana, Managed Service for Prometheus | SAA | [73](/chapters/73-operations-and-observability-deep-dive/) |
| Resilience Hub | SAP | [80](/chapters/80-resilience-engineering-and-multi-region-architectu/) |

### Migration & transfer

| Service | Exam | Read |
|---|---|---|
| Transform MGN (Application Migration Service), Application Discovery Service | SAA + SAP | [78](/chapters/78-migration-and-modernization/) |
| AWS Transform | SAP | [78](/chapters/78-migration-and-modernization/) |
| DMS, SCT | SAA + SAP | [24](/chapters/24-aws-database-caching-and-migration/), [78](/chapters/78-migration-and-modernization/) |
| DataSync, Storage Gateway | SAA + SAP | [14](/chapters/14-aws-storage-services-amazon-s3/), [77](/chapters/77-storage-deep-dive-for-the-exams/), [78](/chapters/78-migration-and-modernization/) |
| Snow Family, Data Transfer Terminal | SAA + SAP | [14](/chapters/14-aws-storage-services-amazon-s3/), [34](/chapters/34-aws-data-transfer/), [78](/chapters/78-migration-and-modernization/) |
| Transfer Family | SAA + SAP | [78](/chapters/78-migration-and-modernization/) |

### Networking & content delivery

| Service | Exam | Read |
|---|---|---|
| VPC (subnets, NAT, SG/NACL, IPv6) | SAA + SAP | [5](/chapters/05-networking-basic/), [76](/chapters/76-multi-vpc-edge-and-global-network-design/) |
| VPC endpoints, PrivateLink | SAA + SAP | [29](/chapters/29-aws-networking-services-vpc-endpoints/), [33](/chapters/33-aws-networking-services-aws-privatelink/) |
| VPC peering, Transit Gateway | SAA + SAP | [30](/chapters/30-aws-networking-services-vpc-peering/), [31](/chapters/31-aws-networking-services-aws-transit-gateway/), [76](/chapters/76-multi-vpc-edge-and-global-network-design/) |
| Cloud WAN, VPC Lattice | SAP | [76](/chapters/76-multi-vpc-edge-and-global-network-design/) |
| Direct Connect, Site-to-Site VPN, Client VPN | SAA + SAP | [32](/chapters/32-aws-networking-services-hybrid-connections/), [75](/chapters/75-hybrid-connectivity-and-dns-deep-dive/) |
| Route 53 (+ Resolver, hybrid DNS) | SAA + SAP | [48](/chapters/48-aws-edge-services/), [75](/chapters/75-hybrid-connectivity-and-dns-deep-dive/), [76](/chapters/76-multi-vpc-edge-and-global-network-design/) |
| CloudFront | SAA + SAP | [48](/chapters/48-aws-edge-services/), [49](/chapters/49-lab-15-configure-amazon-cloudfront-distribution-wi/), [76](/chapters/76-multi-vpc-edge-and-global-network-design/) |
| Global Accelerator | SAA + SAP | [48](/chapters/48-aws-edge-services/), [76](/chapters/76-multi-vpc-edge-and-global-network-design/) |

### Security, identity & compliance

| Service | Exam | Read |
|---|---|---|
| IAM, STS | SAA + SAP | [4](/chapters/04-aws-identity-and-access-management-iam/), [69](/chapters/69-identity-deep-dive-iam-federation-cognito-and-dire/) |
| IAM Identity Center, Directory Service, Cognito | SAA + SAP | [4](/chapters/04-aws-identity-and-access-management-iam/), [69](/chapters/69-identity-deep-dive-iam-federation-cognito-and-dire/) |
| Verified Permissions, Verified Access | SAP | [69](/chapters/69-identity-deep-dive-iam-federation-cognito-and-dire/) |
| KMS, CloudHSM, ACM, Secrets Manager | SAA + SAP | [39](/chapters/39-aws-security-services/), [70](/chapters/70-data-protection-kms-cloudhsm-secrets-and-encryptio/) |
| Macie | SAA | [39](/chapters/39-aws-security-services/), [70](/chapters/70-data-protection-kms-cloudhsm-secrets-and-encryptio/) |
| WAF, Shield, Firewall Manager, Network Firewall | SAA + SAP | [39](/chapters/39-aws-security-services/), [71](/chapters/71-threat-detection-network-protection-and-compliance/) |
| GuardDuty, Inspector, Security Hub | SAA + SAP | [39](/chapters/39-aws-security-services/), [71](/chapters/71-threat-detection-network-protection-and-compliance/) |
| Detective, Artifact | SAA | [71](/chapters/71-threat-detection-network-protection-and-compliance/) |
| Security Lake | SAP | [71](/chapters/71-threat-detection-network-protection-and-compliance/) |

### Storage

| Service | Exam | Read |
|---|---|---|
| S3, S3 Glacier | SAA + SAP | [14](/chapters/14-aws-storage-services-amazon-s3/), [15](/chapters/15-lab-05-build-image-upload-application-with-amazon/), [18](/chapters/18-amazon-s3-files-new/), [70](/chapters/70-data-protection-kms-cloudhsm-secrets-and-encryptio/), [77](/chapters/77-storage-deep-dive-for-the-exams/) |
| EBS, Data Lifecycle Manager | SAA + SAP | [10](/chapters/10-aws-storage-services-aws-ebs/), [77](/chapters/77-storage-deep-dive-for-the-exams/) |
| EFS, FSx (all types) | SAA + SAP | [12](/chapters/12-aws-storage-services-amazon-efs-and-fsx/), [77](/chapters/77-storage-deep-dive-for-the-exams/) |
| AWS Backup | SAA + SAP | [55](/chapters/55-lab-17-build-dr-site-on-aws-backup-and-restore-str/), [70](/chapters/70-data-protection-kms-cloudhsm-secrets-and-encryptio/), [77](/chapters/77-storage-deep-dive-for-the-exams/) |
| Elastic Disaster Recovery | SAP | [53](/chapters/53-aws-disaster-recovery/), [80](/chapters/80-resilience-engineering-and-multi-region-architectu/) |

### Testing & resilience

| Service | Exam | Read |
|---|---|---|
| Fault Injection Service | SAP | [80](/chapters/80-resilience-engineering-and-multi-region-architectu/) |

### Study order

```mermaid
flowchart TD
  A["1. Course 1-60"] --> B["2. Exam prep 60 + practice test"]
  B --> C["3. SAA-C03"]
  C --> D["4. Beyond the course 61-81"]
  D --> E["5. SAP-C03 practice tests"]
  E --> F["6. SAP-C03"]
```
*For SAA, read 61–81 lightly, focusing on the "Exam traps" lists. For SAP, read them all.*

- **SAA only:** chapters 1–60, then from chapters 61-81 read 61, 62, 63, 65, 66, 67, 69, 70, 71, 77 (cover the services in the table marked SAA).
- **SAP:** everything. Spend the most time on 69–76 (governance, security and networking at scale), 78 (migration), 80 (resilience) and 81 (AI).

## Cheat sheet

- SAP-C02 ended on 2026-11-16. Study from the **SAP-C03** guide.
- SAA-C03: 50 scored questions, pass at 720, Secure is 30%.
- SAP-C03: 65 scored questions, pass at 750, Security and governance is 25%.
- "Exam: SAA" in the table means SAP-C03 dropped the service, but SAA-C03 still lists it.
- Each chapter from 61 to 81 ends **Job notes** with an **Exam traps** list. Reread those the day before the exam.
- AWS can change the in-scope lists at any time. Check the guides below before you book.

## AWS docs

- [SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)
- [SAA-C03 in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html)
- [SAP-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html)
- [SAP-C03 in-scope and out-of-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html)
- [Comparison of SAP-C02 and SAP-C03](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html)
