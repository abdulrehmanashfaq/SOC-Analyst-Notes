# S3 Attacks and Defenses

## Introduction

AWS has more than 200 managed services, so knowing every attack path — let alone defending against all of them — is hard. The good news is that roughly **80% of attacks on AWS services can be caught with about 20% of the SOC's effort**. This topic focuses on the most common and damaging attacks on AWS services and how to detect them with CloudTrail and other cloud logs.

**Learning objectives**
- Learn the risks of exposed S3 and RDS, and practise the defences
- Understand how to detect insecure EC2 security groups
- Learn about the emerging Denial of Wallet attacks on AWS
- Practise in Splunk with CloudTrail and GuardDuty data

**Prerequisites:** AWS Security Logging, Splunk: The Basics; ideally the Introduction to AWS module and the SOC Level 1 path.

## Attacks on S3

**Amazon Simple Storage Service (S3)** is one of the most widely used cloud storage services. TryHackMe stores room images there, DevOps teams keep config files and backups there, and SOC teams park cloud logs there before forwarding them to a SIEM. Many companies use S3, but not all of them grasp how important strict access control is. A single misconfiguration can expose sensitive buckets to the public and cause a major leak. For example:

- **WebWork incident:** from June 2024 to January 2025, WebWork left an internal S3 bucket open to the internet. It held over 13 million records, including employee activity logs and customers' desktop screenshots.
- **WorkComposer breach:** in a similar case, attackers reached an unsecured public bucket run by WorkComposer, exposing — and presumably stealing — over 21 million sensitive desktop capture images.
- **Pegasus Airlines case:** in 2022, researchers found 23 million files (6.5 TB) in a public bucket, including flight records, crew PII, proprietary source code and other documents. It stayed exposed for at least a month.

## Early Detection

New buckets are **private by default**, so the best way to prevent these incidents is to catch the moment a bucket becomes public. Making a bucket public takes two steps: turn off the **"S3 Block Public Access"** protection (`PutBucketPublicAccessBlock`), then apply a suitable bucket ACL (`PutBucketAcl`) or bucket policy (`PutBucketPolicy`). ACLs are considered legacy, so the focus here is on bucket policies. To allow public reads on the `user-avatars-thm` bucket, you would set these in its Permissions tab:

| "S3 Block Public Access" setting | Bucket policy |
| --- | --- |
| ![Block public access disabled](Images/s3-block-public-access.png) | ![Public bucket policy](Images/s3-public-bucket-policy.png) |

Not every bucket policy grants public, anonymous access. When hunting for public buckets, start by filtering `PutBucketPolicy` events for statements with **`Effect: "Allow"`** and **`Principal: "*"`**, then read the policy carefully: it may contain extra `Deny` statements or conditions that limit exposure. For example, the event below allows outside access to `thm-internal-backups`. It looks risky at first, but an IP-based condition makes it acceptable:

```json
// Key fields of the PutBucketPolicy event
{
  "eventTime": "2025-12-31T17:55:15Z",
  "eventSource": "s3.amazonaws.com",
  "eventName": "PutBucketPolicy",
  "userIdentity": { "userName": "alex.morgan" },
  "requestParameters": {
    "bucketName": "thm-internal-backups",
    "bucketPolicy": {                                    // the policy being applied starts here
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "AllowAccessOnlyFromTorontoOffice",     // Sid is optional but often helpful
          "Effect": "Allow",                             // could also be Deny
          "Principal": "*",                              // public, anonymous access
          "Action": "s3:GetObject",                      // public read only, not list or write
          "Resource": "arn:aws:s3:::thm-internal-backups/*",
          "Condition": {                                 // always check the Condition, if there is one
            "IpAddress": {                               // access only from this IP
              "aws:SourceIp": [ "67.55.61.83/32" ]
            }
  [...]
}
```

Keep in mind that public read (`GetObject`, `HeadObject`, sometimes `ListObjects`) is often genuinely needed to host user avatars, static websites or media files. You can usually work out a bucket's purpose from its name and tags, and by checking its content in a browser at `https://BUCKET.s3.amazonaws.com/FILE`. If you're still unsure how to classify the alert, ask IT or the bucket owner.

## Late Detection

If your rules missed the exposure, your next chance is to alert on **external object access**. Botnets regularly scan for open buckets and will find yours sooner or later. Every attempt creates a `HeadObject` or `GetObject` event from an **anonymous** user and an external, often malicious IP. And if the policy doesn't allow listing, attackers have to **brute-force file names**, producing lots of "Access Denied" records:

![S3 brute force in Splunk](Images/splunk-s3-bruteforce.png)

*Course screenshot: a spike of failed `GetObject` requests shows S3 object brute forcing.*

## GuardDuty Usage

Amazon GuardDuty can also monitor S3. In practice it's hard to write rules that correctly account for every policy condition when hunting for exposed buckets, while GuardDuty handles this very well thanks to its automated reasoning. For example, it can raise these findings:

- `Policy:S3/BucketBlockPublicAccessDisabled` — "S3 Block Public Access" was turned off
- `Policy:S3/BucketAnonymousAccessGranted` — the bucket was made public via an ACL or bucket policy
- `Impact:S3/MaliciousIPCaller` — a known-malicious IP accessed an exposed bucket

Review theory: [AWS Networking Theory](../Theory/AWS%20Networking%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
