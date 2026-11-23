
# cooked-k8s

**A personal Kubernetes homelab powered by Talos Linux and Flux GitOps.**

An eight-node, self-hosted infrastructure platform built for automation, security, reliability, and experimentation.

Infrastructure and applications are managed declaratively through Git, with Flux continuously reconciling the cluster against the configuration stored in GitHub.

[Source Repository](https://github.com/RovxBot/homelab-infra) | [System Status](https://rovxbot.github.io/homelab-uptime/) | [Issues](https://github.com/RovxBot/homelab-infra/issues)

---

## Infrastructure Overview

| Component | Technology |
| :--- | :--- |
| **Cluster** | 8-node Talos Linux Kubernetes |
| **Networking** | Cilium (Geneve), kube-proxy |
| **Persistent Storage** | Longhorn (3-replica default) |
| **Backups** | Backblaze B2 |
| **Identity** | Microsoft Entra ID, OIDC |
| **Secrets Management** | SOPS, age |
| **External Access** | Cloudflare Tunnel, WireGuard |
| **Cloud Infrastructure** | Oracle Cloud Infrastructure |
| Security | PSA, Kyverno admission policies, Kubescape posture and vulnerability assessments, scoped runtime canary |
| Monitoring | Gatus service health and assessment freshness, GitHub incident automation, Upptime external status |
| GitOps | Flux with reviewed namespace onboarding, dependency ordering and protected resource lifecycle |
| Automation | GitHub Actions, self-hosted Gitea runners and grouped Renovate maintenance |



## Architecture

The homelab follows a GitOps-first approach. Infrastructure changes are reviewed and committed before being reconciled into the cluster.

**GitHub (main) → Flux CD → Kubernetes → Applications**

The platform is organised around four core principles:

- **Declarative:** Infrastructure and application configuration is stored in Git.
- **Automated:** Flux handles deployment and reconciliation, while Renovate manages dependency updates.
- **Recoverable:** Persistent data and recovery assets are backed up independently.
- **Secure:** Identity-based access, encrypted secrets, and workload security controls protect the platform.

## Hosted Services

The cluster hosts a mixture of infrastructure services, personal applications, and development environments.

| Category | Examples |
| :--- | :--- |
| **Development** | Gitea, self-hosted Actions runners |
| **Media** | Immich, Jellyfin, Sonarr, Radarr |
| **Home Automation** | Home Assistant, BirdNET-Go |
| **Security** | Vaultwarden |
| **Productivity** | Invoice Ninja, Stirling PDF, Memos |
| **Gaming** | AzerothCore (World of Warcraft) |
| **Other** | OpenBrew, Koito, Homepage |

See [[Applications Overview]] for application architecture, configuration, and operational documentation.

---

## Documentation

Documentation is organised by infrastructure component and operational responsibility.

| Section | Description |
| :--- | :--- |
| [[Cluster Architecture]] | Platform overview, hardware, Talos, and Kubernetes |
| [[Network Architecture]] | Cluster networking, external connectivity, and routing |
| [[Identity and Access]] | Authentication, authorisation, and security controls |
| [[Longhorn]] | Persistent storage, replication, and backups |
| [[CI and GitHub Actions]] | Deployment workflows, automation, and maintenance |
| [[Applications Overview]] | Hosted applications and their configurations |
| [[Troubleshooting Guide]] | Diagnostics, common issues, and recovery procedures |

Use the wiki sidebar to navigate the complete documentation.

---

## Repository

The [homelab-infra](https://github.com/RovxBot/homelab-infra) repository contains the declarative configuration used to operate the cluster.

| Directory | Purpose |
| :--- | :--- |
| `clusters/` | Flux reconciliation and cluster entrypoints |
| `infra/` | Core infrastructure and platform components |
| `apps/` | Application deployments and configuration |
| `secrets/` | SOPS-encrypted Kubernetes secrets |
| `terraform/` | Oracle Cloud infrastructure |
| `scripts/` | Automation, validation, and operational tooling |

**Configuration is maintained in Git. Operational documentation is maintained in this wiki.**

