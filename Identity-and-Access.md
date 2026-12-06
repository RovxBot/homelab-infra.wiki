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
| Kubescape | Posture and vulnerability assessment; scoped runtime canary |

Security assessment does not replace preventive enforcement. Kubescape reports findings and coverage; it does not automatically change workloads or act as a second admission-policy authority.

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

PSA and Kyverno restrict admitted workloads, while Kubescape assesses selected running workloads and configuration. Gatus monitors assessment health and freshness; human-reviewed Git changes and Flux reconcile fixes.

- Preventive policy decisions are independent of image scanning.
- A completed assessment may contain failed controls or known CVEs.
- Runtime detection currently uses a deliberately limited single-worker canary.
- Full-cluster scan coverage and automatic remediation are not claimed.

See [[Kubescape]] for scope and acceptance evidence.

## Review access

An access review should cover Entra application assignments, effective Kubernetes bindings, application-native roles, API tokens, ServiceAccount permissions and whether emergency credentials remain usable.

A removal from Entra may not immediately invalidate existing application sessions, personal access tokens or API keys. Revoke those separately when required.

### MCP portal access

Reuse the existing three Entra groups, cumulative Access policies and dedicated pilot app. The first private Kubernetes connection uses the existing Diagnostics portal with owner-only upstream assignment and per-user OAuth. Before expanding access, qualify group overlap, downgrade and revocation, then check selection, direct calls and native Toolbox and Code Mode against the approved upstream tool catalog. [Pilot identity and qualification](https://github.com/RovxBot/homelab-infra/pull/2438)

## Related pages

- [[Microsoft Entra ID]] · [[Kubernetes RBAC]] · [[SOPS and Secrets]] · [[Kubescape]]
- [[Cloudflare Tunnel]] · [[WireGuard]].
