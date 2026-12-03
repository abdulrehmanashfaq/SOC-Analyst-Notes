# Monitoring Containers

## Intro to Containers

Containers are the second most common workload type in AWS. Think of a container as a ready-to-run environment: it packages an app together with everything it needs (for example, a Python web server). Instead of installing five programs on one EC2 instance, you can build five containers and use EC2 purely as a compute host. Containers fit microservice applications well, so product companies use them widely — chances are your SOC will need to monitor them at some point.

Let's go straight to a SOC scenario: your company is gradually moving its product from on-premises VMs to **500 Docker containers running on 150 EC2 instances**. Your job is to get the same visibility into process, file and network events inside the containers as you had on-premises. Two questions come first:

- What does "monitoring containers" actually mean for your team?
- What software should you install to monitor containers, and how?

## Monitoring Containers

Containers run on top of a host VM, so "monitoring containers" means monitoring **both the host and every container on it**. If the host VM is compromised (say, through exposed SSH), every container is at risk. If a single container is compromised (say, through a flaw in the website it runs), the damage is limited to that container — unless the attacker finds a way to escape to the host or to other containers. Two attack scenarios:

| Scenario 1: initial access via the host VM | Scenario 2: initial access via a container |
| --- | --- |
| ![Via host](Images/container-host-access.svg) | ![Via container](Images/container-web-access.svg) |
| An attacker breaks into the EC2 instance through exposed SSH, then reaches the WordPress and MySQL containers from the host | An attacker exploits a vulnerable containerized website, gets into that container, and tries to move to the host and other containers |

Every part can be valuable to an attacker: the EC2 host is attractive for crypto-mining, the website container could be used to serve malicious ads, and the database container may hold sensitive customer data. Whether you're protecting a host or a container, the common initial access methods are the same:

- **Host risk:** an exposed remote access service such as SSH or VNC
- **Container risk:** an exposed container management interface
- **Common risks:**
  - An exposed and vulnerable web or database application
  - A supply chain attack through software or its dependencies

## Tools for Containers

If you run `ps` inside a container, you only see that container's processes, because it's isolated ("sandboxed") from the host and other containers. Run the same command on the host and you see everything — host processes and container processes. That's why you should install the monitoring agent **directly on the EC2 hosts** to see all process, file and network events.

```text
root@ec2-demo:~$ docker exec -it my-webserver /bin/sh      // open a shell in the container
/ # sleep 999                                              // run "sleep" inside the container
/ # ps -eo pid,user,args                                   // run "ps" inside the container
PID   USER     COMMAND                                     // only container processes appear
   1 root     nginx: master process nginx;
   30 nginx    nginx: worker process
   31 nginx    nginx: worker process
   63 root     sh
   69 root     sleep 999                                   // the "container" PID of sleep (69)
/ # exit
root@ec2-demo:~# ps -eo pid,user,args                      // now run "ps" from the host VM
    PID USER     COMMAND                                   // the PIDs don't match
      1 root     /usr/lib/systemd/systemd
  29319 syslog   /usr/sbin/rsyslogd -n -iNONE
  [ ... about a hundred more processes ... ]
  63428 root     /usr/bin/containerd-shim-runc-v2
  63451 root     nginx: master process nginx;
  63495 systemd+ nginx: worker process
  63496 systemd+ nginx: worker process
  63653 root     sleep 999                                 // the "real" PID of sleep (63653)
```

Not every security tool can tell host events from container events. Auditd and some EDRs, for example, put both into one stream, leaving you to guess whether a process ran on the host or inside some container. Container context is very important, and the next task looks at Falco as a better, container-aware tool.

## AWS Fargate

**AWS Fargate** lets you run "serverless" containers in AWS without managing any EC2 hosts. You don't need the details, but you should know that it's becoming more popular and creates major monitoring challenges that you, as a SOC L2 analyst, may need to explain. With Fargate:

- **Every host-based SIEM and EDR agent stops working** — you can't reach the underlying hosts to install them
- **You need a tool that supports Fargate, such as Falco** — it has to support **sidecar** deployment (worth reading about later)

Review theory: [Containers and Serverless Theory](../Theory/Containers%20and%20Serverless%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
