# GPU Operator

[Home](Home) / [Cluster Architecture](Cluster-Architecture) / **GPU Operator**

The NVIDIA GPU Operator advertises the cluster's NVIDIA GPU to Kubernetes workloads. **Talos owns the host NVIDIA driver and container toolkit**; the Operator discovers the pre-installed device, provides scheduling components and validates the integration. It must not attempt to replace the Talos-managed host driver.

| Property | Current design |
| --- | --- |
| Namespace | `gpu-operator` |
| Deployment | Flux HelmRelease, NVIDIA GPU Operator chart `v26.7.2` |
| Host drivers and toolkit | Talos system extensions; Operator installation disabled |
| RuntimeClass | `nvidia` |
| Device plugin | Enabled; one GPU-bearing node targeted |
| Feature discovery | NVIDIA and Node Feature Discovery enabled |
| Primary GPU consumer | Jellyfin on `metal4` |

## Architecture

```mermaid
flowchart TD
    Talos[Talos NVIDIA extensions] --> Host[GPU-equipped node]
    Host --> Plugin[NVIDIA device plugin]
    Plugin --> Sched[Kubernetes allocatable GPU resource]
    Sched --> Jellyfin[Jellyfin with RuntimeClass nvidia]
    Operator[Flux-managed GPU Operator] --> Plugin
    Operator --> GFD[GPU feature discovery / validator]
```

The installed HelmRelease disables `driver` and `toolkit` management, sets `hostPaths.driverInstallDir: /usr/local`, and enables the device plugin and GPU feature discovery. CUDA or driver tooling inside an application container cannot fix an incompatible host kernel extension. MIG and vGPU management are disabled; DCGM exporter and Prometheus monitoring are intentionally not deployed.

The dedicated Namespace permits the privileged workloads needed by the NVIDIA Operator, while ordinary application namespaces use their own Pod Security Admission requirements. The GPU Operator's elevated privilege is **not** inherited by Jellyfin or other Pods.

## Application scheduling

Jellyfin uses `runtimeClassName: nvidia`, selects `metal4`, and requests one `nvidia.com/gpu` device. Its media libraries remain on external NFS and its configuration on Longhorn; GPU scheduling does not change storage ownership. See [[Media Stack]].

The resource request is exclusive to the scheduler: a second workload requesting the same single advertised GPU may remain Pending. Do not remove GPU resource limits, change RuntimeClass handlers or move Jellyfin to another node without confirming that host's driver, toolkit and capabilities.

## Operate

Inspect Kubernetes's advertised resource and the Operator's component status:

```bash
kubectl -n gpu-operator get helmrelease gpu-operator
kubectl -n gpu-operator get pods,daemonsets,deployments
kubectl get runtimeclass nvidia
kubectl describe node metal4
kubectl -n media get deployment jellyfin
kubectl -n media describe pod -l app=jellyfin
```

In the node description, check `Capacity` and `Allocatable` for `nvidia.com/gpu`, as well as the allocated resources section. A Ready Operator alone does not prove hardware transcoding works. Verify a real Jellyfin playback/transcode session when changing drivers, device plugins or media configuration.

### Upgrades

1. Record the current Talos schematic/extensions, NVIDIA driver and runtime compatibility.
2. Confirm a usable recovery point for Jellyfin state and maintenance access to `metal4`.
3. Review the GPU Operator chart and the host/runtime compatibility matrix independently.
4. Submit a focused GitOps PR and run image/manifest/security validation.
5. After Flux reconciliation, verify plugin registration and a real GPU-consuming workload.

> [!WARNING]
> Do not enable the Operator-managed driver or toolkit as a routine troubleshooting step on Talos. Host driver changes require a separately reviewed Talos update with a node recovery route.

## Troubleshoot

| Symptom | First investigation |
| --- | --- |
| GPU not allocatable | Host driver/extensions, NFD labels and device plugin logs |
| Pod Pending | `nvidia.com/gpu` availability, node selector and quota |
| Runtime handler error | `RuntimeClass nvidia` and Talos container toolkit |
| Jellyfin Ready but no hardware transcode | Real playback/transcode logs and codec support |
| Operator upgrade blocked | HelmRelease conditions, chart compatibility and node resources |

## Related pages

- [[Talos Linux]] · [[Kubernetes]] · [[Media Stack]] · [[Flux GitOps]]
- [GPU Operator manifests](https://github.com/RovxBot/homelab-infra/tree/main/infra/gpu-operator) · [Jellyfin deployment](https://github.com/RovxBot/homelab-infra/blob/main/apps/jellyfin/deployment.yaml)
