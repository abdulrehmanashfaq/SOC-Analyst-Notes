# Cloud Security for SOC

Study notes for all five TryHackMe rooms in the [Cloud Security for SOC](https://tryhackme.com/module/cloud-security-soc) module, following the existing topic-based notes style. The module focuses on AWS, but the ideas (control plane, managed services, workloads) apply to any cloud. Concepts are rewritten in my own words; relevant course figures are stored in an `Images` folder beside each room's notes.

## Theory (review these when you forget the basics)

Background theory written to support the room notes. It goes beyond the lessons, using general AWS and cloud security knowledge, so you can revise the "why" behind each detection.

| # | Theory note | Covers |
| --- | --- | --- |
| 1 | [Cloud Computing Fundamentals](Theory/Cloud%20Computing%20Fundamentals.md) | NIST characteristics, service and deployment models, shared responsibility, control vs data plane, tool categories |
| 2 | [AWS Core Concepts](Theory/AWS%20Core%20Concepts.md) | Regions/AZs, accounts and root, API-driven design, ARNs, ID prefixes, key services |
| 3 | [IAM Theory](Theory/IAM%20Theory.md) | Principals, credentials, roles and STS, IMDS, policy anatomy and evaluation, IAM attack paths |
| 4 | [AWS Networking Theory](Theory/AWS%20Networking%20Theory.md) | VPC, subnets, IGW/NAT, security groups vs NACLs, CIDR, risky ports, network events |
| 5 | [AWS Logging Theory](Theory/AWS%20Logging%20Theory.md) | Log source map, CloudTrail internals and record fields, user agents, log tampering, GuardDuty |
| 6 | [Containers and Serverless Theory](Theory/Containers%20and%20Serverless%20Theory.md) | VM vs container vs Lambda, namespaces/cgroups, Docker tree, ECS/EKS/Fargate, escapes, eBPF, Lambda internals |
| 7 | [Cloud Attack Lifecycle](Theory/Cloud%20Attack%20Lifecycle.md) | MITRE tactics mapped to AWS techniques and CloudTrail events, triage questions, containment |
| 8 | [Cloud SOC Revision Sheet](Theory/Cloud%20SOC%20Revision%20Sheet.md) | Top 25 facts, glossary, event cheat sheet, Splunk patterns, self-quiz |

## Study Order

### 1. Cloud Security Pitfalls

[Course room](https://tryhackme.com/room/cloudsecuritypitfalls)

| Teaching task | Notes |
| --- | --- |
| 2 | [What Is Cloud](Cloud%20Security%20Pitfalls/What%20Is%20Cloud.md) |
| 3 | [Security of the Cloud](Cloud%20Security%20Pitfalls/Security%20of%20the%20Cloud.md) |
| 4 | [Security in the Cloud](Cloud%20Security%20Pitfalls/Security%20in%20the%20Cloud.md) |
| 5 | [Cloud Security Monitoring](Cloud%20Security%20Pitfalls/Cloud%20Security%20Monitoring.md) |

### 2. AWS Security Logging

[Course room](https://tryhackme.com/room/awssecuritylogging)

| Teaching task | Notes |
| --- | --- |
| 2 | [What to Secure in AWS](AWS%20Security%20Logging/What%20to%20Secure%20in%20AWS.md) |
| 3 | [CloudTrail - Covering the Control Plane](AWS%20Security%20Logging/CloudTrail%20-%20Covering%20the%20Control%20Plane.md) |
| 4 | [CloudTrail and GuardDuty](AWS%20Security%20Logging/CloudTrail%20and%20GuardDuty.md) |
| 5 | [Covering Managed Services](AWS%20Security%20Logging/Covering%20Managed%20Services.md) |
| 6 | [Logging of AWS Workloads](AWS%20Security%20Logging/Logging%20of%20AWS%20Workloads.md) |

### 3. Monitoring AWS Logins

[Course room](https://tryhackme.com/room/monitoringawslogins)

| Teaching task | Notes |
| --- | --- |
| 2 | [IAM and User Credentials](Monitoring%20AWS%20Logins/IAM%20and%20User%20Credentials.md) |
| 3 | [Monitoring Console Logins](Monitoring%20AWS%20Logins/Monitoring%20Console%20Logins.md) |
| 4 | [Monitoring Access Keys](Monitoring%20AWS%20Logins/Monitoring%20Access%20Keys.md) |
| 5 | [Detecting IAM Role Abuse](Monitoring%20AWS%20Logins/Detecting%20IAM%20Role%20Abuse.md) |
| 6 | [Detecting IAM Changes](Monitoring%20AWS%20Logins/Detecting%20IAM%20Changes.md) |

### 4. Monitoring AWS Services

[Course room](https://tryhackme.com/room/monitoringawsservices)

| Teaching task | Notes |
| --- | --- |
| 2 | [S3 Attacks and Defenses](Monitoring%20AWS%20Services/S3%20Attacks%20and%20Defenses.md) |
| 3 | [EC2 Internet Exposure](Monitoring%20AWS%20Services/EC2%20Internet%20Exposure.md) |
| 4 | [Risks of Public Databases](Monitoring%20AWS%20Services/Risks%20of%20Public%20Databases.md) |
| 5 | [Detecting Cloud Discovery](Monitoring%20AWS%20Services/Detecting%20Cloud%20Discovery.md) |
| 6 | [Denial of Wallet Attacks](Monitoring%20AWS%20Services/Denial%20of%20Wallet%20Attacks.md) |

### 5. Monitoring AWS Workloads

[Course room](https://tryhackme.com/room/monitoringawsworkloads)

| Teaching task | Notes |
| --- | --- |
| 2 | [Monitoring EC2](Monitoring%20AWS%20Workloads/Monitoring%20EC2.md) |
| 3 | [Falco for EC2](Monitoring%20AWS%20Workloads/Falco%20for%20EC2.md) |
| 4 | [Monitoring Containers](Monitoring%20AWS%20Workloads/Monitoring%20Containers.md) |
| 5 | [Falco for Containers](Monitoring%20AWS%20Workloads/Falco%20for%20Containers.md) |
| 6 | [AWS Lambda Theory](Monitoring%20AWS%20Workloads/AWS%20Lambda%20Theory.md) |
| 7 | [AWS Lambda Practice](Monitoring%20AWS%20Workloads/AWS%20Lambda%20Practice.md) |

## Quick Reference — Key CloudTrail Events

| Area | Events |
| --- | --- |
| Console login | `ConsoleLogin` (check `errorMessage`, `MFAUsed`, `userIdentity.type=Root`) |
| Access keys | `CreateAccessKey`, `UpdateAccessKey`; key IDs `AKIA*` = long-term, `ASIA*` = temporary |
| Roles | `AssumeRole` (find the real actor behind `AssumedRole`) |
| IAM changes | `Put*Policy`, `Attach*Policy`, `AddUserToGroup`, `DeactivateMFADevice`, `DeleteVirtualMFADevice` |
| S3 exposure | `PutBucketPublicAccessBlock`, `PutBucketPolicy`, `PutBucketAcl` |
| EC2 exposure | `CreateSecurityGroup`, `AuthorizeSecurityGroupIngress`, `ModifySecurityGroupRules`, `RunInstances` |
| Databases | `CreateDBInstance`, `ModifyDBInstance` |
| Discovery | `GetCallerIdentity`, `ListUsers`, `ListBuckets`, `DescribeInstances`, `GetAccountSummary` |
| SSM | `SendCommand`, `StartSession` |
| Lambda | `CreateFunction*`, `UpdateFunctionCode*`, `UpdateFunctionConfiguration*`, `AddPermission*` |

## Cloud Equivalents

| AWS | Azure | Google Cloud |
| --- | --- | --- |
| CloudTrail | Azure Activity Log | Cloud Audit Logs |
| S3 | Blob Storage | Cloud Storage |
| Access keys | Service principal credentials | Service account keys |
| IAM roles | Managed identities | Service accounts |
| Lambda | Azure Functions | Cloud Run (functions) |

## Notes on Sources

- Splunk indexes differ by room and task: `aws` in AWS Security Logging, and `task2` to `task7` in the later rooms. Search **All Time** in the labs.
- Room notes follow each TryHackMe task in order — same sections, examples and tables — with the wording rewritten in my own words. Lab practice sections and per-note source lines are left out; the room links above point to the originals.
- The Theory folder is my own extra material, beyond the lessons. Its Splunk patterns were **not run** against a live lab.
- Figures are original lesson diagrams and screenshots, downloaded for study. Third-party blog screenshots (Wiz, Unit 42, Permiso) were left out; their content is summarized in the text instead.
- Prepared from the signed-in course pages on 3 December 2026. No answers were submitted and no lab machines were started.
