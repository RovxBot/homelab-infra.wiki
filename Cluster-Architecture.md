# Cluster architecture

[Home](Home) / **Cluster Architecture**

`cooked-k8s` is a bare-metal Talos Kubernetes cluster that runs application workloads and its own infrastructure services. GitHub and Flux own desired state; Kubernetes controllers handle placement and reconciliation; independent recovery material is retained outside the cluster.

## Design goals

- **Recoverable:** avoid depending on a failed in-cluster service to restore the cluster.
- **Understandable:** keep application, platform, networking and identity responsibilities distinct.
- **Conservative:** protect storage replicas, node capacity and critical controllers during upgrades.
- **Auditable:** treat Git, CI and dated acceptance evidence as part of operations.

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
    Health[Gatus / diagnostics] -->|observations| API
```

The arrows describe control, traffic and data paths—not an assumption that every application is publicly reachable. Cilium provides pod connectivity, while kube-proxy retains Kubernetes service routing.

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
| Kubescape, Gatus | Assessments, freshness and operational health |

## Failure boundaries

Three control-plane nodes preserve quorum under an individual control-plane failure; five workers supply general workload capacity. All eight nodes can contribute Longhorn disks, so losing a node can affect both computing and storage placement.

A failed application is distinct from a failed node, broken networking, or loss of a remote backup credential. Restoring Kubernetes from Git does **not** restore databases, media files or secrets by itself. [[Backup and Recovery]] explains the layers.

## Design decisions

Kubernetes nodes use Talos rather than a general-purpose SSH-managed Linux distribution. Cilium runs as the primary CNI with `policyEnforcementMode: never`; NetworkPolicies are not an enforced isolation boundary. Monitoring uses Gatus, Upptime and targeted diagnostics rather than a large Prometheus/Grafana/Loki stack.

GitHub stays outside the cluster as the infrastructure GitOps source, while self-hosted Gitea serves independent development workflows. High-risk upgrades and workload security exceptions are reviewed separately from routine maintenance.

## Where to go next

- [[Hardware and Nodes]] — machine roles and storage placement.
- [[Kubernetes]] and [[Talos Linux]] — platform operation.
- [[Network Architecture]] — exposure and trust boundaries.
- [[Flux GitOps]] — change and reconciliation model.
- [Cluster composition](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home) — authoritative manifests.
