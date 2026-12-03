# Covering AWS Control Plane

## Meet CloudTrail

CloudTrail is the first AWS service every SOC analyst needs to know. It records all control plane activity: console sign-ins, EC2 instance launches, S3 bucket access, changes to user privileges and network settings, and much more. Technically, CloudTrail logs every API call that you, or your browser on your behalf, sends to AWS servers. You can browse the logs under **CloudTrail → Event history**:

![CloudTrail event history](Images/cloudtrail-event-history.png)

*Course screenshot: Event history listing several `ConsoleLogin` events.*

CloudTrail events are on by default and free for the last 90 days. To keep them longer (which you should), the usual approach is to send them to an S3 bucket and have the SIEM pull them from that bucket on a schedule. Setting this up is a bit fiddly, so follow the Splunk documentation or your SIEM's own guide.

| AWS side | Splunk side |
| --- | --- |
| Create a trail that sends CloudTrail logs to an S3 bucket (trail name, multi-region option, organization option, target bucket) | Add an S3 input that reads CloudTrail logs from that bucket (input name, AWS account, IAM role, region, bucket) |

## Log Format

The sample CloudTrail logs are loaded into the Splunk `aws` index, so you can explore their structure there. Focus on the example and key fields below. A reminder on AWS vocabulary: an **account** and a **user** are different things. An account is a whole cloud tenant, while a user is one identity inside it — for example, user `john.doe` inside account `398985017225`.

```json
// CloudTrail ConsoleLogin event for a user sign-in (simplified)
{
  "eventID": "b12da7f9-36a9-4ac1-9cb6-7d3b4874d2a7",
  "eventTime": "2025-12-10T17:54:44Z",
  "eventSource": "signin.amazonaws.com",
  "eventName": "ConsoleLogin",
  "awsRegion": "us-east-1",
  "sourceIPAddress": "72.44.21.87",
  "userAgent": "Mozilla/5.0 [...]",
  "requestParameters": null,
  "responseElements": { "ConsoleLogin": "Success" },
  "readOnly": false,
  "recipientAccountId": "398985017225",
  "userIdentity": {
    "type": "IAMUser",
    "arn": "arn:aws:iam::398985017225:user/john.doe",
    "accountId": "398985017225",
    "userName": "john.doe"
  }
}
```

## Key CloudTrail Fields

- **eventSource:** the AWS service that was called — comparable to a Windows event channel such as Security
- **eventName:** the name of the API call, for example `ConsoleLogin`, `RunInstances` or `CreateBucket`
- **recipientAccountId:** the AWS account the call was aimed at — where the activity actually happened
- **sourceIPAddress:** where the call came from; handy for spotting unusual locations or known-bad IPs
- **requestParameters:** details specific to the event; for `CreateBucket` it holds the new bucket's name
- **userIdentity.\*:** who made the call; the `arn` subfield is a globally unique identity
- **readOnly:** whether the call only reads (e.g. `GetObject`) or changes something (e.g. `PutObject`, `ConsoleLogin`)

Review theory: [AWS Core Concepts](../Theory/AWS%20Core%20Concepts.md) · [AWS Logging Theory](../Theory/AWS%20Logging%20Theory.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
