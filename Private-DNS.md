# Private DNS

[Home](Home) / [Network architecture](Network-Architecture) / **Private DNS**

The cluster uses an opt-in CoreDNS resolver for certificate-backed names under `internal.cooked.beer`. The Zabbix server uses the private resolver for its own lookups. Gatus keeps Kubernetes DNS as its default and queries the private resolver directly for functional checks.

## Resolver design

| Component | Configuration |
| --- | --- |
| Deployment | Two CoreDNS replicas on separate nodes in `internal-dns` |
| Client endpoint | IPv4 ClusterIP on UDP and TCP 53 |
| Private record | `stackrox.internal.cooked.beer` resolves to the Central Kubernetes Service |
| Unknown private names | Authoritative NXDOMAIN from the private resolver |
| Ordinary service and external queries | Forwarded to the existing Talos-backed `kube-dns` Service |
| Access | Cilium permits DNS from Zabbix server and Gatus workload identities. Zabbix server can also scrape resolver metrics. |
| Certificates | A public DNS-01 challenge CNAME supports [certificate issuance](Certificate-Management#lets-encrypt-certificates). The application address is resolved through private DNS. |

The [resolver decision](https://github.com/RovxBot/homelab-infra/blob/main/docs/decisions/private-dns.md) explains the design. Use the [Git-managed rewrite file](https://github.com/RovxBot/homelab-infra/blob/main/infra/internal-dns/resolver/private-rewrites.conf) for the exact alias inventory.

## How a lookup works

The Zabbix server uses the private resolver Service as its single nameserver and keeps the Kubernetes search list and `ndots:5`. For a configured private alias, the resolver rewrites the question to the canonical Kubernetes Service name, forwards it to `kube-dns`, and restores the private name in the answer. Unknown names within the private zone are answered locally. The caller uses the private name for HTTPS hostname verification.

## Check the resolver

1. From an authorised Kubernetes workstation, check the resolver rollout and its Service endpoints.

   ```bash
   kubectl -n internal-dns get deployment,service,endpointslice
   flux get kustomizations -n flux-system
   ```

2. In Gatus, check fresh results for the Kubernetes API Service lookup, the Central alias and the reserved NXDOMAIN check. In Zabbix, check endpoint coverage, per-replica metrics freshness and forwarding signals. See [Monitoring and alerts](Monitoring-and-Alerts#private-dns-and-security-monitoring).
3. If the resolver is Ready but queries fail, compare the Service and each backend from an authorised workload. Check UDP and TCP, compare ordinary answers with `kube-dns`, and inspect Cilium verdicts for the affected client identity.
4. If the Zabbix DNS override regresses normal lookups, follow the [consumer rollback procedure](https://github.com/RovxBot/homelab-infra/blob/main/docs/runbooks/private-dns.md#first-consumer--zabbix-server). The rollback restores its previous resolver and preserves the shared resolver for independent diagnosis.
