# Cloudflare Tunnel

[Home](Home) / [Network Architecture](Network-Architecture) / **Cloudflare Tunnel**

Cloudflare Tunnel publishes selected HTTP applications without requiring direct inbound web forwarding to the home router. The in-cluster `cloudflared` connectors receive requests through Cloudflare tunnels and route them to Kubernetes Services.

## Request flow

```mermaid
flowchart LR
    User[External client] -->|HTTPS| CF[Cloudflare edge]
    CF -->|Tunnel| Connector[cloudflared Pods]
    Connector -->|HTTP / cluster DNS| Service[ClusterIP Service]
    Service --> Pod[Application Pod]
```

The shared connector uses a file-based, ordered ingress configuration. Route-specific paths such as the Gitea MCP and Kubernetes Diagnostics MCP endpoints must appear before the generic `git.cooked.beer` host route.

## Routing examples

| Host | Internal destination |
| --- | --- |
| `git.cooked.beer` | Gitea, with more-specific MCP routes |
| `vault.cooked.beer` | Vaultwarden |
| `stirling.cooked.beer` | Stirling PDF |
| `homepage.cooked.beer` | Homepage and assets |
| `home.cooked.beer` | Home Assistant |

Other routes include media management tools, Memos, Koito, Invoice Ninja, Wger and BirdNET-Go. The complete host and path inventory lives in [infra/cloudflared/config.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/cloudflared/config.yaml). The final unmatched ingress rule returns HTTP 404.

## Authentication is separate from tunnelling

Cloudflare Tunnel transports traffic; it does **not** guarantee identity or authorisation. Selected administrative routes use Cloudflare Access, while other applications rely on native Entra OIDC, proxy-based OIDC or their own login mechanisms.

- Gitea, Vaultwarden and Stirling PDF have application-level Entra integrations.
- Some media application clients require direct native authentication rather than a Cloudflare Access browser prompt.
- The Kubernetes Diagnostics MCP and Gitea MCP require their own OAuth flows.

Do not insert a new Access policy in front of a native or API client without testing its authentication and callback behaviour.

## MCP routing and origin TLS

The shared tunnel carries web applications and public OAuth paths. The separate `cloudflared-mcp` connector carries private upstream traffic from [Cloudflare MCP Portals](Cloudflare-MCP-Portals). Both connector Deployments run two replicas. Use [certificate management](Certificate-Management) for origin issuance, renewal and trust.

## Operate

```bash
kubectl -n cloudflared get deployment,pods,services
kubectl -n cloudflared-mcp get deployment,pods
kubectl -n cloudflared get events --sort-by=.lastTimestamp
flux get kustomizations -A
```

If a host resolves but the application fails, inspect ingress rule order, the target ClusterIP Service and endpoints, then application readiness and authentication. A connector Pod being Ready does not establish that every configured route works.

## Troubleshoot

| Symptom | Check |
| --- | --- |
| Host returns 404 | Ingress order and unmatched fallback |
| Host returns gateway error | Target Service, endpoints and application |
| OAuth callback fails | Exact path mapping and application redirect URI |
| Connector cannot connect | Tunnel credentials, pod status, outbound connectivity |
| Media app unavailable | Determine whether it uses OCI rather than Cloudflare |

## Related pages

- [[Network Architecture]] · [[Identity and Access]] · [[Microsoft Entra ID]]
- [Tunnel configuration](https://github.com/RovxBot/homelab-infra/tree/main/infra/cloudflared).
