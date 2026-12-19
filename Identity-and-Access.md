# Identity and access

[Home](Home) / **Identity and Access**

Identity and access in `cooked-k8s` separates user authentication, Kubernetes authorisation, application roles, workload identities and recovery credentials. Microsoft Entra ID is the current central user identity provider; the cluster and applications retain independent permissions and selected recovery paths.

## Authentication and authorisation

```mermaid
flowchart TD
    User[User] -->|sign in| Entra[Microsoft Entra ID]
    Entra -->|OIDC roles| K8s[Kubernetes API]
    K8s --> RBAC[Kubernetes RBAC]
    Entra -->|OIDC| Apps[Application sign-in]
    Apps --> Local[Application roles / permissions]
    Entra -->|federated identity| Access[Cloudflare Access]
    SA[Workload ServiceAccounts] --> RBAC
    Recovery[Protected independent credentials] -.->|emergency| K8s
```

Entra proves identity; Kubernetes RBAC and application-local permissions determine effective access. A successfully authenticated user is not automatically a cluster or application administrator.

## Primary controls

| Control | Responsibility |
| --- | --- |
| Entra ID | Human identity, MFA and applicable Conditional Access |
| Kubernetes RBAC | API authorisation for users and ServiceAccounts |
| Cloudflare Access | Selected protected web routes |
| SOPS / age | Encryption of Git-stored credentials |
| PSA and Kyverno | Preventive workload admission and governance |
| StackRox | Central and Scanner V4 for deployment and image assessment |

Kyverno and PSA own preventive enforcement. Zabbix reports policy assurance and assessment health. Operators review findings and deliver approved fixes through GitOps.

## Application authentication

Different applications use the mechanism compatible with their clients and operational requirements.

| Mechanism | Examples |
| --- | --- |
| Native Entra OIDC | Gitea, Vaultwarden, Stirling PDF, BirdNET-Go |
| Cloudflare Access | Selected administrative web endpoints |
| Native application login | Immich and Jellyfin public OCI routes |
| OAuth with scoped tools | Gitea MCP, Kubernetes Diagnostics MCP |

Cloudflare Tunnel is transport, not an authentication provider. The OCI media edge bypasses Cloudflare Access by design and depends on application authentication.

## Privileged and recovery paths

Normal Kubernetes administration uses Entra OIDC with explicit application-role claims. Talos administration uses separate client certificates. Gitea retains a local recovery administrator; OCI SSH is restricted to the independent private WireGuard administration path.

> [!WARNING]
> Do not eliminate independent recovery access when adding SSO. Identity-provider, DNS or Cloudflare outages must not make infrastructure recovery impossible.

Private keys, tenant-specific object identifiers, archive passphrases and rendered recovery configurations are deliberately excluded from the public wiki. See [[SOPS and Secrets]].

## Preventive and detective security

PSA and Kyverno constrain which workloads Kubernetes admits. The scheduled Kyverno assurance job and Zabbix track policy inventory and exception review. StackRox Central and Scanner V4 are deployed for assessment, and SecuredCluster runtime collection remains inactive. See [StackRox](StackRox) and [Monitoring and alerts](Monitoring-and-Alerts#private-dns-and-security-monitoring).

## Review access

An access review should cover Entra application assignments, effective Kubernetes bindings, application-native roles, API tokens, ServiceAccount permissions and whether emergency credentials remain usable.

A removal from Entra may not immediately invalidate existing application sessions, personal access tokens or API keys. Revoke those separately when required.

### MCP portal access

The private MCP Portal uses owner-only profiles for Kubernetes and Gitea. Delegated OAuth identifies the operator and Gateway limits requests to approved routes. The Zabbix profile exposes read-only monitoring queries. [Cloudflare MCP Portals](Cloudflare-MCP-Portals)

## Related pages

- [[Microsoft Entra ID]] · [[Kubernetes RBAC]] · [[SOPS and Secrets]] · [[StackRox]]
- [[Cloudflare Tunnel]] · [[WireGuard]].
