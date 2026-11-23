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

On **10 November 2026**, `github-dr/wowdecomp` became the writable **primary** repository in Gitea. GitHub imports for this repository were stopped. Its native issues, releases and working history continue locally. `github-dr/wowdecomp15595` remains a frozen reference copy. Previously mirrored references and protection bundles are retained for recovery.

> [!WARNING]
> Do not re-enable historic GitHub-to-Gitea imports against the writable primary or treat a 403/404 on GitHub as approval to overwrite or delete local refs. Compare histories in disposable clones before any directional change.

Gitea also hosts private development runners, Actions and a Gitea OAuth MCP endpoint at `https://git.cooked.beer/mcp`. This is **not** the Kubernetes Diagnostics MCP endpoint, which uses a separate application and service identity.

## Identity, storage and network

The `Cooked Gitea` Entra app uses assigned users and application roles. Only the dedicated administrator role maps to Gitea administrative access. Existing account association requires authenticated linking; matching email alone is not proof of ownership. An independent local `recovery-admin` remains available through a local port-forward during identity-provider failure.

The database, repositories, LFS, artifacts and protection metadata use Longhorn storage with deliberate retention safeguards. These volumes must not be deleted casually; the default general Longhorn StorageClass's `Delete` policy is not suitable for treating Gitea claims as disposable.

The public HTTPS route passes through Cloudflare Tunnel. SSH and local HTTP recovery paths are confined to trusted LAN or WireGuard access; do not expose those NodePorts to the WAN.

## Backup and recovery

The daily `gitea-cold-backup` CronJob runs at **02:15 Australia/Adelaide**. It preflights connectivity, locks and staging capacity, stops application writers, captures PostgreSQL and repository data together, then uploads the encrypted Restic recovery point to an independent B2 repository. Retention is **14 daily, 8 weekly, 12 monthly**; repository pruning is a separate reviewed operation.

Cold capture entails a planned service interruption. A failed or killed Job can require operator intervention to bring Gitea and its protection service back into their expected state. Use the [backup and restore runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/backup-restore.md), not ad hoc PVC modification. Isolated restore testing verifies database and Git content in new storage without replacing production claims.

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
