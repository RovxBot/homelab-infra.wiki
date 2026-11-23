
# Longhorn

[Home](Home) / **Longhorn**

## Overview

Longhorn provides distributed persistent block storage for the `cooked-k8s` Kubernetes cluster.

Storage is distributed across all eight physical nodes, including the control-plane nodes. Volume replication protects against individual disk and node failures, while remote backups provide an independent recovery mechanism.

| Property | Configuration |
| :--- | :--- |
| Namespace | `longhorn-system` |
| Deployment | Flux HelmRelease |
| Storage Nodes | 8 |
| Configured Storage Locations | 12 |
| Default Replicas | 3 |
| Data Engine | V1 |
| Default Filesystem | ext4 |
| Storage Provisioning | CSI |
| Remote Backup Provider | Backblaze B2 |

## Architecture

~~~mermaid
flowchart TD
    App[Application Pod]
    PVC[PersistentVolumeClaim]
    PV[PersistentVolume]
    CSI[Longhorn CSI Driver]
    Engine[Longhorn Volume Engine]

    App --> PVC
    PVC --> PV
    PV --> CSI
    CSI --> Engine

    subgraph Storage["Distributed Storage"]
        R1[Replica - Node A]
        R2[Replica - Node B]
        R3[Replica - Node C]
    end

    Engine --> R1
    Engine --> R2
    Engine --> R3

    Engine --> Snapshot[Local Snapshot]
    Snapshot --> Backup[Longhorn Backup]
    Backup --> B2[Backblaze B2]
~~~

Longhorn synchronously replicates volume writes across the available healthy replicas.

Applications consume persistent storage through standard Kubernetes PersistentVolumeClaims rather than interacting directly with individual storage disks.

> [!IMPORTANT]
> Replication protects against infrastructure failures but does not replace backups. Application deletion, corruption and unwanted data changes can affect every replica.

## Configuration

### Storage Classes

| Storage Class | Provisioner | Replicas | Reclaim Policy |
| :--- | :--- | :---: | :--- |
| `longhorn` | Longhorn CSI | 3 | Delete |
| `longhorn-gitea-retain` | Longhorn CSI | 3 | Retain |

The `longhorn` StorageClass is the default class for general application storage.

The dedicated Gitea StorageClass preserves underlying persistent volumes when their claims are deleted.

Selected applications also use separate NFS storage, which is not managed by Longhorn.

### Default Volume Settings

| Setting | Configuration |
| :--- | :--- |
| Replica Count | 3 |
| Filesystem | ext4 |
| Data Engine | V1 |
| Data Locality | Disabled |
| Volume Binding | Immediate |
| Reclaim Policy | Delete |
| Revision Counter | Disabled |
| Backup Target | `default` |

> [!CAUTION]
> Deleting a PersistentVolumeClaim using the default Longhorn StorageClass can result in deletion of the underlying volume. Confirm the reclaim policy and recovery requirements before removing application storage.

### Volume Access Modes

Longhorn supports both single-node and shared volume access.

| Access Mode | Implementation |
| :--- | :--- |
| ReadWriteOnce (RWO) | V1 block storage attached to a node through iSCSI |
| ReadWriteMany (RWX) | Longhorn-managed NFS export through a share-manager |

RWX volumes are used where multiple application pods require shared filesystem access.

These exports remain backed by replicated Longhorn volumes and are separate from externally provisioned NFS storage.

### Disk Layout

All eight Kubernetes nodes participate in Longhorn storage.

Default storage location:

`/var/lib/longhorn/`

Additional storage location, where configured:

`/var/lib/longhorn/extra`

Individual disk paths, scheduling settings and reserved capacity are managed declaratively in `infra/longhorn-node-disks`.

See [[Hardware and Nodes]] for the node inventory.

### Capacity and Scheduling

| Setting | Configuration |
| :--- | :--- |
| Minimum Available Storage | 25% |
| Storage Over-Provisioning | 100% |
| Concurrent Replica Rebuilds per Node | 1 |
| Replica Auto-Balance | Least Effort |
| Degraded Volume Creation | Disabled |
| Recurring Job Maximum Retention | 10 |

The storage configuration prioritises predictable capacity usage and conservative replica rebuilding.

New volumes must be able to schedule their requested replicas before normal provisioning can proceed.

Least-effort balancing reduces unnecessary replica movement while improving distribution where appropriate.

> [!NOTE]
> The configured capacity of a Longhorn disk is not equivalent to its usable scheduling capacity. Reserved space, existing data, snapshots and minimum free-space thresholds also affect scheduling.

### Control-Plane Storage

Control-plane nodes remain part of the distributed storage system.

Longhorn components tolerate the Kubernetes control-plane `NoSchedule` taint so storage services can continue operating on every disk-bearing node.

Storage services use the `longhorn-critical` priority class where configured.

### Networking

Longhorn operates over the Cilium network using the V1 data engine.

Host-originated iSCSI connectivity must remain available for volume attachment and detachment.

The Helm configuration deliberately retains:

~~~yaml
networkPolicies:
  restrictInternalTraffic: false
~~~

This avoids the internal networking restrictions introduced by newer Longhorn charts from interfering with the Talos host iSCSI initiator.

Any future changes to Longhorn networking restrictions require dedicated attachment, detachment and RWX recovery testing.

See [[Cilium]].

### Security Assessment Storage

Kubescape uses Longhorn-backed persistent storage for vulnerability databases and assessment results.

Assessment execution and database replacement use additional capacity safeguards, including:

- Healthy configured volume replicas.
- Available filesystem space on database and report volumes.
- Sufficient free space on each physical replica disk.
- Additional headroom for database replacement and retained evidence.

A healthy scanner Deployment does not establish sufficient capacity for a database update or an additional workload cohort.

See [[Kubescape]].

## Snapshots and Backups

Longhorn maintains separate local and remote recovery mechanisms.

| Mechanism | Purpose |
| :--- | :--- |
| Replicas | Infrastructure failure protection |
| Local Snapshots | Short-term volume recovery |
| Remote Volume Backups | Off-cluster data recovery |
| System Backups | Longhorn configuration and associated volume backups |
| CSI Snapshots | Kubernetes-native snapshot integration |

### Retention Design

The approved retention policy is:

| Recovery Point | Retention |
| :--- | :--- |
| Local Volume Snapshots | Two recent recovery points |
| Remote Volume Backups | Newest completed backup per volume |
| System Backup | Newest successful archive |
| Retired Volume Backups | Latest recovery point until explicitly approved for removal |

Local snapshot cleanup uses guarded maintenance procedures rather than an unrestricted global snapshot deletion job.

Remote backup retention is managed through Longhorn's native backup controllers.

> [!IMPORTANT]
> This is a latest-recovery-point design, not a long-term version history. Older recovery points are deliberately retired after the required safety checks.

See [[Backup and Recovery]] for backup schedules, retention procedures and restore validation.

### Backblaze B2

The default Longhorn backup target uses Backblaze B2 through its S3-compatible API.

Periodic backup inventory polling is disabled. Native backup operations request their own synchronisation.

See [[Backblaze B2]] for object lifecycle rules, remote storage configuration and cost management.

### CSI Snapshot Integration

Kubernetes snapshot support is provided through a dedicated snapshot controller.

| Property | Configuration |
| :--- | :--- |
| Controller Namespace | `kube-system` |
| Controller Replicas | 2 |
| Snapshot API | `snapshot.storage.k8s.io/v1` |
| Group Snapshots | Disabled |
| Snapshot CRD Pruning | Disabled |

The snapshot controller provides the Kubernetes API infrastructure required for CSI snapshots. Installing it does not automatically create snapshots or backups.

## GitOps Management

Longhorn is deployed through Flux using two configuration areas.

| Configuration | Responsibility |
| :--- | :--- |
| `infra/longhorn` | HelmRelease, settings, backup target and recurring jobs |
| `infra/longhorn-node-disks` | Per-node disk configuration and reserved capacity |
| `infra/snapshot-controller` | Kubernetes CSI snapshot API |

The disk configuration has its own Flux Kustomization, which depends on the core infrastructure reconciliation.

### Availability Protection

| Setting | Configuration |
| :--- | :--- |
| Manager Rollout | One unavailable manager at a time |
| Longhorn UI Replicas | 2 |
| Snapshot Controller Replicas | 2 |
| Pre-upgrade Checker | Enabled |
| Upgrade Version Check | Enabled |
| Automatic Helm Upgrade Remediation | Disabled |

Longhorn upgrades use deliberate forward recovery rather than automatic Helm rollback.

See [[Flux GitOps]].

## Operations

### Longhorn Dashboard

The Longhorn UI is available through TCP NodePort `30080` on the trusted network.

It provides visibility into:

- Volumes and replica health.
- Storage nodes and disks.
- Snapshots and backups.
- Volume attachment state.
- Storage capacity and scheduling.

The dashboard must remain restricted to trusted administrative access.

See [[Network Architecture]].

### Cluster Storage Health

~~~bash
kubectl -n longhorn-system get pods

kubectl -n longhorn-system get daemonset \
  longhorn-manager longhorn-csi-plugin

kubectl -n longhorn-system get volumes.longhorn.io

kubectl -n longhorn-system get nodes.longhorn.io

kubectl get pvc -A

kubectl get pv
~~~

### Backup Status

~~~bash
kubectl -n longhorn-system get backuptargets.longhorn.io

kubectl -n longhorn-system get systembackups.longhorn.io

kubectl -n longhorn-system get backups.longhorn.io

kubectl -n longhorn-system get recurringjobs.longhorn.io
~~~

### Maintenance Health Gate

Before storage maintenance, run the cluster-wide validation script from the repository root.

~~~bash
./scripts/cilium-primary-health.sh
~~~

For maintenance involving a particular node:

~~~bash
./scripts/cilium-primary-health.sh --node metal4
~~~

The node-specific check also reports Longhorn replica and attachment load.

### Maintenance Principles

Longhorn maintenance must preserve existing data, volume identities and healthy replica copies.

1. Verify cluster and Longhorn health.
2. Confirm required replicas exist on distinct nodes.
3. Confirm that backup recovery points are current and verified.
4. Check available disk capacity and maintenance headroom.
5. Perform one reviewed storage operation at a time.
6. Verify health and application connectivity before continuing.

For engine upgrades and snapshot maintenance, the guarded procedures require completed remote backups whose source snapshots were captured within the previous 24 hours.

> [!CAUTION]
> Never manually delete Longhorn replica files, forcibly detach active volumes, or remove storage finalizers without proving the affected resource is safe to retire.

### Engine Upgrades

Longhorn manager upgrades and existing volume engine upgrades are separate operations.

Follow the supported minor-version upgrade sequence and complete existing volume engine upgrades before advancing to another manager minor version.

The repository provides a guarded engine upgrade helper:

~~~bash
python3 scripts/longhorn-upgrade-engines.py --help
~~~

The helper defaults to dry-run validation and processes one volume at a time.

Verify manager availability, replica health, engine image convergence and backup freshness before applying changes.

### Snapshot Maintenance

Local snapshot retirement uses a guarded native maintenance helper.

~~~bash
python3 scripts/longhorn-prune-snapshots.py --help
~~~

The procedure protects required recovery points and CSI snapshot references, checks compaction headroom and waits for native snapshot purging.

Do not manually remove snapshot files to reclaim disk space.

### RWX Maintenance

RWX volumes use dedicated share-manager pods to provide NFS access.

The share-manager refresh helper supports controlled export maintenance following engine upgrades.

~~~bash
python3 scripts/longhorn-refresh-share-manager.py --help
~~~

Process one export at a time and verify responsive mounts, healthy replicas and workload recovery before continuing.

## Troubleshooting

| Symptom | Investigation |
| :--- | :--- |
| PVC remains Pending | StorageClass, capacity and replica scheduling |
| Volume degraded | Replica health and node availability |
| Volume fails to attach | CSI, iSCSI, node state and attachment records |
| Disk is unschedulable | Free space, reserved capacity or disk identity |
| Disk filesystem changed | Actual filesystem and recorded disk identity |
| Snapshot space is not reclaimed | Native snapshot purge and compaction |
| RWX mount unavailable | Share-manager and client mount recovery |
| Backup fails | BackupTarget, credentials and remote connectivity |
| Engine image mismatch | Manager and volume engine upgrade state |
| CSI snapshot errors | Snapshot API and controller availability |

Specialised recovery procedures are maintained in the repository's Longhorn runbooks.

Normal maintenance should use supported Longhorn operations and the reviewed repository helpers rather than direct modifications to storage files or controller-owned state.

---

## Related Documentation

- [[Hardware and Nodes]]
- [[Kubernetes]]
- [[Cilium]]
- [[Flux GitOps]]
- [[Backblaze B2]]
- [[Backup and Recovery]]
- [[Cluster Maintenance]]
- [[Monitoring and Alerts]]
- [[Disaster Recovery]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Longhorn Configuration | [infra/longhorn](https://github.com/RovxBot/homelab-infra/tree/main/infra/longhorn) |
| Disk Configuration | [infra/longhorn-node-disks](https://github.com/RovxBot/homelab-infra/tree/main/infra/longhorn-node-disks) |
| Gitea StorageClass | [apps/gitea/storage.yaml](https://github.com/RovxBot/homelab-infra/blob/main/apps/gitea/storage.yaml) |
| CSI Snapshot Controller | [infra/snapshot-controller](https://github.com/RovxBot/homelab-infra/tree/main/infra/snapshot-controller) |
| Maintenance Scripts | [scripts](https://github.com/RovxBot/homelab-infra/tree/main/scripts) |
| Operational Runbooks | [docs/runbooks](https://github.com/RovxBot/homelab-infra/tree/main/docs/runbooks) |
| Upstream Documentation | [Longhorn Documentation](https://longhorn.io/docs/) |
