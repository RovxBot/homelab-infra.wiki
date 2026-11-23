# Koito

[Home](Home) / [Application Catalog](Application-Catalog) / **Koito**

Koito provides a self-hosted music listening history and discovery interface. It receives listens from an internal Multi-Scrobbler bridge that reads an existing Last.fm account. Koito is a **destination for listening history**, not a replacement for the music players' original Last.fm scrobbling configuration.

| Property | Current design |
| --- | --- |
| Namespace | `koito` |
| Web application | `koito` Deployment |
| Ingestion bridge | `koito-lastfm-bridge` Deployment |
| Authentication | Native Koito account and login gate |
| Persistence | Separate Longhorn PVCs for Koito and bridge |
| Public route | `https://koito.cooked.beer` via Cloudflare Tunnel |

## Architecture

```mermaid
flowchart LR
    Players[Music players] -->|Scrobbles| LastFM[Last.fm]
    LastFM -->|Poll and backfill| Bridge[Multi-Scrobbler]
    Bridge -->|Koito API token| Koito[Koito]
    Koito -->|Music history and artwork| DB[(Koito data PVC)]
    Bridge -->|Ingestion state| State[(Bridge PVC)]
    Browser[Signed-in browser] -->|HTTPS via tunnel| Koito
```

Multi-Scrobbler persists its source session and duplicate tracking independently of Koito's listening database. The bridge does not send listens back to Last.fm, so a duplicate direct Koito source should not be configured in the players without an explicit deduplication review.

## Access and identity

Koito uses its own local login gate. The deployed Koito version does not provide the same native Entra OIDC integration as Stirling PDF or Vaultwarden. Cloudflare Tunnel transports requests, but it does not authenticate users on Koito's behalf.

The bridge uses a dedicated Koito API token and Last.fm source credentials. These are stored in `secrets/koito.enc.yaml` under SOPS, not in public Git or dashboard code. The bridge administration UI is not exposed as a public tunnel route; access it only through an approved local port-forward for maintenance.

> [!IMPORTANT]
> The default-password environment variable is for initial database bootstrap, not an ongoing password-reset mechanism. Changing the encrypted bootstrap value does not necessarily replace an existing Koito account password.

See [Koito/Last.fm operations](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/koito-lastfm.md) for the initial identity and bridge authorisation flow.

## Data and upgrade boundaries

Koito's data PVC stores its SQLite database, imported listening history, media images and application-generated caches. The bridge has a separate PVC for session and ingestion state. Both workloads run as single-replica `Recreate` deployments to prevent simultaneous writers.

Backfill and artwork imports may consume substantial disk, CPU and application memory. Review free storage before re-importing years of listening history. A completed bridge request alone does not establish that all records are indexed or visible in Koito.

Longhorn backup snapshots protect these persistent volumes off-site according to the common schedule, but application-level recovery still requires validating both the history database and the bridge's deduplication state. If the bridge is restored to an older state, monitor for repeated or missed listen ingestion.

Upstream migrations and image changes should be tested against a verified backup. Avoid rolling back a Koito binary after a database migration unless the rollback also provides a compatible data restore.

## Health and monitoring

Gatus checks the Koito web health endpoint and the independent bridge endpoint. These checks establish endpoint availability, not that Last.fm is returning new listens or that the latest scrobble has reached Koito.

A representative functional test compares a recent Last.fm listen with Koito's displayed history, allowing for the configured polling interval and normal provider lag.

## Operate

```bash
kubectl -n koito get deployments,pods,services,pvc
kubectl -n flux-system get kustomization apps-koito
kubectl -n koito describe deployment koito
kubectl -n koito describe deployment koito-lastfm-bridge
```

Inspect recent logs with care because identity or listening data can be sensitive. Do not enable excessive logging of source payloads, tokens or bootstrap credentials merely to debug a missing history entry.

| Symptom | First investigation |
| --- | --- |
| Web UI unavailable | Koito readiness, persistent claim and tunnel routing |
| Sign-in rejected | Native account state and login gate; not Entra assignment |
| Last.fm listens missing | Bridge source authentication, polling and target token |
| Duplicate listens | Bridge deduplication state and any direct player integrations |
| Artwork unavailable | Provider requests, cache and image-processing resource use |
| Bridge upgrade fails | Image entry point, config compatibility and PVC state |

## Related pages

- [[Application Catalog]] · [[Monitoring and Alerts]] · [[Cloudflare Tunnel]]
- [[SOPS and Secrets]] · [[Longhorn]] · [[Backup and Recovery]]
- [Koito manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/koito).
