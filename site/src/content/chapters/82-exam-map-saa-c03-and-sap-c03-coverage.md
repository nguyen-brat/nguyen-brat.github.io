---
section: 82
title: "Exam Map: SAA-C03 & SAP-C03 Coverage"
part: "Capstone & Exam Prep"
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

This page is your checklist. Chapters tagged with a Udemy section follow the course. Chapters marked "Beyond the course" add what the course skips but the exams test; each sits next to the course chapters on the same topic. The table below maps every in-scope service from the official SAA-C03 and SAP-C03 exam guides to the chapters that teach it.

```mermaid
flowchart LR
  C["Course chapters"] --> SAA["SAA-C03 (Associate)"]
  X["Beyond the course chapters"] --> SAA
  SAA --> SAP["SAP-C03 (Professional)"]
  X --> SAP
```
*Course chapters give the base. Beyond-the-course chapters cover what the course does not, for both exams.*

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
| Athena | SAA + SAP | [29](/chapters/29-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/), [32](/chapters/32-data-lakes-etl-and-data-sharing/) |
| Glue (Data Catalog, ETL, DataBrew) | SAA + SAP | [29](/chapters/29-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/), [32](/chapters/32-data-lakes-etl-and-data-sharing/) |
| Lake Formation | SAA + SAP | [29](/chapters/29-lab-06-build-a-data-lake-with-amazon-s3-and-aws-la/), [32](/chapters/32-data-lakes-etl-and-data-sharing/) |
| EMR | SAA + SAP | [31](/chapters/31-data-warehouse-search-and-bi-redshift-opensearch-e/) |
| Redshift (+ Spectrum) | SAA + SAP | [31](/chapters/31-data-warehouse-search-and-bi-redshift-opensearch-e/) |
| OpenSearch Service | SAA + SAP | [31](/chapters/31-data-warehouse-search-and-bi-redshift-opensearch-e/) |
| Amazon Quick / QuickSight | SAA + SAP | [31](/chapters/31-data-warehouse-search-and-bi-redshift-opensearch-e/) |
| Kinesis Data Streams | SAA + SAP | [30](/chapters/30-real-time-streaming-kinesis-firehose-flink-and-msk/) |
| Data Firehose, Managed Service for Apache Flink, Kinesis Video Streams | SAA | [30](/chapters/30-real-time-streaming-kinesis-firehose-flink-and-msk/) |
| MSK (Kafka) | SAA + SAP | [30](/chapters/30-real-time-streaming-kinesis-firehose-flink-and-msk/) |
| AppFlow | SAA + SAP | [32](/chapters/32-data-lakes-etl-and-data-sharing/) |
| Clean Rooms | SAP | [32](/chapters/32-data-lakes-etl-and-data-sharing/) |
| Data Exchange, Data Pipeline | SAA | [32](/chapters/32-data-lakes-etl-and-data-sharing/) |

### Application integration

| Service | Exam | Read |
|---|---|---|
| SQS, SNS | SAA + SAP | [48](/chapters/48-aws-serverless-services-messaging-services/), [50](/chapters/50-workflows-and-application-integration-deep-dive/) |
| EventBridge (+ Pipes, Scheduler) | SAA + SAP | [48](/chapters/48-aws-serverless-services-messaging-services/), [49](/chapters/49-lab-12-automation-with-amazon-eventbridge-schedule/), [50](/chapters/50-workflows-and-application-integration-deep-dive/) |
| Step Functions | SAA + SAP | [50](/chapters/50-workflows-and-application-integration-deep-dive/) |
| Amazon MQ | SAA + SAP | [50](/chapters/50-workflows-and-application-integration-deep-dive/) |
| AppSync | SAA | [50](/chapters/50-workflows-and-application-integration-deep-dive/) |
| SES | SAA | [50](/chapters/50-workflows-and-application-integration-deep-dive/) |

### Cost management

| Service | Exam | Read |
|---|---|---|
| Budgets, Cost Explorer, CUR / Data Exports | SAA + SAP | [3](/chapters/03-create-and-setup-your-aws-account/), [71](/chapters/71-cost-optimization-at-scale/) |
| Cost Categories | SAP | [71](/chapters/71-cost-optimization-at-scale/) |
| Savings Plans, Reserved Instances | SAA + SAP | [7](/chapters/07-aws-compute-services-amazon-ec2/), [26](/chapters/26-aws-database-caching-and-migration/), [71](/chapters/71-cost-optimization-at-scale/) |

### Compute

| Service | Exam | Read |
|---|---|---|
| EC2 (types, pricing, placement, Nitro) | SAA + SAP | [7](/chapters/07-aws-compute-services-amazon-ec2/), [36](/chapters/36-ec2-auto-scaling-and-load-balancing-deep-dive/) |
| EC2 Auto Scaling, Application Auto Scaling | SAA + SAP | [33](/chapters/33-aws-auto-scaling/), [34](/chapters/34-lab-10-auto-scaling/), [36](/chapters/36-ec2-auto-scaling-and-load-balancing-deep-dive/) |
| Elastic Load Balancing | SAA + SAP | [8](/chapters/08-lab-01-build-first-3-tiers-web-application-on-amaz/), [33](/chapters/33-aws-auto-scaling/), [36](/chapters/36-ec2-auto-scaling-and-load-balancing-deep-dive/) |
| Lambda | SAA + SAP | [9](/chapters/09-aws-computes-aws-lambda-and-containers/), [46](/chapters/46-aws-serverless-services-lambda-and-dynamodb-and-ap/), [51](/chapters/51-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| Fargate | SAA + SAP | [10](/chapters/10-lab-02-build-your-first-container-cluster-with-ama/), [11](/chapters/11-amazon-eks-and-containers-deep-dive/) |
| Elastic Beanstalk | SAA + SAP | [55](/chapters/55-aws-operation-services-iac/), [51](/chapters/51-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| Batch, Lightsail, Serverless Application Repository | SAA | [51](/chapters/51-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| Outposts, Local Zones, Wavelength, VMware Cloud on AWS | SAA + SAP | [64](/chapters/64-aws-edge-services/), [51](/chapters/51-serverless-paas-hybrid-and-edge-compute-deep-dive/) |

### Containers

| Service | Exam | Read |
|---|---|---|
| ECS, ECR | SAA + SAP | [10](/chapters/10-lab-02-build-your-first-container-cluster-with-ama/), [61](/chapters/61-lab-14-ci-cd-part-3-amazon-ecs-rolling-update/), [62](/chapters/62-lab-14-ci-cd-part-3-amazon-ecs-blue-green-deployme/), [11](/chapters/11-amazon-eks-and-containers-deep-dive/) |
| EKS, EKS Anywhere, EKS Distro, ECS Anywhere | SAA + SAP | [9](/chapters/09-aws-computes-aws-lambda-and-containers/), [11](/chapters/11-amazon-eks-and-containers-deep-dive/) |
| App Runner | SAA | [11](/chapters/11-amazon-eks-and-containers-deep-dive/) |

### Database

| Service | Exam | Read |
|---|---|---|
| RDS | SAA + SAP | [22](/chapters/22-aws-database-services-amazon-rds/), [28](/chapters/28-purpose-built-databases-and-advanced-database-patt/) |
| Aurora (+ Serverless, Global Database) | SAA + SAP | [23](/chapters/23-aws-database-services-amazon-aurora/), [28](/chapters/28-purpose-built-databases-and-advanced-database-patt/) |
| DynamoDB (+ DAX, Streams, global tables) | SAA + SAP | [25](/chapters/25-aws-database-services-amazon-dynamodb/), [28](/chapters/28-purpose-built-databases-and-advanced-database-patt/) |
| ElastiCache, MemoryDB | SAA + SAP | [26](/chapters/26-aws-database-caching-and-migration/), [28](/chapters/28-purpose-built-databases-and-advanced-database-patt/) |
| DocumentDB, Neptune, Keyspaces, Timestream | SAA + SAP | [21](/chapters/21-aws-database-services-intro/), [28](/chapters/28-purpose-built-databases-and-advanced-database-patt/) |

### Developer tools & IaC

| Service | Exam | Read |
|---|---|---|
| CloudFormation, CDK | SAA + SAP | [56](/chapters/56-lab-13-infrastructure-as-code-aws-cloudformation/), [57](/chapters/57-lab-13-infrastructure-as-code-aws-cdk/), [63](/chapters/63-ci-cd-iac-and-deployment-strategies-at-scale/) |
| CodeBuild, CodeDeploy, CodePipeline, CodeCommit | SAP | [59](/chapters/59-lab-14-ci-cd-part-1-amazon-ec2/), [60](/chapters/60-lab-14-ci-cd-part-2-alb-and-asg/), [61](/chapters/61-lab-14-ci-cd-part-3-amazon-ecs-rolling-update/), [62](/chapters/62-lab-14-ci-cd-part-3-amazon-ecs-blue-green-deployme/), [63](/chapters/63-ci-cd-iac-and-deployment-strategies-at-scale/) |
| X-Ray, Distro for OpenTelemetry | SAA + SAP | [37](/chapters/37-operations-and-observability-deep-dive/) |

### Front-end, end-user, media

| Service | Exam | Read |
|---|---|---|
| API Gateway | SAA + SAP | [46](/chapters/46-aws-serverless-services-lambda-and-dynamodb-and-ap/), [51](/chapters/51-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| Amplify, Device Farm | SAA | [51](/chapters/51-serverless-paas-hybrid-and-edge-compute-deep-dive/) |
| WorkSpaces, AppStream 2.0 (SAP-C02 only) | older SAP-C02 | [51](/chapters/51-serverless-paas-hybrid-and-edge-compute-deep-dive/) |

### Machine learning & AI

| Service | Exam | Read |
|---|---|---|
| Bedrock (Knowledge Bases, Agents, AgentCore, Guardrails) | SAP | [66](/chapters/66-aws-ml-ai-services/), [67](/chapters/67-lab-16-build-rag-system-with-amazon-bedrock/), [68](/chapters/68-generative-ai-and-ml-architectures/) |
| SageMaker AI | SAA + SAP | [66](/chapters/66-aws-ml-ai-services/), [68](/chapters/68-generative-ai-and-ml-architectures/) |
| Comprehend, Lex, Polly, Rekognition, Textract, Transcribe, Translate | SAA | [66](/chapters/66-aws-ml-ai-services/), [68](/chapters/68-generative-ai-and-ml-architectures/) |

### Management & governance

| Service | Exam | Read |
|---|---|---|
| CloudWatch | SAA + SAP | [35](/chapters/35-aws-monitoring-amazon-cloudwatch-and-aws-cloudtrai/), [37](/chapters/37-operations-and-observability-deep-dive/) |
| CloudTrail | SAA + SAP | [35](/chapters/35-aws-monitoring-amazon-cloudwatch-and-aws-cloudtrai/), [37](/chapters/37-operations-and-observability-deep-dive/) |
| Config | SAA + SAP | [70](/chapters/70-governance-at-scale-organizations-control-tower-co/) |
| Organizations, Control Tower | SAA + SAP | [69](/chapters/69-multi-account-strategy/), [70](/chapters/70-governance-at-scale-organizations-control-tower-co/) |
| RAM | SAA + SAP | [70](/chapters/70-governance-at-scale-organizations-control-tower-co/), [45](/chapters/45-multi-vpc-edge-and-global-network-design/) |
| Systems Manager | SAA + SAP | [7](/chapters/07-aws-compute-services-amazon-ec2/), [37](/chapters/37-operations-and-observability-deep-dive/) |
| Compute Optimizer, Trusted Advisor | SAA + SAP | [9](/chapters/09-aws-computes-aws-lambda-and-containers/), [71](/chapters/71-cost-optimization-at-scale/) |
| Service Catalog, License Manager, Health Dashboard, Proton, Well-Architected Tool | SAA | [70](/chapters/70-governance-at-scale-organizations-control-tower-co/) |
| Service Quotas | SAP | [70](/chapters/70-governance-at-scale-organizations-control-tower-co/) |
| Managed Grafana, Managed Service for Prometheus | SAA | [37](/chapters/37-operations-and-observability-deep-dive/) |
| Resilience Hub | SAP | [78](/chapters/78-resilience-engineering-and-multi-region-architectu/) |

### Migration & transfer

| Service | Exam | Read |
|---|---|---|
| Transform MGN (Application Migration Service), Application Discovery Service | SAA + SAP | [79](/chapters/79-migration-and-modernization/) |
| AWS Transform | SAP | [79](/chapters/79-migration-and-modernization/) |
| DMS, SCT | SAA + SAP | [26](/chapters/26-aws-database-caching-and-migration/), [79](/chapters/79-migration-and-modernization/) |
| DataSync, Storage Gateway | SAA + SAP | [16](/chapters/16-aws-storage-services-amazon-s3/), [20](/chapters/20-storage-deep-dive-for-the-exams/), [79](/chapters/79-migration-and-modernization/) |
| Snow Family, Data Transfer Terminal | SAA + SAP | [16](/chapters/16-aws-storage-services-amazon-s3/), [43](/chapters/43-aws-data-transfer/), [79](/chapters/79-migration-and-modernization/) |
| Transfer Family | SAA + SAP | [79](/chapters/79-migration-and-modernization/) |

### Networking & content delivery

| Service | Exam | Read |
|---|---|---|
| VPC (subnets, NAT, SG/NACL, IPv6) | SAA + SAP | [6](/chapters/06-networking-basic/), [45](/chapters/45-multi-vpc-edge-and-global-network-design/) |
| VPC endpoints, PrivateLink | SAA + SAP | [38](/chapters/38-aws-networking-services-vpc-endpoints/), [42](/chapters/42-aws-networking-services-aws-privatelink/) |
| VPC peering, Transit Gateway | SAA + SAP | [39](/chapters/39-aws-networking-services-vpc-peering/), [40](/chapters/40-aws-networking-services-aws-transit-gateway/), [45](/chapters/45-multi-vpc-edge-and-global-network-design/) |
| Cloud WAN, VPC Lattice | SAP | [45](/chapters/45-multi-vpc-edge-and-global-network-design/) |
| Direct Connect, Site-to-Site VPN, Client VPN | SAA + SAP | [41](/chapters/41-aws-networking-services-hybrid-connections/), [44](/chapters/44-hybrid-connectivity-and-dns-deep-dive/) |
| Route 53 (+ Resolver, hybrid DNS) | SAA + SAP | [64](/chapters/64-aws-edge-services/), [44](/chapters/44-hybrid-connectivity-and-dns-deep-dive/), [45](/chapters/45-multi-vpc-edge-and-global-network-design/) |
| CloudFront | SAA + SAP | [64](/chapters/64-aws-edge-services/), [65](/chapters/65-lab-15-configure-amazon-cloudfront-distribution-wi/), [45](/chapters/45-multi-vpc-edge-and-global-network-design/) |
| Global Accelerator | SAA + SAP | [64](/chapters/64-aws-edge-services/), [45](/chapters/45-multi-vpc-edge-and-global-network-design/) |

### Security, identity & compliance

| Service | Exam | Read |
|---|---|---|
| IAM, STS | SAA + SAP | [4](/chapters/04-aws-identity-and-access-management-iam/), [5](/chapters/05-identity-deep-dive-iam-federation-cognito-and-dire/) |
| IAM Identity Center, Directory Service, Cognito | SAA + SAP | [4](/chapters/04-aws-identity-and-access-management-iam/), [5](/chapters/05-identity-deep-dive-iam-federation-cognito-and-dire/) |
| Verified Permissions, Verified Access | SAP | [5](/chapters/05-identity-deep-dive-iam-federation-cognito-and-dire/) |
| KMS, CloudHSM, ACM, Secrets Manager | SAA + SAP | [52](/chapters/52-aws-security-services/), [53](/chapters/53-data-protection-kms-cloudhsm-secrets-and-encryptio/) |
| Macie | SAA | [52](/chapters/52-aws-security-services/), [53](/chapters/53-data-protection-kms-cloudhsm-secrets-and-encryptio/) |
| WAF, Shield, Firewall Manager, Network Firewall | SAA + SAP | [52](/chapters/52-aws-security-services/), [54](/chapters/54-threat-detection-network-protection-and-compliance/) |
| GuardDuty, Inspector, Security Hub | SAA + SAP | [52](/chapters/52-aws-security-services/), [54](/chapters/54-threat-detection-network-protection-and-compliance/) |
| Detective, Artifact | SAA | [54](/chapters/54-threat-detection-network-protection-and-compliance/) |
| Security Lake | SAP | [54](/chapters/54-threat-detection-network-protection-and-compliance/) |

### Storage

| Service | Exam | Read |
|---|---|---|
| S3, S3 Glacier | SAA + SAP | [16](/chapters/16-aws-storage-services-amazon-s3/), [17](/chapters/17-lab-05-build-image-upload-application-with-amazon/), [19](/chapters/19-amazon-s3-files-new/), [53](/chapters/53-data-protection-kms-cloudhsm-secrets-and-encryptio/), [20](/chapters/20-storage-deep-dive-for-the-exams/) |
| EBS, Data Lifecycle Manager | SAA + SAP | [12](/chapters/12-aws-storage-services-aws-ebs/), [20](/chapters/20-storage-deep-dive-for-the-exams/) |
| EFS, FSx (all types) | SAA + SAP | [14](/chapters/14-aws-storage-services-amazon-efs-and-fsx/), [20](/chapters/20-storage-deep-dive-for-the-exams/) |
| AWS Backup | SAA + SAP | [74](/chapters/74-lab-17-build-dr-site-on-aws-backup-and-restore-str/), [53](/chapters/53-data-protection-kms-cloudhsm-secrets-and-encryptio/), [20](/chapters/20-storage-deep-dive-for-the-exams/) |
| Elastic Disaster Recovery | SAP | [72](/chapters/72-aws-disaster-recovery/), [78](/chapters/78-resilience-engineering-and-multi-region-architectu/) |

### Testing & resilience

| Service | Exam | Read |
|---|---|---|
| Fault Injection Service | SAP | [78](/chapters/78-resilience-engineering-and-multi-region-architectu/) |

### Study order

```mermaid
flowchart TD
  A["1. Course chapters"] --> B["2. Exam prep 81 + practice test"]
  B --> C["3. SAA-C03"]
  C --> D["4. Beyond-the-course chapters"]
  D --> E["5. SAP-C03 practice tests"]
  E --> F["6. SAP-C03"]
```
*For SAA, read the beyond-the-course chapters lightly, focusing on the "Exam traps" lists. For SAP, read them all.*

- **SAA only:** all course chapters, then these beyond-the-course chapters: 5, 11, 20, 28, 30, 31, 36, 50, 53, 54 (they cover the services in the table marked SAA).
- **SAP:** everything. Spend the most time on identity, security and governance (5, 53, 54, 70), operations and CI/CD (37, 63), networking (44, 45), resilience (78), migration (79) and AI (68).

## Cheat sheet

- SAP-C02 ended on 2026-11-16. Study from the **SAP-C03** guide.
- SAA-C03: 50 scored questions, pass at 720, Secure is 30%.
- SAP-C03: 65 scored questions, pass at 750, Security and governance is 25%.
- "Exam: SAA" in the table means SAP-C03 dropped the service, but SAA-C03 still lists it.
- Each beyond-the-course chapter ends **Job notes** with an **Exam traps** list. Reread those the day before the exam.
- AWS can change the in-scope lists at any time. Check the guides below before you book.

## AWS docs

- [SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)
- [SAA-C03 in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html)
- [SAP-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html)
- [SAP-C03 in-scope and out-of-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html)
- [Comparison of SAP-C02 and SAP-C03](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html)
