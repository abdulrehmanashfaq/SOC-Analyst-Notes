# AWS Core Concepts

The basic AWS vocabulary you need before any log makes sense.

## 1. Global Infrastructure

| Term | Meaning | Example |
| --- | --- | --- |
| **Region** | A geographic area with its own isolated set of data centers | `us-east-1` (N. Virginia), `eu-west-1` (Ireland) |
| **Availability Zone (AZ)** | One or more data centers inside a region, isolated from the others | `us-east-1a`, `us-east-1b` |
| **Edge location** | Small sites close to users for CDN caching | CloudFront points of presence |

- Most resources live **in one region** (EC2, RDS, Lambda).
- Some services are **global** (IAM, CloudFront, Route 53). Their CloudTrail events usually show up in **`us-east-1`**.
- **SOC tip:** activity in a region your company never uses (e.g. EC2 launched in `ap-southeast-3`) is a classic crypto-mining sign — attackers hope nobody looks there.

## 2. Account, Root User, Organization

| Term | Meaning |
| --- | --- |
| **AWS account** | A container for resources and billing, identified by a **12-digit ID** (e.g. `398985017225`). Think "tenant" |
| **Root user** | The email address that created the account. Has **unlimited power**, can't be restricted by IAM policies. Use only for emergencies; protect with MFA; never create root access keys |
| **IAM user** | A named identity inside an account (e.g. `john.doe`) |
| **AWS Organizations** | Groups many accounts under one management account (e.g. prod, dev, security accounts) |
| **SCP** (Service Control Policy) | Organization-level guardrail that limits what accounts can do — even admins |

Big companies use **many accounts** (one per team/environment). That's why cross-account role assumption is so common.

## 3. Everything Is an API Call

```text
AWS Console (browser) ─┐
AWS CLI (terminal)     ├──► HTTPS API request ──► AWS service ──► logged by CloudTrail
SDK (Python Boto3...)  │      signed with credentials
Terraform / CI/CD      ┘
```

- The console is just a web UI calling the same APIs.
- Every API call is **signed** with credentials (password session, access key, or temporary STS token).
- CloudTrail records **who** called **which API**, **from where**, **with what parameters**, and **whether it worked**.

API naming pattern (useful for guessing event names):

| Prefix | Type | Risk |
| --- | --- | --- |
| `Get*`, `List*`, `Describe*` | Read / discovery | Low alone, high in bursts (recon) |
| `Create*`, `Put*`, `Run*`, `Attach*` | Create / change | Medium–high |
| `Update*`, `Modify*`, `Authorize*` | Change config | Medium–high |
| `Delete*`, `Terminate*`, `Stop*`, `Deactivate*` | Destroy / disable | High (impact, defense evasion) |

## 4. ARN — Amazon Resource Name

Every resource has a globally unique name:

```text
arn:partition:service:region:account-id:resource
arn:aws:iam::398985017225:user/john.doe            ← IAM is global, so region is empty
arn:aws:sts::398985017225:assumed-role/Admin/john  ← temporary role session
arn:aws:s3:::thm-backups/prod/backup.tar.gz        ← S3: no region, no account
arn:aws:ec2:us-east-1:398985017225:instance/i-0abc ← regional resource
arn:aws:lambda:us-east-1:398985017225:function:img-processor
```

`userIdentity.arn` in CloudTrail tells you exactly who acted — always copy it into your notes during an investigation.

## 5. Resource IDs You'll See in Logs

| Prefix | Resource |
| --- | --- |
| `i-` | EC2 instance |
| `sg-` | Security group |
| `sgr-` | Security group rule |
| `vpc-` | VPC |
| `subnet-` | Subnet |
| `eni-` | Network interface |
| `ami-` | Machine image (VM template) |
| `vol-` / `snap-` | EBS disk volume / snapshot |

## 6. Identity ID Prefixes

| Prefix | What it is |
| --- | --- |
| `AKIA` | **Long-term** access key (IAM user or root) |
| `ASIA` | **Temporary** STS access key (role session, console session) |
| `AIDA` | IAM user unique ID |
| `AROA` | IAM role unique ID |
| `AGPA` | IAM group unique ID |
| `ANPA` | Managed policy ID |

## 7. Key Services Cheat Sheet

| Category | Service | One-line description | Security note |
| --- | --- | --- | --- |
| Compute | **EC2** | Virtual machines | Needs patching and endpoint monitoring |
| Compute | **Lambda** | Run code functions on events (serverless) | Code + execution role = attack surface |
| Compute | **ECS / EKS / Fargate** | Containers / Kubernetes / serverless containers | Need container-aware monitoring |
| Storage | **S3** | Object storage in "buckets" | #1 data leak source when made public |
| Storage | **EBS** | Disks attached to EC2 | Snapshots can be shared out = exfiltration |
| Database | **RDS / Aurora** | Managed SQL databases | Public access switch + security group |
| Database | **DynamoDB** | Managed NoSQL | Resource policies |
| Network | **VPC** | Private network in AWS | Security groups, NACLs, routing |
| Network | **CloudFront** | CDN | Logs all web requests |
| Network | **Route 53** | DNS | DNS query logs |
| Identity | **IAM / STS** | Users, roles, policies / temporary credentials | Core of cloud security |
| Identity | **IAM Identity Center** | SSO for many accounts | Federated logins |
| Secrets | **Secrets Manager / SSM Parameter Store** | Store passwords and API keys | `GetSecretValue` = credential access |
| Keys | **KMS** | Encryption key management | `ScheduleKeyDeletion` can destroy data |
| Management | **Systems Manager (SSM)** | Run commands / shells on EC2 | Can be abused as C2 |
| Logging | **CloudTrail** | API audit log | The SOC's main source |
| Logging | **CloudWatch** | Metrics, logs, alarms | DevOps logs, Lambda logs |
| Security | **GuardDuty** | Managed threat detection | Out-of-the-box alerts |
| Security | **AWS Config** | Resource configuration history & rules | CSPM-like |
| Security | **Security Hub** | Aggregates security findings | Central dashboard |
| Email | **SES** | Email sending | Abused for phishing with stolen keys |

## 8. Tags

Tags are key/value labels on resources (e.g. `Owner=devops`, `Env=prod`). They help the SOC figure out **who owns** a resource and **how critical** it is — check them during triage.

Related notes: [What to Secure in AWS](../AWS%20Security%20Logging/What%20to%20Secure%20in%20AWS.md) · Next theory: [IAM Theory](IAM%20Theory.md)
