# Koito

[Home](Home) / [Application Catalog](Application-Catalog) / **Koito**

Koito stores music listening history and displays listening trends. Compatible players submit listens to its ListenBrainz-compatible API through Cloudflare Tunnel.

| Property | Current design |
| --- | --- |
| Namespace | `koito` |
| Web application | `koito` Deployment |
| Scrobble ingestion | Koito's ListenBrainz-compatible API |
| Authentication | Native Koito account and login gate |
| Persistence | `koito-data` Longhorn PVC plus retained `koito-lastfm-bridge-data` |
| Public route | `https://koito.cooked.beer` via Cloudflare Tunnel |

## Architecture

```mermaid
flowchart LR
    Players[Compatible music players] -->|HTTPS via tunnel and Koito API token| Koito[Koito]
    Koito -->|Music history and artwork| DB[(Koito data PVC)]
    Browser[Signed-in browser] -->|HTTPS via tunnel| Koito
```

## Scrobble directly to Koito

In Koito, open **Settings → API Keys** and use a client-specific Koito token. In a player that supports a custom ListenBrainz server, set the endpoint to `https://koito.cooked.beer/apis/listenbrainz/1`. Some clients append `/1` themselves and take `https://koito.cooked.beer/apis/listenbrainz`. Play one track and confirm it appears once in Koito's recent history. Existing Last.fm clients can continue sending plays to Last.fm independently. [Koito scrobbler guide](https://koito.io/guides/scrobbler/)

## Access and identity

Koito uses its own local login gate. The deployed Koito version does not provide the same native Entra OIDC integration as Stirling PDF or Vaultwarden. Cloudflare Tunnel transports requests, but it does not authenticate users on Koito's behalf.

Koito's artwork lookup uses `LASTFM_API_KEY` from the SOPS-managed Secret. Keep that key when reviewing old bridge credentials.

> [!IMPORTANT]
> The default-password environment variable is for initial database bootstrap, not an ongoing password-reset mechanism. Changing the encrypted bootstrap value does not necessarily replace an existing Koito account password.

The [Last.fm import tools](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/koito-lastfm.md) can be used with an existing Last.fm export.

## Data and upgrade boundaries

Koito's data PVC stores its SQLite database, imported listening history, media images and application-generated caches. Koito runs as a single-replica `Recreate` Deployment to prevent simultaneous writers. The retained bridge PVC holds historical session and ingestion state and is separate from the Koito database.

Backfill and artwork imports may consume substantial disk, CPU and application memory. Review free storage before re-importing years of listening history. Check that imported records are visible in Koito.

Keep both claims and their backups. For application recovery, validate the Koito database and representative listening history after restore.

Upstream migrations and image changes should be tested against a verified backup. Avoid rolling back a Koito binary after a database migration unless the rollback also provides a compatible data restore.

## Health and monitoring

Gatus checks the Koito web health endpoint. To verify ingestion, submit a direct scrobble from a compatible player and confirm it appears once in recent history.

## Operate

```bash
kubectl -n koito get deployments,pods,services,pvc
kubectl -n flux-system get kustomization apps-koito
kubectl -n koito describe deployment koito
```

Inspect recent logs with care because identity or listening data can be sensitive. Do not enable excessive logging of source payloads, tokens or bootstrap credentials merely to debug a missing history entry.

| Symptom | First investigation |
| --- | --- |
| Web UI unavailable | Koito readiness, persistent claim and tunnel routing |
| Sign-in rejected | Native account state and login gate; not Entra assignment |
| New listens missing | Player's custom ListenBrainz endpoint, token and Koito history |
| Duplicate listens | The player's configured scrobble destinations and any duplicate integrations |
| Artwork unavailable | Provider requests, cache and image-processing resource use |

## Related pages

- [[Application Catalog]] · [[Monitoring and Alerts]] · [[Cloudflare Tunnel]]
- [[SOPS and Secrets]] · [[Longhorn]] · [[Backup and Recovery]]
- [Koito manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/koito).
