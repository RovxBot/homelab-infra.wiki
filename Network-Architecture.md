# Network architecture

[Home](Home) / **Network Architecture**

Network connectivity is divided between the trusted home network, Kubernetes pod and service networking, Cloudflare Tunnel and the OCI WireGuard public edge. Different entry paths have different authentication and recovery requirements; there is no single universal ingress or identity proxy.

## Traffic paths

```mermaid
flowchart TD
    Browser[Public web browser] -->|HTTPS| Cloudflare[Cloudflare Tunnel]
    Cloudflare -->|cluster service| App[Selected applications]
    Media[Public media client] -->|HTTPS| OCI[OCI edge / Caddy]
    OCI -->|WireGuard tunnel| Gateway[WireGuard gateway on metal7]
    Gateway -->|trusted node/service route| MediaApp[Immich / Jellyfin]
    Admin[Trusted LAN admin] -->|private API / NodePort| Cluster[Kubernetes cluster]
    Cluster -->|Geneve| Pods[Pods and services]
```

Cloudflare Tunnel carries selected HTTP services from `cloudflared` to ClusterIP Services. OCI handles intentional direct public media routes and WoW TCP forwarding. A separate administrative WireGuard peer provides controlled private access to the OCI host.

## Kubernetes networking

| Function | Design |
| --- | --- |
| Primary CNI | Cilium |
| Pod routing | Geneve encapsulation, UDP 6081 |
| Pod address pool | `10.245.0.0/16`, /24 per node |
| Service handling | kube-proxy retained |
| Network policy enforcement | Cilium `default` mode, per direction on selected endpoints |
| Cluster discovery | Kubernetes Services and Talos-managed cluster DNS |
| Private service discovery | [Shared CoreDNS resolver](Private-DNS) for specific in-cluster workload identities |

Check the applied policy selectors and endpoint direction before relying on isolation. [Cilium](Cilium#network-policy) describes how active policies select workloads. Zabbix server opts in to [private DNS](Private-DNS#consumer-configuration). The shared resolver forwards ordinary lookups to Talos-managed cluster DNS.

### Management and node networking

Pods reach the Kubernetes API through Service TCP 443, which translates to control-plane TCP 6443. Kube-proxy reaches the API through the local KubePrism listener. Cilium, kube-proxy and the Geneve underlay use node networking. Host-network workloads can appear as node identities at workload endpoints. WireGuard routes, network ACLs and credentials govern external management access.

## Access boundaries

| Path | Intended use | Main security boundary |
| --- | --- | --- |
| Cloudflare Tunnel | Selected public web services | Route protection plus application/Access authentication |
| OCI public edge | Immich, Jellyfin and approved TCP endpoints | Application authentication and edge firewall |
| WireGuard | Private connectivity and administration | Peer keys and route/firewall restrictions |
| LAN NodePorts | Explicitly accepted internal integrations and recovery | Trusted LAN, app authentication and no WAN forwarding |
| Kubernetes API | Administrative and controller access | Entra OIDC/certificates and RBAC |
| Cloudflare MCP portal | Approved tools from internal and external upstreams | Cloudflare Access, upstream authentication and private Gateway routes |

Cloudflare Access is enabled only for selected routes. Cloudflare Tunnel by itself does not provide user authentication. Immich and Jellyfin use application-level login at their direct OCI route.

## Intentional NodePorts

The NodePort inventory and accepted LAN exposure are documented by [ADR 0001](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0001-lan-nodeport-access.md). Common examples include Longhorn UI `30080`, Immich `30283`, Jellyfin `32096`, Gitea HTTP recovery `30301` and Git SSH `30222`.

Home Assistant uses a [ClusterIP Service on port 8123](https://github.com/RovxBot/homelab-infra/blob/main/apps/home-assistant/service.yaml) behind Cloudflare Tunnel.

> [!WARNING]
> LAN-reachable NodePorts must not be forwarded from the WAN or exposed by UPnP. New NodePorts require a reviewed dependency and documented exposure decision.

## Check connectivity

```bash
kubectl -n kube-system get daemonset cilium kube-proxy
kubectl get services -A
kubectl get endpointslices -A
kubectl -n cloudflared get pods
kubectl -n wireguard get pods
```

A healthy Service does not establish that its external DNS, reverse-proxy routing or application authentication is correct. Test each boundary separately from the appropriate client location.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| Pods cannot communicate | Cilium agents, routes and node network |
| DNS works but web route fails | Cloudflared ingress order, Service endpoints |
| Media clients fail externally | OCI Caddy, WireGuard and application health |
| Admin cannot reach OCI | Dedicated peer handshake and SSH firewall |
| NodePort unexpectedly public | Router WAN forwarding and firewall configuration |

## Related pages

- [[Cilium]] · [[Cloudflare Tunnel]] · [[WireGuard]] · [[Oracle Cloud Infrastructure]]
- [Cloudflare MCP Portals](Cloudflare-MCP-Portals) · [Certificate management](Certificate-Management)
- [Accepted LAN exposure decision](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0001-lan-nodeport-access.md).
