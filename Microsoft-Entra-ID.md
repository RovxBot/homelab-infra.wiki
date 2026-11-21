
# Microsoft Entra ID

[Home](Home) / [Identity and Access](Identity-and-Access) / **Microsoft Entra ID**

## Overview

Microsoft Entra ID provides centralised identity management and authentication for `cooked-k8s`.

Entra integrates with Kubernetes, self-hosted applications and Cloudflare Access through OpenID Connect and OAuth 2.0.

| Property | Configuration |
| :--- | :--- |
| Identity Provider | Microsoft Entra ID |
| Licence | Entra ID P1 through Microsoft 365 E3 |
| Application Model | Single tenant |
| Authentication | OpenID Connect / OAuth 2.0 |
| Access Management | Application roles and security groups |
| Multifactor Authentication | Entra MFA |
| Access Policies | Conditional Access |

Entra is used for identity services only. The cluster does not depend on Azure Arc, Azure Kubernetes Service or other Azure consumption resources.

## Architecture

```mermaid
flowchart TD
    User[User Identity] --> Entra[Microsoft Entra ID]

    subgraph Identity["Identity Controls"]
        Entra --> CA[Conditional Access and MFA]
        CA --> Assignment[Application Assignment]
    end

    Assignment --> Kubernetes[Kubernetes OIDC]
    Assignment --> Native[Native Application SSO]
    Assignment --> Proxy[OAuth2 Proxy]
    Assignment --> Cloudflare[Cloudflare Access]
    Assignment --> MCP[Kubernetes Diagnostics MCP]

    Kubernetes --> RBAC[Kubernetes RBAC]
    Native --> Permissions[Application Permissions]
    Proxy --> Permissions
    Cloudflare --> Protected[Protected Web Applications]
    MCP --> Diagnostics[Read-only Diagnostics]
```

Each integration maintains its own application identity and authorisation boundary.

## Configuration

### Application Registrations

Application registrations define how services integrate with Entra.

Enterprise applications control user assignments and access to those integrations.

| Integration | Authentication Model |
| :--- | :--- |
| Kubernetes | Public OIDC client |
| Gitea | Native OIDC |
| Vaultwarden | Native OIDC |
| Stirling PDF | Native OIDC |
| OpenBrew | OAuth2 Proxy and application adapter |
| Cloudflare Access | Federated identity provider |
| Kubernetes Diagnostics MCP | Dedicated OAuth integration |

Application-specific credentials and redirect URIs must remain separate.

> [!IMPORTANT]
> Access to one enterprise application must not automatically grant access to another. Use explicit assignments and minimum required permissions.

### Kubernetes OIDC

The Kubernetes API uses the single-tenant `Homelab Kubernetes OIDC` application.

| Property | Configuration |
| :--- | :--- |
| Client Type | Public client |
| Authentication Flow | Browser-based authorisation code |
| Redirect URI | `http://localhost:8000` |
| Client Secret | Not required |
| Local Client | `kubectl-oidc_login` |
| Username Claim | `oid` |
| Group Claim | `roles` |
| Username Prefix | `entra:` |
| Group Prefix | `entra:` |
| Required Tenant Claim | `tid` |

Kubernetes validates tokens against the tenant-specific Entra issuer and configured application audience.

The stable Entra object ID is used as the Kubernetes username instead of a potentially changing email address.

### Application Role Mapping

| Entra Application Role | Kubernetes Group |
| :--- | :--- |
| `homelab.admin` | `entra:homelab.admin` |
| `homelab.operator` | `entra:homelab.operator` |
| `homelab.viewer` | `entra:homelab.viewer` |

The `Homelab-Operators` security group is assigned the administrator role.

> [!WARNING]
> Despite its name, membership of `Homelab-Operators` grants Kubernetes cluster administrator access. Lower-privilege users must receive the appropriate operator or viewer application role instead.

See [[Kubernetes RBAC]] for effective permissions.

### Talos Integration

The Kubernetes API server's OIDC configuration is managed through a machine configuration patch in the private `TalosConfigs` repository.

The patch configures:

- Tenant-specific OIDC issuer.
- Application client ID.
- Username and group claims.
- Identity prefixes.
- Required tenant identity.

Talos API authentication remains certificate-based and is independent of Entra.

Changes to API server authentication require controlled updates to the control-plane nodes.

See [[Talos Linux]].

### Application Authentication

Where supported, applications use native OIDC authentication rather than an external proxy login.

| Application | Authorisation Model |
| :--- | :--- |
| Gitea | Entra application roles and native repository permissions |
| Vaultwarden | Linked identity and existing encrypted vault account |
| Stirling PDF | Assigned Entra group and native application roles |
| OpenBrew | Assigned application role and explicit proxy identity mapping |
| Kubernetes Diagnostics MCP | Assigned user, application role and delegated scope |

Gitea uses `Gitea.Admin` and `Gitea.User` application roles.

Stirling PDF maintains native application roles independently of Entra group membership.

OpenBrew uses the `OpenBrew.User` role with an exact identity allowlist.

Kubernetes Diagnostics MCP requires `Diagnostics.Reader` and the delegated `diagnostics.read` scope.

### OAuth Redirect URIs

Each application uses a dedicated callback endpoint.

| Application | Redirect URI |
| :--- | :--- |
| Kubernetes | `http://localhost:8000` |
| Gitea | `https://git.cooked.beer/user/oauth2/entra/callback` |
| Vaultwarden | `https://vault.cooked.beer/identity/connect/oidc-signin` |
| Stirling PDF | `https://stirling.cooked.beer/login/oauth2/code/entra` |
| OpenBrew | `https://openbrew.cooked.beer/oauth2/callback` |
| Kubernetes Diagnostics MCP | `https://git.cooked.beer/kubernetes/auth/callback` |

Cloudflare Access maintains its own identity provider callback configuration.

> [!IMPORTANT]
> Redirect URIs must match the application's expected callback exactly. Do not introduce wildcard callbacks or disable token validation to resolve authentication failures.

### Conditional Access and MFA

Conditional Access provides policy-based authentication controls for Entra-integrated services.

Policies should be reviewed against:

- Application sensitivity.
- Assigned users and administrative roles.
- MFA requirements.
- Session lifetime and sign-in frequency.
- Client compatibility.
- Emergency identity recovery.

New policies should be evaluated in report-only mode before enforcement where supported.

Maintain a documented emergency-access strategy to prevent accidental tenant lockout.

### Credential Management

Public clients and confidential clients have different credential requirements.

| Client Type | Credential Requirements |
| :--- | :--- |
| Kubernetes OIDC | Client ID and issuer; no client secret |
| Confidential Web Applications | Dedicated client credentials |
| OAuth Proxies | Dedicated credentials and protected session state |

Application client secrets are stored in SOPS-encrypted Kubernetes Secrets where applicable.

> [!CAUTION]
> Never create a client secret for the Kubernetes public OIDC client. Never store plaintext confidential-client secrets, access tokens or refresh tokens in Git.

See [[SOPS and Secrets]].

## Operations

### Kubernetes Authentication

Install the `int128/kubelogin` plugin as `kubectl-oidc_login`.

Use the Entra-authenticated kubeconfig:

```bash
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"

kubectl auth whoami
kubectl get nodes
```

When authentication is required, the plugin opens the browser-based Entra sign-in flow.

Locally cached tokens must remain protected and outside version control.

### Application Onboarding

1. Create a dedicated, single-tenant application registration.
2. Configure the required authentication flow and exact redirect URI.
3. Configure only necessary delegated permissions and claims.
4. Require enterprise application assignment where supported.
5. Assign the intended users or security groups.
6. Store required client credentials through SOPS.
7. Deploy the application configuration through Flux.
8. Test successful authentication, authorisation and unauthorised-user denial.

Application-specific account linking and provisioning requirements must also be validated.

### Client Secret Rotation

For integrations requiring a client secret:

1. Create a replacement credential in Entra.
2. Update the corresponding SOPS-encrypted configuration.
3. Merge the reviewed configuration change.
4. Allow Flux to reconcile and restart the application where required.
5. Test a fresh authentication session.
6. Revoke the previous credential after successful validation.

Maintain a private inventory of application credentials and expiry dates.

Begin rotation at least 30 days before expiry.

### Access Revocation

Removing an enterprise application assignment prevents future authorised sign-ins but does not necessarily invalidate existing sessions.

Depending on the application, revocation may also require:

- Disabling the native application account.
- Revoking API keys and OAuth grants.
- Invalidating application sessions.
- Rotating session-signing material.

### Recovery Access

Independent certificate-based Kubernetes and Talos credentials remain available if Entra authentication fails.

Applications with dedicated recovery accounts, such as Gitea, retain those accounts separately from federated identities.

See [[Disaster Recovery]].

## Troubleshooting

| Symptom | Investigation |
| :--- | :--- |
| User assignment required | Enterprise application membership and roles |
| MFA or sign-in failure | Entra sign-in logs and Conditional Access |
| Redirect URI mismatch | Application callback configuration |
| Invalid client secret | Credential expiry or incorrect deployed value |
| Invalid token audience | Client ID and resource audience |
| Kubernetes HTTP 401 | Issuer, token validity or OIDC configuration |
| Kubernetes HTTP 403 | Application roles and Kubernetes RBAC |
| Application permissions incorrect | Native roles or account mapping |
| Existing session remains active | Application session and token revocation |

Use Entra sign-in logs to identify authentication failures before modifying Kubernetes or application permissions.

---

## Related Documentation

- [[Identity and Access]]
- [[Kubernetes RBAC]]
- [[Talos Linux]]
- [[Cloudflare Tunnel]]
- [[SOPS and Secrets]]
- [[Gitea]]
- [[Kubernetes Diagnostics]]
- [[Disaster Recovery]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Kubernetes RBAC | [entra-oidc-rbac.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/access/entra-oidc-rbac.yaml) |
| Talos OIDC Configuration | Private TalosConfigs repository |
| Application Configuration | [apps](https://github.com/RovxBot/homelab-infra/tree/main/apps) |
| Encrypted Credentials | [secrets](https://github.com/RovxBot/homelab-infra/tree/main/secrets) |
| Identity Administration | [Microsoft Entra Admin Centre](https://entra.microsoft.com/) |
