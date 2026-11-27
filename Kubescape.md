# Kubescape

[Home](Home) / [Identity and Access](Identity-and-Access) / **Kubescape**

Kubescape assesses selected Kubernetes workloads for security posture and image vulnerabilities and hosts a tightly bounded runtime-detection canary. It complements, rather than replaces, PSA and Kyverno admission policy. Assessment health and evidence freshness feed Gatus; the platform does not automatically remediate findings.

## Pending application retirement

[PR #2330](https://github.com/RovxBot/homelab-infra/pull/2330) removes only the retired OpenBrew namespace and identities from active scanner/runtime scope, admission contracts, receiver inventory/projection and publisher expectations. The candidate retains 47 posture workloads, 11 CVE workloads and 13 runtime publisher workloads. All other workload coverage, freshness gates, node scope, privileges and shared receiver state are preserved; historical incidents remain private evidence rather than being deleted as resolved vulnerabilities.

The [retirement issue](https://github.com/RovxBot/homelab-infra/issues/2299) owns the exact inventories and reviewed post-merge sequence. A current-scope refresh and successful assessment/publisher evidence are required after Flux rollout; local tests are not unattended production acceptance. Do not delete the protected namespace before its cross-owner receiver Role/RoleBinding have been pruned. Rollout and cleanup remain pending.

## What is deployed

| Capability | Current design |
| --- | --- |
| Installation | Flux HelmRelease, `kubescape` namespace |
| Operator chart | `kubescape-operator` 1.42.0 |
| Posture assessment | NSA framework, scheduled daily |
| Image matching | Kubevuln with verified Grype database mirror |
| Vulnerability scope | Curated, rotating public-application image cohort |
| Runtime detection | Single-worker `metal6` node-agent canary |
| Incident visibility | Gatus freshness, health and GitHub issues |

The deployment includes scanner, operator, storage, Kubevuln and database mirror components. Longhorn-backed storage holds database/report state. Chart-native scanning schedules remain disabled; custom guarded CronJobs own the assessment cadence.

## Assessment flow

```mermaid
flowchart LR
    Cron[Guarded CronJobs] --> Preflight[Capacity / freshness gates]
    Preflight --> Engine[Kubescape / Kubevuln]
    DB[Verified Grype database] --> Engine
    Engine --> Evidence[Persisted reports + status]
    Evidence --> Gatus[Gatus freshness monitoring]
    Gatus --> Issues[GitHub incidents]
```

The vulnerability and posture runners are serialized with shared storage and scanner-resource gates. They require a current pinned image, usable database evidence and enough capacity before submitting work. New or uncertain submissions are not blindly retried.

## Scheduled scope and freshness

| Assessment | Scheduled UTC | Initial scope |
| --- | --- | --- |
| Vulnerability | 19:13 daily | Six configured public-app image identities; at most four attempted per run |
| NSA posture | 20:13 daily | Memos namespace plus shared RBAC observations |

The six selected image identities cover Memos, Homepage, Homepage assets, Koito, Koito Last.fm bridge and Gitea MCP. Being configured is **not** the same as having a fresh successful report for the currently running digest.

Fresh image-assessment evidence is bounded to 72 hours. The database has a separate freshness lifecycle (fresh through seven days, limited grace through fourteen, then blocked). Readiness or an unchanged local database does not establish that CVE intelligence is current.

### Acceptance boundary

The first unattended vulnerability batch on 22 November 2026 produced three successful attributed image reports and then failed on a fourth target's idle-CPU preflight. The scheduled NSA posture assessment completed for its qualified Memos scope. [PR #2201](https://github.com/RovxBot/homelab-infra/pull/2201) merged the CPU-settling and failure-reporting correction on 23 November.

> [!IMPORTANT]
> Do not claim that the corrected daily cycle, all six current digests, critical/system namespaces or full-cluster runtime monitoring have been accepted without new production evidence. A healthy scanner Pod is not proof of coverage.

Historical evidence and the remaining acceptance gates are recorded in the [scheduled checkpoint](https://github.com/RovxBot/homelab-infra/blob/main/infra/kubescape/recurring/scheduled-acceptance.json).

## Runtime canary

A single node-agent is bound to worker `metal6` and a reviewed immutable image and eBPF privilege boundary. A dedicated admission policy restricts its node placement, security context and permitted environment. This is a supervised canary, not a cluster-wide DaemonSet rollout.

Runtime findings and image assessments are detection signals. Human-reviewed changes through Git and Flux remain the remediation path; the agent does not terminate or isolate arbitrary workloads.

## Resource and security boundaries

Assessments are admitted only when configured filesystem and disk headroom, image/database consistency and recent metrics satisfy the gates. The shared scanning database is not automatically rebuilt by ordinary image updates. Scanner, database mirror, policy content and node-agent are managed through separate verified release processes rather than unrestricted Renovate changes.

The assessment ServiceAccount can read selected inventory and update its own status resource. It cannot modify application workloads, read arbitrary Secrets or bypass Kubernetes API authorisation.

## Check operation

```bash
kubectl -n kubescape get deployment,daemonset,cronjob,job
kubectl -n kubescape get pods
flux get helmreleases -A
kubectl -n homepage get deployment pod-report
```

Inspect the completed Job, exact assessment timestamps and **named persisted summaries**. List-level summary counters can omit detailed controls; retrieve the named object before concluding that a control passed. Failed, unknown, stale, excluded and unsupported states must remain distinct.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| Ready Pods but stale assessment | CronJob outcome and evidence timestamp |
| Vulnerability batch fails | Preflight reason, scanner CPU settling and shared lock |
| No new CVE result | Database freshness, running digest and report attribution |
| Runtime agent missing | `metal6` placement and admission boundary |
| Gatus reports assessment failure | Actual vulnerability/posture status, not cached success |
| Reports cannot persist | Longhorn PVC and database/report filesystem capacity |

## Related pages

- [[Identity and Access]] · [[Kubernetes RBAC]] · [[Longhorn]] · [[Renovate]]
- [Kubescape implementation and maintained notes](https://github.com/RovxBot/homelab-infra/tree/main/infra/kubescape).
- [Security lifecycle issue](https://github.com/RovxBot/homelab-infra/issues/2135).
