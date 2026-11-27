# Kubescape

[Home](Home) / [Identity and Access](Identity-and-Access) / **Kubescape**

Kubescape assesses selected Kubernetes workloads for security posture and image vulnerabilities and hosts a tightly bounded runtime-detection canary. It complements, rather than replaces, PSA and Kyverno admission policy. Assessment health and evidence freshness feed Gatus; the platform does not automatically remediate findings.

## Pending application retirement

[PR #2330](https://github.com/RovxBot/homelab-infra/pull/2330) removes only the retired OpenBrew namespace and identities from active scanner/runtime scope, admission contracts, receiver inventory/projection and publisher expectations. The candidate retains 47 posture workloads, 11 CVE workloads and 13 runtime publisher workloads. All other workload coverage, freshness gates, node scope, privileges and shared receiver state are preserved; historical incidents remain private evidence rather than being deleted as resolved vulnerabilities.

The [retirement issue](https://github.com/RovxBot/homelab-infra/issues/2299) owns the exact inventories and reviewed post-merge sequence. A current-scope refresh and successful assessment/publisher evidence are required after Flux rollout; local tests are not unattended production acceptance. Do not delete the protected namespace before its cross-owner receiver Role/RoleBinding have been pruned. Rollout and cleanup remain pending.

## Recovery checkpoint — 27 November 2026

Recovery is ready for a focused restoration PR; assessment acceptance remains pending. The maintainer reports that private assessment history was exported and verified. Raw history and cache evidence remain private.

- **Observed recovery:** the [acknowledgement evidence](https://github.com/RovxBot/homelab-infra/issues/2135#issuecomment-7210247431) records the completed recovery Job at 15:28:02 ACDT, independently confirmed at 15:28:32. The receipt acknowledges the abandoned posture process, confirms the old scanner is absent and names the archived intent. Its scan outcome remains unknown; archive contents were not independently inspected. All five assessment schedules were suspended, no Jobs were active, scanner/engine were Ready and all 27 Flux Kustomizations were Ready at `4cdc90c1521721ecad66c8f94d25a12f3aec7e21`.
- **Observed database qualification:** the [maintainer's read-only cache audit](https://github.com/RovxBot/homelab-infra/issues/2135#issuecomment-7210273405) passed at 15:30:17 ACDT with `integrity=verified`, `canAssess=true`, `databaseState=databaseFreshness=fresh` and age `142.669938` hours. The database was schema `v6.1.10`, built `2026-11-21T06:20:06Z`. With the historical Memos report absent, assessment state was `unknown`, `assessmentTrustworthy=false`, reason `assessment_unavailable`. These results qualify the database at that checkpoint; they do not prove a new assessment. Raw evidence was retained by the maintainer and was not independently accessed by the reviewer.

[Restoration PR #2333](https://github.com/RovxBot/homelab-infra/pull/2333), candidate commit [`12f28e7c`](https://github.com/RovxBot/homelab-infra/commit/12f28e7c1a73fc55a7e2413747abab05dca45964), resumes only the three custom vulnerability, posture and inventory-refresh CronJobs and removes the temporary hold comment. Both chart-native schedules stay suspended. Scanner images, database pins, assessment limits, workload scopes and integrity, freshness, resource, identity and scheduling gates remain unchanged. Local validation passed 136 focused tests, the recurring validator, Kustomize render and exact mounted client bundle check. Independent review and merge are pending; the schedules have not been restored by this documentation update.

The proposed client adds `--database-only` to `check` and `evaluate`. This mode skips historical report lookup/evaluation, labels output `qualificationMode=database-only` and never asserts `assessmentTrustworthy=true` or a successful assessment timestamp. Its exit codes are `0` only after every database gate passes within the existing fresh/grace age bounds, `2` for an expired database, `3` for unknown/missing evidence and `4` for failed gates. Ordinary assessment mode still returns `3` when the report is absent. `scan-memos` rejects `--database-only` and retains required report archival, current complete assessment, workload and SBOM checks.

With the reviewed candidate client, use a private work directory for a new `python3 scripts/kubescape_db.py check --database-only --audit-cache --work-dir <private-directory>` qualification when needed. Recheck audit age/engine identity and database freshness before restoration if the checkpoint is no longer sufficient; a required database refresh needs a separate reviewed change. Do not reuse old qualification as current production evidence.

Remaining acceptance gates, owned by independent ChatGPT review and production acceptance:

1. Verify the reviewed commit has merged and Flux has reconciled the intended schedule state.
2. Complete a successful inventory refresh and verify exactly **11 complete CVE projection entries**, with **no OpenBrew entry**.
3. Complete a fresh posture assessment covering **47 workloads** and verify current qualified vulnerability coverage for the retained cohort.
4. Verify successful incident publication and healthy cluster/security controls, including Flux, scanner/engine, PSA and Kyverno.

Keep [#2135](https://github.com/RovxBot/homelab-infra/issues/2135) and [#2299](https://github.com/RovxBot/homelab-infra/issues/2299) open until their remaining gates pass. Local regression tests and a database-only exit `0` do not satisfy these production gates.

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
