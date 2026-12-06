# Namespace onboarding

[Home](Home) / [Kubernetes](Kubernetes) / **Namespace Onboarding**

New application namespaces can opt into a reviewed, Flux-owned set of Kubernetes defaults. The goal is to make namespace ownership and workload readiness explicit, without allowing admission automation to create or delete application environments implicitly.

| Property | Current design |
| --- | --- |
| Owner | Flux and the reviewed GitOps repository |
| Opt-in | Complete, reviewed Git change; never label-only |
| Default resources | Namespace, LimitRange, ResourceQuota, NetworkPolicy |
| Dependency | Namespace Kustomization Ready before workloads reconcile |
| Reference implementation | `policy-check` namespace and consumer |
| Decommission | Separately approved, protected lifecycle |

> [!NOTE]
> The `policy-check` bundle is the demonstrated example. Existing application namespaces are **not** automatically enrolled. Admission-policy migration stages remain separately controlled; do not infer their activation from the existence of manifests.

## Architecture

```mermaid
flowchart TD
    PR[Reviewed Git pull request] --> CI[CI: render and validate complete bundle]
    CI --> Source[Flux source]
    Source --> NS[Namespace Kustomization]
    NS --> Defaults[Namespace + LimitRange + ResourceQuota + NetworkPolicy]
    NS -->|Ready dependency| App[Application Kustomization]
    App --> Pods[Application workloads]
```

The namespace bundle and consuming workloads use different Flux Kustomizations. The namespace owner reconciles its complete set of defaults first; workload controllers depend on its Ready condition. This ordering avoids treating one observed namespace event as proof that quota, limits, and network intent are already present.

The default resource specifications are defined in [`infra/namespace-defaults/base`](https://github.com/RovxBot/homelab-infra/tree/main/infra/namespace-defaults/base). An overlay supplies the namespace identity and reviewed metadata. A separate Flux Kustomization owns **exactly four objects** and uses `wait: true`, `prune: true`, and `deletionPolicy: Orphan`.

## Onboard a namespace

1. **Assess eligibility.** Review application architecture, storage, backup, identity, workload security, expected resource consumption and owner. Do not automatically enroll existing or system namespaces.
2. **Create an overlay.** Use the reviewed base and set the intended namespace name. Preserve the required owner metadata and Pod Security Admission labels. Restricted PSA is the default; exceptions require security review.
3. **Declare the bundle owner.** Add a `namespace-<name>` Flux Kustomization with a label identifying the namespace and a source containing only the Namespace, LimitRange, ResourceQuota and NetworkPolicy.
4. **Declare dependencies.** Every workload Flux Kustomization targeting that namespace, including HelmRelease target namespaces, must explicitly `dependsOn` the namespace owner.
5. **Review and validate.** Run the repository validator, inspect the Kustomize rendering and pass CI. Merge only after the configuration and resource ceilings are approved.
6. **Observe reconciliation.** Confirm that the namespace bundle is Ready before the first consumer reconciles. Check all four objects, quota capacity and PSA metadata before deploying stateful workloads.

```bash
python3 scripts/ci/check_namespace_defaults.py
flux get kustomizations -A
kubectl get namespace policy-check --show-labels
kubectl -n policy-check get limitrange,resourcequota,networkpolicy
```

The `policy-check` commands are read-only examples. Substitute the reviewed namespace only after its bundle has been merged. The [onboarding contract](https://github.com/RovxBot/homelab-infra/blob/main/infra/namespace-defaults/README.md) is the authoritative step-by-step specification.

### MCP server onboarding

The staged Kubernetes MCP bundle is the first Talos production reference. Each server supplies a scoped workload identity, SOPS inputs, trusted certificate and endpoint-specific Cilium rules. Qualify the exact tunnel route, portal mapping, tool catalog and monitoring as part of promotion. [Staged production reference](https://github.com/RovxBot/homelab-infra/pull/2438)

## Ownership and security boundaries

The native admission safeguards and CI gates are designed to reject partial enrollment, incomplete default bundles and unauthorised changes to protected resources. Kubernetes does not perform a single atomic admission transaction across the four objects: CI establishes source completeness; Flux establishes observed readiness.

The bundle's NetworkPolicy states intended traffic boundaries, **not active isolation**. Production Cilium remains configured with `policyEnforcementMode: never`. Do not assume a default-deny rule isolates the workload, or enable enforcement as part of ordinary onboarding. See [[Cilium]] and [[Kubernetes RBAC]].

Namespace onboarding does not replace workload-specific credentials, Secrets, storage configuration or application admission requirements. Avoid adding permissions or quota increases just to make an invalid workload pass.

## Operate and decommission

For routine checks, inspect the Flux owner, Kubernetes defaults and current resource pressure:

```bash
kubectl -n flux-system get kustomizations.kustomize.toolkit.fluxcd.io
kubectl -n policy-check describe resourcequota
kubectl -n policy-check get limitrange,networkpolicy
```

An enrolled namespace should remain managed by its dedicated Flux source. Prune protection and `Orphan` deletion policy are safeguards against accidental deletion, **not instructions to delete the namespace manually**.

To retire a namespace, first identify all dependent workloads, PVCs, retained data, application recovery requirements, external routes and credential ownership. Use a separately reviewed and observed decommission plan, with explicit approval for data destruction and namespace retirement. Do not remove labels, finalizers, default resources or orphaned data to manufacture a successful deletion.

| Symptom | First investigation |
| --- | --- |
| Consumer Flux resource is blocked | Namespace owner readiness and `dependsOn` names |
| CI rejects onboarding | Missing defaults, metadata, ownership or dependency |
| Pod cannot schedule | Quota, LimitRange defaults, actual node capacity and PSA |
| Expected network denial does not occur | Cilium enforcement is intentionally disabled |
| Namespace objects persist after source removal | Prune protection and deliberate decommission contract |
| Admission rejection | Review the active policy phase and admission result; do not bypass safeguards |

## Migration history and qualification

[Task 21 acceptance](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/migration/kyverno/evidence/task21/deployment.json) records the completed chart 3.10.0/application 1.20.0 cutover and its four-scenario qualification. This is a historical receipt, not a fresh health or security-project acceptance claim. [ADR 0003](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0003-flux-namespace-defaults.md) and the retained exception decisions remain the accepted migration record.

[PR #2317](https://github.com/RovxBot/homelab-infra/pull/2317) merged at `da02180ea9948b03c2d0769f8d9f0b6337d547f4`, retiring the abandoned CEL generator and completed activation replay tooling. [Fresh isolated qualification](https://github.com/RovxBot/homelab-infra/actions/runs/45764926094) passed all four mandatory scenarios and the aggregate on exact head `24e380b606003bc1284392cd9223a2a953c56043`, as recorded in the [batch 4 guidance](https://github.com/RovxBot/homelab-infra/issues/2293#issuecomment-7184289038). Its [historical activation reference](https://github.com/RovxBot/homelab-infra/blob/24e380b606003bc1284392cd9223a2a953c56043/migration/kyverno/activation/README.md) links the exact original patches/helpers and acceptance receipts. Production policy and admission behavior are unchanged.

For qualification, use the [isolated deployment workflow](https://github.com/RovxBot/homelab-infra/actions/workflows/kyverno-cel-rehearsal.yml) on the exact proposed head and leave scenarios blank to run all four mandatory scenarios: namespace lifecycle, production sequence, mutation and validation. Verify the run's head SHA matches the PR. For older refs that expose `reuse_validation`, explicitly set it to `false` and select the proposed chart explicitly rather than relying on the historical manual defaults. Preserve the freeze fixture, legacy namespace bootstrap fixture, migration inventory and policy identity gates. Replay of the completed activation patches is not a current namespace operation.

[PR #2318](https://github.com/RovxBot/homelab-infra/pull/2318) merged at `86f6e1ddb92739ed78b3e16698cff4e309f8651b`, making fresh validation the only qualification path. Omit the removed `reuse_validation` workflow input; an explicit old request is rejected, and direct `REUSE_VALIDATION=true` requests fail explicitly. Leave chart blank to resolve the proposed HelmRelease chart, or supply an exact chart. Every validation run executes baseline legacy/CEL and proposed CEL admission, runner and reporting contracts. [Full isolated run 45767966697](https://github.com/RovxBot/homelab-infra/actions/runs/45767966697) passed all four scenarios and the aggregate on exact head `cbcb35676e935abd6eebbe654ac3c2b011a60780`, as accepted in the [batch 5 guidance](https://github.com/RovxBot/homelab-infra/issues/2293#issuecomment-7184749821). This qualification receipt does not establish current production or security-project acceptance.

[PR #2319](https://github.com/RovxBot/homelab-infra/pull/2319) proposes the final directory restructure on exact head `059f65630461e063623a2e031b2a2d830ca10ee7`. On that head, production CEL policies/exceptions and the policy map are in [infra/kyverno-policies](https://github.com/RovxBot/homelab-infra/tree/059f65630461e063623a2e031b2a2d830ca10ee7/infra/kyverno-policies), active qualification/trust tooling and its private-snapshot audit helper are in [scripts/ci/kyverno](https://github.com/RovxBot/homelab-infra/tree/059f65630461e063623a2e031b2a2d830ca10ee7/scripts/ci/kyverno), and isolated namespace examples/freeze are under its `fixtures/` directory. Historical evidence and activation/exception decisions are in [docs/kyverno](https://github.com/RovxBot/homelab-infra/tree/059f65630461e063623a2e031b2a2d830ca10ee7/docs/kyverno). The [relocation receipt](https://github.com/RovxBot/homelab-infra/blob/059f65630461e063623a2e031b2a2d830ca10ee7/docs/kyverno/relocation.json) maps all 58 original tracked files and records local render/regression checks. Historical payloads, original recorded paths, hashes and immutable archive URLs remain unchanged; they describe the original runs rather than the new structure.

The [qualification contract on the proposed head](https://github.com/RovxBot/homelab-infra/blob/059f65630461e063623a2e031b2a2d830ca10ee7/scripts/ci/kyverno/README.md) retains artifact trust, generated-file reproducibility, legacy/CEL policy identity, PSA, lifecycle/upgrade/rollback and fail-closed aggregate gates. Live Flux Kustomization names, paths and prune boundaries are unchanged. The approved publisher path-string maintenance changes only the shared generated ConfigMap hash and normal references in the three publishers; verify their continued operation after merge. No security-project behavior change is included.

[Full isolated qualification run 45771645228](https://github.com/RovxBot/homelab-infra/actions/runs/45771645228) was dispatched with blank chart/scenarios and no reuse on exact PR #2319 head `059f65630461e063623a2e031b2a2d830ca10ee7`; dispatch metadata confirms that SHA. All four fresh scenarios, aggregate and required CI results remain pending for ChatGPT. Independent review, merge, Flux reconciliation acceptance and publisher verification are still required; do not treat the restructure as deployed or close #2293 yet. Rollback is a focused PR revert through Flux. Private audit snapshots/findings remain private, and #2133/#2139 remain independent.

## Related pages

- [[Kubernetes]] · [[Flux GitOps]] · [[Cilium]] · [[Identity and Access]]
- [[Cluster Maintenance]] · [[Architecture Decisions]]
- [Namespace onboarding contract](https://github.com/RovxBot/homelab-infra/blob/main/infra/namespace-defaults/README.md) · [Accepted ADR 0003](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0003-flux-namespace-defaults.md)
