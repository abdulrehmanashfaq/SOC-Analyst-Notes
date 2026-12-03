# Cloud Security Monitoring

## What to Protect and Monitor

How much work it takes to build monitoring depends on the cloud model. SaaS is the easiest: you pull the logs into your SIEM through the provider's API and watch for risky actions — for example, a confidential Google Drive document being made public, an internal GitHub repository being downloaded, or someone signing in to Notion from a suspicious IP and exporting every company page. IaaS is much harder, because you need to cover all of these:

- **Workloads:** monitor lab machines or containers, just like on-premises
- **Cloud services:** monitor database queries, storage access and more
- **Control plane:** monitor logins and actions inside the cloud admin console

## Data Sources for Monitoring

On-premises endpoint monitoring usually relies on EDR, SIEM and forensic tools. In the cloud, the toolset changes a lot. EDRs are often not supported because of containerized workloads and auto-scaling; connecting a SIEM to the provider's logging APIs can be awkward; and forensic investigation is limited because memory and disk artifacts are often out of reach. Cloud logging and on-premises logging therefore look quite different.

## Common Cloud Security Tools

Plenty of specialised products have appeared to cover what traditional tools can't in the cloud. **Cloud Access Security Brokers (CASB)** enforce security policies, **Cloud Workload Protection Platforms (CWPP)** defend workloads against malware, **Cloud Security Posture Management (CSPM)** tools alert on misconfigurations, and so on. They're worth reading about, but you can still reach decent SOC coverage with just a SIEM:

| Recommended action | Description |
| --- | --- |
| 1. List your clouds | Find every cloud platform where the organization stores or processes critical data |
| 2. Know the risks | Have a plan ready for a possible breach at a cloud vendor, even if it's unlikely |
| 3. Enable cloud logs | Switch on the vendor's cloud audit logs in every cloud you found, SaaS included |
| 4. Enable workload logs | For IaaS, remember your VMs need the same logging as on-premises machines |
| 5. Collect the logs | Send the logs to your SIEM — clouds don't keep them for long |
| 6. Monitor for anomalies | Write SIEM detection rules that alert on suspicious logins and admin actions |

## Conclusion

IaaS, PaaS and SaaS differ in how much the provider manages for you. Cloud migration brings risks that are easy to miss, and organizations repeat the same mistakes when moving to the cloud. Defending the cloud isn't easy: log collection and SOC coverage bring real challenges. AWS (IaaS) is the main example for going deeper into the technical side.

Review theory: [Cloud Computing Fundamentals](../Theory/Cloud%20Computing%20Fundamentals.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
