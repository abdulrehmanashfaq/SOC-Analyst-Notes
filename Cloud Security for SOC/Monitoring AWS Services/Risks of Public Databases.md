# Risks of Public Databases

## Exposed Database

Many AWS services can be exposed to the internet, including database services such as **Amazon RDS, DynamoDB, Redshift and OpenSearch**. Unfortunately for SOC teams, there's no single playbook for detecting exposure, because each service defines and configures public access in its own way. Broadly, though, whether most database services are public or private depends on one or both of two kinds of control:

- **Access policies:** resource-based policies that define who can use the service, like with S3
- **Network controls:** VPCs, subnets, access control lists and security groups, like with EC2

![Database access controls](Images/database-access-controls.svg)

*Course diagram: RDS uses security groups plus a public access switch; DynamoDB uses resource-based policies; DocumentDB relies on security groups; OpenSearch uses resource-based policies and sometimes security groups.*

## Amazon RDS Example

**Amazon RDS** is a managed relational database service supporting many engines, such as MySQL and PostgreSQL. It's the most common home for customer emails, passwords and credit card data. To make the serious mistake of making an RDS instance public — and inviting attackers to steal the data — you'd need to turn on the **"Public Access"** switch and allow inbound access from `0.0.0.0/0` in the database's security group. In the logs it looks like this:

![RDS exposure events](Images/rds-exposure-events.svg)

*Course diagram: CloudTrail sequence for exposing RDS — create the instance with a security group, enable Public Access, then open the database port (3306) to the internet with a permissive rule.*

As with EC2, a database may start out private and become public months or years later through an accidental misconfiguration (`ModifyDBInstance`) or an insecure change to its security groups (`*SecurityGroupIngress`, `ModifySecurityGroupRules`). Also remember that exposure can happen right at creation, in a single `CreateDBInstance` event, where "Public Access" is switched on immediately and the instance is attached to an existing security group.

## SOC Team and CSPM

As you can see, detecting exposure across S3, EC2 and RDS isn't easy — there are lots of edge cases and conditions to account for. That knowledge is valuable for DFIR and threat hunting, but for everyday SOC monitoring it's often more effective to use a **Cloud Security Posture Management (CSPM)** product such as AWS Config, Wiz or Lacework. Their features differ, but they generally work the same way:

- Continuously scan your AWS environment for exposures and misconfigurations
- Detect when any deployed resource is exposed, vulnerable or misconfigured
- Optionally undo the misconfiguration without waiting for the SOC
- Raise an alert with more context than separate CloudTrail logs would give

![CSPM workflow](Images/cspm-workflow.svg)

*Course diagram: a CSPM collects information about connected AWS resources and policies, checks them against static rules, and sends alerts with context to a SOC analyst.*

## Real-World Scenario

Exposures of RDS and other databases are rare but devastating. In one DFIR case, a payment provider migrated an OpenSearch cluster holding customer bank transactions but forgot to carry over key security settings, leaving the cluster exposed. Within a week the data was stolen, the company was blackmailed, the breach became public, and the provider ended up paying large government fines — all because of one misconfiguration. To prevent this, a SOC analyst would have needed to:

- Build detection rules that catch any change to the most critical OpenSearch clusters
- Build detection rules for insecure changes to OpenSearch policies and security groups
- Set up a CSPM that can detect and immediately block cluster exposure

Review theory: [AWS Networking Theory](../Theory/AWS%20Networking%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
