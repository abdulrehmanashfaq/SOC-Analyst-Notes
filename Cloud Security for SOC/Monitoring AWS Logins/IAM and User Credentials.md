# IAM and User Credentials

## Introduction

Watching the control plane is the first step to securing a cloud environment, and inside the control plane, **authentication** comes first: who signs in to AWS, from where, and with which credentials. This topic covers the most common attacks on AWS identities and the defences against them.

**Learning objectives**
- Understand IAM, access keys, roles and policies
- See how CloudTrail records the different ways of signing in to AWS
- Look at real cloud breaches and how they could have been avoided
- Practise in a set of mini-challenges

**Prerequisites:** AWS Security Logging, Splunk: The Basics; ideally the Introduction to AWS module and the SOC Level 1 path.

## IAM and AWS Credentials

**AWS Identity and Access Management (IAM)** is a service — really a core part of AWS — for creating cloud users, defining policies and permissions, controlling access to AWS resources and more. This task looks at three ways to authenticate to AWS with IAM credentials. First, the key building blocks:

- **IAM User:** a person or application that needs AWS access — like an Active Directory user
- **IAM Group:** a set of IAM users, e.g. "EU DevOps Team" or "IT Support Contractors"
- **IAM Role:** an AWS identity that users or AWS services can *assume* (more on this below)
- **IAM Policy:** a JSON document that defines the permissions given to users, groups or roles

## AWS Management Console

How do you safely reach AWS from a browser? First, you avoid using the root user every day, so you create a new IAM user (e.g. `steven.carter`). Next, you attach an IAM policy to that user (e.g. `AdministratorAccess`). Finally, you go to the AWS sign-in page and enter the account ID, username, password and — ideally — MFA. After signing in you land in the **Management Console**, where you can launch VMs and manage the account.

![Root vs IAM user sign-in](Images/root-vs-iam-login.svg)

*Course diagram: the root user signs in with an email address; IAM users sign in with IAM credentials. Every sign-in type supports MFA.*

## IAM Access Keys

To use AWS from code (Python SDK) or from a terminal (CLI), you need **AWS access keys**. Each user can have up to two, and a key carries the same permissions the user has in the Management Console. A key has two parts: an **access key ID**, which is fine to share, and a **secret access key**, which must stay private.

```text
admin@it-srv:~$ aws configure                           # set up the access key
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
admin@it-srv:~$ aws s3 ls                               # list every S3 bucket
2025-12-09 20:30:30 aws-cloudtrail-logs
2024-11-24 17:41:10 thm-db-backups
admin@it-srv:~$ aws s3 ls thm-db-backups --recursive    # look inside one bucket
2024-11-25 22:26:37             0   prod/
2025-12-17 01:07:14        790984   prod/backup.meta
2025-12-17 02:08:56   12089789743   prod/backup.tar.gz
```

## IAM Roles and Policies

Suppose a few EC2 instances resize images uploaded to the `user-avatars` S3 bucket. Would you create a service user, give it the right permissions, generate a long-lived access key and hardcode it into your application on EC2? No — that's tedious and insecure. Instead, you create a role called `UserAvatarsProcessor`, define its policy and attach it to the EC2 instances. No passwords or keys needed.

![IAM role creation](Images/iam-role-creation.svg)

*Course diagram: creating a role — choose trusted entities (the trust policy: who may assume it), add permissions (what it may do), then create it so it can be assumed when needed.*

AWS services use roles constantly to act on your behalf, to enable SSO and cross-account access, and in many other common situations. With roles you don't manage credentials yourself; everything is governed by policies and trust policies. Behind the scenes, whenever a role is assumed, AWS issues short-lived **STS credentials**. STS tokens can still be stolen (say, from a compromised workload), but that's much harder than stealing a long-lived access key. The main benefits of roles:

| # | Benefit |
| --- | --- |
| 1 | STS tokens are temporary, lasting a few hours, unlike permanent passwords and access keys |
| 2 | Roles and STS tokens aren't stored in files by design, so they're less likely to leak (e.g. via GitHub) |
| 3 | Roles can be limited to specific IPs, resources or identities, allowing fine-grained access control |

## Other Sign-In Methods

There are also more advanced ways to sign in, such as Google Workspace SSO, Active Directory, Amazon Cognito and IAM Identity Center. Each brings its own risks and needs its own detections, but at a high level they all rely on temporary STS credentials and the same role-assumption mechanism described above.

Review theory: [IAM Theory](../Theory/IAM%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
