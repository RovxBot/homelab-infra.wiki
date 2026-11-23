# OpenBrew

[Home](Home) / [Application Catalog](Application-Catalog) / **OpenBrew**

OpenBrew provides recipe and brewing-session management on `cooked-k8s`. The application uses a legacy Mono/ASP.NET runtime with a SQL Server database. Because upstream OpenBrew does not implement native Entra OIDC, this deployment adds an OAuth2 Proxy and a tightly scoped identity adapter rather than exposing the application's old login system.

| Property | Current design |
| --- | --- |
| Namespace | `openbrew` |
| Application | Single `openbrew` Deployment with runtime preparation |
| Database | SQL Server 2022 Express, `openbrew-db` Deployment |
| Persistent state | Separate 20 GiB database and 5 GiB media Longhorn PVCs |
| Authentication | Entra OIDC through OAuth2 Proxy and `EntraSso.cs` adapter |
| Public route | `https://openbrew.cooked.beer` via Cloudflare Tunnel |

## Architecture

```mermaid
flowchart LR
    Browser[Browser] -->|HTTPS| Tunnel[Cloudflare Tunnel]
    Tunnel -->|HTTP| Proxy[OAuth2 Proxy]
    Proxy -->|OIDC redirect| Entra[Microsoft Entra ID]
    Proxy -->|Validated identity| Adapter[OpenBrew identity adapter]
    Adapter -->|Loopback| App[OpenBrew / Mono]
    App -->|Restricted DB login| SQL[(SQL Server / Longhorn)]
    App -->|Recipe media| PVC[(Media PVC)]
```

The application's `xsp4` process is bound to loopback inside the Pod; the Kubernetes Service exposes only the authentication proxy. The adapter requires the proxy's validated identity and credential on application requests, preserving the existing local OpenBrew user mapping.

## Identity boundary

Entra enterprise application assignment and a limited email allowlist control who can enter the service. OAuth2 Proxy verifies identity-provider tokens, while `EntraSso.cs` prevents an existing legacy application cookie from bypassing the proxy. Local password, Google, registration and password-reset routes are disabled by the adapter.

The adapter is assembled during the startup preparation phase against a reviewed upstream image. It is not a claim that upstream OpenBrew itself supports OIDC. An application upgrade must requalify adapter compatibility and authentication regression tests before the new image is promoted.

> [!IMPORTANT]
> Removing a user from Entra assignment prevents future sign-ins but may not immediately revoke an existing OAuth proxy session. Emergency session revocation is a separate credential-rotation and rollout procedure.

See the [OpenBrew Entra implementation and runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/openbrew-entra.md) for its tested authentication paths and operating boundaries.

## Database and persistence

SQL Server Express runs as a separate single-replica Deployment. Its 20 GiB Longhorn volume stores persistent database files; recipe-related media uses a separate 5 GiB claim. Both claims are deliberately protected against routine GitOps pruning.

Express has database-size and edition constraints that must be considered before importing large recipe datasets. The application uses a dedicated restricted SQL identity after bootstrap. Database administrator credentials are not generally provided to the running web process.

The SQL Server image is mirrored to the reviewed GHCR location because node access to Microsoft's registry is intentionally constrained. The image mirror workflow must preserve the approved upstream source and exact image digest. A rebuilt image or updated dependency is not automatically a safe schema upgrade.

A Longhorn volume backup is useful for recovery, but SQL Server startup and database integrity must be validated after restoring it. Do not apply a new application schema and assume reverting the container image can roll the database back.

## Configuration and updates

OpenBrew's application settings live in [`apps/openbrew/settings.env`](https://github.com/RovxBot/homelab-infra/blob/main/apps/openbrew/settings.env); sensitive connection strings and OAuth credentials come from a SOPS-encrypted Secret. The canonical runtime adapter is in `apps/openbrew/EntraSso.cs`.

The application and database use `Recreate` updates because each has RWO persistent data. A rollout can temporarily interrupt availability. Review images, adapter tests, protected volumes and recovery readiness together before changing the runtime.

## Operate

Use the following read-only checks:

```bash
kubectl -n openbrew get deployments,pods,services,pvc
kubectl -n flux-system get kustomization apps-openbrew
kubectl -n openbrew describe deployment openbrew
kubectl -n openbrew describe deployment openbrew-db
```

An HTTP readiness result does not prove that recipe read/write operations or Entra login work. Verify an assigned browser login and a non-destructive recipe listing after significant changes.

| Symptom | First investigation |
| --- | --- |
| Entra redirect loops | OAuth2 Proxy session, allowed identity and callback |
| Upstream login unexpectedly appears | Adapter application and local-login denial tests |
| App is ready but recipes fail | SQL connectivity, least-privilege login and schema state |
| Database Pod cannot start | SQL image compatibility, PVC and memory headroom |
| Recipe images missing | Media PVC, runtime mount path and file permissions |
| Upgrade fails | Upstream/runtime compatibility, adapter compilation and migration logs |

## Related pages

- [[Application Catalog]] · [[Microsoft Entra ID]] · [[Identity and Access]]
- [[SOPS and Secrets]] · [[Longhorn]] · [[Backup and Recovery]]
- [OpenBrew manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/openbrew).
