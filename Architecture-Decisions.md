# Architecture decisions

[Home](Home) / [Cluster architecture](Cluster-Architecture) / **Architecture decisions**

The infrastructure repository keeps Architecture Decision Records (ADRs) for the lab's network, platform and ownership choices.

| Decision | What it means for the lab |
| --- | --- |
| [Trusted LAN NodePorts](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0001-lan-nodeport-access.md) | Approved NodePorts serve trusted LAN and WireGuard clients. Public services use the configured edge routes. |
| [Cilium as the primary CNI](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0002-cilium-dual-overlay-migration.md) | Pods use a Geneve overlay. kube-proxy handles Service networking. Cilium enforces policy on selected endpoints. |
| [Flux-owned namespace defaults](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0003-flux-namespace-defaults.md) | Each enrolled namespace uses an explicit defaults bundle. Consumer Kustomizations wait for its owner to become Ready. |
| [Private service DNS](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/private-dns.md) | Applications opt in to a shared resolver for private service names. Kubernetes DNS is the default. |

## Related pages

- [Network architecture](Network-Architecture)
- [Cilium](Cilium)
- [Namespace onboarding](Namespace-Onboarding)
- [Private DNS](Private-DNS)
- [All decision records](https://github.com/RovxBot/homelab-infra/tree/main/docs/decisions)
