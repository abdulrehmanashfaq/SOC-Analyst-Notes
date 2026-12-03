# AWS Logging Theory

Which log answers which question, and how CloudTrail works under the hood.

## 1. Log Source Map

| Question | Log source | Enabled by default? |
| --- | --- | --- |
| Who changed / managed what? | **CloudTrail management events** | Yes (90-day Event history only) |
| Who read / wrote which S3 object? Who invoked a Lambda? | **CloudTrail data events** | **No** — enable on a trail (extra cost) |
| Unusual API volume? | **CloudTrail Insights** | No |
| What web requests hit my site? | **CloudFront / ALB access logs**, **WAF logs** | No |
| What network traffic happened? | **VPC Flow Logs** | No |
| What DNS was queried? | **Route 53 Resolver query logs** | No |
| What happened inside the database? | **RDS audit / CloudWatch Logs** | No |
| Who accessed the bucket (alternative)? | **S3 server access logs** | No |
| What does a resource's config look like over time? | **AWS Config** | No |
| What is happening on the VM? | **auditd / Sysmon / EDR / Falco** (your agents) | No |
| Is anything malicious right now? | **GuardDuty findings** | No (paid) |
| App / Lambda output | **CloudWatch Logs** | Lambda: yes |

**Lesson:** apart from CloudTrail's 90-day history, almost nothing is logged until you turn it on. Ask "is this log even enabled?" before concluding "nothing happened".

## 2. CloudTrail Concepts

| Term | Meaning |
| --- | --- |
| **Event history** | Free, built-in, last **90 days** of management events, view/search in console only |
| **Trail** | A configuration that delivers events continuously to an **S3 bucket** (and optionally CloudWatch Logs) for long retention |
| **Multi-region trail** | Captures all regions — always use it, attackers love unused regions |
| **Organization trail** | One trail covering every account in AWS Organizations |
| **Management events** | Control plane: `RunInstances`, `CreateUser`, `PutBucketPolicy`, `ConsoleLogin` |
| **Data events** | Data plane, high volume: S3 `GetObject`/`PutObject`, Lambda `Invoke`, DynamoDB items |
| **Insights events** | Detects unusual spikes in API call rates or errors |
| **Log file integrity validation** | Digest files prove logs weren't modified or deleted |
| **Delivery delay** | Events usually arrive within ~5 minutes (can be longer) — not truly real-time |

Pipeline into a SIEM:

```text
API call → CloudTrail → S3 bucket (gzip JSON files) → SQS notification → SIEM pulls → index
```

## 3. Anatomy of a CloudTrail Record

```json
{
  "eventVersion": "1.09",
  "eventTime": "2025-12-12T15:19:57Z",          // always UTC
  "eventSource": "ec2.amazonaws.com",            // which service
  "eventName": "AuthorizeSecurityGroupIngress",  // which API
  "awsRegion": "us-east-1",                      // where
  "sourceIPAddress": "34.77.14.56",              // from where (or "ec2.amazonaws.com" if AWS itself)
  "userAgent": "aws-cli/2.15.0 Python/3.11 ...", // which client
  "userIdentity": {                              // WHO
    "type": "IAMUser",
    "arn": "arn:aws:iam::398985017225:user/jeff",
    "accountId": "398985017225",
    "accessKeyId": "AKIA...",
    "userName": "jeff",
    "sessionContext": {                          // only for temporary creds (console, roles)
      "attributes": { "creationDate": "...", "mfaAuthenticated": "true" },
      "sessionIssuer": { "type": "Role", "arn": "arn:aws:iam::...:role/Admin" }
    }
  },
  "requestParameters": { ... },                  // WHAT was asked
  "responseElements": { ... },                   // WHAT AWS returned (IDs of created things)
  "errorCode": "AccessDenied",                   // only when it failed
  "errorMessage": "...",
  "readOnly": false,                             // write = interesting
  "eventType": "AwsApiCall",                     // or AwsConsoleSignIn, AwsServiceEvent
  "recipientAccountId": "398985017225",          // account where it happened
  "eventID": "b12d...",                          // unique ID
  "requestID": "..."
}
```

### The 5W Method for Any CloudTrail Event

| W | Field |
| --- | --- |
| **Who** | `userIdentity.arn`, `userIdentity.type`, `accessKeyId` |
| **What** | `eventSource` + `eventName` + `requestParameters` |
| **When** | `eventTime` (UTC!) |
| **Where from** | `sourceIPAddress`, `userAgent`, `awsRegion` |
| **Worked?** | `errorCode` absent = success; `responseElements` |

### Important `userIdentity.type` values

| Value | Meaning |
| --- | --- |
| `Root` | Root user — always investigate |
| `IAMUser` | Named IAM user |
| `AssumedRole` | Someone/something using a role — find the `AssumeRole` |
| `FederatedUser` | Via `GetFederationToken` |
| `AWSService` | AWS acting for you (e.g. autoscaling) |
| `AWSAccount` | Another account or anonymous access |

### User Agent Clues

| User agent contains | Likely client |
| --- | --- |
| `Mozilla/5.0`, `console.amazonaws.com` | Browser / AWS console |
| `aws-cli/` | AWS CLI (check OS part — `kali` is a red flag) |
| `Boto3/`, `Botocore/` | Python SDK (scripts, also many attacker tools) |
| `aws-sdk-java/`, `aws-sdk-go/`, `aws-sdk-js` | Applications |
| `Terraform/` | Infrastructure as code |
| `[S3Console/...]`, `AWS Internal` | AWS internal / console helpers |

User agents can be **faked** — they're a clue, not proof.

## 4. Defense Evasion — Attacks on Logging Itself

Attackers try to blind you. Alert on these with **high priority**:

| Event | Effect |
| --- | --- |
| `StopLogging` | CloudTrail trail stopped |
| `DeleteTrail` | Trail deleted |
| `UpdateTrail` | Trail redirected / changed (e.g. to attacker bucket, single region) |
| `PutEventSelectors` | Changes which events are logged (e.g. drops data/management events) |
| `DeleteFlowLogs` | VPC Flow Logs removed |
| `DeleteDetector`, `UpdateDetector`, `DisassociateFromMasterAccount` | GuardDuty disabled |
| `StopConfigurationRecorder`, `DeleteConfigurationRecorder` | AWS Config stopped |
| `PutBucketLifecycleConfiguration` / `DeleteObject` on the CloudTrail bucket | Logs deleted at the source |
| `DeleteLogGroup` / `DeleteLogStream` | CloudWatch logs deleted |

GuardDuty finding: `Stealth:IAMUser/CloudTrailLoggingDisabled`.

## 5. GuardDuty Theory

- **Inputs (foundational):** CloudTrail management events, VPC Flow Logs, Route 53 DNS logs — GuardDuty reads them directly; you don't have to enable those logs yourself.
- **Optional protections:** S3 data events, EKS audit logs, runtime monitoring (agent), RDS login activity, Lambda network activity, Malware Protection (EBS/S3 scan).
- **Finding name format:** `ThreatPurpose:ResourceTypeAffected/ThreatFamilyName.DetectionMechanism!Artifact`
  - e.g. `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`
- **Threat purposes:** Backdoor, Behavior, CryptoCurrency, Discovery, Exfiltration, Impact, InitialAccess, PenTest, Persistence, Policy, PrivilegeEscalation, Recon, Stealth, Trojan, UnauthorizedAccess.
- **Severity:** Low (1–3.9), Medium (4–6.9), High (7–8.9), Critical (9–10).
- Useful ones to remember: `PenTest:IAMUser/KaliLinux` (API calls from Kali), `Recon:IAMUser/MaliciousIPCaller`, `CryptoCurrency:EC2/BitcoinTool.B!DNS`, `Policy:IAMUser/RootCredentialUsage`.

Strength: easy, covers common threats. Weakness: little context, not tailored to you, misses advanced attacks — so a SOC still needs raw CloudTrail.

## 6. Log Retention and Timezones

- CloudTrail times are **UTC** — check your SIEM's display timezone.
- Cloud logs expire (90 days Event history, CloudWatch retention settings) → **forward to SIEM / long-term S3**.
- Investigations often need **months** of history (e.g. who created an SG a year ago).

Related notes: [CloudTrail - Covering the Control Plane](../AWS%20Security%20Logging/CloudTrail%20-%20Covering%20the%20Control%20Plane.md), [CloudTrail and GuardDuty](../AWS%20Security%20Logging/CloudTrail%20and%20GuardDuty.md) · Next theory: [Containers and Serverless Theory](Containers%20and%20Serverless%20Theory.md)
