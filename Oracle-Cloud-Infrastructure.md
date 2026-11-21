
# Oracle Cloud Infrastructure

[Home](Home) / [Network Architecture](Network-Architecture) / **Oracle Cloud Infrastructure**

## Overview

Oracle Cloud Infrastructure (OCI) provides an external public edge for `cooked-k8s` using an Always Free virtual machine.

The instance provides a reserved public IPv4 address, encrypted connectivity to the home cluster, HTTPS reverse proxying and game-server forwarding.

| Property | Configuration |
| :--- | :--- |
| Provider | Oracle Cloud Infrastructure |
| Region | Melbourne (`ap-melbourne-1`) |
| Instance | `wireguard-edge` |
| Compute Shape | `VM.Standard.E2.1.Micro` |
| CPU Allocation | 1/8 OCPU |
| Memory | 1 GB |
| Operating System | Ubuntu |
| Public IP | Reserved IPv4 |
| Infrastructure Management | Terraform |
| Terraform Platform | HCP Terraform |
| Private Connectivity | WireGuard |
| Reverse Proxy | Caddy |

> [!IMPORTANT]
> The OCI edge is a priority infrastructure service. Its compute allocation and public IP must be preserved during unrelated cloud infrastructure changes.

## Architecture

~~~mermaid
flowchart TD
    Internet[Internet]
    Admin[Administrator]

    subgraph OCI["Oracle Cloud Infrastructure"]
        IP[Reserved Public IPv4]
        IGW[Internet Gateway]

        subgraph VCN["Virtual Cloud Network"]
            NSG[Network Security Group]

            subgraph VM["WireGuard Edge VPS"]
                Caddy[Caddy]
                Firewall[iptables]
                WG[WireGuard]
                SSH[Private SSH]
            end

            NSG --> VM
            Caddy --> WG
            Firewall --> WG
            WG --> SSH
        end

        IP --> IGW
        IGW --> NSG
    end

    Internet --> IP
    Admin -->|WireGuard| IP

    subgraph Home["cooked-k8s"]
        Gateway[WireGuard Gateway]
        Media[Immich and Jellyfin]
        Gaming[WotLK Game Servers]

        Gateway --> Media
        Gateway --> Gaming
    end

    WG <-->|Encrypted Tunnel| Gateway
~~~

The OCI edge is independent of Cloudflare Tunnel.

See [[WireGuard]] and [[Network Architecture]].

## Cloud Resources

The edge Terraform stack manages the following OCI resources.

| Resource | Purpose |
| :--- | :--- |
| Compute Instance | WireGuard and Caddy host |
| Reserved Public IP | Persistent external endpoint |
| Virtual Cloud Network | Cloud network boundary |
| Public Subnet | Edge instance connectivity |
| Internet Gateway | Public Internet routing |
| Route Table | Default external routing |
| Security List | Subnet-level network controls |
| Network Security Group | Instance-level ingress and egress |

### Network Addressing

| Network | Configured Range |
| :--- | :--- |
| OCI VCN | `10.42.0.0/16` |
| OCI Public Subnet | `10.42.10.0/24` |
| WireGuard Network | `10.77.0.0/24` |
| Home Management LAN | `192.168.1.0/24` |

### Reserved Public IP

The instance does not receive an ephemeral public IP during creation.

Terraform manages a separate reserved public IPv4 resource attached to the instance's primary private IP.

> [!NOTE]
> A reserved address allows the external endpoint to be retained during a planned instance replacement, provided the public IP resource itself is preserved.

## Always Free Allocation

The public edge deliberately uses the fixed AMD-based `VM.Standard.E2.1.Micro` shape.

This keeps WireGuard independent of the tenancy's shared Ampere A1 compute allowance.

Terraform rejects changes to the edge's compute shape.

> [!IMPORTANT]
> Do not move the WireGuard edge to an A1 Flex instance to obtain additional capacity. The ARM allocation is reserved for independent workloads.

Always Free eligibility, regional capacity, storage usage and applicable service limits must be checked before provisioning additional resources.

See [Oracle Always Free Resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm).

## Network Security

OCI uses both cloud-level and operating-system-level firewall controls.

| Security Layer | Configuration |
| :--- | :--- |
| Subnet Security List | No inbound allow rules |
| Network Security Group | Explicit public listeners |
| Host Firewall | iptables |
| Administrative Access | WireGuard |
| SSH Authentication | Public keys |
| HTTPS | Caddy TLS |

The subnet security list intentionally avoids OCI's default public SSH allowance.

### Public Ingress

| Port | Protocol | Purpose |
| ---: | :--- | :--- |
| 80 | TCP | HTTP and HTTPS redirection |
| 443 | TCP | Caddy HTTPS |
| 3724 | TCP | WotLK authentication |
| 8443 | TCP | WotLK worldserver |
| 51820 | UDP | WireGuard |

Outbound connectivity is permitted by the configured OCI network policies.

> [!CAUTION]
> Public TCP 22 is disabled by design. Administrative SSH must use the dedicated WireGuard peer.

## Public Application Edge

### Caddy Reverse Proxy

Caddy terminates HTTPS and proxies selected application traffic to Kubernetes over WireGuard.

| Hostname | Backend |
| :--- | :--- |
| `immich.cooked.beer` | Immich NodePort 30283 |
| `jellyfin.cooked.beer` | Jellyfin NodePort 32096 |

Caddy provides:

- Automatic HTTPS certificate management.
- HTTP-to-HTTPS redirection.
- Response compression.
- HTTP security headers.
- Backend reverse proxying.

The security header configuration includes HSTS, content-type protection and a referrer policy.

> [!IMPORTANT]
> Caddy is not an authentication provider. Immich and Jellyfin use their own application authentication and are intentionally exposed as public services.

### Game-Server Forwarding

WotLK traffic uses direct TCP forwarding instead of an HTTP reverse proxy.

| Public Listener | Backend |
| :--- | :--- |
| TCP 3724 | `metal7:3724` |
| TCP 8443 | `metal4:8085` |

The forwarding implementation uses iptables DNAT, masquerading and TCP MSS clamping.

Database and SOAP administrative services are excluded from public forwarding.

See [[WireGuard]] and [[AzerothCore]].

## Terraform Management

The edge is managed from:

[`terraform/oci-free-tier`](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-free-tier)

### Repository Structure

~~~text
terraform/oci-free-tier/
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
├── versions.tf
├── terraform.tfvars.example
├── wireguard-peer-config.enc.yaml
├── materialize_terraform_secret_vars.py
├── templates/
│   └── wireguard-cloud-init.yaml.tftpl
└── ops/
    └── wireguard/
~~~

| File | Responsibility |
| :--- | :--- |
| `main.tf` | OCI resource definitions |
| `variables.tf` | Configuration inputs and guardrails |
| `outputs.tf` | Provisioned resource information |
| `provider.tf` | OCI provider configuration |
| `versions.tf` | Provider and Terraform requirements |
| `templates/` | Instance bootstrap configuration |
| `ops/wireguard/` | Canonical edge configuration and scripts |

The Terraform provider lock file is retained in Git to support reproducible deployments.

## HCP Terraform

Terraform execution and state management use HCP Terraform.

| Property | Configuration |
| :--- | :--- |
| Organisation | `Cooked` |
| Project | `K8s` |
| Workspace | `homelab-oci-free-tier` |
| Working Directory | `terraform/oci-free-tier` |
| Automation | GitHub Actions |

OCI API credentials are supplied through protected configuration rather than committed files.

> [!CAUTION]
> Terraform state and saved plans can contain sensitive values, including WireGuard credentials. Marking a Terraform variable as sensitive does not remove its value from state.

## Deployment Workflow

The `Terraform OCI Free Tier` GitHub Actions workflow manages planning and deployment.

~~~mermaid
flowchart TD
    Change[Terraform Change]
    PR[Pull Request]
    CI[Repository Validation]
    Merge[Merge to main]
    Plan[Terraform Plan]
    Review[Review Proposed Changes]
    Manual[Manual Apply Workflow]
    ApplyPlan[Generate Fresh Plan]
    Apply[Terraform Apply]
    Verify[Validate OCI Services]

    Change --> PR
    PR --> CI
    CI --> Merge
    Merge --> Plan
    Plan --> Review
    Review --> Manual
    Manual --> ApplyPlan
    ApplyPlan --> Apply
    Apply --> Verify
~~~

| Trigger | Behaviour |
| :--- | :--- |
| Relevant Push to `main` | Terraform plan |
| Manual Plan | Terraform plan |
| Manual Apply | Terraform plan and apply |
| Optional Resource Target | Exceptional targeted operation |

The apply job uses the `oci-free-tier` GitHub environment.

> [!IMPORTANT]
> Merging a Terraform change does not automatically apply it. OCI infrastructure changes require a deliberate apply operation.

The apply workflow generates a fresh plan. Binary Terraform plans are not uploaded as GitHub Actions artifacts.

Targeted operations are reserved for reviewed repairs, not routine infrastructure management.

See [[CI and GitHub Actions]].

## Instance Bootstrap

Cloud-init prepares the OCI edge when the virtual machine is first provisioned.

The bootstrap configuration installs and configures:

- WireGuard.
- Persistent iptables rules.
- IP forwarding and TCP MTU probing.
- Caddy and its reverse proxy configuration.
- Public forwarding rules.
- Persistent systemd services.

### System Services

| Service | Purpose |
| :--- | :--- |
| `wg-quick@wg0` | WireGuard tunnel |
| `caddy` | HTTPS reverse proxy |
| `wireguard-edge-forwarding.service` | Public forwarding rules |
| `netfilter-persistent` | Firewall persistence |

The forwarding service is ordered after WireGuard startup.

## Instance Lifecycle Protection

Terraform deliberately ignores changes to the existing instance's cloud-init user data.

~~~hcl
lifecycle {
  ignore_changes = [metadata["user_data"]]
}
~~~

This prevents bootstrap configuration changes from automatically replacing the live edge VM.

> [!WARNING]
> This is not a general deletion or replacement protection. Other Terraform changes may still replace the instance. Always inspect the complete plan before applying.

### Configuration Updates

| Change | Required Action |
| :--- | :--- |
| OCI Security Group | Reviewed Terraform apply |
| Caddy Configuration | Controlled live update |
| WireGuard Configuration | Coordinated peer update |
| Forwarding Rules | Controlled live update |
| Cloud-init Template | Applied during future provisioning |
| Compute Replacement | Planned recovery operation |

Live configuration changes must remain consistent with the canonical repository files.

## Secrets Management

The edge's WireGuard peer configuration is maintained in:

`terraform/oci-free-tier/wireguard-peer-config.enc.yaml`

The GitHub Actions workflow decrypts this configuration using SOPS and generates a temporary Terraform variables file.

Required GitHub secret references include:

| Secret | Purpose |
| :--- | :--- |
| `TF_TOKEN_app_terraform_io` | HCP Terraform authentication |
| `SOPS_AGE_KEY` | Encrypted peer configuration decryption |

OCI API credentials are managed separately through protected workspace variables.

> [!CAUTION]
> Never commit generated secret variables, Terraform state, binary plans, OCI API private keys or decrypted WireGuard configuration.

See [[SOPS and Secrets]].

## Independent Matrix Environment

A separate Terraform module exists for a future Matrix messaging server.

[`terraform/oci-matrix-free-tier`](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-matrix-free-tier)

This is a planned environment, not a currently deployed service.

### Planned Allocation

| Resource | WireGuard Edge | Matrix |
| :--- | :--- | :--- |
| Status | Deployed | Planned |
| Shape | E2 Micro | A1 Flex |
| OCPUs | 1/8 | 2 |
| Memory | 1 GB | 8 GB |
| Boot Volume | 50 GB intended | 50 GB |
| VCN | `10.42.0.0/16` | `10.43.0.0/16` |
| Public IP | Reserved | Reserved |
| Terraform State | Edge workspace | Independent workspace |

The Matrix environment is designed to host Synapse, PostgreSQL, Element Web, Caddy and coturn.

Before deployment, confirm:

- Available Always Free ARM capacity.
- Tenancy-wide resource limits.
- Independent Terraform state and workspace.
- A tested private administration method.
- Encrypted off-host backups.

> [!IMPORTANT]
> Matrix must never share the WireGuard Terraform state or displace the existing edge instance. The legacy Matrix definitions in the edge module remain disabled pending a reviewed state-retirement procedure.

## Administration

Administrative access is provided through the dedicated WireGuard workstation peer.

~~~bash
ssh ubuntu@10.77.0.1
~~~

### Service Health

~~~bash
sudo systemctl status wg-quick@wg0

sudo systemctl status caddy

sudo systemctl status wireguard-edge-forwarding.service

sudo wg show wg0
~~~

### Resource Usage

~~~bash
uptime
free -h
df -h
~~~

### Configuration Validation

~~~bash
sudo caddy validate --config /etc/caddy/Caddyfile

sudo iptables -S

sudo iptables -t nat -S
~~~

These commands inspect the current environment without changing its configuration.

See [[WireGuard]] for tunnel-specific diagnostics.

## Maintenance and Recovery

Before modifying or replacing the OCI edge:

1. Confirm working private administrative access.
2. Review Terraform state and the complete proposed plan.
3. Confirm encrypted WireGuard credentials are recoverable.
4. Preserve the reserved public IP resource.
5. Review firewall and forwarding configuration.
6. Perform the approved maintenance.
7. Validate both WireGuard peers and all public application routes.

> [!CAUTION]
> Always Free compute capacity is not guaranteed during replacement. A working instance must not be destroyed without understanding the recovery and capacity implications.

Unrelated cloud projects must not interrupt the existing public edge.

See [[Disaster Recovery]].

---

## Related Documentation

- [[Network Architecture]]
- [[WireGuard]]
- [[Cloudflare Tunnel]]
- [[SOPS and Secrets]]
- [[CI and GitHub Actions]]
- [[Renovate]]
- [[Monitoring and Alerts]]
- [[Disaster Recovery]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Edge Terraform | [terraform/oci-free-tier](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-free-tier) |
| Matrix Terraform | [terraform/oci-matrix-free-tier](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-matrix-free-tier) |
| Deployment Workflow | [terraform-oci-free-tier.yml](https://github.com/RovxBot/homelab-infra/blob/main/.github/workflows/terraform-oci-free-tier.yml) |
| Edge Configuration | [ops/wireguard](https://github.com/RovxBot/homelab-infra/tree/main/terraform/oci-free-tier/ops/wireguard) |
| Oracle Documentation | [OCI Documentation](https://docs.oracle.com/en-us/iaas/Content/home.htm) |
