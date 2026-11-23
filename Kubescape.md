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
