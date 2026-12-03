# Security of the Cloud

Cloud computing is complicated, but underneath it runs on the same core technology as on-premises systems. AWS regularly talks about its internal design, and familiar building blocks such as TCP/IP and Linux show up everywhere. People like to say "the cloud is just someone else's computer". That is exactly why clouds are not untouchable: like your own machine, they can be attacked. Protecting the provider's own internal infrastructure is usually called **security of the cloud**.

## Risk of Cloud Vulnerabilities

The biggest providers are designed with security in mind, and successful breaches against them are very rare. They still happen, though, and when they do, attackers tend to go after the provider's largest customers. Think of it as a **supply chain risk**: don't trust the provider blindly, and keep applying the usual defensive principles — segment your network, analyse login activity and watch endpoint behaviour.

With smaller, less well-known cloud services the chance of compromise is much higher. There have been many cases where a hacked local IaaS provider ended up with malware on every VM it hosted, or where a breached SaaS product leaked sensitive data. So choose cloud vendors carefully and decide what you are willing to hand over to them.

## Risk of Poor Cloud Visibility

Cloud breaches are made worse by the fact that, as a customer, you can't see inside the provider's environment. For example, between 8 and 18 August 2025, attackers used stolen Salesloft (SaaS) OAuth tokens to pull data out of some SaaS customers' tenants. The victims had no way to detect it, because everything happened inside the SaaS infrastructure — in other words, on "someone else's computer".

However mature your SOC is, using cloud services means trusting third-party vendors with your data, and they will never hand over their internal security logs if you ask. This matters especially for keeping SaaS usage under control: other departments may upload sensitive data to untrusted SaaS apps without realising it, creating **shadow IT** that can turn into an unexpected breach later.

## Incidents of the Cloud

| Cloud provider | Security incident | Potential impact |
| --- | --- | --- |
| **Okta** (SaaS) | In 2023, attackers got into Okta's support case system, which held customers' HAR files containing Okta session tokens. | Attackers could quietly sign in to the affected customers' Okta tenants. |
| **BeyondTrust** (SaaS) | In 2024, attackers compromised several Remote Support SaaS instances used to provide remote access for 17 customers. | Attackers gained hidden remote-support access into those customers. |
| **Google Cloud** (IaaS) | In 2025, a small vulnerability in GCP Cloud Run allowed unauthorized access to victims' container images. | Attackers could read restricted container images or inject malicious code into them. |

Review theory: [Cloud Computing Fundamentals](../Theory/Cloud%20Computing%20Fundamentals.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
