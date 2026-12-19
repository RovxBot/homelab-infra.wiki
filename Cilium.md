# Cilium

[Home](Home) / [Network Architecture](Network-Architecture) / **Cilium**

Cilium is the primary Kubernetes Container Network Interface in `cooked-k8s`. It provides pod connectivity through a Geneve overlay while kube-proxy continues handling Service networking. Cilium enforces active policy on selected endpoints and traffic directions.

| Property | Configuration |
| --- | --- |
| Deployment | Flux HelmRelease and OCI chart |
| Namespace | `kube-system` |
| Routing | Tunnel / Geneve, UDP 6081 |
| Pod IPAM | Cluster pool `10.245.0.0/16`, /24 allocations |
| kube-proxy replacement | Disabled |
| Policy enforcement | `default` |

## How the dataplane works

```mermaid
flowchart LR
    PodA[Pod on metal4] -->|Cilium veth| NodeA[Cilium agent]
    NodeA -->|Geneve UDP 6081| NodeB[Cilium agent]
    NodeB -->|Cilium veth| PodB[Pod on metal7]
    Service[Kubernetes Service] -->|kube-proxy routing| PodB
```

Cilium installs the primary CNI configuration. The standard CNI portmap plugin is chained for workloads that require narrow HostPort behaviour; this does not imply kube-proxy replacement or a broader HostPort migration.

Cilium is the primary CNI for `cooked-k8s`. It uses Geneve on UDP `6081` and
the `10.245.0.0/16` Pod CIDR. Talos sets `cni: none` so Flux can manage the Cilium installation.

Talos supplies the existing bpffs and cgroup mounts; Cilium does not mount them itself. L7 proxy, Hubble, Envoy and chart Prometheus integrations are disabled. The operator uses two replicas.

## Health gate

Run this before CNI, Talos, Kubernetes, Longhorn or node-maintenance work. It
is read-only and requires the normal Entra Kubernetes credential plus the
local Talos recovery credential.

```bash
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"
export TALOSCONFIG="$HOME/.config/talos/cooked-k8s/talosconfig-entra"

scripts/cilium-primary-health.sh
```

For a prospective maintenance node, include `--node <name>` to report its
current Longhorn replica and attachment load. The command never cordons,
drains, restarts or changes a node.

The check fails closed if any node is not Ready, its Kubernetes Node or
CiliumNode `InternalIP` is outside `192.168.1.0/24`, Cilium peer health is not
complete, the Cilium CNI file is missing, a workload remains on a non-Cilium
Pod CIDR, kube-proxy does not use Cilium's `10.245.0.0/16` ClusterCIDR,
Flannel/migration resources remain, Longhorn is degraded, or Flux is not
Ready.

## Node address recovery

Cilium adds a host-side `10.245.x.x` address. Kubelet must keep advertising the
node's management LAN address to Kubernetes. If a node reports a Cilium address
as its Kubernetes `InternalIP`:

1. Stop node maintenance and run the health gate to establish the current
   cluster state.
2. Use the node's known LAN address from the non-secret Talos inventory; do
   not derive it from the incorrect Kubernetes Node status.
3. Apply that node's exact kubelet node-IP JSON patch from the private
   `TalosConfigs` repository with a Talos dry run, then reboot only that node.
   Keep a control plane cordoned during its repair and preserve etcd quorum.
4. Require the health gate to pass before uncordoning or performing the next
   maintenance step.

Never manually patch Kubernetes Node status or CiliumNode objects. The Talos
kubelet configuration is the source of the advertised address.

## Deliberate boundaries

- Keep `policyEnforcementMode: default`. An endpoint direction becomes isolated when an applied policy selects it. Review active selectors and shared dependencies before introducing a first ingress or egress restriction.
- Kube-proxy remains enabled. `cni.chainingMode: portmap` is intentional so
  the WotLK auth/world listeners use narrow `hostPort` mappings; do not
  enable Cilium's kube-proxy replacement merely to obtain HostPort support.
- `rollOutCiliumPods: true` is intentional: a CNI ConfigMap change needs a
  controlled agent restart to rewrite the generated conflist. The DaemonSet
  `maxUnavailable: 1` setting is the rollout safety bound.
- Keep `bpf.hostLegacyRouting: true` until the Talos host-DNS design has a
  separate review.
- Hubble, Envoy and Prometheus integrations remain disabled; use Gatus,
  Upptime, focused logs, events, Talos and Longhorn for health diagnosis.
- Cilium changes remain maintenance-window work. Validate Cilium peer health,
  Flux and Longhorn after every change.

## Network policy

Cilium uses `policyEnforcementMode: default`. A live policy selects Pods by identity and isolates their ingress, egress or both. When several policies select the same endpoint, their allowances combine. Verify matching labels, Service translation and permitted dependencies when troubleshooting a denied connection.

The [private DNS resolver](Private-DNS), Central ingress, private MCP origins and WotLK MySQL use scoped policies. Workload policy files enter the cluster through the relevant Flux owner. Follow the [network policy runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/networkpolicy-rollout.md) when changing a policy.

Kube-proxy uses `10.245.0.0/16` as its cluster CIDR to match the Cilium workload pool. Talos maintains its separate node CIDR allocation in the private machine configuration.

### CoreDNS traffic

The kube-dns Service translates UDP and TCP 53 to CoreDNS Pods. CoreDNS uses the Kubernetes API for Service discovery and the local Talos DNS stub for forwarded queries. Kubelet checks CoreDNS on TCP 8080 and 8181.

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
| NetworkPolicy appears ineffective | Check Flux ownership, whether selectors match the endpoint, and which direction is isolated |

## Related pages

- [[Network Architecture]] · [[Talos Linux]] · [[Kubernetes]] · [[Longhorn]]
- [Cilium HelmRelease](https://github.com/RovxBot/homelab-infra/blob/main/infra/cilium/helmrelease.yaml).
