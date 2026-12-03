# Denial of Wallet Attacks

## Denial of Wallet Attacks

As serverless, autoscaling, CDNs, WAFs and other cloud defences become more common, classic **Denial of Service (DoS)** attacks are often too costly for attackers to cause real disruption. Sounds great — so what's the catch? You pay for every extra CPU cycle in serverless, every EC2 instance that scales up, and sometimes even every request your WAF blocks. Rather than knocking your services offline, attackers can simply **empty your wallet** by driving up your cloud costs over time. This is called a **Denial of Wallet (DoW)** attack.

*(In short: you proudly survive a DDoS with zero downtime… then find a $3,500 WAF bill.)*

## DoW Attack Examples

**Attack on S3 buckets**
With Amazon S3, your costs come mostly from object operations (such as `GetObject`/`PutObject`) and **data transfer out** (bytes sent from AWS to whoever is requesting). That means an attacker — sometimes even a competitor — can try DoW by sending huge numbers of pointless requests, or by repeatedly downloading large objects such as PDFs or videos, pushing up both request and transfer charges.

**Attack on compute workloads**
Compute is targeted too, often as a side effect of a normal DoS. For example, an attacker floods a web app to take it down. In response, Auto Scaling launches more EC2 instances to absorb the load. Even if the app stays online, the extra instances create a huge AWS bill, turning the DoS into a DoW. This is why you should always weigh both risks — modern DoS and DoW — together:

![DoS vs DoW](Images/dos-vs-dow.svg)

*Course chart: DoS vulnerability against AWS cost impact for different setups — a well-configured WAF and autoscaling compared with poor or missing protection.*

## SOC Team and Mitigation

As with DoS, the SOC can help with detection and triage but can't fully fix the problem. What you can do is spot a spike in requests, block the attacking IPs (a short-term fix), and report the risk to IT. What you should know is what to say when IT has no idea how to deal with it. The exact steps need solid AWS expertise, but the general approach for any cloud is:

1. **Check whether the targeted resource is supposed to be public** — maybe it never should have been.
2. **Block exploits, known-bad IPs and user agents with a WAF** — in most clouds, blocked requests cost much less than allowed ones.
3. **Cache responses and rate-limit users with a CDN** — for example, cache S3 images through CloudFront.
4. **Finally, optimise the compute work** (CPU, RAM, network) — the faster your app runs, the less you pay for compute.

## Conclusion

AWS services can be abused for DoW attacks, data theft, or as an entry point for an intrusion. Most of these attacks share the same root cause: **unnecessary internet exposure combined with weak or no authentication**. Alongside watching for leaked access keys, detecting exposed cloud services should be the SOC's top priority.

**Note for other clouds:** Google Cloud and Microsoft Azure carry exactly the same risks and need the same defensive approach. In one real incident, a company exposed a large number of sensitive insurance documents because of a single misconfigured **Azure Blob Storage** container (Azure's equivalent of S3).

Review theory: [AWS Networking Theory](../Theory/AWS%20Networking%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
