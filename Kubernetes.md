# Kubernetes

[Home](Home) / **Kubernetes**

Kubernetes orchestrates applications and platform services across the eight Talos nodes. Flux manages Kubernetes desired state; the Kubernetes API authenticates normal administrators through Microsoft Entra OIDC and applies RBAC to authorise operations.

| Property | Current design |
| --- | --- |
| Cluster | `cooked-k8s` |
| Nodes | Three control plane, five workers |
| Operating system | Talos Linux |
| CNI | Cilium with Geneve overlay |
| Services | kube-proxy retained |
| Persistent storage | Longhorn CSI and selected external NFS |

## How the cluster is organised

The control plane manages Kubernetes API, scheduling and cluster state. Worker nodes execute application workloads; infrastructure DaemonSets and Longhorn processes also run on eligible control-plane nodes.

Namespace and workload ownership are reviewed in Git. A reconciled manifest is not a guarantee of a healthy application: readiness, available replicas, storage and downstream dependencies must also be checked.

## Namespace onboarding

A reviewed opt-in contract allows Flux to manage four namespace defaults together: Namespace, LimitRange, ResourceQuota and NetworkPolicy. Consumer Flux Kustomizations wait for the namespace bundle's readiness before applying workloads.

The `policy-check` namespace is the verified example. Label-only enrolment is unsupported, and lifecycle/prune protections require a reviewed decommission sequence. Existing namespaces are **not** implicitly migrated to this contract.

> [!IMPORTANT]
> Cilium runs with `policyEnforcementMode: default`. An applied policy can isolate the selected Pod in the specified direction. Verify live selectors and allowed paths before relying on a policy.

The [namespace onboarding contract](https://github.com/RovxBot/homelab-infra/blob/main/infra/namespace-defaults/README.md) owns the exact bundle and validation procedure. See [[Flux GitOps]].

## Security boundaries

Normal human access uses three Entra application roles mapped to Kubernetes RBAC. Workload controllers use dedicated ServiceAccounts. PSA and Kyverno provide preventive controls; StackRox Central and Scanner V4 provide the separate assessment platform. See [[StackRox]] for active capabilities.

The operator role is privileged in practice: `pods/exec`, attach and port-forwarding can expose application credentials even without direct Secret API permissions. See [[Kubernetes RBAC]] and [[Identity and Access]].

## Storage and availability

The default `longhorn` StorageClass normally provisions three replicated copies with a `Delete` reclaim policy. Gitea uses a dedicated retention-oriented class; external NFS mounts are independently managed and backed up through their own processes.

For control-plane or node work, verify healthy Longhorn replicas and suitable disk headroom, in addition to Kubernetes node readiness. [[Longhorn]] is the authoritative storage guide.

## Check cluster health

```bash
kubectl get nodes
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get deployment,statefulset -A
kubectl get pvc -A
kubectl get events -A --sort-by=.lastTimestamp
flux get kustomizations -A
```

The filtered Pods command can also show successfully completed Jobs; investigate actual conditions and restarts instead of assuming every non-Running entry is a fault. Compare ready replicas with desired counts and verify all expected Flux Kustomizations are Ready.

## Troubleshoot

| Symptom | First check | Related topic |
| --- | --- | --- |
| User receives HTTP 401/403 | OIDC token versus RBAC decision | [[Microsoft Entra ID]], [[Kubernetes RBAC]] |
| Pod cannot start | Events, admission rejection, image and volume mount | [[Identity and Access]] |
| PVC remains Pending | Storage class and replica scheduling | [[Longhorn]] |
| Service unreachable | Endpoints, Service, Cilium and edge route | [[Network Architecture]] |
| Git state does not appear | Flux source, dependencies and reconciliation | [[Flux GitOps]] |

## Source and related pages

- [Flux cluster entry point](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home).
- [Namespace default contract](https://github.com/RovxBot/homelab-infra/tree/main/infra/namespace-defaults).
- [[Talos Linux]] · [[Cilium]] · [[Cluster Architecture]].
