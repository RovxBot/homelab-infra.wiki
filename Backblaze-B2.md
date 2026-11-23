# Backblaze B2

[Home](Home) / **Backblaze B2**

Backblaze B2 is the off-site object store for Longhorn, Restic and independently encrypted recovery archives. It is not used as the live Kubernetes PersistentVolume provisioner. Each backup application controls what constitutes a valid recovery point and when its data can be retired.

## Backup destinations

| Bucket and prefix | Consumer |
| --- | --- |
| `cooked-k8s/longhorn/` | Longhorn volume and system backups |
| `cooked-k8s/gitea/restic/` | Gitea application-consistent Restic backups |
| `cooked-k8s/gitea/bootstrap/` | Independent encrypted recovery archives |
| `cooked-photos/restic/immich-uploads/` | Immich uploads Restic repository |

The configured S3-compatible region is `us-east-005`, using `https://s3.us-east-005.backblazeb2.com`. Applications use separately protected credentials and, for Restic, an independent repository encryption password.

## Responsibilities

```mermaid
flowchart TD
    Longhorn[Longhorn backups] --> B2[B2 object storage]
    Immich[Restic Immich] --> B2
    Gitea[Restic Gitea] --> B2
    Recovery[Encrypted bootstrap archive] --> B2
    Native[Native backup retention] -->|retire unneeded objects| B2
```

B2 lifecycle handles hidden or superseded **object versions**. It does not understand which shared data blocks belong to the latest recoverable Longhorn backup or Restic snapshot.

## Lifecycle rules

The reviewed rule set removes hidden versions under the managed Longhorn and Immich prefixes after one day, without hiding or expiring current objects by upload age.

> [!CAUTION]
> Never apply an age-based deletion rule to current backup objects. A recently created recovery point can depend on blocks uploaded much earlier. Use Longhorn and Restic native retention/garbage collection to determine what is safe to delete.

The Gitea cold-backup and bootstrap prefixes have independent retention and must not accidentally inherit latest-only photo or Longhorn cleanup behaviour.

## Cost and capacity

The account's approximate AUD 5/month target is a guide, **not** a hard ceiling on safe recovery. Review actual billed usage, object versions, API operations and download allowances in the B2 account rather than embedding fixed dollar estimates in the wiki.

Prefer usage alerts over storage caps that could reject the next backup. Successful creation and verification of a replacement recovery point must precede retirement of the previous one.

Longhorn disables idle inventory polling (`pollInterval: 0s`) to avoid unnecessary operations. Native backup actions request synchronisation; externally changed data requires an explicit refresh.

## Review lifecycle configuration

From the repository root, run the read-only review commands:

```bash
python3 scripts/longhorn-b2-object-lifecycle.py --bucket cooked-k8s
python3 scripts/longhorn-b2-object-lifecycle.py --bucket cooked-photos
```

An apply requires review of the exact bucket revision and a separately authorised change. Never use the provider console to delete arbitrary pack files or Longhorn backup objects as an ad hoc cost fix.

## Recovery boundary

The B2 credentials, Restic passwords and SOPS/age recovery material must be accessible from outside the failed Kubernetes cluster. The Gitea bootstrap archive is stored separately from the Restic repository it unlocks; a recovery plan must not rely on fetching its own password from that locked repository.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| Upload rejected | B2 key scope, endpoint and spend/storage caps |
| Storage not shrinking | Native backup cleanup and hidden-version lifecycle delay |
| Restic cannot open repository | Correct password, bucket/prefix and object integrity |
| Longhorn inventory stale | Explicit target refresh; polling is intentionally off |
| Restore blocked | Download caps, credentials and application-specific integrity |

## Related pages

- [[Backup and Recovery]] · [[Longhorn]] · [[SOPS and Secrets]]
- [Lifecycle rules](https://github.com/RovxBot/homelab-infra/blob/main/ops/longhorn/b2-object-lifecycle.json).
- [Lifecycle review helper](https://github.com/RovxBot/homelab-infra/blob/main/scripts/longhorn-b2-object-lifecycle.py).
