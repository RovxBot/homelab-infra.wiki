
# Flux GitOps

[Home](Home) / [Cluster Architecture](Cluster-Architecture) / **Flux GitOps**

## Overview

**Flux CD** manages the desired state of `cooked-k8s` using GitOps.

Infrastructure and application configuration is stored in GitHub. Flux monitors the repository and reconciles changes into Kubernetes automatically.

| Property | Configuration |
| :--- | :--- |
| GitOps Controller | Flux CD |
| Repository | [homelab-infra](https://github.com/RovxBot/homelab-infra) |
| Branch | `main` |
| Cluster Entry Point | `clusters/home` |
| Deployment Tools | Kustomize, Helm |
| Secrets | SOPS / age |
| Reconciliation | Automatic |
| Resource Pruning | Enabled on managed Kustomizations |

> [!IMPORTANT]
> Git is the source of truth. Changes made directly to Flux-managed Kubernetes resources may be overwritten during reconciliation.

## Architecture

Flux connects the repository to Kubernetes through several controllers.

```text
GitHub: homelab-infra
         |
         v
   Source Controller
         |
         v
 Kustomize Controller
         |
    +----+----+
    |         |
    v         v
Manifests   HelmRelease
    |         |
    |         v
    |    Helm Controller
    |         |
    +----+----+
         |
         v
    Kubernetes
```

### Flux Components

| Component | Responsibility |
| :--- | :--- |
| Source Controller | Retrieves Git and chart sources |
| Kustomize Controller | Renders and applies manifests |
| Helm Controller | Installs and manages Helm releases |
| Notification Controller | Flux event and notification handling |

### Controller Security

| Control | Configuration |
| :--- | :--- |
| Cross-namespace Kustomization references | Disabled |
| Remote Kustomize bases | Disabled |
| Pod Security Admission | Restricted |
| Controller Images | Digest pinned |
| Git Source Authentication | Anonymous public repository read |

These settings reduce external configuration dependencies and restrict Flux's Kustomize reconciliation boundaries.

GitOps repository access forms part of the cluster's privileged access boundary. Flux can reconcile RBAC definitions and infrastructure resources, so repository write permissions, branch protection and pull request review are security-critical controls.

See [[Kubernetes RBAC]].

## Repository Structure

Flux bootstraps from `clusters/home` and manages the remaining infrastructure and applications.

```text
homelab-infra/
|
+-- clusters/
|   +-- home/
|       +-- flux-system/
|       +-- infrastructure/
|       +-- apps/
|
+-- infra/
+-- apps/
+-- secrets/
```

| Directory | Purpose |
| :--- | :--- |
| `clusters/home/flux-system/` | Flux controllers and bootstrap |
| `clusters/home/infrastructure/` | Infrastructure reconciliation definitions |
| `clusters/home/apps/` | Application reconciliation definitions |
| `infra/` | Platform component manifests |
| `apps/` | Application configuration |
| `secrets/` | Encrypted Kubernetes secrets |

> [!NOTE]
> Flux Kustomizations define what to reconcile and where to find it. Ordinary Kustomize `kustomization.yaml` files define which resources are rendered together.

## Reconciliation

Flux periodically checks for changes and ensures cluster resources match Git.

| Resource | Configured Interval |
| :--- | :--- |
| Git Repository Source | 1 minute |
| Root Flux Kustomization | 10 minutes |
| Infrastructure | 10 minutes |
| Most Applications | 5 minutes |
| Selected Applications | 10 minutes |
| Helm Releases | Per-release configuration |

Reconciliation can also be triggered by source changes or requested manually.

### Configuration Rollouts

Some workloads use Kustomize-generated ConfigMaps with content-based names. Changes to these configurations update the Deployment's ConfigMap reference and trigger a controlled rollout.

Cloudflared uses this approach to apply tunnel routing changes without requiring manual connector restarts.

### Deployment Dependencies

Some components must become ready before dependent components reconcile.

Examples from the cluster:

```text
Infrastructure
    |
    +-- Cilium
    |
    +-- Longhorn Node Disks
    |
    +-- Gitea
    |     |
    |     +-- Gitea Runners
    |
    +-- Kyverno Policies
          |
          +-- GPU Operator
          +-- Kubescape
          +-- Home Assistant
```

These relationships use Flux's `dependsOn` configuration.

> [!IMPORTANT]
> A failed dependency can prevent downstream Kustomizations from reconciling. Investigate the first failing dependency instead of repeatedly restarting dependent applications.

## Helm Management

Flux manages Helm deployments using `HelmRelease` resources.

Examples include:

- Cilium
- Longhorn
- Kyverno
- Gitea
- Gatus
- NVIDIA GPU Operator

Helm versions, values, and upgrade behaviour are defined in Git.

> [!WARNING]
> Helm upgrade and rollback behaviour varies by release. Critical components such as Cilium and Longhorn have specific recovery policies and must not be treated as ordinary application updates.


### Verified OCI Sources

Critical components can use signed, digest-pinned OCI artifacts instead of conventional Helm repositories.

Cilium uses Flux OCIRepository verification with keyless Cosign signatures, validating the upstream publisher identity before deployment.

See [[Cilium]] for the implementation.

## Secrets Management

Flux decrypts SOPS-encrypted Kubernetes manifests using the `sops-age` bootstrap Secret in the `flux-system` namespace.

The private age identity is maintained outside the public repository and retained through independent encrypted recovery material.

See [[SOPS and Secrets]] for encryption, credential rotation and recovery procedures.

## Deployment Workflow

Normal changes follow a review-and-merge process.

1. Create a branch from `main`.
2. Modify the relevant manifests.
3. Open a pull request.
4. Complete the applicable GitHub Actions checks.
5. Review and merge the change.
6. Verify Flux reconciliation and workload health.

### External Infrastructure

Flux manages Kubernetes resources, not external cloud infrastructure.

Oracle Cloud resources are managed separately through Terraform and HCP Terraform. Merging an OCI configuration change triggers a Terraform plan, while applying the change requires a deliberate manual workflow.

See [[Oracle Cloud Infrastructure]].


## Namespace Onboarding

New namespaces can opt into a reviewed, Flux-owned namespace defaults bundle.

| Resource | Purpose |
| :--- | :--- |
| Namespace | Ownership, admission and PSA metadata |
| LimitRange | Default container requests and limits |
| ResourceQuota | Namespace resource ceilings |
| NetworkPolicy | Declared ingress and egress boundaries |

Enrollment requires a complete reviewed Git change and a dedicated Flux Kustomization. Adding a bootstrap label alone does not enable namespace defaults.

The namespace Kustomization must become Ready before dependent workloads reconcile.

The `policy-check` namespace provides a deployed, non-production-consumer validation of this contract.

### Lifecycle Protection

Managed default resources use prune protection. Namespace removal requires a separately reviewed decommissioning process that accounts for workloads, storage and backup dependencies.

Accidental removal of a source manifest must not be interpreted as approval to delete associated infrastructure.

> [!IMPORTANT]
> The NetworkPolicy default-deny specification is declarative only. Production Cilium still uses `policyEnforcementMode: never`; it does not actively enforce these traffic restrictions.

See [[Kubernetes]], [[Cilium]] and the [namespace onboarding contract](https://github.com/RovxBot/homelab-infra/blob/main/infra/namespace-defaults/README.md).

### CI Validation

The repository uses change-aware checks, including:

| Check | Purpose |
| :--- | :--- |
| Kustomize | Manifest rendering |
| Kubeconform | Kubernetes schema validation |
| Kyverno | Policy checks |
| Gitleaks | Secret detection |
| Actionlint | GitHub Actions validation |
| Terraform | Infrastructure validation |

The main `Repo Checks` workflow runs on pull requests, with a full scheduled audit every Monday.

> [!NOTE]
> CI validates proposed changes but does not deploy them. Flux deploys the desired state after changes reach `main`.

See [[CI and GitHub Actions]] and [[Renovate]].

## Resource Ownership and Pruning

Many Flux Kustomizations use:

```yaml
spec:
  prune: true
```

This allows Flux to remove resources that are no longer present in the declared configuration.

Some resources have explicit pruning protections where deletion would be unsafe.

> [!WARNING]
> Removing a resource from Git can cause Flux to delete the live Kubernetes object. Before removing StatefulSets, PVCs, namespaces, or critical infrastructure, review pruning behaviour, retention settings, and recovery requirements.

Direct changes to live resources are reserved for documented emergency recovery procedures.

## Operations

### Check Reconciliation

```bash
# Git source health
flux get sources git -A

# Kustomization status
flux get kustomizations -A

# Helm release status
flux get helmreleases -A

# Detailed reconciliation status
kubectl -n flux-system get kustomizations
```

### Request Reconciliation

```bash
# Reconcile the root configuration
flux reconcile kustomization flux-system --with-source

# Reconcile infrastructure
flux reconcile kustomization infrastructure --with-source

# Reconcile a specific application
flux reconcile kustomization apps-gitea --with-source
```

> [!IMPORTANT]
> Manual reconciliation does not bypass dependency checks, admission policies, or failed health gates. Resolve the underlying problem before retrying.

### Suspend and Resume

Flux supports temporarily suspending reconciliation during controlled maintenance.

```bash
# Suspend an application
flux suspend kustomization apps-gitea

# Resume reconciliation
flux resume kustomization apps-gitea
```

> [!WARNING]
> Suspension is an operational maintenance tool, not a permanent configuration change. Record the reason, understand any GitOps-managed suspend setting, and confirm reconciliation resumes after maintenance.

## Flux Controller Upgrades

Flux controller upgrades are handled separately from routine dependency updates.

The generated bootstrap manifest is maintained at:

`clusters/home/flux-system/gotk-components.yaml`

Controller images are pinned by SHA-256 digest, and CI validates those pins.

> [!IMPORTANT]
> Do not manually edit generated Flux controller manifests or remove image digests to force an upgrade. Regenerate the bootstrap components, review the changes, and validate them before deployment.

See [[Cluster Maintenance]].

---

## Related Documentation

- [[Cluster Architecture]]
- [[Kubernetes]]
- [[SOPS and Secrets]]
- [[CI and GitHub Actions]]
- [[Renovate]]
- [[Cluster Maintenance]]
- [[Troubleshooting Guide]]

**Source:** [Flux configuration](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home)
