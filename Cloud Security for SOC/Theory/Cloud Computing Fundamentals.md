# Cloud Computing Fundamentals

Background theory behind the whole module. Read this first if you forget *why* cloud monitoring is different from on-prem.

## 1. What Makes Something "Cloud"

The standard definition (NIST SP 800-145) lists **five essential characteristics**:

| Characteristic | Meaning | Why the SOC cares |
| --- | --- | --- |
| **On-demand self-service** | Users create resources themselves, no ticket to IT | Anyone with permissions can create a public bucket or VM in seconds |
| **Broad network access** | Reachable over the internet from anywhere | Login pages and APIs are exposed to the whole world |
| **Resource pooling** | Many customers share the same hardware (multi-tenancy) | A provider-side flaw can affect many customers at once |
| **Rapid elasticity** | Resources scale up/down automatically | Hosts appear and disappear — inventory and forensics get hard |
| **Measured service** | Pay per use | Attacks can target your bill (Denial of Wallet, crypto-mining) |

## 2. Service Models — Who Manages What

```text
                 On-prem    IaaS       PaaS       SaaS
Data / identities  YOU       YOU        YOU        YOU
Application        YOU       YOU        YOU        provider
Runtime / OS       YOU       YOU        provider   provider
Virtualization     YOU       provider   provider   provider
Hardware / DC      YOU       provider   provider   provider
```

- **IaaS** — rent infrastructure (VMs, networks, storage). Example: AWS EC2.
- **PaaS** — rent a platform; you only deploy code. Example: Heroku, AWS Elastic Beanstalk.
- **SaaS** — rent a finished app. Example: Gmail, Slack, Microsoft 365.
- **FaaS / Serverless** — a special case: you deploy single functions that run on events. Example: AWS Lambda.
- **CaaS** — containers as a service. Example: AWS Fargate, ECS.

**Memory trick:** the further right you go, the **less you manage** and the **less you can see**.

## 3. Deployment Models

| Model | Description |
| --- | --- |
| **Public cloud** | Provider's infrastructure, shared by many customers (AWS, Azure, GCP) |
| **Private cloud** | Cloud-style infrastructure for one organization (e.g. OpenStack in your data center) |
| **Hybrid cloud** | On-prem + public cloud connected together (very common in enterprises) |
| **Multi-cloud** | Using several public clouds at once (e.g. AWS + Azure) |
| **Community cloud** | Shared by organizations with common needs (e.g. government clouds) |

Hybrid and multi-cloud mean the SOC must correlate **several log formats** and identities across environments.

## 4. Shared Responsibility Model

- **Security OF the cloud** → the provider: data centers, hardware, hypervisor, global network, managed service software.
- **Security IN the cloud** → the customer: data, identities and access, configuration, network rules, OS patching (IaaS), application code, encryption choices.

**Golden rule:** in every model, **your data and your identities are your responsibility**. Most cloud breaches come from the customer side (misconfiguration, leaked credentials), not from the provider being hacked.

## 5. Why Cloud Security Is Different

| On-prem thinking | Cloud reality |
| --- | --- |
| The network perimeter (firewall) protects you | **Identity is the new perimeter** — a stolen key works from anywhere |
| Servers live for years | Workloads can live for **minutes** (autoscaling, serverless) |
| Admins log in to servers | Everything is an **API call** — console, CLI, SDK, Terraform all call the same APIs |
| You own every log | You only get the logs the **provider exposes** (sometimes paid) |
| Changes go through change management | Anyone with rights can change infrastructure instantly |
| Forensics: pull the disk, dump memory | Disk and memory may be gone or unreachable; you rely on snapshots and API logs |

## 6. The Three Things to Monitor in IaaS

```text
            ┌──────────────────────────────────────────┐
            │ CONTROL PLANE  (who manages the cloud)   │ ← CloudTrail, GuardDuty
            │ logins, IAM, config changes via API      │
            ├──────────────────────────────────────────┤
            │ MANAGED SERVICES (what AWS runs for you) │ ← S3 data events, RDS logs,
            │ S3, RDS, Lambda, CloudFront ...          │   CloudFront, VPC Flow
            ├──────────────────────────────────────────┤
            │ WORKLOADS (what you run)                 │ ← auditd, Sysmon, EDR, Falco
            │ EC2 VMs, containers                      │
            └──────────────────────────────────────────┘
```

- **Control plane** = managing resources (create, delete, configure).
- **Data plane** = using resources (reading an S3 object, querying a database, traffic to a VM).

This split appears again in CloudTrail: **management events** (control plane) vs **data events** (data plane).

## 7. Cloud Security Tool Categories

| Acronym | Full name | Job |
| --- | --- | --- |
| **CSPM** | Cloud Security Posture Management | Finds misconfigurations (public buckets, open security groups) — e.g. AWS Config, Wiz |
| **CWPP** | Cloud Workload Protection Platform | Protects VMs/containers at runtime — e.g. Falco, Tetragon |
| **CASB** | Cloud Access Security Broker | Controls and monitors SaaS use, shadow IT |
| **CIEM** | Cloud Infrastructure Entitlement Management | Finds over-privileged identities |
| **CNAPP** | Cloud-Native Application Protection Platform | All-in-one: CSPM + CWPP + CIEM + more |
| **SIEM** | Security Information and Event Management | Central log analysis and detection (Splunk, Elastic) |

Related notes: [Cloud Security Pitfalls](../Cloud%20Security%20Pitfalls/What%20Is%20Cloud.md) · Next theory: [AWS Core Concepts](AWS%20Core%20Concepts.md)
