# Monitoring EC2

## Introduction

There are many ways to run apps and tasks in the cloud. VMs on EC2, containers and serverless Lambda functions are among the most common workload types. They can all run the same code, but each one brings its own monitoring challenges. This topic looks at the features of common AWS workloads, how attackers go after them, and how to monitor them with **Falco** and **CloudTrail**.

**Learning objectives**
- Learn about EC2 Systems Manager and EC2 Auto Scaling
- Explore the challenges of monitoring containers in AWS
- Discover Falco as a container-aware runtime monitoring tool
- Look at less common attacks involving AWS Lambda functions
- Practise in Splunk with CloudTrail and Falco data

**Prerequisites:** AWS Security Logging, Splunk: The Basics; ideally the Introduction to AWS module and the SOC Level 1 path.

## EC2 and AWS Services

The most common workload is a normal EC2 instance — a VM in the cloud. You've already seen the risks of exposing EC2 to the internet, especially when it has an IAM role attached. Now let's look at AWS services that interact with EC2 and can make monitoring harder. This task covers three:

- AWS Systems Manager (SSM)
- AWS SSM Session Manager
- Amazon EC2 Auto Scaling

## AWS Systems Manager

**AWS Systems Manager (SSM)** is a service for managing EC2 instances. You can use it to install software, update the OS, manage services, or run an automation script across a group of hosts. It's a managed, **agent-based** service: you install a program on each EC2 instance, and that agent connects to AWS and waits for new tasks in real time. For example:

- You prepare a built-in command or your own script and choose the targets
- When you run it, CloudTrail logs a **`SendCommand`** management event
- The command history and output are stored in the AWS Systems Manager console

![SSM Run Command](Images/ssm-run-command.svg)

*Course figure: Systems Manager Run Command executing `echo Hello World` and `sleep 100`, the successful command history, and the matching CloudTrail event with user, time, instance ID and `AWS-RunShellScript`.*

In the wrong hands, Systems Manager can become a fully working **Command and Control (C2)** channel. If the victim organization already has SSM agents installed, the attacker can push malware to every EC2 instance straight from the Systems Manager console. In CloudTrail you'll only see `SendCommand`. To see the full command, use the AWS console or the endpoint runtime logs (e.g. auditd) and look for this chain of processes:

```text
root@ec2-demo:~$ pstree -l -T -a -s 3810
systemd                                                    # the OS itself, first process
└── amazon-ssm-agent                                       # SSM agent service (root)
    └── ssm-agent-worker                                   # worker process per command
        └── ssm-document-worker d47130a2-4f90-41af-...     # same ID as in SendCommand
            └── sh -c /var/lib/amazon/ssm/.../_script.sh
                └── sh /var/lib/amazon/ssm/.../_script.sh
                    ├── echo "My command!"                 # first command in the script
                    └── sleep 100                          # second command in the script
```

## AWS Session Manager

**AWS Session Manager** lets you open a shell on an EC2 instance directly from the AWS Console. It relies on the SSM agent and doesn't need SSH or RDP ports open, because it uses console authentication instead. In CloudTrail, each connection is logged as a **`StartSession`** event. On the endpoint, `auth.log` records nothing useful, since the connection isn't SSH but is tunnelled through the SSM agent (a bit like a Metasploit session). To check whether someone connected via SSH or SSM, look at the process tree for the `ssm` keyword:

![SSM session process tree](Images/ssm-session-pstree.png)

*Course screenshot: a Session Manager browser terminal on an EC2 instance; `pstree` shows `amazon-ssm-agent`, the session worker, the shell and bash.*

## Amazon EC2 Auto Scaling

Imagine you build **TryPaintMe**, a SaaS app that repaints uploaded images with AI. You host it on EC2, starting with one instance. When demand rises and the instance hits 100% CPU, you add more and more copies (workers) to handle requests in parallel until CPU usage settles down — in other words, you **scale up**. **Amazon EC2 Auto Scaling** is a widely used service that does this automatically:

| Quiet Sunday, low demand | Busy Monday, high demand |
| --- | --- |
| ![Low demand](Images/autoscaling-low.svg) | ![High demand](Images/autoscaling-high.svg) |

At peak the app might run thousands of workers; when demand drops it might shrink to a dozen. Autoscaled instances can live for only a few minutes, which makes monitoring tricky — imagine installing SIEM and EDR agents every time scaling happens! Problems your SOC may face include:

**EDR limitations**
EDR agents often need a reboot or some time to apply their local ML. If an instance only lives 10–15 minutes, the EDR becomes far less useful.

**Tricky host management**
With autoscaling it's hard to keep a reliable asset inventory. You'd need a script that deploys the SIEM/EDR agent onto every autoscaled instance.

**Evidence preservation**
DFIR evidence disappears when an instance is terminated during a scale-down. You'd need complex automation to preserve it.

Even though autoscaled instances are short-lived, they're still worth protecting. The SOC priority may be lower, but the risk is real: an attacker can exploit a vulnerable app and get a shell on a random worker. If that instance is terminated mid-attack, they can just exploit the same flaw again, over and over, until they reach their goal. The next task introduces a tool well suited to protecting autoscaled workloads.

Review theory: [Containers and Serverless Theory](../Theory/Containers%20and%20Serverless%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
