# Kubescape

**Documentation approved for publication, 23 November 2026.** Scanner initiation and Renovate ownership changes remain proposed by [PR #2199](https://github.com/RovxBot/homelab-infra/pull/2199), which is still open. The candidate-build procedure below becomes available after that implementation merges; independent code review and release qualification remain pending. Repository pins and historical evidence below are not a new live-cluster assessment.

The [GitOps HelmRelease](https://github.com/RovxBot/homelab-infra/blob/main/infra/kubescape/helmrelease.yaml) and [scanner proof](https://github.com/RovxBot/homelab-infra/blob/main/infra/kubescape/recurring/scanner/build-evidence.json) currently retain scanner `sha256:c97020711ba19a215f19f1858a846b2962584fd4e0b7afcb9272d7da915569b2`. The Grype lock retains `sha256:cd4f2c18691791b2c7754a619d011eb388773cdc39c973b621cbcc4217356449`. This task did not promote either artifact or alter runtime node-agent/Talos metal6 scope.

## Reviewed scanner release

1. Record explicit approval for one coherent scanner release. Review compiler, runtime base, exact upstream source, patch and regressions together. Validate source/runtime compatibility. Review chart/operator/storage changes together when relevant; do not change host privileges, runtime-agent scope or Talos canary assumptions silently.
2. Prepare one candidate branch. Keep the deployed image/proof untouched while collecting reviewed build inputs. If changing source, update the workflow's archive commit/checksum and Dockerfile source label together, and review any source-specific validator baseline. Verify patches against that exact source. Do not edit old evidence hashes to bless these inputs.
3. After input review, dispatch `kubescape-scanner-image.yml` on the exact candidate ref with `build_candidate=true`, once. The default/ordinary PR path verifies existing proof and fails closed for changed/missing inputs. No automatic rebuild is triggered by a Renovate PR or deleted proof.
4. The authorised dispatch verifies the source archive, applies the patch without fuzz, executes Dockerfile Go service regressions, compiles and publishes one immutable image. Anonymous registry retrieval must succeed. Only then does it upload `scanner-image-digest.txt` and `scanner-build-evidence.json` with actual input hashes, upstream/source commits, runtime base and build-run URL. No independent signature is claimed.
5. Download that run's artifact. Independently confirm run success and checkout/source commit, input hashes and immutable digest. Copy its generated proof to `infra/kubescape/recurring/scanner/build-evidence.json`; update the HelmRelease's source-commit tag plus immutable digest and directly related qualification evidence. Deployment must reference the tested artifact. Failed builds or retrieval produce no promotion proof.
6. Open one completed scanner release PR with that artifact/run and rollback pin. Run focused regression, chart/render/admission and recurring/runtime qualification. Existing exact source/chart/node-agent compatibility boundaries require reviewed new qualification. Merge/deploy only after separate approval; supervise the accepted Talos metal6 canary and fresh-report behavior before claiming acceptance.
7. Retain the previous verified image and its matching source/proof/configuration for rollback through GitOps. Do not delete reports, SBOMs, database history, backups or PVCs. Restoring a pre-force-rescan binary additionally requires suspending the fresh-evaluation schedule, as described by the existing scanner contract.

No scanner candidate was built in this maintenance task. The next release action is an explicit decision collecting Go 1.27 and upstream Kubevuln v0.3.585, followed by one reviewed dispatch and matching promotion PR. Their compatibility has not been established.

### Read-only update discovery

Normal Renovate extraction retains the scanner dependency inventory, but disabled inputs do not open PRs. Use upstream release feeds or this deliberate local lookup to discover versions without changing normal edit policy. It uses the same pinned Renovate package as CI and only includes the scanner Dockerfile:

```sh
python3 - <<'PY'
import json
from pathlib import Path
Path('/tmp/scanner-discovery-global.json').write_text(json.dumps(dict(
    platform='local', dryRun='lookup', onboarding=False, requireConfig='ignored',
    includePaths=['infra/kubescape/recurring/scanner/Dockerfile'],
    force=dict(enabled=True, dependencyDashboardApproval=True))))
PY
LOG_LEVEL=debug RENOVATE_CONFIG_FILE=/tmp/scanner-discovery-global.json \
  npx --yes --package renovate@44.126.1 renovate --platform=local --dry-run=lookup
```

The temporary `force.enabled` is for this read-only lookup only; never commit it to normal policy or use it in a writing Renovate run. On 23 November this found Go 1.27-trixie and Kubevuln v0.3.585; Docker Hub returned a metadata HTTP 403 before registry fallback succeeded. Discovery does not qualify a compiler/runtime. Debug logs may contain HTTP metadata; retain only a redacted result summary.

## Grype database refresh

[Grype Database Refresh](https://github.com/RovxBot/homelab-infra/actions/workflows/grype-database-refresh.yml) remains the sole proposal owner. It discovers the official mirror, verifies registry/archive/database integrity and independent publisher metadata, enforces freshness/schema/storage requirements, then proposes one reviewable PR. CI independently verifies changed locks.

The mirror digest, `grype-database.json`, startup init-container reference, Kubevuln rollout annotation and rendered inventory must move as one verified generation. Renovate cannot update the init-container in isolation. An urgent database/security refresh uses this workflow outside Monday if necessary; it does not bypass validation or permit automatic merge. Existing schema qualification and previous-generation evidence stay intact.

## Scheduled assessment acceptance — 23 November 2026

**#2135 remains open.** [PR #2201](https://github.com/RovxBot/homelab-infra/pull/2201), commit `372b9f114388d84e3b330214886b83c063ec06cb`, proposes the runner/health correction below. It is not merged, deployed or production-qualified. The [filtered acceptance checkpoint](https://github.com/RovxBot/homelab-infra/blob/372b9f114388d84e3b330214886b83c063ec06cb/infra/kubescape/recurring/scheduled-acceptance.json) retains source identities, request IDs, timestamps, coverage and evidence limits. Inspection was read-only; no scan or recovery was initiated.

### Failure and correction

The first unattended vulnerability Job `kubescape-assessment-vulnerability-29922913`, owned by its CronJob and scheduled at **22 November 19:13 UTC**, exited **4**, `BackoffLimitExceeded`. Persisted run `vulnerability-20261122191305-b777bc` identifies **`scanner_busy` on the fourth target**, the Last.fm bridge, after successful fresh reports for homepage-assets, Homepage and Koito. The deployed Job's runner/config matched the base source used for diagnosis. This is a CPU preflight rejection before the fourth intent/POST, not a demonstrated scanner/report/database error for that target.

Retained Koito samples show **496,760,303n CPU at 19:15:27Z**, still returned at 19:15:46Z. Engine logs show that request completed at **19:15:43Z**; the next target failed at **19:15:56Z**. The immediate 250m gate reproducibly rejects such a preceding-scan sample after completion. [Metrics API CPU is averaged over a measurement window](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#cpu). Lagging CPU accounting fits the evidence, but the **exact rejected sample/window was not saved**, so simultaneous load cannot be ruled out. Failed assessment container logs were unavailable. Direct PVC intent/history export was unavailable through the existing distroless engine, which has no shell; no reader Job was created.

PR #2201 waits up to **120 seconds**, polling every **five seconds** within the existing execution budget, for CPU below the unchanged **250m** threshold. After a busy observation it requires an advancing idle sample. Memory, metric freshness, engine identity and all subsequent node/Longhorn/queue/database/report gates remain enforced. Preflight timestamp/window/usage are retained. POSTs are never retried.

A second reproducible defect let pod-report derive `healthy` from a recent cached success even when the latest attempt was failed. The proposed health change makes failed/unknown/stale attempts override cached success while preserving evidence ages. Existing Gatus endpoint conditions already require `status=healthy`; alert routing and incident automation are unchanged.

### Production evidence and coverage

Historical **manual production-template** acceptance remains separately recorded: [Memos vulnerability](https://github.com/RovxBot/homelab-infra/issues/2135#issuecomment-7074646631), request `recurring-6bf5b7f70a294d268cb7ca618f5aa967`, report **22 November 05:02:57Z**, old digest `sha256:5dcd6e6b973a55b964f2fe2ccdaa33319463ab448a23404ebb5d2acbd19299ba`; [manual posture](https://github.com/RovxBot/homelab-infra/issues/2135#issuecomment-7074762889), scan `b1c25214-ac95-4c04-bdf4-5d6e77f1fc43`, Job completed **05:25:44Z**. These do not qualify the patch or later digests.

The genuine **unattended posture** Job `kubescape-assessment-posture-29922973`, scheduled **22 November 20:13 UTC**, completed at **20:14:07Z**. Scan `b54cda2f-610d-43f1-9fe8-9924031a80f6` persisted **24 summaries**, **18 Passed / 3 Failed / 5 Action Required**. This proves the existing Memos/shared-RBAC posture path before subsequent workload changes, independently of the partially failed vulnerability batch.

[PR #2190](https://github.com/RovxBot/homelab-infra/pull/2190) merged six configured application targets, with at most four sequential requests per execution and fair daily rotation. At the **23 November 00:43 UTC checkpoint**, only **three currently running digests** had retained successful assessments. All rows below are Deployments; times are UTC on 22 November. `D1` is Grype **v6.1.10**, built **2026-11-21T06:20:06Z**, archive checksum `sha256:921d1b1b4151a211d39efbb8a7da54caabfc6eb717112766cb5bdee7920809b5`. Its calculated age was about **42 hours: fresh**. This task did not launch a new live DB audit. DB freshness is seven days, grace through day 14; image evidence expires after 72 hours.

| Namespace / workload / container | Current running digest | Last success on current digest | DB | Latest attempt / coverage |
| --- | --- | --- | --- | --- |
| memos / memos / memos | `sha256:3c7bd779510403350465ecabb7e6fbc0887206f9d55b8decf51a205613fa5616` | None; historical old-digest success 05:02:57Z | None current | Unknown/new digest; old digest skipped by batch limit |
| homepage / homepage-assets / nginx | `sha256:b5047b9b76845eac124358373c6852377c52e4b05834a47647e955dd91cb8f1e` | 19:14:25Z, unattended | D1/fresh | Healthy image evidence; workload generation since changed 103→104 |
| homepage / homepage / homepage | `sha256:019d8f063a7299e7c1c51ee4a70b692291809af3244894fbec2c2ac7d1f71b18` | 19:15:08Z, unattended | D1/fresh | Healthy |
| koito / koito / koito | `sha256:3011de405ba2a5c56270928c2b0391add8aa3b3ed68363531b3c64b61f238857` | 19:15:40Z, unattended | D1/fresh | Healthy |
| koito / koito-lastfm-bridge / multi-scrobbler | `sha256:a8ff2d0ae1dc6984fea0481863f29a9647a8f5b705f6e44cbf6791e0c0fb88e5` | None | None | Unknown/new digest; previous digest failed `scanner_busy` |
| gitea / gitea-mcp / mcp | `sha256:2daf12dfa853bfc21f6f4754bca2612957c2acbc4288b03ddcce81e37f18ea18` | None | None | No retained attempt; skipped by batch limit / unknown |

The retained 180-row inventory, generated **22 November 20:14:05Z**, deliberately excludes **174 other container rows**. That count is historical inventory, not a new whole-cluster enumeration. Critical/system workloads outside the six identities remain unqualified. Posture remains Memos plus shared RBAC; host/cloud coverage is unsupported or Action Required, including unevaluated **C-0069/C-0070**, with intentional RBAC exceptions preserved. No unsupported checks become passes. The curated cohort alone does **not** satisfy #2135's broader running-image/critical-namespace intent: agree remaining staged expansion or explicit reviewed exceptions before closure.

### Qualification, recovery and next gate

**Locally verified:** 42 recurring-runner, 5 assessment-health, 21 database, 31 Kubescape-validator, 45 existing cluster-health and 4 Gatus-alert-configuration tests passed; recurring scope validator, Python/JSON/diff checks and Kubescape/pod-report Kustomize renders passed. Regressions cover lagging CPU followed by idle, sustained busy timeout, nonadvancing samples, memory/staleness/replacement/API failure during waiting, time reserve, queue rejection after settling, failed preflight replacing cached health without submission, and a second successful daily scan with a new request ID. Existing tests retain coverage of uncertain/lost responses, interruption, fences, database identity, incomplete reports, digest changes and duplicate scheduling.

**GitHub CI:** pending independent review; not awaited. **Deployed/manual production test/unattended production test of this patch:** not run. Earlier manual successes, scheduled posture success and partial vulnerability success qualify only the implementation and digests observed at their recorded times. Repeated resource samples do not establish instantaneous peaks.

No fence clearing or manual resubmission is indicated by this pre-submission rejection. A completed partial batch writes its same-day/cohort `.done` marker; a code rollout does not authorize bypassing it. Wait for the next UTC daily slot. The current `inflight.json`/marker was not directly inspected; successful later posture demonstrates only that the shared fence was clear at that posture run's start.

If an unexpected fence is present, follow the existing recovery contract: suspend both custom CronJobs through reviewed GitOps, wait for active work, export retained intent/history with an approved read-only reader, inspect the saved request ID and engine identity, and establish terminal status or process termination. Any acknowledgement must use a separately reviewed bounded maintenance Job that archives the fence under a unique recovery name and preserves `.done` markers. Never automatically clear state, retry an uncertain POST, restart the scanner or delete reports/PVCs.

**Rollback:** revert PR #2201 through a focused PR and let Flux reconcile. If a request is active or uncertain, suspend both custom schedules through GitOps and resolve/wait before replacing the runner. Preserve reports, SBOMs, request history, locks, completion markers, PVCs and recovery snapshots. Existing scanner-release rollback pins remain above.

**Before closure:** independently review final-head CI; separately approve deployment; verify the deployed runner and health classification; observe a genuine successful unattended vulnerability batch and subsequent daily rotation; obtain fresh attributed results for all six current digests; revalidate posture after workload changes and expanded-cohort resource/Longhorn headroom; qualify any necessary recovery; agree critical/system coverage or explicit exceptions. Manual execution cannot substitute for unattended acceptance. No automatic merge, deployment, scan or issue closure is authorised by this checkpoint.
