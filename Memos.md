# Memos

[Home](Home) / [Application Catalog](Application-Catalog) / **Memos**

Memos is the self-hosted notes and lightweight writing service for `cooked-k8s`. The deployment deliberately keeps application state in a single SQLite-backed Longhorn volume, with one application replica and no separate database server.

| Property | Current design |
| --- | --- |
| Namespace | `memos` |
| Workload | `memos` Deployment, one replica |
| Image | `neosmemo/memos:26.11.2`, digest pinned |
| Database | SQLite (`MEMOS_DRIVER=sqlite`) |
| Data directory | `/var/opt/memos` |
| Longhorn claim | `memos-data`, 5 GiB RWO |
| Public route | `https://memos.cooked.beer` via Cloudflare Tunnel |

## Architecture

```mermaid
flowchart LR
    User[Authenticated user] --> CF[Cloudflare HTTPS]
    CF --> App[Memos application]
    App --> SQLite[(SQLite and files on Longhorn)]
    SQLite -.->|Remote volume backup| B2[Backblaze B2]
```

The manifest uses `Recreate` rollout strategy to avoid simultaneous writers to the RWO SQLite data directory. The container runs without root or automatic Kubernetes ServiceAccount credentials and uses bounded resource requests/limits. Service links are disabled to prevent automatically injected `MEMOS_PORT` environment variables from overriding application configuration.

## Data and access

The `memos-data` claim contains SQLite and local application state. The mounted data directory must be preserved across image changes, recovery and migration. The application provides its own authentication model; the current manifest does not establish a dedicated Entra OIDC integration. HTTPS transport is supplied by Cloudflare Tunnel, which is **not** a substitute for application authorisation.

The namespace's NetworkPolicy declares intended Cloudflare and Gatus ingress, but it is documentary while Cilium uses `policyEnforcementMode: never`. Do not describe this as enforced network isolation.

## Operate

```bash
kubectl -n flux-system get kustomization apps-memos
kubectl -n memos get deployment,pods,service,pvc
kubectl -n memos rollout status deployment/memos --timeout=5m
kubectl -n memos get events --sort-by=.lastTimestamp
kubectl -n memos logs deployment/memos --since=15m
```

Verify both the homepage and a normal authenticated note read. An open TCP probe establishes container liveness, not database integrity or user access.

## Backup and recovery

Longhorn replication protects availability and its backup pipeline provides the off-site volume recovery point. For consistent SQLite recovery, restore from an independently verified source to a **new** PVC while preventing concurrent writers, then inspect application records and attachments before switching traffic.

Before a version update or data-directory change, preserve a tested recovery point and review upstream database migrations. A `Recreate` rollout may briefly interrupt service. Do not delete/recreate the PVC, run SQLite writes against the live volume from a sidecar, or assume that a recreated empty database is a successful repair.

| Symptom | First investigation |
| --- | --- |
| Browser cannot load the site | Cloudflare route, Service and pod readiness |
| Notes missing or errors reading them | SQLite file, volume provenance and application logs |
| Pod Pending | RWO attachment, node scheduling and Longhorn capacity |
| Failure after upgrade | Data migrations, preserved volume and image compatibility |
| Application appears healthy but user login fails | Native user/session settings and application history |

## Related pages

- [[Application Catalog]] · [[Longhorn]] · [[Backup and Recovery]]
- [[Cloudflare Tunnel]] · [[Monitoring and Alerts]]
- [Memos manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/memos)
