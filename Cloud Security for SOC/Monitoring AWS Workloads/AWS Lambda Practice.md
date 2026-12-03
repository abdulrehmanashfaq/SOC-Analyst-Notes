# AWS Lambda Practice

## Lambda for Persistence

Imagine an attacker who wants to leave a quiet backdoor in a breached AWS account for later. If the company already uses Lambda, they can create a new function — or tamper with an existing one — and hide functionality in it that opens a backdoor on demand. In the simplest version, the attacker:

1. Creates an innocent-looking function called `totally-legit-dont-touch` (`CreateFunction*`)
2. Gives its role `AdministratorAccess` permissions (`UpdateFunctionConfiguration*`)
3. Changes its code so that running it creates a new access key (`UpdateFunctionCode*`)
4. Makes the function public and reachable through a **Function URL** (`AddPermissions*`)
5. Opens the Function URL in a browser whenever they need a fresh access key

| Code of the backdoored function | The function generating an IAM access key |
| --- | --- |
| ![Backdoor code](Images/lambda-backdoor-code.png) | ![Function URL](Images/lambda-function-url.png) |

*Course screenshots: Python code inside the function that creates IAM access keys when triggered, and the Function URL configured as public with no authentication, usable from a browser.*

## Lambda for Privesc

Imagine a developer who looks after a `thm-deployer` Lambda function that deploys and configures lab EC2 instances on request. So the function can create and set up those instances, its execution role is given the `EC2FullAccess` and `SSMFullAccess` policies. Here's how an admin — or an attacker — would see the function's configuration from the AWS CLI:

```text
user@thm-vm:~$ aws lambda get-function-configuration --function-name thm-deployer
{
  "Role": "arn:aws:iam::123456789012:role/THMDeployerRole", ...
}
user@thm-vm:~$ aws iam list-attached-role-policies --role-name THMDeployerRole
[
  {"PolicyName": "EC2FullAccess" ...},
  {"PolicyName": "SSMFullAccess" ...}
]
```

Following best practice, the developer gets no privileges except `AWSLambda_FullAccess` to manage the function. The problem: if an attacker compromises this low-privileged developer account, they can change the **high-privileged** function's code to do something malicious — for example, start hundreds of EC2 instances and use SSM to install crypto-miners on them:

```text
attacker@kali:~$ aws lambda update-function-code \     // logged as UpdateFunctionCode* in CloudTrail
  --function-name thm-deployer \
  --zip-file fileb://malicious-code.zip                // this code launches EC2 instances

attacker@kali:~$ aws lambda invoke \                   // Invoke* is NOT logged by default (!)
  --function-name thm-deployer results.json
```

This is a clear case of **privilege escalation**. The developer's IAM user couldn't launch instances or use SSM directly, but the attacker gained those abilities through the Lambda function. It also shows how Lambda can cause **impact** by deploying an entire crypto-mining setup with one command. Lambda functions offer attackers a lot of potential, so stay alert!

## Conclusion

Different cloud workloads create their own monitoring challenges: EC2 Systems Manager needs dedicated rules to catch malicious commands, containers need specialised runtime visibility (such as Falco), and AWS Lambda can show up at any stage of an incident. Combined with control plane and managed service monitoring, this covers what you need to monitor an AWS environment.

**Note for other clouds:** Microsoft Azure, Google Cloud and other providers offer equivalent workload options, so your monitoring strategy should stay consistent across platforms. Tools like Falco run anywhere, and AWS Lambda corresponds to **Google Cloud Run** on GCP and **Azure Functions** on Microsoft Azure. If you focus on core technologies such as container security and serverless compute, you can switch clouds easily and build monitoring from scratch.

Review theory: [Containers and Serverless Theory](../Theory/Containers%20and%20Serverless%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
