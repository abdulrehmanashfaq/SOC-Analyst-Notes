# Detecting IAM Role Abuse

## IAM Roles for Services

The main purpose of IAM roles is to let AWS services work with each other. Going back to the Task 2 example: a Python script on your EC2 instance needs to process user avatars in an S3 bucket. You attach the `UserAvatarsProcessor` role to the instance, and the instance then assumes the role automatically whenever it needs it. In CloudTrail, the EC2 instance's actions look like this:

```json
// Simplified GetObject request made through the UserAvatarsProcessor role
{
  "eventTime": "2025-12-29T20:28:48Z",
  "eventSource": "s3.amazonaws.com",
  "eventName": "GetObject",
  "sourceIPAddress": "98.93.221.113",                       // the EC2 instance's public IP
  "userAgent": "Boto3/1.34.46 md/Botocore#1.34.46[...]",    // Boto3 = AWS client for Python
  "userIdentity": {
    "type": "AssumedRole",                                  // always "AssumedRole" for roles
    "principalId": "AROAVZZK4G6ERIIVB7K4M:i-123456789",
    "arn": "arn:aws:sts::398985017225:assumed-role/UserAvatarsProcessor/i-123456789",
    "accountId": "398985017225",
    "accessKeyId": "ASIAVZZK4G6E7I2DBMBB",                  // always begins with "ASIA"
    "sessionContext": { [...] }
  }
}
```

Look at the last part of the ARN, `i-123456789`. This is the **role session name**, and what it means depends on who assumed the role. By default AWS uses the instance ID for EC2 and the user name for IAM users. But the session name can be customised — for example to `MyCustomSession` — and then you can't tell who assumed the role without more digging. Some ARN examples:

```text
arn:aws:sts::[account-id]:assumed-role/[role-name]/[session-name]
arn:aws:sts::398985017225:assumed-role/UserAvatarsProcessor/i-123456789  // probably an EC2 instance ID
arn:aws:sts::398985017225:assumed-role/US-ITSupportRole/john.doe         // probably an IAM user name
arn:aws:sts::398985017225:assumed-role/SuperAdmin/MyCustomSession        // needs investigation
```

## AssumeRole Event

To repeat: IAM roles can't act by themselves. During triage you always have to point to a real **patient zero** — the user or service that assumed the role: an IT admin, an EC2 instance, a Lambda function, or even AWS itself. Often you can identify the actor from the session name at the end of the ARN, but that fails when a custom session name is used. Luckily, CloudTrail records an **`AssumeRole`** event:

```json
// john.doe assumes the SuperAdmin role
{
  "eventTime": "2025-12-29T22:08:01Z",
  "eventSource": "sts.amazonaws.com",
  "eventName": "AssumeRole",
  "sourceIPAddress": "77.23.56.75",
  "userAgent": "aws-cli/2.31.39 [...]",
  "requestParameters": {
    "roleArn": "arn:aws:iam::398985017225:role/SuperAdmin",
    "roleSessionName": "MyCustomSession"
  },
  "userIdentity": {
    "type": "IAMUser",
    "principalId": "AIDAVZZK4G6E5AAVXXXXX",
    "arn": "arn:aws:iam::398985017225:user/john.doe",
    "accountId": "398985017225",
    "accessKeyId": "AKIAVZZK4G6EXJOXXXXX",
    "userName": "john.doe"
  }
}
```

If the user above assumes the role with the session name `MyCustomSession`, every later action is logged as coming from the role, with no mention of the original user. So whenever you need to know who really assumed a role, trace back to the earlier `AssumeRole` event. The Splunk practice logs show this behaviour, and you can test it yourself with the AWS CLI.

## IAM Role Abuse

Attackers can abuse IAM roles too. Imagine your EC2 instance is compromised (say, through an SSH brute force) and the attacker takes full control. If the instance has a role with S3 permissions, the attacker effectively **inherits those permissions** and can reach the S3 bucket. This is exactly how Capital One exposed 100 million credit card records — so don't underestimate IAM roles. Monitoring tips:

- Detect a sudden change in user agent, just like with access keys
- Hunt for first-seen API calls, especially ones linked to data exfiltration
- Protect the workloads, such as EC2 instances, that carry IAM roles

## Cross-Account Access

Roles are also used for cross-account access, which makes for interesting investigations. Picture this: Sarah from IT signs in and assumes the `it-support` role in the US account, then switches to the `eu-helpdesk` role in the EU account, then assumes `rds-read` to debug a database problem. This is called **role chaining**, and it's common in large companies with complex environments. To "unchain" the activity, go through the `AssumeRole` events one at a time until you reach the real user or service behind it.

![Role chaining](Images/role-chaining.svg)

*Course diagram: Sarah assumes `it-support` at 10:30, which assumes `eu-helpdesk` at 10:45, then `rds-read` at 11:00, leading to an RDS login alert at 11:05; the analyst traces each assumption back to the original actor.*

Review theory: [IAM Theory](../Theory/IAM%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
