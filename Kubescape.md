# Kubescape

[Home](Home) / [Identity and Access](Identity-and-Access) / **Kubescape**

Kubescape assesses selected Kubernetes workloads for security posture and image vulnerabilities and hosts a tightly bounded runtime-detection canary. It complements, rather than replaces, PSA and Kyverno admission policy. Assessment health and evidence freshness feed Gatus; the platform does not automatically remediate findings.

## Configured application retirement

[PR #2330](https://github.com/RovxBot/homelab-infra/pull/2330) removes only the retired OpenBrew namespace and identities from active scanner/runtime scope, admission contracts, receiver inventory/projection and publisher expectations. The configured scope retains 47 posture workloads, 11 CVE workloads and 13 runtime publisher workloads. All other workload coverage, freshness gates, node scope, privileges and shared receiver state are preserved; historical incidents remain private evidence rather than being deleted as resolved vulnerabilities.

The [retirement issue](https://github.com/RovxBot/homelab-infra/issues/2299) owns the exact inventories and reviewed post-merge sequence. A current-scope refresh and successful assessment/publisher evidence remain required; local tests are not unattended production acceptance. Permanent OpenBrew deletion remains gated on those checks and verification that its cross-owner receiver Role/RoleBinding have been pruned.

## Acceptance investigation — 28 November 2026

The [production checkpoint on main `b2cbbb5e`](https://github.com/RovxBot/homelab-infra/issues/2135#issuecomment-7230741999) has two distinct failures. [Draft correction PR #2338](https://github.com/RovxBot/homelab-infra/pull/2338), commit [`f2301430`](https://github.com/RovxBot/homelab-infra/commit/f2301430919d7c24f099a0e702b6a87fc6b3fcf7), is pending independent review and CI; it is not deployed acceptance.

- **Posture:** run `posture-20261128000953-74cdae`, scan `d021a4a5-47b4-4916-ba87-c6956ea84493`, was rejected specifically by `scanCoverage.failedGVRPulls`. Its four entries are three cloud-provider `ClusterDescribe` inputs affecting C-0066/C-0067/C-0068, and host `KubeletInfo` affecting C-0069/C-0070. The pinned [v4.0.20 collector](https://github.com/kubescape/kubescape/blob/ec65d3184f6bab7d1ad6e5db9d970d452316d253/core/pkg/resourcehandler/k8sresources.go) records unavailable cloud-provider metadata and intentionally disabled host collection in this field. These entries do not identify failed Kubernetes API LIST/discovery operations. The [coverage builder](https://github.com/kubescape/kubescape/blob/ec65d3184f6bab7d1ad6e5db9d970d452316d253/core/cautils/scancoverage.go) reports 24/26 evaluated controls, two not evaluated controls and three silent external-input failures; its 83.30769 coverage score is not a workload-completeness verdict. No other collection-blocking coverage field was populated. Later inventory/persistence qualification was not reached. Host/cloud coverage remains unavailable, and the collection gate is unchanged; any unsupported-control qualification contract needs separate review.
- **Terminal receipt:** private read-only inspection under the assessment lock verified `posture-qualification.json` records `scanOutcome=completed`, `qualificationState=failed` and `reason=posture_collection_incomplete`, finished at 10:42:56 ACDT. Its exact intent matches the retained intent/terminal receipt, its result hash matches the compressed scanner response, and `inflight.json` is absent. This establishes terminal failure handling and fence release, not successful posture qualification.
- **Publisher:** retained-state offline replay reproduced a local `observe_cve_recovery` assertion after issue synchronization. Historical baseline rows were counted against the smaller current enrollment after retirement. The proposed correction counts only enrolled keys while preserving retired history and issue mappings, and exposes fixed operation phase codes without exception text. Replay then completed without remote writes. Private finding payloads and issue identities remain private.

Local validation passed 47 publisher tests, 95 recurring tests, the recurring validator and both affected Kustomize renders. Temporary diagnostic readers were removed. No scan submission/restart, manual fence clear or private issue write was performed. Next gates are independent review/CI, a reviewed posture coverage contract, and post-merge Flux/publisher acceptance. Keep #2135 and #2299 open; permanent application cleanup remains gated.

## Recovery checkpoint — 28 November 2026

The retained posture request has been recovered; successful production assessment acceptance remains pending. The [verified recovery evidence](https://github.com/RovxBot/homelab-infra/issues/2135#issuecomment-7230261214) and [database requalification](https://github.com/RovxBot/homelab-infra/issues/2135#issuecomment-7230275916) supersede the 27 November restoration checkpoint. Raw history, cache evidence and vulnerability findings remain private.

- **Verified request recovery:** at 10:05:14 ACDT, holder `assessment-recover-terminal-posture-0a454406` completed with acknowledgement action `terminal_request_acknowledged`, exact original scan `0a454406-e77a-4570-86a1-b692cae5c84a` and run `posture-20261127051425-031172`. Its receipt records `scanOutcome=completed`, **`qualificationState=failed`**, reason **`posture_report_stale`**. The preserved recovery fence and all four operator-reported hashes matched the reviewed preview. Independent MCP observation at 10:05:37 confirmed the holder Complete/Succeeded, no active Jobs, all five schedules suspended, original scanner/engine Ready with zero restarts and all 27 Flux Kustomizations Ready at `dc7f6b9741589379937d7efe48138ccfba5453db`. Operator receipts and live Job completion establish request recovery; raw private archive and exec stdout were not directly accessible to MCP.
- **Verified database qualification:** the 10:06:26 ACDT operator database-only check passed with `state=healthy`, `qualificationMode=database-only`, `integrity=verified`, `databaseState=databaseFreshness=fresh`, `canAssess=true`, `assessmentTrustworthy=false`, `lastSuccessfulAssessmentTime=null` and no reasons. The pinned database was built `2026-11-21T06:20:06Z`, age `161.272258` hours, loaded schema `v6.1.10`, with unchanged archive/SQLite checksums. MCP confirmed `grype-cache-audit-20261127233600` succeeded at 10:06:22, all schedules remained suspended, no Jobs were active and the original scanner/engine remained Ready with zero restarts. This qualifies the database at that checkpoint; it does not establish assessment success or independently prove request recovery.

The fresh-database boundary is **28 November 2026 at 16:50:06 ACDT**. Cache audit evidence has a separate **15-minute validity window** and is tied to the engine identity. Independent review must recheck both before restoration; if the audit has expired or the engine changes, requalify with `python3 scripts/kubescape_db.py check --database-only --audit-cache --work-dir <private-directory>` while quiesced. Do not infer that an unexpired database makes an old cache audit valid. A database refresh, if required, needs a separate reviewed change.

[Restoration PR #2335](https://github.com/RovxBot/homelab-infra/pull/2335), commit [`1120f36c`](https://github.com/RovxBot/homelab-infra/commit/1120f36ca5377799bddda1e322d573703fae0ff9), merged as main `b2cbbb5e`. It changes only the three custom vulnerability, posture and inventory-refresh suspensions to `false` and removes the temporary recovery hold comment. Both chart-native schedules stay suspended in Git. Lifecycle qualification, terminal recovery safeguards, resources, scopes, image/database pins and completion markers remain unchanged. Local validation passed 162 focused tests, the recurring validator, Kustomize render and a complete 57-resource before/after comparison proving exactly three `/spec/suspend` changes. The later investigation above supersedes the pending-merge checkpoint; successful production assessment acceptance remains pending.

The client supports `--database-only` on `check` and `evaluate`. This mode skips historical report lookup/evaluation, labels output `qualificationMode=database-only` and never asserts `assessmentTrustworthy=true` or a successful assessment timestamp. Its exit codes are `0` only after every database gate passes within the existing fresh/grace age bounds, `2` for an expired database, `3` for unknown/missing evidence and `4` for failed gates. Ordinary assessment mode still returns `3` when the report is absent. `scan-memos` rejects `--database-only` and retains required report archival, current complete assessment, workload and SBOM checks.

Remaining acceptance gates, owned by independent ChatGPT review and production acceptance:

1. Verify Flux reconciliation of only the three custom schedule flags; the chart-native pair must remain suspended. Recheck scanner/engine identity and qualify cache audit/database evidence before any separately authorized assessment.
2. Complete a successful inventory refresh and verify exactly **11 complete CVE projection entries**, with **no OpenBrew entry**.
3. Complete a fresh posture assessment covering **47 workloads**, inspect explicit lifecycle exclusions and verify current qualified vulnerability coverage for the retained cohort.
4. Independently review the publisher correction above, then verify its Flux rollout, successful incident publication and healthy cluster/security controls, including scanner/engine, PSA and Kyverno. Offline replay does not satisfy production acceptance.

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

| Assessment | Scheduled UTC | Configured scope |
| --- | --- | --- |
| Vulnerability | 01:13, 10:13, 13:13, 19:13 daily | 10 configured image identities with at most four attempts per run |
| NSA posture | 20:13 daily | 43 configured workloads plus shared RBAC observations |
| Inventory refresh | Every hour at :07 and :37 | Current inventory and named status writes; no scanner submission |

At the historical checkpoint above, all five assessment schedules were suspended. At `07d96801`, Flux reconciled the three custom schedules with the updated scope and the receiver became Ready at the reviewed image digest. The configured image cohort covers Memos, Homepage, Homepage assets, Koito, Gitea MCP, Gatus, Stirling PDF, WotLK MariaDB, kube-proxy and Cloudflared. The bridge is outside both configured assessment scopes. Assess current coverage and publication after the next scheduled refresh. [Configured cohort](https://github.com/RovxBot/homelab-infra/blob/main/infra/kubescape/recurring/config.json) · [Bridge retirement](https://github.com/RovxBot/homelab-infra/pull/2400)

Fresh image-assessment evidence is bounded to 72 hours. The database has a separate freshness lifecycle (fresh through seven days, limited grace through fourteen, then blocked). Readiness or an unchanged local database does not establish that CVE intelligence is current.

### Lifecycle qualification and terminal recovery contract

The deployed [PR #2334](https://github.com/RovxBot/homelab-infra/pull/2334) contract qualifies exact scan results and current persisted summaries independently from scanner completion. Required workload identities and applicable shared RBAC vectors must be present, and persisted report timestamps must be current. Persistence polling is bounded and never resubmits the scan.

An old summary may be explicitly excluded only with named source and current reference proof: an exact 404 establishes `verified_absent`; a retained namespace/resource can be `retained_out_of_scope` only when empty of current intent and outside the active and scan-referenced scope. Scaled-zero Deployments and suspended CronJobs still declare current intent; owned zero-replica ReplicaSets and terminal Jobs/Pods are historical, while surviving nonterminal Pods protect their references. Changed RBAC vectors can be `verified_superseded_binding` only against the named current binding; all applicable current vectors remain required in the exact scan. Inventory, binding, summary and source rereads must agree; API errors, unknown kinds or identity changes fail closed. Name suffixes and application exceptions are not retirement proof. Exclusions remain explicit evidence rather than successful assessment results.

An exact-ID `v1results` response from the original scanner process plus its matching `notBusy` status establishes terminal completion; `notBusy` alone does not. The runner durably preserves the original intent and qualification receipt before clearing its fence, including when qualification fails. Unknown or interrupted outcomes remain fenced. Recovery of a previously retained terminal request uses the separate reviewed holder, exact request/scanner identity, private archive/hash receipts and quiescence gates; it is not an automatic retry, scanner restart or successful posture qualification. See the [runner](https://github.com/RovxBot/homelab-infra/blob/dc7f6b9741589379937d7efe48138ccfba5453db/infra/kubescape/recurring/runner.py) and [terminal recovery tooling](https://github.com/RovxBot/homelab-infra/tree/dc7f6b9741589379937d7efe48138ccfba5453db/ops/kubescape/terminal-recovery).

### Acceptance boundary

The first unattended vulnerability batch on 22 November 2026 produced three successful attributed image reports and then failed on a fourth target's idle-CPU preflight. The scheduled NSA posture assessment completed for its qualified Memos scope. [PR #2201](https://github.com/RovxBot/homelab-infra/pull/2201) merged the CPU-settling and failure-reporting correction on 23 November.

> [!IMPORTANT]
> The 28 November checkpoint establishes request recovery and database qualification only. Current inventory refresh, 47-workload posture with verified lifecycle exclusions, the 11-entry CVE projection, qualified current-digest coverage and successful incident publication remain pending. A healthy scanner Pod is not proof of coverage; full-cluster runtime monitoring is not accepted.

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
