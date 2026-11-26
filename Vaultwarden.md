# Vaultwarden

[Home](Home) / [Application Catalog](Application-Catalog) / **Vaultwarden**

Vaultwarden provides a self-hosted, Bitwarden-compatible password vault for `cooked-k8s`. It uses native Microsoft Entra ID OpenID Connect (OIDC) for account sign-in while preserving Vaultwarden's own encryption model. Entra authentication **does not decrypt a vault** or replace its master password.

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

Native OIDC authenticates an existing Vaultwarden account against the dedicated Entra application. The initial account association uses the matching identity and is deliberately separated from the steady-state `SSO_ONLY` configuration. New-account signup through SSO is not the normal provisioning path.

The account's master password remains necessary to derive the key that decrypts existing vault data. Password-manager browser extensions and mobile applications rely on the application's supported Bitwarden protocol, so a generic browser-only Cloudflare Access gate is **not** used in front of Vaultwarden.

> [!IMPORTANT]
> Entra MFA and Vaultwarden's native second-factor settings are separate controls. An MFA claim from Entra does not automatically satisfy Vaultwarden's own two-factor requirement. Test both before changing account security settings.

The OIDC client credential and application settings are encrypted with SOPS in `secrets/vaultwarden-sso.enc.yaml`; the primary application credentials reside in a separate encrypted Secret. Sensitive `/data/config.json` settings may override environment variables. Avoid dumping this file or decrypted Secrets into logs, tickets or the public wiki.

## Network and access boundaries

Cloudflare Tunnel carries the normal public HTTPS route to the internal Vaultwarden Service. The legacy NodePort remains intentional for trusted-LAN access, not for unsolicited WAN forwarding. Application login still applies on that path.

The `security` namespace uses the Kubernetes admission and workload controls declared in GitOps. Cilium's `policyEnforcementMode: never` remains intentional; the presence of a NetworkPolicy cannot be treated as enforced traffic isolation. See [[Network Architecture]] and [[Kubernetes RBAC]].

## Data protection and recovery

The Longhorn PVC contains account records, encrypted vault items, attachments and any application-generated state. Longhorn replication protects against some node or disk failures; the off-site recovery mechanism is the Longhorn backup process described in [[Backup and Recovery]].

A complete restore must preserve the database **and** required server-side application material, then verify a real vault unlock and client synchronisation. Do not assume that a Ready pod or a successful Entra sign-in proves vault decryption or data completeness.

Before upgrading Vaultwarden or rotating its identity configuration, verify the latest usable recovery point. Reconcile changes through Git rather than making persistent changes only in the running container.

## Important limitations

- Entra handles the sign-in challenge and any Conditional Access/MFA policy.
- The current Vaultwarden master password remains necessary to decrypt the
  existing vault. It is a cryptographic key and is not replaced by an Entra
  password or MFA factor.
- Vaultwarden's own two-factor login is a separate second factor. Current
  Vaultwarden does not treat an Entra MFA claim as satisfying that factor. Do
  not remove it until native SSO and the Entra Conditional Access policy have
  been tested end-to-end.
- Native SSO requires Vaultwarden `1.36.0` or newer. Read the current
  digest-pinned image from the Deployment; the migration originally used `1.37.3`.

## Controlled account association

The following numbered stages preserve the original migration procedure for a deliberately reviewed initial association or recovery. They are not routine upgrade steps or approval to reopen email matching on an already linked account. Keep the final association flags closed during normal operation and verify the existing account before any re-link.

### 1. Create the Entra application

In **Entra ID > App registrations**, register **Vaultwarden OIDC** with these
settings:

- **Supported account types:** Accounts in this organizational directory only
  (single tenant).
- **Platform:** Web.
- **Redirect URI:**
  `https://vault.cooked.beer/identity/connect/oidc-signin`
- **Client secret:** create a dedicated secret and record its expiry in the
  password-manager item for this application. Use the *secret value*, not its
  ID.
- **Token configuration:** add the optional `email` claim to the **ID token**.
  Confirm its value is exactly `sam@cooked.beer`.
- **API permissions:** retain/add delegated Microsoft Graph `User.Read`.
  Admin consent is not required for the normal delegated permission in a
  single-user tenant, unless the tenant's consent policy requires it.

Record only these values for the Kubernetes secret:

- Directory (tenant) ID
- Application (client) ID
- Client secret *value*

`preferred_username` is emitted with the `profile` scope and supplies the
Vaultwarden display name. Entra normally does not emit `email_verified`; the
first sign-in therefore needs the short, controlled association window in the
next section.

### 2. Stage the account association

The OIDC settings belong in the dedicated encrypted
`secrets/vaultwarden-sso.enc.yaml` Secret. Do not add them to the existing
Vaultwarden Secret, and do not create a plaintext Secret. Create or update it
through the approved SOPS workflow with access to its age identity. Keep the
initial association configuration exactly as shown:

```yaml
SSO_ENABLED: "true"
SSO_ONLY: "false"
SSO_SIGNUPS_ALLOWED: "false"
SSO_SIGNUPS_MATCH_EMAIL: "true"
SSO_ALLOW_UNKNOWN_EMAIL_VERIFICATION: "true"
SSO_AUTHORITY: "https://login.microsoftonline.com/<DIRECTORY_TENANT_ID>/v2.0"
SSO_SCOPES: "openid profile offline_access User.Read"
SSO_CLIENT_ID: "<APPLICATION_CLIENT_ID>"
SSO_CLIENT_SECRET: "<CLIENT_SECRET_VALUE>"
```

`SSO_ONLY` stays false during this test, preserving the normal password-login
path as a rollback route. SSO-created accounts are disabled; the only allowed
association is the already existing account with the exact matching email.
`SSO_ALLOW_UNKNOWN_EMAIL_VERIFICATION` is needed only because Entra does not
usually provide the `email_verified` claim. It is safe to remove after the
association is complete.

#### Persisted admin configuration

Vaultwarden's admin panel can save settings in `/data/config.json`; values in
that file override environment variables. After the first rollout, inspect the
startup logs. If they report that any SSO environment variables are overridden,
back up the in-volume `config.json` and remove only these persisted keys:

```
sso_enabled
sso_only
sso_signups_match_email
sso_allow_unknown_email_verification
sso_scopes
sso_pkce
```

Do not copy `config.json` out of the volume or print it: it can include the
admin token and other sensitive configuration. Restart Vaultwarden afterward
and confirm that the startup log no longer lists SSO variables as overridden.

Open a focused PR with the encrypted change; after review and merge, let Flux reconcile it. Check the deployment and
recent server logs without exposing secret values:

```bash
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"
kubectl -n security rollout status deployment/vaultwarden --timeout=5m
kubectl -n security logs deployment/vaultwarden --since=10m
```

### 3. Verify before enforcing SSO

Use the public Vaultwarden URL, not a NodePort URL. Some current Vaultwarden
web-vault builds keep the normal email-first page and do not display an SSO
button even when SSO is enabled. Start the OIDC flow directly instead:

```
https://vault.cooked.beer/#/sso?identifier=VW_DUMMY_IDENTIFIER_FOR_OIDC
```

`VW_DUMMY_IDENTIFIER_FOR_OIDC` is the fixed client-side identifier required by
Vaultwarden's OIDC flow; it is not an Entra tenant, application, or secret.
Complete the Entra sign-in and MFA prompt, then enter the existing Vaultwarden
master password to unlock the encrypted vault.

Verify all of the following before continuing:

- The displayed account and vault contents are the existing `sam@cooked.beer`
  account; do not continue if a new empty account is shown.
- The Entra sign-in required the intended Conditional Access/MFA controls.
- A browser extension, desktop client, and mobile client can complete their
  respective browser redirect and sync. Keep the existing signed-in client as
  a recovery device until every client is confirmed.
- Vaultwarden logs show a successful login and no OIDC discovery, redirect,
  token, or email-association error.

If the existing account is not linked, stop. Do not create another Vaultwarden
account or change its email. First confirm the Entra ID-token `email` claim is
exactly `sam@cooked.beer`.

### 4. Enforce Entra sign-in and MFA

After a successful association, update the same encrypted SSO Secret again:

```yaml
SSO_ONLY: "true"
SSO_SIGNUPS_MATCH_EMAIL: "false"
SSO_ALLOW_UNKNOWN_EMAIL_VERIFICATION: "false"
```

This disables email-and-master-password login, prevents any later email-based
association, and closes the temporary unknown-email-verification window. The
already linked account continues to use its issuer/subject mapping.

In **Entra ID > Protection > Conditional Access**, create a policy targeting
the **Vaultwarden OIDC** enterprise application and the intended user(s). Start
it in report-only mode, inspect the sign-in logs, then require MFA and enable
the policy. Exclude a documented Entra emergency-access account from every
Conditional Access policy; keep its credentials in a separately protected
location. Do not apply a broad tenant-wide policy as part of this rollout.

Use a sign-in frequency appropriate to the password-manager risk and verify it
with a desktop and mobile client. Conditional Access becomes the source of
Entra MFA prompts; Vaultwarden's own two-factor setting remains independent.

## Rollback

If Entra, OIDC discovery, or a client redirect fails, set `SSO_ONLY: "false"`
in the encrypted Secret through a reviewed PR and verify the resulting Vaultwarden rollout. Preserve the existing account and storage. The
account, encrypted vault data, and SSO association are not deleted by this
rollback.

Do not delete the Entra app registration or run database cleanup while
investigating an issue. Deleting the `sso_users` association is a recovery
operation and should be done only after a verified backup and a deliberate
decision to re-link the identity.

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

## Procedure provenance

Consolidated from [vaultwarden-entra-oidc-sso](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/docs/runbooks/vaultwarden-entra-oidc-sso.md) under [documentation cleanup PR](https://github.com/RovxBot/homelab-infra/pull/2314). These immutable sources preserve the original observations and rollback context; this documentation edit performs no deployment or new runtime qualification.

## Related pages

- [[Identity and Access]] · [[Microsoft Entra ID]] · [[SOPS and Secrets]]
- [[Longhorn]] · [[Backup and Recovery]] · [[Cloudflare Tunnel]]
- [Vaultwarden manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/vaultwarden).
