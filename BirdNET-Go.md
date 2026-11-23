# BirdNET-Go

[Home](Home) / [Application Catalog](Application-Catalog) / **BirdNET-Go**

BirdNET-Go detects bird calls from existing network-camera audio feeds and publishes detections to the homelab. It integrates with Mosquitto and Home Assistant, while an independent read-only dashboard adapter provides historical detection views. The cameras and inference run locally; no new host audio devices or GPU allocation are required.

| Property | Current design |
| --- | --- |
| Namespace | `birdnet-go` |
| Sources | Two existing UniFi Protect RTSPS audio streams |
| Persistence | Longhorn config and detection-data PVCs |
| Event transport | Internal Mosquitto MQTT service |
| Public UI | `https://birds.cooked.beer` with native Entra OIDC |
| Dashboard data | Read-only sidecar and Home Assistant integration |

## Architecture

```mermaid
flowchart LR
    Camera[Existing cameras] -->|RTSPS audio| Bird[BirdNET-Go]
    Bird -->|Detections via MQTT| MQTT[Mosquitto]
    MQTT -->|MQTT discovery and events| HA[Home Assistant]
    Bird -->|Detections and FLAC clips| Data[(Longhorn data PVC)]
    Data -->|Read-only SQLite queries| Reader[Dashboard reader]
    HA -->|Authenticated internal API| Reader
    User[Assigned user] -->|OIDC HTTPS| Bird
```

BirdNET-Go decodes the incoming streams with FFmpeg, runs local inference and stores detection information and retained clips. The dashboard adapter reads the application's existing database; it does not write review decisions back into BirdNET-Go.

## Privacy and sign-in

The browser interface is delivered through the existing Cloudflare Tunnel. Native BirdNET-Go OIDC uses a dedicated single-tenant Entra application with explicit user assignment and application-level allowed identities. Public anonymous access, unauthenticated live audio and general subnet bypass are disabled.

Audio streams, camera addresses, signing credentials and private home-location details belong only in secured configuration. The example config in Git intentionally uses placeholders. Encrypted configuration is injected at deployment and copied to the application volume on startup.

> [!IMPORTANT]
> Entra authentication restricts the BirdNET-Go web UI. The MQTT broker and internal dashboard API use **different** credentials and are not secured by Entra browser sessions. Do not expose their internal Services through the public tunnel.

See [[Microsoft Entra ID]], [[Cloudflare Tunnel]] and [the BirdNET operational runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/birdnet-go.md).

## Home Assistant integration

Mosquitto runs separately in the `mqtt` namespace with password authentication and ACLs. BirdNET-Go publishes detection events; Home Assistant subscribes using a separate MQTT identity. The broker is a ClusterIP service, not a public port-forward.

The Home Assistant Birds dashboard combines MQTT discovery with database-backed totals, species lists, review links and playback of stored clips. Its `birdnet_dashboard` integration proxies fixed read endpoints to a private `dashboard-reader` Service; browser users do not receive the adapter's bearer token.

Dashboard notification controls and thresholds are managed by Home Assistant. Detection collection continues even when phone notifications are disabled. Local-only phone delivery settings are separate from inference availability.

## Storage and recovery

The `birdnet-go-config` claim contains writable runtime configuration and model material. `birdnet-go-data` contains the detection database and clips. Both are Longhorn RWO volumes and the Deployment uses `Recreate` updates to avoid competing database writers.

The database-reader sidecar opens SQLite read-only and is constrained to known query and file access paths. It is not a supported way to export or rewrite the original database.

Longhorn backup coverage provides an off-site volume recovery mechanism, but recovery of historical detections and playback must be tested after restoring both the relevant database and clip files. An application restart can temporarily interrupt incoming audio; it should not be interpreted as camera failure.

## Operate

Check the application and the MQTT dependency independently:

```bash
kubectl -n birdnet-go get deployment,pods,services,pvc
kubectl -n mqtt get deployment,services,pvc
kubectl -n flux-system get kustomization apps-birdnet-go
kubectl -n flux-system get kustomization infrastructure-mosquitto
```

Verify the public UI with an assigned account, then check for recent detection timestamps. An available Pod and responding TCP port do not prove audio decoding, model inference or MQTT delivery.

| Symptom | First investigation |
| --- | --- |
| No new detections | RTSPS source reachability, audio decoding and inference logs |
| BirdNET UI login fails | Entra assignment, OIDC configuration and tunnel routing |
| Home Assistant sensors stop updating | Mosquitto status, ACLs, discovery and subscriber connection |
| Historical dashboard is unavailable | Dashboard reader, its token and source SQLite health |
| Clips fail to play | Clip retention, storage volume and signed playback path |
| Notifications stop | Home Assistant automation state and delivery-specific settings |

## Related pages

- [[Home Assistant]] · [[Microsoft Entra ID]] · [[Monitoring and Alerts]]
- [[SOPS and Secrets]] · [[Longhorn]] · [[Application Catalog]]
- [BirdNET-Go manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/birdnet-go) · [Mosquitto configuration](https://github.com/RovxBot/homelab-infra/tree/main/infra/mosquitto).
