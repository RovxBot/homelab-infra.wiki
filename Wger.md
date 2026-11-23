# Wger

[Home](Home) / [Application Catalog](Application-Catalog) / **Wger**

Wger provides workout, exercise and nutrition management on `cooked-k8s`. Its deployment combines Django application services with PostgreSQL, Redis, Celery and PowerSync. The login integration uses a repository-managed Microsoft Entra adapter rather than a generic Cloudflare-only access gate.

| Property | Current design |
| --- | --- |
| Namespace | `wger` |
| Application image | `wger/server:2.7` pinned by digest |
| Frontend | Nginx plus Django web application |
| Primary database | PostgreSQL 15 with logical replication enabled |
| Background tasks | Celery worker and scheduler; Redis broker/cache |
| Synchronisation | PowerSync service and configured sync rules |
| Authentication | Entra OIDC through Wger's application integration |
| Storage | Longhorn PostgreSQL, static/media, Redis and scheduler PVCs |

## Architecture

```mermaid
flowchart TD
    Client[Web or supported client] --> Tunnel[Cloudflare HTTPS]
    Tunnel --> Nginx[Wger Nginx]
    Nginx --> Django[Django web]
    Django -->|OIDC| Entra[Microsoft Entra ID]
    Django --> Pg[(PostgreSQL)]
    Django --> Redis[Redis]
    Redis --> Worker[Celery worker and beat]
    Pg -->|Logical replication| Sync[PowerSync]
    Django --> Assets[(Static and media PVCs)]
```

The web Deployment boots the application and serves it internally over port `8000`; Nginx provides the public-facing service path. Background workers perform synchronisation and other scheduled tasks. PowerSync uses PostgreSQL logical replication and sync rules to expose supported application data to compatible clients; it is not a backup of the application database.

## Storage and state

| Claim | Purpose |
| --- | --- |
| `wger-postgres` | Primary database, 10 GiB RWO |
| `wger-static` | Shared static assets, 5 GiB RWX |
| `wger-media` | User media, 10 GiB RWX |
| `wger-redis` | Redis state, 2 GiB RWO |
| `wger-celery-beat` | Scheduler state, 1 GiB RWO |

All claims use Longhorn. The application depends on the database **and** user media for a complete recovery. A volume snapshot of an active PostgreSQL database is a crash-consistent recovery point, not a coordinated, application-tested backup. Redis is used for broker/cache semantics; treat queued jobs and scheduler state according to their actual persistence and replay characteristics.

## Identity and secrets

`apps/wger/entra.py` declares the dedicated Entra social account provider with PKCE, while `entra_adapter.py` restricts signup to that provider. Application secrets and PostgreSQL credentials reside in `secrets/wger.enc.yaml`. Keep authentication, authorisation, session handling and stored user identity as separate concerns when changing Entra configuration.

NetworkPolicy resources express intended relationships between frontend, database, worker and synchronisation components. These policies **do not enforce isolation** while Cilium policy enforcement is disabled; application authentication and database credentials must remain effective independently.

## Operate

```bash
kubectl -n flux-system get kustomization apps-wger
kubectl -n wger get deployments,pods,services,pvc
kubectl -n wger rollout status deployment/wger-web --timeout=10m
kubectl -n wger logs deployment/wger-web --since=15m
kubectl -n wger get events --sort-by=.lastTimestamp
```

A healthy web page does not prove Celery tasks or PowerSync replication are functioning. After a version, authentication or database change, check a real signed-in workflow, a background operation and the mobile/synchronisation path as appropriate.

### Update safely

1. Review changes to Wger's database schema, Python dependencies, background workers and sync rules together.
2. Confirm the latest independently usable database and media recovery points.
3. Validate image compatibility and configuration changes in CI; prefer one reviewed application/dependency PR.
4. Reconcile through Flux and validate Django, PostgreSQL, Celery and PowerSync before closing the change.

Never recreate the PostgreSQL PVC to resolve migrations, and do not widen Entra signup rules to work around a broken login flow.

## Troubleshoot

| Symptom | First investigation |
| --- | --- |
| Login loops or fails | Entra client configuration, redirect and Django adapter |
| Frontend available but pages fail | Django logs and PostgreSQL readiness |
| Exercise synchronisation stalls | Celery worker/beat and Redis broker |
| Mobile data is stale | PowerSync, PostgreSQL logical replication and sync rule errors |
| Static files missing | `wger-static`, Nginx mount and bootstrap |
| Uploads unavailable | `wger-media` attachment, permissions and backup provenance |

## Related pages

- [[Microsoft Entra ID]] · [[SOPS and Secrets]] · [[Longhorn]] · [[Backup and Recovery]]
- [[Monitoring and Alerts]] · [Wger manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/wger)
