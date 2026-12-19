# cooked-k8s homelab

`cooked-k8s` is a self-hosted Kubernetes platform for home automation, media, software development and personal services. It runs on eight bare-metal Talos Linux nodes. Flux manages the Kubernetes platform and applications from Git.

## Explore the platform

| I want to | Start here |
| --- | --- |
| Understand how the lab fits together | [Cluster architecture](Cluster-Architecture), [hardware and nodes](Hardware-and-Nodes), [architecture decisions](Architecture-Decisions) |
| Find an application or check its dependencies | [Application catalog](Application-Catalog) |
| Inspect health or investigate an alert | [Monitoring and alerts](Monitoring-and-Alerts), [Kubernetes diagnostics](Kubernetes-Diagnostics) |
| Deploy a change or add a namespace | [Flux GitOps](Flux-GitOps), [namespace onboarding](Namespace-Onboarding), [CI and GitHub Actions](CI-and-GitHub-Actions) |
| Trace a connection | [Network architecture](Network-Architecture), [private DNS](Private-DNS), [Cloudflare Tunnel](Cloudflare-Tunnel) |
| Set up HTTPS or connect MCP tools | [Certificate management](Certificate-Management), [Cloudflare MCP Portals](Cloudflare-MCP-Portals) |
| Check access or security controls | [Identity and access](Identity-and-Access), [Kubernetes RBAC](Kubernetes-RBAC), [StackRox](StackRox) |
| Maintain the cluster or recover data | [Cluster maintenance](Cluster-Maintenance), [backup and recovery](Backup-and-Recovery), [disaster recovery](Disaster-Recovery) |

## How the platform works

| Capability | Design |
| --- | --- |
| Delivery | Reviewed GitHub `main` changes reconcile through Flux |
| Networking | Cilium Geneve with kube-proxy and policy enforcement on selected endpoints |
| DNS | Kubernetes cluster DNS with an opt-in resolver for private service names |
| Access | Microsoft Entra ID for Kubernetes administrators, plus application-specific identity and edge controls |
| Storage | Longhorn for replicated volumes, with external NFS for selected datasets |
| Recovery | Backblaze B2 for Longhorn and Restic backups, plus independently stored bootstrap credentials |
| Monitoring | Gatus, Zabbix, external Upptime and operator diagnostics |
| Security | Pod Security Admission and Kyverno for prevention. StackRox Central and Scanner V4 are deployed, with runtime collection inactive. |

## Configuration and operations

The [infrastructure repository](https://github.com/RovxBot/homelab-infra) contains the [Flux cluster configuration](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home), application manifests and automation. Use [monitoring and alerts](Monitoring-and-Alerts) to check service availability and [Kubernetes diagnostics](Kubernetes-Diagnostics) to inspect running resources.
