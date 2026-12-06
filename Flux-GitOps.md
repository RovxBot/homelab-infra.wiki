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

### Bootstrap network policies

The generated bootstrap NetworkPolicies provide namespace-wide egress, intra-namespace ingress, metrics ingress and notification ingress. Their allowances are additive. The candidate policies are outside production Flux composition. A future cutover must first prove cold source access, artifact delivery, API and event paths and then retire the generated policies through the bootstrap overlay. Keep the policy owner downstream of bootstrap and verify rollback from a workstation using direct Kubernetes and Talos access. [Flux policy review](https://github.com/RovxBot/homelab-infra/pull/2425) · [Disaster recovery rehearsal](Disaster-Recovery#network-policy-rollback-rehearsal)

### Admission connectivity

Kyverno admission and cleanup each receive API server calls on Service TCP 443, translated to backend TCP 9443. Kyverno maintains the CA and serving Secrets, and the API server trusts the configured webhook CA bundles. The policy candidates are outside production Flux composition. Before isolating a webhook, qualify the source identity from each control plane, verify kubelet probes and certificate rotation, and rehearse direct rollback with Flux and DNS unavailable. [Kyverno policy review](https://github.com/RovxBot/homelab-infra/pull/2426)

On 6 December 2026 ACDT, Flux converged on `64aa6c093b240c90aed56dfefbd55fb05d9aba44`. All 35 active Kustomizations and nine HelmReleases were Ready at current generation. All eight Flux and Kyverno candidate policies were absent from the cluster, and Cilium enforcement was `never`. The cold-source and enforcing admission tests remain pending. [Tracking and acceptance](https://github.com/RovxBot/homelab-infra/issues/2350)

## Procedure provenance

Consolidated from [flux-bootstrap-maintenance](https://github.com/RovxBot/homelab-infra/blob/4468df762841f1341d1e1061f25f0e0b29da67e0/docs/runbooks/flux-bootstrap-maintenance.md) under [documentation cleanup PR](https://github.com/RovxBot/homelab-infra/pull/2314). These immutable sources preserve the original observations and rollback context; this documentation edit performs no deployment or new runtime qualification.

## cert-manager installation and recovery

The `cert-manager` Flux Kustomization installs the pinned official OCI chart in a Restricted namespace after infrastructure and Kyverno policies are Ready. The v1.20.5 controller installation was accepted on 4 December 2026. The chart retains its six CRDs on uninstall. The cert-manager controller has chart-provided cluster-wide certificate and Secret permissions. Restrict issuance configuration to trusted GitOps owners and scope each DNS credential to its validation zone. [Installation review](https://github.com/RovxBot/homelab-infra/pull/2397) · [Live acceptance](https://github.com/RovxBot/homelab-infra/issues/2389#issuecomment-7407707647)

1. Before merging an installation or upgrade, verify the OCI signature and matching chart and five image pins, fresh image scans, supported Kubernetes versions, admission and CRD checks, Flux dependency readiness, and scheduling headroom. For an initial installation, check for competing cert-manager resources and existing CA-injection targets.
2. After the reviewed merge, verify the root and child Flux revisions. Check the OCIRepository and HelmRelease Ready conditions, source artifact digest, and running image IDs against the reviewed index and platform digests. Check that all three Deployments are Available and inspect restarts and scheduling errors. The Helm startup API hook exercises server-side dry run. Helm normally removes the Job after success.
3. Check that the six CRDs are Established and serve and store v1. Verify a Ready webhook EndpointSlice and match both admission CA bundles to the current webhook CA. Run `cmctl check api --wait=2m` against the target context. Inspect recent events for TLS, injection, or admission errors. At initial install, confirm all six issuance resource lists are empty. Check that legacy MCP availability and authentication and existing admission remain healthy.
4. If installation times out, CA injection or the API check fails, or admission or legacy MCP regresses, use a reviewed Git rollback. When the HelmRelease exists, remove its resource entry from `infra/cert-manager/kustomization.yaml`, keeping the Namespace and OCI source. Let the child reconcile and prune so Helm can uninstall. Verify removal of the HelmRelease, Deployments, Service, and both cert-manager webhook configurations. Confirm that the six CRDs and Namespace remain and existing admission and MCP are healthy. Suspend the child in Git before restoring the staged HelmRelease entry. If no HelmRelease was created, suspend the child in Git to stop the attempt. A suspended child leaves an already installed release running.

Use separate Flux phases for an approved consumer's namespace and SOPS credential, Issuer, and Certificate. Gate the Issuer on credential and controller readiness, the Certificate on Issuer readiness, and consumers on both Certificate readiness and the expected Secret. Preserve CRDs, consumer namespaces, and generated Secrets during incident recovery. Keep access-controlled encrypted backups of the Flux age identity and any required ACME account keys and TLS keypairs. For recovery, restore Flux dependencies and the webhook first, decrypt the reviewed owner inputs, and restore any still-valid uncompromised keys to their expected namespaces and names. Qualify staging before ordering an unproven replacement.

The reviewed cert-manager connectivity candidates and staging test fixture are outside production Flux. The controller and startup hook use the Kubernetes API. Webhook ingress stays non-isolating pending qualification of each control-plane origin. ACME and Cloudflare use HTTPS. The current DNS-01 self-check uses recursive discovery and direct authoritative queries. The candidates and fixture were absent at the 6 December 2026 ACDT post-merge check. [Connectivity preparation](https://github.com/RovxBot/homelab-infra/pull/2428) · [Pilot qualification](Cloudflare-Tunnel#production-and-pilot-gates)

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
