# Grimguzzler registration

[Home](Home) / [Application Catalog](Application-Catalog) / [AzerothCore WotLK](AzerothCore-WotLK) / **Grimguzzler Registration**

Grimguzzler Registration is the account-management frontend for the AzerothCore 3.3.5a realm. It supplies the website for account registration and selected in-game account or character services, connecting to AzerothCore's authentication database and internal SOAP interface.

| Property | Current design |
| --- | --- |
| Namespace | `wotlk` |
| Workload | `grimguzzler-registration` Deployment, one replica |
| Public route | `https://grimguzzler.cooked.beer` via Cloudflare Tunnel |
| Realm displayed | Grim Guzzler, WoW 3.3.5a build 12340 |
| Database | Existing `wotlk-mariadb` authentication/character data |
| Administrative operation | Internal WotLK SOAP on TCP `7878` |
| Configuration source | `apps/grimguzzler-registration` |

## Architecture

```mermaid
flowchart TD
    User[Web visitor] --> CF[Cloudflare HTTPS]
    CF --> Reg[Registration frontend]
    Reg -->|Authenticated DB access| DB[(AzerothCore MariaDB)]
    Reg -->|Service-only SOAP| SOAP[WotLK worldserver]
    Reg -->|Invite code| Gate[Registration policy]
```

The frontend runs as a separate Deployment but **does not own separate realm databases**. The `apps-wotlk` workload and `apps-grimguzzler-registration` Flux sources must be considered together when changing schemas, server endpoints or authentication behaviour. Realm accounts and character data remain under the WotLK backup/recovery domain.

## Registration and account security

The manifest enables signup, injects an invitation code from an encrypted Kubernetes Secret, and configures SRP6 account handling for the WotLK client. It also supplies SOAP credentials from `wotlk-soap-auth`. These settings do **not** by themselves establish a complete public registration abuse-prevention audit.

> [!IMPORTANT]
> The manifest currently specifies `CAPTCHA_TYPE: "0"`. Do not claim that CAPTCHA protection is enabled, or that the mere presence of an invite-code environment variable guarantees the upstream frontend enforces it. Verify the registration flow and rate limits before changing exposure.

The SOAP interface stays on an internal Service and has no `hostPort`. Restrict administrative credentials to the site and approved operators; never add a public SOAP tunnel route. Treat database and SOAP credentials as high-impact secrets because they can affect live accounts and characters. Change them through [[SOPS and Secrets]].

### Store and character services

The repository contains a `store-services.php` catalog with predefined character operations such as rename, customisation and faction changes. The frontend is configured with a store token item identifier. Whether a service is appropriate, authorised and balanced is a realm governance decision, not a deployment health criterion.

Changes to catalog commands must be reviewed as privileged game-server operations. Do not add arbitrary SOAP command execution or assume the website can safely perform any command supported by the worldserver.

## Operate

```bash
kubectl -n flux-system get kustomization apps-grimguzzler-registration
kubectl -n wotlk get deployment grimguzzler-registration
kubectl -n wotlk get service grimguzzler-registration
kubectl -n wotlk get deployment wotlk-worldserver
kubectl -n wotlk get pods
```

Check the HTTPS landing page, a deliberately scoped registration test and expected realm access. Ordinary read-only Kubernetes checks cannot prove that account creation, SRP6 password handling or privileged SOAP operations are correct.

### Changes and recovery

1. Review the PHP configuration and store catalog changes against the deployed AzerothCore modules.
2. Confirm database recovery coverage and the impact of any registration/schema operation.
3. Merge the reviewed GitOps and image changes; check the frontend and WotLK worldserver independently.
4. Test authorised account creation and a targeted login, then retire any disposable accounts using approved application administration.

Recover the frontend's configuration from GitOps and its credentials from SOPS. Restore the realm database from a verified recovery point only through the WotLK recovery procedure; a healthy registration page does not prove the character database is intact.

| Symptom | First investigation |
| --- | --- |
| Site unavailable | Cloudflare route, Deployment and Service |
| Registration fails | Invite handling, application validation and DB credentials |
| Account created but cannot log in | Realm authserver and SRP6/expansion compatibility |
| Account service fails | Internal SOAP health, permissions and command catalogue |
| Strange account changes | Credential exposure, application logs and auth database audit |

## Related pages

- [[AzerothCore WotLK]] · [[Cloudflare Tunnel]] · [[SOPS and Secrets]]
- [[Backup and Recovery]] · [[Kubernetes RBAC]]
- [Registration manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/grimguzzler-registration) · [WotLK manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/wotlk)
