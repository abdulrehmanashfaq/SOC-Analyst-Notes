# Containers and Serverless Theory

Theory behind the Monitoring AWS Workloads room: how containers and Lambda actually work, so the logs make sense.

## 1. VM vs Container vs Serverless

```text
   VIRTUAL MACHINE            CONTAINERS                  SERVERLESS (Lambda)
 ┌──────────────────┐   ┌──────┬──────┬──────┐        ┌──────────────────┐
 │ App              │   │ App1 │ App2 │ App3 │        │ your function     │
 │ Libraries        │   │ libs │ libs │ libs │        │ code only         │
 │ Guest OS (kernel)│   ├──────┴──────┴──────┤        ├──────────────────┤
 ├──────────────────┤   │ Container runtime  │        │ everything else   │
 │ Hypervisor       │   │ Host OS (1 kernel) │        │ managed by AWS    │
 │ Hardware         │   │ Hardware / VM      │        │                   │
 └──────────────────┘   └────────────────────┘        └──────────────────┘
```

| | VM (EC2) | Container | Serverless (Lambda) |
| --- | --- | --- | --- |
| Isolation | Strong (own kernel) | Weaker (**shared host kernel**) | Strong (AWS microVM per function) |
| Starts in | Minutes | Seconds | Milliseconds–seconds |
| Lives for | Days–years | Minutes–days | Seconds–15 min max |
| You manage | OS, patches, agents | Image + host (unless Fargate) | Code + permissions only |
| SOC visibility | Full (install agents) | Host agent must be container-aware | Only CloudTrail + CloudWatch logs + your code's logs |

## 2. How Containers Work (Linux)

A container is just a **normal Linux process** with isolation tricks:

| Feature | What it does |
| --- | --- |
| **Namespaces** | Give the process its own view: `pid` (own PID numbers), `net` (own network), `mnt` (own filesystem), `uts` (own hostname), `ipc`, `user`, `cgroup` |
| **cgroups** | Limit resources: CPU, memory, I/O |
| **Capabilities** | Split root powers into pieces; containers get a reduced set |
| **seccomp / AppArmor / SELinux** | Restrict which syscalls / actions are allowed |
| **Image** | Read-only filesystem layers (app + dependencies), e.g. `wordpress:php8.2-apache` |
| **Registry** | Where images are stored: Docker Hub, Amazon **ECR** |

That's why `ps` inside a container shows PID 1 = nginx, while on the host the same process has PID 63451 — **pid namespace**. Falco uses namespaces/cgroups to know which container a process belongs to.

## 3. Docker Architecture (process tree)

```text
docker CLI ──► dockerd (Docker Engine)
                  └─► containerd (container runtime)
                        └─► containerd-shim -id <container-id>   ← one per container
                              └─► runc (creates the container, then exits)
                                    └─► container's PID 1 (e.g. apache2)
                                          └─► children (e.g. sh → find)
```

To find which container a suspicious process ran in: walk **up** the tree to `containerd-shim`, read the `-id`, then `docker ps --filter id=<id>` or `docker inspect`.

## 4. Container Orchestration in AWS

| Service | What it is |
| --- | --- |
| **Docker on EC2** | You run Docker yourself on a VM |
| **ECS** (Elastic Container Service) | AWS's own container orchestrator; runs "tasks" (groups of containers) |
| **EKS** (Elastic Kubernetes Service) | Managed Kubernetes |
| **Fargate** | Serverless compute for ECS/EKS — **no host to access** |
| **ECR** (Elastic Container Registry) | Private image registry |

### Kubernetes in 30 Seconds

| Term | Meaning |
| --- | --- |
| **Cluster** | Control plane + worker nodes |
| **Control plane / API server** | Brain; every change goes through it → **Kubernetes audit logs** |
| **Node** | A worker machine (EC2) running pods |
| **Pod** | Smallest unit; one or more containers sharing network |
| **kubelet** | Agent on each node that runs pods |
| **Namespace (K8s)** | Logical grouping of resources (not the same as Linux namespaces) |
| **Service account** | Identity for pods (can map to IAM roles via IRSA / Pod Identity) |

## 5. Container Attack Theory

| Stage | Examples |
| --- | --- |
| **Initial access** | Vulnerable app in container (RCE, web shell); exposed Docker API (2375) or kubelet (10250); malicious/poisoned image (supply chain) |
| **Execution** | Web server spawning a shell (`apache2 → sh`), `kubectl exec` |
| **Discovery** | `id`, `whoami`, `env` (secrets in environment variables!), `cat /proc/1/cgroup` (am I in a container?), `find / -name *secret*` |
| **Credential access** | Read env vars, mounted secrets, cloud credentials from IMDS (`169.254.169.254`) |
| **Container escape** | `--privileged` containers, mounted `/var/run/docker.sock`, host path mounts (`/` mounted), dangerous capabilities (`CAP_SYS_ADMIN`), kernel exploits |
| **Impact** | Crypto-mining (very common), data theft, deploying more containers |

**Escape red flags in config:** `privileged: true`, `hostPID: true`, `hostNetwork: true`, mounting `docker.sock`, running as root.

## 6. Runtime Monitoring Tools

| Tool | Notes |
| --- | --- |
| **auditd** | Classic Linux auditing; no container context; noisy |
| **Sysmon for Linux** | Sysmon-style events; limited container visibility |
| **Falco** | CNCF open-source; syscall-based (kernel module or **eBPF**); container + Kubernetes context; can log raw events or raise rule-based alerts |
| **Tetragon** | eBPF-based, can also **block** actions |
| **Commercial CWPP** | Wiz, CrowdStrike, Sysdig, Aqua, etc. |

**eBPF** = a safe way to run small programs inside the Linux kernel to observe syscalls, network and file events with low overhead. It's why modern tools can monitor every container from one host agent.

**Sidecar** = an extra container placed next to the app container in the same task/pod. Used when you can't install anything on the host (Fargate).

**Drift prevention** = containers should never change from their image. A new binary appearing or being executed that wasn't in the image = strong attack signal.

## 7. Serverless (Lambda) Theory

| Concept | Meaning |
| --- | --- |
| **Function** | Code + runtime (Python, Node.js, Java…) + config |
| **Trigger / event source** | What runs it: S3 upload, API Gateway HTTP request, EventBridge schedule, SQS message, Function URL |
| **Execution role** | IAM role the function uses — its permissions = the function's power |
| **Resource-based policy** | Who can invoke it (`AddPermission`); `Principal: *` = public |
| **Function URL** | Direct HTTPS endpoint; auth type `NONE` = anyone on the internet |
| **Layer** | Shared code/dependencies package (`PublishLayerVersion`) — can hide malicious code |
| **Environment variables** | Config — often contain secrets; the **role credentials** are also in env vars at runtime |
| **Cold start** | First run creates a new execution environment; reused ("warm") afterwards |
| **Limits** | Max 15 min run time; `/tmp` is the only writable path |
| **Logs** | Function output goes to **CloudWatch Logs** (`/aws/lambda/<name>`) |

### Lambda Logging Gaps

- `Invoke` is a **data event** → **not logged** by default. You see the code change, not every execution.
- What the function does in AWS **is** logged — as the function's **assumed role** with an SDK user agent.
- No host to install agents on → rely on CloudTrail, CloudWatch logs, code reviews, and CWPP.

### Lambda Attack Theory

| Tactic | Example | Evidence |
| --- | --- | --- |
| Initial access | Injection in function code leaks env vars (role creds) | Role creds used from external IP |
| Persistence | Backdoor function creating access keys via public Function URL | `CreateFunction*`, `AddPermission*`, `CreateFunctionUrlConfig*`, then `CreateAccessKey` by the Lambda role |
| Privilege escalation | Low-priv user edits code of high-priv function; or `PassRole` an admin role to a new function | `UpdateFunctionCode*`, `CreateFunction*` with powerful role |
| Impact | Function launches EC2 miners, deletes data | `RunInstances`, `SendCommand` from the Lambda role |

Related notes: [Monitoring Containers](../Monitoring%20AWS%20Workloads/Monitoring%20Containers.md), [AWS Lambda Theory](../Monitoring%20AWS%20Workloads/AWS%20Lambda%20Theory.md) · Next theory: [Cloud Attack Lifecycle](Cloud%20Attack%20Lifecycle.md)
