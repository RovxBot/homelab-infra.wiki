# Cilium

[Home](Home) / [Network Architecture](Network-Architecture) / **Cilium**

Cilium is the primary Kubernetes Container Network Interface in `cooked-k8s`. It provides pod connectivity through a Geneve overlay while kube-proxy continues handling Service networking. Network-policy enforcement is intentionally disabled.

| Property | Configuration |
| --- | --- |
| Deployment | Flux HelmRelease and OCI chart |
| Namespace | `kube-system` |
| Routing | Tunnel / Geneve, UDP 6081 |
| Pod IPAM | Cluster pool `10.245.0.0/16`, /24 allocations |
| kube-proxy replacement | Disabled |
| Policy enforcement | `never` |

## How the dataplane works

```mermaid
flowchart LR
    PodA[Pod on metal4] -->|Cilium veth| NodeA[Cilium agent]
    NodeA -->|Geneve UDP 6081| NodeB[Cilium agent]
    NodeB -->|Cilium veth| PodB[Pod on metal7]
    Service[Kubernetes Service] -->|kube-proxy routing| PodB
```

Cilium installs the primary CNI configuration. The standard CNI portmap plugin is chained for workloads that require narrow HostPort behaviour; this does not imply kube-proxy replacement or a broader HostPort migration.

## Intentional configuration

- `kubeProxyReplacement: false` preserves the existing Service dataplane.
- `policyEnforcementMode: never` prevents NetworkPolicy resources from enforcing pod traffic restrictions.
- Talos supplies bpffs and cgroup mounts; Cilium uses the existing mounts.
- Host legacy routing remains enabled for the current Talos DNS-forwarding design.
- Hubble, L7 proxy, Envoy, and chart Prometheus integrations are disabled.
- Agent updates allow only one unavailable node at a time; the Cilium operator uses two replicas.

> [!IMPORTANT]
> A namespace `default-deny` NetworkPolicy or a successfully reconciled policy is **not** evidence of live network isolation. Turning on enforcement requires a separately designed migration with positive application traffic tests.

## Integration boundaries

Longhorn's V1 storage engine requires working host-originated iSCSI. The Longhorn chart keeps its internal traffic restrictions disabled to avoid breaking this dependency. The OCI WireGuard gateway and cluster applications also rely on stable pod-to-host and trusted-LAN connectivity.

Cilium must be considered alongside Talos and Kubernetes during a node upgrade; changing all three simultaneously would obscure fault isolation.

## Check health

```bash
kubectl -n kube-system get daemonset cilium kube-proxy
kubectl -n kube-system get deployment cilium-operator
kubectl -n kube-system get pods -l k8s-app=cilium
flux get helmreleases -A
```

Expect the Cilium and kube-proxy DaemonSets to have Ready instances on all intended nodes. Check node and Pod conditions when a rollout has not converged; avoid broad restarts of the CNI.

## Troubleshoot

| Symptom | First investigation |
| --- | --- |
| Pod-to-pod traffic fails | Cilium agent and node routes; Geneve reachability |
| HostPort fails | CNI portmap chaining and host port collision |
| Service traffic fails | kube-proxy and Service endpoints |
| Volume attachment fails | Talos host iSCSI and Longhorn network dependencies |
| NetworkPolicy appears ineffective | Intentional `policyEnforcementMode: never` |

## Related pages

- [[Network Architecture]] · [[Talos Linux]] · [[Kubernetes]] · [[Longhorn]]
- [Cilium HelmRelease](https://github.com/RovxBot/homelab-infra/blob/main/infra/cilium/helmrelease.yaml).
