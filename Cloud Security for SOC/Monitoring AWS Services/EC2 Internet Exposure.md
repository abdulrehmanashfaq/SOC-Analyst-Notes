# EC2 Internet Exposure

**Amazon Elastic Compute Cloud (EC2)** is a powerful service for creating and managing VMs in the cloud. You normally reach those VMs with SSH or RDP, and to make those ports reachable you create the right **AWS security group (SG)** and attach it to the instance. Below is a typical security group allowing inbound SSH and HTTP; it can be attached to one or many EC2 instances:

![EC2 security group](Images/ec2-security-group.png)

*Course screenshot: creating a security group with inbound rules for SSH (22) and HTTP (80) from any address (`0.0.0.0/0`).*

## Early Detection

A common breach scenario: system owners open a port on a VM and don't protect it properly — a weak RDP password, leaked SSH keys, or a vulnerable web service. As with S3, you want to react to an exposed VM as early as possible. For example, you can alert when a security group is changed to allow public RDP, and when an EC2 instance is launched with an insecure security group:

![Security group correlation](Images/sg-correlation.svg)

*Course diagram: Alice adds a rule allowing public RDP (`0.0.0.0/0`) to a security group; Bob launches an EC2 instance using that group; the SOC correlates both events to find the affected instances.*

Notice the two separate problems above. It can be hard to link security groups to the resources, such as EC2 instances, that use them. Unless you have AWS access or SOAR automation to do it for you, you need extra investigation. Here are two playbooks for hunting insecure security group changes and finding affected instances:

**Hunt 1. A new security group was created**

| # | Step | Query |
| --- | --- | --- |
| 1 | Review the creation event and note the group's name and ID (in `requestParameters` and `responseElements`) | `index=* eventName=CreateSecurityGroup` |
| 2 | Check the group for insecure inbound rules (rules are in `requestParameters`) | `index=* eventName=AuthorizeSecurityGroupIngress sg-xxxxxx` |
| 3 | Check whether new or existing VMs start using this group (instance ID is in `responseElements`) | `index=* eventName IN(RunInstances, ModifyInstanceAttribute) sg-xxxxxx` |
| 4 | If the rules are insecure or wrong for the linked VMs, ask Alice to harden the group | N/A |

**Hunt 2. A security group rule was modified**

| # | Step | Query |
| --- | --- | --- |
| 1 | Review the change and note the security group ID (rules are in `requestParameters`) | `index=* eventName IN(*SecurityGroupIngress, ModifySecurityGroupRules)` |
| 2 | Find when the group was created and note its author and description (search 90+ days back if needed) | `index=* earliest=-1y eventName=CreateSecurityGroup sg-xxxxxx` |
| 3 | Find the EC2 instances using the modified group (note: services like RDS use security groups too) | `index=* eventName IN(RunInstances, ModifyInstanceAttribute) sg-xxxxxx` |
| 4 | If the change is insecure or wrong for the linked VMs, ask Bob to harden the group | N/A |

Another important point: AWS has several overlapping ways to control traffic — security groups, network ACLs, VM firewalls and more. The logs may convince you an instance is exposed when it's actually private because of other controls. This is a complex area, so if you can, confirm the issue yourself with a port scanner or check with IT before raising an incident.

## Late Detection

If you don't alert on insecure security group changes, such as opening SSH, RDP or VNC, you leave an internet-facing door for attackers. For instance, the Dota3 miner often goes after EC2 through exposed SSH. Beyond the mining itself, instances may hold sensitive data, connect to critical databases or carry permissive IAM roles. Even when detections miss the misconfiguration, a mature SOC should still apply **defence in depth**, for example:

- Alert on insecure security group changes with CloudTrail, as shown in this task
- Turn on GuardDuty, which may raise the `Recon:EC2/PortProbeUnprotectedPort` finding
- Collect `auth.log` from the VMs and detect SSH brute force from the endpoint side
- As a last resort, catch the dropped miner through EDR, network or endpoint logs

Review theory: [AWS Networking Theory](../Theory/AWS%20Networking%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
