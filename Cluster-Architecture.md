# Cluster architecture

[Home](Home) / **Cluster Architecture**

`cooked-k8s` is a bare-metal Talos Kubernetes cluster that runs application workloads and its own infrastructure services. GitHub and Flux own desired state; Kubernetes controllers handle placement and reconciliation; independent recovery material is retained outside the cluster.

## Architecture

```mermaid
flowchart TD
    Admin[Administrator] -->|Entra OIDC| API[Kubernetes API]
    Repo[GitHub main] -->|source| Flux[Flux controllers]
    Flux -->|reconcile| API
    API -->|schedule| Apps[Application workloads]
    API -->|manage| Platform[Platform services]
    Platform --> CNI[Cilium + kube-proxy]
    Platform --> Storage[Longhorn]
    Apps -->|PVCs| Storage
    Edge[Cloudflare Tunnel / OCI edge] -->|selected routes| Apps
    Storage -->|remote backups| B2[Backblaze B2]
    Health[Gatus / Zabbix / diagnostics] -->|observations| API
```

Cilium connects Pods over the node network. kube-proxy routes Kubernetes Services. Cloudflare and the OCI edge forward requests to selected applications.

## Responsibilities

| Layer | Primary responsibility |
| --- | --- |
| Talos | Immutable node operating system and Kubernetes bootstrap |
| Kubernetes | Scheduling, APIs, workload controllers and RBAC |
| Flux | Reconciliation of reviewed Git state |
| Cilium | Pod network connectivity over Geneve |
| Longhorn | Replicated Kubernetes persistent volumes |
| Edge | Approved private and public access paths |
| Entra, PSA, Kyverno | Human identity and preventive workload controls |
| [StackRox](StackRox) | Central and Scanner V4 infrastructure. Secured-cluster enrollment is inactive. |
| Gatus, Zabbix, Upptime | Availability and telemetry |
| [Private DNS](Private-DNS) | Shared Flux-managed CoreDNS for opted-in workloads, with Talos-managed Kubernetes DNS as its upstream |

## Failure boundaries

Three control-plane nodes preserve quorum under an individual control-plane failure; five workers supply general workload capacity. All eight nodes can contribute Longhorn disks, so losing a node can affect both computing and storage placement.

GitOps reconstructs Kubernetes resources. Databases, media files and bootstrap credentials have separate [backup and recovery paths](Backup-and-Recovery).

## Management and ownership

Talos nodes are managed through the Talos API. Cilium uses `policyEnforcementMode: default`, which enforces each traffic direction when an active policy selects the endpoint. The private resolver and StackRox Central use scoped policies. [Cilium](Cilium) · [Private DNS](Private-DNS)

GitHub hosts the infrastructure source that Flux reconciles. The lab also runs Gitea for its independent development and CI workflows. Talos machine configuration and OCI Terraform are managed separately from the Kubernetes GitOps graph.

## Where to go next

- [[Hardware and Nodes]] — machine roles and storage placement.
- [[Kubernetes]] and [[Talos Linux]] — platform operation.
- [[Network Architecture]] — exposure and trust boundaries.
- [[Flux GitOps]] — change and reconciliation model.
- [Cluster composition](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home) — authoritative manifests.
