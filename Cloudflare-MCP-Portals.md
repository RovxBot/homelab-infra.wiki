# Cloudflare MCP Portals

[Home](Home) / [Network architecture](Network-Architecture) / **Cloudflare MCP Portals**

A Cloudflare MCP portal gives an MCP client one HTTPS endpoint for a selected set of upstream servers and tools. The lab's **Homelab MCP - Diagnostics** portal is available at `https://mcp-diagnostics.cooked.beer/mcp`. Cloudflare Access controls who can connect. Each upstream uses its own authentication and permissions. [Cloudflare MCP server portals](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/)

## Configured servers

| Server | Tools exposed by the portal | Upstream authentication |
| --- | --- | --- |
| Kubernetes Diagnostics | List resources, inspect a resource, read events and show diagnostic capabilities | Per-user OAuth. The upstream authorises the Entra user and uses a dedicated Kubernetes ServiceAccount. |
| Gitea - Full Access | Repository, issue, pull request, release, tag and Actions tools, including writes | Per-user Gitea OAuth with an owner gate. Repository permissions govern each operation. |
| Zabbix | Read hosts, host groups, items, history, discovery, problems, templates and triggers | Bearer credential bound to a read-only Zabbix API role. |
| Cloudflare | Cloudflare account tools, including DNS records and API requests | Per-user Cloudflare OAuth. |
| Cloudflare Documentation | Search the documentation and retrieve the Pages migration guide | Public upstream. Portal access still applies. |
| Microsoft Entra | Microsoft Graph guidance, resource queries and authorised changes | Per-user Microsoft Entra OAuth. Graph grants and tenant permissions apply. |

Code Mode is available on an opt-in basis. The portal's tool selection determines what a client sees. The upstream adapter and service permissions determine which requests it can perform.

## Private upstream routing

```mermaid
flowchart LR
    Client[MCP client] -->|HTTPS and Access sign-in| Portal[Cloudflare MCP portal]
    Portal -->|Selected tools| SaaS[Cloudflare and Entra upstreams]
    Portal -->|Server-level Gateway routing| Gateway[Cloudflare Gateway]
    Gateway -->|Private hostname routes| Tunnel[Dedicated cloudflared connector]
    Tunnel -->|Kubernetes Service over HTTPS| Origins[Kubernetes, Gitea and Zabbix MCP origins]
    User[Browser OAuth flow] -->|Public issuer and callback paths| Shared[Shared application tunnel]
    Shared --> OAuth[Kubernetes Portal OAuth listener]
```

Kubernetes Diagnostics, Gitea and Zabbix each have a private hostname route to the dedicated `cloudflared-mcp` connector. The connector's pod-local CoreDNS maps those names to Kubernetes Services. Cilium limits traffic to the expected connector and origin workloads. Each upstream presents a trusted [origin certificate](Certificate-Management#lets-encrypt-certificates). [Connector manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/cloudflared-mcp)

| Private hostname | Kubernetes destination |
| --- | --- |
| `kubernetes-mcp-pilot.internal.cooked.beer` | `kubernetes-mcp-portal` in `diagnostics-pilot` |
| `gitea-mcp-readonly.internal.cooked.beer` | `gitea-mcp-private-readonly` in `gitea-mcp-private` |
| `zabbix-mcp.internal.cooked.beer` | `zabbix-mcp` in `zabbix` |

The Gitea hostname and Deployment name are infrastructure identifiers. The portal's **Gitea - Full Access** server uses its owner-gated OAuth profile. For Kubernetes, the shared public tunnel forwards the OAuth issuer and callback paths on `git.cooked.beer` to the separate OAuth listener. The MCP resource itself uses the private connector. [Shared ingress rules](https://github.com/RovxBot/homelab-infra/blob/main/infra/cloudflared/config.yaml)

## Connect a client

1. In an MCP client that supports a remote HTTPS connector, add `https://mcp-diagnostics.cooked.beer/mcp` as the server URL.
2. Sign in through Cloudflare Access using an assigned identity. Complete any separate upstream OAuth prompts for the tools you use.
3. Check that the intended tools appear and try a bounded read, such as one Kubernetes resource or a small Zabbix host query.

Use the [Cloudflare client setup instructions](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/#connect-to-a-portal) for client-specific callback settings.

## Manage an upstream

Use **Zero Trust** > **Access controls** > **MCP Portals** for portal membership, tool selection and Access policies. Manage the in-cluster adapters, connector DNS, network policies and certificates through Flux.

1. For a private server, verify its hostname route, connector DNS rewrite, Service endpoints and certificate, then enable Gateway routing for that server.
2. Configure the upstream's OAuth or bearer authentication. For OAuth, verify resource and issuer metadata, the registered redirect URI and the allowed user.
3. Select the intended tools and check the upstream role or OAuth scopes. Confirm a representative read before using the connection for operations.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| Client cannot sign in to the portal | Cloudflare Access assignment and client redirect URI |
| One upstream shows a connection error | Its registration and OAuth state under **MCP servers**, independently of Deployment readiness |
| Private upstream times out or fails TLS | Server-level Gateway routing, dedicated connector, pod-local DNS, Cilium and origin certificate |
| Tools are missing | Server membership, portal tool selection, upstream capabilities and client discovery |
| A visible tool returns forbidden | Upstream token scope, user role or server-side policy |

## Related pages

- [Cloudflare Tunnel](Cloudflare-Tunnel)
- [Certificate management](Certificate-Management)
- [Kubernetes diagnostics](Kubernetes-Diagnostics)
- [Gitea](Gitea)
- [Monitoring and alerts](Monitoring-and-Alerts)
