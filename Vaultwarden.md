# Vaultwarden

[Home](Home) / [Application Catalog](Application-Catalog) / **Vaultwarden**

Vaultwarden provides a self-hosted, Bitwarden-compatible password vault for `cooked-k8s`. Microsoft Entra ID handles account sign-in through OpenID Connect (OIDC). The client uses the vault’s master password to unlock its encrypted data.

| Property | Current design |
| --- | --- |
| Namespace | `security` |
| Workload | `vaultwarden` Deployment, one replica |
| Persistence | Longhorn PVC `vaultwarden-data`, mounted at `/data` |
| Sign-in | Native single-tenant Entra OIDC |
| Public entry | `https://vault.cooked.beer` through Cloudflare Tunnel |
| Trusted LAN | Service NodePort `32080` |

## Architecture

```mermaid
flowchart LR
    Client[Bitwarden-compatible client] -->|HTTPS| Tunnel[Cloudflare Tunnel]
    Tunnel -->|HTTP to ClusterIP service| Vault[Vaultwarden]
    Vault -->|OIDC sign-in redirect| Entra[Microsoft Entra ID]
    Vault -->|Encrypted vault and account state| PVC[(Longhorn PVC)]
    PVC -.->|Volume backup| B2[Backblaze B2]
```

The application stores vault state on its single persistent volume. The one-replica deployment avoids multiple independent writers to that volume. Flux owns the Deployment and Secret references; the upstream image is versioned and digest-pinned in Git.

## Authentication and encryption

Native OIDC authenticates an existing Vaultwarden account against the dedicated Entra application. Vaultwarden provisions accounts independently and stores the linked issuer and subject for subsequent sign-ins.

Browser extensions and mobile apps connect over the Bitwarden protocol and use the application’s native authentication. Cloudflare Tunnel carries their HTTPS requests to Vaultwarden.

> [!IMPORTANT]
> Entra MFA and Vaultwarden's native second-factor settings are separate controls. An MFA claim from Entra does not automatically satisfy Vaultwarden's own two-factor requirement. Test both before changing account security settings.

The OIDC client credential and application settings are encrypted with SOPS in `secrets/vaultwarden-sso.enc.yaml`; the primary application credentials reside in a separate encrypted Secret. Sensitive `/data/config.json` settings may override environment variables. Avoid dumping this file or decrypted Secrets into logs, tickets or the public wiki.

## Network and access boundaries

Cloudflare Tunnel carries the normal public HTTPS route to the internal Vaultwarden Service. The legacy NodePort remains intentional for trusted-LAN access, not for unsolicited WAN forwarding. Application login still applies on that path.

The `security` namespace uses the Kubernetes admission and workload controls declared in GitOps. Vaultwarden provides application authentication on both access paths. See [[Network Architecture]] and [[Kubernetes RBAC]].

## Data protection and recovery

The Longhorn PVC contains account records, encrypted vault items, attachments and any application-generated state. Longhorn replication protects against some node or disk failures; the off-site recovery mechanism is the Longhorn backup process described in [[Backup and Recovery]].

A complete restore must preserve the database **and** required server-side application material, then verify a real vault unlock and client synchronisation. Do not assume that a Ready pod or a successful Entra sign-in proves vault decryption or data completeness.

Before upgrading Vaultwarden or rotating its identity configuration, verify the latest usable recovery point. Reconcile changes through Git rather than making persistent changes only in the running container.

## Entra configuration

The single-tenant **Vaultwarden OIDC** app registers a Web redirect URI of `https://vault.cooked.beer/identity/connect/oidc-signin`. Its ID token includes the account email. Vaultwarden uses the tenant-specific v2.0 issuer and requests `openid profile offline_access User.Read`. The Entra enterprise application controls user access. Conditional Access governs Entra MFA and sign-in frequency.

| Vaultwarden setting | Value | Behaviour |
| --- | --- | --- |
| `SSO_ENABLED` | `true` | Enables native OIDC |
| `SSO_ONLY` | `true` | Requires Entra for account sign-in |
| `SSO_SIGNUPS_ALLOWED` | `false` | Disables account creation through SSO |
| `SSO_SIGNUPS_MATCH_EMAIL` | `false` | Existing linked accounts use the issuer and subject mapping |
| `SSO_ALLOW_UNKNOWN_EMAIL_VERIFICATION` | `false` | Closes the temporary exception used for account association |

Keep the tenant and application settings in `secrets/vaultwarden-sso.enc.yaml` and apply them through Flux. For initial account association or re-linking, use the [controlled association procedure](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/docs/runbooks/vaultwarden-entra-oidc-sso.md) with a verified backup and a signed-in recovery client.

## Verify sign-in

1. Open the [Vaultwarden web vault](https://vault.cooked.beer). If the web vault provides only the email-first page, use its [direct OIDC entry](https://vault.cooked.beer/#/sso?identifier=VW_DUMMY_IDENTIFIER_FOR_OIDC).
2. Complete Entra sign-in, then unlock the existing vault with its Vaultwarden master password.
3. Verify vault contents and client sync. For OIDC errors, check the issuer, callback, account association and whether `/data/config.json` overrides environment variables. Review logs without exposing tokens or account configuration.

## Recover sign-in

If OIDC is unavailable, a reviewed change to `SSO_ONLY: "false"` in the encrypted Secret restores the password sign-in path. Preserve the existing account, volume and association. Use the controlled association procedure before modifying the `sso_users` mapping.

## Secret rotation

Secret updates alone do not restart containers that consume environment variables. Include a reviewed pod-template rollout change and confirm that the new configuration is running before testing login.

Before the Entra app secret expires, create a replacement secret, update only
`SSO_CLIENT_SECRET` through SOPS, commit, reconcile, and test a fresh SSO
login. Revoke the previous Entra secret only after the new one works.

## Operate

Run these read-only checks with authorised Kubernetes access:

```bash
kubectl -n security get deployment vaultwarden
kubectl -n security get pods,services,pvc
kubectl -n security rollout status deployment/vaultwarden --timeout=5m
flux get kustomizations -A
```

Locate the owning Flux Kustomization in the resulting list. A healthy result includes an available application pod, a Bound data PVC and a usable HTTPS login followed by an actual vault unlock.

| Symptom | First investigation |
| --- | --- |
| OIDC login fails | Entra assignment, client credential expiry and callback configuration |
| Sign-in works but vault remains locked | Master password and client-side decryption; not Kubernetes SSO |
| Authentication unexpectedly ignores environment settings | Persisted `/data/config.json` overrides |
| Mobile/extension client fails | Native API availability and whether a browser-only access proxy was introduced |
| Pod cannot start | PVC attachment, permissions, deployment logs and Flux state |
| Missing vault items after recovery | Restore provenance and account/data consistency; stop further writes |

## Related pages

- [[Identity and Access]] · [[Microsoft Entra ID]] · [[SOPS and Secrets]]
- [[Longhorn]] · [[Backup and Recovery]] · [[Cloudflare Tunnel]]
- [Vaultwarden manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/vaultwarden).
