# Security in the Cloud

The last task covered security **of** the cloud, which the provider handles. Protecting what you put **in** the cloud is still your job: the VMs you run in IaaS, the apps you build on PaaS, and the credentials for your SaaS accounts. Anything you place in the cloud needs the same hardening and monitoring as an on-premises system. The **Shared Responsibility Model** describes this split in detail.

## Cloud Migration Pitfalls

A common myth is that moving an old, unpatched lab machine into the cloud somehow makes it fresh and secure, or that putting files in Google Drive protects them from ransomware. Neither is true. Cloud environments can cut down some traditional attack routes, but they also add new, cloud-specific threats that IT teams frequently overlook.

Another problem is that teams carry their on-premises security habits into the cloud. For example, 12-character passwords without MFA might be tolerable inside an isolated Active Directory network, but they are extremely dangerous on a public cloud that anyone can reach from anywhere. Cloud security needs its own approach.

## Logging in Clouds

You can't drop a SIEM agent into the provider's cloud and collect logs the way you would on-premises, so you depend on whatever logging the provider offers. Some vendors offer thorough logging, like AWS CloudTrail. Most of the time, though, cloud logging is limited — especially in SaaS:

- **Paid logs:** sending logs to a SIEM may need an extra payment or licence
- **Poor format:** fields can be incomplete, unstructured or undocumented
- **Lack of integration:** some products can't send logs to a SIEM at all

## Incidents in the Cloud

| Victim | Security incident | Caused impact |
| --- | --- | --- |
| **Capital One Bank** | A misconfiguration in the bank's AWS resources let the attackers reach all the data in its S3 cloud storage. | Attackers stole around 1 million Social Insurance Numbers and 140 thousand Social Security numbers of credit card customers. |
| **Various companies** | Every year hundreds of SaaS customers are breached through simple mistakes such as weak passwords, leaked API keys or stolen cookies. | Attackers use the SaaS access to harvest valuable information like passwords, contracts or network maps. |

Review theory: [Cloud Computing Fundamentals](../Theory/Cloud%20Computing%20Fundamentals.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
