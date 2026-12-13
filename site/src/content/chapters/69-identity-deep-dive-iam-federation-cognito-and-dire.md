---
section: 69
title: "Identity Deep Dive: IAM, Federation, Cognito & Directories"
part: "Beyond the Course: Security & Governance"
kind: concept
status: done
readingTime: 11
lectures: ["IAM policy evaluation logic (SCP, RCP, boundary, session, resource policies)", "Permission boundaries and delegated administration", "ABAC with tags", "Cross-account access: roles vs resource-based policies, external ID", "AWS STS: AssumeRole, SAML, web identity, MFA sessions", "Federation: SAML 2.0, OIDC, IAM Identity Center permission sets", "AWS Directory Service: Managed Microsoft AD, AD Connector, Simple AD", "Amazon Cognito: user pools vs identity pools, OAuth 2.0 flows, ALB/API Gateway integration", "IAM Roles Anywhere", "Amazon Verified Permissions and AWS Verified Access", "IAM Access Analyzer", "Multi-tenant identity and tenant context"]
quiz:
  - question: "A SaaS vendor needs read access to S3 buckets in hundreds of customer accounts. Customers worry that another customer could trick the vendor into reading their data. What is the MOST secure design?"
    options:
      - "Each customer creates an IAM user with access keys and emails the keys to the vendor."
      - "Each customer creates a role that trusts the vendor's account and requires a unique sts:ExternalId condition per customer."
      - "Each customer adds a bucket policy that allows Principal \"*\" with an aws:SourceIp condition for the vendor's IPs."
    answer: 1
    explanation: "A role trusting the vendor account plus a per-customer external ID stops the confused deputy problem and uses temporary credentials. Long-term keys shared by email are the classic wrong answer: they never expire and cannot be scoped to the vendor's session."
  - question: "A platform team wants developers to create IAM roles for their Lambda functions without being able to create a role more powerful than themselves. Which approach needs the LEAST ongoing work?"
    options:
      - "Review every role request in a ticket queue."
      - "Allow iam:CreateRole only when the iam:PermissionsBoundary condition equals a team boundary policy, and deny changing or removing that boundary."
      - "Attach an SCP that denies iam:CreateRole in the account."
    answer: 1
    explanation: "A permissions boundary condition lets developers self-serve while capping every role they create. An SCP that denies CreateRole blocks the task entirely instead of delegating it."
  - question: "A mobile app lets users sign in with Google and then upload photos directly to their own S3 prefix. Which combination is correct?"
    options:
      - "Cognito user pool only; the ID token is accepted by S3 as a credential."
      - "Cognito user pool for sign-in, and a Cognito identity pool to exchange the token for temporary AWS credentials scoped with a policy variable."
      - "IAM Identity Center with a permission set per mobile user."
    answer: 1
    explanation: "User pools authenticate and issue JWTs; identity pools turn those tokens into AWS credentials that S3 accepts. S3 does not accept a Cognito JWT as an AWS credential, and Identity Center is for workforce users, not app customers."
  - question: "On-premises Linux servers run a backup job that writes to S3. Security forbids long-term access keys. The company already runs its own certificate authority. What should you use?"
    options:
      - "An IAM user per server with access keys rotated every 90 days."
      - "IAM Roles Anywhere with the company CA registered as a trust anchor."
      - "AssumeRoleWithWebIdentity using the server hostname as the token."
    answer: 1
    explanation: "Roles Anywhere exchanges an X.509 certificate from a trusted CA for temporary role credentials, so no long-term keys exist. Rotated access keys are still long-term secrets stored on the server."
  - question: "A company wants every engineer to sign in once with their corporate Okta account and get different permissions in 40 AWS accounts. Which option has the LEAST operational overhead?"
    options:
      - "Create IAM users in each account and sync passwords with a script."
      - "Set up SAML 2.0 federation separately in each of the 40 accounts."
      - "Connect Okta to IAM Identity Center (SAML + SCIM) and assign permission sets to groups per account."
    answer: 2
    explanation: "Identity Center connects one external IdP for the whole organization and creates the roles in each account from permission sets. Per-account SAML works but repeats the same setup 40 times."
---

## What it is

This chapter adds the identity topics the exams love and the course only touched: how all policy types combine, cross-account patterns, STS APIs, federation, directories, customer sign-in with Cognito, and app-level authorization. Basics of users, roles and policies are in [IAM](/chapters/04-aws-identity-and-access-management-iam/).

```mermaid
flowchart LR
  W["👩‍💼 Employees"] --> IC["IAM Identity Center"]
  C["👤 App customers"] --> CG["Amazon Cognito"]
  S["🖥️ Servers outside AWS"] --> RA["IAM Roles Anywhere"]
  A["⚙️ Your app's own rules"] --> VP["Verified Permissions"]
  IC & CG & RA --> STS["🎟️ STS temporary credentials"]
```
*Pick the identity service by who is signing in; most paths end in STS credentials.*

Use this map when a question asks "who is the user?" first: workforce, customer, machine, or app rule.

## Key concepts

### Policy evaluation with every policy type

```mermaid
flowchart TD
  R["Request"] --> D{"Explicit Deny anywhere?"}
  D -->|yes| X["⛔ Deny"]
  D -->|no| O{"SCP and RCP allow?"}
  O -->|no| X
  O -->|yes| RB{"Resource policy allows principal?"}
  RB -->|"yes, same account"| OK["✅ Allow"]
  RB -->|no| ID{"Identity policy allows?"}
  ID -->|no| X
  ID -->|yes| B{"Boundary and session policy allow?"}
  B -->|no| X
  B -->|yes| OK
```
*Same-account logic. Cross-account: both the caller's account and the resource's account must allow.*

| Policy type | Attached to | Grants? | Caps whom |
|---|---|---|---|
| Identity-based | User, group, role | Yes | — |
| Resource-based | Bucket, key, queue, role trust | Yes | — |
| SCP | Root, OU, account | No | Principals in member accounts (incl. root user) |
| RCP | Root, OU, account | No | Resources in member accounts, even when called by outsiders |
| Permissions boundary | User or role | No | That user or role |
| Session policy | Passed in an STS call | No | That one session |

- **RCPs** work for a limited list of services (S3, STS, KMS, SQS, Secrets Manager and a few more; check the RCP docs). Use them for a data perimeter: "only principals from my org may read my buckets".
- Neither SCPs nor RCPs apply to service-linked roles. SCPs skip the management account ([Multi-Account Strategy](/chapters/52-multi-account-strategy/)).
- Resource-policy grants to an IAM user ARN in the same account are not limited by that user's boundary.

### Permission boundaries for delegated admin

The pattern: let a team create roles, but only roles that carry your boundary.

```json
{ "Effect": "Allow",
  "Action": ["iam:CreateRole", "iam:PutRolePermissionsBoundary"],
  "Resource": "arn:aws:iam::111122223333:role/app-*",
  "Condition": { "StringEquals": {
    "iam:PermissionsBoundary": "arn:aws:iam::111122223333:policy/AppBoundary" } } }
```

- Also deny `iam:DeleteRolePermissionsBoundary` and edits to the boundary policy, or the team can remove the cap.
- Effective permissions = identity policy ∩ boundary. The boundary alone grants nothing.

### ABAC with tags

| Condition key | Checks |
|---|---|
| `aws:PrincipalTag/key` | Tag on the calling user, role or session |
| `aws:ResourceTag/key` | Tag on the target resource |
| `aws:RequestTag/key`, `aws:TagKeys` | Tags sent in a create or tag request |

- Typical rule: allow when `aws:ResourceTag/project` equals `${aws:PrincipalTag/project}`. One policy scales to new projects with no edits.
- **Session tags** arrive with `AssumeRole`, SAML or OIDC federation, so IdP attributes become `aws:PrincipalTag` values. Cognito identity pools and Identity Center can map user attributes to session tags.
- Prevent users from changing their own tags, or ABAC is easy to bypass.

### Cross-account access and external ID

| | Assume a role in the other account | Resource-based policy |
|---|---|---|
| Caller gives up its own permissions | Yes, works as the role | No, keeps its own identity |
| Works for | Any service | Only services with resource policies (S3, SQS, KMS, Lambda...) |
| Good when | Many actions in the target account | Share one bucket or queue |

- **Confused deputy**: a third party with access to many customers is tricked into using its access for the wrong customer. Fix: the customer's trust policy requires a unique `sts:ExternalId`; the vendor sends it in `AssumeRole`.
- The console's Switch Role cannot pass an external ID, so it is a CLI/SDK pattern.

### AWS STS operations

| API | Who calls | Lifetime (default) | MFA | Typical use |
|---|---|---|---|---|
| `AssumeRole` | User or role with credentials | 15 m to role max (1 h) | Yes | Cross-account, privilege elevation |
| `AssumeRoleWithSAML` | Anyone with a SAML assertion | 15 m to role max (1 h) | No | Corporate SSO without Identity Center |
| `AssumeRoleWithWebIdentity` | Anyone with an OIDC JWT | 15 m to role max (1 h) | No | GitHub Actions, EKS pods, mobile |
| `GetSessionToken` | IAM user or root | 15 m to 36 h (12 h) | Yes | MFA-protected CLI work |
| `GetFederationToken` | IAM user or root | 15 m to 36 h (12 h) | No | Legacy custom identity broker |

- The role's maximum session duration is 1 to 12 hours; role chaining caps sessions at 1 hour (see [IAM](/chapters/04-aws-identity-and-access-management-iam/)).
- MFA for API calls: require `aws:MultiFactorAuthPresent` in a policy, then the user calls `GetSessionToken` or `AssumeRole` with the MFA code.

### Federation and IAM Identity Center

```mermaid
sequenceDiagram
  participant U as 👩‍💼 Employee
  participant IdP as 🏢 Okta / Entra ID
  participant IC as IAM Identity Center
  participant R as 🎭 Role from permission set
  U->>IdP: Sign in (SAML 2.0)
  IdP-->>IC: Assertion + groups (SCIM sync)
  U->>IC: Pick account + permission set
  IC->>R: Temporary credentials
  R-->>U: Console or CLI session
```
*One IdP connection for the whole organization; Identity Center builds a role per permission set in each assigned account.*

- **Identity source**, one per organization: the Identity Center directory, Active Directory (via Directory Service), or an external IdP over SAML 2.0 with SCIM provisioning.
- **Permission set** = policies + session duration (1 to 12 hours, default 1). Identity Center owns the generated roles; you cannot edit their trust policy.
- Without Identity Center you can still federate per account: IAM SAML provider + role trust (`AssumeRoleWithSAML`), or IAM OIDC provider (`AssumeRoleWithWebIdentity`) for CI systems.

### AWS Directory Service

| | AWS Managed Microsoft AD | AD Connector | Simple AD |
|---|---|---|---|
| What it is | Real Windows AD run by AWS | Proxy to your existing AD | Samba-based AD-compatible |
| Stores users | Yes, in AWS | No, stays on-premises | Yes |
| Trusts with on-prem AD | Yes | Not needed | No |
| Size | Standard or Enterprise edition | Small or Large | Small directories only |
| Status | Current | Current | Closed to new customers |

- Pick Managed Microsoft AD for RDS SQL Server, FSx for Windows, Group Policy, schema extensions, or a trust with on-prem AD. It can be shared across accounts.
- Pick AD Connector to reuse on-prem AD for WorkSpaces, EC2 domain join, console sign-in or Identity Center with no data copied to AWS. It needs network connectivity ([Hybrid Connections](/chapters/32-aws-networking-services-hybrid-connections/)).

### Amazon Cognito

```mermaid
sequenceDiagram
  participant App as 📱 App
  participant UP as Cognito user pool
  participant IP as Cognito identity pool
  participant S3 as 🪣 S3
  App->>UP: Sign in (password, Google, SAML)
  UP-->>App: ID + access + refresh tokens (JWT)
  App->>IP: Exchange ID token
  IP-->>App: Temporary AWS credentials (role)
  App->>S3: PutObject to own prefix
```
*User pool = who you are (tokens). Identity pool = AWS credentials.*

| | User pool | Identity pool |
|---|---|---|
| Job | Authentication, user directory | Authorization to AWS services |
| Output | OIDC tokens (ID, access, refresh) | STS credentials via an IAM role |
| Extras | Managed login, MFA, social and SAML IdPs, Lambda triggers | Guest access, role mapping, session tags |

- **OAuth 2.0 grants** per app client: authorization code (with PKCE, the most secure, only way to get all three tokens from the authorization server), implicit (legacy), and client credentials (machine-to-machine, needs a client secret, cannot share an app client with the other two).
- **ALB**: a listener rule action `authenticate-cognito` (or `authenticate-oidc`) signs users in and forwards claims in `X-AMZN-OIDC-*` headers. Requires an HTTPS listener.
- **API Gateway**: REST APIs use a Cognito user pool authorizer; HTTP APIs use a JWT authorizer; both can check access-token scopes.

### IAM Roles Anywhere

- For servers, containers and apps **outside AWS**. They present an X.509 certificate and get temporary role credentials.
- **Trust anchor** = your CA certificate or an AWS Private CA. **Profile** = which roles may be assumed plus optional session policies. The role's trust policy trusts the Roles Anywhere service.

### Verified Permissions and Verified Access

| | Amazon Verified Permissions | AWS Verified Access |
|---|---|---|
| Question it answers | "May user X do action Y on record Z in my app?" | "May this employee reach this internal app at all?" |
| Policy language | Cedar | Cedar |
| Inputs | Principal, action, resource, attributes, context | User identity + device posture from trust providers |
| Replaces | Hard-coded `if` checks in app code | A VPN for corporate apps |

- Verified Permissions keeps policies, a schema and identity sources in a **policy store**. It supports RBAC and ABAC. Use UUIDs, not names, as entity IDs.
- Verified Access fronts internal apps through an internal ALB or a network interface. It supports HTTP(S) and also TCP, SSH and RDP, integrates with WAF, and logs every request.

### IAM Access Analyzer

| Feature | Finds |
|---|---|
| External access analyzer | Resource policies that grant access outside your account or organization (public or cross-account) |
| Internal access analyzer | Which principals inside your org can reach chosen critical resources |
| Unused access analyzer | Unused roles, access keys, passwords, services and actions |
| Policy validation | Errors and risky patterns while you write a policy (over 100 checks) |
| Custom policy checks (paid) | "Is this new policy more permissive than the old one?" in CI/CD |
| Policy generation | A least-privilege policy built from CloudTrail activity |

### Multi-tenant identity and tenant context

```mermaid
flowchart LR
  U["👤 Tenant A user"] --> UP["Cognito user pool<br/>custom:tenantId (read-only)"]
  UP -->|"JWT with tenantId"| API["⚙️ API"]
  API -->|"AssumeRole + session tag tenant=A"| STS["🎟️ STS"]
  STS --> D["🗄️ DynamoDB<br/>leading key = tenant A only"]
```
*Tenant ID travels from the token into a session tag, and IAM enforces isolation.*

- Store the tenant ID as a read-only custom attribute; add it to access tokens with a pre-token-generation Lambda trigger.
- Never trust a tenant ID from the request body; take it from the validated token.
- For isolation enforced by IAM, a "token vending machine" assumes a role with the tenant as a session tag; policies use `${aws:PrincipalTag/tenant}`. App-level rules per tenant fit Verified Permissions.

## X vs Y

| Need | Pick |
|---|---|
| Employees into many AWS accounts | IAM Identity Center |
| Customers sign up and sign in to your app | Cognito user pool |
| App users need direct AWS calls (S3 upload) | Cognito identity pool |
| CI pipeline (GitHub Actions) deploys to AWS | IAM OIDC provider + `AssumeRoleWithWebIdentity` |
| On-prem servers call AWS APIs | IAM Roles Anywhere |
| Fine-grained permissions inside your app | Verified Permissions |
| VPN-less access to internal web apps | Verified Access |
| Windows workloads need AD in AWS | Managed Microsoft AD |
| Reuse on-prem AD, keep users there | AD Connector |

Pick **Identity Center** for people who work for you. Pick **Cognito** for people who use your product.

## Job notes

- Debug cross-account AccessDenied in order: SCP, RCP, resource policy, trust policy, caller's identity policy, boundary, KMS key policy.
- Run Access Analyzer in the organization's delegated admin account so findings cover every account.
- Prefer OIDC federation for CI/CD; delete the old deploy user and its keys.
- Cognito: use the authorization code grant with PKCE for web and mobile; keep client secrets only on servers.
- Scope OIDC trust policies by the `sub` claim (repo and branch), not just the provider.

**Exam traps**

- "Third party" + "multiple customers" → role with **external ID**.
- "Delegate role creation safely" → **permissions boundary** with `iam:PermissionsBoundary` condition.
- "Deny access to our data from outside the org, even if a bucket policy allows it" → **RCP** with `aws:PrincipalOrgID`.
- "Users sign in, then upload to S3 directly" → user pool **+ identity pool**.
- "Existing on-prem AD, no sync to cloud" → **AD Connector**; "trust" or "AWS-hosted AD" → **Managed Microsoft AD**.
- "Workloads outside AWS, no long-term keys" → **Roles Anywhere**.
- "Find resources shared outside the account" → **Access Analyzer**, not Config or Trusted Advisor.
- "MFA for CLI" → `GetSessionToken` + `aws:MultiFactorAuthPresent`.

## Cheat sheet

- Explicit Deny > everything. SCP, RCP, boundary, session policy only cap.
- SCP caps principals; RCP caps resources; neither touches service-linked roles.
- Cross-account = allowed by both accounts. Role = switch identity; resource policy = keep identity.
- External ID stops the confused deputy; CLI/SDK only.
- STS: role sessions up to the role max (1–12 h); `GetSessionToken` up to 36 h with MFA.
- Identity Center: one identity source per org, permission set → role per account, 1–12 h sessions.
- Directory: Managed AD (real AD, trusts), AD Connector (proxy), Simple AD (closed to new customers).
- Cognito: user pool = tokens; identity pool = AWS credentials; code + PKCE is the safe grant.
- ALB `authenticate-cognito` needs HTTPS; API Gateway uses Cognito or JWT authorizers.
- Roles Anywhere: X.509 cert + trust anchor + profile.
- Cedar: Verified Permissions (in-app) and Verified Access (zero-trust app access).
- Access Analyzer: external, internal, unused; validate, custom checks, generate.

## AWS docs

- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Compare AWS STS credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_sts-comparison.html)
- [What is Amazon Cognito? (user pools vs identity pools)](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [Simple AD availability changes and alternatives](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/simple-ad-availability-change.html)
- [Verified Access policies (Cedar)](https://docs.aws.amazon.com/verified-access/latest/ug/auth-policies.html)
