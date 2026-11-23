# Architecture decisions

[Home](Home) / [Cluster Architecture](Cluster-Architecture) / **Architecture Decisions**

Architecture Decision Records (ADRs) explain *why* `cooked-k8s` uses particular technologies, permissions and operational boundaries. The accepted ADRs are maintained alongside the configuration in the infrastructure repository; this Wiki page is their discovery index, not a duplicate source of truth.

## Decision register

| ID | Decision | Current status | Main consequence |
| --- | --- | --- | --- |
| [0001](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0001-lan-nodeport-access.md) | Intentional LAN NodePort access | Accepted, 20 July 2026 | Preserve reviewed LAN/WireGuard exposure and prohibit unsolicited WAN forwarding |
| [0002](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0002-cilium-dual-overlay-migration.md) | Cilium primary CNI migration | Accepted and implemented | Cilium Geneve is primary; historical Flannel migration is finished |
| [0003](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/0003-flux-namespace-defaults.md) | Flux-owned namespace defaults | Accepted, 22 November 2026 | Explicit opt-in bundles and readiness dependencies replace implicit namespace generation |

### Decision 0001: trusted LAN exposure

Some applications and recovery routes intentionally use NodePorts on the trusted LAN. This includes selected media services, Gitea recovery access and infrastructure dashboards. The decision **does not approve** router WAN port forwarding, UPnP exposure or automatic addition of new NodePorts. Each new listener must have a reviewed consumer and boundary.

The ADR's historical table may mention service exposures that later changed. Compare the current Service manifest and [[Network Architecture]] before treating a recorded port as a live fact.

### Decision 0002: Cilium steady state

The staged dual-overlay migration is complete. Cilium uses Geneve and the `10.245.0.0/16` Pod range; kube-proxy remains enabled. Flannel and temporary migration labels must not be recreated as routine troubleshooting. Cilium policy enforcement is still intentionally `never`, so NetworkPolicy resources do not currently enforce application isolation.

The operational health gate belongs to the [Cilium primary operations runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/cilium-primary-operations.md), not a replay of the historical migration sequence.

### Decision 0003: Flux-owned namespace defaults

Namespaces must opt in through a complete reviewed Kustomize bundle and a dedicated Flux Kustomization. Consumers wait for its Ready state. The native admission and legacy generator retirement work is separately gated; the accepted design should not be confused with evidence that every migration phase has been activated. See [[Namespace Onboarding]].

## ADR writing standard

Use an ADR when a decision changes an important trust boundary, architecture dependency, failure domain, upgrade path or long-term maintenance burden. Routine image digest bumps and individual troubleshooting results normally belong in a pull request, runbook or issue instead.

A new record should contain:

1. **Title and status:** uniquely numbered decision, Proposed / Accepted / Superseded / Rejected, plus date.
2. **Context:** problem, constraints and evidence. Distinguish live observations from assumptions.
3. **Decision:** what was selected and its scope; note deliberately excluded alternatives.
4. **Consequences:** advantages, risks, operational obligations and reversal conditions.
5. **Validation:** acceptance gates, affected files, tests and live qualification status.
6. **Links:** related ADRs, pull requests, owners and authoritative runbooks.

For a changed decision, create a new ADR and mark the previous one Superseded rather than rewriting its historical rationale to make an earlier choice appear prescient. Treat proposed work and offline qualification as proposals, **not** deployed architecture.

## Review and publication

ADRs are reviewed in the same Git pull request workflow as their associated infrastructure changes. Link them from affected Wiki component pages once accepted. Do not store raw secrets, Entra tokens, private Talos configs or unredacted application logs in ADRs.

The Wiki should describe current behaviour succinctly, while an ADR preserves the reasoning and evidence. When a discrepancy appears, verify the current live manifest and then correct either the stale Wiki content or ADR status with a reviewed change; do not silently erase history.

## Related pages

- [[Cluster Architecture]] · [[Flux GitOps]] · [[Network Architecture]] · [[Cilium]]
- [[Namespace Onboarding]] · [[Cluster Maintenance]]
- [All decision records](https://github.com/RovxBot/homelab-infra/tree/main/docs/decisions)
