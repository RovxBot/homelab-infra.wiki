
# WireGuard

[Home](Home) / [Network Architecture](Network-Architecture) / **WireGuard**

## Overview

WireGuard provides encrypted connectivity between the `cooked-k8s` Kubernetes cluster and an Oracle Cloud Infrastructure VPS.

The tunnel allows selected applications to use the OCI public IP without requiring inbound application port forwarding on the home router.

A separate WireGuard peer provides private administrative access to the VPS.

| Property | Configuration |
| :--- | :--- |
| Remote Endpoint | Oracle Cloud VPS |
| Region | Melbourne |
| Tunnel Network | `10.77.0.0/24` |
| Protocol | UDP |
| Public Listener | 51820 |
| Kubernetes Namespace | `wireguard` |
| Gateway Node | `metal7` |
| Gateway Replicas | 1 |
| Routing | IP forwarding and NAT |
| Configuration | Flux / Terraform |

## Architecture

```mermaid
flowchart TD
    Internet[Internet Clients]
    Admin[Administrator Workstation]

    subgraph OCI["Oracle Cloud VPS"]
        Firewall[OCI NSG and Host Firewall]
        Caddy[Caddy HTTPS]
        NAT[TCP Forwarding]
        WGServer[WireGuard wg0]
        SSH[Private SSH]

        Firewall --> Caddy
        Firewall --> NAT
        Firewall --> WGServer
        Caddy --> WGServer
        NAT --> WGServer
        WGServer --> SSH
    end

    subgraph Cluster["cooked-k8s"]
        Gateway[WireGuard Gateway - metal7]
        Media[Immich and Jellyfin]
        Auth[WotLK Authserver]
        World[WotLK Worldserver]

        Gateway --> Media
        Gateway --> Auth
        Gateway --> World
    end

    Internet --> Firewall
    Admin -->|WireGuard| Firewall
    WGServer <-->|Encrypted Tunnel| Gateway
```

The OCI VPS provides a publicly reachable endpoint. The Kubernetes gateway establishes connectivity from the home network.

> [!NOTE]
> WireGuard operates independently of Cloudflare Tunnel. It provides network-level connectivity rather than HTTP hostname routing.

## Peer Configuration

The tunnel uses three distinct peer roles.

| Peer | Tunnel Address | Responsibility |
| :--- | :--- | :--- |
| OCI VPS | `10.77.0.1` | Public edge and remote endpoint |
| Kubernetes Gateway | `10.77.0.2` | Home-network connectivity |
| Administrator | `10.77.0.3` | Private VPS administration |

### Interfaces

| Environment | Interface |
| :--- | :--- |
| OCI VPS | `wg0` |
| Kubernetes Gateway | `vps` |

WireGuard uses public-key cryptography to authenticate peers.

Peer routing is controlled through the `AllowedIPs` configuration.

> [!IMPORTANT]
> The administrator peer is intended for VPS management only. Its client-side `AllowedIPs` should remain restricted to `10.77.0.1/32`, rather than providing unrestricted access to the home LAN.

## Kubernetes Gateway

The WireGuard gateway runs as a single Kubernetes Deployment.

| Setting | Configuration |
| :--- | :--- |
| Deployment | `wireguard-client` |
| Namespace | `wireguard` |
| Node Selector | `metal7` |
| Replicas | 1 |
| Container | LinuxServer WireGuard |
| Image Management | Digest pinned |
| Maximum Surge | 0 |
| Maximum Unavailable | 1 |
| Runtime | Privileged / NET_ADMIN |

The gateway provides the home-side tunnel and NAT functionality.

### Configuration Initialisation

An init container stages the WireGuard configuration before the main container starts.

```mermaid
flowchart LR
    Secret[Kubernetes Secret]
    Init[Init Container]
    Volume[Temporary Configuration Volume]
    WG[WireGuard Container]

    Secret --> Init
    Init --> Volume
    Volume --> WG
```

The configuration is copied into:

`/config/wg_confs/vps.conf`

File permissions are restricted to `0600`.

> [!WARNING]
> The gateway is intentionally a single instance. Running multiple replicas with the same WireGuard identity could create conflicting peer endpoints and routing behaviour.

## Routing and NAT

WireGuard carries traffic between the OCI VPS and selected home-network destinations.

The public edge uses two forwarding methods:

| Method | Purpose |
| :--- | :--- |
| Caddy Reverse Proxy | HTTPS application traffic |
| iptables DNAT | Game-server TCP forwarding |

Masquerading supports the return path for forwarded traffic.

### Required Backend Routes

The OCI home peer must provide routes to the required backend nodes.

| Node | LAN Address | Purpose |
| :--- | :--- | :--- |
| `metal7` | `192.168.1.197/32` | Media NodePorts and WotLK Authserver |
| `metal4` | `192.168.1.47/32` | WotLK Worldserver |

These destinations must be represented in the OCI peer's routing configuration.

> [!IMPORTANT]
> Changing the WireGuard gateway node or relocating a node-pinned game server requires reviewing peer routes, NAT rules, backend addresses and application scheduling together.

## Public Service Mapping

### HTTPS Applications

Caddy terminates HTTPS on the OCI VPS and forwards requests through WireGuard.

| Application | Public Port | Backend |
| :--- | ---: | :--- |
| Immich | 443 | `metal7:30283` |
| Jellyfin | 443 | `metal7:32096` |

Both applications retain their native authentication systems.

Their Kubernetes NodePort Services use cluster-wide routing, allowing the backend pods to run on other eligible nodes.

### WotLK Game Servers

Game traffic is forwarded directly using iptables.

| Service | Public TCP Port | Backend |
| :--- | ---: | :--- |
| Authserver | 3724 | `metal7:3724` |
| Worldserver | 8443 | `metal4:8085` |

The game servers use explicit HostPort mappings through Cilium's portmap integration.

> [!NOTE]
> Public TCP 443 is reserved for HTTPS. The WotLK realm advertises TCP 8443 for worldserver connectivity.

Database and SOAP administrative interfaces are not included in public forwarding.

See [[AzerothCore]] and [[Cilium]].

## MTU and TCP Handling

The OCI edge uses explicit tunnel sizing to avoid oversized packets caused by the cloud network's jumbo-MTU interface.

| Setting | Configuration |
| :--- | :--- |
| OCI WireGuard MTU | 1370 |
| TCP MSS Clamping | Enabled |
| TCP MTU Probing | Enabled |
| IPv4 Forwarding | Enabled |

TCP MSS clamping is configured for traffic forwarded through the WireGuard interface in both directions.

> [!IMPORTANT]
> A successful WireGuard handshake does not prove application traffic is healthy. Incorrect MTU or MSS handling can cause stalled connections, failed downloads, or game-server connectivity problems.

## Private VPS Administration

SSH administration uses a dedicated WireGuard workstation peer.

```text
Administrator
     |
     v
WireGuard UDP 51820
     |
     v
OCI WireGuard Interface
     |
     v
Private SSH TCP 22
```

Connect to the VPS after establishing the administrator tunnel:

```bash
ssh ubuntu@10.77.0.1
```

### Administration Controls

| Control | Configuration |
| :--- | :--- |
| Public SSH | Disabled by design |
| Private SSH | Through WireGuard |
| SSH Authentication | Public keys |
| Administrator Peer | Dedicated key pair |
| Peer Persistence | systemd drop-in |
| Client Route | `10.77.0.1/32` |

The repository includes helper scripts for installing the administrator peer and restricting SSH to WireGuard.

> [!CAUTION]
> Always verify a working SSH session through WireGuard before removing public SSH access during initial provisioning or recovery. Otherwise, the administrator may lose remote access to the VPS.

## Secrets Management

WireGuard private keys and peer configurations are encrypted using SOPS.

| Configuration | Repository Location |
| :--- | :--- |
| Kubernetes Gateway | `infra/wireguard/wireguard-client-conf.enc.yaml` |
| OCI Peer Configuration | `terraform/oci-free-tier/wireguard-peer-config.enc.yaml` |

Kubernetes credentials are decrypted by Flux.

OCI credentials are materialised through the Terraform deployment workflow.

Administrator workstation private keys are maintained separately.

> [!CAUTION]
> Never commit decrypted WireGuard configurations, private keys, generated Terraform secret variables or Terraform state files.

> [!NOTE]
> SOPS protects WireGuard credentials stored in Git. Decrypted credentials may still be present in Terraform state or instance bootstrap metadata. Protect access to the HCP Terraform workspace accordingly.

See [[SOPS and Secrets]].

## Configuration Ownership

WireGuard is managed across two separate infrastructure environments.

| Component | Management |
| :--- | :--- |
| Kubernetes Gateway | Flux |
| Kubernetes Secret | SOPS / Flux |
| OCI VPS | Terraform |
| OCI Network Security | Terraform |
| VPS Bootstrap | Terraform / cloud-init |
| Public Forwarding | iptables / systemd |
| Caddy Configuration | Repository-managed configuration |
| Administrator Peer | VPS systemd drop-in |

> [!IMPORTANT]
> Flux manages the Kubernetes gateway, not the operating system or live configuration of the Oracle Cloud VPS.

Changes affecting both environments must be coordinated.

## Monitoring and Diagnostics

### Kubernetes Gateway

```bash
kubectl -n wireguard get pods -o wide

kubectl -n wireguard get deployment wireguard-client

kubectl -n wireguard logs deployment/wireguard-client \
  -c wireguard --tail=100
```

### Tunnel Status

```bash
kubectl -n wireguard exec deployment/wireguard-client \
  -c wireguard -- wg show vps
```

On the OCI VPS:

```bash
sudo wg show wg0

sudo systemctl status wg-quick@wg0

sudo systemctl status wireguard-edge-forwarding.service
```

Check the latest handshake, peer routes and transfer counters.

### Forwarding Diagnostics

On the OCI VPS:

```bash
sudo iptables -t nat -S PREROUTING

sudo iptables -t nat -S POSTROUTING

sudo iptables -S FORWARD

ip route get 192.168.1.197

ip route get 192.168.1.47
```

> [!NOTE]
> The Kubernetes liveness and readiness probes verify that the `vps` interface exists. They do not verify a recent peer handshake or successful end-to-end application connectivity.

Gatus and Upptime provide additional service-level monitoring.

## Troubleshooting

| Symptom | Investigation |
| :--- | :--- |
| No recent handshake | Endpoint, UDP 51820, peer keys, firewall |
| Handshake but no traffic | AllowedIPs, routing, forwarding, NAT |
| HTTPS returns 502 | Caddy backend and NodePort connectivity |
| Game authentication fails | TCP 3724 forwarding |
| Game login works but world fails | TCP 8443 forwarding and advertised realm port |
| Connections stall | MTU and TCP MSS handling |
| Gateway cannot schedule | Availability of `metal7` |
| SSH unavailable | Administrator peer and host firewall |

Start with read-only diagnostics before restarting either end of the tunnel.

## Maintenance and Recovery

WireGuard maintenance must account for its single-instance gateway design.

Before performing maintenance:

1. Confirm administrator access to the OCI VPS.
2. Check the Kubernetes gateway and peer handshake.
3. Review active public service dependencies.
4. Confirm encrypted peer configurations are recoverable.
5. Perform the reviewed change.
6. Verify tunnel and backend connectivity.
7. Test public application and game-server access.

### Forwarding Recovery

The OCI VPS uses a persistent systemd service to restore public forwarding rules after reboot.

If the tunnel is healthy but public forwarding rules are missing, inspect the forwarding service before considering a controlled restart.

```bash
sudo systemctl status wireguard-edge-forwarding.service
```

The canonical forwarding implementation is maintained in `vps-public-edge.sh`.

> [!WARNING]
> Maintenance of `metal7` can interrupt all OCI public application routes, even when the application workloads themselves remain healthy.

> [!CAUTION]
> Changes to Terraform cloud-init configuration do not automatically update the running VPS. Existing instance user-data changes are ignored to prevent unintended instance replacement.

> [!IMPORTANT]
> Ignoring cloud-init user-data changes prevents one specific cause of instance replacement. It does not prevent all destructive Terraform changes.

See [[Oracle Cloud Infrastructure]] and [[Disaster Recovery]].

---

## Related Documentation

- [[Network Architecture]]
- [[Cloudflare Tunnel]]
- [[Oracle Cloud Infrastructure]]
- [[Cilium]]
- [[SOPS and Secrets]]
- [[AzerothCore]]
- [[Cluster Maintenance]]
- [[Monitoring and Alerts]]
- [[Disaster Recovery]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Kubernetes Gateway | [infra/wireguard](https://github.com/RovxBot/homelab-infra/tree/main/infra/wireguard) |
| OCI Terraform | [terraform/oci-free-tier](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-free-tier) |
| Public Forwarding | [vps-public-edge.sh](https://github.com/RovxBot/homelab-infra/blob/main/terraform/oci-free-tier/ops/wireguard/vps-public-edge.sh) |
| Caddy | [Caddyfile](https://github.com/RovxBot/homelab-infra/blob/main/terraform/oci-free-tier/ops/wireguard/Caddyfile) |
| Administrator Peer | [install-admin-wireguard-peer.sh](https://github.com/RovxBot/homelab-infra/blob/main/terraform/oci-free-tier/ops/wireguard/install-admin-wireguard-peer.sh) |
| SSH Restrictions | [restrict-ssh-to-wireguard.sh](https://github.com/RovxBot/homelab-infra/blob/main/terraform/oci-free-tier/ops/wireguard/restrict-ssh-to-wireguard.sh) |
