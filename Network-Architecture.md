
# Network Architecture

[Home](Home) / **Network Architecture**

## Overview

The `cooked-k8s` network is built around Cilium for internal Kubernetes networking, Cloudflare Tunnel for external application access, and an Oracle Cloud edge connected through WireGuard.

| Component | Technology |
| :--- | :--- |
| Physical Network | Ethernet LAN |
| Container Networking | Cilium |
| Overlay Protocol | Geneve |
| Service Routing | kube-proxy |
| Service Discovery | CoreDNS |
| External HTTP Routing | Cloudflare Tunnel |
| Public Cloud Edge | Oracle Cloud Infrastructure |
| Encrypted Tunnel | WireGuard |
| Edge Reverse Proxy | Caddy |
| Public DNS | Cloudflare |

## Network Topology

```mermaid
flowchart TD
    Internet[Internet]

    Internet --> CF[Cloudflare]
    Internet --> OCI[Oracle Cloud VPS]

    OCI --> Caddy[Caddy HTTPS]
    OCI --> NAT[TCP Forwarding]

    subgraph Home["Home Network"]
        LAN[Management LAN]

        subgraph K8s["cooked-k8s"]
            CFD[Cloudflared]
            WG[WireGuard Gateway]
            NP[NodePort Services]
            HP[HostPort Listeners]
            SVC[ClusterIP Services]
            CNI[Cilium Geneve Network]
            APP[Application Pods]

            CFD --> SVC
            WG --> NP
            WG --> HP
            NP --> SVC
            SVC --> CNI
            HP --> APP
            CNI --> APP
        end

        LAN --> NP
        LAN --> HP
    end

    CF -->|Outbound tunnel| CFD
    Caddy -->|WireGuard| WG
    NAT -->|WireGuard| WG
```

Two independent external access paths are maintained:

- **Cloudflare Tunnel:** HTTP and HTTPS application access.
- **Oracle Cloud edge:** Selected public media services and game-server traffic.

> [!NOTE]
> Neither design requires inbound application port forwarding through the home Internet router.

## Network Addressing

| Network | Address Range | Purpose |
| :--- | :--- | :--- |
| Management LAN | `192.168.1.0/24` | Physical nodes and local devices |
| Cilium Pod Network | `10.245.0.0/16` | Kubernetes workload addresses |
| Legacy Talos Node CIDR | `10.244.0.0/16` | Kubernetes Node CIDR allocation |
| WireGuard | `10.77.0.0/24` | Encrypted OCI connectivity |

Cilium allocates a `/24` pod address range to each node.

> [!IMPORTANT]
> The legacy Talos Node CIDR is not the active workload network. Cilium independently manages pod addressing through its own IPAM configuration.

## Internal Kubernetes Networking

Cilium is the primary Container Network Interface (CNI) across all eight nodes.

| Setting | Configuration |
| :--- | :--- |
| Routing Mode | Tunnel |
| Encapsulation | Geneve |
| Tunnel Port | UDP 6081 |
| IPAM Mode | Cluster Pool |
| kube-proxy Replacement | Disabled |
| CNI Chaining | portmap |
| Network Policy Enforcement | Disabled |
| Host Legacy Routing | Enabled |
| Hubble | Disabled |

Talos no longer manages Flannel. Cilium owns the active CNI configuration, while kube-proxy continues to manage Kubernetes service routing.

> [!IMPORTANT]
> Kubernetes NetworkPolicy resources are present, but Cilium enforcement is intentionally disabled. Namespace separation must not be considered an active network isolation boundary.

See [[Cilium]] for configuration and maintenance.

## Service Exposure

Applications use different exposure methods depending on their requirements.

| Method | Purpose |
| :--- | :--- |
| ClusterIP | Internal Kubernetes services |
| NodePort | Trusted LAN and OCI backend access |
| HostPort | Dedicated game-server listeners |
| HostNetwork | Home Assistant LAN discovery |
| Cloudflare Tunnel | External HTTP and HTTPS |
| WireGuard | Encrypted private connectivity |

### LAN NodePorts

The following NodePort services are intentionally available on the trusted network.

| Service | TCP Port |
| :--- | ---: |
| Homepage | 30300 |
| Immich | 30283 |
| Jellyfin | 32096 |
| Jellyseerr | 30055 |
| Prowlarr | 30696 |
| Radarr | 30878 |
| Sonarr | 30989 |
| SABnzbd | 30880 |
| Longhorn UI | 30080 |
| Vaultwarden | 32080 |
| Gitea HTTP | 30301 |
| Gitea SSH | 30222 |

> [!WARNING]
> NodePorts provide direct access without Cloudflare Access. They must not be exposed through unrestricted WAN forwarding or UPnP.

### Host Networking

Home Assistant uses `hostNetwork` to support LAN multicast and device discovery.

Its ClusterIP service provides connectivity for Cloudflare Tunnel and internal monitoring.

Home Assistant does not require a separate NodePort service.

### HostPort Listeners

WotLK uses explicit HostPort mappings on dedicated nodes.

| Workload | Node | TCP Port |
| :--- | :--- | ---: |
| Authserver | `metal7` | 3724 |
| Worldserver | `metal4` | 8085 |

These workloads remain on the Cilium pod network. The standard portmap CNI plugin provides the required host-level listeners.

> [!IMPORTANT]
> WotLK database and SOAP administrative interfaces remain ClusterIP-only.

## Cloudflare Tunnel

Cloudflare Tunnel provides external application connectivity without opening inbound ports on the home router.

| Property | Configuration |
| :--- | :--- |
| Namespace | `cloudflared` |
| Replicas | 2 |
| Routing | Hostname and path based |
| Backend | Kubernetes Services |
| Credentials | SOPS-encrypted |
| Availability | Node topology spreading |
| Disruption Budget | Minimum 1 available replica |

### Traffic Flow

```text
External Client
      |
      v
Cloudflare Edge
      |
      v
Cloudflare Tunnel
      |
      v
Cloudflared Pod
      |
      v
Kubernetes Service
      |
      v
Application
```

> [!IMPORTANT]
> Cloudflare Tunnel provides connectivity, not automatic application authentication. Cloudflare Access policies and native application authentication must be configured separately.

Cloudflare routes directly to internal Kubernetes Services rather than using their LAN NodePorts.

Authentication is provided through application-native authentication or Cloudflare Access, depending on the service.

See [[Cloudflare Tunnel]] for routing and access configuration.

## Oracle Cloud Edge

An Oracle Cloud Always Free VPS provides a public IP and an independent external access path.

| Property | Configuration |
| :--- | :--- |
| Provider | Oracle Cloud Infrastructure |
| Region | Melbourne |
| Instance | `VM.Standard.E2.1.Micro` |
| Public Address | Reserved IPv4 |
| Connectivity | WireGuard |
| HTTPS Proxy | Caddy |
| TCP Forwarding | iptables |
| Infrastructure Management | Terraform |

### Public Listeners

| Port | Protocol | Purpose |
| ---: | :--- | :--- |
| 80 | TCP | HTTP / HTTPS redirection |
| 443 | TCP | Caddy HTTPS |
| 3724 | TCP | WotLK authentication |
| 8443 | TCP | WotLK worldserver |
| 51820 | UDP | WireGuard |

SSH administration is restricted to the private WireGuard management path.

### Public Application Routes

| Application | Public Port | Backend |
| :--- | ---: | :--- |
| Immich | 443 | NodePort 30283 |
| Jellyfin | 443 | NodePort 32096 |
| WotLK Authserver | 3724 | HostPort 3724 |
| WotLK Worldserver | 8443 | HostPort 8085 |

Immich and Jellyfin use Caddy for TLS termination and reverse proxying. WotLK uses direct TCP forwarding.

> [!IMPORTANT]
> Immich and Jellyfin are intentionally public applications protected by their own authentication. Caddy provides TLS, not user authentication.

See [[Oracle Cloud Infrastructure]].

## WireGuard

WireGuard connects the Oracle Cloud edge to the home network.

| Component | Configuration |
| :--- | :--- |
| Remote Endpoint | OCI VPS |
| Kubernetes Namespace | `wireguard` |
| Gateway Node | `metal7` |
| Gateway Replicas | 1 |
| Routing | Encrypted tunnel with NAT |
| Administration | Dedicated workstation peer |
| OCI Interface | `wg0` |
| Kubernetes Interface | `vps` |
| OCI Tunnel MTU | 1370 |
| TCP MSS Clamping | Enabled |

The Kubernetes gateway provides access from the OCI edge to approved home-network backends.

> [!WARNING]
> The WireGuard gateway is a single-instance dependency pinned to `metal7`. Maintenance or failure of this node can interrupt OCI-hosted public routes.

Cloudflare Tunnel uses a separate connectivity path and does not depend on the OCI WireGuard gateway.

See [[WireGuard]].

## Network Security

Network security is provided through several layers.

| Layer | Control |
| :--- | :--- |
| Home Network | Router and trusted LAN boundaries |
| Public DNS | Cloudflare |
| Application Access | Native authentication / Cloudflare Access |
| External HTTPS | Cloudflare and Caddy TLS |
| OCI Network | Network Security Groups |
| OCI Host | iptables and SSH restrictions |
| Private Connectivity | WireGuard |
| Kubernetes NetworkPolicy | Defined where required; enforcement disabled |


> [!NOTE]
> Cilium's Geneve overlay provides network encapsulation, not traffic encryption. WireGuard and TLS provide encryption for the applicable external connectivity paths.

> [!CAUTION]
> Do not assume that DNS-only Cloudflare records protect the OCI public IP. The OCI firewall and application authentication remain essential.

## Diagnostics

```bash
# Kubernetes node addresses
kubectl get nodes -o wide

# Kubernetes service configuration
kubectl get services -A

# Cilium and kube-proxy
kubectl -n kube-system get daemonset cilium,kube-proxy

# Cloudflare Tunnel
kubectl -n cloudflared get pods

# WireGuard gateway
kubectl -n wireguard get pods

# Comprehensive Cilium health gate
./scripts/cilium-primary-health.sh
```

Internal service availability is monitored by Gatus. External availability is monitored by Upptime.

[Public System Status](https://rovxbot.github.io/homelab-uptime/)

---

## Related Documentation

- [[Cluster Architecture]]
- [[Kubernetes]]
- [[Cilium]]
- [[Cloudflare Tunnel]]
- [[WireGuard]]
- [[Oracle Cloud Infrastructure]]
- [[Identity and Access]]
- [[Monitoring and Alerts]]

## Configuration Sources

| Component | Repository Path |
| :--- | :--- |
| Cilium | [infra/cilium](https://github.com/RovxBot/homelab-infra/tree/main/infra/cilium) |
| Cloudflare Tunnel | [infra/cloudflared](https://github.com/RovxBot/homelab-infra/tree/main/infra/cloudflared) |
| WireGuard | [infra/wireguard](https://github.com/RovxBot/homelab-infra/tree/main/infra/wireguard) |
| OCI Edge | [terraform/oci-free-tier](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-free-tier) |
