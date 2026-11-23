# Renovate

**Documentation approved for publication, 23 November 2026.** The permanent production-feedback changes remain proposed in [PR #2199](https://github.com/RovxBot/homelab-infra/pull/2199), which is still open. Publishing this page does not establish implementation or deployment acceptance. The [first-cycle evidence report](https://github.com/RovxBot/homelab-infra/blob/27eb8bbc69b21a722f36320735da5a72b1637196/docs/maintenance/renovate-2026-11-23.md) records the validated implementation head and remaining gates.

The hosted Renovate App owns discovery, the Dependency Dashboard and ordinary dependency PRs. Normal patches, image digests/pins and explicitly allowlisted minors share `renovate/weekly-maintenance`, Monday 06:00–17:59 Australia/Adelaide. The App must run during that window; configuration does not schedule the App itself. Automerge remains disabled. No PR/hour/branch cap blocks security work.

Review the complete batch and its exact passing head, then manually merge. `rebaseWhen: conflicted` avoids gratuitous bot updates; branch protection or a real conflict may still require a new head and validation. Avoid the Dashboard's rebase-all control. No branch-protection settings are changed by the proposed correction.

## Proposed update ownership

| Update | Owner and review |
| --- | --- |
| Ordinary application/helper patches, Docker digests, approved minors | One weekly maintenance PR; related Immich server/ML changes stay coordinated. |
| Kubescape chart, scanner, operator, storage, Kubevuln, node-agent and supporting runtime/configuration | One approval-required `kubescape-release` review. Individual releases need not change every component. Existing chart, Talos, capabilities and canary gates still apply. |
| Scanner Dockerfile/compiler/upstream runtime, patches and internal scanner image | [Explicit scanner release](Kubescape#reviewed-scanner-release). Renovate direct editing is disabled; candidate build and promotion own the tested artifact. |
| Grype mirror, startup image, lock, rollout annotation and rendered inventory | [Verified Grype refresh](Kubescape#grype-database-refresh). Never repair one image occurrence by hand. |
| Admission/CNI/storage, identity, Terraform, Home Assistant release lines and application majors | Independent human reviews; existing Cilium/manual and database-migration exclusions remain. |
| Security advisories | May bypass Monday scheduling. Owned scanner/database artifacts still use their qualification workflows; urgent discovery does not qualify an artifact or canary. |

Generated Gitea Linux/backup, WotLK/MoP, registration, MCP and SQL Server images were already excluded from Renovate promotion. Their upstream Dockerfile bases remain tracked where the owning workflow rebuilds/test-publishes them. The new exclusions are limited to scanner inputs and the verified Grype artifact; ordinary digest updates stay enabled.

## Following the first cycle

After the policy PR is accepted, regenerate/rebase #2195 once so it contains only eligible maintenance. Collect #2195's scanner runtime proposal and #2196's compiler proposal into one separately approved release. The [Home Assistant compatibility PR #2200](https://github.com/RovxBot/homelab-infra/pull/2200) carries #2021's image update with its reviewed patch. Restic #2197, Prowlarr #2198 and runner Ubuntu #2109 remain independent. Do not close, merge or rewrite bot branches automatically; preserve any advisory while transferring ownership.

The pinned Renovate 44.126.1 suite exercises real matching, precedence, branch generation and Adelaide scheduling. Its 23 November fixture is a deterministic regression, not fresh registry or production acceptance evidence. Check selection finishes independently of unit tests; the required gate still fails on tests, missing selection or a required job not executed. Workflow summaries identify failing stages and retain original logs for ambiguous download/compiler errors.
