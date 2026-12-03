# Detecting IAM Changes

## Early Threat Detection

The earlier tasks focused on the moment of exploitation. But the conditions that make many attacks possible often appear months or even years earlier. A typical story: in 2023, an IT admin creates a **root access key** for testing and accidentally shows it while recording a YouTube tutorial. Nobody notices until 2025, when the key is found and abused. The ideal outcome for the SOC would have been to catch — and stop — the key's creation back in 2023.

## IAM Misconfigurations

It's worth building monitoring rules not only for signs of compromise but also for **misconfiguration**. In other words, hunt both for attackers stealing IAM credentials and for your own IT admins assigning over-privileged policies or creating unnecessary access keys. The most common IAM events to watch for misconfiguration:

| Event names | Description | Suggestions |
| --- | --- | --- |
| `PutUserPolicy`, `PutRolePolicy`, `PutGroupPolicy` | An existing policy was changed | Look for names that don't match the content, e.g. a "ReadOnlyAccess" policy changed to allow launching and terminating EC2 |
| `Attach[User\|Group\|Role]Policy`, `AddUserToGroup` | An identity joined a group or got a new policy | Look for mismatches, e.g. `AdministratorAccess` attached to a newly hired intern |
| `DeleteVirtualMFADevice`, `DeactivateMFADevice` | A user turned off their own or someone else's MFA | Only legitimate if followed by a new MFA registration (e.g. the user lost their phone and is setting up a new device) |
| `CreateAccessKey`, `UpdateAccessKey` | A user created or re-activated an IAM access key | Always check with IT that the key was expected, especially for privileged users. Leaked keys are the most common initial access vector in AWS |

## Real-World Example

A Permiso blog post gives a good example of IAM features being abused for both **initial access** and **persistence**. The attackers (the group known as GUI-vil) got into the victim's AWS environment with a leaked access key, then created a **second access key for persistence**, so they'd keep access even if IT disabled the first one.

## Key Monitoring Points

- Monitor root user activity and block every attempt to create root access keys
- Monitor the IAM events above, especially `CreateAccessKey`
- Always talk to IT about possible misconfigurations

## Conclusion

The focus here is **initial access**: how attackers abuse console passwords, access keys and IAM roles to start an attack, and how to catch it with CloudTrail logs. From there an attack can branch in many directions — cloud extortion, crypto-mining and more.

**Note for other clouds:** AWS access keys and IAM roles have close equivalents elsewhere. In Google Cloud they map to **service account keys** and **service accounts**; in Microsoft Azure, to **service principal credentials** and **managed identities**. Experimenting with AWS to grasp the ideas makes it much easier to apply them to other clouds.

Review theory: [IAM Theory](../Theory/IAM%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
