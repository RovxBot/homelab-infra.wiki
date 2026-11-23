# Oracle Cloud Infrastructure

[Home](Home) / [Network Architecture](Network-Architecture) / **Oracle Cloud Infrastructure**

Oracle Cloud Infrastructure (OCI) hosts the Always Free public edge that connects selected external clients to `cooked-k8s` over WireGuard. It is a separately managed Terraform environment, not a Kubernetes worker or a generic public jump host.

## Deployed edge

| Property | Design |
| --- | --- |
| Region | Melbourne, `ap-melbourne-1` |
| Instance | `VM.Standard.E2.1.Micro` Always Free |
| Capacity | 1/8 OCPU, 1 GiB RAM |
| Public IP | Reserved OCI address |
| Private connection | WireGuard UDP 51820 |
| Reverse proxy | Caddy |
| Ownership | `terraform/oci-free-tier` |

The Terraform root owns the VM, VCN, subnet, route table, network security group, public IP and reviewed bootstrap configuration.

## Public routing

```mermaid
flowchart LR
    User[External client] -->|HTTPS / TCP| OCI[OCI public edge]
    OCI -->|Caddy or TCP forwarding| WG[WireGuard tunnel]
    WG -->|private destination| K8s[Home services]
```

| Inbound port | Purpose |
| --- | --- |
| UDP 51820 | WireGuard peer connectivity |
| TCP 80/443 | Approved public web routes |
| TCP 3724/8443 | Approved WotLK TCP forwarding |
| TCP 22 | Not exposed publicly |

Direct `immich.cooked.beer` and `jellyfin.cooked.beer` endpoints use their own application login. A DNS-only Cloudflare record does not add Cloudflare Access protection.

## Management and trust

The OCI network security group and host firewall implement public exposure rules. The subnet security list has no broad public ingress; SSH is restricted to a tested WireGuard administration path. The small VM has constrained memory and CPU; avoid adding unrelated services.

Terraform plans and state may contain sensitive material. The WireGuard peer configuration is stored as SOPS ciphertext and materialised only in authorised workflows; OCI private credentials remain protected in the HCP Terraform environment and GitHub secrets.

## Terraform lifecycle

The current edge lives in the HCP Terraform workspace `Cooked / K8s / homelab-oci-free-tier`. GitHub Actions validates and plans changes; an approved manual workflow controls production apply. A reviewed targeted apply is an exception, not routine state management.

The independent `terraform/oci-matrix-free-tier` root is **not part of the running edge**. Do not enable or merge legacy Matrix definitions in the edge workspace while the independent environment remains unapplied.

> [!IMPORTANT]
> Do not treat Terraform `user_data` lifecycle ignoring as a guarantee that instance changes are harmless. Plans must be reviewed for replacement, networking and state implications before apply.

## Check operation

1. Confirm the OCI instance and reserved public IP in the OCI console or approved Terraform workspace.
2. Check WireGuard reachability and the private administration peer.
3. Test the intended HTTPS or game TCP route from an external client.
4. Verify the destination application's health and authentication separately.

For failed edge routes, check OCI ingress rules, the host firewall, WireGuard routing, Caddy/TCP forwarding and destination health in that order. Avoid opening SSH publicly as a diagnostic workaround.

## Related pages

- [[WireGuard]] · [[Cloudflare Tunnel]] · [[Network Architecture]] · [[SOPS and Secrets]]
- [Edge Terraform root](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-free-tier).
- [Edge operational files](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-free-tier/ops/wireguard).
