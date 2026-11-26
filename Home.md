# cooked-k8s homelab

`cooked-k8s` is an eight-node, bare-metal Kubernetes environment built on Talos Linux. Its infrastructure and applications are declared in Git, reconciled by Flux, and operated with explicit security and recovery boundaries. This wiki explains how the system fits together, why it is designed this way, and how to inspect it safely.

> [!IMPORTANT]
> This is documentation of a personal, opinionated homelab, not a production-ready reference deployment. A merged manifest, a healthy controller, and an accepted end-to-end capability are different levels of evidence.

## Start here

| Area | Read this first | Then explore |
| --- | --- | --- |
| Platform | [[Cluster Architecture]] | [[Hardware and Nodes]], [[Talos Linux]], [[Kubernetes]] |
| Delivery | [[Flux GitOps]] | [[Renovate]] |
| Connectivity | [[Network Architecture]] | [[Cilium]], [[Cloudflare Tunnel]], [[WireGuard]], [[Oracle Cloud Infrastructure]] |
| Identity and policy | [[Identity and Access]] | [[Microsoft Entra ID]], [[Kubernetes RBAC]], [[SOPS and Secrets]] |
| Security assessment | [[Kubescape]] | [[Identity and Access]] |
| Storage and continuity | [[Longhorn]] | [[Backblaze B2]], [[Backup and Recovery]] |
| Applications | [[Home Assistant]] | Application manifests in the repository |

## At a glance

| Capability | Current design |
| --- | --- |
| Cluster | Eight Talos nodes; three control-plane nodes and five workers |
| Networking | Cilium Geneve CNI, with kube-proxy retained |
| Persistent storage | Longhorn distributed volumes, generally three replicas |
| GitOps | GitHub `main` to Flux; reviewed changes and reconciliation |
| Identity | Microsoft Entra OIDC for normal Kubernetes administration |
| Secrets | SOPS-encrypted YAML with age recipients |
| Observability | Gatus, external Upptime, Metrics Server, events and live logs |
| Off-site backups | Longhorn and Restic repositories in Backblaze B2 |

## How changes reach the cluster

```mermaid
flowchart LR
    Author[Reviewed pull request] --> Main[GitHub main]
    Main --> Flux[Flux reconciliation]
    Flux --> K8s[Infrastructure and apps]
    K8s --> Health[Gatus and diagnostics]
    Health -.-> Review[Human investigation]
    Review -.-> Author
```

GitHub is the source of desired state, even though the environment also hosts its own Gitea service. GitOps changes do not imply that application data or backups are stored in Git.

## Operating principles

- **Review before reconciliation.** Higher-risk updates are isolated, and production changes use manual merges.
- **Preserve recoverability.** Storage maintenance requires healthy replicas and verified remote recovery points.
- **Separate duties.** Entra authenticates, Kubernetes RBAC authorises, Kyverno/PSA prevent unsafe workloads, and Kubescape assesses posture and vulnerabilities.
- **Keep exposure intentional.** Cloudflare Tunnel and the OCI WireGuard edge serve different purposes; private node ports are not public WAN routes.
- **Do not overstate network isolation.** Cilium `policyEnforcementMode: never` is intentional. Existing NetworkPolicy resources do not enforce traffic restrictions.
- **Use evidence, not assumptions.** Scanner readiness, a green reconciliation, and an application-level recovery test answer different questions.

## Where to find the source

- [Infrastructure repository](https://github.com/RovxBot/homelab-infra) — GitOps manifests, automation and current configuration.
- [Cluster entry point](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home) — Flux reconciliation graph.
- [Architecture decisions](https://github.com/RovxBot/homelab-infra/tree/main/docs/decisions) — accepted constraints and trade-offs.
- [Operations and evidence](https://github.com/RovxBot/homelab-infra/tree/main/docs) — retained specialised recovery procedures, code-local records and dated evidence; current component operations are maintained in this Wiki.

The wiki is the maintained human-facing guide. Specific source files and dated evidence remain in the repositories; they should be linked, not copied into multiple wiki pages.
