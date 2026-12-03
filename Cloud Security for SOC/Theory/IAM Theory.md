# IAM Theory

IAM (Identity and Access Management) decides **who** can do **what** on **which** resource in AWS. In the cloud, identity is the perimeter — so this is the most important theory in the module.

## 1. Authentication vs Authorization

| | Question | AWS mechanism |
| --- | --- | --- |
| **Authentication (AuthN)** | Who are you? | Password + MFA, access key, STS token, SSO |
| **Authorization (AuthZ)** | What are you allowed to do? | IAM policies |

A successful login (AuthN) doesn't mean the actor can do everything — check the policies (AuthZ). A failed API call shows `errorCode: AccessDenied` in CloudTrail — a burst of those often means an attacker is **testing what a stolen key can do**.

## 2. Principals (Identities)

| Principal | What it is | Credentials | In CloudTrail `userIdentity.type` |
| --- | --- | --- | --- |
| **Root user** | Account owner | Email + password, (root keys — avoid!) | `Root` |
| **IAM user** | Person or app | Password and/or long-term access keys | `IAMUser` |
| **IAM role** | Identity that is *assumed* temporarily | Temporary STS credentials | `AssumedRole` |
| **Federated user** | Logged in via external IdP (Okta, Entra ID, Google) | STS via SAML/OIDC | `AssumedRole` / `FederatedUser` |
| **AWS service** | AWS acting on your behalf | Internal | `AWSService` |
| **Anonymous / other account** | Public access or another account | — | `AWSAccount` / anonymous |

**IAM group** is not a principal — it's just a way to attach policies to many users at once. You can't log in "as a group".

## 3. Credential Types

| Credential | Format | Lifetime | Typical leak path |
| --- | --- | --- | --- |
| Console password | Username + password (+ MFA) | Until changed | Phishing |
| Access key | `AKIA...` ID + 40-char secret | **Permanent** until deleted | Git repos, `.env` files, CI logs, infostealers |
| STS temporary credentials | `ASIA...` ID + secret + **session token** | 15 min – 12 h (typ. 1 h) | Stolen from a compromised EC2/Lambda (metadata service, env vars) |

## 4. Roles and STS in Depth

A role has **two** policies:

```text
┌──────────── IAM ROLE: UserAvatarsProcessor ────────────┐
│ TRUST POLICY       → WHO may assume me?                │
│   e.g. "Principal": {"Service": "ec2.amazonaws.com"}   │
│ PERMISSIONS POLICY → WHAT can I do once assumed?       │
│   e.g. s3:GetObject on arn:aws:s3:::user-avatars/*     │
└────────────────────────────────────────────────────────┘
```

Flow:

```text
Caller ──AssumeRole──► STS ──returns──► temporary creds (ASIA..., secret, token)
                                         │
                       calls AWS APIs as "assumed-role/RoleName/SessionName"
```

- The **session name** is set by the caller → can be faked or meaningless (`MyCustomSession`). Always find the matching **`AssumeRole`** event to see the real caller.
- **EC2 instance profile**: a role attached to an EC2 instance. The VM gets credentials from the **Instance Metadata Service (IMDS)** at `http://169.254.169.254`.
  - **IMDSv1** = simple GET request → vulnerable to **SSRF** (this is how the Capital One attacker stole role credentials).
  - **IMDSv2** = needs a session token first (PUT request) → blocks most SSRF. Recommend enforcing IMDSv2.
- **Lambda** gets its role credentials through **environment variables** — code injection can leak them.
- **Role chaining**: role A assumes role B assumes role C. Unchain backwards via `AssumeRole` events.

## 5. Policy Anatomy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadAvatars",                         // optional label
      "Effect": "Allow",                            // Allow or Deny
      "Principal": "*",                             // WHO (only in resource/trust policies)
      "Action": ["s3:GetObject"],                   // WHAT API actions — "service:Action"
      "Resource": "arn:aws:s3:::user-avatars/*",    // ON WHICH resources
      "Condition": {                                // WHEN / extra limits
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" },
        "Bool": { "aws:MultiFactorAuthPresent": "true" }
      }
    }
  ]
}
```

Red flags when reading policies:

| Pattern | Why dangerous |
| --- | --- |
| `"Action": "*"` + `"Resource": "*"` | Full admin |
| `"Principal": "*"` without a strong `Condition` | Public / anonymous access |
| `iam:*`, `iam:PassRole`, `iam:CreateAccessKey`, `iam:AttachUserPolicy` | Can be used to escalate privileges |
| `lambda:UpdateFunctionCode` on a function with a powerful role | Indirect privilege escalation |
| `sts:AssumeRole` on `*` | Can jump into any role that trusts it |
| Trust policy trusting an unknown external account | Backdoor access |

## 6. Policy Types

| Type | Attached to | Purpose |
| --- | --- | --- |
| **Identity-based** (managed or inline) | User, group, role | What this identity can do |
| **Resource-based** | Resource (S3 bucket, Lambda, KMS key, SQS) | Who can access this resource — includes `Principal` |
| **Trust policy** | Role | Who may assume the role |
| **Permissions boundary** | User / role | Maximum permissions it can ever get |
| **SCP** | Organization account / OU | Guardrail for the whole account |
| **Session policy** | Passed during `AssumeRole` | Further limits a session |

- **AWS managed policy** — written by AWS (e.g. `AdministratorAccess`, `ReadOnlyAccess`).
- **Customer managed policy** — written by you, reusable.
- **Inline policy** — embedded in one identity (`PutUserPolicy`, `PutRolePolicy`). Harder to audit → attackers like them.

## 7. How AWS Decides: Policy Evaluation Logic

```text
1. Start: everything is DENIED by default (implicit deny)
2. Is there an explicit DENY anywhere?      → YES → DENIED (deny always wins)
3. Do SCPs / boundaries allow it?           → NO  → DENIED
4. Is there an ALLOW in an identity or resource policy? → YES → ALLOWED
5. Otherwise                                → DENIED
```

Remember: **Explicit Deny > Allow > Implicit Deny**.

## 8. Best Practices (what "good" looks like)

- No daily use of root; MFA on root; **no root access keys**.
- MFA for every human user; prefer **SSO + roles** over IAM users.
- **Least privilege** — only the permissions needed.
- Prefer **roles (temporary creds)** over access keys; rotate keys if they must exist.
- Never hardcode keys; use Secrets Manager; scan repos for secrets.
- Enforce IMDSv2 on EC2.
- Review unused users, keys and roles regularly (IAM Access Analyzer, credential report).

## 9. Common IAM Attack Paths

| Technique | How | CloudTrail evidence |
| --- | --- | --- |
| Leaked access key | Key found in GitHub / `.env` | API calls with `AKIA...`, new IP / user agent |
| Console phishing | Fake AWS login page | `ConsoleLogin` from odd IP, then actions |
| Instance credential theft | SSRF to IMDSv1 / shell on EC2 | `ASIA...` role creds used from **outside** AWS IP ranges (GuardDuty: `InstanceCredentialExfiltration`) |
| Persistence via new key | `CreateAccessKey` for self or another user | `CreateAccessKey` |
| Persistence via new user | `CreateUser` + `CreateLoginProfile` + `AttachUserPolicy` | Those three in sequence |
| Backdoor role | `UpdateAssumeRolePolicy` to trust attacker's account | `UpdateAssumeRolePolicy` |
| Privilege escalation | `AttachUserPolicy AdministratorAccess` to self, `PassRole` to a powerful service, edit Lambda code | `Attach*Policy`, `Put*Policy`, `CreateFunction*`+`PassRole`, `UpdateFunctionCode*` |
| Weaken MFA | `DeactivateMFADevice` | `DeactivateMFADevice`, `DeleteVirtualMFADevice` |

Related notes: [IAM and User Credentials](../Monitoring%20AWS%20Logins/IAM%20and%20User%20Credentials.md), [Detecting IAM Role Abuse](../Monitoring%20AWS%20Logins/Detecting%20IAM%20Role%20Abuse.md) · Next theory: [AWS Networking Theory](AWS%20Networking%20Theory.md)
