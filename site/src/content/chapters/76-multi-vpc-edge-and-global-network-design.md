---
section: 76
title: "Multi-VPC, Edge & Global Network Design"
part: "Beyond the Course: Operations, Networking & Storage"
kind: concept
status: done
readingTime: 11
lectures: ["Transit Gateway advanced: route tables, segmentation, appliance mode, inter-Region peering", "AWS Cloud WAN", "Amazon VPC Lattice", "Centralized egress and centralized inspection", "Shared VPC with AWS RAM", "IPv6: dual-stack, egress-only internet gateway, IPv6-only subnets, DNS64/NAT64", "Overlapping CIDRs: private NAT gateway, PrivateLink", "VPC Flow Logs, Reachability Analyzer, Network Access Analyzer, Traffic Mirroring", "Global Accelerator deep dive", "CloudFront advanced: origin failover, signed URLs vs cookies, OAC, Origin Shield, geo restriction, field-level encryption", "Route 53 advanced: alias vs CNAME, health check types"]
quiz:
  - question: "Spoke VPCs send traffic through a Transit Gateway to stateful firewalls in an inspection VPC that spans two AZs. Some return traffic is dropped. What fixes it with the LEAST change?"
    options:
      - "Add a second Transit Gateway"
      - "Replace the firewalls with security groups"
      - "Enable ECMP on the Transit Gateway"
      - "Enable appliance mode on the inspection VPC attachment"
    answer: 3
    explanation: "Appliance mode keeps both directions of a flow on the same AZ attachment, so the same stateful firewall sees request and response. ECMP is for spreading VPN traffic and does nothing for flow symmetry."
  - question: "A company operates in 12 Regions and wants one network with segments (prod, dev, shared) defined in a single policy, and VPCs placed in segments automatically by tag. Which service fits with the LEAST operational overhead?"
    options:
      - "Transit Gateways in every Region with full-mesh peering and custom scripts"
      - "VPC peering between all VPCs"
      - "Amazon VPC Lattice service networks"
      - "AWS Cloud WAN with a core network policy"
    answer: 3
    explanation: "Cloud WAN builds a global core network from a declarative policy, including segments and tag-based attachment rules. Meshed Transit Gateways work but you manage peering, static routes and automation yourself."
  - question: "Two business units own VPCs with the same 10.0.0.0/16 CIDR. An app in one must call an HTTP service in the other. Which option needs no IP renumbering?"
    options:
      - "VPC peering"
      - "Transit Gateway with propagated routes"
      - "Expose the service with PrivateLink (NLB endpoint service) and create an interface endpoint in the consumer VPC"
      - "A Direct Connect gateway"
    answer: 2
    explanation: "PrivateLink gives the consumer an endpoint ENI with an IP from its own VPC, so overlapping CIDRs do not matter. Peering and plain Transit Gateway routing require non-overlapping CIDRs."
  - question: "A static website on S3 behind CloudFront must keep serving reads if the primary bucket's Region has trouble. What should you configure?"
    options:
      - "Route 53 latency routing to two S3 website endpoints"
      - "An origin group with the primary bucket and a replicated bucket in another Region as secondary"
      - "Origin Shield in the bucket's Region"
      - "Two cache behaviors with the same path pattern"
    answer: 1
    explanation: "An origin group fails over GET, HEAD and OPTIONS requests to the secondary origin when the primary returns configured error codes. Origin Shield is an extra cache layer that reduces origin load; it is not failover."
  - question: "The security team needs a monthly report proving that no EC2 instance in the production accounts is reachable from an internet gateway except the web tier. Which tool fits?"
    options:
      - "Network Access Analyzer with a Network Access Scope"
      - "VPC Reachability Analyzer"
      - "VPC Traffic Mirroring"
      - "VPC Flow Logs"
    answer: 0
    explanation: "Network Access Analyzer checks configurations against a scope (match paths from IGW, exclude the web tier) and lists every path that violates it. Reachability Analyzer tests one source-destination pair, so it cannot prove the absence of paths across a whole estate."
---

## What it is

Once you have more than a handful of VPCs, you design the **network as a system**: a hub (Transit Gateway or Cloud WAN), a service layer (PrivateLink or VPC Lattice), shared egress and inspection, and an edge (Route 53, CloudFront, Global Accelerator) in front. Basics are in [VPC peering](/chapters/30-aws-networking-services-vpc-peering/), [Transit Gateway](/chapters/31-aws-networking-services-aws-transit-gateway/), [PrivateLink](/chapters/33-aws-networking-services-aws-privatelink/) and [Edge services](/chapters/48-aws-edge-services/).

```mermaid
flowchart LR
  U["👤 Users"] --> EDGE["Route 53 / CloudFront / Global Accelerator"]
  EDGE --> ING["Ingress VPC"]
  ING --> HUB["TGW or Cloud WAN"]
  HUB --> INS["🔥 Inspection VPC"]
  HUB --> SP["Spoke VPCs"]
  HUB --> EG["Egress VPC (NAT)"]
  SP <-.->|"service-to-service"| LAT["VPC Lattice / PrivateLink"]
```
*Edge in front, hub in the middle, shared inspection and egress, services connected by name.*

Use these patterns when you have many accounts and VPCs and want one place for routing, security and internet access.

## Key concepts

### Transit Gateway advanced

Route tables, association, propagation, segmentation and peering basics are in [Transit Gateway](/chapters/31-aws-networking-services-aws-transit-gateway/). What the exams add:

```mermaid
flowchart LR
  A["Spoke A (AZ 1)"] --> T(("TGW"))
  B["Spoke B (AZ 2)"] --> T
  T -->|"appliance mode: one AZ per flow"| FW1["🔥 Firewall AZ 1"]
  T -.->|"without it, return may hit"| FW2["🔥 Firewall AZ 2"]
```
*Appliance mode makes the TGW pick one attachment ENI per flow in the inspection VPC, both ways.*

- **Appliance mode:** set on the attachment of the VPC that hosts stateful appliances. Without it the TGW keeps traffic in the source AZ, so request and response can hit different firewalls and get dropped.
- **Blackhole routes:** drop traffic to a prefix on purpose (for example, block dev from prod).
- **Inter-Region peering:** routes over peering are static, traffic stays on the AWS backbone and is encrypted. Use a unique ASN per TGW.

### AWS Cloud WAN

A managed global WAN you describe with a JSON **core network policy**.

| Term | Meaning |
|---|---|
| Core network | The global network AWS builds for you |
| Core network edge | A router AWS creates in each Region listed in the policy |
| Segment | An isolated routing domain (like a TGW route table, but global) |
| Attachment rules | Map VPCs, VPNs, Connect peers to segments, by ID or tag |
| Network function group | Sends traffic between or within segments through firewalls |

Pick **Transit Gateway** for a few Regions where you control peering and automation. Pick **Cloud WAN** when you want a global network defined by policy, with tag-based attachment and segments across Regions.

### Amazon VPC Lattice

An application networking service: it connects, secures and monitors service-to-service traffic across VPCs and accounts, without peering or TGW routes.

```mermaid
flowchart LR
  subgraph SN["Service network (shared via RAM)"]
    S1["Service: orders (listener + rules)"]
    S2["Service: billing"]
    RC["Resource config: RDS DB"]
  end
  C1["Client VPC 1"] -->|"associate"| SN
  C2["Client VPC 2"] -->|"associate"| SN
  S1 --> TG1["Target group: ECS tasks"]
  S2 --> TG2["Target group: Lambda"]
```
*Clients in associated VPCs reach services by name; auth policies decide who may call.*

- **Service** = listeners + rules + target groups (EC2, IP, Lambda, ALB, ECS tasks, Kubernetes pods).
- **Service network** = the boundary; VPCs and services associate to it.
- **Auth policies** are IAM policies on the service network or service; the caller's identity policy and the auth policy must both allow.
- **Resource gateway + resource configuration** share non-HTTP resources such as an RDS database.
- Lattice uses link-local addresses, so overlapping VPC CIDRs work.

### Centralized egress and centralized inspection

```mermaid
flowchart LR
  SP["Spoke VPC (no IGW)"] -->|"0.0.0.0/0"| TGW(("TGW"))
  TGW --> INS["🔥 Inspection VPC: Network Firewall or GWLB appliances"]
  INS --> TGW
  TGW --> EG["Egress VPC: NAT gateway"]
  EG --> IGW["🌐 Internet gateway"]
```
*Spokes send internet traffic to the hub; it is inspected once and leaves through shared NAT.*

- Spokes have no internet gateway; the TGW route table sends `0.0.0.0/0` to the inspection or egress VPC.
- Turn on **appliance mode** on the inspection VPC attachment.
- Ingress can be central too: an ALB in an ingress VPC, inspected on the way in.
- Trade-off: fewer NAT gateways and one policy point, but you pay TGW data processing on every byte (see [Data transfer](/chapters/34-aws-data-transfer/)).
- Firewall features (rule groups, DNS Firewall) are in [Threat detection and network protection](/chapters/71-threat-detection-network-protection-and-compliance/). This chapter only covers the routing.

### Shared VPC with AWS RAM

The VPC owner (usually a networking account) shares **subnets** with other accounts in the organization through AWS RAM.

| Owner can | Participant can |
|---|---|
| Manage VPC, subnets, route tables, NACLs, gateways | Create, change, delete its own resources (EC2, RDS, Lambda) in shared subnets |
| See all resources' network interfaces | Not see or change resources of other participants or the owner |

- Fewer VPCs means fewer TGW attachments and less IP planning.
- Subnets of a default VPC cannot be shared.

### IPv6: dual-stack, egress-only, IPv6-only, DNS64/NAT64

```mermaid
flowchart LR
  V6["🖥️ IPv6-only instance"] -->|"AAAA? api.v4only.com"| R["Resolver (DNS64 on subnet)"]
  R -->|"64:ff9b::203.0.113.5"| V6
  V6 -->|"route 64:ff9b::/96"| NAT["NAT gateway (NAT64)"]
  NAT -->|"IPv4"| IGW["🌐 IGW"]
  V6 -->|"::/0 native IPv6"| EIGW["Egress-only IGW"]
```
*IPv6-only hosts reach IPv4 services through DNS64 + NAT64, and IPv6 internet through an egress-only IGW.*

| Piece | What it does |
|---|---|
| Dual-stack | VPC and subnets have IPv4 and IPv6 CIDRs; resources get both |
| Egress-only internet gateway | Outbound-only for IPv6 (IPv6 addresses are public); stateful; no security group on it, use NACLs |
| IPv6-only subnet | No IPv4 at all; Nitro instances only; hostnames are resource-based names |
| DNS64 | Enabled per subnet; Resolver synthesises an IPv6 address from an IPv4-only record |
| NAT64 | Built into every NAT gateway; needs a route for `64:ff9b::/96` to it |

Trap: do not point `::/0` to an egress-only IGW in public subnets of an internet-facing load balancer; inbound IPv6 would break.

### Overlapping CIDRs

| Option | How | Best for |
|---|---|---|
| PrivateLink | Consumer gets an endpoint ENI in its own range | One service, one direction |
| VPC Lattice | Link-local addressing, service names | Many services, many VPCs |
| Private NAT gateway | Add a routable secondary CIDR; NAT the overlapping range to it; target an ALB in the other VPC via TGW | Full routing between whole VPCs |

```mermaid
flowchart LR
  A["VPC A app 100.64.0.10"] --> PN["Private NAT 10.0.1.125"]
  PN --> T(("TGW"))
  T --> ALB["ALB 10.0.2.10 in VPC B"]
  ALB --> B["VPC B target 100.64.0.10"]
```
*Private NAT does source NAT, the ALB does destination NAT; both overlap in 100.64.0.0/16.*

### Visibility tools

| Tool | Answers | How |
|---|---|---|
| VPC Flow Logs | What traffic was accepted or rejected? | Metadata per ENI, to CloudWatch Logs, S3 or Data Firehose |
| Reachability Analyzer | Can A reach B, and if not, which component blocks it? | Configuration analysis of one path, hop by hop |
| Network Access Analyzer | Which paths break my rules across the whole network? | Network Access Scopes with MatchPaths and ExcludePaths, then findings |
| Traffic Mirroring | What is inside the packets? | Copies ENI traffic (VXLAN) to an ENI, an NLB or a GWLB with a UDP listener; Nitro instances |

Reachability Analyzer and Network Access Analyzer send no packets; they reason over configuration.

### Global Accelerator deep dive

```mermaid
flowchart LR
  U["👤 User"] -->|"anycast static IP"| E["Nearest edge"]
  E -->|"AWS backbone"| L["Listener (TCP/UDP port)"]
  L -->|"traffic dial 100%"| EG1["Endpoint group: eu-west-1"]
  L -->|"traffic dial 0%"| EG2["Endpoint group: us-east-1"]
  EG1 -->|"weights"| ALB["ALB / NLB / EC2 / EIP"]
```
*Static IPs, then listener, then endpoint group per Region (traffic dial), then endpoints (weights).*

| Knob | Effect |
|---|---|
| Standard accelerator | Routes to the best healthy endpoint by location, health, weights |
| Custom routing accelerator | Maps each user to a specific EC2 instance and port in a VPC subnet (games, VoIP) |
| Traffic dial | Percentage of traffic an endpoint group (Region) receives; use for blue/green across Regions |
| Endpoint weight | Split inside one group |
| Client affinity | None (5-tuple) or Source IP (same user, same endpoint) |
| Health checks | Unhealthy endpoints get no traffic; failover does not wait for DNS TTL |

Compared with CloudFront in [Edge services](/chapters/48-aws-edge-services/): GA has no cache and suits TCP/UDP, fixed IPs and fast Regional failover.

### CloudFront advanced

OAC, signed URLs and cookies are covered in [Edge services](/chapters/48-aws-edge-services/); the comparison is in the table under X vs Y.

```mermaid
sequenceDiagram
  participant V as 👤 Viewer
  participant E as Edge / regional cache
  participant OS as Origin Shield
  participant P as Primary origin
  participant S as Secondary origin
  V->>E: GET /img.png (miss)
  E->>OS: miss
  OS->>P: one collapsed request
  P-->>OS: 503 (configured for failover)
  OS->>S: same GET
  S-->>V: 200 via OS and edge
```
*Origin Shield collapses misses into one origin request; an origin group retries on the secondary.*

- **Origin groups:** a primary and a secondary origin; failover on the status codes you choose, **only for GET, HEAD, OPTIONS**. It is per request, not health-tracked.
- **Origin Shield:** an extra caching layer in one Region (pick the one closest to your origin). Better hit ratio, fewer origin requests; extra cost.
- **Geo restriction:** allowlist or blocklist by **country**, for the whole distribution; blocked users get 403. For finer rules use a third-party geolocation service or AWS WAF.
- **Field-level encryption:** CloudFront encrypts up to 10 named fields of a POST with your public key at the edge; only apps with the private key can read them (for example card numbers). Still documented at the time of writing; check its current status before new designs.

### Route 53 advanced

| | Alias | CNAME |
|---|---|---|
| Points to | Selected AWS resources, or another record in the same zone | Any DNS name |
| Zone apex (`example.com`) | Yes | No |
| Query charge | None for alias queries to AWS resources | Charged |
| Health | Can evaluate target health | Separate health check |

| Health check type | Checks |
|---|---|
| Endpoint (HTTP, HTTPS, TCP) | Public IP or name from health checkers outside your VPC; optional string match |
| Calculated | Combines child checks (for example "2 of 3 healthy") |
| CloudWatch alarm | Alarm state; the classic way to watch private resources |
| Private endpoint (new) | A health check source in your VPC probes private IPs or names; up to 200 checks per source; runs only in the source's Region; cannot be a child of a calculated check |

Routing policies are in [Edge services](/chapters/48-aws-edge-services/); Route 53 ARC and multi-Region failover are in [Resilience engineering](/chapters/80-resilience-engineering-and-multi-region-architectu/).

## X vs Y

| Need | Pick | Not |
|---|---|---|
| Few VPCs, one Region, no transit | VPC peering | TGW (extra cost per attachment and GB) |
| Many VPCs and on-prem, few Regions | Transit Gateway | Peering mesh (no transitive routing) |
| Global network by policy, many Regions | Cloud WAN | Meshed TGWs with scripts |
| One service to many consumers, overlapping CIDRs | PrivateLink | Peering |
| Many microservices across accounts, IAM auth | VPC Lattice | Dozens of PrivateLink endpoints |
| Fixed IPs, TCP/UDP, fast Regional failover | Global Accelerator | CloudFront |
| Cacheable HTTP, edge code, signed content | CloudFront | Global Accelerator |
| One file private link | CloudFront signed URL | Signed cookie |
| Many files (a whole path) for a user | CloudFront signed cookies | Signed URL |

Pick **Transit Gateway** as the default hub; move to **Cloud WAN** when Regions and segments multiply. Add **Lattice** when the problem is service-to-service access, not routing.

## Job notes

- Plan IP space once, per organization (IPAM helps); overlapping CIDRs block peering and TGW routing.
- Put the TGW attachment in dedicated small subnets per AZ, with their own route tables.
- Central egress saves NAT gateways but adds TGW processing per GB; compare both bills.
- Debug "cannot connect" with Reachability Analyzer first; it names the blocking SG, NACL or route.
- Flow Logs show `REJECT` but not why; pair them with Reachability Analyzer.
- In CloudFront, failover only covers reads; writes (POST, PUT) still fail if the primary is down.

**Exam traps**

- "Stateful firewall behind TGW, asymmetric drops" → appliance mode.
- "Global network, segments, policy-based" → Cloud WAN.
- "Service-to-service across accounts, IAM auth, overlapping CIDRs" → VPC Lattice.
- "Overlapping CIDR, whole-VPC routing" → private NAT gateway + ALB via TGW.
- "IPv6 outbound only" → egress-only internet gateway. "IPv6-only to IPv4 service" → DNS64 + NAT64.
- "Prove no unintended access across accounts" → Network Access Analyzer. "Why can't A reach B?" → Reachability Analyzer. "Inspect packet contents" → Traffic Mirroring.
- "Static IP, UDP, non-HTTP" → Global Accelerator.
- "Reduce load on origin across many edges" → Origin Shield.
- "Apex record to an ALB or CloudFront" → alias, never CNAME.
- "Health check a private endpoint" → CloudWatch alarm health check or a private endpoint health check.

## Cheat sheet

- TGW: appliance mode for inspection VPCs, blackhole routes, static routes on peering.
- Cloud WAN: core network policy (JSON), core network edges per Region, segments, tag-based attachments.
- Lattice: service network + services + auth policies; link-local, overlap OK.
- Central egress/inspection: spokes → TGW → inspection → egress NAT → IGW.
- Shared VPC: share subnets via RAM; participants manage only their own resources.
- IPv6: EIGW = outbound only; IPv6-only subnets need Nitro; DNS64 per subnet + NAT64 on NAT gateway (`64:ff9b::/96`).
- Overlap: PrivateLink, Lattice, private NAT gateway.
- Flow Logs = metadata; Reachability = one path; Network Access Analyzer = whole-network rules; Mirroring = packets.
- GA: anycast IPs, standard vs custom routing, traffic dial per Region, weights, Source IP affinity.
- CloudFront: origin groups (GET/HEAD/OPTIONS), Origin Shield, country geo restriction, field-level encryption for POST fields.
- Route 53: alias at apex and free to AWS targets; health checks: endpoint, calculated, CloudWatch alarm, private endpoint.

## AWS docs

- [How AWS Transit Gateway works (appliance mode, route evaluation)](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- [What is Amazon VPC Lattice?](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html)
- [DNS64 and NAT64](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-nat64-dns64.html)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)
- [Request and response behavior for origin groups](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorOriginGroups.html)
