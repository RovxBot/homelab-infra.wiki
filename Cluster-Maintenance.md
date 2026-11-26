# Cluster maintenance

[Home](Home) / **Cluster Maintenance**

Maintenance on `cooked-k8s` is deliberate, one fault domain at a time. The cluster has eight Talos nodes, three control-plane members and replicated Longhorn storage; a normal rolling change must preserve Kubernetes API quorum, Pod networking, healthy storage replicas and a verified recovery path.

## Before any change

For Talos, Kubernetes, Cilium, Flux, Longhorn or physical-node maintenance:

1. Check current Flux reconciliation and confirm no unrelated rollout is failing.
2. Confirm all expected nodes are Ready and Cilium is healthy across the cluster.
3. Verify Longhorn volume robustness, disk schedulability and replica placement.
4. Check current off-site backups and any operation-specific recovery freshness requirement.
5. Identify the maintenance node, active applications, attached volumes and running CI/backup jobs.
6. Record an explicit stop condition and rollback/recovery boundary in the change or PR.

Run the existing **read-only** platform health gate:

```bash
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"
export TALOSCONFIG="$HOME/.config/talos/cooked-k8s/talosconfig-entra"

./scripts/cilium-primary-health.sh
./scripts/cilium-primary-health.sh --node metal4
```

The node-specific call reports additional Longhorn replica/attachment load. Replace `metal4` with the actual selected node. These commands do not drain, reboot or change workloads.

> [!CAUTION]
> Stop if any node is unexpectedly NotReady, Flux is unhealthy, a volume is degraded, a replica is rebuilding, required backup evidence is missing, or remaining nodes cannot safely host the affected workloads. Do not turn a degraded cluster into a planned maintenance window.

## Maintenance boundaries

| Change | Main safety requirement |
| --- | --- |
| Control-plane Talos / Kubernetes | Preserve etcd quorum and API accessibility; one control plane at a time |
| Worker Talos / reboot | Check workload relocation, volume attachments and host network state |
| Cilium | Preserve primary Geneve dataplane and one-at-a-time agent rollout |
| Longhorn manager | Follow supported version order and avoid automated destructive rollback |
| Longhorn volume engines | Serial native engine upgrades; fresh successful remote source snapshots |
| Flux controllers | Review regenerated bootstrap pins and reconciliation dependencies |
| Gitea runners / build toolchains | Drain active jobs and preserve runner registrations |
| Stateful applications | Validate independent backup and application-specific restore path |

Cilium remains the primary CNI using Geneve; kube-proxy remains enabled, and NetworkPolicy enforcement remains intentionally `never`. Never reactivate Flannel or historical dual-overlay migration steps as routine repair. Any Cilium upgrade must be validated against the [Cilium health gate](Cilium#health-gate).

## Node and storage maintenance

Do not use a generic `kubectl drain` command as the first action. Review node-specific Longhorn replica placement, RWO/RWX attachments, PodDisruptionBudgets, critical controllers and resource capacity, then use the accepted procedure for the affected node. Control-plane taints and Talos-generated machine configuration are part of the supported design.

Longhorn changes need independent storage gates. For guarded engine upgrades the required off-site backup must be completed, error-free and derived from a snapshot captured within the preceding **24 hours**. Upgrade **one volume at a time**, then verify engine/replica convergence and application health. Do not delete replica files, storage identities or PVCs to clear an inconsistent upgrade.

Read the [Longhorn engine upgrade runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-engine-upgrades.md) and [pre-maintenance backup runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/longhorn-volume-backups.md) before initiating changes.

The [pending pre/post-upgrade backup consolidation](Longhorn-Maintenance#manual-recovery-captures) provides the proposed reusable manual capture procedure and immutable original examples. Require the pre-maintenance recovery gates before changes and full version/process/RWX convergence before a post-upgrade capture; historical examples do not establish completed backups or restores.

## Changes managed through GitOps

Use a reviewed PR for Flux-owned resources. After merge, verify the intended Git revision and the relevant HelmRelease/Kustomization conditions. A live `kubectl patch` that is overwritten by Flux is not a durable fix and can interfere with controlled recovery.

```bash
flux get kustomizations -A
flux get helmreleases -A
kubectl get nodes
kubectl -n longhorn-system get volumes.longhorn.io
```

Before upgrading Flux itself, consult the [Flux controller maintenance procedure](Flux-GitOps#controller-maintenance). Avoid uncontrolled controller digest changes and keep the reviewed recovery source available.

## After maintenance

Require all affected nodes, Cilium agents, Flux resources and Longhorn replicas to be healthy again before starting another node or component. Validate at least one representative application's network and storage path, plus the service-specific health check. Observe Gatus and GitHub incidents long enough to distinguish transient recovery from stable success.

Record what changed, the Git revision, observed test results and any remaining limitations. Do not resolve an incident based only on a successful command or an isolated short healthy interval.

## Troubleshoot and recover

| Symptom | First action |
| --- | --- |
| Node advertises wrong IP | Stop rollout; use private Talos inventory and kubelet node-IP procedure |
| Cilium peers unhealthy | Validate management addressing, CNI and Geneve reachability |
| PVC cannot attach | Check CSI, iSCSI, Longhorn replica and node health |
| Flux dependency blocks | Identify the earliest unhealthy owner; avoid forced reconciliation loops |
| Service unavailable after reboot | Check Pod scheduling, mounts and application logs |
| Rollout stopped halfway | Preserve state and follow component-specific forward recovery |

## Related pages

- [[Talos Linux]] · [[Kubernetes]] · [[Cilium]] · [[Longhorn]] · [[Flux GitOps]]
- [[Backup and Recovery]] · [[Disaster Recovery]] · [[Monitoring and Alerts]]
