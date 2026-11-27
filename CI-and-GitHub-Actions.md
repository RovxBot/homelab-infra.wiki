# CI and GitHub Actions

[Home](Home) / **CI and GitHub Actions**

GitHub Actions validates changes to the public `homelab-infra` repository and builds selected application and infrastructure images. A successful PR is a **proposal**, not a production deployment. After reviewed changes are merged into `main`, Flux reconciles the declared Kubernetes state.

## Delivery path

```mermaid
flowchart LR
    Change[PR / reviewed input] --> CI[GitHub Actions validation]
    CI --> Review[Human review and merge]
    Review --> Main[GitHub main]
    Main --> Flux[Flux reconciliation]
    Flux --> Cluster[cooked-k8s]
    Build[Image build workflow] -->|Tested digest / candidate PR| Review
```

The protected infrastructure GitHub repository is distinct from the private, self-hosted Gitea Actions workflows used for `wowdecomp` development. See [[Gitea Runners]].

## Repository checks

The [`Repo Checks`](https://github.com/RovxBot/homelab-infra/blob/main/.github/workflows/ci.yml) workflow runs on pull requests, scheduled validation and explicit dispatch. Change detection chooses relevant tests on PRs, while scheduled/manual checks provide wider audit coverage. The required aggregate gate must fail when required checks or change-selection evidence are missing.

| Validation area | What is checked |
| --- | --- |
| Manifests | Kustomize rendering, schema, Secret references and namespace dependency contracts |
| Admission security | Baseline policy tests, runner sandbox rules and compatibility gates |
| Code and scripts | Targeted unit tests, shell syntax and reviewed operational helpers |
| GitHub workflows | `actionlint`, YAML linting and `zizmor` |
| Secret hygiene | Gitleaks history scan and forbidden tracked files |
| Terraform | Format, initialise, validate and TFLint where selected |
| Dependencies | Renovate configuration and grouping tests |

The workflow separates check selection from application test execution so a unit-test failure is not misreported as an unrelated missing manifest result. Individual workflow failures still require reviewing the original step and logs.

### Batch 1 selection hardening — merged and accepted

[PR #2327](https://github.com/RovxBot/homelab-infra/pull/2327) merged on
27 November 2026 at 10:01:26 ACDT as
[`250ed6c8`](https://github.com/RovxBot/homelab-infra/commit/250ed6c8dd8e41c74279126bebfbce67228a28fd).
The [independent acceptance record](https://github.com/RovxBot/homelab-infra/issues/2298#issuecomment-7205619520)
confirms the qualified PR tree matches the merge tree, both hosted runs
passed with 800 host tests, and CI source acceptance is complete. This is a
CI-only change; the acceptance record leaves cluster revision convergence
pending and makes no new workload acceptance claim.

The change extracts `scripts/ci/run_selected_tests.py` and
`scripts/ci/require_checks.py`. It validates all selection booleans, safe
test-pattern lists, unit-suite consistency and the Terraform matrix before
unit execution and again in the final aggregate, including skipped unit jobs.
The unit runner requires nonzero discovery for each selected pattern and
CI/Gitea suite, and runs overlapping test IDs once. The aggregate uses a
pinned checkout with persisted credentials disabled and relies on the
successful selected unit job for discovery/execution evidence. Original
named-step diagnostics remain available. These helpers and their tests force
full Repo Checks selection; existing routing is otherwise unchanged.
Manifest and Kubescape jobs each install PyYAML 6.0.3 once, preserving the
zstandard pin, Kyverno trust order and independent qualification. The PR
retains all workflow entrypoints and required check names.

### Batch 2 component selection — merged and accepted

[PR #2328](https://github.com/RovxBot/homelab-infra/pull/2328) merged on
27 November 2026 at 10:24:14 ACDT as
[`2347f78f`](https://github.com/RovxBot/homelab-infra/commit/2347f78fac89d749a55a4a36465ffdfb17918eea).
The [independent acceptance record](https://github.com/RovxBot/homelab-infra/issues/2298#issuecomment-7205987769)
confirms its tree matches accepted head `74ee18a4`, all 818 host tests in hosted CI
were OK and the required aggregate passed. CI-only source acceptance is
complete; the bounded live snapshot still left revision convergence pending.
This does not claim new workload acceptance.

The accepted [reviewed-path map](https://github.com/RovxBot/homelab-infra/blob/2347f78fac89d749a55a4a36465ffdfb17918eea/scripts/ci/detect_changes.py)
selects complete component suites. The earlier
[implementation evidence](https://github.com/RovxBot/homelab-infra/issues/2298#issuecomment-7205783519)
retains selected IDs, dependency consumers and local timings; the later
acceptance record above is authoritative for the final 818-test receipt.

| Reviewed input | Script tests selected |
| --- | --- |
| Three reviewed Koito operational scripts or four existing Koito test files | Complete Koito suite (24 current test IDs) |
| Nine reviewed Longhorn operational scripts, nine existing Longhorn test files or `scripts/tests/helpers/longhorn_retention.py` | Complete Longhorn suite (88 current test IDs) |
| Multiple component inputs | Union of their suites; overlapping test IDs execute once |
| Koito application/configuration changes | Koito suite and existing Gatus alert configuration tests |
| Unknown/new Python, JSON or Go paths under `scripts/` | Full script suite (605 current test IDs) |
| Shared, CI or security inputs previously selecting the full suite | Existing broad selection retained |
| Scheduled/manual audits or selector/runner/aggregate changes | All host suites, retaining the 818 accepted IDs plus future additions |

The exact map is deliberately bounded: new files do not inherit ownership
from a Koito/Longhorn filename prefix. The complete Longhorn suite covers
the engine → retention → retired-volume and engine → share-manager chains,
the snapshot → idle-purge chain, and both consumers of the retention test
helper. Shared image-reference helpers retain broad coverage.

PR diffs retain both old and new paths. Known deletions keep the owner suite;
invalid imports or empty discovery fail the existing runner. Renames across
known components select both suites, and an unknown script side forces full
fallback, including shell/extensionless destinations under `scripts/` and
Python/Go/shell scripts moved outside `scripts/`.
Existing manifest selection, Longhorn proposed-runtime-image qualification,
security gates, non-script check flags and Batch 1 fail-closed protections
remain unchanged by Batch 2.

### Batch 3 combined references and root coverage — accepted

[PR #2329](https://github.com/RovxBot/homelab-infra/pull/2329) implements only
the approved Batch 3 scope for [#2298](https://github.com/RovxBot/homelab-infra/issues/2298).
It merged on 27 November 2026 as `1c6123472e4bad4f1024c560f6b36843cdb76300`.
The [accepted Batch 3 checkpoint](https://github.com/RovxBot/homelab-infra/issues/2298#issuecomment-7206432424) records corrected hosted checks and independent acceptance; [live convergence](https://github.com/RovxBot/homelab-infra/issues/2298#issuecomment-7206458249) was subsequently verified. The counts below describe that dated pre-retirement baseline.

The [versioned local receipt](https://github.com/RovxBot/homelab-infra/blob/485293fc93bf242f67d7066c1d79c983e290e691/docs/ci/evidence/2298-batch3.json)
records all 65 root paths, 28 Flux owners, 20 dependency edges and
569 owner/resource entries representing 568 distinct identities. All 28
owner/document hashes match the accepted baseline. These numbers are dated
receipts, not quotas preventing future additions. All 818 existing host test
IDs are preserved; 45 new tests bring discovery to 863. The affected CI suite
passed 220 cases locally. The unchanged 605 script and 38 Gitea cases were
discovered and preserved, not rerun for this candidate.

`check_production_graph.py` renders every Git-discovered source root in memory,
including `secrets` and all three retained
`ops/security-collector/acceptance{,/base,/trigger}` roots. It recognizes
`kustomization.yaml`, `kustomization.yml` and `Kustomization`. Missing discovery,
required retained inputs, failed renders, empty output, duplicate YAML keys and
invalid resource documents fail closed. Deliberate negative fixtures receive
render coverage and remain outside the production graph; this does not deploy
or require admission success for them.

Production discovery follows rendered Flux declarations from `clusters/home`,
retains the bootstrap self-owner and each resource occurrence, and shares only
per-invocation in-memory renders. The independent namespace and Kyverno checks
retain their own renders. The local receipt demonstrates equivalence to the
baseline owner documents; there is no persistent render cache. Unknown Flux
sources or controller transformations require qualification rather than an
optimistic source-only approximation.

Ownership identities use API group, kind, effective namespace and name. Scope
comes from explicit Kubernetes API contracts, rendered CRDs or reviewed
Helm-installed CRD contracts; unknown/conflicting scopes fail closed. A Flux
`targetNamespace` overrides a namespaced document's namespace, otherwise the
document namespace or Kubernetes `default` applies. Duplicate occurrences,
conflicting desired documents and unexpected multiple owners fail. Only
identical `Namespace/wotlk` with exactly `flux-system/infrastructure` and
`flux-system/apps-wotlk` is accepted; missing/extra owners or differing
Namespace content fail. No ownership, inventory or Namespace label changes
are part of this PR.

Secret handling deliberately separates two checks:

| Check | Resolution and existing exceptions |
| --- | --- |
| Legacy bootstrap `check_secret_refs.py .work/rendered.yaml` | Preserves the existing name-based allowlist: `flux-system`, `sops-age`, `wireguard-client-conf`. Preserves the legacy fallback where an unnamespaced Secret declaration can satisfy a reference in any namespace. This fallback was used zero times in the baseline production scan. |
| Candidate combined production check | Uses effective namespace/name pairs across owners, with explicit namespaces honored only for supported PersistentVolume CSI SecretReference fields. Local Pod env/envFrom and inline CSI references resolve locally even if malformed source supplies a namespace field. An omitted Secret namespace resolves to `default`; there is no global name-only fallback for ordinary references. It retains exactly the same existing three-name allowlist, with no additions. |

The combined scan inspects known reference shapes, including Secret key/ref/name,
image pull, CSI, Helm values-from and Flux substitution references. Arbitrary
chart-specific keys and controller-generated resources are outside its source
graph coverage. Secret payloads are opaque to both scanners; no Secret values
are printed, decrypted or exported in the receipt. The candidate narrows Kyverno
failure artifacts to payload-free summary counts and render paths, excluding
resource YAML and CLI output.

Repo Checks selects manifest validation for recognized root filenames anywhere
in the repository, and for changed inputs beneath roots in the PR merge-base
and head trees. This covers later input changes outside the original selector
prefixes; target-branch-only roots and unrelated sibling paths do not broaden
selection. No dependency parsing or unrelated full-check fallback is added.
Kubescape's path filter still covers retained acceptance inputs. New validation
helpers/tests force full Repo Checks selection. Positive, deletion-only, rename, base-only,
unrelated-path and scheduled/manual selection controls pass locally, preserving
Batch 1/2 fail-closed protections. Scheduled/manual selection was tested through
the selector CLI, without dispatching a workflow.

The [independent review](https://github.com/RovxBot/homelab-infra/pull/2329#issuecomment-7206272454)
confirmed hosted Repo Checks and Kubescape passed all 863 host tests at initial
head `485293fc`, and requested two bounded corrections before merge.
The corrections retain all 863 IDs and add 15 controls (878 total); the affected
235-case CI suite passes locally. All 65 roots and all 28 owner/document hashes
remain unchanged. The updated [versioned receipt](https://github.com/RovxBot/homelab-infra/blob/d925ee73df2646ee38742c0fd24ab301796da2f4/docs/ci/evidence/2298-batch3.json)
records the correction checks. The corrected head passed hosted runs [45916125666](https://github.com/RovxBot/homelab-infra/actions/runs/45916125666) and [45916125630](https://github.com/RovxBot/homelab-infra/actions/runs/45916125630), with all 878 host tests confirmed in the accepted checkpoint. Batch 3 performed no application deployment, image build, dependency upgrade or Batch 4/5 work.

### Batch 4 authentication integration — superseded by permanent retirement

The maintainer [cancelled Batch 4](https://github.com/RovxBot/homelab-infra/issues/2298#issuecomment-7206458249) on 27 November 2026. OpenBrew is being permanently decommissioned through [#2299](https://github.com/RovxBot/homelab-infra/issues/2299) and [PR #2330](https://github.com/RovxBot/homelab-infra/pull/2330). Its planned runtime qualification, `openbrew_auth` selector, job and aggregate integration were **not implemented**. Batch 5 remains independent.

The candidate intentionally removes the six application-only assertions in `apps/openbrew/tests/EntraSsoTests.cs` with the application. They were outside the 878 existing Python host test IDs; retirement does not claim they ran or passed. All 878 shared IDs are preserved and three retirement controls bring discovery to 881. The generic identity-image Renovate regression remains, using a synthetic path. Existing required checks, shared security release qualification and fail-closed behavior remain.

Local validation and the [exact dependency/resource receipt](https://github.com/RovxBot/homelab-infra/blob/e933c64d23117fe88bf7cb76a5a6a193cf52ee5b/docs/ci/evidence/2299-openbrew-decommission.json) are attached to the PR. Hosted PR checks and receiver-image publication/runtime qualification, independent review, merge, Flux rollout and maintainer storage/external cleanup are pending. No live deletion or hosted CI polling was performed during preparation. Historical qualification receipts and Git history are retained.

### Check selection and local policy validation

`Repo Checks` selects relevant jobs once per PR. Validation runs on PR creation
and new commits, with a full audit of `main` every Monday at 00:00 UTC and on
manual dispatch. Validation is not repeated on every merge; the OCI plan and
image-promotion workflows retain their operational triggers.

| Changed files | Checks selected |
| --- | --- |
| Every PR | Secret scan, forbidden-file check and Kyverno release detection |
| `apps/`, `infra/`, `clusters/`, `secrets/`, policy baseline or manifest validators | Flux/Kustomize renders, schema validation, Secret references and Kyverno baseline |
| Workflows, workflow tests or YAML lint configuration | Actionlint, Dashboard approval tests, workflow YAML lint and Zizmor |
| Terraform source, lockfiles, lint configuration or templates | Formatting, validation and TFLint for the affected Terraform roots |
| Public-edge `Caddyfile` | Caddy configuration validation |
| Operational shell scripts | Shell syntax validation |
| `renovate.json` | Strict Renovate configuration validation |
| CI workflow or check-selector changes; scheduled/manual audit | All of the above |

Home Assistant changes also run the dedicated AirTouch regression workflow.
GitGuardian remains an independent integration. The existing required check
names (`repo-checks`, `actionlint`, `yamllint`, `gitleaks`, `validate`) are
preserved. Unrelated jobs are skipped before allocating a runner, and the
`repo-checks` gate fails if check selection or any selected check fails.

When selected, manifest validation:

- Renders the Flux entrypoint and every `apps/`, `infra/` and `clusters/` Kustomize root.
- Validates rendered resources and detects unresolved Secret references.
- Requires exact SHA-256 digests for generated Flux bootstrap controller images.
- Runs the Kyverno baseline gate against the complete repository when manifests change.

The Kyverno gate compares the repository against policies in `infra/kyverno/policies` and the reviewed debt baseline in `.github/kyverno-baseline.yaml`. New failures fail CI; resolved baseline entries must be removed rather than retained indefinitely.

Run the policy gate locally without changing the accepted baseline:

```bash
python3 scripts/ci/kyverno_gate.py check \
  --repo-root . \
  --cluster-root clusters/home \
  --baseline .github/kyverno-baseline.yaml \
  --kyverno-bin /path/to/kyverno \
  --work-dir .work/kyverno-gate
```

Only regenerate the baseline after reviewing each accepted exception:

```bash
python3 scripts/ci/kyverno_gate.py generate-baseline \
  --repo-root . \
  --cluster-root clusters/home \
  --baseline .github/kyverno-baseline.yaml \
  --kyverno-bin /path/to/kyverno \
  --work-dir .work/kyverno-gate
```

## Build and promotion workflows

Not all workflows deploy software. They may build and smoke-test an immutable image, produce review evidence, or propose a manifest update.

| Workflow family | Purpose |
| --- | --- |
| AzerothCore WotLK / SkyFire MoP | Build and smoke-test server images, then propose manifest changes |
| Kubernetes MCP | Test OAuth and diagnostics boundaries, build and publish a tested image |
| Kubescape checks / scanner image | Rehearse chart and security constraints; qualify scanner candidates |
| Grype database refresh | Independently verify upstream database artifacts and propose a pinned update |
| Home Assistant checks | Test pinned AirTouch integration and dashboard compatibility |
| Terraform OCI Free Tier | Plan, with separately approved apply path |
| Gitea toolchain | Build pinned recovery/development toolchain artifacts |

Image-digest pinning and SHA-pinned third-party Actions reduce unintended drift. Candidate scanner evidence must be tied to the exact tested source and inputs. Ordinary Renovate PRs may **not** silently replace owned scanner or Grype database artifacts.

## Review and deployment boundaries

1. Create a scoped PR containing the manifest or code change.
2. Review relevant CI results, diffs, component compatibility and security implications.
3. Require a manual merge after applicable gates pass.
4. Confirm Flux reconciles the intended revision and affected workloads become healthy.
5. Perform a real runtime or restore acceptance check when CI cannot prove it.

> [!IMPORTANT]
> Build success, PR merge, Flux Ready and application acceptance are separate checkpoints. Record the exact accepted stage instead of treating them as interchangeable.

High-risk upgrades—including control-plane components, Longhorn, identities, Kubescape internals and database majors—require their own compatibility and recovery review. Renovate never auto-merges infrastructure changes. See [[Renovate]].

## Operate and troubleshoot

Inspect the [repository Actions runs](https://github.com/RovxBot/homelab-infra/actions) and open PR checks before changing runtime configuration. A failing candidate image workflow should not be worked around by substituting an unqualified image digest.

```bash
# Local, read-only manifest render
kubectl kustomize clusters/home >/dev/null

# After an approved merge, inspect reconciliation
flux get kustomizations -A
flux get helmreleases -A
```

| Symptom | First investigation |
| --- | --- |
| Manifest validation fails | Actual rendered source, missing reference or admission policy |
| Secret scan fails | Exact commit, credential scope and required rotation |
| Image candidate rejected | Source/digest/build-evidence ownership and expiry |
| Runtime incompatible after successful CI | Deployment version, Pod events and dedicated runtime acceptance |
| Renovate branch keeps changing | Monday window, conflict rebase or explicit high-risk gate |
| Flux differs from approved PR | Current GitRepository revision and Kustomization status |

GitHub Actions logs and public PR artifacts must never contain live Kubernetes credentials, private Gitea findings or decrypted SOPS material.

## Procedure provenance

Consolidated from [README](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/README.md) under [documentation cleanup PR](https://github.com/RovxBot/homelab-infra/pull/2314). These immutable sources preserve the original observations and rollback context; this documentation edit performs no deployment or new runtime qualification.

## Related pages

- [[Flux GitOps]] · [[Renovate]] · [[Gitea Runners]] · [[SOPS and Secrets]] · [[Kubescape]]
- [Workflow definitions](https://github.com/RovxBot/homelab-infra/tree/main/.github/workflows).
- [CI selection and validators](https://github.com/RovxBot/homelab-infra/tree/main/scripts/ci).
