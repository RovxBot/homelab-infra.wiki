# Private DNS

[Home](Home) / [Network architecture](Network-Architecture) / **Private DNS**

A shared, Flux-managed CoreDNS resolver provides private names for certificate-backed Kubernetes Services. The Zabbix server is the first application workload to opt in. Talos manages the separate Kubernetes DNS service, which continues to handle default cluster DNS. [Resolver manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/internal-dns) · [Resolver decision](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/private-dns.md)

## Resolver design

| Identifier | Value |
| --- | --- |
| Namespace and Service name | `internal-dns` |
| Private DNS zone | `internal.cooked.beer` |
| Resolver Service address | `10.96.0.53` (IPv4 ClusterIP) |
| Upstream Kubernetes DNS | `kube-dns` at `10.96.0.10` |
| DNS ports | UDP and TCP 53 |
| Metrics port | TCP 9153 |
| Initial private alias | `stackrox.internal.cooked.beer` |
| Alias target | `central.stackrox.svc.cluster.local` |

The Service fronts two CoreDNS replicas. Required pod anti-affinity places them on separate nodes, and a PodDisruptionBudget protects one replica during voluntary disruption.

## How a lookup works

The shared resolver forwards ordinary Kubernetes and public queries to the Talos-managed `kube-dns` Service. For a configured private alias, CoreDNS rewrites the question to the canonical Kubernetes Service name and restores the alias in the answer. The target Service supplies its current addresses. Unmapped names within the private zone receive an authoritative NXDOMAIN locally.

## Consumer configuration

The Zabbix server is the only workload with a shared-resolver DNS override. Existing MCP-specific resolvers continue to run. Transparent cluster-wide conditional forwarding and DNS access from LAN or WireGuard are deferred. [Zabbix server manifest](https://github.com/RovxBot/homelab-infra/blob/main/infra/zabbix/server.yaml) · [Zabbix Flux Kustomization](https://github.com/RovxBot/homelab-infra/blob/main/clusters/home/infrastructure/zabbix-kustomization.yaml)

| Setting | Value |
| --- | --- |
| Pod DNS policy | `dnsPolicy: None` |
| Nameserver | `10.96.0.53` |
| Preserved search domains | `zabbix.svc.cluster.local`, `svc.cluster.local`, `cluster.local` |
| DNS option | `ndots:5` |
| Flux dependency | The `zabbix` Kustomization waits for `internal-dns`. |

## Add a private DNS record

1. Identify the target ClusterIP Service and confirm that it has Ready endpoints. Use its canonical Kubernetes Service name.
2. Add the exact alias and Service target to the [Git-managed record file](https://github.com/RovxBot/homelab-infra/blob/main/infra/internal-dns/resolver/private-rewrites.conf). Use the [record onboarding procedure](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/private-dns.md#onboard-a-record) for syntax and checks.
3. Configure the application to serve a TLS certificate for the exact alias. Use the approved issuer and DNS-01 delegation where applicable. [Central certificate and issuer example](https://github.com/RovxBot/homelab-infra/blob/main/infra/stackrox/certificates/certificates.yaml) · [Certificate management](Certificate-Management#lets-encrypt-certificates)
4. Review the Cilium DNS permissions for the consumer identity and its separate permissions to reach the application.
5. Submit the change through the normal pull request and Flux reconciliation workflow. [Flux GitOps](Flux-GitOps)
6. After deployment, verify DNS over UDP and TCP, TLS hostname and chain validation, and application connectivity from an approved consumer. Use the [private DNS runbook](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/private-dns.md) for expected results and rollback.

## Check the resolver

1. In Gatus, check fresh results for the Kubernetes API Service, the Central alias and the reserved NXDOMAIN name. Gatus keeps its default Kubernetes DNS configuration and sends these checks directly to the private resolver's Service address.
2. In Zabbix, check resolver availability, ready endpoint coverage, per-replica metrics, forwarding signals and telemetry freshness. A successful scrape establishes metrics availability. Use the Gatus results to verify DNS function. [Monitoring and alerts](Monitoring-and-Alerts#private-dns-and-security-monitoring)

## Security and recovery

Cilium permits DNS queries from the Zabbix server and Gatus workload identities, and metrics from the Zabbix server identity. Resolver egress is limited to Kubernetes CoreDNS backends for DNS. Application access requires its own network permission, TLS verification and authentication. [Resolver network policy](https://github.com/RovxBot/homelab-infra/blob/main/infra/internal-dns/foundation/networkpolicy.yaml)

Public DNS carries the DNS-01 challenge delegation for certificate issuance. The application address resolves through private DNS. Publicly trusted certificates can disclose private hostnames through Certificate Transparency. [Certificate management](Certificate-Management#lets-encrypt-certificates) · [Let's Encrypt Certificate Transparency logs](https://letsencrypt.org/docs/ct-logs/)

The pinned CoreDNS runtime and exported production configuration were qualified against a controlled upstream over UDP and TCP. The fixture verified local NXDOMAIN for unknown private names and forwarding of the canonical Service name for known aliases. Live Cilium verdicts confirmed allowed and denied network paths. Production DNS query payloads were outside the scope of that live evidence. [Qualification evidence](https://github.com/RovxBot/homelab-infra/issues/2554#issuecomment-7856160541)

For a faulty alias or resolver configuration, recover through a Git revert. If the problem is specific to an opted-in workload, roll back its DNS override first. Use the independent Talos DNS and management paths during recovery. [Troubleshooting and rollback](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/private-dns.md#monitoring-and-recovery)
