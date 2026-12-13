---
section: 71
title: "Threat Detection, Network Protection & Compliance"
part: "Beyond the Course: Security & Governance"
kind: concept
status: done
readingTime: 10
lectures: ["Amazon GuardDuty", "Amazon Inspector", "Amazon Detective", "AWS Security Hub", "Amazon Security Lake", "AWS Shield Standard vs Advanced", "AWS WAF advanced: managed rules, rate-based rules, Bot Control, logging", "AWS Firewall Manager", "AWS Network Firewall", "Route 53 Resolver DNS Firewall", "AWS Artifact and AWS Audit Manager", "Automated incident response", "Threat modeling and defense in depth"]
quiz:
  - question: "A company with 60 accounts wants every new account to get the same WAF web ACL on all ALBs and CloudFront distributions automatically. Which service needs the LEAST operational overhead?"
    options:
      - "AWS Firewall Manager with a WAF policy scoped to the organization."
      - "A CloudFormation StackSet that creates a web ACL in every account."
      - "AWS Config rules that alert when a resource has no web ACL."
    answer: 0
    explanation: "Firewall Manager applies the WAF policy to existing and new accounts and resources automatically. A Config rule only detects the gap, and StackSets create the ACL but do not attach it to resources created later."
  - question: "When GuardDuty reports an EC2 instance talking to a known command-and-control server, security wants it isolated within minutes without a human. What is the best design?"
    options:
      - "An EventBridge rule on the GuardDuty finding that starts a Step Functions or SSM Automation runbook to swap the instance's security group and snapshot its volumes."
      - "A daily Lambda function that reads the GuardDuty console and emails the team."
      - "Enable Amazon Detective, which blocks the instance automatically."
    answer: 0
    explanation: "GuardDuty findings arrive as EventBridge events, so a rule can trigger an isolation runbook in near real time. Detective is for investigation and does not block anything."
  - question: "Outbound traffic from private subnets must be allowed only to an approved list of domains, including HTTPS sites. Which service filters this at the network layer?"
    options:
      - "Security groups with domain names."
      - "AWS Network Firewall with a stateful domain list rule group."
      - "AWS WAF attached to the NAT gateway."
    answer: 1
    explanation: "Network Firewall domain lists match the HTTP host header or the TLS SNI for HTTPS. Security groups only take IPs, prefix lists and groups, and WAF cannot attach to a NAT gateway."
  - question: "A company was hit by a DDoS attack that made its CloudFront and ALB fleet scale out, creating a large bill. It wants expert help during attacks and protection from such charges. What should it buy?"
    options:
      - "AWS Shield Standard."
      - "AWS Shield Advanced on the CloudFront distributions and ALBs."
      - "More WAF rate-based rules."
    answer: 1
    explanation: "Shield Advanced adds the Shield Response Team and DDoS cost protection credits for scaling charges. Shield Standard is free and automatic but has neither feature."
  - question: "An auditor asks for AWS's own SOC 2 report and the company also needs to sign a HIPAA Business Associate Addendum. Where do they get both?"
    options:
      - "AWS Audit Manager."
      - "AWS Artifact."
      - "AWS Security Hub CSPM."
    answer: 1
    explanation: "Artifact provides AWS compliance reports and online agreements such as the BAA. Audit Manager collects evidence about your own resources and is closed to new customers, and Security Hub CSPM checks your configuration."
---

## What it is

This chapter covers AWS's detection, edge and network protection, and compliance services at exam depth. [AWS Security Services](/chapters/39-aws-security-services/) already gives the one-line job of GuardDuty, Inspector, Macie, Shield and Security Hub and teaches WAF basics. Here you learn how they fit together and when each is the answer.

```mermaid
flowchart LR
  E["🌍 Edge<br/>Shield, WAF, CloudFront"] --> N["🧱 Network<br/>Network Firewall, DNS Firewall, SGs"]
  N --> W["🖥️ Workload<br/>Inspector, patching"]
  W --> D["🗄️ Data<br/>KMS, Macie"]
  G["👁️ Detect<br/>GuardDuty, Security Hub"] -.-> E & N & W & D
```
*Defense in depth: several independent layers, with detection watching all of them.*

Use this chapter when a question asks to detect, block, investigate, centralize findings, or prove compliance.

## Key concepts

### Detect, investigate, aggregate

```mermaid
flowchart LR
  CT["CloudTrail, VPC Flow Logs, DNS logs"] --> GD["GuardDuty<br/>threats"]
  INS["Inspector<br/>vulnerabilities"] --> SH
  MAC["Macie<br/>sensitive data"] --> SH
  CSPM["Security Hub CSPM<br/>misconfigurations"] --> SH
  GD --> SH["Security Hub<br/>correlate + prioritize"]
  GD --> DET["Detective<br/>investigate"]
  SH --> EB["EventBridge → response"]
```
*Each detector finds one kind of problem; Security Hub ranks them; Detective explains them.*

| Service | Question | Inputs | Output |
|---|---|---|---|
| **GuardDuty** | Is someone attacking me right now? | CloudTrail management events, VPC Flow Logs, DNS logs, plus optional protection plans | Threat findings, attack sequences |
| **Inspector** | Is my software vulnerable or exposed? | EC2, AMIs, ECR images, Lambda, code repos | CVE and network reachability findings |
| **Detective** | What happened, and what else did it touch? | CloudTrail, VPC Flow Logs, GuardDuty and Security Hub findings, EKS audit logs | Behavior graph for investigation |
| **Security Hub CSPM** | Do my settings follow a standard? | AWS Config-based controls | Security score per standard |
| **Security Hub** | Which issues matter most? | Findings from the services above | Correlated exposure findings in OCSF |

**GuardDuty details**
- You do not need to turn on Flow Logs or DNS logging; GuardDuty reads its foundational sources independently.
- Optional **protection plans**: S3 Protection, EKS audit logs, Runtime Monitoring (EKS, ECS incl. Fargate, EC2), Malware Protection for EC2 and for S3, RDS Protection (login activity), Lambda Protection.
- **Extended Threat Detection** is on by default and links multi-step activity, such as stolen credentials followed by data exfiltration, into one critical attack sequence finding.

**Inspector details**
- Scan types: EC2 (packages + network reachability), machine images, ECR enhanced scanning, Lambda standard and Lambda code scanning, and Code Security for first-party code.
- **CIS scans** benchmark EC2 operating systems against CIS recommendations.
- Scanning is continuous: a new CVE re-evaluates resources already scanned.

**Security Hub vs Security Hub CSPM**
- **Security Hub CSPM** runs controls from standards such as AWS Foundational Security Best Practices, CIS AWS Foundations, NIST SP 800-53 and PCI DSS. It uses Config rules and the ASFF finding format.
- **Security Hub** correlates signals from GuardDuty, Inspector, Macie and CSPM into **exposure findings** that show attack paths, for example "internet-reachable instance with admin role and an exploitable CVE".
- Both support a delegated administrator for the organization and an aggregation Region.

### Amazon Security Lake

- A security data lake in **your** account: one S3 bucket per Region, data normalized to **OCSF** in Apache Parquet.
- Sources: AWS logs (CloudTrail, VPC Flow Logs, Route 53 resolver logs, Security Hub findings and more) plus custom sources that must already be OCSF + Parquet.
- **Subscribers**: data access (notified of new objects) or query access (Athena via Lake Formation tables). **Rollup Regions** combine Regions for residency-aware central analysis.

| | Security Hub | Security Lake |
|---|---|---|
| Holds | Findings | Raw logs and events, long term |
| Purpose | Triage and prioritize | Analytics, SIEM feed, retention |

### Shield Standard vs Advanced

| | Shield Standard | Shield Advanced |
|---|---|---|
| Cost | Free, automatic | Subscription (one fee covers an org's consolidated billing family) |
| Protects | Common layer 3/4 attacks | CloudFront, Route 53 hosted zones, Global Accelerator, ALB, CLB, Elastic IPs (EC2, NLB) |
| Layer 7 | No | Automatic application-layer mitigation through WAF |
| People | None | Shield Response Team, proactive engagement via Route 53 health checks |
| Money | None | DDoS cost protection credits; standard WAF fees covered on protected resources |

- Health-based detection uses Route 53 health checks to tell real attacks from noise faster.
- **Protection groups** treat many resources as one for detection.

### AWS WAF advanced

| Feature | Use |
|---|---|
| AWS Managed Rules / Marketplace rules | Baseline (core rule set, known bad inputs, SQLi, IP reputation) |
| Rate-based rules | Throttle by IP or custom keys (header, cookie, query, label) |
| Bot Control | Common level for known bots, Targeted level for evasive bots; extra fee |
| Fraud Control | Account takeover and fake account creation protection |
| CAPTCHA / Challenge | Make suspected bots prove themselves |
| Labels | One rule tags a request, a later rule acts on the label |
| Logging | CloudWatch Logs (group name starts `aws-waf-logs-`), S3 or Firehose |

- For CloudFront web ACLs, a CloudWatch log group must be in us-east-1.
- Tune managed groups in Count mode, then override single rules instead of disabling the group.

### AWS Firewall Manager

```mermaid
flowchart TD
  FM["🛡️ Firewall Manager<br/>admin account"] -->|policy| OU1["OU: Prod"]
  FM -->|policy| OU2["OU: Dev"]
  OU1 --> A1["Existing accounts"]
  OU1 --> A2["New accounts (auto)"]
  A1 & A2 --> R["WAF, Shield Advanced, SGs, NACLs,<br/>Network Firewall, DNS Firewall"]
```
*Write a policy once; it follows accounts and resources as they appear.*

- Prerequisites: Organizations with all features, a Firewall Manager administrator account, and AWS Config in every account.
- You pay for the underlying services (WAF, Config, Shield, firewalls), not Firewall Manager itself.

### Network Firewall and DNS Firewall

```mermaid
flowchart LR
  APP["🖥️ Private subnet"] -->|"DNS query"| R53["Route 53 Resolver<br/>+ DNS Firewall"]
  APP -->|"packets"| NFW["Network Firewall endpoint<br/>stateless → stateful"]
  NFW --> NAT["NAT gateway"] --> I["🌐 Internet"]
  R53 -->|"block bad domains"| X["⛔"]
```
*DNS Firewall stops the lookup; Network Firewall inspects the traffic itself.*

| | Network Firewall | DNS Firewall |
|---|---|---|
| Inspects | Packets and flows (L3–L7) | DNS queries leaving the VPC through the Resolver |
| Rules | Stateless 5-tuple, stateful Suricata-compatible, domain lists (HTTP host / TLS SNI) | Custom and AWS managed domain lists; allow, block, alert |
| Extras | TLS inspection with ACM certificates, IPS signatures | Advanced protection for DNS tunneling and DGA domains |
| Placement | Firewall endpoints in dedicated subnets, routed through | Rule groups associated with VPCs |

- Centralized inspection VPCs with Transit Gateway are designed in [Multi-VPC, edge and global network design](/chapters/76-multi-vpc-edge-and-global-network-design/).
- DNS Firewall alone can be bypassed by a host using an IP directly; pair it with Network Firewall for strict egress.

### AWS Artifact and AWS Audit Manager

| | AWS Artifact | AWS Audit Manager |
|---|---|---|
| Gives you | AWS's own compliance reports (SOC, PCI, ISO...) and agreements (BAA, NDA) | Evidence about **your** resources mapped to frameworks |
| Cost | No charge for reports | Paid |
| Status | Current | Maintenance mode; closed to new customers since 30 April 2026 |

- For new setups, AWS points to **AWS Config conformance packs** for framework-based compliance checks ([Governance at scale](/chapters/72-governance-at-scale-organizations-control-tower-co/)).

### Automated incident response

```mermaid
sequenceDiagram
  participant GD as GuardDuty
  participant EB as EventBridge
  participant SF as Step Functions / SSM Automation
  participant EC2 as 🖥️ EC2
  participant SNS as 📣 SNS
  GD->>EB: Finding (severity high)
  EB->>SF: Rule matches type + severity
  SF->>EC2: Swap to isolation security group
  SF->>EC2: Snapshot EBS, tag instance
  SF->>SNS: Notify on-call
```
*Detect, contain, preserve evidence, notify; humans investigate after.*

- Common actions: isolate with a deny-all security group, snapshot volumes, revoke a role's active sessions, disable a leaked access key.
- Security Hub automation rules can suppress or re-rate findings before they trigger anything.
- **AWS Security Incident Response** is a service that triages GuardDuty and Security Hub CSPM findings and opens cases with AWS responders.
- Operations runbooks and Systems Manager are covered in [Operations and observability](/chapters/73-operations-and-observability-deep-dive/).

### Threat modeling and defense in depth

| Layer | Example controls |
|---|---|
| Identity | Least privilege, MFA, SCPs ([Identity deep dive](/chapters/69-identity-deep-dive-iam-federation-cognito-and-dire/)) |
| Edge | CloudFront, Shield, WAF |
| Network | Private subnets, SGs, NACLs, Network Firewall, DNS Firewall, VPC endpoints |
| Compute | Inspector, patching, IMDSv2, no SSH (Session Manager) |
| Data | Encryption, Object Lock, Macie ([Data protection](/chapters/70-data-protection-kms-cloudhsm-secrets-and-encryptio/)) |
| Detect and respond | CloudTrail, GuardDuty, Security Hub, automated runbooks |

- Threat modeling in four questions: what are we building, what can go wrong, what will we do about it, did we do a good job. Do it at design time and repeat on big changes.
- Assume any one layer fails; the next layer should still stop or reveal the attack.

## X vs Y

| Need | Pick | Common wrong pick |
|---|---|---|
| Detect compromised credentials or crypto mining | GuardDuty | Inspector |
| Find CVEs in EC2, containers, Lambda | Inspector | GuardDuty |
| Root-cause an incident across time | Detective | Security Hub |
| One prioritized view of all findings | Security Hub | CloudWatch |
| Keep normalized logs for years / feed a SIEM | Security Lake | Security Hub |
| SQLi, XSS, bots, HTTP floods | WAF | Network Firewall |
| Large DDoS + response team + cost credits | Shield Advanced | Shield Standard |
| Same firewall rules across the org | Firewall Manager | StackSets |
| Egress domain allowlist, IPS | Network Firewall | Security groups |
| Block malicious domain lookups | DNS Firewall | WAF |
| AWS's SOC report or BAA | Artifact | Audit Manager |

## Job notes

- Enable GuardDuty, Inspector, Security Hub and Macie from a delegated admin account with auto-enable for new accounts, in every Region you use.
- Send findings to one aggregation Region, then to ticketing or chat via EventBridge.
- Start auto-remediation with low-risk actions (tag, notify, snapshot) before isolating production hosts.
- Network Firewall and Shield Advanced cost real money per hour or month; check pricing before turning them on everywhere.

**Exam traps**

- "Malicious activity / unusual API calls / crypto mining" → **GuardDuty**.
- "Vulnerabilities / CVEs / network reachability" → **Inspector**.
- "Investigate root cause, visualize" → **Detective**.
- "Centralize findings, compliance score" → **Security Hub (CSPM)**.
- "OCSF / security data lake" → **Security Lake**.
- "DDoS cost protection / SRT" → **Shield Advanced**.
- "Across all accounts, including new ones" + firewall → **Firewall Manager**.
- "Filter outbound by domain / IPS / stateful" → **Network Firewall**.
- "Block DNS exfiltration or malicious domains" → **DNS Firewall**.
- "AWS compliance reports / BAA" → **Artifact**.
- "Respond automatically" → **EventBridge** rule + Lambda, Step Functions or SSM Automation.

## Cheat sheet

- GuardDuty: threats from CloudTrail, Flow Logs, DNS + protection plans; attack sequences on by default.
- Inspector: EC2, AMI, ECR, Lambda, code; CIS scans for EC2.
- Detective: behavior graph for investigation, no blocking.
- Security Hub CSPM: standards, controls, score, ASFF. Security Hub: correlated exposure findings, OCSF.
- Security Lake: OCSF + Parquet in your S3; subscribers; rollup Regions.
- Shield Advanced: SRT, cost protection, L7 auto-mitigation, covers WAF fees on protected resources.
- WAF: managed rules, rate-based with custom keys, Bot Control, Fraud Control, labels; logs to `aws-waf-logs-*`, S3, Firehose.
- Firewall Manager: needs Organizations + Config; auto-applies to new accounts.
- Network Firewall: stateless + Suricata stateful, domain lists, TLS inspection.
- DNS Firewall: domain lists on the Resolver; allow, block, alert.
- Artifact = AWS's reports and agreements. Audit Manager = closed to new customers; use Config conformance packs.
- IR: finding → EventBridge → runbook → isolate, snapshot, notify.

## AWS docs

- [Processing GuardDuty findings with Amazon EventBridge](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings_eventbridge.html)
- [Exposure findings in Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/exposure-findings.html)
- [AWS Shield Advanced overview](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-advanced-summary.html)
- [AWS Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)
- [AWS Audit Manager availability change](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html)
