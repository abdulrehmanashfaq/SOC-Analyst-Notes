# CloudTrail and GuardDuty

## CloudTrail Usage

With CloudTrail in your SIEM, you can start monitoring the control plane. This matters because IT may accidentally expose internal resources, hand out too many permissions, or become the victim of an attack — and since CloudTrail records every API call, it lets you see all of these. For example, say SSH on one of your Linux VMs is suddenly open to the internet and you need to know who changed the firewall. Just search CloudTrail for `ModifySecurityGroupRules` and look at the matching record. In the SIEM it looks like this:

```json
// Insecure security group change (simplified)
{
  "eventTime": "2025-12-12T15:19:57Z",
  "eventSource": "ec2.amazonaws.com",
  "eventName": "ModifySecurityGroupRules",       // a change to an AWS security group (the VM firewall)
  "awsRegion": "us-east-1",
  "sourceIPAddress": "34.77.14.56",
  "userAgent": "Mozilla/5.0 [...]",
  "requestParameters": {
    "ModifySecurityGroupRulesRequest": {
      "SecurityGroupRule": {
        "SecurityGroupRuleId": "sgr-0134d56a1ff2c9c74",
        "SecurityGroupRule": {                   // the actual new rule
          "CidrIpv4": "0.0.0.0/0",               // open to every address on the internet
          "FromPort": 22,                        // port range 22–22, i.e. only SSH
          "ToPort": 22,
          "IpProtocol": "tcp"
        }
      },
      "GroupId": "sg-023caa3bf78723abe"          // one security group can serve many VMs
    }
  },
  "readOnly": false,                             // a "write" call, so potentially risky
  "recipientAccountId": "398985017225",
  "userIdentity": {
    "type": "IAMUser",
    "arn": "arn:aws:iam::398985017225:user/jeff.harrison",
    "userName": "jeff.harrison"                  // this is who exposed SSH
  }
}
```

## Control Plane Threats

CloudTrail logs let you build hundreds of control plane detections. For ready-made examples, look at the Sigma rules and search for "AWS" in Elastic's detection rule repository. When writing your own rules or hunting, it's fine to Google or ask an LLM which event to look for — AWS has thousands of API actions and nobody remembers them all. Start with these key areas:

- Begin with **write events** (`readOnly=false`), since they often mean a high-risk change
- **IAM:** watch for changes to user privileges, IAM access keys and unusual AWS sign-ins
- **EC2:** alert on insecure changes to EC2 security groups, such as RDP opened to the world
- **S3:** alert whenever an S3 bucket becomes public, since this often happens by mistake

## Meet GuardDuty

GuardDuty is an AWS service that automatically analyses control plane, network, DNS and endpoint activity in your AWS environment and raises real-time alerts on suspicious behaviour. It's a paid service, but there's a 30-day trial, so you can simulate an attack and see the alerts under **GuardDuty → Findings**. GuardDuty suits companies that don't have a SOC: it works out of the box and ships with many built-in detection rules (called **finding types**) for the most common AWS threats, such as:

| GuardDuty finding type | Description |
| --- | --- |
| `Exfiltration:IAMUser/AnomalousBehavior` | The user made suspicious control plane calls, often seen during data theft |
| `Policy:S3/BucketAnonymousAccessGranted` | The S3 bucket was set to allow public, anonymous access from the internet |
| `UnauthorizedAccess:EC2/RDPBruteForce` | The EC2 instance is exposed to the internet and is being RDP brute-forced |
| `Impact:EC2/BitcoinDomainRequest.Reputation` | The EC2 instance looked up a domain known for crypto-mining |

![GuardDuty findings](Images/guardduty-findings.png)

*Course screenshot: the Findings list, including root credential use, possible root compromise, and an EC2 instance talking to a Bitcoin-related IP, with severities from Low to Critical.*

```json
// The third alert from the screenshot (simplified)
{
  "AccountId": "398985017225",
  "CreatedAt": "2025-12-12T16:57:03.190Z",
  "Id": "c4cd89bf4deb284b5d317d22180ac495",
  "Resource": {                                 // details of the affected resource, if any
    "InstanceDetails": {
      "ImageId": "ami-0ecb62995f68bb549",
      "InstanceId": "i-04fa0268276e1f763",
      "InstanceType": "t3.micro",
      "LaunchTime": "2025-12-12T15:17:18.000Z"
    },
    "ResourceType": "Instance"
  },
  "Service": {                                  // details specific to this finding
    "Action": {
      "ActionType": "NETWORK_CONNECTION",
      "NetworkConnectionAction": {
        "RemoteIpDetails": { "IpAddressV4": "45.32.185.122" },
        "RemotePortDetails": { "Port": 3333 }
      }
    },
    "FeatureName": "VpcFlowLogs",               // the log source that caught it
    "ResourceRole": "TARGET",
    "ServiceName": "guardduty"
  },
  "Severity": 8,                                // severity from 1 to 10
  "Title": "The EC2 instance is [...]",         // the title shown in the console
  "Type": "CryptoCurrency:EC2/BitcoinTool.B",   // the detection rule (finding type) ID
  "UpdatedAt": "2025-12-12T16:57:03.190Z"
}
```

## GuardDuty and SOC

GuardDuty is probably the best monitoring option for companies without a strong security team: it's simple to use, catches a wide range of common threats, and IT can use it well without deep knowledge. A mature SOC, however, still needs to collect and watch raw logs such as CloudTrail, because:

- GuardDuty alerts often don't carry enough context to fully scope and document an attack
- Its detection rules don't adjust to your company's own policies and risks
- It handles common threats well but is unlikely to catch advanced attacks
- It can't reliably tell you when AWS logging has been tampered with or switched off

Review theory: [AWS Core Concepts](../Theory/AWS%20Core%20Concepts.md) · [AWS Logging Theory](../Theory/AWS%20Logging%20Theory.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
