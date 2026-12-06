# Backup and recovery

[Home](Home) / **Backup and Recovery**

Off-site recovery for `cooked-k8s` combines Longhorn volume backups, application-specific Restic repositories and independently encrypted recovery material. These are distinct from local Longhorn replicas, declarative GitOps configuration and short-lived snapshots.

## Pending dedicated application retirement

OpenBrew permanent retirement is approved; execution remains gated by review and acceptance of [PR #2330](https://github.com/RovxBot/homelab-infra/pull/2330). The [#2299 inventory and procedure](https://github.com/RovxBot/homelab-infra/issues/2299) identifies only the dedicated 20 GiB database and 5 GiB media volumes and their backup history. Protected PVCs and namespace are not removed during PR preparation. Require exact UID/ownership checks and no remaining workload, attachment, snapshot, clone or restore consumer before maintainer deletion.

Shared B2 buckets, shared backup blocks, unrelated recovery points and all cluster-wide SystemBackups are preserved. Native `Backup` objects named `system-backup-*` are volume recovery points, distinct from cluster-wide `SystemBackup` archives. Preserved archives may still describe the retired namespace; any later restore must review and exclude retired identities before replay. The existing retention helper preserves a latest recovery point and is not authorization to purge all application history. No permanent deletion or recovery acceptance is claimed here.

## Recovery layers

| Layer | Protects against | Does not by itself prove |
| --- | --- | --- |
| Longhorn replicas | Individual disk/node failure | Recovery from deletion or corruption |
| Local snapshots | Recent volume changes | Off-cluster disaster recovery |
| Remote Longhorn backups | Loss of local persistent volumes | App-level transactional consistency |
| Restic application backups | Selected files and consistent captures | Entire-cluster reconstruction |
| GitOps + recovery credentials | Kubernetes desired state and access restoration | Application data recovery |

## Schedules and retention

| Workload | Schedule | Retained recovery points |
| --- | --- | --- |
| Longhorn system and volumes | Sunday 04:15 UTC, suspended | Data-inclusive system archive, successful only when Ready |
| Longhorn cleanup | Sunday 05:00 UTC, suspended | Runs only after qualifying current backup |
| Immich uploads | 1st and 15th, 04:45 UTC | Latest matching Restic snapshot |
| Gitea cold capture | Daily 02:15 Australia/Adelaide | 14 daily, 8 weekly, 12 monthly |
| Independent bootstrap credentials | Following material changes | Separately reviewed encrypted archive history |

These are scheduling intervals, not guarantees that an up-to-date, usable recovery point exists. A failed or missing Job may extend potential data loss. Recovery time depends on restore scope, hardware availability and download throughput; no universal RTO is claimed.

## Longhorn recovery

The Kubernetes capture CronJob creates a Longhorn SystemBackup with `volumeBackupPolicy: always` and succeeds only when that archive is Ready. Inspect native controller status for a failed archive. A separate retention CronJob checks completed recovery points and associated volume data before retiring historical backups. Retired volumes retain their latest remote recovery point until explicit authorisation.

The production CronJob inventory on 6 December 2026 ACDT showed both replacement capture and guarded retention suspended and the previous native CronJob absent. The Job inventory showed no unfinished native capture Job. Direct confirmation of the old RecurringJob and recovery qualification remain pending. Keep retention paused until independent remote reads, restore evidence and storage headroom are verified. [Containment change](https://github.com/RovxBot/homelab-infra/pull/2435) · [Recovery tracking](https://github.com/RovxBot/homelab-infra/issues/2432)

For manually reviewed pre/post-maintenance captures, follow the [Longhorn backup runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-volume-backups.md). The [pending consolidation](Longhorn-Maintenance#manual-recovery-captures) replaces fixed-date examples with a reusable procedure and preserves unique names, phase/version labels, server-side dry-run, healthy replicas, backup freshness and isolated restore verification. Original manifest links remain immutable history with completion unverified. Credential verification remains a separate metadata-only check with `volumeBackupPolicy: disabled`.

The backup represents live volume state. An application with transactional requirements may need database log recovery or an application-specific export. The existing isolated Gatus/SQLite restoration test is evidence for that **particular** snapshot, not every workload.

## Immich recovery

Immich media uploads live on external NFS storage. A read-only Restic job backs up the uploads independently of the application's Longhorn-backed database. Restore points can have different timestamps, so a full recovery must validate database records against recovered media files.

After a successful upload backup, Restic retains the newest snapshot matching host `k8s`, tag `immich` and path `/data`, then prunes unreferenced data. A failed capture must not trigger history deletion.

## Gitea application-consistent recovery

Gitea's daily cold backup temporarily stops application writers while PostgreSQL exports and repository files are captured together. The procedure verifies repository accessibility, staging capacity, maintenance locks, dump integrity and Restic integrity before applying snapshot retention.

A planned application outage is part of this backup. Service restoration is attempted by guarded cleanup; a failed Job or node loss may require explicit operator recovery.

An isolated restore test uses a new retained PVC and PostgreSQL instance, then verifies database checksums, Git history, protected refs and historical bundles without mounting original production volumes.

> [!WARNING]
> Never restore directly over a live production PVC as the first verification attempt. Preserve the original data, restore to new storage, validate the application, and only then plan a controlled cutover.

## Verify recovery capability

A meaningful restore test confirms the actual archive can be accessed, credentials work, volume/files are readable, application data passes checks, and original production resources remain untouched. A successful CronJob alone is not enough.

```bash
kubectl -n longhorn-system get systembackups.longhorn.io
kubectl -n longhorn-system get backups.longhorn.io
kubectl -n immich get cronjob,job
kubectl -n gitea get cronjob,job
```

Qualify Longhorn volume and system archive paths separately from the Kubernetes retention worker, and independently verify the newest remotely readable recovery points. Run synthetic Immich photo and Gitea database and repository backup and restore with dedicated destinations and keys. Verify node-origin storage mounts, distinguish CronJob completion from a Ready archive, and keep existing recovery points when a capture fails. The [backup connectivity candidates](https://github.com/RovxBot/homelab-infra/pull/2434) are staged outside production Flux roots. Runtime qualification is pending. [Weekly Longhorn archive incident](https://github.com/RovxBot/homelab-infra/issues/2432).

For Gitea's approved isolated test:

```bash
python3 ops/gitea/start-restore-test.py
kubectl -n gitea get jobs,pvc -l app=gitea-restore-test
```

Review the [Gitea backup and restore runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/backup-restore.md) before running it; retained evidence PVCs require deliberate cleanup.

## Recovery credentials and assessment evidence

Independent encrypted archives hold the identities and credentials needed to access remote repositories and reconstruct the environment. Never store the only decryption key in the system it unlocks.

Kubescape assessment databases and reports use Longhorn storage, but the presence of volume backups does not prove assessment-state application restore has been qualified. Scanner cache freshness and source provenance must be independently re-established after recovery.

## Monitor failures

Gatus monitors Gitea's `/backupz` endpoint for recent successful captures and recorded failures. Check failed Jobs separately because a Pod that never starts may not create an application failure marker. Longhorn and Immich require their own Job and native repository evidence; a healthy HTTP endpoint does not substitute for that.

## Related pages

- [[Longhorn]] · [[Backblaze B2]] · [[SOPS and Secrets]] · [[Kubescape]]
- [Longhorn recovery runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-volume-backups.md).
- [Immich Restic Job](https://github.com/RovxBot/homelab-infra/blob/main/infra/backups/restic-immich-photos.yaml).
- [Gitea recovery procedures](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/backup-restore.md).
