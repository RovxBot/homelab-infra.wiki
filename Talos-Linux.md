
# Talos Linux

[Home](Home) / [Cluster Architecture](Cluster-Architecture) / **Talos Linux**

## Overview

**Talos Linux** is the operating system for all eight nodes in `cooked-k8s`.

Talos is an immutable, API-managed Linux distribution designed specifically for Kubernetes. It replaces traditional server administration with declarative machine configuration.

| Property | Configuration |
| :--- | :--- |
| Operating System | Talos Linux |
| Architecture | AMD64 |
| Nodes | 8 |
| Control Plane | 3 nodes |
| Workers | 5 nodes |
| Container Runtime | containerd |
| Management | `talosctl` |
| Configuration | Declarative YAML |

> [!NOTE]
> Talos does not provide conventional SSH administration or a general-purpose package manager. Node configuration and diagnostics are managed through the Talos API.

## Cluster Topology

The cluster uses three control-plane nodes for Kubernetes API availability and etcd quorum.

| Role | Nodes | Responsibility |
| :--- | :--- | :--- |
| Control Plane | `metal0`, `metal2`, `metal3` | Kubernetes API, controllers, etcd |
| Worker | `metal4`–`metal8` | Application workloads |
| GPU | `metal4` | NVIDIA-accelerated workloads |

All nodes contribute to Longhorn storage, including control-plane nodes.

> [!IMPORTANT]
> The control plane requires quorum to operate. Never perform simultaneous maintenance on multiple control-plane nodes.

See [[Hardware and Nodes]] for node resources and storage allocation.

## Configuration Management

Talos configuration is maintained separately from Kubernetes GitOps configuration.

| Location | Purpose |
| :--- | :--- |
| Private `TalosConfigs` repository | Reusable patches and recovery documentation |
| Encrypted recovery storage | Complete machine configurations and credentials |
| `homelab-infra` | Kubernetes infrastructure and applications |

### Configuration Structure

The private `TalosConfigs` repository contains:

```text
TalosConfigs/
├── patches/
│   ├── cluster-api-entra-oidc.yaml
│   ├── cluster-network-cni-none.yaml
│   ├── cluster-proxy-cilium-cidr.yaml
│   ├── kubelet-node-ip-lan.json
│   └── nodes/
└── docs/
    ├── node-inventory.md
    └── runbooks/
```

These patches define reusable configuration changes. They are not complete machine configurations.

> [!CAUTION]
> Never commit generated machine configurations, `talosconfig`, kubeconfigs, cluster secrets, or private keys to Git. Even machine-configuration dry runs can expose sensitive material.

## Cluster Networking

Talos delegates Kubernetes pod networking to Cilium.

| Component | Configuration |
| :--- | :--- |
| Primary CNI | Cilium |
| Encapsulation | Geneve |
| Cilium Pod CIDR | `10.245.0.0/16` |
| Legacy Talos Node CIDR | `10.244.0.0/16` |
| Service Proxy | kube-proxy |
| Management LAN | `192.168.1.0/24` |

### Network Configuration

Three important configuration decisions are maintained through Talos patches:

1. **CNI management:** Talos stops managing Flannel, allowing Cilium to own pod networking.
2. **Node addresses:** Kubelet uses management LAN addresses instead of Cilium host interface addresses.
3. **Service routing:** kube-proxy's ClusterCIDR is aligned with Cilium's actual pod range.

> [!IMPORTANT]
> The Talos Node CIDR and Cilium Pod CIDR are intentionally different. Do not attempt to consolidate them without a separate network migration plan.

See [[Cilium]] and [[Network Architecture]].

## GPU Integration

`metal4` uses Talos system extensions for NVIDIA support.

Talos provides the GPU driver and container toolkit. The NVIDIA GPU Operator handles device discovery and Kubernetes resource advertisement.

| Component | Owner |
| :--- | :--- |
| NVIDIA Kernel Driver | Talos |
| Container Toolkit | Talos |
| GPU Discovery | NVIDIA GPU Operator |
| Kubernetes GPU Resource | `nvidia.com/gpu` |

> [!NOTE]
> GPU driver and toolkit upgrades must remain compatible with the Talos image and kernel. The GPU Operator is not configured to install replacement host drivers.

## Authentication and Access

Talos administration and Kubernetes administration use separate authentication mechanisms.

| Access | Authentication |
| :--- | :--- |
| Normal Kubernetes administration | Entra OIDC |
| Talos API administration | Client certificates |
| Emergency Kubernetes access | Recovery certificate credentials |

Entra OIDC maps application roles into Kubernetes RBAC groups:

- `homelab.admin`
- `homelab.operator`
- `homelab.viewer`

Certificate-based recovery access remains available independently of Entra.

Kubernetes OIDC authentication uses a public Entra application with browser-based login through `kubectl-oidc_login`. No client secret is required.

The OIDC configuration applies to the Kubernetes API server only. Talos API administration continues to use client certificates.

See [[Microsoft Entra ID]].

> [!IMPORTANT]
> Keep working recovery credentials available outside the cluster. An identity-provider outage must not prevent emergency infrastructure recovery.

See [[Identity and Access]].

## Node Management

Talos is managed using `talosctl`, while Kubernetes workloads are managed through `kubectl` and Flux.

### Basic Diagnostics

```bash
# Select local administrative credentials
export TALOSCONFIG="$HOME/.config/talos/cooked-k8s/talosconfig-entra"
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"

# Check Kubernetes nodes
kubectl get nodes -o wide

# Check Talos version for a selected node
talosctl --nodes "$NODE_IP" version

# Inspect node services
talosctl --nodes "$NODE_IP" services

# Check cluster-level reconciliation
flux get kustomizations -A
```

Set `NODE_IP` to the intended node's management LAN address using the trusted node inventory.

## Upgrades and Maintenance

Talos and Kubernetes upgrades are deliberate maintenance operations, not automatic GitOps deployments.

**Upgrade workflow:**

1. Check cluster, etcd, Flux, and Longhorn health.
2. Confirm Talos image, system extension, and Kubernetes compatibility.
3. Verify current recovery credentials and backups.
4. Follow the upgrade sequence appropriate to the Talos and Kubernetes versions being deployed, maintaining one node at a time and preserving control-plane quorum.
5. Confirm node readiness and storage health before proceeding.

> [!WARNING]
> Do not reboot or upgrade multiple nodes simultaneously. Stop the maintenance sequence if node readiness, control-plane health, or Longhorn volume robustness fails.

See [[Cluster Maintenance]] for upgrade procedures.

## Recovery

Recovery is based on encrypted machine configurations, trusted credentials, and reusable Talos patches.

The recovery process must preserve:

- Cluster identity and trust certificates.
- Existing etcd membership and quorum.
- Node-specific network configuration.
- Correct Talos installation targets.
- Longhorn disk identity and existing data.

> [!CAUTION]
> Never regenerate cluster secrets or bootstrap an existing cluster as a generic recovery step. These operations can invalidate existing trust or cluster state.

See [[Disaster Recovery]] for recovery procedures.

---

## Related Documentation

- [[Cluster Architecture]]
- [[Hardware and Nodes]]
- [[Kubernetes]]
- [[Cilium]]
- [[Identity and Access]]
- [[Cluster Maintenance]]
- [[Disaster Recovery]]

**Source:** Private `RovxBot/TalosConfigs` repository
