# Monitoring and alerts

[Home](Home) / **Monitoring and Alerts**

Monitoring in `cooked-k8s` combines Gatus availability checks, an in-cluster Kubernetes health collector, external Upptime status and GitHub issues. The goal is actionable, deduplicated incidents with evidence-based recovery, without running a general-purpose Prometheus, Grafana or historical log platform.

| Component | Responsibility |
| --- | --- |
| Gatus | Periodic service checks, failures and GitHub incident alerts |
| `pod-report` | Cluster health, resource status and assessment freshness |
| Issue-sync worker | Enrich selected incidents and verify recovery evidence |
| Upptime | Independent public availability history in `homelab-uptime` |
| Kubernetes Diagnostics MCP | Operator-directed, read-only follow-up investigation |

## How alerts flow

```mermaid
flowchart LR
    App[Applications and control planes] -->|Health endpoints| Gatus
    K8s[Kubernetes API] -->|Read-only status| Report[pod-report]
    Report -->|health.json / kubescape-health.json| Gatus
    Gatus -->|Create / resolve alerts| Issues[GitHub issues]
    API[Kubernetes API] -->|Allowlisted read-only diagnostics| Sync[Incident sync]
    Sync -->|Enrich existing issues| Issues
    External[External endpoints] --> Upptime[Public Upptime status]
```

**Gatus owns incident creation.** The issue-sync CronJob does not independently create service incidents or make arbitrary Kubernetes changes. Upptime observes the outside-in availability boundary and is not a substitute for in-cluster health.

## Health checks and failure states

Checks cover internal application endpoints, authentication boundaries, Gitea backup and repository protection, Flux health, Cloudflare connectivity and Kubescape assessment freshness. Gatus configuration is managed in [`infra/observability/gatus-helmrelease.yaml`](https://github.com/RovxBot/homelab-infra/blob/main/infra/observability/gatus-helmrelease.yaml).

The health publisher distinguishes **healthy**, **unhealthy** and **unknown/failed collection**. An API timeout or malformed response must not become a healthy result. Kubescape assessment health is separate from its component Pod readiness: successful Job dispatch or healthy scanner Pods do not prove fresh, attributed vulnerability evidence.

The cluster-health endpoint is deliberately more conservative than ordinary services: three consecutive failed checks trigger an incident; recovery requires twenty consecutive successful checks at one-minute intervals. The fallback synchroniser also checks the observation time span, gaps and fresh collector evidence. Most other endpoints use the configured default recovery threshold of two successful checks.

> [!IMPORTANT]
> Never close a cluster-health incident from a few successful HTTP requests if node, workload, PVC, Flux, Longhorn or recent-Job evidence remains unhealthy, incomplete or stale.

## Zabbix Kubernetes telemetry

Zabbix uses kube-state-metrics list and watch counters to detect collection failures. Keep `KUBE_FEATURE_WatchListClient=false` on the collector so it performs a separate initial list and emits both counters. After changing its image, verify collector readiness and both counter families. The v2.20.0 rollout reported 14 series for each counter family. [Collector upgrade and validation](https://github.com/RovxBot/homelab-infra/pull/2363)

## cert-manager monitoring requirements

**Pending implementation and verification.** Use existing Zabbix workload, Pod and Job telemetry for cert-manager. Track desired and available Deployments, observed generation, restarts, scheduling and image-pull failures. Page for zero available webhook replicas for three minutes. Alert on a controller or cainjector availability deficit for five minutes or repeated restarts over five minutes. Check Flux HelmRelease health and the startup hook during installs. Helm normally deletes the successful hook. Treat missing or stale telemetry as unknown.

Use Gatus for a one-minute in-cluster TCP check of `cert-manager-webhook.cert-manager.svc.cluster.local:443` with three consecutive failures to open and two successes to recover. Exercise API admission and CA trust with `cmctl check api` during acceptance. Keep legacy MCP availability and authentication as regression signals.

Monitor Certificate Ready, renewal time, and expiration with a 30-day warning and a 7-day critical threshold. Qualify alert failure and recovery before relying on the checks and collect type and status telemetry without reading key material. [Installation review](https://github.com/RovxBot/homelab-infra/pull/2397) · [Live acceptance](https://github.com/RovxBot/homelab-infra/issues/2389#issuecomment-7407707647)

## Incident enrichment

The `gatus-github-issue-sync` CronJob runs every ten minutes in `monitoring`. It adds a managed diagnostic section to **existing**, specifically allowlisted incidents for Gitea, Homepage, Koito and Kubescape assessments. It collects bounded readiness and generation status, aggregate container restarts, selected Pod warning-event categories, relevant Flux conditions and assessment freshness.

The worker uses a dedicated ServiceAccount with selected namespaced GET/LIST rights. It has no Secret reads, raw log access, exec, watch, cluster administration or mutation permissions. Its GitHub output excludes raw Kubernetes messages, credentials, application data and pod names. Unknown evidence remains explicitly unknown rather than a guessed root cause.

The incident body separates observed facts from possible causes and includes investigation guidance and recovery criteria. Human-written issue content is preserved when the managed diagnostic section changes.

## Check monitoring

Run from an authorised workstation:

```bash
kubectl -n monitoring get helmreleases,cronjobs,jobs,pods
kubectl -n homepage get deployment pod-report
kubectl -n monitoring get cronjob gatus-github-issue-sync
flux get kustomizations -A
```

Inspect Gatus's configured endpoint and recent result history when an incident opens or resolves. For a failed enrichment Job, inspect its Job status and bounded logs, then verify the ServiceAccount permissions and whether the target is in the allowlist. Avoid embedding raw diagnostics in public issues.

### Typical investigations

| Symptom | Start with |
| --- | --- |
| HTTP endpoint fails | Service endpoints, readiness and application logs |
| Cluster-health is unhealthy | `pod-report` availability and individual collector categories |
| Assessment health fails | Freshness status, scanner CronJobs and attributed reports |
| Incident never receives context | Issue-sync CronJob, GitHub permission and target allowlist |
| Incident does not close | Gatus history, recovery thresholds and direct collector freshness |
| External status differs from Gatus | Tunnel, DNS and edge routing path |

## Boundaries and recovery

Gatus depends on Kubernetes, so its in-cluster checks cannot provide independent visibility during a complete cluster outage. Upptime complements that gap. Gatus SQLite history is persistent, but monitoring data should not be treated as an archive of all Kubernetes events or logs. Read-only Kubernetes Diagnostics MCP provides live evidence; historical logs can disappear after rotation or Pod deletion.

For recovery failure or short-success flapping, follow the [Gatus recovery runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/gatus-recovery.md) before adjusting thresholds or closing issues manually.

## Related pages

- [[Kubernetes Diagnostics]] · [[Kubescape]] · [[Flux GitOps]] · [[Cluster Architecture]]
- [Gatus monitoring manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/observability).
- [Incident enrichment RBAC](https://github.com/RovxBot/homelab-infra/blob/main/infra/observability/gatus-github-issue-sync-rbac.yaml).
