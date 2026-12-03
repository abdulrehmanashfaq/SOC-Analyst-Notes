# Monitoring Access Keys

## Risks of Access Keys

For programmatic access you use access keys rather than passwords — to connect third-party services, deploy infrastructure with Terraform, or ship CloudTrail logs to a SIEM. Because the key has to be sent with every API call, developers often keep it in plain text in source code, databases or config files. If any of those places is compromised, the key is stolen. In fact, **leaked AWS access keys are still the most common cause of cloud breaches**. Two real examples:

**Cloud email abuse campaign (Wiz)**
In May 2025, attackers used AWS access keys — collected earlier by infostealers or found through public dorking — to launch a phishing campaign. With those keys they set up Amazon Simple Email Service (SES) to send phishing emails in bulk straight from the victims' own AWS accounts.

**Large-scale cloud extortion operation (Unit 42)**
In this worldwide campaign, more than 70,000 AWS access keys were taken from publicly reachable `.env` files. The attackers used them to copy out and then delete objects from the victims' S3 buckets, and finally uploaded a ransom note into the now-empty buckets, demanding payment so the stolen data wouldn't be sold.

## Monitoring Access Keys

The first difference to know: **no `ConsoleLogin` event is logged when access keys are used**, because programmatic access has no sign-in step — the credentials travel with every API call. Also compare the evidence left by deleting an RDS database through the console versus the CLI. A console session always produces lots of `Get*`, `List*` and `Describe*` events, while an access key only produces exactly what you asked for:

![CLI vs console timeline](Images/cli-vs-console-timeline.svg)

*Course diagram: via CLI, one command leads straight to `DeleteDBInstance`; via the console, CloudTrail shows `ConsoleLogin`, `GetCallerIdentity`/`DescribeAccount`, repeated `ListDBInstances`/`DescribeDB*` as menus load, and finally `DeleteDBInstance`.*

Otherwise, CloudTrail events look almost the same whether you use access keys or the console. The more interesting question is **how** the action was done: through the console (GUI) or with an access key (CLI/SDK). That matters for root cause: was it a phished console session or a leaked access key? Using the `DeleteDBInstance` event as an example, the differences are:

![Console vs access key fields](Images/console-vs-access-key-fields.svg)

*Course diagram: with access keys, `accessKeyId` shows the real key while GUI sessions may show a temporary token; access-key events have no `sessionContext` section; and the `userAgent` differs (a browser for the console, a programmatic client such as aws-cli for keys).*

```text
// Splunk: show only access-key activity
index=aws userIdentity.accessKeyId=AKIA*

// Alternative: exclude console actions
index=aws NOT userIdentity.sessionContext.attributes.creationDate=*
```

## SOC Pain Points

CLI activity by human employees is usually easy to investigate, because their intent is clear. The hard part is activity from DevOps scripts and other automation, whose purpose the SOC often doesn't know. Three practical tips help decide whether an action is likely harmless or malicious:

**Correlate the user's purpose with the action**
If `svc-s3-backup` suddenly starts launching EC2 instances instead of uploading objects to S3 — especially if it never did that in the past 90 days — that's a strong sign of attack. You can learn more about the user from company documentation, AWS tags, or how it interacts with other AWS services.

**Investigate the source IP address**
If `svc-gitlab-cicd` suddenly appears from a DigitalOcean IP after years of coming from GitLab's IP range, that's a strong sign of a breach. Service users don't change location unless the service has moved to another data center. Threat intelligence sites such as iplocation.net give IP context.

**Investigate the AWS client (user agent)**
If your company uses Java heavily in AWS, you'll see lots of `aws-sdk-java/*` user agents. A sudden switch to, say, `Boto3/*` (Python) or `aws-cli/*` (CLI) means either the team changed clients or the user is compromised. If you don't recognise a user agent, Google it first and then confirm with IT.

Review theory: [IAM Theory](../Theory/IAM%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
