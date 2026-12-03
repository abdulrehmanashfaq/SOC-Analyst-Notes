# Falco for Containers

## Falco for Containers

Falco uses process metadata such as **namespaces** and **cgroups** to tie each event to the right container. Every time an event is generated, Falco asks the container runtime (for example, through the Docker API) for extra context like the container's name and image. This container-level visibility matters most on hosts running many containers. Knowing exactly which container caused an event lets you:

- Quickly spot the breached container during an incident
- Run targeted threat hunts inside a single container
- Build per-container baselines and ML anomaly detection
- Write container-specific detection rules or exclusions

```text
root@ec2-demo:~$ tail /var/log/falco.json | jq
{
  "hostname": "ec2-demo",
  "output_fields": {
    // 1. A suspicious "find" command! Who ran it, and why?
    "proc.cmdline": "sh -c find / -name *secret*",
    "proc.cwd": "/var/www/html/",
    "proc.exepath": "/usr/bin/sh",
    // 2. Its parent is Apache — could this be a web shell?
    "proc.pcmdline": "apache2 -DFOREGROUND",
    "proc.pexepath": "/usr/bin/nginx",
    "proc.pid": 7924,
    "proc.ppid": 2285,
    "proc.tty": 0,
    "user.name": "www-data",
    // 3. It's happening on a production THM website!
    "container.name": "www-tryhatme-prod",
    // 4. The site runs WordPress — is it vulnerable?
    "container.image": "wordpress:php8.2-apache",
    // 5. Check the container's files and web logs to find out!
    "container.id": "c1ac9c6d51d7"
  },
  "priority": "Notice",
  "rule": "exec",
  "source": "syscall"
}
```

## Falco Rules for Containers

Task 3 showed that Falco can run in two modes: streaming raw events (like Auditd), or acting like an **IDS** that raises higher-level, SIEM-style alerts. Containers are usually predictable and tend to stay close to their original state (look up **drift prevention** later), so the IDS approach is often enough. It gives actionable signals, uses less CPU and produces far fewer events. Comparison:

| Measure | Raw OS events | SIEM-style alerts |
| --- | --- | --- |
| Rule examples | `execve` (logs process creation); `openat` (logs file access) | "Wget from suspicious GitHub URL"; "File write to temp folder" |
| Event volume | High — one record for every process, file or network event | Low — an alert only when a detection rule matches |
| Threat visibility | Full — you see every action inside the container | Flexible — you choose which rules to build and monitor |

## Process Tree in Containers

It's interesting to see how containers appear in the process tree. Imagine an EC2 instance running two Docker containers: one for `api.tryhatme.thm` and one for `www.tryhatme.thm`. Both use Apache, and you get an alert that Apache started a suspicious `find` command. How do you know which container to investigate, using only the process tree?

```text
root@ec2-demo:~$ pstree -T -a
systemd --system
  ├─dockerd -H fd:// --containerd=/run/...               # Docker Engine, manages containers
  ├─containerd                                           # containerd, a container runtime
  ├─falco -o engine.kind=modern_ebpf                     # Falco, watching the EC2 instance
  │
  ├─containerd-shim -namespace moby -id 425fd...         # container for api.tryhatme.thm
  │   └─apache2 -DFOREGROUND                             # uses the Apache web server
  │       └─thmapiworker -s                              # starts a custom application
  │
  ├─containerd-shim -namespace moby -id c1ac9...         # container for www.tryhatme.thm
      └─apache2 -DFOREGROUND                             # also runs Apache
          └─sh -c find / -name *secret*                  # unusual for Apache!
             └─find / -name *secret*                     # could this be an attack?
```

In a default Docker setup, each container runs under its own **`containerd-shim`** process, whose command line includes the **container ID**. By walking up the tree from `find` to the `containerd-shim`, you can identify the exact container where the command ran. To get the container's name and image, query the Docker API (just as Falco does):

```text
root@ec2-demo:~$ docker container ls --filter "id=c1ac9"
CONTAINER ID   IMAGE                     PORTS    NAMES
c1ac9c6d51d7   wordpress:php8.2-apache   80/tcp   www-tryhatme-prod
```

Review theory: [Containers and Serverless Theory](../Theory/Containers%20and%20Serverless%20Theory.md) · [Cloud Attack Lifecycle](../Theory/Cloud%20Attack%20Lifecycle.md) · [Cloud SOC Revision Sheet](../Theory/Cloud%20SOC%20Revision%20Sheet.md)
