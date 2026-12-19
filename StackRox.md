# StackRox

[Home](Home) / [Identity and access](Identity-and-Access) / **StackRox**

StackRox provides the management and image assessment services for `cooked-k8s`. The StackRox operator manages Central and Scanner V4. Pod Security Admission and Kyverno enforce Kubernetes admission policy independently.

## How StackRox is configured

| Component | Configuration |
| --- | --- |
| Operator | Flux-managed HelmRelease in `stackrox-operator` |
| Central | Management API, console and database in `stackrox` |
| Scanner V4 | Indexer, matcher and database in `stackrox` |
| Persistent data | Longhorn claims for Central, its local database backup and the Scanner V4 database |
| Console | Cloudflare Access route with native Microsoft Entra sign-in |
| Monitoring | Zabbix polls the Central API over HTTPS using [private DNS](Private-DNS) and the [Central origin certificate](Certificate-Management#lets-encrypt-certificates) |
| SecuredCluster | Disabled. Sensor, StackRox admission control and Collector are excluded from the active deployment. |

Central provides the console and API. Scanner V4 indexes the software in images and matches it to vulnerability data. The indexer and matcher use a separate database. An available Deployment can still have stale definitions or missing assessments, so check assessment metrics in [Zabbix](Monitoring-and-Alerts#private-dns-and-security-monitoring).

The [StackRox manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/stackrox) define the Flux stages, certificate, policies, workloads and storage.

## Check StackRox

1. From an authorised Kubernetes workstation, check the operator, workloads and claims.

   ```bash
   kubectl -n stackrox-operator get deployment
   kubectl -n stackrox get deployments,pvc
   flux get kustomizations -n flux-system
   ```

2. In Zabbix, check freshness of the Central API, vulnerability definitions and Scanner V4 assessment telemetry.
3. If the console fails, check Cloudflare Access, Entra sign-in and Central readiness. If the Zabbix API check fails, inspect private DNS, the scoped Cilium policy and certificate trust.

For backup and recovery, use the [StackRox runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/stackrox.md).
