# Talos Linux

[Home](Home) / **Talos Linux**

Talos Linux is the immutable operating system for every node in `cooked-k8s`. Nodes are administered through the Talos API and declarative machine configuration rather than a conventional SSH shell. Kubernetes and Talos have separate administrative authentication and recovery paths.

## How Talos fits into the platform

Talos starts and maintains Kubernetes control-plane and node services. Kubernetes then manages application workloads and infrastructure controllers. Flux is the source of Kubernetes configuration, **not** the owner of Talos machine configuration or operating-system upgrades.

Machine patches, hardware-specific inventory and recovery guidance live in the private `TalosConfigs` repository. Generated machine configurations, `talosconfig`, cluster secrets and recovery certificates must not be committed to the public GitOps repository.

## Configuration boundaries

| Concern | Owner |
| --- | --- |
| Talos machine configuration and image schematic | Private Talos configuration repository |
| Talos administrative access | Client certificates and `talosctl` |
| Kubernetes human authentication | Entra OIDC and Kubernetes RBAC |
| Kubernetes applications and infrastructure | Flux GitOps |
| Persistent application data | Longhorn and external NFS |

A Kubernetes administrator is not automatically a Talos administrator. Loss of Entra should not prevent a properly authorised operator from using protected certificate-based recovery access.

## Platform integration

Cilium is the primary Geneve CNI, with kube-proxy retained. Talos mounts the BPF and cgroup filesystems used by Cilium, so Cilium is configured not to remount them. Host-originated iSCSI remains important for Longhorn's V1 engine.

Control-plane nodes are also disk-bearing Longhorn participants. A Talos upgrade or reinstall can therefore affect etcd quorum, application scheduling and storage replicas at the same time. Plan all three boundaries together.

### Node DNS dependencies

CoreDNS forwards through the local Talos DNS stub. Talos sends those queries to its configured LAN or external resolvers on the node network. Preserve the host resolver and Cilium legacy host routing. Before policy activation, verify uncached answers and UDP-to-TCP fallback on both forwarding legs. Keep direct control-plane recovery independent of DNS. [DNS preparation and qualification](https://github.com/RovxBot/homelab-infra/pull/2430)

## Inspect Talos health

From an authorised workstation with a functioning `talosconfig`:

```bash
talosctl health
talosctl version
kubectl get nodes -o wide
kubectl -n longhorn-system get volumes.longhorn.io
```

Use the Talos endpoint and node context defined in the protected configuration; do not copy examples containing private addresses or credentials into the public wiki. `talosctl health` checks the Talos/Kubernetes health surface, while Kubernetes and Longhorn commands establish workload and storage state.

## Upgrade and recovery rules

1. Confirm the supported Talos-to-Kubernetes version path and the applicable upstream upgrade ordering.
2. Check control-plane quorum, node pressure, Flux health and storage replica placement.
3. Confirm a fresh, independently verified off-cluster recovery point.
4. Follow the exact protected node-specific procedure, one node at a time.
5. Validate Kubernetes readiness, networking, Longhorn replicas and application recovery before proceeding.

> [!WARNING]
> Do not assume a universal “workers first” sequence for every Talos or Kubernetes version transition. Follow the specific supported upgrade procedure and preserve control-plane quorum and storage availability.

A node reinstall or disk replacement may require hardware-specific installation disk patches. Never recreate a node from a generic patch if the original disk layout or identity is uncertain.

## Troubleshoot

| Symptom | First investigation |
| --- | --- |
| Talos API unavailable | Trusted WireGuard/LAN path, endpoint and client certificate |
| Control-plane degraded | etcd quorum and Talos service health |
| Node Ready but storage degraded | Longhorn disk and replica conditions |
| Pods lose networking after reboot | Cilium, kube-proxy, generated CNI configuration |
| Reinstalled node cannot rejoin | Node identity and protected machine configuration |

## Related pages

- [[Hardware and Nodes]] · [[Kubernetes]] · [[Cilium]] · [[Longhorn]]
- [Talos upstream documentation](https://www.talos.dev/).
