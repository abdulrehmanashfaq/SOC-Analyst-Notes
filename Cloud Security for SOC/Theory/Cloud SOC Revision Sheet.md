# Cloud SOC Revision Sheet

One page to re-read before an interview, exam or shift. Each line points to where the detail lives.

## 1. Top 25 Things to Remember

1. Cloud = someone else's computer: **provider secures OF the cloud, you secure IN the cloud**.
2. In every model, **data and identities are your job**.
3. Most cloud breaches = **customer mistakes**: misconfiguration + leaked credentials.
4. **Identity is the perimeter** — a stolen key works from anywhere.
5. Three IaaS areas: **control plane, managed services, workloads**.
6. **CloudTrail** logs every API call; free 90-day history; forward to S3 → SIEM.
7. Management events are on by default; **data events (S3 objects, Lambda invoke) are not**.
8. CloudTrail 5W: `userIdentity` (who), `eventName` + `requestParameters` (what), `eventTime` UTC (when), `sourceIPAddress` + `userAgent` (where/how), `errorCode` (worked?).
9. Start hunts from **`readOnly=false`** (changes).
10. **`AKIA`** = permanent key, **`ASIA`** = temporary STS creds.
11. Access key activity: **no `ConsoleLogin`**, **no `sessionContext`**, CLI/SDK user agent.
12. Leaked access keys are the **#1 initial access vector** in AWS.
13. Roles hide the real actor → find the **`AssumeRole`** event; session names can be faked.
14. Compromised EC2 / Lambda = attacker **inherits its role** (Capital One).
15. Watch **root** use, **`CreateAccessKey`**, MFA removal, policy attachments.
16. A bucket goes public in two steps: **`PutBucketPublicAccessBlock`** then **`PutBucketPolicy`** with `Principal: "*"` — always read the `Condition`.
17. EC2 exposure: SG rules with **`0.0.0.0/0`** on 22 / 3389 / DB ports; correlate `sg-` IDs with `RunInstances`.
18. Exposure needs public IP + IGW route + NACL + SG + service — verify before escalating.
19. Discovery = **burst of distinct `Get/List/Describe` calls across services** from CLI/SDK.
20. **Denial of Wallet**: attackers drain your bill instead of taking you offline.
21. **GuardDuty** is great out of the box but lacks context and misses advanced attacks.
22. Alert on **logging tampering**: `StopLogging`, `DeleteTrail`, `PutEventSelectors`, `DeleteDetector`.
23. **SSM** `SendCommand` / `StartSession` = remote execution channel that can act like C2 and bypasses `auth.log`.
24. Containers share the host kernel; monitor from the **host** with a **container-aware** tool (Falco). Fargate → sidecar.
25. **Lambda power = its execution role**; anyone who can change its code gets that power. `Invoke` isn't logged by default.

## 2. Acronym Glossary

| Acronym | Meaning |
| --- | --- |
| IaaS / PaaS / SaaS / FaaS | Infrastructure / Platform / Software / Function as a Service |
| IAM | Identity and Access Management |
| STS | Security Token Service (temporary credentials) |
| ARN | Amazon Resource Name |
| MFA | Multi-Factor Authentication |
| SCP | Service Control Policy |
| IMDS | Instance Metadata Service (169.254.169.254) |
| SSRF | Server-Side Request Forgery |
| VPC | Virtual Private Cloud |
| SG / NACL | Security Group / Network Access Control List |
| IGW / NAT | Internet Gateway / Network Address Translation |
| CIDR | Classless Inter-Domain Routing (IP range notation) |
| EC2 | Elastic Compute Cloud (VMs) |
| S3 | Simple Storage Service |
| RDS | Relational Database Service |
| EBS | Elastic Block Store (disks) |
| ECS / EKS / ECR | Elastic Container Service / Kubernetes Service / Container Registry |
| SSM | AWS Systems Manager |
| SES | Simple Email Service |
| KMS | Key Management Service |
| CDN | Content Delivery Network (CloudFront) |
| WAF | Web Application Firewall |
| CSPM / CWPP / CASB / CIEM / CNAPP | Posture mgmt / Workload protection / Access broker / Entitlement mgmt / Cloud-native app protection |
| eBPF | Extended Berkeley Packet Filter (kernel observability) |
| DoW | Denial of Wallet |

## 3. Event Name Cheat Sheet (by question)

| "I want to know…" | Search for |
| --- | --- |
| Who logged in to the console | `ConsoleLogin` |
| Who used a role | `AssumeRole`, `AssumeRoleWithSAML`, `AssumeRoleWithWebIdentity` |
| Who created keys / users | `CreateAccessKey`, `CreateUser`, `CreateLoginProfile` |
| Who changed permissions | `Attach*Policy`, `Put*Policy`, `AddUserToGroup`, `CreatePolicyVersion` |
| Who removed MFA | `DeactivateMFADevice`, `DeleteVirtualMFADevice` |
| Who exposed a bucket | `PutBucketPublicAccessBlock`, `DeletePublicAccessBlock`, `PutBucketPolicy`, `PutBucketAcl` |
| Who read a file | `GetObject` (data events) |
| Who opened a port | `AuthorizeSecurityGroupIngress`, `ModifySecurityGroupRules` |
| Who launched a VM | `RunInstances` |
| Who exposed a database | `CreateDBInstance`, `ModifyDBInstance` |
| Who ran commands on EC2 | `SendCommand`, `StartSession` |
| Who changed a Lambda | `UpdateFunctionCode*`, `UpdateFunctionConfiguration*`, `AddPermission*` |
| Who read secrets | `GetSecretValue`, `GetParameter` |
| Who disabled logging | `StopLogging`, `DeleteTrail`, `UpdateTrail`, `PutEventSelectors`, `DeleteDetector`, `DeleteFlowLogs` |
| Who shared a snapshot | `ModifySnapshotAttribute`, `ModifyDBSnapshotAttribute` |

## 4. Splunk Patterns

~~~spl
``` all changes by one identity ```
index=aws userIdentity.arn="*john.doe*" readOnly=false
| table _time eventSource eventName sourceIPAddress userAgent errorCode
~~~

~~~spl
``` first-seen API calls per user (rare = interesting) ```
index=aws | stats count earliest(_time) as first by userIdentity.arn eventName
| where count < 3
~~~

~~~spl
``` failed calls burst = permission testing ```
index=aws errorCode=AccessDenied OR errorCode=*UnauthorizedOperation
| stats count dc(eventName) as apis by userIdentity.arn sourceIPAddress
| sort - count
~~~

~~~spl
``` actions in unusual regions ```
index=aws readOnly=false | stats count by awsRegion | sort count
~~~

These are generic patterns of my own — adjust index and field names to your environment.

## 5. Self-Quiz (my own questions — answers in the theory notes)

1. What are the five NIST cloud characteristics, and which one enables Denial of Wallet?
2. In SaaS, which layers are still your responsibility?
3. Why is there no `ConsoleLogin` event when an access key is used?
4. How do you tell a console action from an access key action in CloudTrail? Name three fields.
5. A CloudTrail event shows `assumed-role/SuperAdmin/MyCustomSession`. How do you find the real user?
6. What is the difference between a role's trust policy and its permissions policy?
7. Explain policy evaluation: what wins between an explicit Deny and an Allow?
8. Why is IMDSv1 dangerous, and what does IMDSv2 change?
9. List all conditions needed for an EC2 instance to be truly reachable from the internet.
10. Security group vs NACL: which is stateful? Which supports Deny rules?
11. Which S3 actions are invisible unless data events are enabled?
12. Name four events that indicate someone is blinding your logging.
13. Why does `ps` show different PIDs inside and outside a container?
14. How do you identify which container ran a suspicious process from a host process tree?
15. Why can't you install an EDR on Fargate, and what's the alternative?
16. A developer only has Lambda permissions. How could they still launch EC2 instances?
17. Which Lambda action isn't logged in CloudTrail by default?
18. Name three ways an attacker can exfiltrate data from AWS without downloading S3 objects.

## 6. Theory Index

1. [Cloud Computing Fundamentals](Cloud%20Computing%20Fundamentals.md)
2. [AWS Core Concepts](AWS%20Core%20Concepts.md)
3. [IAM Theory](IAM%20Theory.md)
4. [AWS Networking Theory](AWS%20Networking%20Theory.md)
5. [AWS Logging Theory](AWS%20Logging%20Theory.md)
6. [Containers and Serverless Theory](Containers%20and%20Serverless%20Theory.md)
7. [Cloud Attack Lifecycle](Cloud%20Attack%20Lifecycle.md)
8. Cloud SOC Revision Sheet (this page)
