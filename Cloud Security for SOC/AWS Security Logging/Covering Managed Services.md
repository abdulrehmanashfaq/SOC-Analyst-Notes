# Covering Managed Services

CloudTrail is great for capturing control plane operations, but it can't see what happens inside individual services. It won't show queries sent to an Amazon RDS database, traffic moving through your VPCs, web requests served by Amazon CloudFront, and many other operations. To fill that gap, AWS offers detailed logging for each major service separately. Here are some examples.

## CloudFront Logs

CloudFront is AWS's CDN, used widely to speed up and protect web applications; its competitors include Cloudflare, Fastly and Akamai. It matters because it usually sits in front of all web traffic, so its logs can capture SQL injection, CVE exploits, web shell uploads, brute force and DDoS. The format is close to IIS access logs and follows the W3C standard: the `c`/`cs` prefixes mark client fields and `s`/`sc` mark server fields.

```text
date       time     edge_srv sc_bytes c_ip         cs_method cs_host       cs_uri_stem sc_status cs_user_agent
2025-12-12 11:32:11 SFO53-C1 4955     80.42.89.4   POST      tryhackme.com /login      200       Mozilla/5.0 [...]
2025-12-12 11:32:24 SFO53-C1 6002     88.15.14.16  GET       tryhackme.com /portal     200       Mozilla/5.0 [...]
2025-12-12 11:32:35 SFO53-C1 1624     13.13.17.146 GET       tryhackme.com /search     200       Mozilla/5.0 [...]
```

![CloudFront logs in Splunk](Images/splunk-cloudfront-logs.png)

*Course screenshot: tab-separated CloudFront events in Splunk, similar to IIS logs.*

## VPC Flow Logs

On-premises you'd collect network logs from your firewalls — but how do you watch traffic in the cloud? AWS has several services for auditing network traffic, and **Amazon VPC Flow Logs** is the best known. It records network flows to, from and between your cloud workloads, showing how systems talk to each other across subnets. It has many fields; the most important are:

- **srcaddr / dstaddr:** source and destination IP of the flow
- **srcport / dstport:** source and destination port of the flow
- **protocol:** IANA protocol number (TCP = 6, UDP = 17, ICMP = 1)
- **action:** whether AWS security groups and ACLs allowed the traffic
- **account-id, vpc-id, interface-id:** extra context about where the traffic came from

```text
version account-id interface-id srcaddr     dstaddr     srcport dstport protocol action [...]
2       123456789  eni-12345678 172.31.16.4 172.31.16.7 20641   80      6        ACCEPT [...]
2       123456789  eni-12345678 172.31.9.69 172.31.9.12 49761   22      6        REJECT [...]
```

VPC Flow Logs are popular with SOC teams, but they're hard to work with and can produce terabytes of events a day in busy environments. A single web request can create a dozen events, because every hop of the packet, in both directions, is logged separately. Before ingesting them for network monitoring, think about options with a better signal-to-noise ratio: DNS logs from **Amazon Route 53**, or endpoint events (for example Sysmon event IDs 3 and 22).

## S3 Data Events

Remember, CloudTrail audits the control plane and doesn't log activity inside managed services. However, CloudTrail can be extended to record **data events** for some services, S3 among them (*CloudTrail → your trail → Data events*). With data events turned on, you see operations on individual S3 objects, like reading a file (`GetObject`) or uploading one (`PutObject`). The format is almost the same as normal CloudTrail events:

![S3 data events in Splunk](Images/splunk-s3-data-events.png)

*Course screenshot: S3 data events in JSON, closely matching CloudTrail's structure.*

## Other Events

**CloudWatch** is another AWS service widely used for central logging and monitoring. It doesn't replace a SIEM, but your DevOps team will probably use it to gather various logs for debugging. Depending on your environment, CloudWatch may hold logs from dozens of services — databases, VMs, Kubernetes, AI and more. At some point you may need to connect CloudWatch to your SIEM to monitor services such as RDS:

![RDS audit log](Images/rds-audit-log.png)

*Course screenshot: an RDS `server_audit.log` showing database logins and raw SQL; the final `SELECT email,password FROM thm_users` could point to data theft.*

Review theory: [AWS Core Concepts](../Theory/AWS%20Core%20Concepts.md) · [AWS Logging Theory](../Theory/AWS%20Logging%20Theory.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
