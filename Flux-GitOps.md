# Flux GitOps

[Home](Home) / **Flux GitOps**

Flux is the Kubernetes deployment authority for `cooked-k8s`. Reviewed changes to the public `homelab-infra` repository's `main` branch become the cluster's desired state. Flux reconciles infrastructure and application resources; it is not responsible for hardware configuration, application databases or remote Terraform state.

| Property | Configuration |
| --- | --- |
| Source | GitHub `RovxBot/homelab-infra` |
| Entry point | `clusters/home` |
| Reconciliation model | Flux Kustomizations and HelmReleases |
| Secret decryption | SOPS with `flux-system/sops-age` |
| Change approval | Pull-request review and manual merge |

## Reconciliation flow

```mermaid
flowchart LR
    PR[Pull request] --> CI[CI validations]
    CI --> Main[GitHub main]
    Main --> Source[Flux GitRepository]
    Source --> Kustomize[Kustomizations]
    Kustomize --> Helm[HelmReleases / manifests]
    Helm --> API[Kubernetes API]
```

The cluster root composes separate infrastructure, Cilium, policy, namespace-defaults, Longhorn disk and application Kustomizations. Dependencies express required ordering; readiness must be confirmed independently of a successful Git merge.

## Changes and ownership

- Repository-managed manifests and Secrets are changed through Git rather than live `kubectl apply` or patching.
- Controller-specific version pins, image digests and supporting resources remain in the code that owns them.
- High-risk dependencies use isolated, reviewed updates instead of ordinary patch aggregation.
- SOPS data stays encrypted in Git. The bootstrap age identity is maintained outside the repository.
- In-cluster health checks and incident reports observe results; they do not automatically change the desired state.

A GitOps reconciliation can report Ready while an application's own backup, login flow or disaster recovery path has not been tested.

## Namespace onboarding

Namespaces that adopt the new defaults contract use a dedicated Flux Kustomization containing Namespace, LimitRange, ResourceQuota and NetworkPolicy. Consumer Kustomizations depend on that namespace bundle becoming Ready. Existing namespaces are not enrolled automatically.

The first `policy-check` bundle is a deployed validation of the contract. It uses prune-protected resources and an explicit lifecycle. Omitted source resources can remain orphaned rather than being silently deleted.

> [!IMPORTANT]
> Decommissioning a managed namespace requires separate reviewed steps: remove consumers, inspect workloads/PVCs and recovery dependencies, approve decommissioning, and only then retire protected resources. Do not treat deleting a manifest as approval to delete data.

Refer to the [namespace onboarding contract](https://github.com/RovxBot/homelab-infra/blob/main/infra/namespace-defaults/README.md) for exact checks, including `python3 scripts/ci/check_namespace_defaults.py`.

## Controller security

The Flux bootstrap uses digest-pinned controllers and tightens Kustomize boundaries, including disabled cross-namespace references and remote bases. The service account and repository write/merge permissions are privileged security boundaries because Flux can reconcile Roles, ClusterRoleBindings, workload identities and admission policies.

Flux does not install Talos configuration or apply OCI Terraform. Those are separate release and recovery authorities.

## Controller maintenance

`clusters/home/flux-system/gotk-components.yaml` is generated control-plane
material. It is deliberately excluded from Renovate's Flux manager. Renovate
continues to update Flux custom resources in `apps/`, `infra/` and `clusters/`,
but a Flux controller upgrade is a separate, reviewed maintenance change.

### Upgrade workflow

1. Select and review a Flux release, then generate a candidate bootstrap
   manifest in a temporary location with the same controller components as the
   current cluster.
2. Replace `gotk-components.yaml` only with that generated output. Keep the
   repository's `kustomization.yaml` patches and `gotk-sync.yaml` reviewable;
   do not fold local policy changes into generated controller YAML.
3. Retain an exact lowercase SHA-256 digest for every `ghcr.io/fluxcd/`
   controller image. The repository gate verifies this:

   ```bash
   python3 scripts/ci/check_flux_bootstrap_digests.py \
     clusters/home/flux-system/gotk-components.yaml
   ```

4. Render `clusters/home`, review the complete controller diff, and record a
   rollback plan in the pull request.
5. After merge, confirm every Flux Kustomization and HelmRelease is Ready
   before changing another control-plane component.

Never remove a controller digest merely to make a routine dependency update
easier. Regenerating the bootstrap manifest is a deliberate Flux maintenance
operation, not a Renovate update.

## Procedure provenance

Consolidated from [flux-bootstrap-maintenance](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/docs/runbooks/flux-bootstrap-maintenance.md) under [documentation cleanup PR](https://github.com/RovxBot/homelab-infra/pull/2314). These immutable sources preserve the original observations and rollback context; this documentation edit performs no deployment or new runtime qualification.

## Check reconciliation

```bash
flux get sources git -A
flux get kustomizations -A
flux get helmreleases -A
kubectl -n flux-system get pods
```

For a failing Kustomization, inspect its condition, observed revision and declared dependencies before attempting any manual reconciliation. Reconcile only when it is safe and the source revision is reviewed.

## Troubleshoot

| Symptom | Check |
| --- | --- |
| Old revision remains applied | GitRepository fetch and source revision |
| Kustomization is NotReady | Dependency, validation or admission error |
| HelmRelease fails | Chart readiness, release conditions, image pulls |
| Secret fails decryption | `sops-age` presence and encrypted recipient |
| Namespace defaults missing | Bundle ownership, readiness and live contract check |

## Related pages

- [[Kubernetes]] · [[SOPS and Secrets]] · [[Renovate]] · [[Identity and Access]]
- [Flux entry point](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home).
- [Flux upstream documentation](https://fluxcd.io/flux/).
