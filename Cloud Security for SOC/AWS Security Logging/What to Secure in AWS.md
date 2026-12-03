# What to Secure in AWS

## Introduction

Amazon Web Services (AWS) is one of the most popular IaaS providers. Companies around the world, TryHackMe included, rely heavily on its compute, storage, database, networking and machine-learning services. This topic covers the tools for watching an AWS environment for threats and shares good practice for auditing AWS activity in a SIEM as a SOC.

It helps to open your own AWS account and try each service as you read. These notes take the SIEM point of view, but seeing how things look in the AWS console makes the material easier to understand. AWS has a free tier — just watch out for costs beyond it.

**Learning objectives**
- Explore control plane, managed service and workload security
- Practise threat detection with CloudTrail and GuardDuty
- Learn about other cloud log sources such as CloudFront and S3 logs
- Get a broad picture of how a SOC logs and monitors AWS

**Prerequisites:** Cloud Security Pitfalls, Splunk: The Basics; ideally the Introduction to AWS module and the SOC Level 1 path.

## Cloud Security Areas

Before looking at what AWS can log, remember what we are trying to protect. Picture the simplest possible AWS setup: a website running on a VM (**Amazon EC2**) that uses a managed SQL database (**Amazon RDS**) and managed file storage (**Amazon S3**). To monitor it properly, a SOC needs to cover at least three areas:

- **Control plane:** watch what people do when they sign in to the AWS console and manage the infrastructure
- **Workloads:** watch files and processes on the website's VM, the same way you would on-premises
- **Managed services:** watch access to the RDS database and suspicious changes to the S3 storage

![AWS security areas](Images/aws-security-areas.svg)

*Course diagram: an IT admin (1) reaches an EC2 web server (2) through an Internet Gateway; the server talks to an RDS database and an S3 bucket (3).*

## Covering Big Networks

AWS environments — and cloud environments generally — can grow huge and very complex. As the company grows, separating malicious from legitimate activity and keeping full visibility across all three areas gets harder and harder. A tip in advance: expect to keep learning and adapting as you run into challenges like these.

**Control plane chaos**
Some IT teams manage AWS through the web interface, while others use automation tools such as Terraform. You have to understand how your IT works to write strong detection rules that reliably tell good from bad.

**Containerized workloads**
Instead of normal VMs, IT may run applications in managed containers (Amazon Fargate) or on other serverless technology. Then you need to learn how that technology works before you can monitor it.

**Too many managed services**
AWS offers more than 200 managed services, and many of them can be abused in attacks. Which services your company picks decides which logs the SOC must collect and which detection rules it needs.

Review theory: [AWS Core Concepts](../Theory/AWS%20Core%20Concepts.md) · [AWS Logging Theory](../Theory/AWS%20Logging%20Theory.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
