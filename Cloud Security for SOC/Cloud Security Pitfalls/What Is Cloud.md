# What Is Cloud

## Introduction

Lots of organizations move their on-premises systems into the cloud hoping for lower costs, better reliability and stronger security. What many of them miss is that the move also brings new risks, and their assets can end up *less* protected than before. These notes walk through those risks and the usual mistakes made during migration, and explains how a SOC analyst can help defend cloud assets.

**Learning objectives**
- Understand the three main cloud models: IaaS, PaaS and SaaS
- See which security risks come from the cloud providers themselves
- Learn the core ideas of security inside the cloud
- Recognise why monitoring the cloud is hard for a SOC

**Prerequisites:** basic knowledge of how the web and web applications work; ideally the SOC Level 1 path.

## What Is Cloud

In the cloud model, computing resources are owned and operated by an outside provider and handed to customers on demand over the internet. Customers can reach, configure and pay for these services whenever they need them, and they never have to own or look after the physical hardware. AWS, Google Drive and even TryHackMe are all a kind of "cloud". There are three service models worth knowing: IaaS, PaaS and SaaS.

## IaaS

Running your own server room is hard work. You are on the hook for physical security, keeping hardware healthy, patching software, routing the network and much more. Every IT company needs computing power, but not all of them have the skills or budget to run and secure their own servers.

**Infrastructure as a Service (IaaS)** fixes this by offering computing infrastructure online, on demand. With a provider such as Amazon AWS, Google Cloud or Microsoft Azure, you can start a virtual machine with a single click in a web interface, and power cuts or broken hardware are no longer your problem.

## PaaS

Some teams need even less than IaaS. Developers often just want to write code, press a button and watch their app go live, without caring how or where it runs. **Platform as a Service (PaaS)** covers that need: it is a cloud model built for easily developing and hosting web applications.

TryHackMe is a nice example: it lets you build your own public or private rooms and host them in the cloud without knowing anything about the internals (PaaS). Behind the scenes, TryHackMe itself runs on Amazon AWS (IaaS), including the lab machines inside rooms. Other PaaS products include Vercel, Heroku and Google App Engine.

## SaaS

**Software as a Service (SaaS)** lets people and companies use full applications in the cloud without installing anything locally. Slack, Zoom, Gmail, Dropbox and Google Docs are just a handful of the thousands of SaaS products. Unlike the other two models, SaaS is always a finished product that even non-technical people can use. The comparison below makes it clearer:

| SaaS | Non-SaaS alternative |
| --- | --- |
| **Google Docs** — web app, documents stored in the cloud | **Microsoft Word** — desktop program, you control updates, documents stored locally |
| **Dropbox** — web app, files stored in the cloud | **Synology NAS** — physical device, works offline, files stored locally |
| **MS Intune** — cloud MDM; endpoints connect to Microsoft's servers | **ME Endpoint Central** — on-prem MDM; endpoints connect to a local server you run |

The models can also be stacked. If you build a cat-picture generator, publish it as a public web service and host it on AWS, you are offering SaaS on top of IaaS. The key point to remember: anything "as a Service" means a layer of abstraction, where some maintenance work is taken off your plate and handed to the cloud provider.

Review theory: [Cloud Computing Fundamentals](../Theory/Cloud%20Computing%20Fundamentals.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
