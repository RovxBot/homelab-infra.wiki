# StackRox

[Home](Home) / [Identity and access](Identity-and-Access) / **StackRox**

StackRox Central and Scanner V4 run in `cooked-k8s`. Zabbix monitors their operational health. Secured-cluster enrollment is gated and inactive. Pod Security Admission and Kyverno provide Kubernetes admission enforcement.

## How StackRox is configured

| Component | Configuration |
| --- | --- |
| Operator | Flux-managed HelmRelease in `stackrox-operator` |
| Central | Management API and console in `stackrox`, with a PostgreSQL database |
| Scanner V4 | Indexer, matcher and separate database in `stackrox` |
| Persistent data | Longhorn claims for Central's database, its local database backup and the Scanner V4 database |
| Console | `stackrox.cooked.beer` behind Cloudflare Access, with native Microsoft Entra sign-in to Central |
| Monitoring path | Zabbix server reaches Central over verified HTTPS at `stackrox.internal.cooked.beer`, using [private DNS](Private-DNS) and a scoped Cilium ingress rule. |

Scanner V4 indexes software in images and matches it against vulnerability definitions. Definition freshness and integration assessment freshness are separate signals. The [StackRox manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/stackrox) own the Flux stages, Central configuration, certificates, Cilium policies and storage.

## Operational monitoring

The native **Homelab Security - StackRox** template is imported and linked to the `cooked-k8s` host in Zabbix. Protected API polls use a dedicated read-only StackRox credential stored as a Zabbix **Secret text** host macro. [Template generator](https://github.com/RovxBot/homelab-infra/blob/main/scripts/zabbix/build_stackrox_profile.py) · [Native health configuration](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/stackrox.md#native-operational-health-in-zabbix) · [Credential rotation](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/stackrox.md#rotate-the-token)

The template tracks the following signals.

- Central HTTPS availability and database availability.
- Central version and reported license status.
- Scanner V4 vulnerability definition freshness.
- Scanner V4 integration assessment state and freshness.

The scanner assessment signal describes the integration. Cluster-wide vulnerability, posture and runtime coverage depend on secured-cluster enrollment and qualification.

## Secured-cluster enrollment

The active Flux composition includes the StackRox foundation, operator, certificates and Central. The SecuredCluster manifest is staged outside that composition. Sensor, Collector and the StackRox admission controller are inactive. [Active cluster composition](https://github.com/RovxBot/homelab-infra/blob/main/clusters/home/kustomization.yaml) · [Staged SecuredCluster configuration](https://github.com/RovxBot/homelab-infra/blob/main/infra/stackrox/secured-cluster/secured-cluster.yaml)

| Component | Intended responsibility after enrollment |
| --- | --- |
| Sensor | Observe Kubernetes resources and send cluster state, events and policy findings to Central. |
| Collector | Collect node-level runtime and network activity and forward events to Sensor. |
| StackRox admission controller | Evaluate workloads against configured admission policies. Enforcement is disabled in the staged configuration. |

StackRox is intended to be the authority for vulnerability findings and security investigations. Zabbix provides operational health monitoring and is intended to surface a bounded set of actionable security alerts that refer operators back to StackRox for findings. [StackRox architecture](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.8/html/architecture/acs-architecture)

## Check StackRox

1. Open the Central console through Cloudflare Access and sign in with Microsoft Entra.
2. In Zabbix, open **Latest data** for `cooked-k8s` and check Central availability, database status, definition freshness and integration assessment freshness. [Monitoring and alerts](Monitoring-and-Alerts#private-dns-and-security-monitoring)
3. If the console fails, check Cloudflare Access, Entra sign-in and Central readiness. If the API poll fails, check private DNS, the scoped Cilium policy and certificate trust from the Zabbix server. [StackRox runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/stackrox.md)
