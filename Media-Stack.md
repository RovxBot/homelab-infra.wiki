# Media stack

[Home](Home) / [Application Catalog](Application-Catalog) / **Media Stack**

The media stack provides local media playback, requests, indexer management and download automation in the `media` namespace. Its applications are deployed through Flux but retain distinct configuration volumes and runtime responsibilities. Large media libraries are mounted from **external NFS**, not stored in Longhorn replicas.

| Component | Responsibility |
| --- | --- |
| Jellyfin | Media browsing, playback and transcoding |
| Jellyseerr | Viewer media requests |
| Sonarr | Television library automation |
| Radarr | Film library automation |
| Prowlarr | Indexer and search configuration |
| SABnzbd | Download processing |

## Architecture

```mermaid
flowchart LR
    Viewer[Viewer / playback client] -->|HTTPS via OCI edge| Jellyfin[Jellyfin]
    User[Media request] --> Jellyseerr[Jellyseerr]
    Jellyseerr -->|Requested titles| Sonarr[Sonarr]
    Jellyseerr -->|Requested titles| Radarr[Radarr]
    Prowlarr[Prowlarr] -->|Indexer settings| Sonarr
    Prowlarr -->|Indexer settings| Radarr
    Sonarr -->|Download job| SAB[SABnzbd]
    Radarr -->|Download job| SAB
    SAB -->|Files| NFS[(External NFS)]
    Sonarr -->|TV library| NFS
    Radarr -->|Film library| NFS
    Jellyfin -->|Playback media| NFS
```

The arrows show intended integrations, not a claim that every application-level API key or path mapping is currently healthy. Validate cross-application integrations after upgrading components or changing mount paths.

## Data and deployment boundaries

Each application has its own single-replica Deployment and persistent configuration claim. The Sonarr, Radarr, Prowlarr and SABnzbd workloads use `Recreate` updates to avoid overlapping writers to RWO application configuration volumes.

Jellyfin is pinned to `metal4` for its reviewed NVIDIA transcoding configuration. Its application state is persistent, while transcode cache can be recreated. Scheduling or GPU changes should be reviewed against the GPU Operator and node availability, not treated as an ordinary replica increase.

Media sources are separate NFS-backed PersistentVolumes with **Retain** reclaim policies. The media application data paths must stay consistent between downloader, automation and player containers; an incorrect mount can make content appear missing or cause files to be copied rather than moved.

> [!IMPORTANT]
> Longhorn backs application configuration where declared. It does not automatically back up external NFS media libraries. Recovery of a library requires its own storage and backup plan, independent of restoring Sonarr, Radarr or Jellyfin settings.

Relevant manifests are under [`apps/jellyfin`](https://github.com/RovxBot/homelab-infra/tree/main/apps/jellyfin), [`apps/sonarr`](https://github.com/RovxBot/homelab-infra/tree/main/apps/sonarr), [`apps/radarr`](https://github.com/RovxBot/homelab-infra/tree/main/apps/radarr) and [`apps/sabnzbd`](https://github.com/RovxBot/homelab-infra/tree/main/apps/sabnzbd).

## Access and security

Jellyfin has an intended public route through the OCI WireGuard/public-edge configuration so supported clients can connect without a browser-only authentication overlay. Its native application accounts remain the authentication boundary. An HTTP NodePort (`32096`) also exists for trusted-network use; it must not be exposed by unreviewed WAN forwarding.

The other media applications have their own Cloudflare Tunnel routes where declared. Cloudflare routing is not equivalent to application authorisation; API tokens and application-specific credentials must remain protected. Refer to [[Cloudflare Tunnel]] for the current hostname-to-Service mapping and [[Network Architecture]] for exposure decisions.

Media workloads use cluster Services for internal requests and native application authentication where configured. The active media overlay leaves its application-specific policies disabled. See [[Cilium]].

## Changes and upgrades

Make application changes through GitOps, review compatibility notes and retain a recovery point for the individual application's configuration volume. When updating a service that changes its database or persistent config format, confirm whether a rollback of its image would also require data recovery.

A change to shared NFS paths needs a coordinated review of all consumers. Do not manually delete the media PVCs as a troubleshooting step or assume their `Retain` policy means files have an independent backup.

## Operate

Check the app controllers, configuration volumes and Services:

```bash
kubectl -n media get deployments
kubectl -n media get pods,services,pvc
kubectl -n flux-system get kustomization apps-media
kubectl -n flux-system get kustomization apps-arr
```

Check Jellyfin's GPU scheduling before making any node-maintenance decision:

```bash
kubectl -n media get pods -o wide
kubectl get nodes
```

A healthy Kubernetes rollout establishes container availability, not that a playback client can transcode, a download can complete, or the media share is writable. Use a representative playback and request/download workflow after consequential changes.

| Symptom | First investigation |
| --- | --- |
| Jellyfin unavailable or transcoding fails | Node `metal4`, GPU device availability, application logs and cache |
| Media files missing | NFS path, mount availability, share permissions and path mappings |
| Requests never reach Sonarr/Radarr | Jellyseerr integration credentials and target API availability |
| Indexer searches fail | Prowlarr connectivity and application credentials |
| Downloads stall | SABnzbd status, download-path mount and destination space |
| App settings disappear after rollout | Configuration PVC status and mount path |

## Related pages

- [[Application Catalog]] · [[Network Architecture]] · [[Oracle Cloud Infrastructure]]
- [[Longhorn]] · [[Backup and Recovery]] · [[Monitoring and Alerts]]
- [Media application sources](https://github.com/RovxBot/homelab-infra/tree/main/apps).
