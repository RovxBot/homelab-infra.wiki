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

For the exact migration and association procedure, use the [Vaultwarden OIDC runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/vaultwarden-entra-oidc-sso.md). It includes staged enablement, account verification and rollback gates.

## Network and access boundaries

Cloudflare Tunnel carries the normal public HTTPS route to the internal Vaultwarden Service. The legacy NodePort remains intentional for trusted-LAN access, not for unsolicited WAN forwarding. Application login still applies on that path.

The `security` namespace uses the Kubernetes admission and workload controls declared in GitOps. Cilium's `policyEnforcementMode: never` remains intentional; the presence of a NetworkPolicy cannot be treated as enforced traffic isolation. See [[Network Architecture]] and [[Kubernetes RBAC]].

## Data protection and recovery

The Longhorn PVC contains account records, encrypted vault items, attachments and any application-generated state. Longhorn replication protects against some node or disk failures; the off-site recovery mechanism is the Longhorn backup process described in [[Backup and Recovery]].

A complete restore must preserve the database **and** required server-side application material, then verify a real vault unlock and client synchronisation. Do not assume that a Ready pod or a successful Entra sign-in proves vault decryption or data completeness.

Before upgrading Vaultwarden or rotating its identity configuration, verify the latest usable recovery point. Reconcile changes through Git rather than making persistent changes only in the running container.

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
