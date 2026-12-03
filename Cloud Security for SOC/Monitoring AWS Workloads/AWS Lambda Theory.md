# AWS Lambda Theory

## Meet AWS Lambda

**AWS Lambda** is a serverless compute service that runs your code without you having to think about servers. You create **Lambda functions** — small pieces of code that run in response to events. AWS manages and scales the servers, and you pay only for the compute time used. Lambda has many uses and can sometimes replace EC2 or containers altogether. A few examples:

- Resize an uploaded image and save it into an S3 bucket (diagram below)
- Act as a web application's backend, or as "glue" between its components
- Isolate, disable or delete an AWS resource when GuardDuty raises a finding
- Create an EC2 lab instance after receiving a Slack or MS Teams webhook

![Lambda image workflow](Images/lambda-image-workflow.svg)

*Course diagram: a user uploads an image to S3, which triggers a Lambda function that processes it and stores the resized version in another bucket.*

## Lambda Security Controls

A Lambda function's security depends mainly on three things:

- **The function code** — Python, Node.js or any other runtime
- **The trust policy** — who can edit or trigger the function
- **The execution role** — what the function is allowed to do in AWS

Just as with EC2, if a Lambda function needs to use other AWS services such as S3, you grant it the permissions through its execution role:

![Lambda execution role](Images/lambda-execution-role.png)

*Course screenshot: Configuration → Permissions for the `img-processor` function, showing its execution role (`ImageProcessorRole`) and the S3 permissions granted through it.*

## Risks of AWS Lambda

Lambda is a fun service, because it turns up in DFIR reports across every MITRE tactic. Remember: a Lambda function is simply the code you write plus the execution role you give it. As with EC2, vulnerable code or an over-permissive role turns Lambda into an attack vector:

- **Initial Access:** vulnerable functions can be abused to leak AWS credentials such as tokens or access keys
- **Persistence:** attackers can create malicious functions that open a backdoor when certain conditions are met
- **Privilege Escalation:** if you can edit a function that uses the `AdministratorAccess` policy, you are effectively an admin too
- **Impact:** Lambda functions can automate malicious actions or even run crypto-mining malware

## Lambda and CloudTrail

To start monitoring Lambda, filter CloudTrail for `readOnly=false` events whose event source is `lambda.amazonaws.com`. Everything left is worth watching closely. For example, the event below shows the `img-processor` function's execution role being changed to `S3FullAccess`. If the role name doesn't reveal how powerful it is, hunt back to the `CreateRole` / `PutRolePolicy` events to check its real level of access.

```json
// Lambda event example: UpdateFunctionConfiguration*
{
  "userIdentity": { "userName": "john.doe" },
  "eventTime": "2026-01-16T18:10:15Z",
  "eventSource": "lambda.amazonaws.com",
  "eventName": "UpdateFunctionConfiguration20150331v2",      // note the naming format
  "sourceIPAddress": "34.76.10.98",
  "userAgent": "Mozilla/5.0 ...",
  "readOnly": false,
  "requestParameters": {
    "functionName": "img-processor",                         // the target function
    "role": "arn:aws:iam::398985017225:role/S3FullAccess",   // the execution role assigned
    ...
  },
  "responseElements": {
    "functionName": "img-processor",
    "functionArn": "arn:aws:lambda:us-east-1:398985017225:function:img-processor",
    "runtime": "python3.14",
    "role": "arn:aws:iam::398985017225:role/S3FullAccess",
    ...
  }
}
```

Overall, focus on these Lambda events:

| Event | Use case |
| --- | --- |
| `AddPermission*` | Changes the function's trust policy. Be especially careful when `principal=*`, which allows public, anonymous access to the function |
| `PublishLayerVersion*`, `UpdateFunctionCode*` | Point to a change in the function's code or dependencies, which could plant a backdoor or make the function do malicious things in AWS |
| `CreateFunction*`, `UpdateFunctionConfiguration*` | Check the function's execution role here. If it's overly permissive, such as `AdministratorAccess`, raise it with IT |

Review theory: [Containers and Serverless Theory](../Theory/Containers%20and%20Serverless%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
