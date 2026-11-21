
# Cluster Architecture

[Home](Home) / [Platform](Platform) / **Cluster Architecture**

> [!NOTE]
> This page describes the overall cluster design. Individual components have dedicated documentation covering their configuration, operation, and recovery.

## Overview

**cooked-k8s** is an eight-node, bare-metal Kubernetes cluster running Talos Linux.

The platform uses Flux CD to manage infrastructure and application deployments through GitOps, with distributed storage and integrated networking, security, and backup services.

| Property | Configuration |
| :--- | :--- |
| Cluster | `cooked-k8s` |
| Platform | Bare-metal Kubernetes |
| Operating System | Talos Linux |
| Architecture | x86-64 |
| Nodes | 8 |
| Control Plane | 3 nodes, etcd quorum |
| Container Runtime | containerd |
| CNI | Cilium (Geneve) |
| Storage | Longhorn |
| Deployment | Flux CD / Kustomize |
| Configuration Source | [homelab-infra](https://github.com/RovxBot/homelab-infra) |

## Cluster Nodes

All eight nodes participate in Kubernetes and are registered as Longhorn storage nodes. Individual disks may become unschedulable when capacity thresholds are reached.

| Node | Logical CPUs | Memory | Additional Hardware |
| :--- | ---: | ---: | :--- |
| `metal0` | 4 | 8 GB | — |
| `metal2` | 4 | 8 GB | — |
| `metal3` | 4 | 8 GB | — |
| `metal4` | 12 | 32 GB | NVIDIA GPU |
| `metal5` | 4 | 8 GB | — |
| `metal6` | 4 | 8 GB | — |
| `metal7` | 4 | 16 GB | — |
| `metal8` | 4 | 16 GB | — |
| **Total** | **40** | **104 GB** | **1 GPU** |

*CPU values represent Kubernetes logical CPU capacity. Memory is rounded nominal capacity; allocatable resources are lower.*

> [!NOTE]
> Nodes have different hardware capabilities. Workload scheduling and storage placement must account for available CPU, memory, disk capacity, and GPU requirements.

Hardware specifications and node-specific configurations are documented in [[Hardware and Nodes]].

## Logical Architecture

```text
                    GitHub
                homelab-infra
                       |
                       v
                   Flux CD
                       |
            +----------+----------+
            |                     |
            v                     v
       Infrastructure         Applications
            |                     |
     +------+------+       +------+------+
     |      |      |       |      |      |
   Cilium Longhorn Security Media  Home  Gaming
                                  Apps
            |                     |
            +----------+----------+
                       |
                 Kubernetes
                       |
                 Talos Linux
                       |
                8 Bare-Metal
                    Nodes
```

### Core Components

| Layer | Responsibility |
| :--- | :--- |
| **Talos Linux** | Immutable, API-managed node operating system |
| **Kubernetes** | Container orchestration and workload scheduling |
| **Flux CD** | GitOps reconciliation and deployment |
| **Cilium** | Pod networking and service connectivity |
| **Longhorn** | Distributed persistent block storage |
| **Kyverno / PSA** | Admission policies and workload security |
| **SOPS / age** | Encrypted configuration secrets |
| **Gatus / Upptime** | Internal health checks and external availability |

## GitOps Architecture

GitHub is the source of truth for the cluster's desired state.

Flux monitors the `main` branch and reconciles Kubernetes resources automatically.

```text
homelab-infra/
|
+-- clusters/
|   +-- home/           # Flux entrypoint
|
+-- infra/              # Platform infrastructure
+-- apps/               # Application manifests
+-- secrets/            # SOPS-encrypted secrets
+-- terraform/          # External cloud infrastructure
+-- scripts/            # Validation and operations
```

### Deployment Flow

1. Infrastructure changes are committed to Git.
2. GitHub Actions validates the proposed configuration.
3. Changes are reviewed and merged into `main`.
4. Flux detects the new revision.
5. Kubernetes resources are reconciled to the desired state.

> [!IMPORTANT]
> Flux-managed resources should not be modified directly in the cluster. Changes must be made in Git to prevent configuration drift or unintended reversions.

See [[Flux GitOps]] for reconciliation, dependency ordering, and deployment procedures.

## Networking

Cilium provides the primary Kubernetes CNI using Geneve encapsulation.

| Component | Configuration |
| :--- | :--- |
| Primary CNI | Cilium |
| Routing | Geneve overlay |
| Pod Network | `10.245.0.0/16` |
| IPAM | Cilium Cluster Pool |
| Service Proxy | kube-proxy |
| Network Policy Enforcement | Disabled intentionally |
| Public Routing | Cloudflare Tunnel / WireGuard |
| CNI Chaining | portmap |
| Public Edge Reverse Proxy | Caddy |

The cluster uses Cloudflare Tunnel for managed public services and a separate Oracle Cloud WireGuard edge for selected applications.

> [!IMPORTANT]
> Cilium network policy enforcement is intentionally disabled. NetworkPolicy resources do not provide active Cilium traffic isolation in this configuration.

See [[Network Architecture]] and [[Cilium]] for networking details.

## Storage and Backups

Longhorn provides distributed block storage across all eight nodes.

| Feature | Design |
| :--- | :--- |
| Storage Platform | Longhorn |
| Participating Nodes | All 8 |
| Default Replication | 3 replicas |
| Backup Destination | Backblaze B2 |
| Application Backups | Workload-specific backup jobs |
| Recovery | Longhorn and independent application recovery procedures |

Longhorn uses local disks for replicated storage, while Backblaze B2 provides off-cluster backup storage.

> [!WARNING]
> Node maintenance affects both Kubernetes workloads and Longhorn storage. Verify volume health, replica availability, and disk schedulability before draining, rebooting, or removing nodes.

See [[Longhorn]] and [[Backup and Recovery]].

## Identity and Security

Cluster administration uses Microsoft Entra ID with Kubernetes RBAC.

| Component | Purpose |
| :--- | :--- |
| Entra ID | OIDC authentication |
| Kubernetes RBAC | Administrative permissions |
| SOPS / age | Git-stored secret encryption |
| Kyverno | Admission policy enforcement |
| Pod Security Admission | Namespace security standards |
| Talos Certificates | Emergency recovery access |

> [!IMPORTANT]
> Talos recovery credentials, Kubernetes private keys, and unencrypted secrets are not stored in this public repository. Recovery material is maintained separately.

See [[Identity and Access]] and [[SOPS and Secrets]].

## Cluster Operations

The cluster is designed around automated deployments and controlled maintenance.

| Function | Tool |
| :--- | :--- |
| Configuration Management | Flux CD |
| Dependency Updates | Renovate |
| CI Validation | GitHub Actions |
| Internal Monitoring | Gatus |
| External Monitoring | Upptime |
| Diagnostics | Kubernetes MCP, kubectl, Talos |
| Backup Storage | Backblaze B2 |

### Basic Health Checks

```bash
# Kubernetes nodes
kubectl get nodes -o wide

# Flux reconciliation
flux get kustomizations -A

# Resource utilisation
kubectl top nodes

# Longhorn volumes
kubectl -n longhorn-system get volumes.longhorn.io
```

> [!NOTE]
> The cluster does not use a dedicated Prometheus, Grafana, or Loki stack. Diagnostics rely on live Kubernetes metrics, events, logs, and purpose-built health checks.

See [[Monitoring and Alerts]] and [[Cluster Maintenance]].

---

## Related Documentation

- [[Hardware and Nodes]]
- [[Talos Linux]]
- [[Flux GitOps]]
- [[Network Architecture]]
- [[Longhorn]]
- [[Identity and Access]]
- [[Cluster Maintenance]]

**Source:** [Cluster configuration](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home)
