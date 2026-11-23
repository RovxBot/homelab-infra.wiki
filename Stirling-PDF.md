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

## Authentication and permissions

The Stirling application performs native OIDC authentication against a dedicated Entra enterprise application. Assignment in Entra is not the only authorisation control: corresponding native Stirling accounts and permissions must be reviewed separately.

Automatic application account creation and unauthorised registration are disabled. Application administrator and standard-user rights are not inferred from general tenant membership. Existing sessions and API keys may persist after Entra group removal, so immediate revocation requires reviewing native accounts, sessions and keys as well.

> [!IMPORTANT]
> Do not treat Cloudflare Tunnel or a successful Entra login as proof that a user has the intended document permissions. Stirling's native library and account roles remain responsible for application-level access.

See the [Stirling identity runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/stirling-pdf-entra.md) for verified account provisioning, authentication behaviour and recovery details.

## Document features and limits

The full image includes conversion and OCR tooling. The deployment enables supported document-conversion features and disables the AI engine and optional analytics/telemetry integrations through its reviewed configuration.

Configured upload limits are **95 MB per file** and **100 MB per multipart request**. Complex OCR or Office conversions may also encounter upstream HTTP request-duration and memory limits even when the file is below the size threshold. For large documents, use smaller batches and monitor resource usage.

Application feature availability is subject to the upstream edition and licensing. The presence of a UI control does not guarantee all paid integrations are available in this deployment.

## Storage and recovery

The `stirling-pdf-data` Longhorn PVC persists `/configs`, `/storage`, `/customFiles`, `/pipeline` and `/logs`. The configuration area is as important as the saved documents because it contains application account and signing state.

The deployment uses `Recreate` updates, accepting a brief outage to avoid concurrent writers on the same RWO volume. Restore validation should include native sign-in, a representative document operation and access to any expected stored libraries, not just application readiness.

> [!CAUTION]
> Do not delete the namespace or data claim as an upgrade rollback. Preserve existing documents, account data and signing material; restore into an isolated target before replacing live state.

The off-site volume recovery model is documented in [[Backup and Recovery]].

## Configuration and maintenance

Non-secret settings live in [`apps/stirling-pdf/settings.env`](https://github.com/RovxBot/homelab-infra/blob/main/apps/stirling-pdf/settings.env), while OIDC credentials are stored in an encrypted Kubernetes Secret. Changes to identity, callback routes or persisted application settings need a browser-login test with an authorised account.

The runtime preserves the required document-tool binaries while maintaining a read-only container filesystem where possible. Upstream image changes require verification of LibreOffice and conversion tools as well as the Spring application startup path.

## Operate

```bash
kubectl -n stirling-pdf get deployment,pods,service,pvc
kubectl -n flux-system get kustomization apps-stirling-pdf
kubectl -n stirling-pdf rollout status deployment/stirling-pdf --timeout=15m
```

Check the internal status endpoint and authenticated browser workflow separately. A healthy unauthenticated status response is expected; document APIs should not become accessible without an authorised session.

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
