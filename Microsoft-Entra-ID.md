# Microsoft Entra ID

[Home](Home) / [Identity and Access](Identity-and-Access) / **Microsoft Entra ID**

Microsoft Entra ID is the current OpenID Connect identity provider for normal Kubernetes administration and compatible self-hosted applications. Its application registrations, assignments and MFA/Conditional Access policies are distinct from Kubernetes RBAC and each application's own permission model.

## Integrations

| Integration | Authentication |
| --- | --- |
| Kubernetes | Public OIDC client with `kubectl-oidc_login` |
| Gitea | Native OIDC with application and repository permissions |
| Vaultwarden | Native OIDC; encryption still uses vault credentials |
| Stirling PDF | Native OIDC and application roles |
| OpenBrew | OAuth2 Proxy and explicit identity mapping |
| Kubernetes Diagnostics MCP | Dedicated OAuth client, scoped to diagnostics |
| Cloudflare Access | Federated identity for selected routes |

Other integrations must be evaluated against their native client support. Entra is a replaceable identity dependency, not part of the Talos machine trust model.

## Kubernetes OIDC

The `Homelab Kubernetes OIDC` registration uses an interactive public-client authorisation flow. It does **not** require a client secret. The Kubernetes API validates its tenant-specific issuer, application audience and token claims.

| Property | Design |
| --- | --- |
| Client type | Public client |
| Local redirect | `http://localhost:8000` |
| CLI plugin | `kubectl-oidc_login` |
| Username claim | `oid` (stable object ID) |
| Group claim | `roles` |
| Username/group prefix | `entra:` |

Application roles map to Kubernetes groups `entra:homelab.admin`, `entra:homelab.operator` and `entra:homelab.viewer`. The human group-to-role assignment is maintained in Entra; the resulting group-to-ClusterRole binding is maintained in Kubernetes.

> [!WARNING]
> The existing `Homelab-Operators` Entra group has historically been assigned the administrator application role. Verify the *actual assigned role* instead of inferring privilege from the group name.

See [[Kubernetes RBAC]] for the authoritative permissions matrix.

## Application onboarding

1. Create a dedicated single-tenant application registration.
2. Configure the supported OIDC/OAuth flow and exact callback URI.
3. Limit requested scopes and claims to what the app actually needs.
4. Enable explicit enterprise application assignment where supported.
5. Map Entra identities to application roles and test both allow and deny cases.
6. Encrypt confidential-client credentials with SOPS and deploy through reviewed GitOps.

For public clients, do not add a secret as a workaround for a failed browser login. For confidential applications, use separate credentials, correct callback routing and protected Secrets.

## MFA, Conditional Access and session boundaries

MFA and Conditional Access are configured in the Entra tenant, not guaranteed by the presence of an OIDC client. Validate the relevant policy assignment, supported client types and emergency-access exclusions in the tenant before claiming universal enforcement.

Removing a user assignment usually blocks future authorised sessions but may not revoke existing app sessions, API keys or previously issued tokens. Review application-local revocation during offboarding.

## Credential rotation

For an application using a client secret, create the replacement first, update the encrypted configuration, reconcile, verify a new login, then retire the old credential. Keep expiry and application ownership in a private operational inventory. The public wiki does not list tenant IDs, object IDs or private key values.

## Check Kubernetes login

```bash
# Select the locally protected Entra kubeconfig.
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"
kubectl auth whoami
kubectl auth can-i --list
```

HTTP 401 generally points toward authentication or token validation; HTTP 403 points toward authorisation. Check application assignments, issuer/audience claims and RBAC separately rather than broadening roles to hide login errors.

## Related pages

- [[Identity and Access]] · [[Kubernetes RBAC]] · [[SOPS and Secrets]]
- [Kubernetes Entra RBAC manifest](https://github.com/RovxBot/homelab-infra/blob/main/infra/access/entra-oidc-rbac.yaml).
