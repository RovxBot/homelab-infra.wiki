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

The Kubernetes, Gitea and Zabbix MCP upstreams use dedicated workload identities, encrypted inputs, trusted origin certificates and endpoint-specific Cilium policy. Verify OAuth, the permitted connector path, direct-origin denial and the expected tool profile before publishing an upstream. [Cloudflare MCP Portals](Cloudflare-MCP-Portals)

## Ownership and security boundaries

The native admission safeguards and CI gates are designed to reject partial enrollment, incomplete default bundles and unauthorised changes to protected resources. Kubernetes does not perform a single atomic admission transaction across the four objects: CI establishes source completeness; Flux establishes observed readiness.

Production Cilium uses `policyEnforcementMode: default`. Review the bundle’s policy as an active traffic boundary once Flux applies it. Verify the selected endpoints, allowed dependencies and denied paths before onboarding consumers. See [[Cilium]] and [[Kubernetes RBAC]].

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
| Expected network denial does not occur | Applied policy, matching Pod labels and traffic direction |
| Namespace objects persist after source removal | Prune protection and deliberate decommission contract |
| Admission rejection | Review the active policy phase and admission result; do not bypass safeguards |

## Admission policy

[Kyverno production policies](https://github.com/RovxBot/homelab-infra/tree/main/infra/kyverno-policies) define the workload policies and exceptions. The [qualification workflow](https://github.com/RovxBot/homelab-infra/actions/workflows/kyverno-cel-rehearsal.yml) exercises namespace lifecycle, production sequence, mutation and validation before admission changes. Check runtime policy inventory and exception expiry in [monitoring and alerts](Monitoring-and-Alerts#private-dns-and-security-monitoring).

## Related pages

- [[Kubernetes]] · [[Flux GitOps]] · [[Cilium]] · [[Identity and Access]]
- [[Cluster Maintenance]] · [[Architecture Decisions]]
- [Namespace onboarding contract](https://github.com/RovxBot/homelab-infra/blob/main/infra/namespace-defaults/README.md) · [Accepted ADR 0003](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0003-flux-namespace-defaults.md)
