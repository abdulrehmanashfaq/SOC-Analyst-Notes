# AWS Networking Theory

You need this to judge whether something is **really exposed to the internet**.

## 1. VPC Building Blocks

| Component | What it is | On-prem analogy |
| --- | --- | --- |
| **VPC** (Virtual Private Cloud) | Your private network in a region, with an IP range like `10.0.0.0/16` | Your corporate network |
| **Subnet** | A slice of the VPC in one AZ, e.g. `10.0.1.0/24` | VLAN / network segment |
| **Route table** | Decides where traffic from a subnet goes | Router config |
| **Internet Gateway (IGW)** | Connects the VPC to the internet (both directions) | Edge router |
| **NAT Gateway** | Lets private subnets go **out** to the internet, blocks inbound | NAT / outbound proxy |
| **Security Group (SG)** | Firewall on an instance / network interface | Host firewall |
| **Network ACL (NACL)** | Firewall on a subnet | Router ACL |
| **VPC endpoint** | Private connection to AWS services (e.g. S3) without the internet | Private link |
| **Elastic IP** | Static public IPv4 address | Public IP |

## 2. Public vs Private Subnet

```text
                         INTERNET
                            │
                    ┌───────┴────────┐
                    │ Internet GW    │
                    └───────┬────────┘
   ┌────────────────────────┼─────────────── VPC 10.0.0.0/16 ┐
   │  PUBLIC SUBNET 10.0.1.0/24 (route 0.0.0.0/0 → IGW)      │
   │   [Load balancer]  [Bastion]  [NAT GW]                  │
   │                                   │                     │
   │  PRIVATE SUBNET 10.0.2.0/24 (route 0.0.0.0/0 → NAT GW)  │
   │   [App EC2]   [RDS database]                            │
   └─────────────────────────────────────────────────────────┘
```

A resource is truly reachable from the internet only if **all** are true:
1. It has a **public IP** (or sits behind a public load balancer).
2. Its subnet routes to an **Internet Gateway**.
3. The **NACL** allows the traffic.
4. The **Security Group** allows the traffic.
5. The **OS firewall** / service itself accepts it.

That's why the room warns: a bad SG rule in the logs doesn't always mean real exposure — verify (port scan or ask IT).

## 3. Security Group vs NACL

| | Security Group | Network ACL |
| --- | --- | --- |
| Applies to | Instance / ENI | Whole subnet |
| Rules | **Allow only** | Allow **and** Deny |
| State | **Stateful** — return traffic allowed automatically | **Stateless** — must allow return traffic explicitly |
| Order | All rules evaluated together | Numbered, evaluated **in order**, first match wins |
| Default | Inbound denied, outbound allowed | Default NACL allows all |
| Reuse | One SG can attach to **many** instances (EC2, RDS, Lambda in VPC, load balancers) | One NACL per subnet |

## 4. CIDR Quick Reference

| CIDR | Means |
| --- | --- |
| `0.0.0.0/0` | **Any IPv4 address — the whole internet** |
| `::/0` | Any IPv6 address — also the whole internet (don't forget it!) |
| `x.x.x.x/32` | Exactly one IP address |
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Private (RFC 1918) ranges |
| `/24` | 256 addresses |

## 5. Risky Ports to Watch in Security Group Rules

| Port | Service | Why risky when open to `0.0.0.0/0` |
| --- | --- | --- |
| 22 | SSH | Brute force, crypto-miner botnets |
| 3389 | RDP | Brute force, ransomware entry |
| 5900 | VNC | Often weak / no password |
| 23 | Telnet | Plain-text |
| 445 | SMB | Wormable exploits |
| 3306 | MySQL | Database exposure |
| 5432 | PostgreSQL | Database exposure |
| 1433 | MS SQL | Database exposure |
| 27017 | MongoDB | Frequently left without auth |
| 6379 | Redis | Often no auth, RCE abuse |
| 9200 | Elasticsearch / OpenSearch | Data leaks |
| 2375 / 2376 | Docker API | Full host takeover |
| 6443 / 10250 | Kubernetes API / kubelet | Cluster takeover |
| 0–65535 / `-1` protocol | All traffic | Everything exposed |

Ports 80/443 open to the world are normal for web servers.

## 6. CloudTrail Events for Network Changes

| Event | Meaning |
| --- | --- |
| `CreateSecurityGroup` | New SG |
| `AuthorizeSecurityGroupIngress` | Inbound rule added ← most important |
| `AuthorizeSecurityGroupEgress` | Outbound rule added |
| `ModifySecurityGroupRules` | Existing rule edited |
| `RevokeSecurityGroupIngress` | Inbound rule removed (usually the fix) |
| `CreateNetworkAclEntry` / `ReplaceNetworkAclEntry` | NACL changed |
| `CreateRoute` / `ReplaceRoute` | Routing changed (e.g. private subnet → IGW) |
| `AttachInternetGateway` | VPC connected to the internet |
| `AllocateAddress` / `AssociateAddress` | Elastic (public) IP assigned |
| `ModifyInstanceAttribute` | Instance SG list changed (among other things) |
| `DeleteFlowLogs` | Network logging disabled ← defense evasion |

## 7. VPC Flow Log Record (theory)

```text
version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status
```

- Records **metadata only** (who talked to whom, how much) — **no payload**.
- `protocol`: 6 = TCP, 17 = UDP, 1 = ICMP.
- `action`: ACCEPT / REJECT (by SG or NACL).
- Good for: beaconing to a C2 IP, port scans (many REJECTs), large outbound transfers (exfiltration), traffic to mining pools.
- Bad: huge volume, no DNS names — combine with **Route 53 DNS logs**.

Related notes: [EC2 Internet Exposure](../Monitoring%20AWS%20Services/EC2%20Internet%20Exposure.md), [Covering Managed Services](../AWS%20Security%20Logging/Covering%20Managed%20Services.md) · Next theory: [AWS Logging Theory](AWS%20Logging%20Theory.md)
