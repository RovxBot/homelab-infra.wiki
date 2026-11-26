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

### Batch 2 component selection — pending independent review and hosted CI

[PR #2328](https://github.com/RovxBot/homelab-infra/pull/2328) for
[#2298](https://github.com/RovxBot/homelab-infra/issues/2298) adds an
[explicit reviewed-path map](https://github.com/RovxBot/homelab-infra/blob/e2172c5ea19c0b4ba2bf11f590fcee277f664c93/scripts/ci/detect_changes.py)
in `scripts/ci/detect_changes.py`.
It remains pending independent review, ordinary hosted PR checks and merge;
the rules below describe the candidate, not accepted behaviour on `main`.
The [local implementation evidence](https://github.com/RovxBot/homelab-infra/issues/2298#issuecomment-7205783519)
records exact selected IDs, dependency consumers, local execution timings and
815 host cases (814 passed, one existing skip), retaining all 800 baseline IDs
and adding 15 selector regressions.

| Candidate input | Script tests selected |
| --- | --- |
| Three reviewed Koito operational scripts or four existing Koito test files | Complete Koito suite (24 current test IDs) |
| Nine reviewed Longhorn operational scripts, nine existing Longhorn test files or `scripts/tests/helpers/longhorn_retention.py` | Complete Longhorn suite (88 current test IDs) |
| Multiple component inputs | Union of their suites; overlapping test IDs execute once |
| Koito application/configuration changes | Koito suite and existing Gatus alert configuration tests |
| Unknown/new Python, JSON or Go paths under `scripts/` | Full script suite (605 current test IDs) |
| Shared, CI or security inputs previously selecting the full suite | Existing broad selection retained |
| Scheduled/manual audits or selector/runner/aggregate changes | All host suites, retaining the 800 baseline IDs plus additive regressions |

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
remain unchanged. Batch 3 reference/ownership validation is outside this change.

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
