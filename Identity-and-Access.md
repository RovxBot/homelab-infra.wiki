
# Identity and Access

[Home](Home) / **Identity and Access**

## Overview

Identity and access management within `cooked-k8s` is centred around Microsoft Entra ID, role-based access control, application-native authentication and independent recovery credentials.

The security model separates user identity, application authorisation, infrastructure administration and workload permissions.

| Component | Responsibility |
| :--- | :--- |
| Microsoft Entra ID | Central identity provider |
| OpenID Connect | Federated user authentication |
| OAuth 2.0 | Delegated application access |
| Kubernetes RBAC | Cluster authorisation |
| Cloudflare Access | Identity-based external access |
| SOPS / age | Secrets management |
| Pod Security Admission | Workload security boundaries |
| Kyverno | Policy-based governance |

## Architecture

```mermaid
flowchart TD
    User[User]
    Entra[Microsoft Entra ID]

    User --> Entra

    Entra --> OIDC[Kubernetes OIDC]
    Entra --> SSO[Application SSO]
    Entra --> Access[Cloudflare Access]
    Entra --> Proxy[OAuth2 Proxy]

    OIDC --> RBAC[Kubernetes RBAC]
    RBAC --> API[Kubernetes API]

    SSO --> Apps[Application Permissions]
    Proxy --> Apps
    Access --> Protected[Protected Applications]

    Recovery[Independent Recovery Credentials]
    Recovery --> API
    Recovery --> Talos[Talos API]
    Recovery --> Local[Application Recovery Accounts]
```

> [!IMPORTANT]
> Authentication establishes identity. Authorisation determines what that identity is permitted to access. A successful Entra sign-in does not automatically grant administrative permissions.

## Configuration

### Identity Provider

Microsoft Entra ID provides centralised authentication for Kubernetes administration and compatible applications.

The design uses:

- Single-tenant application registrations.
- Explicit enterprise application assignments.
- Application roles and security groups.
- Multifactor authentication.
- Conditional Access policies.

Entra is used as an identity service. Azure Arc and Azure-hosted Kubernetes management services are not required.

See [[Microsoft Entra ID]].

### Kubernetes Access

Normal Kubernetes administration uses Entra OIDC authentication.

| Role | Responsibility |
| :--- | :--- |
| `homelab.admin` | Full cluster administration |
| `homelab.operator` | Diagnostics and selected interactive pod operations |
| `homelab.viewer` | Read-only access to approved resources |

> [!NOTE]
> Kubernetes authenticates Entra users using their stable object ID (`oid`). Entra application roles are presented to Kubernetes as groups with the `entra:` prefix.

Kubernetes RBAC determines the permissions associated with each role.

> [!WARNING]
> Operator access includes pod execution, attachment and port-forwarding. Although direct Secret API access is excluded, these permissions can expose sensitive application data indirectly.

See [[Kubernetes RBAC]].

### Application Authentication

Applications use the authentication model appropriate to their architecture and client requirements.

| Application | Authentication |
| :--- | :--- |
| Gitea | Native Entra OIDC |
| Vaultwarden | Native Entra OIDC and vault credentials |
| Stirling PDF | Native Entra OIDC |
| OpenBrew | Entra through OAuth2 Proxy and an application adapter |
| Homepage | Cloudflare Access |
| Protected media management tools | Cloudflare Access |
| Immich | Application authentication |
| Jellyfin | Application authentication |

Application permissions remain separate from Entra authentication.

> [!NOTE]
> Vaultwarden SSO authenticates the user but does not replace the master password required to decrypt an existing vault.

### External Access

Cloudflare Access protects selected administrative web applications.

Applications requiring native clients, API connectivity or their own OAuth flows use compatible application-level authentication instead.

Trusted LAN and WireGuard access paths may bypass Cloudflare Access and must retain appropriate security boundaries.

See [[Cloudflare Tunnel]] and [[Network Architecture]].

### Delegated Application Access

Hosted MCP integrations use independent OAuth authentication and authorisation boundaries.

| Integration | Authentication | Permissions |
| :--- | :--- | :--- |
| Gitea MCP | Gitea OAuth | Signed-in user's repository permissions and permitted tools |
| Kubernetes Diagnostics MCP | Entra OAuth | Restricted, read-only cluster diagnostics |

The Kubernetes Diagnostics MCP ServiceAccount is more restrictive than the human viewer role. It does not permit ConfigMap reads, resource watching or interactive container operations.

See [[Kubernetes RBAC]] for the permission boundaries.

The Kubernetes Diagnostics MCP service uses a dedicated Kubernetes ServiceAccount and does not inherit the administrator's Kubernetes privileges.

See [[Gitea]] and [[Kubernetes Diagnostics]].

### Workload Security

Workloads operate under separate Kubernetes identities and security controls.

| Control | Responsibility |
| :--- | :--- |
| ServiceAccounts | Workload identity |
| RBAC | Kubernetes API permissions |
| Pod Security Admission | Namespace-level workload restrictions |
| Kyverno | Admission policies and governance |
| CI Validation | Pre-deployment configuration checks |
| SOPS / age | Encryption of repository-stored secrets |

> [!IMPORTANT]
> Cilium NetworkPolicy enforcement is currently disabled. Existing NetworkPolicy resources document intended traffic boundaries but do not provide active network isolation.

See [[Kyverno]], [[SOPS and Secrets]] and [[Cilium]].

### Independent Recovery Access

Recovery access must remain available when Entra, public DNS or Cloudflare is unavailable.

| System | Recovery Method |
| :--- | :--- |
| Kubernetes | Offline certificate-based administrative kubeconfig |
| Talos | Trusted Talos client certificates |
| Gitea | Independent local recovery administrator |
| OCI VPS | Dedicated WireGuard peer and SSH key |

Recovery credentials are maintained in protected storage outside the public repository.

> [!CAUTION]
> Do not remove independent recovery access when enabling SSO. Identity-provider availability must not become a prerequisite for infrastructure recovery.

See [[Disaster Recovery]].

## Operations

### Access Management

When granting a user access:

1. Identify the required application or infrastructure role.
2. Assign the minimum necessary Entra permissions.
3. Configure application-level authorisation where required.
4. Verify successful authentication and permitted actions.
5. Confirm access to unauthorised resources is denied.

When removing access, review both Entra assignments and application-level permissions.

Existing sessions, API keys and access tokens may remain valid after removing an Entra assignment. Revoke them separately where necessary.

### Kubernetes Identity Validation

```bash
# Use the normal Entra-authenticated configuration
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"

# Confirm the authenticated identity
kubectl auth whoami

# Inspect effective permissions
kubectl auth can-i --list

# Check specific permissions
kubectl auth can-i get pods --all-namespaces
kubectl auth can-i get secrets --all-namespaces
kubectl auth can-i create pods/exec --all-namespaces
```

Run these checks using the identity being evaluated.

### Access Reviews

Periodic access reviews should include:

- Entra enterprise application assignments.
- Administrative and operator privileges.
- Application-native accounts and API keys.
- OAuth client credentials and expiry dates.
- Kubernetes ServiceAccount permissions.
- Independent recovery credential validity.


### Security Assessment and Runtime Detection

The security platform separates preventive controls from detection and assessment.

| Component | Responsibility |
| :--- | :--- |
| Pod Security Admission | Namespace-level workload restrictions |
| Kyverno | Admission validation and policy governance |
| Kubescape | Security posture and vulnerability assessments |
| Grype | Vulnerability database used for image matching |
| Runtime Node Agent | Scoped runtime detection canary |
| Gatus | Assessment freshness and failure monitoring |

Kubescape uses scheduled, resource-gated assessments with persisted results and explicit freshness requirements.

The image assessment workflow operates on a curated workload cohort rather than claiming complete cluster-wide vulnerability coverage.

The runtime agent is restricted to a single approved Talos worker. This is a canary, not a full-cluster runtime deployment.

> [!IMPORTANT]
> A successful assessment means the scanner completed and produced trustworthy evidence. It does not mean that no vulnerabilities or policy violations were detected.

Detection findings require review and human-approved remediation. The assessment platform does not automatically modify affected workloads.

See [[Kubernetes RBAC]] and [[Kubescape]].

## Troubleshooting

| Symptom | Investigation |
| :--- | :--- |
| Entra sign-in denied | User assignment, MFA or Conditional Access |
| Kubernetes HTTP 401 | OIDC authentication or token validity |
| Kubernetes HTTP 403 | RBAC authorisation |
| Application login succeeds but access is denied | Application roles or account provisioning |
| OAuth callback fails | Redirect URI, client configuration or proxy routing |
| Native application client cannot connect | Authentication compatibility or Cloudflare Access |
| Identity provider unavailable | Independent recovery access |

Diagnose authentication and authorisation separately before changing access policies.

---

## Related Documentation

- [[Microsoft Entra ID]]
- [[Kubernetes RBAC]]
- [[SOPS and Secrets]]
- [[Kyverno]]
- [[Cloudflare Tunnel]]
- [[Kubernetes Diagnostics]]
- [[Disaster Recovery]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Kubernetes RBAC | [infra/access](https://github.com/RovxBot/homelab-infra/tree/main/infra/access) |
| Application Configuration | [apps](https://github.com/RovxBot/homelab-infra/tree/main/apps) |
| Tunnel Routing | [infra/cloudflared](https://github.com/RovxBot/homelab-infra/tree/main/infra/cloudflared) |
| Kyverno Policies | [infra/kyverno-policies](https://github.com/RovxBot/homelab-infra/tree/main/infra/kyverno-policies) |
| Encrypted Secrets | [secrets](https://github.com/RovxBot/homelab-infra/tree/main/secrets) |
