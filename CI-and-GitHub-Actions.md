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

## Related pages

- [[Flux GitOps]] · [[Renovate]] · [[Gitea Runners]] · [[SOPS and Secrets]] · [[Kubescape]]
- [Workflow definitions](https://github.com/RovxBot/homelab-infra/tree/main/.github/workflows).
- [CI selection and validators](https://github.com/RovxBot/homelab-infra/tree/main/scripts/ci).
