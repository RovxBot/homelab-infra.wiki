
# Cilium

[Home](Home) / [Network Architecture](Network-Architecture) / **Cilium**

## Overview

**Cilium** is the primary Container Network Interface (CNI) for `cooked-k8s`, providing Kubernetes pod networking through an eBPF-based dataplane and Geneve overlay.

Cilium is managed through Flux CD using a signed, digest-pinned OCI Helm chart.

| Property | Configuration |
| :--- | :--- |
| Namespace | `kube-system` |
| Deployment | HelmRelease |
| Chart Source | OCI |
| Chart Verification | Cosign |
| CNI Agents | 1 per node |
| Operator Replicas | 2 |
| Routing Mode | Tunnel |
| Encapsulation | Geneve |
| IPAM | Cluster Pool |

> [!NOTE]
> The migration from Flannel to Cilium is complete. Flannel, temporary migration labels, and the secondary overlay configuration have been retired.

## Architecture

```mermaid
flowchart TD
    Flux[Flux CD] --> OCI[Signed OCI Chart]
    OCI --> Helm[Cilium HelmRelease]

    Helm --> Operator[Cilium Operator]
    Helm --> Agents[Cilium DaemonSet]

    Operator --> IPAM[Cluster Pool IPAM]

    subgraph NodeA["Kubernetes Node A"]
        AgentA[Cilium Agent]
        PodA[Application Pods]
        AgentA --- PodA
    end

    subgraph NodeB["Kubernetes Node B"]
        AgentB[Cilium Agent]
        PodB[Application Pods]
        AgentB --- PodB
    end

    Agents --> AgentA
    Agents --> AgentB
    IPAM --> AgentA
    IPAM --> AgentB

    AgentA <-->|Geneve UDP 6081| AgentB
```

### Components

| Component | Responsibility |
| :--- | :--- |
| Cilium Agent | Node-level networking and eBPF dataplane |
| Cilium Operator | IPAM and cluster-wide coordination |
| CiliumNode | Node networking information |
| CNI Plugin | Pod network configuration |
| portmap | Kubernetes HostPort mappings |
| kube-proxy | Kubernetes Service routing |

## Networking Configuration

| Setting | Value |
| :--- | :--- |
| Pod CIDR | `10.245.0.0/16` |
| Per-node CIDR | `/24` |
| Tunnel Protocol | Geneve |
| Tunnel Port | UDP 6081 |
| IPAM Mode | `cluster-pool` |
| CNI Chaining | `portmap` |
| kube-proxy Replacement | `false` |
| Host Legacy Routing | `true` |
| Policy Enforcement | `never` |

### Address Allocation

Cilium allocates a dedicated `/24` workload address range to each Kubernetes node from the cluster-wide pod network.

| Address Range | Responsibility |
| :--- | :--- |
| `192.168.1.0/24` | Node management and transport |
| `10.245.0.0/16` | Active Cilium workload network |
| `10.244.0.0/16` | Legacy Talos Node CIDR allocation |

> [!IMPORTANT]
> kube-proxy must use `10.245.0.0/16` as its ClusterCIDR. The separate Talos Node CIDR allocation must not be changed as incidental networking maintenance.

## Talos Integration

Talos delegates CNI management to Cilium.

```yaml
cluster:
  network:
    cni:
      name: none
```

The following integration settings are deliberate:

| Setting | Reason |
| :--- | :--- |
| `bpf.autoMount.enabled: false` | Talos manages bpffs |
| `cgroup.autoMount.enabled: false` | Talos manages cgroup mounts |
| `bpf.hostLegacyRouting: true` | Compatibility with Talos host DNS |
| `cni.install: true` | Cilium owns CNI installation |
| `cni.customConf: false` | Cilium generates its CNI configuration |
| `cni.uninstall: false` | Preserve CNI configuration during removal operations |

The Cilium agent capability configuration excludes `SYS_MODULE`, as Talos does not permit Kubernetes workloads to load kernel modules.

> [!CAUTION]
> Do not enable Cilium-managed kernel filesystem mounts, eBPF host routing, or kube-proxy replacement without reviewing the Talos integration requirements.

Longhorn's V1 storage engine depends on host-originated iSCSI connectivity.

Longhorn internal traffic restrictions remain disabled to preserve attachment and detachment compatibility with Talos and Cilium.

See [[Talos Linux]] and [[Longhorn]].

## Service Routing and HostPort

Kubernetes continues to use kube-proxy for Service routing.

The standard portmap CNI plugin provides HostPort support without requiring Cilium's kube-proxy replacement.

This supports the WotLK game-server listeners:

| Workload | Node | HostPort |
| :--- | :--- | ---: |
| WotLK Authserver | `metal7` | 3724/TCP |
| WotLK Worldserver | `metal4` | 8085/TCP |

Both workloads use the Cilium pod network rather than host networking.

Their administrative and database interfaces are not exposed through HostPort.

> [!IMPORTANT]
> Do not remove portmap chaining or enable kube-proxy replacement simply to change HostPort behaviour. Existing game-server routing depends on this configuration.

## Network Policy

Cilium is configured with:

```yaml
policyEnforcementMode: never
```

Kubernetes NetworkPolicy resources are maintained in Git, but Cilium does not currently enforce them.

### Enforcement Strategy

Before enabling enforcement, document and validate:

- DNS resolution.
- Application-to-database and cache connectivity.
- Cloudflare Tunnel and Gatus access.
- Backup and external storage traffic.
- Application-specific ingress and egress.
- Infrastructure and host-level networking requirements.

> [!WARNING]
> Do not enable global policy enforcement or introduce blanket default-deny policies without a separately reviewed rollout plan.

Policy design and enforcement changes must be handled as deliberate security projects.

See [[Identity and Access]] and [[Kyverno]].

## Optional Features

The cluster intentionally operates a reduced Cilium feature set.

| Feature | Status |
| :--- | :--- |
| Hubble | Disabled |
| Hubble Relay | Disabled |
| Hubble UI | Disabled |
| Envoy | Disabled |
| Layer 7 Proxy | Disabled |
| Prometheus Integration | Disabled |
| ServiceMonitor | Disabled |
| TLS Secret Synchronisation | Disabled |

The `cilium-secrets` namespace is retained for potential future TLS-aware policies and uses restricted Pod Security Admission.

Monitoring is provided through Gatus, Upptime, Kubernetes diagnostics, and direct Cilium health checks.

> [!NOTE]
> Geneve provides encapsulation, not encryption. Encrypted external connectivity is provided separately through WireGuard and TLS.

## GitOps Deployment

Cilium has a dedicated Flux Kustomization that depends on the core infrastructure reconciliation.

| Flux Resource | Namespace | Interval |
| :--- | :--- | :--- |
| Kustomization | `flux-system` | 10 minutes |
| OCIRepository | `flux-system` | 12 hours |
| HelmRelease | `kube-system` | 30 minutes |

### Supply Chain Security

The Cilium Helm chart is retrieved from:

`oci://quay.io/cilium/charts/cilium`

Flux verifies the chart's keyless Cosign signature against the upstream Cilium GitHub Actions identity.

The OCI artifact is pinned by SHA-256 digest.

> [!IMPORTANT]
> Preserve the OCI digest and signature verification configuration during upgrades. Do not switch to an unsigned or unpinned source to bypass verification failures.

See [[Flux GitOps]].

## Availability and Resource Management

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit |
| :--- | ---: | ---: | ---: | ---: |
| Agent | 100m | 1 | 256Mi | 512Mi |
| Operator | 100m | 500m | 128Mi | 256Mi |

### Rollout Protection

| Setting | Configuration |
| :--- | :--- |
| Agent Update Strategy | RollingUpdate |
| Maximum Unavailable Agents | 1 |
| Automatic Agent Rollout | Enabled |
| Operator Replicas | 2 |
| Operator Disruption Budget | Minimum 1 available |
| Agent Priority | `system-node-critical` |
| Operator Priority | `system-cluster-critical` |

Automatic agent rollouts ensure CNI configuration changes regenerate the underlying host CNI configuration.

## Diagnostics

### Basic Health Checks

```bash
# Cilium agents and kube-proxy
kubectl -n kube-system get daemonset cilium,kube-proxy

# Cilium operator
kubectl -n kube-system get deployment cilium-operator

# Cilium node information
kubectl get ciliumnodes

# Flux reconciliation
flux get kustomization cilium

# Helm release
flux get helmrelease cilium -n kube-system

# OCI chart source and verification status
kubectl -n flux-system get ocirepository cilium
```

### Cilium Agent Diagnostics

Select the Cilium pod running on the affected node.

```bash
kubectl -n kube-system get pods -l k8s-app=cilium -o wide

kubectl -n kube-system exec "$CILIUM_POD" \
  -c cilium-agent -- cilium-dbg status --brief

kubectl -n kube-system exec "$CILIUM_POD" \
  -c cilium-agent -- cilium-health status
```

Set `CILIUM_POD` to the selected agent pod before running the commands.

### Cluster Health Gate

The repository provides a comprehensive, read-only validation script.

Run from the root of `homelab-infra`:

```bash
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"
export TALOSCONFIG="$HOME/.config/talos/cooked-k8s/talosconfig-entra"

./scripts/cilium-primary-health.sh
```

For planned node maintenance:

```bash
./scripts/cilium-primary-health.sh --node metal4
```

The script checks:

- Kubernetes node readiness and management addresses.
- Cilium agents, operator and peer connectivity.
- CNI configuration and portmap availability.
- Pod address allocation and kube-proxy configuration.
- Residual Flannel or migration resources.
- Longhorn health and Flux reconciliation.

The optional node argument also reports Longhorn replica and attachment load.

> [!TIP]
> Use this health gate before Cilium, Talos, Kubernetes, Longhorn, or physical node maintenance.

### HostPort Validation

A dedicated script can validate HostPort connectivity from the administrator workstation.

```bash
./scripts/cilium-hostport-probe.sh --node metal7
./scripts/cilium-hostport-probe.sh --node metal4
```

> [!NOTE]
> Unlike the primary health gate, this script creates a temporary test Deployment on TCP port 39080 and attempts to remove it on exit. It requires workload creation permissions.

## Node Address Recovery

Cilium creates host-side addresses within its pod network. Kubernetes must continue advertising each node's management LAN address.

If a node advertises a Cilium address as its `InternalIP`:

1. Stop further maintenance.
2. Identify the correct address from the private Talos inventory.
3. Review and validate the node-specific kubelet IP patch.
4. Repair the Talos configuration.
5. Validate Cilium, Kubernetes and Longhorn before continuing.

> [!CAUTION]
> Never manually patch Kubernetes Node status or CiliumNode addresses. Correct the underlying Talos kubelet configuration instead.

## Upgrades and Maintenance

Cilium upgrades require a reviewed maintenance window.

1. Run the primary Cilium health gate.
2. Review the new chart and Talos compatibility.
3. Preserve the existing networking and security settings.
4. Verify the OCI digest and signature configuration.
5. Merge the reviewed GitOps change.
6. Monitor the rolling agent update.
7. Repeat the health gate and verify application connectivity.

The HelmRelease uses `RetryOnFailure` rather than automatic rollback or uninstall remediation.

> [!WARNING]
> A failed CNI upgrade can affect connectivity across the entire cluster. Preserve the failed release for diagnosis and follow a reviewed recovery procedure rather than uninstalling Cilium.

---

## Related Documentation

- [[Network Architecture]]
- [[Talos Linux]]
- [[Kubernetes]]
- [[Flux GitOps]]
- [[Kyverno]]
- [[Longhorn]]
- [[Cluster Maintenance]]
- [[Troubleshooting Guide]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| HelmRelease | [helmrelease.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/cilium/helmrelease.yaml) |
| OCI Source | [ocirepository.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/cilium/ocirepository.yaml) |
| Flux Kustomization | [cilium-kustomization.yaml](https://github.com/RovxBot/homelab-infra/blob/main/clusters/home/infrastructure/cilium-kustomization.yaml) |
| Health Gate | [cilium-primary-health.sh](https://github.com/RovxBot/homelab-infra/blob/main/scripts/cilium-primary-health.sh) |
| HostPort Probe | [cilium-hostport-probe.sh](https://github.com/RovxBot/homelab-infra/blob/main/scripts/cilium-hostport-probe.sh) |
