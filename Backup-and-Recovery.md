
# Backup and Recovery

[Home](Home) / **Backup and Recovery**

## Overview

The `cooked-k8s` backup architecture provides independent off-site recovery for persistent storage, application data, source code repositories and infrastructure credentials.

Backups are stored in Backblaze B2 using Longhorn and Restic.

The recovery strategy separates storage availability, local recovery, remote backups and application-consistent recovery.

| Mechanism | Purpose |
| :--- | :--- |
| Longhorn Replication | Disk and node failure protection |
| Local Snapshots | Short-term volume recovery |
| Longhorn Backups | Off-site persistent volume recovery |
| Restic | Independent file and application backups |
| GitOps | Declarative infrastructure reconstruction |
| Encrypted Recovery Archives | Identity and infrastructure recovery |

> [!IMPORTANT]
> Replication, snapshots and GitOps configuration are not substitutes for independently recoverable off-site backups.

## Architecture

    cooked-k8s
    |
    +-- Longhorn volumes
    |   +-- Local snapshots
    |   +-- Remote volume and system backups ----> B2
    |
    +-- Immich NFS photo storage
    |   +-- Restic file backups -----------------> B2
    |
    +-- Gitea
    |   +-- Database export
    |   +-- Repositories and application files
    |   +-- Encrypted Restic backups ------------> B2
    |
    +-- Infrastructure credentials
        +-- Independent encrypted archives -----> Off-site storage

Each backup system manages its own data format, retention and restoration process.

See [[Longhorn]], [[Backblaze B2]] and [[SOPS and Secrets]].

## Configuration

### Backup Schedule

| Backup | Frequency | Scheduled Time |
| :--- | :--- | :--- |
| Longhorn System and Volumes | Weekly, Sunday | 04:15 UTC |
| Longhorn Remote Retention | Weekly, Sunday | 05:00 UTC |
| Immich Photos | First and fifteenth of each month | 04:45 UTC |
| Gitea Cold Backup | Daily | 02:15 Australia/Adelaide |
| Infrastructure Recovery Archives | Following relevant changes | Manual |

The Longhorn retention worker waits for the current weekly backup to complete successfully before retiring older recovery points.

### Retention Policy

| Recovery Point | Retention |
| :--- | :--- |
| Longhorn Local Snapshots | Two recent recovery points per volume |
| Longhorn Remote Backups | Newest completed backup per volume |
| Longhorn System Backups | Newest successful archive |
| Retired Longhorn Volumes | Latest recovery point until explicitly approved for deletion |
| Immich Photo Backups | Newest matching Restic snapshot |
| Gitea Cold Backups | 14 daily, 8 weekly and 12 monthly |
| Infrastructure Recovery Archives | Independently reviewed |

The latest-only retention model for Longhorn and Immich reduces storage consumption while maintaining a current recovery point.

Gitea retains additional history to protect source repositories, metadata and development artifacts.

> [!NOTE]
> Latest-only retention provides limited protection against corruption or unwanted changes discovered after the previous recovery point has been retired.

### Recovery Point Objectives

The backup schedules establish nominal recovery intervals rather than guaranteed recovery objectives.

| Workload | Nominal Off-site Recovery Interval |
| :--- | :--- |
| Longhorn Volumes | Up to 7 days |
| Immich Photos | Approximately 14–17 days |
| Gitea | Up to 24 hours |
| Infrastructure Credentials | Since the last verified recovery export |

Actual recoverable data depends on the latest successful, usable backup.

Backup failures, incomplete uploads and unavailable recovery credentials can increase potential data loss.

Recovery times depend on available infrastructure, storage capacity, download bandwidth and application restoration requirements. No fixed recovery time is guaranteed.

## Longhorn Backups

### Weekly System Backup

The recurring Longhorn system backup captures Longhorn-managed configuration and associated volume data.

| Property | Configuration |
| :--- | :--- |
| Recurring Job | default-weekly-system-backup |
| Task | system-backup |
| Volume Backup Policy | always |
| Retention | 1 |
| Concurrency | 1 |
| Destination | Backblaze B2 |

The volume backup policy requires volume data to be captured as part of the system backup operation.

A successful SystemBackup must not be treated as sufficient evidence of volume recovery without checking the associated volume backups.

### Backup Consistency

Longhorn backups capture live filesystem snapshots.

Transactional applications may need to replay database logs or perform recovery when restored.

These backups do not automatically provide coordinated application consistency across multiple volumes.

Applications requiring stronger consistency guarantees should use application-aware backup procedures, as implemented for Gitea.

### Remote Retention

The guarded retention worker runs after the scheduled weekly backup.

Before deleting older remote recovery points, it verifies:

- Successful completion of the current system backup.
- Fresh completed backups for current volumes.
- Manager and engine image convergence.
- Required healthy replica copies.
- Protected backup identities.
- CSI snapshot references.

A failed or incomplete capture prevents retention from proceeding.

The worker requests deletion through Longhorn's native controllers. It does not directly delete shared B2 data blocks.

Retired volumes retain their latest remote recovery point unless removal is explicitly authorised.

See the [Longhorn remote retention runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-latest-backup-retention.md).

### Pre-maintenance Backups

Storage maintenance requires a fresh, verified recovery point.

Before engine upgrades, snapshot compaction or replica maintenance:

1. Confirm manager availability and volume health.
2. Confirm healthy replicas on distinct nodes.
3. Create a reviewed native SystemBackup with volume policy always.
4. Verify the SystemBackup reports Ready.
5. Verify every required volume backup is Completed, at 100 percent, and contains no error.
6. Confirm the source snapshots were captured within the required maintenance window.
7. Perform the required isolated restoration verification.

The guarded storage maintenance procedures require source snapshots captured within the previous 24 hours.

A recently completed upload of an older snapshot does not satisfy this requirement.

See [[Longhorn]].

## Immich Photo Backups

Immich photo storage is backed by an external NFS volume rather than Longhorn.

The Restic backup captures this data independently.

| Property | Configuration |
| :--- | :--- |
| CronJob | restic-immich-photos |
| Namespace | immich |
| Source Claim | nfs-immich-uploads |
| Source Mount | /data |
| Mount Access | Read-only |
| Restic Host | k8s |
| Restic Tag | immich |
| Repository | Dedicated B2 photo repository |

After a successful backup, Restic retains the newest matching snapshot and prunes unreferenced data.

The effective retention selection is:

    restic forget \
      --host k8s \
      --tag immich \
      --path /data \
      --keep-last 1 \
      --prune

Retention runs only after the backup command succeeds.

### Immich Recovery Scope

| Component | Recovery Mechanism |
| :--- | :--- |
| Photo and video uploads | Restic |
| PostgreSQL data | Longhorn volume backups |
| Application configuration | GitOps |
| Application credentials | SOPS |

The photo backup does not capture an application-consistent database snapshot.

Photo and database recovery points may have different timestamps. Validate media references and database consistency before reopening a restored Immich instance.

See [[Immich]].

## Gitea Backups

Gitea uses an independent application-aware cold backup procedure.

Unlike ordinary Longhorn backups, Gitea's writers are stopped during capture to maintain consistency between its database and application files.

### Backup Configuration

| Property | Configuration |
| :--- | :--- |
| CronJob | gitea-cold-backup |
| Namespace | gitea |
| Schedule | Daily at 02:15 Australia/Adelaide |
| Backup Software | Restic / PostgreSQL utilities |
| Concurrency | Forbid |
| Maximum Job Duration | 1 hour |
| Repository | Independent B2 Restic repository |

### Protected Data

The backup captures:

- PostgreSQL database export and role definitions.
- Hosted Git repositories.
- Git LFS objects and application artifacts.
- Gitea configuration.
- Repository protection state and historical bundles.
- Mirror database and retained metadata.
- Explicitly projected application recovery credentials.

### Backup Procedure

    Preflight validation
            |
            v
    Acquire maintenance lock
            |
            v
    Stop Gitea and repository protection writers
            |
            v
    Export PostgreSQL database
            |
            v
    Capture files and database using Restic
            |
            v
    Verify repository integrity
            |
            v
    Apply snapshot retention
            |
            v
    Restore services and release backup resources

Preflight validation checks repository connectivity, available staging space, permissions and conflicting maintenance operations.

PostgreSQL remains running while application writers are stopped.

> [!IMPORTANT]
> Gitea is intentionally unavailable during the cold backup window, including the remote upload. Do not schedule conflicting storage or application maintenance during this period.

Cleanup attempts to restore the required application replicas after failures. Node loss, forced termination or persistent Kubernetes API failures may still require operator intervention.

### Gitea Retention

The backup applies snapshot retention only to the dedicated Gitea cold backup set.

    restic forget \
      --host cooked-gitea \
      --tag gitea-cold \
      --keep-daily 14 \
      --keep-weekly 8 \
      --keep-monthly 12

Repository pruning is performed separately as deliberate maintenance.

Do not apply the latest-only Longhorn or Immich retention policy to Gitea.

See [[Gitea]] and the [Gitea backup and restore runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/backup-restore.md).

## Recovery Credentials

Complete infrastructure recovery requires credentials that remain accessible independently of the running cluster.

| Recovery Material | Responsibility |
| :--- | :--- |
| Talos Recovery Archives | Cluster reconstruction and administration |
| Kubernetes Certificate Credentials | Emergency Kubernetes administration |
| SOPS age Identity | Decryption of GitOps Secrets |
| Backblaze Credentials | Remote backup access |
| Restic Passwords | Backup repository decryption |
| Gitea Recovery Credentials | Application reconstruction |
| WireGuard Keys | External connectivity recovery |

The Gitea recovery tooling provides an independently encrypted bootstrap archive containing selected application Secrets and the SOPS identity.

The archive is stored outside the Restic repository it unlocks.

> [!CAUTION]
> Recovery credentials must not depend entirely on the availability of the system they are intended to recover.

See [[SOPS and Secrets]] and [[Disaster Recovery]].

## Operations

### Inspect Backup Schedules

    kubectl -n longhorn-system get recurringjobs.longhorn.io

    kubectl -n longhorn-system get cronjobs

    kubectl -n immich get cronjobs

    kubectl -n gitea get cronjobs

### Inspect Backup Jobs

    kubectl -n longhorn-system get jobs

    kubectl -n immich get jobs

    kubectl -n gitea get jobs

Inspect failed Jobs and their container logs before their configured cleanup period expires.

A missing historical Job does not establish that its backup completed successfully.

### Inspect Longhorn Recovery Points

    kubectl -n longhorn-system get systembackups.longhorn.io

    kubectl -n longhorn-system get backups.longhorn.io

    kubectl -n longhorn-system get backupvolumes.longhorn.io

    kubectl -n longhorn-system get volumes.longhorn.io

Check backup state, source snapshot timestamps, original volume identity and reported errors.

When investigating remote changes, explicitly refresh the backup inventory because periodic polling is disabled.

### Inspect Restic Repositories

Run the following commands only within an authorised environment configured for the intended repository.

    restic snapshots

    restic check

A repository integrity check validates repository structure but does not replace restoration testing.

Full data verification may require substantial downloads and additional time.

Never initialise a replacement repository merely because an existing repository cannot be opened.

### Security Assessment Evidence

Kubescape assessment databases and retained reports use persistent Kubernetes storage.

The existing Longhorn backup architecture provides the relevant volume-level recovery mechanism.

A successful volume backup does not independently prove that the assessment application, database cache or report history can be restored and resumed correctly.

Do not describe Kubescape evidence as independently restore-tested until an isolated recovery procedure has been verified.

## Restore Validation

Backups should be restored into isolated test environments before being relied upon for production recovery.

### Longhorn Restore Testing

The documented Longhorn recovery procedure uses a temporary restored Gatus volume and SQLite integrity verification.

Validation includes:

- Successful creation of an independent restored volume.
- Required healthy replicas.
- Successful filesystem access.
- Application database integrity.
- Preservation of original volume and claim identities.

The documented Gatus restore test establishes recovery of that selected backup, not every Longhorn volume.

### Gitea Restore Testing

A dedicated repository helper creates an isolated restoration Job and retained PVC.

    python3 ops/gitea/start-restore-test.py

Inspect the generated resources:

    kubectl -n gitea get jobs,pvc \
      -l app=gitea-restore-test

The verification process includes:

- Restic snapshot restoration.
- PostgreSQL export checksum verification.
- Isolated database restoration.
- Database table checks.
- Git repository integrity checks.
- Protected reference and bundle verification.

The test environment does not mount production application volumes.

Preserve the restoration evidence before explicitly removing the test resources.

### Immich Restore Testing

Restore selected photo data into a separate destination and verify file readability and integrity.

A complete Immich recovery test must also restore the required database state and validate media references against the recovered files.

### Recovery Acceptance

A recovery operation should establish:

| Check | Requirement |
| :--- | :--- |
| Backup Accessibility | Repository and credentials work |
| Data Integrity | Files and databases pass appropriate checks |
| Application Compatibility | Required software versions are available |
| Storage Health | Restored claims and replicas are healthy |
| Authentication | Expected identities can access the application |
| Production Isolation | Original data remains unchanged during testing |

> [!IMPORTANT]
> Never perform the first restoration attempt directly over existing production data.

## Monitoring

Backup monitoring combines Kubernetes Job status, application-specific health checks and backup repository metadata.

Gitea provides a dedicated backup health endpoint monitored by Gatus.

| Property | Configuration |
| :--- | :--- |
| Health Endpoint | /backupz |
| Monitoring Interval | 5 minutes |
| Maximum Time Without Successful Backup | 48 hours |
| Minimum Protection Storage Free Space | 1 GiB |
| Alert Destination | GitHub Issues |

Recorded backup failures cause the endpoint to report unhealthy status.

Failed Jobs must also be inspected independently because a backup pod that never starts may not update the application failure marker.

Longhorn and Immich backup freshness must be checked through their native backup metadata and Job results.

A healthy application endpoint alone does not establish successful off-site backup coverage.

See [[Monitoring and Alerts]].

## Troubleshooting

| Symptom | Investigation |
| :--- | :--- |
| Scheduled backup did not run | CronJob state, scheduler and events |
| Longhorn SystemBackup incomplete | Associated volume backup states |
| Remote backup fails | Backup target credentials and connectivity |
| Backup repository is locked | Existing backup, restore or maintenance operations |
| Restic integrity check fails | Repository objects and storage lifecycle configuration |
| Gitea remains unavailable after backup | Service restoration, backup pod and RWO attachments |
| Immich backup fails | NFS availability, credentials and repository access |
| Restore downloads fail | B2 spending caps, credentials and connectivity |
| Backup retention fails | Health gates, backup freshness and protected identities |
| Recovery point is missing | Native retention history and backup repository inventory |

Do not forcibly remove locks, delete backup objects or bypass retention safeguards without establishing the cause and reviewing the recovery consequences.

Full infrastructure reconstruction is covered separately in [[Disaster Recovery]].

---

## Related Documentation

- [[Longhorn]]
- [[Backblaze B2]]
- [[SOPS and Secrets]]
- [[Gitea]]
- [[Immich]]
- [[Cluster Maintenance]]
- [[Monitoring and Alerts]]
- [[Disaster Recovery]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Longhorn Backup Schedule | [recurring-jobs.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/longhorn/recurring-jobs.yaml) |
| Longhorn Retention Worker | [weekly-backup-retention.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/longhorn/weekly-backup-retention.yaml) |
| Longhorn Maintenance Backups | [Volume Backup Runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-volume-backups.md) |
| Immich Photo Backup | [restic-immich-photos.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/backups/restic-immich-photos.yaml) |
| Gitea Backup Configuration | [apps/gitea/backups.yaml](https://github.com/RovxBot/homelab-infra/blob/main/apps/gitea/backups.yaml) |
| Gitea Backup Implementation | [ops/gitea/backup.sh](https://github.com/RovxBot/homelab-infra/blob/main/ops/gitea/backup.sh) |
| Gitea Restoration Testing | [start-restore-test.py](https://github.com/RovxBot/homelab-infra/blob/main/ops/gitea/start-restore-test.py) |
| Monitoring | [Gatus Configuration](https://github.com/RovxBot/homelab-infra/blob/main/infra/observability/gatus-helmrelease.yaml) |
| Restic Documentation | [Restic Documentation](https://restic.readthedocs.io/) |
