# Monitoring Console Logins

Brute-force attacks on AWS are uncommon, and most users have MFA anyway. So is it worth watching Management Console sign-ins? Definitely. Attackers frequently run phishing campaigns that trick victims into typing their AWS credentials into fake sign-in pages, and that leads to data theft, crypto-miner infections or cloud ransomware. Many companies have been breached this way — for example, phishing emails dressed up as AWS notices saying the service is suspended over an unpaid bill, with a button that leads to a fake AWS login page (described in a Wiz blog post).

## Console Logins and CloudTrail

Console sign-ins are the easiest thing to monitor, because CloudTrail records every one as a **`ConsoleLogin`** event. Filter with `eventName=ConsoleLogin` and then investigate as usual: is the source IP trusted or malicious, are the time, user agent and location normal for this user, and is there anything unusual after the sign-in? Here is a `ConsoleLogin` example and an explanation of some fields:

```json
// The most important ConsoleLogin fields
{
  "eventTime": "2025-12-18T16:48:27Z",
  "eventName": "ConsoleLogin",
  "errorMessage": "Failed authentication",
  "userIdentity": {
    "type": "IAMUser",
    "principalId": "AIDAVZZK4G6EYIICHBXXX",
    "arn": "arn:aws:iam::398985017225:user/john.doe",
    "accountId": "398985017225",
    "userName": "john.doe"
  },
  "sourceIPAddress": "12.42.87.160",
  "userAgent": "Mozilla/5.0 [...]",
  "requestParameters": null,
  "additionalEventData": {
    "LoginTo": "https://console.aws.amazon.com/console/[...]",
    "MobileVersion": "No",
    "MFAUsed": "Yes"
  },
  "recipientAccountId": "398985017225"
}
```

| Field name | Explanation |
| --- | --- |
| `errorMessage` | If present, the sign-in failed. |
| `userIdentity.arn` | An identifier that is unique across every AWS account in the world. |
| `additionalEventData.MobileVersion` | Whether the user signed in through the AWS mobile app. |
| `additionalEventData.MFAUsed` | Whether MFA was used. It should always be "Yes"! |

## Key Monitoring Tips

- Watch sign-ins by the **root user** — IT should only use root in emergencies, not day to day
- Watch **console sign-ins by service users** — they're meant to use roles or access keys instead
- Watch successful sign-ins from **VPNs, Tor, cloud hosting** or other suspicious IP addresses
- A **focused, aggressive brute force** may mean attackers are specifically targeting your company

Review theory: [IAM Theory](../Theory/IAM%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
