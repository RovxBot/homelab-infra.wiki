# Invoice Ninja

[Home](Home) / [Application Catalog](Application-Catalog) / **Invoice Ninja**

Invoice Ninja provides self-hosted invoice and client record management. The deployment uses a PHP application behind an internal Nginx frontend, MySQL for primary records, and Redis for temporary application state.

| Property | Current design |
| --- | --- |
| Namespace | `invoiceninja` |
| Application | `invoiceninja/invoiceninja:5.13.56`, digest pinned |
| Frontend | Unprivileged Nginx serving HTTP through the ClusterIP Service |
| Primary database | MySQL 9.7 |
| Cache / temporary state | Redis 8.10, nonpersistent |
| Longhorn claims | `invoiceninja-data`, `invoiceninja-mysql`, 10 GiB each |
| Public route | `https://invoice.cooked.beer` through Cloudflare Tunnel |

## Architecture

```mermaid
flowchart LR
    Client[Browser] --> CF[Cloudflare Tunnel]
    CF --> N[Nginx]
    N --> PHP[Invoice Ninja PHP-FPM]
    PHP --> DB[(MySQL Longhorn PVC)]
    PHP --> Cache[Redis temporary cache]
    PHP --> State[(Application storage PVC)]
```

The application and Nginx run as containers within one Deployment. Nginx forwards application requests to PHP-FPM, while the separate MySQL Deployment owns the database volume. Redis is configured without periodic RDB saves or append-only persistence and uses ephemeral `emptyDir` storage; it must **not** be considered an independent recovery source.

## Data and security

| Data | Storage and recovery requirement |
| --- | --- |
| Invoices, clients and financial metadata | MySQL on `invoiceninja-mysql` |
| Uploaded files and application attachments | `invoiceninja-data` |
| Application identity, encryption and DB credentials | SOPS-encrypted `invoiceninja-env` Secret |
| Cache/temporary queue state | Redis ephemeral; may be lost on restart |

Treat exported PDFs, attachments, invoice numbers and client information as sensitive business records. Do not expose transaction details or plaintext environment variables in public GitHub issues. The Cloudflare route establishes HTTPS transport; the application remains responsible for sign-in and role enforcement. The current manifest does not establish a dedicated Entra OIDC integration—do not describe one without an explicit implementation.

Kubernetes NetworkPolicies currently document proposed MySQL/Redis ingress but are **not enforced** by Cilium (`policyEnforcementMode: never`). Database and application authentication remain necessary irrespective of network location.

## Backup and recovery

A usable Invoice Ninja recovery requires **both** the database and application storage, plus the required application encryption key and configuration. Longhorn's replicated PVCs and scheduled off-site backups protect the underlying volumes, but database/filesystem recovery points must be checked for consistency.

Before an upgrade, verify that the latest remote volume backups are completed and recoverable. Restore a copy into new volumes for testing; do not place a fresh, empty MySQL PVC under a previous application volume or overwrite a live database. Validate record counts, an existing invoice, client information and an associated file before reopening a recovered instance.

## Operate

```bash
kubectl -n flux-system get kustomization apps-invoiceninja
kubectl -n invoiceninja get deployment,pods,services,pvc
kubectl -n invoiceninja rollout status deployment/invoiceninja --timeout=10m
kubectl -n invoiceninja get events --sort-by=.lastTimestamp
kubectl -n invoiceninja logs deployment/invoiceninja -c invoiceninja --since=15m
```

A healthy HTTP probe does not validate financial records or external integrations. After a release, confirm login, invoice retrieval and expected attachment access without modifying production accounting data merely for a test.

| Symptom | First investigation |
| --- | --- |
| HTTP 502/504 | Nginx–PHP-FPM connectivity and application status |
| Unexpected database errors | MySQL health, credentials and migration compatibility |
| Attachments missing | `invoiceninja-data` mount and file provenance |
| Sessions/cache reset | Redis restart; distinguish expected cache loss from primary data loss |
| Login failure | Application credentials, session settings and public URL |
| Pod Pending | Longhorn claims, scheduling and resource requests |

## Related pages

- [[SOPS and Secrets]] · [[Longhorn]] · [[Backup and Recovery]] · [[Cloudflare Tunnel]]
- [[Monitoring and Alerts]] · [Invoice Ninja manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/invoiceninja)
