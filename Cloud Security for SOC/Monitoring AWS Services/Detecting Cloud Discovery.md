# Detecting Cloud Discovery

## Cloud Discovery Intro

The previous tasks covered two tactics found in every completed intrusion: **Initial Access** (an exposed EC2 instance) and **Impact** (a data leak from an unprotected database). In more complex or targeted attacks, though, impact isn't always possible right away because of limited permissions or strong controls. In those cases attackers first perform **Discovery** to map the environment and find the best way forward.

## Initial Discovery

Just like Windows or Linux breaches, targeted AWS attacks usually start with a "whoami". If the attacker uses the AWS Management Console, this is hard to spot, because the console fires most discovery requests automatically and they blend in with normal use. CLI/SDK attacks, on the other hand, leave much clearer traces. These commands typically follow initial access:

```text
// GetCallerIdentity: the AWS version of "whoami"
attacker@kali:~$ aws iam get-caller-identity
{
    "UserId": "AIDAVZZK4G6EVLTNRWXXX",
    "Account": "398985017225",
    "Arn": "arn:aws:iam::398985017225:user/john.doe"
}
// ListAttachedUserPolicies: checking your own permissions
attacker@kali:~$ aws iam list-attached-user-policies --user-name john.doe
[{
    "PolicyName": "AdministratorAccess",
    "PolicyArn": "arn:aws:iam::aws:policy/AdministratorAccess"
}]
// GetAccountSummary: listing account statistics
attacker@kali:~$ aws iam get-account-summary
{
    "Policies": 12,
    "Users": 16,
    "Providers": 1,
    "AccountMFAEnabled": 4,
    "AccountAccessKeysPresent": 1,
    "AccountPasswordPresent": 1,
    [...]
}
```

Once the attacker knows who they are (`GetUser`, `GetCallerIdentity`), what they can do (`List*UserPolicies`, `ListGroupsForUser`) and some basic account context (`GetAccount*`), they often move on to deeper IAM or service discovery. Sometimes attackers skip this early step entirely, especially if they already know the victim and their privileges.

## Broad Discovery

Opportunistic attackers may scan the whole AWS account for attack paths: listing S3 buckets (`ListBuckets`), EC2 instances (`DescribeInstances`), Lambda functions (`ListFunctions*`) or privileged IAM users (`ListUsers`). One way to catch this is to alert on a **spike in distinct API calls across several services from one account**. The rule below is a starting point for detecting discovery from the AWS CLI or SDK:

![Discovery detection query](Images/splunk-discovery-rule.png)

*Course screenshot: a Splunk search that counts distinct API calls and services per user and access key in 10-minute windows, highlighting bursts of cross-service enumeration from the CLI or SDK.*

## Deeper Discovery

When an attacker finds something interesting, they often dig deeper. For instance, after spotting an interesting user with `ListUsers`, they may pull more details with `GetUser` and `ListAccessKeys` for that user. In large environments they may also use filters to speed things up — for example, searching EC2 instance names for terms like "secret" or "vault" to find the most valuable targets. In CloudTrail this appears in `requestParameters`:

```json
// Three detection opportunities in one event
{
  "userIdentity": { "userName": "john.doe" },
  "eventTime": "2025-12-31T10:30:45Z",
  "eventSource": "ec2.amazonaws.com",
  "eventName": "DescribeInstances",
  "awsRegion": "us-east-1",
  "sourceIPAddress": "167.99.40.20",                              // #1 a known-malicious IP
  "userAgent": "aws-cli/1.22.34 Linux/5.15.0-kali3-amd64 [...]",  // #2 a Kali Linux user agent
  "requestParameters": {
    "instancesSet": {},
    "filterSet": {
      "items": [                                                  // #3 suspicious search terms
        {
          "name": "tag:Name",
          "valueSet": { "items": [{ "value": "*vault*" }, { "value": "*secret*" }] }
  [...]
}
```

Review theory: [AWS Networking Theory](../Theory/AWS%20Networking%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
