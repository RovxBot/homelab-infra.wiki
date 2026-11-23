# Hardware and nodes

[Home](Home) / **Hardware and Nodes**

`cooked-k8s` consists of eight physical, disk-bearing Talos nodes. The control plane and worker roles are separate, but Longhorn uses eligible storage devices across the entire cluster. This page documents role placement and hardware operating considerations; private disk identities and recovery commands are maintained separately.

## Node inventory

| Node | Kubernetes role | Longhorn participation |
| --- | --- | --- |
| `metal0` | Control plane | Yes |
| `metal2` | Control plane | Yes |
| `metal3` | Control plane | Yes |
| `metal4` | Worker | Yes |
| `metal5` | Worker | Yes |
| `metal6` | Worker | Yes |
| `metal7` | Worker | Yes |
| `metal8` | Worker | Yes |

The fleet has heterogeneous CPU, memory and disk capacities; it should not be treated as eight identical scheduling targets. Consult the live Node inventory and the protected Talos hardware records before planning changes based on exact capacities.

## Storage layout

The default Longhorn path is `/var/lib/longhorn/`. Some machines have a separately configured `/var/lib/longhorn/extra` storage location. Per-node disk definitions live in [infra/longhorn-node-disks](https://github.com/RovxBot/homelab-infra/tree/main/infra/longhorn-node-disks), which is the authoritative placement inventory.

A Longhorn storage path is not necessarily an independent physical disk. Verify the underlying block device and filesystem before making decisions about replica fault domains or replacing drives. Never derive disk replacement instructions solely from a Kubernetes PV name.

## Scheduling considerations

- Three control-plane nodes are maintained to preserve Kubernetes quorum.
- Longhorn components tolerate the control-plane taint because those machines are storage participants.
- Replica placement must remain healthy and physically distinct before node maintenance.
- CPU-heavy Gitea build jobs and vulnerability scans compete with application and storage headroom; their concurrency is deliberately bounded.
- DiskPressure on a node is a stop-and-investigate condition, not a reason to remove arbitrary Longhorn replicas.

## Check the live inventory

From an authorised Kubernetes workstation:

```bash
kubectl get nodes -o wide
kubectl top nodes
kubectl describe node metal4
kubectl -n longhorn-system get nodes.longhorn.io
kubectl -n longhorn-system get volumes.longhorn.io
```

A node reporting `Ready` does not guarantee that every Longhorn disk on it is schedulable. Compare the Kubernetes node conditions with Longhorn disk state and replica health.

## Hardware maintenance boundary

> [!WARNING]
> Do not drain, reimage, remove or replace a disk-bearing node without a reviewed maintenance procedure, healthy replicas and current verified remote backups. Perform one node operation at a time and preserve control-plane quorum.

Talos installation and disk-replacement instructions belong in the **private** Talos configuration and recovery records. Never publish rendered machine configs, disk serials, client certificates or recovery secrets in the public wiki.

## Related pages

- [[Talos Linux]] — node operating system and upgrades.
- [[Kubernetes]] — scheduling and API health.
- [[Longhorn]] — storage availability and replica constraints.
- [[Cluster Architecture]] — platform overview.
