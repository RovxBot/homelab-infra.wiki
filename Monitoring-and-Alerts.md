# Monitoring and alerts

[Home](Home) / **Monitoring and Alerts**

Monitoring in `cooked-k8s` combines Gatus availability checks, the in-cluster Kubernetes health collector, native Zabbix telemetry, external Upptime status and GitHub issues. The goal is actionable, deduplicated incidents with evidence-based recovery, without running a general-purpose Prometheus, Grafana or historical log platform.

| Component | Responsibility |
| --- | --- |
| Gatus | Periodic service checks, failures and GitHub incident alerts |
| `pod-report` | Cluster health and resource status |
| Zabbix | Kubernetes, host, certificate, DNS and security telemetry |
| Issue-sync worker | Enrich selected incidents and verify recovery evidence |
| Upptime | Independent public availability history in `homelab-uptime` |
| Diagnostics MCP | Operator-directed Kubernetes and Zabbix investigation |

## How alerts flow

```mermaid
flowchart LR
    App[Applications and control planes] -->|Health endpoints| Gatus
    K8s[Kubernetes API] -->|Read-only status| Report[pod-report]
    Report -->|health.json| Gatus
    Gatus -->|Create / resolve alerts| Issues[GitHub issues]
    API[Kubernetes API] -->|Allowlisted read-only diagnostics| Sync[Incident sync]
    Sync -->|Enrich existing issues| Issues
    Telemetry[Kubernetes, DNS and security telemetry] --> Zabbix
    External[External endpoints] --> Upptime[Public Upptime status]
```

**Gatus owns incident creation.** The issue-sync CronJob does not independently create service incidents or make arbitrary Kubernetes changes. Upptime observes the outside-in availability boundary and is not a substitute for in-cluster health.

## Health checks and failure states

Checks cover internal application endpoints, authentication boundaries, Gitea backup and repository protection, Flux health, Cloudflare connectivity and private DNS. Gatus configuration is managed in [`infra/observability/gatus-helmrelease.yaml`](https://github.com/RovxBot/homelab-infra/blob/main/infra/observability/gatus-helmrelease.yaml).

The health publisher distinguishes **healthy**, **unhealthy** and **unknown/failed collection**. An API timeout or malformed response must not become a healthy result. Use the security profiles to check assessment freshness independently of workload readiness.

The cluster-health endpoint is deliberately more conservative than ordinary services: three consecutive failed checks trigger an incident; recovery requires twenty consecutive successful checks at one-minute intervals. The fallback synchroniser also checks the observation time span, gaps and fresh collector evidence. Most other endpoints use the configured default recovery threshold of two successful checks.

The dedicated `cloudflared-mcp` Kustomization is active. The collector requires Ready=True for active Flux resources, and reports recent Job failures independently. [Sustained recovery](https://github.com/RovxBot/homelab-infra/issues/2183)

> [!IMPORTANT]
> Never close a cluster-health incident from a few successful HTTP requests if node, workload, PVC, Flux, Longhorn or recent-Job evidence remains unhealthy, incomplete or stale.

## Zabbix

Zabbix runs its server, frontend, PostgreSQL, kube-state-metrics and read-only MCP adapter in the `zabbix` namespace. The browser console uses Cloudflare Access. The MCP adapter uses the private connector. [Cloudflare MCP Portals](Cloudflare-MCP-Portals)

The server stores collected values, trigger state and templates in PostgreSQL. It gets Kubernetes object state from kube-state-metrics, using TLS peer and hostname verification. The collector uses `KUBE_FEATURE_WatchListClient=false` to emit separate list and watch counters. EndpointSlice metrics let the server discover the private resolver's ready backends. The Zabbix server opts in to the shared resolver for its own lookups. [Private DNS consumer settings](Private-DNS#consumer-configuration)

## Private DNS and security monitoring

| Signal | Where to check | What it establishes |
| --- | --- | --- |
| Private DNS function | Gatus DNS checks for the Kubernetes API Service, Central alias and reserved NXDOMAIN | Answers from the literal resolver endpoint, independently of Gatus's ordinary DNS |
| Resolver coverage | Zabbix **Homelab Platform - Private DNS** | Resolver availability, ready endpoint coverage, per-replica metrics and forwarding signals |
| Policy assurance | Zabbix Kyverno profile | Active policy inventory, job freshness and exceptions due for review |
| StackRox operational health | Zabbix **Homelab Security - StackRox** | Central availability and Scanner V4 freshness. [Monitored signals](StackRox#operational-monitoring) |

Use the [in-cluster Gatus dashboard](http://gatus.monitoring.svc.cluster.local) for functional DNS results and [Zabbix](https://zabbix.cooked.beer/) for fresh telemetry on `cooked-k8s`. Compare results and timestamps to distinguish a collection error from a DNS failure. [Private DNS monitoring](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/private-dns.md#monitoring-and-recovery) · [Kyverno monitoring](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/zabbix-kyverno-security.md)

## cert-manager monitoring requirements

The `cooked-k8s` Zabbix host has both **Homelab cert-manager controller by HTTP** and **Homelab cert-manager staging certificate by HTTP** linked alongside its existing Kubernetes Cluster state template. The controller template samples kube-state-metrics once a minute with TLS peer and host verification. It checks desired and available replicas and desired and observed generation for the controller, webhook and cainjector. The webhook deficit window is three minutes and the controller and cainjector deficit windows are five minutes. Use the existing cluster template for Pod and restart telemetry and check the Flux HelmRelease and startup hook during installs. Helm normally removes a successful hook.

The staging template polls the Ready ClusterIP metrics Service on port 9402. It tracks Certificate Ready, scheduled renewal and expiry. Expiry is Warning under 30 days and High under 7 days. Five minutes of missing required data raises a separate warning. Check that data has resumed before accepting recovery. These metrics describe Certificate API status. Served-leaf monitoring requires an active HTTPS origin and a private probe that checks trust, SNI, HTTP and leaf expiry.

Generate a native export with `python3 scripts/zabbix/build_cert_manager_profile.py --output /tmp/cert-manager-zabbix.yaml`. Preview the import and use Create new and Update existing with Delete missing clear. Preserve existing associations when linking the templates. Verify all 15 dependent values against Kubernetes and the Certificate status after importing. Use a disposable, scoped fixture for problem and recovery notifications and verify the configured recipient separately when production delivery is enabled.

Gatus checks `internal_cert-manager-webhook` every minute over TCP. Three consecutive failures open a GitHub incident and two consecutive successes resolve it. For API admission and webhook trust, run `cmctl check api` and inspect the HelmRelease and webhook EndpointSlice.

When removing certificate monitoring, unlink the two templates while preserving existing associations, remove the Gatus check and then remove the metrics Service if it has no remaining consumers. Verify certificate issuance, admission and MCP authentication. [Certificate management](Certificate-Management)

## Incident enrichment

The `gatus-github-issue-sync` CronJob runs every ten minutes in `monitoring`. It adds a managed diagnostic section to **existing**, specifically allowlisted incidents for Gitea, Homepage and Koito. It collects bounded readiness and generation status, aggregate container restarts, selected Pod warning-event categories and relevant Flux conditions.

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

- [[Kubernetes Diagnostics]] · [[StackRox]] · [[Flux GitOps]] · [[Cluster Architecture]]
- [Gatus monitoring manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/observability).
- [Incident enrichment RBAC](https://github.com/RovxBot/homelab-infra/blob/main/infra/observability/gatus-github-issue-sync-rbac.yaml).
