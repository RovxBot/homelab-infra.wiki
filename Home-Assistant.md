# Home Assistant

[Home](Home) / **Home Assistant**

Home Assistant runs as a GitOps-managed Kubernetes application for local home automation, dashboards, device control and sensor aggregation. Its host-network workload supports LAN discovery, while its Kubernetes Service remains `ClusterIP` and is exposed remotely through Cloudflare Tunnel.

| Property | Current configuration |
| --- | --- |
| Namespace | `home-assistant` |
| Workload | Deployment with host networking |
| HTTP service | `ClusterIP`, port 8123 |
| State | Persistent Kubernetes volume |
| Config | Repository-managed configuration and reviewed integrations |
| Exposure | `home.cooked.beer` via Cloudflare Tunnel |

## Architecture

```mermaid
flowchart LR
    Device[LAN devices / discovery] -->|local network| HA[Home Assistant Pod]
    HA --> PVC[Persistent configuration volume]
    HA --> MQTT[Mosquitto broker]
    Browser[Remote browser] -->|Cloudflare Tunnel| Service[ClusterIP 8123]
    Service --> HA
    BirdNET[BirdNET-Go events] --> MQTT
```

Host networking is used for device and multicast integrations; the public web route is handled by the internal Kubernetes Service. The current [Service manifest](https://github.com/RovxBot/homelab-infra/blob/main/apps/home-assistant/service.yaml) does **not** define a Home Assistant NodePort.

## Managed configuration

Dashboard and package configuration live under `apps/home-assistant/config`. The repository includes dashboard views for the home, security, power, internet, weather, air quality and bird observations, plus locally managed browser assets.

BirdNET-Go receives selected camera microphone audio and sends observation events through the internal MQTT broker for Home Assistant use. The broker and BirdNET service are separate workloads with their own failure boundaries.

## AirTouch integration

AirTouch uses a reviewed, pinned custom integration with a compatibility/reliability patch. Installation occurs through a controlled init process that fetches the approved source revision and verifies the installed patch marker.

The patch addresses Home Assistant 2026.11 API changes, stale controller state, reconnect and command acknowledgement behaviour, zone discovery and timer lifecycle. An incompatible upstream or Home Assistant update must not be promoted simply because the container image is available.

The [AirTouch patch README](https://github.com/RovxBot/homelab-infra/blob/main/apps/home-assistant/patches/README.md) owns exact source pins, compatibility conditions and the corresponding test procedure.

## Updates and recovery

Home Assistant releases are isolated for review when compatibility-sensitive. A dedicated [Home Assistant Checks workflow](https://github.com/RovxBot/homelab-infra/actions/workflows/home-assistant-checks.yml) runs targeted tests for AirTouch and dashboard behaviour. Passing tests is not a substitute for observing actual physical device control after rollout.

The persistent configuration volume needs a usable backup before significant upgrades. Home Assistant's native timer integration may not emit expiry events for timers that elapsed while it was shut down; the patched flow uses stored deadlines and recovery reconciliation instead of assuming continuous uptime.

> [!IMPORTANT]
> Do not add a public NodePort, disable authentication, or silently replace the pinned integration to address a failed Cloudflare route. Investigate Service reachability and integration compatibility separately.

## Check health

```bash
kubectl -n home-assistant get deployment,pods,service,pvc
kubectl -n home-assistant get events --sort-by=.lastTimestamp
flux get kustomizations -A
```

Expect the Deployment Ready, its PVC Bound and the Service endpoints populated. For device-control failures, inspect application logs and integration state only through the authorised, privacy-appropriate path.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| Remote UI unavailable | Cloudflare route, Service and application readiness |
| LAN device discovery fails | Host networking, multicast and device reachability |
| AirTouch unavailable/stale | Integration version, command acknowledgement and status freshness |
| Dashboard widget misbehaves | Managed custom asset and UI test contract |
| Bird observations missing | BirdNET-Go, MQTT broker and Home Assistant subscription |

## Related pages

- [[Kubernetes]] · [[Cloudflare Tunnel]] · [[Backup and Recovery]] · [[Renovate]]
- [Home Assistant configuration](https://github.com/RovxBot/homelab-infra/tree/main/apps/home-assistant).
