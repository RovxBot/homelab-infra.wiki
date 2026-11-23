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

The [Renovate operations runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/renovate-operations.md) owns current branch-management details and high-risk exceptions. The 23 November 2026 [maintenance record](https://github.com/RovxBot/homelab-infra/blob/main/docs/maintenance/renovate-2026-11-23.md) documents why scanner artifact ownership and CI failure reporting were tightened.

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
