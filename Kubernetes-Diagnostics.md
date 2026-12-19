# Kubernetes diagnostics

[Home](Home) / [Identity and Access](Identity-and-Access) / **Kubernetes Diagnostics**

The lab exposes read-only Kubernetes diagnostics through the original OAuth endpoint and the Cloudflare MCP Portal. The direct endpoint and the Portal use separate OAuth and workload identities. It exposes bounded Kubernetes status, current and previous-container logs, events, Flux and Longhorn health without giving the caller a shell or broad Kubernetes administrator credentials.

| Property | Design |
| --- | --- |
| Endpoint | `https://git.cooked.beer/kubernetes/mcp` |
| Namespace | `diagnostics` |
| Authentication | Dedicated Entra OAuth application and `diagnostics.read` scope |
| Runtime identity | ServiceAccount `diagnostics/kubernetes-mcp` |
| Deployment | One replica with persistent OAuth state |
| Transport | Streamable HTTP MCP through Cloudflare Tunnel |

## Authentication and data flow

```mermaid
flowchart LR
    Client[ChatGPT] -->|HTTPS + OAuth| Tunnel[Cloudflare Tunnel]
    Tunnel -->|/kubernetes/mcp| Proxy[Dedicated OAuth MCP service]
    Entra[Microsoft Entra ID] -->|User sign-in and delegated scope| Proxy
    Proxy -->|ServiceAccount read-only API requests| K8s[Kubernetes API]
    K8s -->|Curated fields and bounded logs| Proxy
```

The service requires an assigned Entra user, the approved app role, exact tenant/issuer and audience validation, and `diagnostics.read` delegated scope. The authenticated Entra identity does **not** become the Kubernetes API identity: all backend API calls use the dedicated diagnostics ServiceAccount. Gitea's separate `/mcp` endpoint uses Gitea OAuth and its own permissions.

## Supported diagnostics

The adapter provides tools for listing supported resources, inspecting one named resource, reading bounded Pod logs, reading recent events and describing diagnostic capabilities. Resource types include Pods, workloads, Services and EndpointSlices, nodes, persistent storage, HelmRelease/Kustomization/source status, metrics and Longhorn nodes/volumes.

The resource allowlist and response projections are implemented server-side. Outputs strip unnecessary fields rather than exposing raw Secret-bearing Kubernetes objects. Logs are redacted with defensive credential patterns and size limits, but **redaction is not a guarantee against every sensitive string**.

There are no watch streams, Secret/ConfigMap reads, `exec`, `attach`, port-forwarding, arbitrary Kubernetes proxy requests, token minting or mutation tools. Live kubelet logs may disappear following rotation, deletion or Pod restart; this is not a historical logging archive.

## Cloudflare MCP portal

The portal connects to a separate Kubernetes upstream in `diagnostics-pilot`. The configured Cloudflare portal exposes resource listings, named resource inspection, events and diagnostic capabilities. The direct OAuth endpoint described on this page also exposes bounded Pod logs. See [Cloudflare MCP Portals](Cloudflare-MCP-Portals) for upstream access, routing and client setup.

## Persistent OAuth state

A 1 GiB Longhorn PVC stores encrypted OAuth state and client sessions. One replica and Recreate rollout avoid concurrent writers against RWO storage. Normal Pod replacement retains state; lost storage or rotated signing material may require clients to reconnect and consent again.

> [!IMPORTANT]
> The diagnostics API has access to information across namespaces, but access is restricted to an authorised operator and bounded projections. Do not paste raw diagnostic results into public issues or wiki pages without reviewing them for confidential information.

## Connect and verify

For the original connection in ChatGPT, configure the server URL above and choose OAuth. Dynamic client registration supplies the downstream client identity; do not paste the private Entra client secret into ChatGPT.

An authorised administrator can inspect Kubernetes deployment health:

```bash
kubectl -n diagnostics get deployment,pods,pvc,service
kubectl -n diagnostics get serviceaccount kubernetes-mcp
flux get kustomizations kubernetes-mcp -n flux-system
```

For a narrowly scoped endpoint verification, use the tested smoke helper and its documented credential-file arguments rather than placing bearer tokens in a shell command:

```bash
python3 ops/kubernetes-mcp/smoke.py --help
```

### Troubleshoot

| Symptom | First investigation |
| --- | --- |
| OAuth 401 | Entra assignment, issuer, client metadata or expired token |
| OAuth 403 | Delegated scope or application role |
| Namespace denied | Server-side allowlist and explicit query namespace |
| Kubernetes resource unavailable | ServiceAccount RBAC, Kubernetes API health or target existence |
| Previous log missing | Container rotation and kubelet retention |
| Client must reconnect | OAuth PVC, state key rotation or consent expiry |

## Related pages

- [[Identity and Access]] · [[Microsoft Entra ID]] · [[Kubernetes RBAC]] · [[Monitoring and Alerts]]
- [Diagnostics implementation and security runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/kubernetes-mcp.md).
- [Kubernetes MCP sources](https://github.com/RovxBot/homelab-infra/tree/main/infra/kubernetes-mcp).
