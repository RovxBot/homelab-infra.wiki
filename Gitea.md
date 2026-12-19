# Gitea

[Home](Home) / **Gitea**

Gitea is the self-hosted Git platform for private development, native pull requests, Actions and local recovery of important repositories. It operates independently of GitHub for active `wowdecomp` development; GitHub remains the authoritative source for this cluster's Flux infrastructure repository.

| Property | Current design |
| --- | --- |
| Namespace | `gitea` |
| Public HTTPS | `https://git.cooked.beer` through Cloudflare Tunnel |
| Git SSH | Private LAN/WireGuard NodePort; not an HTTP tunnel |
| Primary application | Gitea with external PostgreSQL Deployment |
| Persistent storage | Retained Longhorn PVCs |
| Sign-in | Entra OIDC with an independent local recovery administrator |
| Backups | Daily application-consistent Restic cold capture to B2 |

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|HTTPS via tunnel| Git[Gitea]
    Dev -->|SSH over trusted path| Git
    Entra[Entra ID] -->|OIDC| Git
    Git --> DB[(PostgreSQL)]
    Git --> Data[(Longhorn Git/LFS/artifacts)]
    Git --> Actions[Gitea Actions]
    Actions --> Runners[Isolated Kubernetes job pods]
    Backup[Cold backup] -->|Encrypted Restic| B2[Backblaze B2]
    Git --> MCP[Gitea OAuth MCP endpoint]
```

Gitea's repository protection service provides `/healthz`, `/mirrorz` and `/backupz` checks. A separate local recovery account can be used when Entra or the public tunnel is unavailable.

## Repository ownership

`github-dr/wowdecomp` is the writable primary for source, issues, releases and development history. GitHub imports are disabled for this repository. `github-dr/wowdecomp15595` is a frozen reference copy. Recovery uses protected refs and repository bundles.

> [!WARNING]
> Do not re-enable historic GitHub-to-Gitea imports against the writable primary or treat a 403/404 on GitHub as approval to overwrite or delete local refs. Compare histories in disposable clones before any directional change.

Gitea hosts private development runners, Actions and the OAuth endpoint at `https://git.cooked.beer/mcp`. The Cloudflare MCP Portal also connects to a private Gitea upstream with an owner-gated access profile. Repository operations follow the authenticated Gitea user’s permissions. [Cloudflare MCP Portals](Cloudflare-MCP-Portals)

### Test mirror failover

The failover exercise requires a protected read-only pull mirror. Verify the source identity, `mirror: true`, read-only role and expected reference commit before running the exercise. The writable primary uses the [cold-backup recovery procedure](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/backup-restore.md).

Provide an eligible mirror using `--source` and keep writes confined to the disposable scratch repository. Follow the [mirror failover procedure](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/github-failover.md#safe-exercise) for source selection and verification.

## Identity, storage and network

The `Cooked Gitea` Entra app uses assigned users and application roles. Only the dedicated administrator role maps to Gitea administrative access. Existing account association requires authenticated linking; matching email alone is not proof of ownership. An independent local `recovery-admin` remains available through a local port-forward during identity-provider failure.

The database, repositories, LFS, artifacts and protection metadata use Longhorn storage with deliberate retention safeguards. These volumes must not be deleted casually; the default general Longhorn StorageClass's `Delete` policy is not suitable for treating Gitea claims as disposable.

The public HTTPS route passes through Cloudflare Tunnel. SSH and local HTTP recovery paths are confined to trusted LAN or WireGuard access; do not expose those NodePorts to the WAN.

## Implementation and recovery boundaries

Gitea uses a standalone Flux application, a supported Helm chart, one external PostgreSQL instance and file-backed cache, session and queues. There are no high-availability database/cache subcharts. Database-major and Gitea schema upgrades require a backup first: a Helm rollback does not reverse a database migration.

Dedicated retained claims protect repositories, LFS, artifacts/configuration, PostgreSQL and protection state. Longhorn replication is not an independent backup. Preserve off-cluster encrypted bootstrap material plus exported chart/image inputs so recovery does not depend on the failed Git service or cluster.

Repository protection covers the two managed development and reference repositories. Action copies and infrastructure bootstrap inputs have separate backup paths. [Gitea operating procedures](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/operations.md)

Gitea Actions uses two Linux runner pools backed by Kubernetes job Pods. Each pool advertises four jobs. Kubernetes quotas and available resources govern actual scheduling. During a recovery exercise, use writable scratch repositories and local checkout and action URLs. [Gitea runners](Gitea-Runners)

Runner job Pods use namespace-scoped admission controls and ephemeral storage. They run without Kubernetes API tokens, host access or SOPS decryption identities. The LeakSanitizer workload uses a reviewed, image-bound root and `SYS_PTRACE` exception. See [[Gitea Runners]].

Gatus's GitHub issue channel depends on GitHub. During an outage inspect local dashboard/log evidence; remote GitHub notifications are not an independent offline alert path.

## Backup and recovery

The daily `gitea-cold-backup` CronJob runs at **02:15 Australia/Adelaide**. It preflights connectivity, locks and staging capacity, stops application writers, captures PostgreSQL and repository data together, then uploads the encrypted Restic recovery point to an independent B2 repository. Retention is **14 daily, 8 weekly, 12 monthly**; repository pruning is a separate reviewed operation.

Cold capture briefly interrupts service while the job stops writers. If cleanup fails, restore the expected Gitea and protection-service state using the [backup and restore runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/backup-restore.md). An isolated restore verifies the database and Git content in separate storage.

A separately encrypted bootstrap archive preserves credentials and the inputs required to recover the Git platform even when the local Git or cluster services are unavailable.

## Check operation

```bash
kubectl -n gitea get deployments,pods,pvc
kubectl -n gitea get cronjob,job
flux get kustomizations -A
kubectl -n gitea get helmrelease gitea
```

Healthy operation requires Gitea, PostgreSQL and the protection service to be ready, retained PVCs Bound, `/api/healthz` and protection endpoints responding, and appropriate recent backup evidence. A Ready web deployment is insufficient if repository protection or backup health has failed.

| Symptom | Investigation |
| --- | --- |
| Web UI unavailable | Tunnel, Service, Pod and database readiness |
| OIDC login denied | Entra assignments, roles and account-linking policy |
| Git pushes fail | Repository permissions, PVC health and available space |
| CI queued | [[Gitea Runners]] capacity, job namespaces and admission |
| Cold backup failed | Preflight reason, maintenance lock and restore state |
| Repository health alert | Local role/ref invariants and protection service |

## Related pages

- [[Gitea Runners]] · [[CI and GitHub Actions]] · [[Microsoft Entra ID]] · [[Backup and Recovery]]
- [Gitea current operations](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/operations.md).
- [Gitea manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/gitea).
