
# Cloudflare Tunnel

[Home](Home) / [Network Architecture](Network-Architecture) / **Cloudflare Tunnel**

## Overview

Cloudflare Tunnel provides secure external connectivity to applications hosted within `cooked-k8s`, without requiring inbound port forwarding on the home router.

The tunnel uses outbound connections established by `cloudflared` connectors running inside Kubernetes.

| Property | Configuration |
| :--- | :--- |
| Provider | Cloudflare Zero Trust |
| Domain | `cooked.beer` |
| Namespace | `cloudflared` |
| Deployment | Kubernetes Deployment |
| Connectors | 2 |
| Configuration | Flux GitOps |
| Credentials | SOPS / age |
| Routing | Hostname and path based |
| Monitoring | Gatus / Upptime |

## Architecture

```mermaid
flowchart TD
    User[External Client]
    DNS[Cloudflare DNS]
    Edge[Cloudflare Edge]
    Access[Cloudflare Access if configured]
    Tunnel[Cloudflare Tunnel]

    User --> DNS
    DNS -.-> Edge
    User --> Edge
    Edge --> Access
    Access --> Tunnel

    subgraph Cluster["cooked-k8s"]
        subgraph NodeA["Node A"]
            CF1[Cloudflared Connector]
        end

        subgraph NodeB["Node B"]
            CF2[Cloudflared Connector]
        end

        Services[Kubernetes Services]
        Apps[Applications]

        CF1 --> Services
        CF2 --> Services
        Services --> Apps
    end

    CF1 -.->|Outbound connection| Tunnel
    CF2 -.->|Outbound connection| Tunnel
    Tunnel --> CF1
    Tunnel --> CF2
```

Cloudflared communicates directly with Kubernetes Services using internal cluster DNS.

> [!NOTE]
> Cloudflare Tunnel operates independently of the Oracle Cloud WireGuard edge. Immich, Jellyfin and WotLK use separate external connectivity paths.

See [[Network Architecture]].

## Connector Availability

Two cloudflared replicas maintain connectivity to the same Cloudflare Tunnel.

| Setting | Configuration |
| :--- | :--- |
| Replicas | 2 |
| Deployment Strategy | RollingUpdate |
| Maximum Unavailable | 1 |
| Maximum Surge | 0 |
| Topology Spread | Kubernetes hostname |
| Maximum Scheduling Skew | 1 |
| Disruption Budget | Minimum 1 available |
| Automatic Container Updates | Disabled |

Topology spread constraints distribute the connectors across separate nodes under normal operation.

> [!IMPORTANT]
> Connector redundancy protects against individual connector and node failures. It does not protect against a complete home Internet outage, cluster outage, or Cloudflare service disruption.

## Application Routing

Routes are maintained declaratively in:

[`infra/cloudflared/config.yaml`](https://github.com/RovxBot/homelab-infra/blob/main/infra/cloudflared/config.yaml)

### Application Hostnames

| Hostname | Application |
| :--- | :--- |
| `git.cooked.beer` | Gitea and MCP services |
| `vault.cooked.beer` | Vaultwarden |
| `home.cooked.beer` | Home Assistant |
| `homepage.cooked.beer` | Homepage |
| `birds.cooked.beer` | BirdNET-Go |
| `openbrew.cooked.beer` | OpenBrew |
| `stirling.cooked.beer` | Stirling PDF |
| `invoice.cooked.beer` | Invoice Ninja |
| `memos.cooked.beer` | Memos |
| `wger.cooked.beer` | wger |
| `koito.cooked.beer` | Koito |
| `grimguzzler.cooked.beer` | Grimguzzler registration |

### Media Management

| Hostname | Application |
| :--- | :--- |
| `prowlarr.cooked.beer` | Prowlarr |
| `radarr.cooked.beer` | Radarr |
| `sonarr.cooked.beer` | Sonarr |
| `sabnzbd.cooked.beer` | SABnzbd |
| `jellyseerr.cooked.beer` | Jellyseerr |

> [!NOTE]
> Immich and Jellyfin are not routed through Cloudflare Tunnel. They use Caddy on the Oracle Cloud public edge.

See [[Oracle Cloud Infrastructure]].

## Path-Based Routing

Multiple services can share a hostname using path-specific ingress rules.

### Gitea and MCP

`git.cooked.beer` provides access to three independent services.

| Path | Backend |
| :--- | :--- |
| `/mcp` | Gitea MCP |
| `/kubernetes/mcp` | Kubernetes Diagnostics MCP |
| `/kubernetes/*` | Kubernetes MCP and OAuth routes |
| OAuth discovery paths | Corresponding MCP service |
| All remaining paths | Gitea |

The Gitea and Kubernetes MCP services use separate OAuth authentication mechanisms, despite sharing the same hostname.

### Homepage Assets

| Path | Backend |
| :--- | :--- |
| `/assets/` routes | Homepage asset service |
| Remaining paths | Homepage application |

> [!IMPORTANT]
> Cloudflared evaluates ingress rules in order. Path-specific rules must appear before the hostname's catch-all application route.

The final ingress rule returns HTTP 404 for unmatched requests.

See [[Gitea]] and [[Kubernetes Diagnostics]].

## Backend Connectivity

Cloudflared routes directly to Kubernetes Services using their internal DNS names.

Example:

```yaml
ingress:
  - hostname: home.cooked.beer
    service: http://home-assistant.home-assistant.svc.cluster.local:8123

  - service: http_status:404
```

This removes the need for dedicated NodePorts solely for Cloudflare Tunnel connectivity.

> [!NOTE]
> External HTTPS does not automatically provide end-to-end TLS to the application. Current Cloudflared routes use internal HTTP service endpoints.

## Authentication and Access

Cloudflare Tunnel and Cloudflare Access perform different functions.

| Component | Responsibility |
| :--- | :--- |
| Cloudflare DNS | Public hostname resolution |
| Cloudflare Tunnel | Connectivity to internal applications |
| Cloudflare Access | Identity-based access policies |
| Microsoft Entra ID | Identity provider |
| Application Authentication | Native application login and permissions |

### Access Models

Applications use different authentication models depending on their client requirements.

| Model | Examples |
| :--- | :--- |
| Cloudflare Access | Homepage and protected media management tools |
| Native Entra SSO | Gitea, Vaultwarden, Stirling PDF |
| Proxy-based Entra SSO | OpenBrew |
| Application Authentication | Applications using independent native credentials |
| OAuth | Gitea MCP and Kubernetes Diagnostics MCP |

See [[Identity and Access]] for the complete authentication architecture.


Cloudflare Access policies are managed separately from the Kubernetes tunnel routing configuration.

> [!CAUTION]
> Creating a Cloudflare Tunnel route does not automatically protect that application with Cloudflare Access. Verify the intended authentication boundary before publishing any new hostname.

Do not introduce an interactive Cloudflare Access login in front of API or OAuth endpoints without validating client compatibility.

See [[Identity and Access]] and [[Microsoft Entra ID]].

## Deployment Security

The cloudflared container is configured with a restricted runtime security posture.

| Control | Configuration |
| :--- | :--- |
| Non-root Execution | Enabled |
| Privilege Escalation | Disabled |
| Linux Capabilities | All dropped |
| Root Filesystem | Read-only |
| Seccomp | RuntimeDefault |
| Service Account Token | Not mounted |
| Container Image | SHA-256 digest pinned |

The connector does not require Kubernetes API credentials to route application traffic.

### Resource Allocation

| Resource | Request | Limit |
| :--- | ---: | ---: |
| CPU | 50m | 500m |
| Memory | 128Mi | 256Mi |

## Credentials Management

Tunnel credentials are stored as a SOPS-encrypted Kubernetes Secret.

| Resource | Location |
| :--- | :--- |
| Encrypted Manifest | `secrets/cloudflared-credentials.enc.yaml` |
| Kubernetes Secret | `cloudflared-credentials` |
| Configuration Mount | `/etc/cloudflared/config.yaml` |
| Credential Mount | `/etc/cloudflared/credentials.json` |

Flux decrypts the credentials within the cluster. Cloudflared mounts the credential file as read-only.

> [!CAUTION]
> Never commit an unencrypted tunnel credential file or authentication token. Replace compromised credentials through an approved rotation procedure.

See [[SOPS and Secrets]].

## Configuration Management

Cloudflared is deployed through the core `infrastructure` Flux Kustomization.

```text
infra/cloudflared/
├── namespace.yaml
├── deployment.yaml
├── config.yaml
├── kustomization.yaml
├── pdb.yaml
└── cloudflared-metrics-service.yaml
```

Kustomize generates the tunnel configuration ConfigMap from `config.yaml`.

Changes to the generated configuration trigger a connector rollout through the Deployment's updated ConfigMap reference.

> [!IMPORTANT]
> Tunnel credentials are mounted using `subPath`. Credential changes require connector replacement or a controlled restart to load the updated file.

Connector updates are managed through GitOps and Renovate rather than cloudflared's built-in automatic update mechanism.

## Adding a New Application

New application routes should follow the standard GitOps deployment process.

1. Deploy the application and its Kubernetes Service.
2. Verify internal connectivity.
3. Define the hostname and backend in `config.yaml`.
4. Configure the corresponding Cloudflare DNS tunnel record.
5. Configure and verify the required authentication policy.
6. Submit and merge the reviewed GitOps change.
7. Confirm connector reconciliation and external connectivity.
8. Add suitable monitoring checks.

> [!IMPORTANT]
> Review authentication before making a new service publicly accessible. Administrative interfaces must not be published without an appropriate access boundary.

## Monitoring

Cloudflared exposes an internal metrics endpoint.

| Property | Configuration |
| :--- | :--- |
| Service | `cloudflared-metrics` |
| Port | 2000/TCP |
| Endpoint | `/metrics` |
| Monitoring | Gatus |
| External Availability | Upptime |

Startup, readiness and liveness probes use the metrics endpoint.

Gatus also monitors selected external authentication boundaries, including:

- Homepage and protected media management routes.
- Gitea MCP authentication.
- Kubernetes MCP authentication.

> [!NOTE]
> A healthy connector metrics endpoint does not prove every public route is working. External connectivity and authentication must be tested separately.

## Troubleshooting

### Connector Health

```bash
kubectl -n cloudflared get pods -o wide

kubectl -n cloudflared get deployment cloudflared

kubectl -n cloudflared logs \
  -l app=cloudflared --tail=100
```

### Flux Reconciliation

```bash
flux get kustomization infrastructure

kubectl -n cloudflared rollout status \
  deployment/cloudflared
```

### Common Symptoms

| Symptom | Investigation |
| :--- | :--- |
| Cloudflare Error 1033 | Tunnel connector availability |
| HTTP 502 | Backend service, DNS or origin connectivity |
| HTTP 404 | Hostname, path matching or application route |
| HTTP 302 | Redirect or expected Access authentication |
| HTTP 401 | Missing or invalid application credentials |
| HTTP 403 | Access policy or application authorisation |
| OAuth failure | Callback configuration, route ordering or identity provider |

An unauthenticated HTTP 401 response is expected from the MCP services when accompanied by the appropriate OAuth challenge.

> [!TIP]
> If an external application fails, first determine whether the issue is with Cloudflare, the tunnel connector, the Kubernetes Service, or the application itself.

## Recovery Access

Selected services retain trusted LAN or WireGuard connectivity for recovery when Cloudflare Tunnel is unavailable.

Gitea maintains dedicated HTTP and SSH NodePorts for local development and recovery.

> [!WARNING]
> Do not expose recovery NodePorts directly to the Internet as a workaround for a Cloudflare outage.

See [[Disaster Recovery]] and [[WireGuard]].

---

## Related Documentation

- [[Network Architecture]]
- [[Cilium]]
- [[WireGuard]]
- [[Oracle Cloud Infrastructure]]
- [[Identity and Access]]
- [[Microsoft Entra ID]]
- [[SOPS and Secrets]]
- [[Gitea]]
- [[Kubernetes Diagnostics]]
- [[Monitoring and Alerts]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Tunnel Configuration | [config.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/cloudflared/config.yaml) |
| Kubernetes Deployment | [deployment.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/cloudflared/deployment.yaml) |
| Kustomize Configuration | [kustomization.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/cloudflared/kustomization.yaml) |
| Disruption Budget | [pdb.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/cloudflared/pdb.yaml) |
| Monitoring | [Gatus configuration](https://github.com/RovxBot/homelab-infra/blob/main/infra/observability/gatus-helmrelease.yaml) |
