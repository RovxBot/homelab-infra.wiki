# Immich

[Home](Home) / [Application Catalog](Application-Catalog) / **Immich**

Immich provides photo and video management for `cooked-k8s`. Its service and database run in Kubernetes, while media uploads reside on an **external NFS share** rather than a Longhorn data volume. This split makes media, database and application configuration separate recovery responsibilities.

| Property | Current design |
| --- | --- |
| Namespace | `immich` |
| Application | Immich server and separate machine-learning Deployment |
| Database | PostgreSQL with VectorChord on Longhorn |
| Queue/cache | Redis |
| Media uploads | External NFS PersistentVolume, `Retain` reclaim policy |
| Machine-learning cache | Longhorn PVC |
| Public route | OCI WireGuard/public edge with native Immich authentication |

## Architecture

```mermaid
flowchart LR
    User[Immich client] -->|HTTPS through OCI edge| Server[Immich server]
    Server -->|Metadata| DB[(PostgreSQL / Longhorn)]
    Server -->|Cache / jobs| Redis[Redis]
    Server -->|Media files| NFS[(External NFS)]
    Server -->|Recognition tasks| ML[Machine learning]
    ML -->|Model cache| Cache[(Longhorn PVC)]
    NFS -->|Read-only capture| Restic[Restic]
    Restic -->|Encrypted backup| B2[Backblaze B2]
    DB -->|Longhorn remote backup| B2
```

The primary Immich server is a single Deployment. Machine learning and PostgreSQL are independent Deployments. Redis provides application supporting state. The server's published Kubernetes Service uses the Immich application HTTP port; external edge routing is documented in [[Oracle Cloud Infrastructure]] and [[WireGuard]].

## Storage boundaries

The uploads PersistentVolume and PersistentVolumeClaim are named `nfs-immich-uploads` and use `ReadWriteMany` with reclaim policy **Retain**. This is not a Longhorn volume; Longhorn replication cannot protect the NFS media source. PostgreSQL uses a separate Longhorn RWO claim, and the machine-learning cache has its own Longhorn claim.

> [!CAUTION]
> A healthy Immich database PVC does not prove photo availability. Likewise, a successful media backup does not imply the PostgreSQL metadata was captured at the same moment. Verify both sources before attempting a complete restore.

The Immich server and machine-learning deployments must use matching reviewed application versions and immutable digests. Repository CI checks this relationship. PostgreSQL version and extension changes need their own compatibility and backup plan.

## Authentication and exposure

Immich is deliberately reachable by intended external clients through the OCI public edge; its native application authentication remains mandatory. A generic Cloudflare Access browser login is not placed in front of clients that require direct API access. The deployment's database password is supplied by a SOPS-encrypted Kubernetes Secret, not committed to Git.

## Backup and recovery

The `restic-immich-photos` CronJob runs on the **1st and 15th of each month at 04:45 UTC**. It mounts the NFS source read-only, backs up `/data` to its dedicated B2 Restic repository, and only after successful capture retains the newest matching snapshot with pruning. A failed capture must preserve the previous recovery point.

Database recovery depends on Longhorn's separate remote backup schedule; a complete Immich restore must reconcile the selected database state with the selected media backup. Recover into a separate target, test representative albums and media files, then plan a controlled cutover. Do not initialise an existing Restic repository merely because credentials or connectivity have failed.

See [[Backup and Recovery]] for the recovery-point limitations and [Immich retention runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/immich-photo-backup-retention.md).

## Check operation

```bash
kubectl -n immich get deployments,pods,services
kubectl -n immich get pvc
kubectl -n immich get cronjob restic-immich-photos
kubectl -n immich get jobs
flux get kustomizations -A
```

Inspect the current application-owner Kustomization and [`apps/immich/kustomization.yaml`](https://github.com/RovxBot/homelab-infra/blob/main/apps/immich/kustomization.yaml) when tracing reconciliation. Healthy Pods and Bound PVCs do not establish that the external NFS path has readable files or that the most recent Restic snapshot is recoverable.

| Symptom | First investigation |
| --- | --- |
| Browser/API fails | Application readiness, private edge route and login |
| Photos missing | NFS share availability and mounted upload path |
| Database errors | PostgreSQL readiness, PVC and Secret references |
| Recognition unavailable | Machine-learning Deployment and model cache |
| Photo backup fails | NFS mount, Restic credentials/locks and B2 capacity |
| Restored photos mismatch albums | Database and media backup timestamp alignment |

## Related pages

- [[Application Catalog]] · [[Longhorn]] · [[Backblaze B2]] · [[Backup and Recovery]]
- [[Network Architecture]] · [[SOPS and Secrets]]
- [Immich manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/immich).
