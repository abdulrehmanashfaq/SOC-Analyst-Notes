# Cloud Attack Lifecycle

How a typical AWS intrusion unfolds, mapped to MITRE ATT&CK tactics, with the CloudTrail events that reveal each step. Use it as a mental checklist: when you find one stage, look for the stages before and after it.

## 1. The Big Picture

```text
 Initial Access → Discovery → Persistence → Privilege Escalation → Defense Evasion
       │                                                              │
       └──────► Credential Access → Lateral Movement → Collection/Exfiltration → Impact
```

Most real cloud breaches are short: **leaked key → discovery → exfiltrate or mine crypto**. Complex chains appear in targeted attacks.

## 2. Tactic-by-Tactic Reference

### Initial Access — getting in

| Technique | Evidence |
| --- | --- |
| Leaked / stolen access key (most common) | API calls with `AKIA…` from a new IP, new user agent, odd region |
| Phished console password | `ConsoleLogin` from unusual IP / no MFA |
| Exploited public workload (EC2, container, Lambda) | Workload logs (Falco/auditd), web logs, then role creds used |
| Stolen instance credentials (SSRF → IMDSv1) | `ASIA…` creds of an EC2 role used **outside AWS** |
| Compromised third-party / SaaS with access | Cross-account `AssumeRole` from a vendor account |

### Discovery — "where am I, what can I do?"

`GetCallerIdentity`, `GetAccountSummary`, `ListUsers`, `ListRoles`, `ListAttachedUserPolicies`, `GetAccountAuthorizationDetails`, `ListBuckets`, `DescribeInstances`, `DescribeDBInstances`, `ListFunctions*`, `DescribeRegions`, `ListSecrets`.

Signs: **burst of many different read APIs across many services**, lots of `AccessDenied` (permission testing), CLI/SDK user agent, Kali in user agent.

### Persistence — staying in

| Technique | Events |
| --- | --- |
| New access key | `CreateAccessKey` |
| New IAM user | `CreateUser`, `CreateLoginProfile`, `AttachUserPolicy` / `AddUserToGroup` |
| Password set for existing user | `CreateLoginProfile`, `UpdateLoginProfile` |
| Backdoored role trust | `UpdateAssumeRolePolicy`, `CreateRole` trusting external account |
| Backdoor Lambda | `CreateFunction*`, `UpdateFunctionCode*`, `AddPermission*` |
| SSH key on EC2 | `ImportKeyPair`, `SendSSHPublicKey` (EC2 Instance Connect) |
| New identity provider | `CreateSAMLProvider`, `CreateOpenIDConnectProvider` |

### Privilege Escalation — getting more power

| Technique | Events |
| --- | --- |
| Attach admin policy to self | `AttachUserPolicy`, `PutUserPolicy` |
| Add self to admin group | `AddUserToGroup` |
| Change a policy version | `CreatePolicyVersion` (with `SetAsDefault`) |
| Pass powerful role to a new resource | `PassRole` + `RunInstances` / `CreateFunction*` |
| Edit code of a powerful Lambda | `UpdateFunctionCode*` |
| Assume a more privileged role | `AssumeRole` |

### Defense Evasion — blinding the SOC

`StopLogging`, `DeleteTrail`, `UpdateTrail`, `PutEventSelectors`, `DeleteFlowLogs`, `DeleteDetector` (GuardDuty), `StopConfigurationRecorder`, deleting CloudWatch log groups, acting in **unused regions**, `DeactivateMFADevice`.

### Credential Access — stealing more secrets

| Target | Events / signs |
| --- | --- |
| Secrets Manager | `GetSecretValue`, `ListSecrets` |
| SSM Parameter Store | `GetParameter(s)` with `withDecryption=true` |
| EC2 user data (often has passwords) | `DescribeInstanceAttribute` (attribute `userData`) |
| Lambda environment variables | `GetFunction`, `GetFunctionConfiguration` |
| Instance metadata | IMDS requests on the host (not in CloudTrail) |
| Reset another user's password | `UpdateLoginProfile` |

### Lateral Movement

| Technique | Events |
| --- | --- |
| Into other accounts | `AssumeRole` cross-account (role chaining) |
| Into EC2 instances | `SendCommand`, `StartSession` (SSM), `SendSSHPublicKey` |
| Console from CLI creds | `GetFederationToken`, then console sign-in |

### Collection & Exfiltration

| Technique | Events |
| --- | --- |
| Mass S3 download | Many `GetObject` (needs data events!) |
| Make bucket public | `PutBucketPublicAccessBlock`, `PutBucketPolicy`, `PutBucketAcl` |
| Replicate bucket to attacker account | `PutBucketReplication` |
| Share disk snapshot with attacker | `CreateSnapshot` + `ModifySnapshotAttribute` (createVolumePermission add) |
| Share DB snapshot | `CreateDBSnapshot` + `ModifyDBSnapshotAttribute` |
| Make DB public | `ModifyDBInstance` (`publiclyAccessible=true`) |
| Share an AMI | `ModifyImageAttribute` |

### Impact

| Technique | Events |
| --- | --- |
| Crypto-mining | `RunInstances` (many, large/GPU types, odd regions), `CreateFunction*`, SSM `SendCommand` |
| Data destruction / extortion | `DeleteObject(s)`, `DeleteBucket`, ransom note `PutObject` |
| Ransomware via encryption | `PutObject` with customer-provided keys (SSE-C), `ScheduleKeyDeletion`, `DisableKey` (KMS) |
| Resource destruction | `TerminateInstances`, `DeleteDBInstance`, `DeleteDBCluster` |
| Phishing / spam from victim | SES `UpdateAccountSendingEnabled`, `CreateEmailIdentity`, `SendEmail` |
| Denial of Wallet | Request floods, autoscaling spikes, cost anomalies |

## 3. Triage Questions for Any Cloud Alert

1. **Who** acted? (`userIdentity.arn`, type, key ID) — human, service, or role? If role → find `AssumeRole`.
2. **How** did they authenticate? Console (`sessionContext`, browser) or key (`AKIA`, CLI/SDK)?
3. **From where?** IP reputation, ASN (cloud provider / VPN / Tor?), geolocation, region.
4. **Is it normal for them?** Same API, IP, user agent, time, region in the last 90 days?
5. **What happened before?** Login, key creation, role assumption, discovery burst.
6. **What happened after?** Persistence, privilege changes, data access, resource creation.
7. **What's the blast radius?** What permissions does the identity have? Which resources/accounts?
8. **Is logging intact?** Any trail, GuardDuty or flow log changes?

## 4. Containment Basics (what to recommend)

| Situation | Action |
| --- | --- |
| Leaked access key | **Deactivate** the key (`UpdateAccessKey Inactive`), then delete; review all its activity |
| Compromised IAM user | Disable console password, remove keys, attach a deny-all policy, rotate MFA |
| Compromised role sessions | Revoke active sessions (IAM "Revoke active sessions" adds a deny for tokens issued before now) |
| Compromised EC2 | Isolate with a restrictive SG, **snapshot disks** for forensics before terminating, detach the instance role |
| Public bucket / DB | Re-enable Block Public Access / disable public access, review access logs for what was taken |
| Attacker persistence | Hunt for every `Create*` the attacker made: users, keys, roles, functions, key pairs |

Related notes: [Detecting Cloud Discovery](../Monitoring%20AWS%20Services/Detecting%20Cloud%20Discovery.md), [Detecting IAM Changes](../Monitoring%20AWS%20Logins/Detecting%20IAM%20Changes.md) · Next theory: [Cloud SOC Revision Sheet](Cloud%20SOC%20Revision%20Sheet.md)
