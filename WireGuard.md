# WireGuard

[Home](Home) / [Network Architecture](Network-Architecture) / **WireGuard**

WireGuard connects the OCI public edge to the private home network through an encrypted, peer-authenticated tunnel. The Kubernetes gateway is a single pinned deployment on `metal7`; the OCI VM also supports a separately controlled administrative peer.

## Topology

```mermaid
flowchart LR
    OCI[OCI VPS wg0 / 10.77.0.1] <-->|UDP 51820 encrypted tunnel| WG[Kubernetes gateway / 10.77.0.2]
    WG -->|NAT / private routes| LAN[Trusted LAN and service endpoints]
    LAN --> Apps[Immich, Jellyfin, cluster services]
    Admin[Authorised administrator] -->|separate WireGuard peer| OCI
```

| Property | Current configuration |
| --- | --- |
| Public WireGuard listener | OCI UDP `51820` |
| OCI tunnel interface | `wg0`, `10.77.0.1/24` |
| Kubernetes gateway interface | `wg0`, `10.77.0.2/24` |
| Kubernetes gateway | `Deployment/wireguard-client` |
| Gateway placement | `metal7` |
| Client configuration | SOPS-encrypted manifest |

The gateway provides NAT into trusted internal routes. It is not a redundant multi-node tunnel gateway; a failed `metal7` or gateway Pod can interrupt the edge paths that depend on it.

## Security boundaries

WireGuard keys authenticate tunnel peers, but application access still requires the destination's own security controls. OCI limits public ingress to reviewed services and protects SSH behind its dedicated private administrative peer.

The cluster-side peer configuration is stored in `infra/wireguard/wireguard-client-conf.enc.yaml`; the OCI side uses separately protected Terraform material. Never paste keys, decrypted peer configuration or live administrative kubeconfigs into public documentation.

## Check tunnel health

```bash
kubectl -n wireguard get deployment,pods
kubectl -n wireguard get events --sort-by=.lastTimestamp
kubectl get node metal7
```

Confirm handshake and transfer statistics using the approved endpoint-specific operator procedure. Avoid printing private keys or complete configuration into retained logs. Application health must be tested independently of a successful WireGuard handshake.

## Failure and recovery

| Symptom | Check |
| --- | --- |
| Handshake absent | OCI UDP 51820, firewall, peer route and Pod readiness |
| Handshake present, traffic fails | AllowedIPs, NAT, destination routes and host firewall |
| Only public media route fails | OCI Caddy, destination NodePort and app health |
| OCI SSH unavailable | Dedicated admin peer and restricted firewall policy |
| Gateway rescheduled incorrectly | `metal7` node selector and network dependencies |

> [!WARNING]
> Do not widen public SSH ingress, change peer addressing or move the gateway as an incidental fix. Changes must preserve the approved edge path and include an independent recovery route.

## Related pages

- [[Oracle Cloud Infrastructure]] · [[Network Architecture]] · [[Cloudflare Tunnel]] · [[SOPS and Secrets]]
- [Kubernetes WireGuard manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/wireguard).
