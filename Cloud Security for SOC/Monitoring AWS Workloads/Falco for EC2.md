# Falco for EC2

## Runtime Event Context

**Auditd** is a powerful tool for monitoring runtime events and is used heavily in the Linux Security Monitoring module. But its output is awkward to read and its records miss important context. At some point while monitoring EC2, Auditd will make it hard to write complex detection rules or apply the right exclusions. That's when **Falco** — a modern alternative built for cloud and containerized workloads — is worth trying:

```text
root@ec2-demo:~$ grep whoami /var/log/falco.json | jq  // can log as plain text or JSON
{
  "hostname": "ec2-demo",
  "output_fields": {
    "container.id": "425f43aad5c9",                    // includes Docker container context
    "container.image": "wordpress:php8.2-apache",
    "container.name": "mywebsite",
    "proc.cmdline": "whoami",                          // process fields logged conveniently
    "proc.cwd": "/root/",
    "proc.exepath": "/usr/bin/whoami",
    "proc.pcmdline": "bash",                           // unlike Auditd, includes the parent
    "proc.pexepath": "/usr/bin/bash",
    "proc.pid": 6997,
    "proc.ppid": 6988,
    "proc.tty": 34816,                                 // TTY works a bit like a Windows Logon ID
    "user.name": "root"
  },
  "priority": "Notice",                                // can be filtered and customised
  "rule": "exec",
  "source": "syscall"
}
```

## Falco Overview

**Falco** is an open-source runtime threat detection engine for Linux that works with prebuilt or custom rules. How you write the rules decides its role: you can write **low-level** rules that capture raw events (like the output above), or **high-level** detection rules that raise SIEM-style alerts on suspicious behaviour and forward them to a SIEM over syslog or HTTP:

| Low-level, Auditd-style rule | High-level, SIEM-style rule |
| --- | --- |
| ![Low-level Falco rule](Images/falco-lowlevel-rule.svg) | ![High-level Falco rule](Images/falco-highlevel-rule.svg) |
| Logs every process execution (`execve`, `execveat`) with user, container and process details at NOTICE priority | Detects attempts to search for private keys or passwords with tools like `grep` or `find`, at WARNING priority |

Falco setup isn't covered here, only analysis (see the Falco documentation for configuration). Once the SIEM integration is working, you'll see raw logs or alerts depending on how you designed the rules. In this example, the rules log raw process-creation events. This Splunk search gives a quick overview of what's happening on the system:

![Falco events in Splunk](Images/splunk-falco-events.png)

*Course screenshot: process execution events tabled by time, user, session, PID, command line, parent process, executable path and exit code.*

```text
index=task3
| rename output_fields.* as *
| rename proc.tty as logon.session, evt.rawres as exit.code
| table _time user.name logon.session proc.pid proc.cmdline proc.ppid proc.pexepath exit.code
```

## Falco Applications

Falco can be used for traditional Linux runtime logging, with its own strengths and weaknesses, and is comparable to Auditd or Sysmon for Linux. Its real strength, though, is in cloud workloads like Amazon EC2, where it can cover containerized environments and edge cases where traditional tools break down:

| The task | How it fails | The Falco approach |
| --- | --- | --- |
| Monitor a thousand tiny `t3a.micro` EC2 instances | You deploy SIEM and EDR agents and overload the instances, since together the agents need over 4 GB of disk and 1 GB of memory | Deploy Falco, collect the most important events and send them to the SIEM via syslog, with minimal resource overhead |
| Monitor short-lived instances in an autoscaling group | You install Auditd and get terabytes of logs in the SIEM from many identical autoscaled instances, 99% of which is noise | Install Falco and move the detection rules from the SIEM into the local engine; shipping finished alerts cuts the data sent to the SIEM dramatically |
| Monitor runtime events from containers on EC2 | You install Sysmon for Linux on the instances, then discover it can't see events from containers | Switch to Falco, which was built to monitor containerized cloud environments and supplies the container context |

Review theory: [Containers and Serverless Theory](../Theory/Containers%20and%20Serverless%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
