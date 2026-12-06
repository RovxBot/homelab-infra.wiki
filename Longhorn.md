# Longhorn

[Home](Home) / **Longhorn**

Longhorn supplies replicated block storage for Kubernetes persistent volumes. Every Talos node participates in storage, including control-plane machines; the usual volume has three replicas on distinct eligible nodes. Backblaze B2 backups provide an off-site recovery mechanism separate from replica availability.

| Property | Current design |
| --- | --- |
| Namespace | `longhorn-system` |
| Release | Longhorn 1.13.0 |
| Data engine | V1 |
| Default replicas | 3 |
| Storage paths | `/var/lib/longhorn/` and selected `/var/lib/longhorn/extra` |
| Remote backup | Backblaze B2 |

## Architecture

```mermaid
flowchart TD
    App[Application Pod] --> PVC[PersistentVolumeClaim]
    PVC --> CSI[Longhorn CSI volume]
    CSI --> A[Replica on node A]
    CSI --> B[Replica on node B]
    CSI --> C[Replica on node C]
    CSI --> Backup[Longhorn remote backup]
    Backup --> B2[Backblaze B2]
```

Longhorn supports ReadWriteOnce volumes and ReadWriteMany through managed share-manager NFS exports. These exports are different from applications that directly mount an external NFS server.

## Storage classes

| Class | Intended use | Reclaim policy |
| --- | --- | --- |
| `longhorn` | General application storage | Delete |
| `longhorn-gitea-retain` | Protected Gitea storage | Retain |

The `Retain` policy prevents automatic PV deletion on claim removal; it does not replace application backup or recovery testing. Verify the actual StorageClass and reclaim policy before any PVC changes.

## Scheduling and capacity

- Storage minimal available percentage: **25%**.
- Storage over-provisioning: **100%**.
- Concurrent replica rebuilds per node: **one**.
- Replica auto-balance: **least-effort**.
- New volumes with insufficient replicas: **refused rather than deliberately created degraded**.
- Control-plane taints are tolerated by Longhorn system components.

A node having spare raw disk capacity does not prove that three eligible replicas can be placed. Account for reserve, existing data, replica affinity, snapshots and physical failure domains.

## Networking and workload dependencies

V1 engine attachment depends on host-originated iSCSI. Longhorn's chart keeps `networkPolicies.restrictInternalTraffic: false` to preserve the existing Talos/Cilium compatibility path. It does not turn on Cilium policy enforcement.

V1 instance managers host engine and replica processes with dynamically allocated data and rebuild ports. CSI uses local Unix sockets and node-mounted devices. Kubelet-mounted RWX NFS reaches a generated share-manager Service and relies on the manager recovery backend for lock reclaim. Qualify workload endpoint identity separately from the node-origin iSCSI and NFS paths before adding storage policy. The [Longhorn connectivity candidates and disposable fixture](https://github.com/RovxBot/homelab-infra/pull/2433) are staged outside production Flux roots. Runtime qualification is pending.

Kubescape's image database and assessment evidence also use replicated Longhorn storage. Scanner/database updates have additional per-disk and filesystem headroom checks beyond normal PVC readiness.

## Backup and retention

The weekly system backup uses `volume-backup-policy: always`; the guarded retention process preserves the latest completed remote volume recovery point and one successful system archive, including protected last copies for retired volumes.

Local snapshots retain short-term recovery points. Shared remote backup blocks are deleted only through Longhorn's native backup controllers, not direct object-store deletion. [[Backup and Recovery]] owns the schedules and recovery validation criteria.

> [!WARNING]
> Replicas are not backups. Before an engine upgrade, snapshot compaction, node drain or disk replacement, verify three healthy copies where required and a fresh, usable off-cluster backup. Never force-delete replica files, PVCs or finalizers as routine maintenance.

## Check health

```bash
kubectl -n longhorn-system get pods
kubectl -n longhorn-system get nodes.longhorn.io
kubectl -n longhorn-system get volumes.longhorn.io
kubectl get pvc -A
kubectl -n longhorn-system get systembackups.longhorn.io
```

Check both robustness and attachment state. A detached volume can report different health data from an attached volume; do not assume every non-`healthy` field means the same failure.

### Maintenance tools

Reviewed repository tools supply dry-run-oriented, guarded paths for engine upgrades, snapshot pruning and share-manager refreshes:

```bash
python3 scripts/longhorn-upgrade-engines.py --help
python3 scripts/longhorn-prune-snapshots.py --help
python3 scripts/longhorn-refresh-share-manager.py --help
```

Use the corresponding [specialised runbooks](https://github.com/RovxBot/homelab-infra/tree/main/docs/runbooks) for their prerequisites and stop conditions. The main wiki page is not a substitute for a destructive-operation runbook.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| PVC Pending | Replicas, schedulable disk space and StorageClass |
| Volume degraded | Replica placement, affected node and disk pressure |
| Attach failure | CSI, Talos iSCSI path and attachment status |
| RWX mount failure | Share-manager Pod and export/mount recovery |
| Snapshot space persists | Native purge/compaction rather than filesystem deletion |
| Backup unavailable | BackupTarget, credentials and B2 access |

## Related pages

- [[Hardware and Nodes]] · [[Backup and Recovery]] · [[Backblaze B2]] · [[Cilium]]
- [Longhorn Helm configuration](https://github.com/RovxBot/homelab-infra/tree/main/infra/longhorn).
- [Per-node disks](https://github.com/RovxBot/homelab-infra/tree/main/infra/longhorn-node-disks).
