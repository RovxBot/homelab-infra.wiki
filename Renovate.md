# Renovate

[Home](Home) / **Renovate**

Renovate manages dependency update proposals for `homelab-infra` through the hosted GitHub App. Routine updates are consolidated into a Monday maintenance pull request; higher-risk releases require separate review or explicit Dependency Dashboard approval. Renovate never automatically merges or deploys changes.

## Update lifecycle

```mermaid
flowchart LR
    Registry[Upstream release] --> Renovate[Hosted Renovate App]
    Renovate --> PR[Grouped or isolated PR]
    PR --> CI[GitHub Actions checks]
    CI --> Review[Human review and merge]
    Review --> Main[GitHub main]
    Main --> Flux[Flux reconciliation]
```

## Monday maintenance

| Property | Policy |
| --- | --- |
| Time zone | `Australia/Adelaide` |
| Creation/refresh window | Monday 06:00–18:00 |
| Routine branch | `renovate/weekly-maintenance` |
| Normal contents | Patches, pinned digests and selected approved minors |
| Merge | Manual after required checks |
| Rebases | On conflict; avoid unnecessary rebase-all |

The hosted app must actually run during the scheduled window; a Renovate `schedule` setting does not create an independent GitHub cron job. The weekly branch may remain open into subsequent weeks.

### Branch management

Routine patches, digests, pins and digest pins share `renovate/weekly-maintenance`; only named allowlisted minors join it. Unlisted minors and Action minors use their separate release handling. Calendar tags and floating-tag digest changes still require a diff review. The exact allowlist and ordering are owned by `renovate.json` and its native policy tests.

`prPriority: 10`, unlimited PR/branch/hourly limits and `groupSingleUpdates: true` with `minimumGroupSize: 1` allow a single eligible update to create the maintenance PR. The group branch template overrides Docker's `digests-pin` branch template. Do not add a global minimum batch size.

`updateNotScheduled: false` and `rebaseWhen: conflicted` reduce refreshes outside Monday; they do not promise an immutable commit or a single CI execution. Conflicts, fresh Monday releases, Dashboard retry/rebase, security fixes and branch protection can require another head. Main requires up-to-date branches; renew stale reviews and require fresh checks after rebasing. Prefer the individual retry/rebase checkbox or `rebase` label. GitHub's Update branch button can leave a human commit that Renovate treats as an edited PR; avoid Dashboard rebase-all.

When replacing an old proposal, verify the successor contains the intended pinned dependency and preserve deliberate manual commits before retiring the old branch. The old November queue and lookup counts are historical, not a current to-do list.

## High-risk and exceptional updates

| Change | Treatment |
| --- | --- |
| Major application release | Separate application release group and approval where required |
| Cilium, Longhorn, Kyverno, Flux controllers | Isolated, reviewed compatibility/migration checks |
| Identity components | Separate controlled changes |
| Database major versions | Disabled pending explicit migration plan |
| Terraform provider/runtime changes | Review per dependency; do not batch unrelated roots |
| GitHub security alerts | Immediate, isolated and manually merged |
| Home Assistant release | Compatibility-gated due to custom integrations |

Grouped application upgrades can contain related supporting components, but grouping alone never proves that their release versions are compatible.

### Detailed exception boundaries

- Major application releases group by application. Gitea runner majors group both runners separately from the Gitea application; Action/reusable-workflow/hosted-runner majors stay per dependency.
- Language release groups separate Node from Python. Home Assistant's regression workflow retains its supported Python line; its release gate requires fresh integration/dashboard compatibility evidence.
- Terraform providers, modules and CLI require approval per dependency across roots; this does not combine their state or authorise a cross-root apply.
- Longhorn, Kyverno, GPU Operator, snapshot-controller and Flux controls require component review even for patches/digests. Preserve supported storage upgrade order and the separate Kyverno compatibility gate.
- Identity images remain isolated and gated. OS, language and MySQL release lines are scoped to their application/build context. Database majors stay disabled until an explicit migration/rollback plan exists.
- Only named tested Python helper images bypass the runtime-minor gate. Interpreter majors still require approval. BirdNET's stable date tags, Wger prereleases, LinuxServer `-ls` tags and Jellyfin version handling remain narrow tested exceptions.
- Immich server/machine-learning use matching stable `vX.Y.Z` application tags and distinct image digests. `scripts/ci/check_immich_versions.py` rejects partial upgrades. If publication or lookup lags, wait for both images and refresh; do not relax the validator.
- GitHub vulnerability alerts bypass the ordinary schedule/approval queue and remain isolated, labelled `security` and manually merged. This is not a promise to discover every container vulnerability.

## Scanner and database ownership

Kubescape's scanner build inputs, internal scanner image and verified Grype database artifacts have their **own release and qualification workflows**. Ordinary maintenance PRs cannot silently change these security-sensitive inputs.

A scanner candidate needs an explicit dispatch on a reviewed ref, verified build inputs and candidate evidence before a separate promotion decision. Discovery of a newer Go version or scanner image is not proof of successful build, compatibility or production acceptance.

## CI checks and safe merging

The repository runs selected tests, manifest rendering and validation, secret checks, workflow lint, policy/security gates and component-specific compatibility workflows. The CI selector is designed to avoid unrelated tests for routine patches while still failing clearly when an expected check is missing or unsuccessful.

For the most predictable maintenance cycle, review and merge the current weekly head before advancing `main` with unrelated exceptional PRs. An intervening merge can require a refreshed branch and fresh mandatory checks.

> [!WARNING]
> Do not bypass compatibility gates, remove immutable evidence checks or force scanner/database upgrades into the Monday patch group merely to reduce pull-request count.

## Operate

1. Review the [Renovate Dependency Dashboard](https://github.com/RovxBot/homelab-infra/issues/1) and currently open PRs.
2. Inspect the proposed dependency set, changelogs and any required manual approval.
3. Confirm the final PR head has successful required CI checks.
4. Merge the reviewed change and verify Flux and application recovery.
5. Record an exceptional upgrade or failed compatibility test in its own issue or dated acceptance evidence.

### Immutable output and lookup ownership

Pipeline-produced digests are promoted by their owning workflow, including Gitea toolchain/backup, wowdecomp toolchain, Kubernetes MCP, MoP, WotLK and registration images. Gitea toolchain changes must coordinate runner/admission configuration, backup jobs and restore tools. Cilium OCI maintenance remains separate; generated Flux bootstrap YAML is excluded and digest-checked. Gitea rootless tag/digest updates use their atomic regex manager; the Terraform image regex retains its own scope.

Do not add floating `latest` tags to suppress lookup failures. A missing tag, failed token challenge and edge/WAF rejection are different failures. Inspect the exact hosted lookup request/status before changing authentication. A 401 needs token-challenge/package-access investigation; an edge 403 needs proxy/WAF investigation. If private upstream tracking is deliberately restored, use a narrowly scoped hosted package-read credential; never commit it or revive the retired Actions Renovate PAT.

The dedicated OpenBrew SQL mirror output and its Renovate entry are proposed for removal in [PR #2330](https://github.com/RovxBot/homelab-infra/pull/2330), following permanent application retirement. Generic identity-image review and database-major migration protections remain. No dependency upgrade or replacement image lookup is needed for retirement.

### Local validation

Use the Renovate version pinned by the CI workflow when running the strict validator and native `.github/tests/renovate-policy.test.cjs` suite. The policy tests resolve actual presets, extraction, matching, grouping and Adelaide schedule behaviour. Run `python3 scripts/ci/check_immich_versions.py` for an Immich manifest change. Documentation edits do not require a fresh dependency lookup or image build.

An optional read-only `--platform=local --dry-run=lookup` can capture discovery evidence. Set `RENOVATE_LOOKUP_LOG` to its completed JSON debug log for the policy test's effective-branch checks. Disabled raw candidates are not resulting branches. A local lookup neither creates PRs nor tests the hosted scheduler, Dashboard approval, vulnerability-alert delivery or next Monday's merge.

### Historical maintenance evidence

The [23 November narrative](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/docs/maintenance/renovate-2026-11-23.md) records the original failed heads, Actions runs and then-pending gates. Its scanner Dockerfile failures were pre-build integrity rejections, not evidence that a newer Go release was incompatible. Those historical checks do not establish today's runtime qualification. Retained evidence includes the [deterministic maintenance fixture](https://github.com/RovxBot/homelab-infra/blob/main/.github/tests/fixtures/renovate-2026-11-23.json) and [Koito registry/source inspection](https://github.com/RovxBot/homelab-infra/blob/main/docs/maintenance/koito-0.21.1-image-inspection.json).

`docs/runbooks/renovate-operations.md` is temporarily retained unchanged because the separately gated Kyverno activation generator still reads it and its staged patch references it. Current human-facing operation belongs here. Retire that source only with the consuming activation tooling in its own workstream.

## Procedure provenance

Consolidated from [renovate-operations](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/docs/runbooks/renovate-operations.md), [renovate-2026-11-23](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/docs/maintenance/renovate-2026-11-23.md) under [documentation cleanup PR](https://github.com/RovxBot/homelab-infra/pull/2314). These immutable sources preserve the original observations and rollback context; this documentation edit performs no deployment or new runtime qualification.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| No Monday PR | Hosted App execution window and eligible updates |
| Excessive PR churn | Grouping rules, conflicts and review order |
| Update fails CI | Original failed job, not downstream summary only |
| Scanner proof rejected | Source/Dockerfile evidence and separate candidate process |
| Application breaks after upgrade | Pin compatibility, workload state and reviewed rollback |

## Related pages

- [[Flux GitOps]] · [[Kubescape]] · [[Home Assistant]] · [[Backup and Recovery]]
- [Renovate configuration](https://github.com/RovxBot/homelab-infra/blob/main/renovate.json).
- [Repository CI](https://github.com/RovxBot/homelab-infra/blob/main/.github/workflows/ci.yml).
