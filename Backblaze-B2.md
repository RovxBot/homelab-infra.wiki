
# Backblaze B2

[Home](Home) / **Backblaze B2**

## Overview

Backblaze B2 provides off-site object storage for the `cooked-k8s` backup and disaster recovery architecture.

B2 stores Longhorn volume backups, Immich photo backups, independent Gitea backups and encrypted recovery material.

| Property | Configuration |
| :--- | :--- |
| Provider | Backblaze B2 |
| Storage Type | Object Storage |
| Region | `us-east-005` |
| Backup Interfaces | S3-compatible API |
| Backup Software | Longhorn / Restic |
| Credentials | SOPS / age |
| Retention | Application-managed |
| Cost Management | Storage optimisation and spending alerts |

B2 is used for backup and recovery rather than live application volume provisioning.

## Architecture

~~~mermaid
flowchart LR
    subgraph Cluster["cooked-k8s"]
        Volumes[Longhorn Volumes]
        Photos[Immich Photo Storage]
        Gitea[Gitea Data and Database]

        Volumes --> LH[Longhorn Backup]
        Photos --> Restic[Restic Photo Backup]
        Gitea --> Cold[Gitea Cold Backup]
    end

    Recovery[Encrypted Recovery Archive]

    subgraph B2["Backblaze B2"]
        LHStore[Longhorn Backup Store]
        PhotoStore[Photo Repository]
        GitStore[Gitea Repository]
        Bootstrap[Recovery Archives]
    end

    LH --> LHStore
    Restic --> PhotoStore
    Cold --> GitStore
    Recovery --> Bootstrap
~~~

Each backup system owns its own backup format, retention and recovery process.

## Configuration

### Storage Destinations

| Bucket | Prefix | Purpose |
| :--- | :--- | :--- |
| `cooked-k8s` | `longhorn/` | Longhorn volume and system backups |
| `cooked-k8s` | `gitea/restic/` | Independent Gitea backups |
| `cooked-k8s` | `gitea/bootstrap/` | Encrypted recovery archives |
| `cooked-photos` | `restic/immich-uploads/` | Immich photo backups |

The backup destinations remain logically separated, even where multiple backup systems share a bucket.

### S3-Compatible Endpoint

The configured B2 S3-compatible endpoint is:

`https://s3.us-east-005.backblazeb2.com`

Longhorn and Restic communicate directly with Backblaze using their respective S3-compatible storage implementations.

### Backup Clients

| Client | Responsibility |
| :--- | :--- |
| Longhorn | Persistent volume and system backups |
| Restic | Encrypted, deduplicated Immich photo backups |
| Gitea Backup | Consistent application, repository and database backups |
| Recovery Export | Independently encrypted bootstrap credentials |

See [[Longhorn]] and [[Backup and Recovery]].

### Credentials

Backup credentials are maintained in separate SOPS-encrypted Kubernetes Secrets.

| Configuration | Purpose |
| :--- | :--- |
| `longhorn-b2-credentials.enc.yaml` | Longhorn backup target |
| `restic-b2-photos.enc.yaml` | Immich photo backup repository |
| `gitea-backup.enc.yaml` | Independent Gitea backup repository |

Application keys should be restricted to the required buckets, prefixes and operations wherever supported.

Restic repository passwords provide an additional encryption boundary independent of B2 account authentication.

> [!IMPORTANT]
> B2 application credentials and Restic repository passwords serve different purposes. Both must be recoverable before a Restic repository can be restored.

See [[SOPS and Secrets]].

## Object Lifecycle Management

Backblaze lifecycle rules manage individual object versions rather than complete application backup sets.

The reviewed lifecycle configuration preserves current objects and removes superseded or hidden object versions after one day.

### Managed Lifecycle Rules

| Bucket | Prefix | Delete Hidden Versions | Hide Current Objects |
| :--- | :--- | :--- | :--- |
| `cooked-k8s` | `longhorn/` | After 1 day | Disabled |
| `cooked-photos` | `restic/immich-uploads/` | After 1 day | Disabled |

The canonical lifecycle configuration is maintained in:

[`ops/longhorn/b2-object-lifecycle.json`](https://github.com/RovxBot/homelab-infra/blob/main/ops/longhorn/b2-object-lifecycle.json)

Example lifecycle rule:

~~~json
{
  "fileNamePrefix": "longhorn/",
  "daysFromHidingToDeleting": 1,
  "daysFromUploadingToHiding": null
}
~~~

These rules do not apply to the independent Gitea backup or bootstrap prefixes.

### Shared Backup Data

Longhorn and Restic backup systems can reference data blocks shared between multiple recovery points.

An object created during an older backup may still be required by the newest backup.

~~~mermaid
flowchart TD
    Old[Older Backup]
    Latest[Latest Backup]

    Old --> A[Shared Data Block]
    Old --> B[Unneeded Data Block]

    Latest --> A
    Latest --> C[New Data Block]
~~~

When an older recovery point is removed, the backup application determines which blocks are no longer required.

> [!CAUTION]
> Never expire current backup objects based on their upload age. Doing so can remove shared data required by retained backups and make those backups unrestorable.

### Native Garbage Collection

Backup data must be retired through the application that owns it.

| Backup System | Cleanup Mechanism |
| :--- | :--- |
| Longhorn | Native backup deletion and shared-block cleanup |
| Restic | Snapshot retention and repository pruning |
| B2 | Hidden and superseded object version lifecycle |

B2 lifecycle processing complements native backup cleanup. It does not replace it.

## Backup Retention

Backup retention is deliberately separated by workload.

| Backup Type | Retention Policy |
| :--- | :--- |
| Longhorn Volume | Newest completed backup per volume |
| Longhorn System | Newest successful system archive |
| Retired Longhorn Volume | Latest recovery point until explicitly approved for deletion |
| Immich Photos | Newest successful snapshot for the configured source |
| Gitea Cold Backup | 14 daily, 8 weekly and 12 monthly |
| Recovery Archives | Independent, reviewed retention |

Longhorn and Immich prioritise a usable current recovery point with minimal ongoing storage consumption.

Gitea retains additional historical recovery points because repository history, metadata and development artifacts require a different recovery model.

Restic pruning for Gitea is performed as deliberate maintenance rather than automatic pruning after every capture.

See [[Backup and Recovery]] for schedules and recovery validation.

## Backup Inventory Polling

Longhorn's default backup target disables periodic inventory polling.

~~~yaml
spec:
  pollInterval: "0s"
~~~

Native backup creation and deletion operations continue to request the synchronisation required for their operation.

This reduces unnecessary idle requests without disabling backup or restore functionality.

An explicit inventory refresh is required when:

- Backup data has changed outside the cluster.
- Investigating externally created backups.
- Preparing a recovery from an existing remote backup store.
- Investigating failed backup cleanup that requires inventory synchronisation.

> [!NOTE]
> The backup target's last synchronisation time represents a previous observation. With periodic polling disabled, it is not a continuous availability check.

## Cost Management

The B2 cost-management strategy aims to minimise total account spending while preserving usable recovery points.

The approved spending target is approximately AUD 5 per month across the account. This is a guide rather than a hard spending limit.

Successful backups and restores take priority over achieving this target.

### Cost Factors

| Factor | Consideration |
| :--- | :--- |
| Stored Data | Total billable object storage |
| Object Versions | Hidden and superseded objects awaiting deletion |
| Downloads | Restore traffic and applicable free allowances |
| API Operations | Current provider transaction pricing |
| Currency Conversion | USD billing converted to AUD |
| Taxes | Applicable charges |

Use current provider pricing and measured account usage rather than fixed historical cost estimates.

### Spending Controls

Backblaze provides account-level spending controls and usage alerts.

Storage caps can prevent new uploads when the configured threshold is reached. They do not reduce the amount of existing billable storage.

> [!IMPORTANT]
> Do not configure a storage cap merely to enforce the spending target. The account must have sufficient capacity to create and verify a replacement backup before retiring the previous recovery point.

Spending alerts are preferred over restrictive storage caps.

Any paid-download limits must be reviewed before a disaster recovery operation to avoid interrupting restoration.

### Cost Optimisation

The current design reduces unnecessary consumption through:

- Latest-only Longhorn and Immich recovery retention.
- Native shared-block garbage collection.
- One-day hidden-version lifecycle rules.
- Disabled idle Longhorn inventory polling.
- Avoidance of redundant bucket inventory jobs.
- Independent retention for workloads requiring historical recovery.

Provider lifecycle processing and account usage statistics may take time to reflect completed cleanup.

## Operations

### Inspect the Longhorn Backup Target

~~~bash
kubectl -n longhorn-system get backuptargets.longhorn.io

kubectl -n longhorn-system get systembackups.longhorn.io

kubectl -n longhorn-system get backups.longhorn.io
~~~

These commands inspect Kubernetes backup metadata without directly listing B2 objects.

### Review Bucket Lifecycle Rules

The repository includes a guarded helper for reviewing the managed lifecycle configuration.

From the repository root:

~~~bash
python3 scripts/longhorn-b2-object-lifecycle.py \
  --bucket cooked-k8s

python3 scripts/longhorn-b2-object-lifecycle.py \
  --bucket cooked-photos
~~~

The default operation is read-only.

The helper requires authorised access to the corresponding Kubernetes backup credentials.

It inspects bucket configuration rather than enumerating backup data objects.

### Apply Lifecycle Changes

After reviewing the proposed rule and current bucket revision, apply the change using the exact reviewed revision.

~~~bash
python3 scripts/longhorn-b2-object-lifecycle.py \
  --bucket cooked-k8s \
  --apply --expected-revision REVISION
~~~

Replace `REVISION` with the revision returned by the read-only review.

Process one bucket at a time and repeat the read-only inspection afterwards.

The helper preserves unrelated lifecycle rules and refuses conflicting changes or unexpected bucket revisions.

### Account Review

Review the Backblaze account periodically for:

- Storage usage by bucket.
- Hidden or superseded object accumulation.
- Download and transaction charges.
- Current spending caps and alerts.
- Application key permissions.
- Unexpected storage growth.
- Sufficient capacity for subsequent backups.

Account configuration is managed separately from Kubernetes GitOps.

A repository change does not automatically update Backblaze account spending controls.

## Recovery Access

Backup recovery must remain possible after complete cluster loss.

Maintain independently accessible copies of:

- Required B2 application credentials.
- Restic repository passwords.
- SOPS recovery identities.
- Encrypted bootstrap archives.
- Independent archive passphrases.

The Gitea bootstrap archive is stored outside the Restic repository it unlocks.

> [!CAUTION]
> Do not make recovery credentials accessible only through the cluster or backup repository being recovered.

See [[Disaster Recovery]].

## Troubleshooting

| Symptom | Investigation |
| :--- | :--- |
| Backup authentication fails | Application key, permissions and endpoint |
| New uploads fail | Storage caps, quota and credentials |
| Backup inventory appears outdated | Explicit Longhorn inventory refresh |
| Storage remains high after deletion | Native cleanup and hidden object lifecycle |
| Unexpected storage charges | Account-wide usage and retained backup volume |
| Restore download fails | Download limits, credentials and network connectivity |
| Restic repository cannot open | Repository password and object-store credentials |
| Backup data blocks are missing | Lifecycle rules or unintended object deletion |

Investigate using the backup application's native diagnostic tools before modifying bucket contents.

Never manually delete backup manifests, shared blocks or Restic pack files to reduce storage consumption.

---

## Related Documentation

- [[Longhorn]]
- [[Backup and Recovery]]
- [[SOPS and Secrets]]
- [[Gitea]]
- [[Immich]]
- [[Monitoring and Alerts]]
- [[Disaster Recovery]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Longhorn Backup Target | [default-backup-target.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/longhorn/default-backup-target.yaml) |
| Bucket Lifecycle Rules | [b2-object-lifecycle.json](https://github.com/RovxBot/homelab-infra/blob/main/ops/longhorn/b2-object-lifecycle.json) |
| Lifecycle Management | [longhorn-b2-object-lifecycle.py](https://github.com/RovxBot/homelab-infra/blob/main/scripts/longhorn-b2-object-lifecycle.py) |
| Immich Photo Backup | [restic-immich-photos.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/backups/restic-immich-photos.yaml) |
| Gitea Backup | [apps/gitea/backups.yaml](https://github.com/RovxBot/homelab-infra/blob/main/apps/gitea/backups.yaml) |
| Backblaze Documentation | [Cloud Storage Documentation](https://www.backblaze.com/docs/cloud-storage) |
| Storage Pricing | [Backblaze Pricing](https://www.backblaze.com/cloud-storage/pricing) |
| Transaction Pricing | [API Transaction Pricing](https://www.backblaze.com/cloud-storage/transaction-pricing) |
| Account Spending Controls | [Data Caps and Alerts](https://www.backblaze.com/docs/cloud-storage-data-caps-and-alerts) |
