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

### Historical mirror-only exercise

The retained `ops/gitea/failover-exercise.py` requires an existing protected read-only pull mirror. Its unchanged default source, `wowdecomp`, is now the writable primary and is **ineligible**. The script checks `mirror: true` before creating its scratch target and again at the end; preserve that guard.

Before any exercise, explicitly select an eligible source from the fixed `github-dr/wowdecomp` / `github-dr/wowdecomp15595` allowlist and pass its name with `--source`. Through a trusted localhost recovery connection, use the dedicated read-only source credential to confirm the exact repository identity, `mirror: true`, protected read-only role, permissions, accepted refs/default branch and required reference commit. `wowdecomp15595` is a frozen reference candidate, not a claim of fresh eligibility. Retain evidence privately and verify existing protection bundles and independent recovery points remain available.

**If no eligible protected read-only mirror exists, or preflight cannot verify one, do not execute the exercise.** Do not re-enable mirroring, change source protection or promote a repository to make it eligible. A role-aware successor requires separate review.

Writes belong only to a disposable `ci/dr-test-*` copy using a separate CI-owner credential; production sources receive only reads. Verify source roles and refs afterwards. The script's mirror checks do not compare refs. Optional generated CI workflows still fetch the fixed product/reference sources; `--source` does not retarget those checkouts. Review workflow inputs, read-only token access and runner labels separately, and inspect actual runs/artifacts. A scratch PR merge does not establish CI success or a fresh production restore. Preserve the independent backup, isolated restore and bootstrap requirements below.

The detailed [mirror-only procedure at b35c0d70](https://github.com/RovxBot/homelab-infra/blob/b35c0d70f5dd54e86a6290875f765e30e2a9f640/docs/gitea/github-failover.md#safe-exercise) retains the explicit-source invocation and recovery gates, proposed in [documentation PR #2322](https://github.com/RovxBot/homelab-infra/pull/2322) under the accepted [batch 2 guidance](https://github.com/RovxBot/homelab-infra/issues/2296#issuecomment-7186068395). PR review and CI assessment remain pending. This documentation correction makes no script or production change and claims no new exercise or private repository inspection.

## Identity, storage and network

The `Cooked Gitea` Entra app uses assigned users and application roles. Only the dedicated administrator role maps to Gitea administrative access. Existing account association requires authenticated linking; matching email alone is not proof of ownership. An independent local `recovery-admin` remains available through a local port-forward during identity-provider failure.

The database, repositories, LFS, artifacts and protection metadata use Longhorn storage with deliberate retention safeguards. These volumes must not be deleted casually; the default general Longhorn StorageClass's `Delete` policy is not suitable for treating Gitea claims as disposable.

The public HTTPS route passes through Cloudflare Tunnel. SSH and local HTTP recovery paths are confined to trusted LAN or WireGuard access; do not expose those NodePorts to the WAN.

## Implementation and recovery boundaries

Gitea uses a standalone Flux application, a supported Helm chart, one external PostgreSQL instance and file-backed cache, session and queues. There are no high-availability database/cache subcharts. Database-major and Gitea schema upgrades require a backup first: a Helm rollback does not reverse a database migration.

Dedicated retained claims protect repositories, LFS, artifacts/configuration, PostgreSQL and protection state. Longhorn replication is not an independent backup. Preserve off-cluster encrypted bootstrap material plus exported chart/image inputs so recovery does not depend on the failed Git service or cluster.

Exactly the two named development/reference repositories are protected; action copies and infrastructure recovery inputs are separate, explicit dependencies. Account-wide discovery is not part of recovery. Historical guarded mirroring and its verified previous-ref bundles are documented in the retained [repository mirroring procedure](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/repository-mirroring.md); imports remain stopped for the writable primary. No upstream error authorises deletion or ref replacement.

Runners use native Kubernetes job pods, separate controller/job namespaces and narrow namespace RBAC. There is no Docker-in-Docker or advertised Windows/macOS capacity. The original single-job planning limit is historical; the current two pools advertise four jobs each, with actual scheduling constrained by resources and quotas; see [[Gitea Runners]]. Exercise changes in writable scratch repositories, retain the original GitHub workflows and use local checkout/action URLs during recovery. An external registry cache alone does not make recovery independent of GitHub.

Cilium policy enforcement remains `never`; NetworkPolicies document intended traffic and provide no isolation guarantee. Job pods carry no Kubernetes token or host access and are not privileged. Preserve the existing admission controls and the image-bound root/`SYS_PTRACE` exception for LeakSanitizer; see [[Gitea Runners]]. SOPS decryption identities stay out of runner pods.

Gatus's GitHub issue channel depends on GitHub. During an outage inspect local dashboard/log evidence; remote GitHub notifications are not an independent offline alert path.

The superseded 31 October platform inventory is retained in the immutable source below. Its node pressure, software versions, DNS preflight and “GitHub remains primary” statement are historical observations, not current operating instructions. Use the repository-role section above and the retained [operations/acceptance ledger](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/operations.md) for the later writable-primary transition and its recovery procedures.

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

## Procedure provenance

Consolidated from [architecture](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/docs/gitea/architecture.md) under [documentation cleanup PR](https://github.com/RovxBot/homelab-infra/pull/2314). These immutable sources preserve the original observations and rollback context; this documentation edit performs no deployment or new runtime qualification.

## Related pages

- [[Gitea Runners]] · [[CI and GitHub Actions]] · [[Microsoft Entra ID]] · [[Backup and Recovery]]
- [Gitea current operations](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/operations.md).
- [Gitea manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/gitea).
