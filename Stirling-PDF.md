# Stirling PDF

[Home](Home) / [Application Catalog](Application-Catalog) / **Stirling PDF**

Stirling PDF provides document conversion, editing, OCR, compression and related PDF processing in `cooked-k8s`. It uses the full application image with native Entra OIDC login, persistent application storage and a local processing environment. It is not a public anonymous PDF conversion endpoint.

| Property | Current design |
| --- | --- |
| Namespace | `stirling-pdf` |
| Deployment | `stirling-pdf`, one replica |
| Application image | Digest-pinned full (`fat`) image |
| Authentication | Native Entra OIDC, restricted assigned users |
| Persistent storage | Longhorn PVC `stirling-pdf-data` |
| Public route | `https://stirling.cooked.beer` via Cloudflare Tunnel |

## Architecture

```mermaid
flowchart LR
    User[Assigned browser user] -->|HTTPS| Tunnel[Cloudflare Tunnel]
    Tunnel -->|HTTP| App[Stirling PDF]
    App -->|OIDC sign-in| Entra[Microsoft Entra ID]
    App -->|Accounts, library and configuration| Data[(Longhorn PVC)]
    App -->|Temporary processing| Scratch[Ephemeral workspace]
    Data -.->|Volume backup| B2[Backblaze B2]
```

The single Deployment mounts persistent application directories for configuration, stored documents, processing settings and logs. Runtime-only temporary files and application home paths use separate writable volumes. The application image remains digest-pinned in GitOps.

## Accounts and access

Only `sam@cooked.beer` and `rachael@cooked.beer` are assigned access. Sam is
the native Stirling administrator and workspace owner; Rachael is a standard
user. Both have Editor and Processor access. Two users fit within Stirling's free five-user allowance. Native login
provides individual accounts and private document libraries. Paid features
remain subject to upstream licensing.

Entra's single-tenant enterprise application requires user assignment. Its
assigned security group has explicit membership, rather than a rule admitting
every cooked.beer account. Removing a member prevents future Entra sign-ins;
also disable their native Stirling account to revoke application access and
review any API keys. Existing sessions are not necessarily terminated by an
Entra membership change alone. Existing tenant sign-in policies govern MFA.

| Identity setting | Value |
| --- | --- |
| Entra app | `Stirling PDF OIDC` |
| Access group | `Stirling PDF Users` |
| Redirect URI (Web) | `https://stirling.cooked.beer/login/oauth2/code/entra` |
| Username claim | `email` |
| Requested scopes | `openid profile email` |

The application requires native OAuth2 login for document routes. Stirling reads
the `email` claim from Entra UserInfo. Password sign-in is disabled. Native
Stirling API keys authenticate API requests directly and should be treated
as account credentials. Scanner and signature links retain upstream access
semantics; avoid distributing document links beyond their intended recipients.

Automatic registration is disabled (`SECURITY_OAUTH2_AUTOCREATEUSER=false`,
`SECURITY_OAUTH2_BLOCKREGISTRATION=true`). Both native SSO accounts are
provisioned. To add a future user, create their SSO account in Stirling and
add them to the assigned Entra group, checking the five-user allowance first.
Set roles in Stirling; Entra membership alone does not grant administrator
privileges.

## PDF tools and limits

The qualified full image supplies LibreOffice, Tesseract/OCRmyPDF,
Calibre, WeasyPrint, Ghostscript, QPDF, and ImageMagick. Core PDF editing,
merging, splitting, redaction, compression, signatures, OCR, and supported
Office, image, HTML, and ebook conversions run on the homelab. AI is disabled
by request; document chat needs a model endpoint or provider credentials.

Files are capped at 95 MB and multipart requests at 100 MB. Cloudflare's
request-duration limits can interrupt long OCR or conversion requests; use
smaller batches. PDF-to-CBR requires the separately licensed `rar` executable,
which the official image does not ship. Paid integrations and enterprise
controls need the corresponding Stirling licence. The generated cooked.beer
server signing certificate is self-signed, not publicly trusted.

Analytics and optional telemetry integrations are disabled. Maintain deployment settings through [`apps/stirling-pdf/settings.env`](https://github.com/RovxBot/homelab-infra/blob/main/apps/stirling-pdf/settings.env) in Git.
Environment variables override settings saved by administrators in the UI.

## Storage and health

One 20 GiB Longhorn PVC persists `/configs`, `/storage`, `/customFiles`,
`/pipeline`, and `/logs`. Retain `/configs` alongside documents: it holds the
database, account records, and signing keys. Namespace and PVC pruning is
disabled to retain data during rollback. Never delete the namespace as a
rollback procedure. The weekly Longhorn system archive includes volume data through
`volumeBackupPolicy: always`.

The single replica uses Recreate for its RWO volume, so rollouts briefly
interrupt service. The application runs without root or capabilities, with
a read-only container filesystem and the required LibreOffice Landlock
sandbox. Temporary processing files occupy a bounded ephemeral volume.

```bash
kubectl -n flux-system get kustomization apps-stirling-pdf
kubectl -n stirling-pdf get pods,pvc,endpointslices
kubectl -n stirling-pdf rollout status deployment/stirling-pdf --timeout=15m
kubectl -n stirling-pdf logs deployment/stirling-pdf -c stirling-pdf --since=10m
```

Gatus expects public `/api/v1/info/status` to return 200 and unauthenticated
`/api/v1/auth/me` to return 401. Kubernetes probes use the same status endpoint
over loopback. No document-processing API is exempted from authentication.

Restore into an isolated target and validate native sign-in, stored libraries and a representative document operation before replacing live state; see [[Backup and Recovery]].

## Rollout, account recovery, and rollback

Render Kustomize, check schemas and Secret references, run the Kyverno baseline
gate and server-side dry run, then merge a focused PR after CI passes. Flux
reconciles `main`. The full image's first pull can take several minutes.
Cloudflare routes `stirling.cooked.beer` to the Stirling Service on port 80;
only the authenticated native application is exposed on container port 8080.

For ownership recovery, temporarily set `STIRLING_ORG_OWNER_BREAK_GLASS` to the exact username of an existing intended owner and apply a reviewed restart. Verify ownership in the admin UI, then remove the setting and restart through GitOps. Normal operation uses the native Entra-backed owner account.

After a rollout, verify fresh Entra sign-in, native role assignment, authenticated document processing and rejection of unauthenticated document requests.

For failures, revert the affected Git change while retaining the namespace,
PVC, encrypted Secret, and identity resources. Never disable authentication
to work around an OIDC problem. A schema-changing upgrade may require the
matching database snapshot as well as an image rollback.

## Secret rotation

`secrets/stirling-pdf-oidc.enc.yaml` supplies `SECURITY_OAUTH2_CLIENTID` and
`SECURITY_OAUTH2_CLIENTSECRET` to the native application. Create a replacement
Entra app secret before expiry, update its SOPS ciphertext, and roll out a
pod-template change through Git. Updating a Secret alone does not restart
containers. Verify fresh SSO before revoking the previous credential. Never
print decrypted credentials or commit plaintext secrets.

## Upstream references

- [Docker features and persistent paths](https://docs.stirlingpdf.com/Server/Install/Docker/)
- [Native OAuth2/OIDC configuration](https://docs.stirlingpdf.com/Server/Security/OAuth-SSO/)
- [Sign-in and security](https://docs.stirlingpdf.com/Server/Security/Sign-in-and-Security/)
- [Plans and licences](https://docs.stirlingpdf.com/Server/Licensing/Plans-and-Licences/)
- [Entra application user assignments](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal)

## Troubleshoot

| Symptom | First investigation |
| --- | --- |
| OIDC login fails | Entra assignment, callback and credential expiry |
| Login works but documents inaccessible | Native Stirling role and account provisioning |
| Large conversion times out | File size, memory and edge request duration |
| OCR/conversion errors | Full-image tools, processing scratch space and workload logs |
| Libraries disappear after restart | Persistent `/configs` and `/storage` mounts |
| Upgrade breaks existing data | Application migration notes and backup/restore proof |

## Related pages

- [[Application Catalog]] · [[Microsoft Entra ID]] · [[Identity and Access]]
- [[SOPS and Secrets]] · [[Longhorn]] · [[Backup and Recovery]]
- [Stirling PDF manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/stirling-pdf).
