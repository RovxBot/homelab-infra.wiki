
# Kubernetes

[Home](Home) / [Cluster Architecture](Cluster-Architecture) / **Kubernetes**

## Overview

**cooked-k8s** is a self-hosted Kubernetes cluster running on eight Talos Linux nodes.

Kubernetes manages application scheduling, service discovery, container lifecycle, and persistent workloads. Infrastructure and application deployments are managed through Flux CD.

| Property | Configuration |
| :--- | :--- |
| Distribution | Talos-managed Kubernetes |
| Nodes | 8 |
| Control Plane | 3 nodes |
| Workers | 5 nodes |
| Container Runtime | containerd |
| CNI | Cilium |
| Service Proxy | kube-proxy |
| DNS | Kubernetes CoreDNS |
| Storage | Longhorn, NFS |
| GitOps | Flux CD |
| Authentication | Microsoft Entra OIDC |

> [!NOTE]
> Kubernetes and Talos versions are deliberately not pinned in this document. Use `kubectl version` and `talosctl version` to check installed versions.

## Workload Architecture

Applications are deployed using native Kubernetes workload controllers.

| Controller | Purpose | Examples |
| :--- | :--- | :--- |
| Deployment | Stateless and managed application workloads | Gitea, Immich, Home Assistant |
| StatefulSet | Persistent stateful services | Databases |
| DaemonSet | Node-level services | Cilium, kube-proxy, Longhorn |
| Job | One-time operations | Database initialization |
| CronJob | Scheduled operations | Backups, maintenance |

Kubernetes schedules workloads according to resource availability, node constraints, tolerations, and application requirements.

### Scheduling

The cluster has several scheduling considerations:

- **Control-plane nodes:** Tainted to protect control-plane capacity.
- **Storage:** Longhorn components tolerate control-plane taints.
- **GPU workloads:** NVIDIA resources are available on `metal4`.
- **Pinned workloads:** Some applications require specific nodes or host ports.
- **Priority classes:** Critical workloads can take precedence under resource pressure.

Custom priority classes include:

| Priority Class | Purpose |
| :--- | :--- |
| `wotlk-critical` | Protect essential game-server workloads |
| `media-low` | Lower-priority media workloads |
| `longhorn-critical` | Longhorn storage services |

> [!IMPORTANT]
> Node affinity and hard scheduling constraints can prevent workloads from moving during maintenance. Check placement requirements before draining nodes.

See [[Hardware and Nodes]].

## Namespaces

Namespaces separate applications and infrastructure services into logical management boundaries.

### Infrastructure

| Namespace | Purpose |
| :--- | :--- |
| `kube-system` | Kubernetes and Cilium components |
| `flux-system` | GitOps controllers |
| `longhorn-system` | Distributed storage |
| `kyverno` | Admission policy engine |
| `monitoring` | Gatus health monitoring |
| `diagnostics` | Kubernetes MCP diagnostics |
| `cloudflared` | Cloudflare Tunnel |
| `wireguard` | WireGuard networking |

### Applications

| Namespace | Services |
| :--- | :--- |
| `gitea` | Gitea and supporting services |
| `gitea-runners` | Self-hosted CI runners |
| `immich` | Photo management |
| `media` | Jellyfin and media applications |
| `home-assistant` | Home automation |
| `security` | Vaultwarden |
| `wotlk` | AzerothCore WotLK |
| `mop` | Mists of Pandaria server |
| `openbrew` | Brewing management |

Additional applications use dedicated namespaces where appropriate.

> [!NOTE]
> Namespaces provide logical separation and RBAC boundaries, but do not automatically provide network isolation.

## Networking and Services

Cilium provides pod networking using a Geneve overlay. Kubernetes service routing is retained through kube-proxy.

| Component | Configuration |
| :--- | :--- |
| Pod Network | `10.245.0.0/16` |
| Service Discovery | CoreDNS |
| Pod Networking | Cilium |
| Service Routing | kube-proxy |
| Internal Services | ClusterIP |
| LAN Access | Selected NodePort services |
| External Access | Cloudflare Tunnel / WireGuard |

### Service Exposure

Applications are exposed according to their access requirements.

| Method | Purpose |
| :--- | :--- |
| ClusterIP | Internal service-to-service communication |
| NodePort | Selected services accessible from trusted networks |
| Cloudflare Tunnel | Managed external HTTPS routing |
| WireGuard | Private networking and selected public-edge routing |
| HostPort | Dedicated game-server listeners on selected nodes |
| HostNetwork | Home Assistant LAN multicast and device discovery |

> [!IMPORTANT]
> NodePort services are intended for trusted-network access unless explicitly included in the approved edge design. They must not be exposed through unrestricted WAN port forwarding.

> [!NOTE]
> Cilium network policy enforcement is intentionally disabled. NetworkPolicy manifests may exist, but they are not an active Cilium isolation boundary.

See [[Network Architecture]] and [[Cilium]].

## Persistent Storage

Kubernetes uses PersistentVolumes (PV) and PersistentVolumeClaims (PVC) to provide storage to applications.

| Storage | Purpose |
| :--- | :--- |
| Longhorn | Distributed persistent block storage |
| NFS | Shared datasets and media storage |
| Backblaze B2 | Off-cluster backup destination |

Longhorn is the default Kubernetes StorageClass, with three replicas for standard volumes.

Some applications use dedicated storage classes or existing NFS volumes.

> [!WARNING]
> Persistent storage is not automatically preserved when a PVC is deleted. Reclaim policies differ between storage classes; check the PV and its reclaim policy before deleting storage resources.

See [[Longhorn]] and [[Backup and Recovery]].

## Security and Access

Kubernetes administration uses Entra OIDC with role-based access control.

| Role | Access |
| :--- | :--- |
| `homelab.admin` | Full cluster administration |
| `homelab.operator` | Diagnostics, pod exec, attach and port-forwarding |
| `homelab.viewer` | Read-only access to approved Kubernetes resources |

> [!IMPORTANT]
> The operator role does not have direct Secret API permissions, but pod execution and attachment can provide indirect access to sensitive application data. Treat operator access as privileged.

Additional security controls include:

- **Pod Security Admission:** Namespace-specific workload security levels.
- **Kyverno:** Policy-based admission and governance.
- **SOPS / age:** Encryption of Git-stored Kubernetes secrets.
- **Service Accounts:** Workload identities with scoped permissions.
- **CI Validation:** Configuration and policy checks before deployment.

> [!IMPORTANT]
> Pod Security Admission is configured per namespace. Some workloads require explicit `privileged` or `baseline` settings; the entire cluster is not uniformly `restricted`.

See [[Identity and Access]], [[Kubernetes RBAC]], and [[Kyverno]].

## GitOps Management

Flux CD manages Kubernetes resources from the `homelab-infra` repository.

```text
GitHub
  |
  v
Flux Source Controller
  |
  v
Flux Kustomizations
  |
  +-- Infrastructure
  +-- Networking
  +-- Storage
  +-- Security
  +-- Applications
```

The cluster's primary Flux entrypoint is:

[`clusters/home/`](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home)

Flux uses Kustomize and Helm to reconcile the desired state. SOPS-encrypted secrets are decrypted in the cluster.

> [!IMPORTANT]
> Git is the source of truth for Flux-managed resources. Avoid direct changes to live objects unless performing a documented emergency recovery operation.

See [[Flux GitOps]].

## Administration

Normal administration uses the Entra-authenticated Kubernetes configuration.

### Health and Inventory

```bash
# Select Entra authentication
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"

# Cluster identity
kubectl config current-context
kubectl auth whoami

# Nodes and namespaces
kubectl get nodes -o wide
kubectl get namespaces

# Workload controllers
kubectl get deployments,statefulsets,daemonsets -A

# Storage
kubectl get storageclass
kubectl get pvc -A

# Resource utilisation
kubectl top nodes
kubectl top pods -A

# GitOps reconciliation
flux get kustomizations -A
```

### Troubleshooting

```bash
# Recent cluster events
kubectl get events -A --sort-by=.lastTimestamp

# Application logs
kubectl logs -n <namespace> <pod>

# Workload details
kubectl describe pod -n <namespace> <pod>
```

> [!TIP]
> Start with workload status, events, and logs before restarting a pod. Restarting can remove useful evidence of the original failure.

For remote read-only diagnostics, the cluster also provides a Kubernetes MCP endpoint.

See [[Kubernetes Diagnostics]] and [[Troubleshooting Guide]].

---

## Related Documentation

- [[Cluster Architecture]]
- [[Hardware and Nodes]]
- [[Talos Linux]]
- [[Flux GitOps]]
- [[Network Architecture]]
- [[Longhorn]]
- [[Identity and Access]]
- [[Cluster Maintenance]]

**Source:** [Kubernetes configuration](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home)
