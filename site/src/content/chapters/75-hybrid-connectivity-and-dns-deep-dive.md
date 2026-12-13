---
section: 75
title: "Hybrid Connectivity & DNS Deep Dive"
part: "Beyond the Course: Operations, Networking & Storage"
kind: concept
status: done
readingTime: 11
lectures: ["Direct Connect: dedicated vs hosted connections", "Virtual interfaces: private, public, transit", "Direct Connect Gateway with VGW and Transit Gateway", "LAG, BFD, resiliency models", "MACsec and SiteLink", "Site-to-Site VPN: static vs BGP, accelerated VPN, VPN CloudHub, ECMP on Transit Gateway", "VPN as backup for Direct Connect", "AWS Client VPN", "Route 53 Resolver: inbound/outbound endpoints, forwarding rules, RAM sharing", "Private hosted zones and split-horizon DNS", "DNSSEC", "Hybrid DNS in a multi-account network"]
quiz:
  - question: "A bank runs critical workloads over Direct Connect and must survive the loss of a whole Direct Connect location, a device, or a fibre cut, with the highest SLA AWS offers. What should the network team order?"
    options:
      - "One dedicated connection plus a Site-to-Site VPN backup"
      - "A LAG of four 10 Gbps connections in one location"
      - "Development and test resiliency: two connections on separate devices in one location"
      - "Maximum resiliency from the Resiliency Toolkit: separate connections on separate devices in more than one location"
    answer: 3
    explanation: "Maximum resiliency uses separate connections on separate devices in at least two locations, so it survives device, fibre and full location failures. A LAG lives on one AWS endpoint in one location, so a location outage takes down every member link."
  - question: "Thirty VPCs in four Regions are attached to Transit Gateways. The data center has one Direct Connect connection. Which design reaches all VPCs with the LEAST operational overhead?"
    options:
      - "One private VIF per VPC, each to its own virtual private gateway"
      - "A public VIF and VPC endpoints in every VPC"
      - "A transit VIF to a Direct Connect gateway associated with the Transit Gateways"
      - "A private VIF to a Direct Connect gateway that is also associated with the Transit Gateways"
    answer: 2
    explanation: "A transit VIF attaches to a Direct Connect gateway, which associates with Transit Gateways in many Regions, so one VIF serves every attached VPC. A Direct Connect gateway that has a private VIF or VGW association cannot also be associated with a Transit Gateway."
  - question: "A company needs more than the bandwidth of one IPsec tunnel between its data center and AWS over the internet, without buying Direct Connect. What should it do?"
    options:
      - "Create several VPN connections to a virtual private gateway and enable ECMP"
      - "Use an accelerated VPN on a virtual private gateway"
      - "Create several BGP VPN connections to a Transit Gateway with ECMP enabled"
      - "Use VPN CloudHub"
    answer: 2
    explanation: "Transit Gateway can spread traffic over multiple VPN tunnels that advertise the same prefixes with ECMP, which needs dynamic (BGP) routing. A virtual private gateway does not do ECMP across connections, and accelerated VPN is only supported on Transit Gateway."
  - question: "EC2 instances in 40 accounts must resolve names in corp.example.internal, which is hosted on on-premises DNS servers. What is the MOST operationally efficient design?"
    options:
      - "Run BIND servers on EC2 in every VPC"
      - "Create an outbound Resolver endpoint and a forwarding rule in a shared networking account, then share the rule with AWS RAM and associate it with the VPCs"
      - "Create an inbound Resolver endpoint in each VPC"
      - "Create a private hosted zone named corp.example.internal in each account"
    answer: 1
    explanation: "Queries from VPCs to on-premises leave through an outbound endpoint; one endpoint plus a forwarding rule shared through RAM (or a Route 53 Profile) serves many VPCs. Inbound endpoints are for the other direction, on-premises to AWS."
  - question: "A security team wants DNS responses for example.com, hosted in a Route 53 public hosted zone, to be verifiable by resolvers on the internet. What must they do?"
    options:
      - "Enable DNSSEC signing with a KSK backed by an asymmetric customer managed KMS key in us-east-1, then add a DS record at the parent zone"
      - "Enable DNSSEC signing on a private hosted zone"
      - "Turn on DNSSEC validation in Route 53 Resolver for the VPC"
      - "Use an AWS managed KMS key in any Region"
    answer: 0
    explanation: "Route 53 signs public zones with a KSK based on an ECC_NIST_P256 customer managed key in us-east-1, and the DS record at the parent completes the chain of trust. Resolver validation checks other zones' signatures for your VPCs; it does not sign your zone."
---

## What it is

This chapter adds the exam-level details on top of [Hybrid Connections](/chapters/32-aws-networking-services-hybrid-connections/), which covers the basics of Site-to-Site VPN, Direct Connect and Client VPN. Here you learn how to make those links **resilient, encrypted, scalable and multi-account**, and how DNS works across on-premises and many VPCs.

```mermaid
flowchart LR
  DC["🏢 Data center"] -->|"DX location A"| DXGW["Direct Connect gateway"]
  DC -->|"DX location B"| DXGW
  DC -.->|"🔒 VPN backup"| TGW
  DXGW -->|"transit VIF"| TGW["Transit Gateway"]
  TGW --> NET["Shared services VPC (Resolver endpoints)"]
  TGW --> APP["Workload VPCs"]
  DNS["🔎 On-prem DNS"] <-->|"forward queries"| NET
```
*A typical exam answer: two DX locations, a VPN backup, one hub, one place for hybrid DNS.*

Use this design when many VPCs and accounts must reach on-premises with predictable bandwidth and must survive a link or location failure.

## Key concepts

### Direct Connect: dedicated vs hosted connections

| | Dedicated | Hosted |
|---|---|---|
| Ordered from | AWS (console), then a provider runs the cross-connect | An AWS Direct Connect Partner creates it; you accept it |
| Speeds | 1, 10, 100, 400 Gbps | 50 Mbps up to 25 Gbps (higher tiers only from some partners) |
| VIFs | Many | One per hosted connection |
| LAG, MACsec | Yes (MACsec on selected speeds) | No |
| Change speed | Order a new port | Only the partner can change it |

- Hosted connections are **policed**: traffic above the rate is dropped, so bursty flows get less than the headline speed.
- A **hosted VIF** is different: the owner of a connection creates a VIF for another account, which must accept it.

### Virtual interfaces: private, public, transit

| VIF | Reaches | Attaches to |
|---|---|---|
| Private | VPC private IPs | A VGW, or a Direct Connect gateway |
| Public | Public AWS endpoints (for example S3), in all public Regions | Nothing extra; you advertise and receive public prefixes |
| Transit | One or more Transit Gateways | A Direct Connect gateway only |

- A public VIF is **not** a path to the internet; it reaches AWS public services only.
- You cannot create a public VIF to a Direct Connect gateway.

### Direct Connect gateway with VGW and Transit Gateway

```mermaid
flowchart TB
  VIFP["Private VIF"] --> G1["DX gateway 1"]
  G1 --> VGW1["VGW + VPC (Region A)"]
  G1 --> VGW2["VGW + VPC (Region B)"]
  VIFT["Transit VIF"] --> G2["DX gateway 2"]
  G2 --> T1["TGW (Region A)"]
  G2 --> T2["TGW (Region C)"]
```
*Two separate gateways: one for VGW associations, one for Transit Gateway associations.*

| Rule | Detail |
|---|---|
| No mixing | A DX gateway associated with a VGW (or with a private VIF) cannot be associated with a Transit Gateway, and the reverse |
| No transit through it | VPC-to-VPC and VIF-to-VIF traffic through one DX gateway is not supported (SiteLink is the exception for VIFs) |
| No overlap | VPCs associated through VGWs cannot have overlapping CIDRs |
| Allowed prefixes, VGW | A filter; must be the same as or wider than the VPC CIDR |
| Allowed prefixes, TGW | Exactly what is advertised to on-premises; VPC CIDRs are not sent automatically |
| ASNs | Use a unique ASN for each Transit Gateway in different Regions |

The number of gateways and associations is limited; check the current [Direct Connect quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html).

### LAG, BFD and resiliency models

```mermaid
flowchart LR
  subgraph L1["📍 DX location 1"]
    D1["AWS device 1"]
    D2["AWS device 2"]
  end
  subgraph L2["📍 DX location 2"]
    D3["AWS device 3"]
    D4["AWS device 4"]
  end
  R1["🏢 Router 1"] --> D1
  R2["🏢 Router 2"] --> D2
  R1 --> D3
  R2 --> D4
```
*Maximum resiliency: separate connections on separate devices in two locations.*

| Resiliency Toolkit model | Layout | Survives |
|---|---|---|
| Maximum resiliency | Separate devices in more than one location | Device, fibre and whole-location failure |
| High resiliency | One connection in each of two locations | Fibre cut, device failure, one location lost |
| Development and test | Separate devices in one location | Device failure only |

The Toolkit's connection wizard orders the right number of dedicated connections for each model; SLA terms differ by model, so read the Direct Connect SLA.

- **LAG (link aggregation group):** bundles dedicated connections of the **same speed** on the **same AWS endpoint** with LACP. Maximum 4 connections below 100 Gbps, or 2 at 100/400 Gbps. A "minimum links" setting takes the whole LAG down if too few members are up. LAG adds bandwidth, not location resilience.
- **BFD:** asynchronous BFD is on by default on the AWS side of every VIF; you must enable it on your router. Without it, BGP waits for its hold timer (90 seconds by default) before failing over.

### MACsec and SiteLink

| | MACsec | SiteLink |
|---|---|---|
| What | IEEE 802.1AE layer-2 encryption between your router and the AWS device | Site-to-site traffic between DX locations over the AWS backbone, bypassing Regions |
| Works on | Dedicated 10, 100, 400 Gbps at selected locations; not 1 Gbps, not hosted | Hosted and dedicated connections |
| Setup | CKN/CAK key pair (256-bit), MACsec-capable device | Enable SiteLink on VIFs attached to the same DX gateway |
| Exam keyword | "encrypt DX at line rate" | "connect our offices through AWS without a VPC" |

Another way to encrypt DX traffic: **private IP VPN**, an IPsec VPN with private addresses running over a transit VIF to a Transit Gateway.

### Site-to-Site VPN: routing, acceleration, CloudHub, ECMP

```mermaid
flowchart LR
  B1["🏢 Branch 1 (ASN 65001)"] <-->|"BGP VPN"| VGW["VGW (CloudHub hub)"]
  B2["🏢 Branch 2 (ASN 65002)"] <-->|"BGP VPN"| VGW
  B3["🏢 HQ (ASN 65003)"] <-->|"BGP VPN or DX"| VGW
```
*VPN CloudHub: branches talk to each other through one VGW.*

| Feature | What it gives | Rules |
|---|---|---|
| Static routing | You type the prefixes on both sides | For devices without BGP; no CloudHub, no ECMP |
| Dynamic (BGP) | Routes learned and withdrawn automatically | Needed for CloudHub and ECMP |
| Accelerated VPN | Tunnels enter AWS at the nearest Global Accelerator edge | **Transit Gateway only**; set at creation (cannot toggle later); NAT-T required |
| VPN CloudHub | Hub-and-spoke between branch sites | One VGW, a unique BGP ASN per customer gateway, no overlapping site ranges |
| ECMP on Transit Gateway | Spreads flows over many tunnels for more bandwidth | Transit Gateway with ECMP on, BGP, same prefixes on each tunnel; one flow still uses one tunnel |

### VPN as backup for Direct Connect

```mermaid
sequenceDiagram
  participant ON as 🏢 On-prem router
  participant DX as Direct Connect path
  participant VPN as VPN path
  participant TGW as Transit Gateway
  ON->>DX: advertise 10.0.0.0/8 (higher local preference)
  ON->>VPN: advertise 10.0.0.0/8
  TGW->>TGW: same prefix: DX route preferred, VPN hidden
  Note over DX: DX fails, BGP withdraws
  TGW->>VPN: VPN route becomes active
```
*Same prefixes on both paths; AWS prefers DX, your side prefers DX by local preference.*

- On a Transit Gateway, for the same CIDR, routes from a Direct Connect gateway rank above routes from a Site-to-Site VPN. The backup route only appears in the table when the DX route is withdrawn.
- On your side, set higher BGP local preference toward DX so return traffic is symmetric. Enable BFD so failover is fast.
- Avoid advertising a more specific prefix over the VPN; longest prefix wins before any preference.

### AWS Client VPN

Managed OpenVPN for people (basics in [Hybrid Connections](/chapters/32-aws-networking-services-hybrid-connections/)). Extra exam details:

| Topic | Detail |
|---|---|
| Authentication | Mutual certificates, Active Directory, or SAML federation; you can combine certificates with one user-based method |
| Server certificate | Always required, in ACM, whatever the auth method |
| Split-tunnel | Off by default (all traffic goes through the tunnel); on, only routes in the endpoint route table use the tunnel |

### Route 53 Resolver: inbound, outbound, rules

```mermaid
sequenceDiagram
  participant OP as 🏢 On-prem DNS
  participant IN as Inbound endpoint
  participant R as Route 53 Resolver
  participant OUT as Outbound endpoint
  participant EC2 as 🖥️ EC2 in VPC
  OP->>IN: app.aws.example.com?
  IN->>R: resolve (private hosted zone)
  R-->>OP: 10.1.2.3
  EC2->>R: db.corp.example.internal?
  R->>OUT: matches forwarding rule
  OUT->>OP: forward query
  OP-->>EC2: 192.168.5.10
```
*Inbound = on-prem asks AWS. Outbound + rule = AWS asks on-prem.*

| Piece | Purpose |
|---|---|
| Inbound endpoint | ENIs in your VPC that on-prem DNS servers forward to |
| Outbound endpoint | ENIs that Resolver uses to send queries out |
| Forwarding rule | "For this domain, send to these IPs via this outbound endpoint" |
| System rule | Overrides a forwarding rule for a subdomain so Resolver answers it locally |
| AWS RAM | Shares rules with other accounts; they associate the rule with their VPCs |

- Place endpoint ENIs in at least two AZs. Each ENI has a queries-per-second limit; check the current quota and watch CloudWatch.
- On-prem servers see the endpoint's IP as the query source, not the original client.

### Private hosted zones and split-horizon DNS

Create a public and a private hosted zone with the **same name**. Queries from an associated VPC get private answers; everyone else gets public ones.

- The VPC needs **DNS resolution** and **DNS hostnames** enabled, and queries must go to the VPC resolver, not a custom DNS server.
- Trap: if a name is missing from the private zone, Resolver does **not** fall back to the public zone; it returns no answer.

### DNSSEC

| | Signing | Validation |
|---|---|---|
| Where | Route 53 **public** hosted zones only | Route 53 Resolver, per VPC |
| Keys | KSK from an asymmetric customer managed KMS key (ECC_NIST_P256) in **us-east-1**; Route 53 manages the ZSK | None from you |
| Finish setup | Add a DS record in the parent zone (chain of trust) | Turn on validation |

- Alarm on `DNSSECInternalFailure` and `DNSSECKeySigningKeysNeedingAction`; a broken key can make the domain unreachable.
- With signing on, Route 53 caps record TTLs at one week.

### Hybrid DNS in a multi-account network

```mermaid
flowchart LR
  subgraph NETA["🛠️ Networking account"]
    EP["Inbound + outbound endpoints"]
    PROF["Route 53 Profile: rules, PHZs, DNS Firewall"]
  end
  PROF -->|"AWS RAM share"| A1["Workload account 1 VPCs"]
  PROF -->|"AWS RAM share"| A2["Workload account 2 VPCs"]
  EP <-->|"DX / VPN"| ONP["🏢 On-prem DNS"]
```
*Central endpoints, shared configuration, no DNS servers in workload accounts.*

- **Basic:** share forwarding rules through RAM and associate them with each VPC.
- **Enhanced:** a **Route 53 Profile** bundles private hosted zone associations, forwarding rules and DNS Firewall rule groups. Share it through RAM to accounts or OUs, then associate it with VPCs in the same Region.
- DNS Firewall features belong to [Threat detection and network protection](/chapters/71-threat-detection-network-protection-and-compliance/).

## X vs Y

| Need | Best fit | Why not the runner-up |
|---|---|---|
| Steady 50 Mbps link, fast to set up | Hosted DX | Dedicated ports start at 1 Gbps |
| 10 Gbps+ with encryption at line rate | Dedicated DX + MACsec | Each IPsec tunnel has its own bandwidth limit |
| Encrypt DX traffic, any speed | Private IP VPN over transit VIF | MACsec needs selected dedicated speeds and locations |
| Many VPCs, many Regions, one DX | Transit VIF + DX gateway + TGW | Private VIFs need one VGW association per VPC |
| Better VPN over long internet paths | Accelerated VPN (TGW) | A VGW cannot be accelerated |
| Branch-to-branch on a budget | VPN CloudHub | Reuses one VGW; no hub to build |
| Offices linked through AWS backbone | DX SiteLink | CloudHub runs over the internet |
| DNS across many accounts | Route 53 Profile via RAM | Sharing rules one by one does not scale |

Pick **Direct Connect** when you need steady bandwidth, then add a second location or a VPN for resilience. Pick **VPN** when time and budget matter more than consistent latency.

## Job notes

- Order DX through the Resiliency Toolkit wizard; it is easy to buy two ports that land on the same device.
- Test failover: shut the DX BGP session on purpose and watch traffic move to the backup.
- Watch `ConnectionState` and BGP status in CloudWatch; alarm when a VIF goes down.
- Allowed prefixes on a TGW association are what on-prem sees. Forgetting to add a new VPC CIDR there is a common outage.
- Resolver endpoints and Client VPN endpoints bill by the hour; check pricing before creating one per VPC. Centralise them instead.
- Avoid custom DNS servers in DHCP options unless needed: private hosted zones only answer via the VPC resolver.

**Exam traps**

- "Highest availability DX" → two locations, separate devices (Maximum resiliency), not a bigger LAG.
- "Encrypt Direct Connect" → MACsec (dedicated 10/100/400 Gbps) or VPN over DX. DX alone is not encrypted.
- "Many VPCs and Regions over one DX" → transit VIF + DX gateway + Transit Gateway.
- "Accelerated VPN" → only on Transit Gateway.
- "More VPN bandwidth" → ECMP on Transit Gateway with BGP.
- "Branches talk to each other via AWS" → CloudHub (internet) or SiteLink (DX).
- "On-prem resolves AWS private names" → inbound endpoint. "AWS resolves on-prem names" → outbound endpoint + forwarding rule.
- "Same domain, different answers inside the VPC" → private hosted zone with the same name.
- "Faster DX failover" → BFD.

## Cheat sheet

- Dedicated DX: 1/10/100/400 Gbps, many VIFs. Hosted: 50 Mbps-25 Gbps from a partner, one VIF.
- Private VIF → VGW or DX gateway. Public VIF → AWS public endpoints. Transit VIF → DX gateway → TGW.
- DX gateway: global, no VGW + TGW mix, no VPC-to-VPC, no overlapping CIDRs.
- LAG: same speed, same endpoint, max 4 (or 2 at 100/400 Gbps). BFD: enable on your router.
- Resiliency: Maximum (2+ locations, separate devices), High (2 locations), Dev/test (1 location).
- MACsec: L2, dedicated 10/100/400 Gbps. SiteLink: DX location to DX location.
- Accelerated VPN: TGW only. CloudHub: VGW + unique ASNs. ECMP: TGW + BGP.
- DX primary, VPN backup: TGW prefers DX routes for the same prefix.
- Resolver: inbound (in), outbound + rules (out), share via RAM or Route 53 Profiles.
- DNSSEC signing: public zones, KMS ECC_NIST_P256 key in us-east-1, DS record at parent.

## AWS docs

- [Direct Connect connection options](https://docs.aws.amazon.com/directconnect/latest/UserGuide/connection_options.html)
- [Direct Connect gateways and Transit Gateway associations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html)
- [Direct Connect link aggregation groups (LAGs)](https://docs.aws.amazon.com/directconnect/latest/UserGuide/lags.html)
- [Accelerated Site-to-Site VPN connections](https://docs.aws.amazon.com/vpn/latest/s2svpn/accelerated-vpn.html)
- [Configuring DNSSEC signing in Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec.html)
