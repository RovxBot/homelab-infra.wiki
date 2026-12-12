# AzerothCore WotLK

[Home](Home) / [Application Catalog](Application-Catalog) / **AzerothCore WotLK**

The `wotlk` namespace runs an AzerothCore-based World of Warcraft 3.3.5a realm with a customised Playerbots-enabled core and additional gameplay modules. It is managed by Flux and includes a game authentication service, worldserver, MySQL-compatible database, extracted client data and selected maintenance automation.

| Property | Current design |
| --- | --- |
| Namespace | `wotlk` |
| Game core | AzerothCore with reviewed external modules |
| Server processes | `wotlk-authserver`, `wotlk-worldserver` |
| Database | `wotlk-mariadb` StatefulSet; MySQL 8.0 image |
| Storage | Longhorn database volume and shared RWX game-data PVC |
| Game listeners | TCP `3724` authentication, TCP `8085` world |
| Administration | Cluster-internal worldserver SOAP Service |

## Architecture

```mermaid
flowchart TD
    Client[WoW 3.3.5a client] -->|TCP 3724| Auth[Authserver]
    Client -->|TCP 8085| World[Worldserver]
    Auth -->|Auth database| DB[(MySQL-compatible databases)]
    World -->|World, characters and playerbots| DB
    World -->|Maps, vmaps and mmaps| Data[(Longhorn RWX data)]
    Modules[Playerbots and gameplay modules] -->|Compiled into image| World
    Admin[Reviewed administration] -->|Internal SOAP| World
    DB -.->|Volume recovery| Backup[Longhorn / B2]
```

The two public game listeners use narrowly defined host ports on their selected nodes. SOAP is a separate internal Service, not a public host-port listener. See [[Network Architecture]] and [WotLK host-port migration notes](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/wotlk-hostport-migration.md).

## Core and modules

The image workflow assembles the pinned core, module sources, runtime assets and separately required extraction utilities. The module list includes the Playerbots fork and supporting gameplay modules such as auction-house automation, progression, dungeon clearing, guild funds, custom NPCs and autonomous bot-guild experiments.

The canonical module list lives in [`apps/wotlk/config/modules.txt`](https://github.com/RovxBot/homelab-infra/blob/main/apps/wotlk/config/modules.txt); per-module configuration is in the same `config/` tree. A source entry or enabled setting **does not establish that every autonomous behaviour is production-accepted**. Validate playerbot activity, dungeon behaviour and economy actions through observed runtime evidence, not solely successful image builds.

The realm progression model uses global cumulative brackets. The [progression record](https://github.com/RovxBot/homelab-infra/blob/main/apps/wotlk/PROGRESSION.md) documents its current TBC phase and why removing an applied progression module or disabling a bracket cannot undo persistent database changes.

## Database and persistent assets

The database has distinct logical datasets for authentication, character progression, world state and Playerbots. Database migration and import helpers require careful coordination with server images and running processes.

The shared game-data volume holds extracted DBC/maps/vmaps/mmaps. Client extraction Jobs rely on approved game-client inputs; those files are not equivalent to repository source code. Rebuilding images does not automatically regenerate or validate required map data.

> [!CAUTION]
> The database and game-world state are persistent. Do not run bootstrap, cleanup or client-extraction Jobs simply to troubleshoot a slow server. Confirm the target data, backup freshness, intended operation and available capacity before executing any Job with write access.

Longhorn provides storage replication and off-site volume backups. Live filesystem captures do not automatically prove application-consistent MySQL recovery, so an isolated database restore is required before major schema changes. See [[Backup and Recovery]].

### MySQL cutover verified, application restoration pending

Independent recovery acceptance on 12 December 2026 at 20:41 ACDT verified 527 tables across four databases and three healthy read-write replicas on each Longhorn volume. [Recovery acceptance evidence](https://github.com/RovxBot/homelab-infra/issues/2498#issuecomment-7649732380)

[Phase 1](https://github.com/RovxBot/homelab-infra/pull/2509) was [accepted on 12 December 2026](https://github.com/RovxBot/homelab-infra/issues/2498#issuecomment-7650158229). Staging MySQL shut down cleanly in 1.71 seconds and the replacement volume detached. Production remained ready on the original volume with three read-write replicas.

[Phase 2 PR #2510](https://github.com/RovxBot/homelab-infra/pull/2510) reconciled production MySQL onto `wotlk-mysql-data` with subPath `mysql` at `/var/lib/mysql`. Verification confirmed the replacement server identity, all 527 tables, authentication and grants, three healthy read-write replacement replicas, and enforcement of the production database network policy. The original volume is detached and retained. Both PVs remain Bound with Retain. The original production MySQL graceful shutdown log remains outstanding. [Phase 2 acceptance evidence](https://github.com/RovxBot/homelab-infra/issues/2498#issuecomment-7652145058)

[Phase 3 PR #2512](https://github.com/RovxBot/homelab-infra/pull/2512) proposes restoring one replica each of authserver, worldserver and registration. Independent review and the final pre-merge health check are pending. Recover the shutdown log or record the owner's acknowledgement of the evidence gap before merge. Staging remains scaled to zero with deny-all isolation. The six WoTLK and two Longhorn CronJobs remain suspended.

Merging phase 3 allows the game server init containers to write before readiness and crosses the database rollback boundary. Once writes resume, returning to the original volume requires a reviewed reconciliation or recovery plan that accounts for changes made on the replacement. Reverting the PVC reference alone is unsafe. The PR records the startup log, game login, world entry, registration, SOAP and monitoring checks for rollout acceptance.

## Deployment and operational boundaries

The realm currently uses one legacy worldserver and one authserver Deployment. A separate [ToCloud9 clustering design](https://github.com/RovxBot/homelab-infra/blob/main/apps/wotlk/CLUSTERING.md) describes a possible controlled cutover. **It is not the current running architecture.** Scaling the legacy worldserver directly is not a supported substitute for that gateway and coordination design.

GitHub Actions builds the server images and opens an image-reference PR after build/smoke tests. A built or published image does not deploy itself; the reviewed GitOps change must reconcile to the running cluster. See [[CI and GitHub Actions]].

The namespace also contains scheduled maintenance manifests. Their presence must not be interpreted as approval to start destructive or data-migrating Jobs manually. The weekly restart is a deliberate maintenance operation with separate scoped ServiceAccount permissions.

## Operate

Use read-only commands to establish current health:

```bash
kubectl -n wotlk get deployments,statefulsets
kubectl -n wotlk get pods,services,pvc
kubectl -n wotlk get cronjobs
kubectl -n flux-system get kustomization apps-wotlk
```

For a failing pod, inspect its state and bounded recent logs before changing anything:

```bash
kubectl -n wotlk describe deployment wotlk-worldserver
kubectl -n wotlk logs deployment/wotlk-worldserver -c worldserver --tail=100
```

Application-specific logs may contain player or account information. Keep full logs and SOAP responses out of the public wiki and GitHub issues. Worldserver readiness indicates the listening process is alive; it does not prove the realm login path, playerbot progression or dungeon encounters work correctly.

| Symptom | First investigation |
| --- | --- |
| Client cannot authenticate | Authserver readiness, host-port route and auth database |
| Realm is listed but cannot enter | Worldserver listener, advertised realm address and character DB |
| Worldserver fails during startup | Module build compatibility, schema migration, config generation and game data |
| Bots behave incorrectly | Relevant module config, state/evidence and module-specific code |
| Game world stalls or lags | Worldserver resource usage, DB health, query load and active bot counts |
| Map/instance data missing | Shared extracted-data volume and client extraction provenance |

## Related pages

- [[Application Catalog]] · [[Kubernetes]] · [[Longhorn]] · [[Backup and Recovery]]
- [[CI and GitHub Actions]] · [[Cluster Maintenance]] · [[Network Architecture]]
- [WotLK manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/wotlk).
