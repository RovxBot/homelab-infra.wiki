# Mosquitto MQTT

[Home](Home) / [Application Catalog](Application-Catalog) / **Mosquitto MQTT**

Mosquitto is the internal MQTT message broker for the BirdNET-Go and Home Assistant integration. It distributes detections and discovery messages inside `cooked-k8s`; it is not a public messaging endpoint.

| Property | Current design |
| --- | --- |
| Namespace | `mqtt` |
| Workload | `mosquitto` Deployment, one replica |
| Image | Eclipse Mosquitto `2.0.23` pinned by digest |
| Internal address | `mosquitto.mqtt.svc.cluster.local:1883` |
| Persistence | Longhorn `mosquitto-data`, 1 GiB, RWO |
| Authentication | Password file and topic-level ACL |
| Exposure | ClusterIP only; no NodePort or Cloudflare route |

## Architecture

```mermaid
flowchart LR
    Camera[UniFi camera audio] --> Bird[BirdNET-Go]
    Bird -->|Authenticated MQTT publish| Broker[Mosquitto]
    Broker -->|Authenticated MQTT subscription| HA[Home Assistant]
    HA --> Dashboard[Birds dashboard and alerts]
    Broker --> Disk[(Longhorn persistence)]
```

BirdNET publishes its detection and Home Assistant discovery topics. Home Assistant reads them and writes the expected lifecycle/status topic. `infra/mosquitto/acl` declares which client account can publish or subscribe to which topics.

| Client | Allowed role |
| --- | --- |
| `birdnet` | Publish bird detection/discovery messages; read Home Assistant status |
| `homeassistant` | Read detections and discovery; write Home Assistant status |

The listener requires authenticated clients (`allow_anonymous false`). Credentials are provisioned from the SOPS-encrypted Mosquitto Secret, not a ConfigMap or documented plaintext. Broker persistence is enabled on the Longhorn volume.

## Network and authentication boundaries

The ClusterIP service listens on TCP `1883`. Home Assistant operates with host networking for device discovery, so its source appears as a node/LAN address rather than an ordinary Pod IP. The repository declares an intended NetworkPolicy allowing BirdNET and the expected host-network source, but **Cilium enforcement remains disabled** (`policyEnforcementMode: never`).

Authentication and MQTT topic ACLs remain active independently of that policy setting. Restrict credentials to their intended integrations and do not expose port 1883 on the internet or add an unauthenticated listener as a diagnostic workaround.

## Configuration changes

The broker uses three GitOps-managed inputs:

- `infra/mosquitto/mosquitto.conf` — listener, persistence, logging and authentication settings.
- `infra/mosquitto/acl` — per-client topic read/write permissions.
- `secrets/mosquitto.enc.yaml` — encrypted password-file material and related credentials.

Change credentials through [[SOPS and Secrets]], coordinate the corresponding BirdNET and Home Assistant credential changes, then verify both publishing and subscribing before retiring the old identity. A broker restart can temporarily interrupt detection delivery. Do not assume all messages are replayed; retained topic behaviour and persistence are separate from application history.

## Operate

```bash
kubectl -n mqtt get deployment,pods,service,pvc
kubectl -n mqtt rollout status deployment/mosquitto --timeout=5m
kubectl -n mqtt logs deployment/mosquitto --since=15m
kubectl -n birdnet-go get deployment birdnet-go
kubectl -n home-assistant get deployment home-assistant
```

A healthy check includes broker readiness, a Bound PVC and evidence that Home Assistant receives new BirdNET events. A TCP readiness probe proves the listener is reachable, **not** that a client is authorised for every required topic.

| Symptom | First investigation |
| --- | --- |
| `Not authorized` | Client identity, password and ACL topic direction |
| Broker starts but no bird events | BirdNET RTSPS/inference, MQTT connection and topic mapping |
| Home Assistant discovery missing | HA MQTT integration, discovery prefix and `homeassistant/status` |
| Broker Pending | RWO volume attachment and scheduling |
| Events stop after password rotation | Both client Secrets and restart/reconnect behaviour |
| Unexpected public MQTT access | Network exposure and firewall; do not rely on inert NetworkPolicy |

## Recovery

Restore broker configuration from GitOps and the required credentials through SOPS. The Longhorn volume can preserve broker state, but BirdNET's own database and Home Assistant entity state are separate recovery domains. Recover integrations and validate a new end-to-end event rather than treating broker pod readiness as proof that historical detections are intact.

## Related pages

- [[BirdNET-Go]] · [[Home Assistant]] · [[SOPS and Secrets]] · [[Network Architecture]]
- [[Longhorn]] · [[Backup and Recovery]]
- [Mosquitto manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/mosquitto)
