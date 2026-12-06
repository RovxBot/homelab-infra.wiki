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

The collector omits the intentionally suspended `flux-system/Kustomization/cloudflared-mcp` while its Ready condition is absent. Active Flux resources still require Ready=True. The recent-Job category reports failures independently. The fresh post-merge sample on 6 December 2026 ACDT had healthy Flux collection and four failed Jobs. [Collector change](https://github.com/RovxBot/homelab-infra/pull/2427) · [Sustained recovery](https://github.com/RovxBot/homelab-infra/issues/2183)

> [!IMPORTANT]
> Never close a cluster-health incident from a few successful HTTP requests if node, workload, PVC, Flux, Longhorn or recent-Job evidence remains unhealthy, incomplete or stale.

## Zabbix Kubernetes telemetry

Zabbix uses kube-state-metrics list and watch counters to detect collection failures. Keep `KUBE_FEATURE_WatchListClient=false` on the collector so it performs a separate initial list and emits both counters. After changing its image, verify collector readiness and both counter families. The v2.20.0 rollout reported 14 series for each counter family. [Collector upgrade and validation](https://github.com/RovxBot/homelab-infra/pull/2363)

The Zabbix PostgreSQL ingress candidate permits TCP 5432 from the Zabbix
server and frontend in the Zabbix namespace. The candidate is outside Flux
composition. Before activation, verify history ingestion, frontend database
reads, kubelet liveness, denial from unrelated Pods and a separately scoped
restore path. [Policy candidate and live baseline](https://github.com/RovxBot/homelab-infra/pull/2422) · [Backup and restore qualification](https://github.com/RovxBot/homelab-infra/issues/2346)

The monitoring segmentation candidates cover the Zabbix server, its shared
frontend and dedicated tunnel Pod, kube-state-metrics and Gatus. They render
outside Flux. Before activation, check fresh Zabbix history across API token
rotation, collector health, cold tunnel sign-in and Gatus problem and recovery
delivery. Home Assistant and WotLK node-facing probes require same-node and
remote-node identity checks. Use independent management access and a disposable
restore rehearsal before changing the monitoring boundary. [Merged preparation](https://github.com/RovxBot/homelab-infra/pull/2424) · [Enforcing canary gates](https://github.com/RovxBot/homelab-infra/issues/2350)

## cert-manager monitoring requirements

The `cooked-k8s` Zabbix host has both **Homelab cert-manager controller by HTTP** and **Homelab cert-manager staging certificate by HTTP** linked alongside its existing Kubernetes Cluster state template. The controller template samples kube-state-metrics once a minute with TLS peer and host verification. It checks desired and available replicas and desired and observed generation for the controller, webhook and cainjector. The webhook deficit window is three minutes and the controller and cainjector deficit windows are five minutes. Use the existing cluster template for Pod and restart telemetry and check the Flux HelmRelease and startup hook during installs. Helm normally removes a successful hook.

The staging template polls the Ready ClusterIP metrics Service on port 9402. It tracks Certificate Ready, scheduled renewal and expiry. Expiry is Warning under 30 days and High under 7 days. Five minutes of missing required data raises a separate warning. Check that data has resumed before accepting recovery. These metrics describe Certificate API status. Served-leaf monitoring requires an active HTTPS origin and a private probe that checks trust, SNI, HTTP and leaf expiry.

Generate a native export with `python3 scripts/zabbix/build_cert_manager_profile.py --output /tmp/cert-manager-zabbix.yaml`. Preview the import and use Create new and Update existing with Delete missing clear. Preserve existing associations when linking the templates. Verify all 15 dependent values against Kubernetes and the Certificate status after importing. Use a disposable, scoped fixture for problem and recovery notifications and verify the configured recipient separately when production delivery is enabled.

On 5 December 2026 ACDT, both templates polled successfully and a disposable Zabbix host replayed the live trigger expressions. The scoped webhook accepted 11 problem and 11 recovery messages, including the missing certificate telemetry and both expiry severities. The fixture was removed and live polling was checked again. Production trigger actions are disabled. [Live acceptance](https://github.com/RovxBot/homelab-infra/issues/2389#issuecomment-7427359319)

Gatus checks `internal_cert-manager-webhook` every minute over TCP. Three consecutive failures open a GitHub incident and two consecutive successes resolve it. The pinned Gatus build and GitHub integration opened and resolved a disposable TCP fixture incident on 4 December 2026 ACDT. The live target returned successful one-minute samples on 5 December 2026 ACDT. Run `cmctl check api` to check API admission and webhook trust, and check legacy MCP availability and authentication after a change. [Gatus fixture evidence](https://github.com/RovxBot/homelab-infra/issues/2399)

For a monitoring-only rollback, use a reviewed Git change to remove the Gatus check, unlink the two additive Zabbix templates while preserving the existing associations, and then remove the cert-manager metrics Service through Git. Verify cert-manager admission, Flux and the legacy MCP checks afterward. [Staging implementation](https://github.com/RovxBot/homelab-infra/pull/2398) · [Certificate operation](Cloudflare-Tunnel#kubernetes-mcp-pilot-certificates)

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
