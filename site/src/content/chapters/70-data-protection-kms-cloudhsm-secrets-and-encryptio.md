---
section: 70
title: "Data Protection: KMS, CloudHSM, Secrets & Encryption Patterns"
part: "Beyond the Course: Security & Governance"
kind: concept
status: done
readingTime: 11
lectures: ["KMS advanced: key policies, grants, rotation, multi-Region keys, imported material, external key store", "Post-quantum cryptography in AWS (ML-KEM, ML-DSA)", "AWS CloudHSM vs KMS (custom key store)", "ACM and AWS Private CA", "Secrets Manager vs Systems Manager Parameter Store", "S3 encryption: SSE-S3, SSE-KMS and bucket keys, DSSE-KMS, SSE-C, client-side", "S3 Object Lock, legal hold, Glacier Vault Lock", "S3 Block Public Access, Access Points, Object Ownership, MFA delete", "Encrypted EBS/RDS snapshots and cross-account sharing", "AWS Backup Vault Lock", "Amazon Macie", "Encryption in transit and data residency controls"]
quiz:
  - question: "An RDS database is encrypted with the AWS managed key aws/rds. The DR team must restore its snapshot in a separate AWS account. What should you do?"
    options:
      - "Share the snapshot directly; the target account can use aws/rds in its own account."
      - "Export the snapshot to a public S3 bucket and import it in the target account."
      - "Copy the snapshot and re-encrypt it with a customer managed key, allow the target account in that key's policy, then share the copy."
    answer: 2
    explanation: "Snapshots encrypted with an AWS managed key cannot be shared, because you cannot edit that key's policy. Copying with a customer managed key and granting the other account on the key is the documented path."
  - question: "A regulator requires that backups cannot be deleted by anyone, including the root user, for 7 years. Which option meets this with the LEAST custom work?"
    options:
      - "AWS Backup Vault Lock in governance mode."
      - "An IAM policy that denies backup:DeleteRecoveryPoint for all users."
      - "AWS Backup Vault Lock in compliance mode, after the grace time has passed."
    answer: 2
    explanation: "Compliance mode becomes immutable after its grace time, so no user, including root, can delete or shorten retention. Governance mode can still be changed by users with the right IAM permissions, so it fails the 'anyone' requirement."
  - question: "A data lake uses SSE-KMS on billions of small objects and the KMS bill and throttling are growing. What is the simplest fix?"
    options:
      - "Switch every object to SSE-C."
      - "Move to DSSE-KMS."
      - "Enable S3 Bucket Keys on the bucket."
    answer: 2
    explanation: "Bucket Keys let S3 reuse a bucket-level key, cutting KMS requests sharply with no client change. DSSE-KMS adds a second layer and does not support Bucket Keys, so it makes the problem worse."
  - question: "A company must keep KMS integration with AWS services but its key material must stay in an HSM cluster that only it controls, inside AWS. What fits?"
    options:
      - "A KMS custom key store backed by an AWS CloudHSM cluster."
      - "KMS keys with imported key material."
      - "AWS managed keys with automatic rotation."
    answer: 0
    explanation: "A CloudHSM key store gives single-tenant HSMs you manage while S3, EBS and others still call KMS. Imported key material still lives in the shared KMS HSMs, so it does not meet the 'cluster only we control' rule."
  - question: "Users of a global CloudFront distribution see certificate errors. The certificate was requested in ACM in eu-west-1, where the origin ALB lives. What is the fix?"
    options:
      - "Request or import the certificate in ACM in us-east-1 and attach it to the distribution."
      - "Copy the certificate from eu-west-1 to every edge location."
      - "Use AWS Private CA for the viewer certificate."
    answer: 0
    explanation: "CloudFront only uses ACM certificates from US East (N. Virginia). ACM certificates cannot be copied between Regions, and a private CA certificate is not trusted by public browsers."
---

## What it is

Data protection on AWS is three questions: who holds the keys, who can read or delete the data, and can you prove it. This chapter covers the advanced key, secret, certificate and immutability features the exams test. KMS basics and envelope encryption are in [AWS Security Services](/chapters/39-aws-security-services/).

```mermaid
flowchart LR
  K["🔑 Keys<br/>KMS, CloudHSM, XKS"] --> E["🔒 Encryption<br/>S3, EBS, RDS"]
  S["🗝️ Secrets<br/>Secrets Manager"] --> A["⚙️ Apps"]
  C["📜 Certificates<br/>ACM, Private CA"] --> T["🌐 TLS in transit"]
  L["⛓️ Immutability<br/>Object Lock, Vault Lock"] --> E
  M["🔎 Macie"] -->|"finds PII"| E
```
*Keys protect data, secrets protect access, certificates protect the wire, locks protect against deletion.*

Use this chapter when a question says "compliance", "regulator", "nobody can delete", "control the keys" or "rotate".

## Key concepts

### KMS key policies and grants

- Every KMS key has exactly one **key policy**. The default key policy trusts the account, which is what lets IAM policies grant access to the key. Remove that and IAM alone cannot help.
- Cross-account use needs both: the key policy names the other account, and that account's IAM policy allows the KMS actions.
- `kms:ViaService` restricts a key to calls made through a service, for example only via S3 in one Region.
- **Grants** are small, revocable permissions on one key, usually created by AWS services (EBS attaching a volume). A new grant takes a short time to apply everywhere; the returned **grant token** makes it usable at once.

### Rotation, imported material, multi-Region keys

| Feature | What to remember |
|---|---|
| Automatic rotation | Customer managed symmetric keys with KMS-generated material; period 90 to 2560 days, default 365 |
| AWS managed keys | Rotated every year by AWS; you cannot change it |
| On-demand rotation | Rotate now; symmetric keys including imported material; limited count per key (check quota) |
| Manual rotation | New key + move the alias; only option for asymmetric, HMAC and custom key store keys |
| Imported material (BYOK) | You keep the original, can set an expiry or delete it; key unusable when material is gone |
| Multi-Region keys | Primary + replicas share key ID and material; each has its own policy, grants and aliases |

- Rotation keeps the same key ID and ARN, and old ciphertext still decrypts. It does not re-encrypt existing data.
- A single-Region key cannot be converted to multi-Region. Use multi-Region keys for client-side encryption across Regions, DynamoDB global tables or DR, not by default.

### Where the key material lives

```mermaid
flowchart TD
  Q{"Who must control the HSM?"} -->|"AWS is fine"| KMS["Standard KMS key store<br/>multi-tenant HSMs"]
  Q -->|"Single-tenant HSM in AWS"| HSM["CloudHSM key store<br/>KMS API + your cluster"]
  Q -->|"Keys must stay outside AWS"| XKS["External key store (XKS)<br/>proxy to your key manager"]
  Q -->|"App talks to HSM directly"| CH["CloudHSM alone<br/>PKCS#11, JCE, SSL offload"]
```
*Custom key stores keep the KMS API so AWS services still integrate.*

| | AWS KMS | AWS CloudHSM |
|---|---|---|
| Tenancy | Multi-tenant, AWS-run | Single-tenant HSMs in your VPC |
| You manage | Keys and policies | HSM users, keys, cluster size, backups |
| Integration | Native in most AWS services | Through a KMS custom key store, or your app via standard libraries |
| Use cases | Default for everything | Your own CA signing, TLS offload, contracts that demand dedicated HSMs |

- KMS keys in a CloudHSM key store do the crypto inside your cluster. Rotation is manual and availability depends on your cluster.
- With **XKS** the key never enters AWS. If your proxy or key manager is down, every encrypt and decrypt fails, so you own latency and uptime.

### Post-quantum cryptography

| Algorithm | What it protects | Where on AWS |
|---|---|---|
| ML-KEM (FIPS 203) | Key exchange in TLS, as a hybrid with classic ECDH | Hybrid post-quantum TLS endpoints of KMS, ACM and Secrets Manager |
| ML-DSA (FIPS 204) | Digital signatures | KMS asymmetric keys `ML_DSA_44`, `ML_DSA_65`, `ML_DSA_87` |

- Threat: "harvest now, decrypt later". Traffic recorded today could be broken by a future quantum computer, so long-lived secrets in transit need PQ TLS first.
- Use ML-DSA in KMS to sign firmware or long-lived artifacts. The private key never leaves KMS.

### ACM and AWS Private CA

- ACM certificates are **regional**. ALB, NLB and API Gateway need a certificate in their own Region. **CloudFront needs it in us-east-1.** You cannot copy a certificate between Regions.
- ACM renews the public certificates it issues; imported certificates you renew yourself.
- **AWS Private CA** issues private certificates for internal TLS, mTLS, devices and Roles Anywhere ([Identity deep dive](/chapters/69-identity-deep-dive-iam-federation-cognito-and-dire/)).

| CA mode | Certificate validity | Fits |
|---|---|---|
| General-purpose | Any | Internal websites, services, devices |
| Short-lived certificate | 7 days or less, no revocation needed | Daily rebuilt desktops, ephemeral workloads |

### Secrets Manager vs Parameter Store

The basic comparison is in [chapter 39](/chapters/39-aws-security-services/). What the exams add:

| | Secrets Manager | Parameter Store |
|---|---|---|
| Rotation | Built-in, Lambda-based; managed rotation for some services | None built in |
| Rotation strategies | Single user, or alternating users (higher availability) | — |
| Cross-Region replicas | Yes | No |
| Encryption | Always KMS | `SecureString` with KMS (standard tier up to 4 KB) |
| Best for | DB credentials, API keys, third-party tokens | Config values, feature flags, AMI IDs |

- RDS and Aurora can store and rotate the master password in Secrets Manager for you.
- Use **alternating users** when clients cannot tolerate a moment of failed logins during rotation.

### S3 encryption options

```mermaid
flowchart TD
  A{"Requirement?"} -->|"just encrypt"| S3["SSE-S3 (default)"]
  A -->|"audit key use, control key policy"| KMS["SSE-KMS + Bucket Keys"]
  A -->|"two independent layers"| D["DSSE-KMS"]
  A -->|"we hold the key, AWS never stores it"| C["SSE-C (blocked by default on new buckets)"]
  A -->|"AWS must never see plaintext"| CS["Client-side encryption"]
```
*Choose by who controls the key and how many layers the regulator wants.*

| Option | Key held by | Notes |
|---|---|---|
| SSE-S3 | S3 | Default for every new object, AES-256 |
| SSE-KMS | KMS key you choose | CloudTrail audit of key use; KMS request costs and quotas |
| S3 Bucket Keys | — | Cuts KMS requests by up to 99%; not for DSSE-KMS |
| DSSE-KMS | KMS | Two layers of encryption for strict compliance |
| SSE-C | You, sent with each request | HTTPS only; new buckets block it by default since April 2026 |
| Client-side | You | Encrypt before upload, for example with the AWS Encryption SDK |

- Enforce a type with default encryption plus a bucket policy that denies `PutObject` without the right `s3:x-amz-server-side-encryption` value.

### Locks: Object Lock, legal hold, Glacier Vault Lock

| Control | Who can remove it | Notes |
|---|---|---|
| Object Lock **governance** | Users with `s3:BypassGovernanceRetention` + bypass header | Test settings before compliance |
| Object Lock **compliance** | Nobody, not even root, until retention ends | Retention cannot be shortened |
| **Legal hold** | Users with `s3:PutObjectLegalHold` | No end date; independent of retention |
| **Glacier Vault Lock** | Nobody after completion | Initiate, test for 24 hours, then complete; the policy is then immutable |

- Object Lock requires versioning and protects object versions, not the bucket.

### S3 access guardrails

- Block Public Access, Access Points and Object Ownership are covered in [Amazon S3](/chapters/14-aws-storage-services-amazon-s3/). Exam additions:
- **MFA delete**: needs versioning; only the root user can turn it on, and only via CLI or API. Then deleting a version or changing versioning needs root + MFA.
- Use Access Points with a VPC-only network origin to keep a dataset reachable only from inside VPCs.

### Encrypted snapshots across accounts

```mermaid
sequenceDiagram
  participant A as 🏢 Source account
  participant K as 🔑 Customer managed key
  participant B as 🏢 Target account
  A->>A: Copy snapshot, re-encrypt with customer managed key
  A->>K: Key policy allows account B (Decrypt, CreateGrant...)
  A->>B: Share snapshot
  B->>B: Copy snapshot with B's own key, then restore
```
*AWS managed keys (aws/ebs, aws/rds) cannot be shared, so re-encrypt first.*

- EBS: snapshot details are in [Amazon EBS](/chapters/10-aws-storage-services-aws-ebs/). RDS: a snapshot on the default key must be copied with a customer managed key before sharing.
- Cross-Region copy re-encrypts with a key in the destination Region (or a multi-Region replica key).

### AWS Backup Vault Lock

```mermaid
stateDiagram-v2
  [*] --> Governance: lock in governance mode
  Governance --> [*]: removable with IAM permission
  [*] --> GraceTime: lock in compliance mode
  GraceTime --> [*]: removable during grace time
  GraceTime --> Immutable: grace time ends, at least 72 h
  Immutable --> Immutable: no one can delete or shorten retention
```
*Compliance mode becomes permanent after the grace time.*

- Vault Lock enforces minimum and maximum retention on every recovery point in the vault. Pair it with cross-account backup copies to a separate account for ransomware resilience ([Disaster Recovery](/chapters/53-aws-disaster-recovery/)).

### Amazon Macie

- Scans **S3** for sensitive data (PII, financial data, credentials) with managed and custom data identifiers.
- Two modes: **automated sensitive data discovery** samples across the estate; **discovery jobs** scan chosen buckets fully, once or on a schedule.
- Also reports **policy findings**: buckets that became public, unencrypted or shared outside.
- Findings go to EventBridge and Security Hub; use a delegated administrator for the whole organization.

### Encryption in transit and data residency

| Control | How |
|---|---|
| Force HTTPS to S3 | Bucket policy deny when `aws:SecureTransport` is false |
| TLS on load balancers | ACM certificate + a modern security policy on the listener |
| Database TLS | Engine setting to require TLS (for example an RDS parameter) |
| Keep data in approved Regions | SCP deny with `aws:RequestedRegion`; Control Tower Region deny ([Governance at scale](/chapters/72-governance-at-scale-organizations-control-tower-co/)) |
| Keys stay in-country | Single-Region KMS keys, or XKS if keys must stay outside AWS |

## X vs Y

| Need | Pick | Not |
|---|---|---|
| Encryption with audit and policy control | SSE-KMS customer managed key | AWS managed key (cannot share or edit) |
| Dedicated HSM but AWS service integration | CloudHSM key store | Imported key material |
| Keys must never be in AWS | External key store | CloudHSM |
| Same key in two Regions | Multi-Region key | Two separate keys + re-encrypt |
| Rotate DB passwords automatically | Secrets Manager | Parameter Store |
| Nobody can delete for N years (S3) | Object Lock compliance | Governance mode |
| Nobody can delete backups | Backup Vault Lock compliance | IAM deny policy |
| Find PII in buckets | Macie | GuardDuty |

Pick **CloudHSM** only when a requirement names dedicated or single-tenant HSMs; otherwise **KMS** is cheaper and simpler.

## Job notes

- Turn on default EBS encryption per Region and S3 Bucket Keys on new SSE-KMS buckets.
- Use customer managed keys for anything you might share or restore in another account later; switching keys later means copying data.
- Schedule key deletion only after checking CloudTrail for recent use; disable first and wait.
- Test Object Lock and Vault Lock in governance mode or during the grace time; compliance mistakes cannot be undone.
- XKS and CloudHSM put availability on you: monitor the cluster or proxy like production.

**Exam traps**

- "Share encrypted snapshot" → **customer managed key** + key policy; AWS managed key is always wrong.
- "CloudFront + ACM" → **us-east-1**.
- "Even root cannot delete" → **compliance mode** (Object Lock or Backup Vault Lock).
- "Reduce KMS cost for S3" → **Bucket Keys**.
- "Rotate secrets automatically" → **Secrets Manager**; "cheap config storage" → **Parameter Store**.
- "Single-tenant HSM" → **CloudHSM**; "keys outside AWS" → **XKS**.
- "Find PII in S3" → **Macie**.
- "Quantum-safe signatures" → **ML-DSA in KMS**; "quantum-safe TLS" → **ML-KEM hybrid TLS**.

## Cheat sheet

- Key policy is mandatory; default policy lets IAM grant access. Grants = temporary, service-made.
- Auto rotation: 90–2560 days (default 365), symmetric KMS-origin keys; AWS managed = yearly.
- Imported material: no auto rotation, can expire. Multi-Region: same ID and material, separate policies.
- CloudHSM key store = your HSMs behind KMS; XKS = your keys outside AWS.
- ML-KEM = PQ key exchange (TLS); ML-DSA = PQ signatures (KMS keys).
- ACM: regional, CloudFront = us-east-1, imported certs not auto-renewed. Private CA short-lived = ≤7 days.
- S3: SSE-S3 default; SSE-KMS + Bucket Keys; DSSE-KMS two layers; SSE-C blocked on new buckets; client-side.
- Object Lock: governance (bypass permission) vs compliance (nobody); legal hold has no end date.
- Glacier Vault Lock: 24 h to test, then immutable.
- Backup Vault Lock compliance: grace time ≥ 72 h, then immutable.
- MFA delete: root only, CLI/API only, needs versioning.
- Macie = S3 sensitive data + bucket policy findings.

## AWS docs

- [Rotate AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [Post-quantum keys in AWS KMS (ML-DSA)](https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html)
- [What is AWS Certificate Manager? (Regions and CloudFront)](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
- [Locking objects with S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [Reducing the cost of SSE-KMS with S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html)
