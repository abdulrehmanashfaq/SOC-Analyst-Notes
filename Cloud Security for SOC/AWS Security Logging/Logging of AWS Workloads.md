# Logging of AWS Workloads

## Workloads and Services

The previous task was about logging **fully managed services** — things like Amazon S3 that the vendor builds, runs and patches for you. Some companies avoid managed services because of cost, government regulation or other limits. Instead, they run the software themselves on EC2 or link the cloud to their own data centers. For example, they might:

- Install PostgreSQL on an EC2 VM instead of using managed Amazon Aurora
- Keep confidential document scans in an on-premises data center rather than S3
- Set up their own Nginx web proxies instead of using AWS load balancers
- Run niche software on EC2 that no AWS managed service provides

![Managed vs unmanaged monitoring](Images/managed-vs-unmanaged.svg)

*Course diagram: a self-managed PostgreSQL on EC2 needs a SIEM agent and local log collection, while managed Aurora delivers logs through AWS APIs and AWS looks after the OS and infrastructure.*

For a SOC analyst, this means going back to traditional endpoint monitoring. Rather than relying on AWS logging, you'll install SIEM agents on the VMs, roll out tools like Auditd or Sysmon across your EC2 instances, and keep track of software vulnerabilities. If a company only uses the cloud to host VMs, monitoring looks much the same as it does on-premises.

## Containerized Workloads

Small companies starting out in the cloud usually run somewhere between 5 and 20 EC2 instances plus a few managed services, such as S3 for uploaded images. Monitoring that is simple. Eventually, though, IT may move workloads into containers (for example Amazon ECS) or adopt serverless technology like AWS Lambda. Keep these points in mind:

| Important information | Possible solution |
| --- | --- |
| Auditd and most EDR products don't work well inside containers | Use cloud-native tools such as Falco, or CWPP products like Wiz |
| No traditional monitoring agent can run in serverless workloads | Use a CWPP, or follow AWS's security guidance for that specific service |
| You can't protect cloud environments without understanding containers | Build strong Linux knowledge and learn containers and Kubernetes |

## Conclusion

CloudTrail, CloudFront, CloudWatch and more — it's a lot to take in. Treat these notes as a general reference for AWS log sources to come back to when you need a refresher.

**Note for other clouds:** the ideas here apply to most cloud providers. For instance, AWS CloudTrail corresponds to the **Azure Activity Log** in Microsoft Azure and to **Cloud Audit Logs** in Google Cloud. If you understand the fundamentals — especially the three security areas — you'll be able to switch between cloud platforms with a little practice.

Review theory: [AWS Core Concepts](../Theory/AWS%20Core%20Concepts.md) · [AWS Logging Theory](../Theory/AWS%20Logging%20Theory.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
