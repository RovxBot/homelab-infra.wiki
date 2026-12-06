# Longhorn maintenance

[Home](Home) / [Longhorn](Longhorn) / **Longhorn Maintenance**

Longhorn maintenance is performed conservatively: preserve the original data and volume identities, verify independent recovery points, and process one guarded storage operation at a time. This page is the entry point for existing scripts and runbooks; it does **not** replace their version-specific safety checks.

| Property | Current design |
| --- | --- |
| Storage engine | Longhorn V1 |
| Typical replicas | Three, on distinct nodes |
| Maintenance mode | Reviewed, serialized, evidence-gated |
| Primary health gate | `scripts/cilium-primary-health.sh` |
| Recovery dependency | Completed Backblaze B2 volume/system backups |
| Source of exact procedures | `docs/runbooks/longhorn-*.md` |

## Before any storage maintenance

1. Confirm the maintenance goal, affected volumes and intended customer impact.
2. Record the current Flux, node, Cilium and Longhorn health. Check that all relevant volumes have healthy replicas and no rebuild, migration or competing backup operation is running.
3. Confirm sufficient *physical disk* headroom for the proposed work, including temporary snapshot coalescing and replica rebuilds; PVC free space alone is insufficient.
4. Verify a fresh independent recovery point and the required application-consistency test. Longhorn's maintenance gates require a completed, error-free volume backup whose **source snapshot** was captured within the preceding 24 hours.
5. Plan a single operation, its stop conditions, workload verification and a manual recovery route. Do not combine engine upgrades with snapshot retirement or disk repair.

```bash
./scripts/cilium-primary-health.sh
./scripts/cilium-primary-health.sh --node metal4
kubectl -n longhorn-system get volumes.longhorn.io,nodes.longhorn.io
kubectl -n longhorn-system get systembackups.longhorn.io
kubectl -n longhorn-system get backuptargets.longhorn.io
kubectl get pvc -A
```

The health script is read-only. It incorporates the primary-CNI, node-address, Flux and Longhorn checks relevant to Talos maintenance. A failed gate is a **stop condition**, not permission to disable a controller.

## Maintenance procedures

| Task | Supported entry point | Mandatory distinction |
| --- | --- | --- |
| Engine image convergence | [Engine upgrade runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-engine-upgrades.md) | Managers first, then one volume engine at a time |
| Pre/post-upgrade recovery capture | [Volume backup runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-volume-backups.md) | Reviewed unique name and phase/version labels; server-side dry-run; Ready archive, fresh volume backups and isolated restore verification |
| Snapshot history cleanup | [Local retention runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-snapshot-retention.md) | Keep two local points; protect CSI references |
| Idle or incomplete purge | [Snapshot purge runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-idle-snapshot-purge.md) | Diagnose native purge state; do not delete replica files |
| Empty disk identity mismatch | [Empty-disk identity runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-empty-disk-identity.md) | Only for independently confirmed empty disks |
| Stale volume attachment | [Attachment recovery runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-stale-attachment.md) | Establish lack of active consumers before removal |
| RWX export refresh | [Share-manager runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-share-manager-refresh.md) | One NFS export at a time; validate client mounts |
| CSI snapshot API | [Snapshot API runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-csi-snapshot-api.md) | Retain snapshot content and protect CRDs |
| Remote backup history | [Retention runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-latest-backup-retention.md) | Native deletion only after recovery-point gates |

### Manual recovery captures

**Pending merge:** [PR #2321](https://github.com/RovxBot/homelab-infra/pull/2321) implements batch 1 of [#2296](https://github.com/RovxBot/homelab-infra/issues/2296), replacing the two fixed-date pre/post-upgrade examples with one reusable, manually reviewed procedure in the existing backup runbook. See the [proposed procedure at `64482e0d`](https://github.com/RovxBot/homelab-infra/blob/64482e0d74f130ca7899054e9b34321937a498d7/docs/runbooks/longhorn-volume-backups.md) and the PR's retained static validation: 88 Longhorn regression tests passed, reverse references checked, and Longhorn/node-disk/Flux renders byte-identical. Until merge, the `main` runbook remains the published procedure; hosted CI was not awaited, and no new live backup or restore acceptance is claimed.

The replacement retains `volumeBackupPolicy: always`, a new phase/UTC/suffix name for each capture, explicit pre/post purpose and expected-version labels, and server-side dry-run before deliberate creation. Pre-maintenance capture requires healthy three-replica placement, an available backup target, source snapshots after capture start and within 24 hours, and isolated Gatus/SQLite restore verification with original claims preserved. Post-upgrade capture additionally requires manager, engine, replica and all RWX export convergence to the reviewed target version with healthy original applications and claims.

The original [pre-upgrade](https://github.com/RovxBot/homelab-infra/blob/844e457dec2c5929cc4b164916dd6794d2f15eaf/ops/longhorn/pre-upgrade-system-backup.yaml) and [post-upgrade](https://github.com/RovxBot/homelab-infra/blob/844e457dec2c5929cc4b164916dd6794d2f15eaf/ops/longhorn/post-upgrade-system-backup.yaml) manifests remain in immutable Git history. Historical completion of those captures and restore gates is **unverified**. Reverting the source consolidation does not require replaying old names or changing live backups, archives or retention. The separate [credential-verification manifest](https://github.com/RovxBot/homelab-infra/blob/main/ops/longhorn/credential-verification-system-backup.yaml) retains `volumeBackupPolicy: disabled` for its metadata-only purpose; it cannot satisfy data-inclusive maintenance gates.

### Engine upgrade sequence

Changing the HelmRelease updates managers and makes a new engine image available; existing V1 volume engines may remain on their previous image. Follow the supported **one-minor-version-at-a-time** path. Finish manager rollout, verify the target image, and upgrade one volume at a time with `scripts/longhorn-upgrade-engines.py`.

The helper defaults to dry-run and validates current manager/engine compatibility, replica health, backup freshness and absence of competing operations. Its `--apply` mode is an intentional infrastructure mutation and requires approval of the current runbook. Never downgrade managers or engines to force an incomplete update to finish.

### Local snapshots and capacity

The local retention policy preserves two recent snapshot points per volume. Snapshot deletion can trigger block coalescing and temporary disk growth; apparent snapshot size is not a safe capacity estimate. `scripts/longhorn-prune-snapshots.py` checks capacity and CSI VolumeSnapshot references and waits for native cleanup. Do not delete files under Longhorn's data directory or use object-store lifecycle rules to remove referenced backup blocks.

### Disk identity and attachments

An empty disk with a stale recorded UUID may be eligible for the guarded identity repair helper. The procedure requires proof of zero scheduled replicas, zero filesystem data and no remaining references to either UUID. **Never** use it on a disk containing volume replicas or format a disk to resolve an unexplained identity mismatch.

A stale attachment is likewise not automatically safe to remove. Confirm that no current consumer or recovery operation holds the volume before following the dedicated procedure. Preserve original PV/PVC identities during diagnosis.

### RWX volumes

Longhorn RWX volumes use NFS share-manager pods backed by replicated block storage. After engine work or a share-manager failure, verify the export, actual client mounts and application I/O before treating the volume as recovered. Avoid refreshing several RWX exports concurrently.

### Disposable policy qualification

Use isolated RWO and RWX claims and fresh test backup credentials. Verify detach and reattach on a different node, replica replacement, resize, snapshot and restore to a new claim. Compare recovered bytes against a pre-fault reference, and measure RWX lock recovery while restoring the last-known-good policy boundary. Follow the [staged storage fixture and test matrix](https://github.com/RovxBot/homelab-infra/tree/83753e37c7f3998f8675c1055124c0dd4ea40646/ops/network-policy/storage-qualification). Runtime qualification is pending.

## Verify completion

```bash
kubectl -n longhorn-system get volumes.longhorn.io
kubectl -n longhorn-system get nodes.longhorn.io
kubectl -n longhorn-system get backups.longhorn.io
kubectl get pods,pvc -A
./scripts/cilium-primary-health.sh
```

Successful completion means the original claims are still bound, required replicas are healthy on distinct nodes, no unexpected attachment or rebuild remains, applications can read/write their original data, and verified remote backups remain available. Restore a selected backup to a **separate** volume to establish recoverability; a green backup status alone is not an application-level restore test.

| Symptom | First investigation |
| --- | --- |
| Volume degraded | Replica identities, node availability and rebuilding |
| Volume cannot attach | CSI, Talos iSCSI and current consumers |
| Unexpected low disk space | Allocated blocks, local snapshot chain and temporary headroom |
| RWX client stalls | Share-manager, export readiness and client mounts |
| Backup appears recent but is rejected | Compare source snapshot time, not just completion time |
| DiskFilesystemChanged | Run read-only empty-disk identity qualification; stop if data exists |

## Related pages

- [[Longhorn]] · [[Backup and Recovery]] · [[Backblaze B2]] · [[Cluster Maintenance]]
- [Longhorn operational runbooks](https://github.com/RovxBot/homelab-infra/tree/main/docs/runbooks) · [Maintenance helpers](https://github.com/RovxBot/homelab-infra/tree/main/scripts)
