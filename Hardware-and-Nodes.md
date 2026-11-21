
# Hardware and Nodes

[Home](Home) / [Cluster Architecture](Cluster-Architecture) / **Hardware and Nodes**

## Overview

**cooked-k8s** runs on eight physical nodes, each contributing compute capacity and local storage to the Kubernetes cluster.

| Resource | Total |
| :--- | :--- |
| Nodes | 8 |
| Logical CPUs | 40 |
| Approximate Memory | 104 GiB |
| GPU Resources | 1 NVIDIA GPU |
| Longhorn Storage Locations | 12 |
| Operating System | Talos Linux |
| Architecture | x86-64 |

> [!NOTE]
> CPU values represent Kubernetes-reported logical CPUs. Memory figures are rounded nominal capacities, not resources available exclusively to workloads.

## Node Inventory

| Node | Logical CPUs | RAM | Longhorn Locations | GPU |
| :--- | ---: | ---: | ---: | :--- |
| `metal0` | 4 | 8 GiB | 1 | — |
| `metal2` | 4 | 8 GiB | 2 | — |
| `metal3` | 4 | 8 GiB | 1 | — |
| `metal4` | 12 | 32 GiB | 1 | NVIDIA |
| `metal5` | 4 | 8 GiB | 2 | — |
| `metal6` | 4 | 8 GiB | 2 | — |
| `metal7` | 4 | 16 GiB | 2 | — |
| `metal8` | 4 | 16 GiB | 1 | — |
| **Total** | **40** | **104 GiB** | **12** | **1** |

All eight nodes were confirmed Kubernetes Ready during the inventory review.

### Node Roles

The cluster uses three control-plane nodes and five workers.

| Role | Nodes |
| :--- | :--- |
| Control Plane | `metal0`, `metal2`, `metal3` |
| Worker | `metal4`, `metal5`, `metal6`, `metal7`, `metal8` |

Control-plane nodes manage Kubernetes API services and etcd quorum. Worker nodes run application workloads.

All eight nodes participate in Longhorn storage.

> [!IMPORTANT]
> Control-plane maintenance must be performed one node at a time to preserve etcd quorum.

## Storage Layout

Longhorn uses local filesystem paths on the cluster nodes to provide distributed Kubernetes storage.

| Node | Primary Storage | Additional Storage |
| :--- | :--- | :--- |
| `metal0` | Default | — |
| `metal2` | Default | Extra |
| `metal3` | Default | — |
| `metal4` | Default | — |
| `metal5` | Default | Extra |
| `metal6` | Default | Extra |
| `metal7` | Default | Extra |
| `metal8` | Default | — |

**Storage paths**

- Default: `/var/lib/longhorn/`
- Additional: `/var/lib/longhorn/extra`

A Longhorn storage location is not necessarily a separate physical drive. Some default locations use space on the node's installed system disk.

### Storage Policy

| Setting | Configuration |
| :--- | :--- |
| Default Replicas | 3 |
| Minimum Free Space | 25% |
| Storage Over-provisioning | 100% |
| Replica Auto-balance | Least-effort |
| Concurrent Rebuilds | 1 per node |
| Degraded Volume Creation | Disabled |

> [!IMPORTANT]
> Every node contributes storage, including control-plane nodes. Longhorn tolerates the control-plane scheduling taint so storage components can operate across the cluster.

> [!WARNING]
> Kubernetes node readiness does not guarantee Longhorn disk schedulability. Check available space and healthy replicas before changing node availability.

See [[Longhorn]] for disk configuration, replication, and recovery.

## GPU Node

`metal4` provides the cluster's NVIDIA GPU resource.

| Component | Configuration |
| :--- | :--- |
| Node | `metal4` |
| GPU Resource | `nvidia.com/gpu: 1` |
| Driver Management | Talos system extensions |
| Container Toolkit | Talos-managed |
| GPU Integration | NVIDIA GPU Operator |
| Runtime Class | `nvidia` |

Talos manages the NVIDIA driver and container toolkit. The GPU Operator is configured for device discovery and Kubernetes integration rather than driver installation.

> [!NOTE]
> GPU availability is verified from Kubernetes node capacity. The GPU Operator's reconciliation health must be checked separately.

## Node-Pinned Infrastructure

Some workloads depend on specific nodes for hardware or network connectivity.

| Node | Dependency |
| :--- | :--- |
| `metal4` | NVIDIA GPU, WotLK Worldserver |
| `metal7` | WireGuard Gateway, WotLK Authserver, OCI media backend addresses |

> [!IMPORTANT]
> Maintenance on these nodes can interrupt services beyond the workloads directly running on them. Review external routing and application dependencies before taking either node offline.

See [[WireGuard]] and [[Network Architecture]].

## Talos Node Management

Talos Linux is managed through its API rather than traditional SSH administration.

Configuration is separated into:

| Location | Responsibility |
| :--- | :--- |
| `homelab-infra` | Kubernetes and application configuration |
| Private `TalosConfigs` repository | Talos patches and recovery documentation |
| Encrypted recovery storage | Machine configurations and administrative credentials |

Machine configurations and private credentials must never be committed to the public repository.

See [[Talos Linux]] for node management and upgrades.

## Maintenance

Nodes serve both compute and storage workloads, so maintenance must consider both systems.

**Before taking a node offline:**

1. Confirm Kubernetes and Flux health.
2. Check Longhorn volume robustness.
3. Verify replica placement and available storage.
4. Confirm workloads can tolerate the node becoming unavailable.
5. Drain or maintain only one node at a time.

### Useful Commands

```bash
# Node inventory and readiness
kubectl get nodes -o wide

# Node resource utilisation
kubectl top nodes

# Longhorn storage nodes
kubectl -n longhorn-system get nodes.longhorn.io

# Inspect a specific node
kubectl describe node metal4
```

> [!CAUTION]
> Do not remove storage disks, reboot multiple nodes, or change scheduling constraints without checking Longhorn replica health and recovery capacity.

---

## Related Documentation

- [[Cluster Architecture]]
- [[Talos Linux]]
- [[Kubernetes]]
- [[Longhorn]]
- [[Cluster Maintenance]]
- [[Backup and Recovery]]

**Source:** [Node storage configuration](https://github.com/RovxBot/homelab-infra/tree/main/infra/longhorn-node-disks)
