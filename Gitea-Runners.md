# Gitea runners

[Home](Home) / [Gitea](Gitea) / **Gitea Runners**

Gitea Actions uses two self-hosted Linux runner pools backed by Kubernetes job Pods. Each controller polls Gitea for work and creates isolated, short-lived jobs instead of relying on host Docker sockets or a privileged Docker-in-Docker service.

| Pool | Job namespace | Advertised capacity | Workload |
| --- | --- | --- | --- |
| Core Linux | `gitea-jobs` | 4 concurrent jobs | `ubuntu-24.04`, DR test and sanitizer labels |
| `wowdecomp-linux` | `wowdecomp-ci-jobs` | 4 concurrent jobs | Private Linux client builds |

Controllers run as `gitea-runner` and `wowdecomp-linux-runner` Deployments in `gitea-runners`, each with **one** replica. Each has independent registration state and local action cache. The controllers create job Pods only when work is queued; advertised slots are **not** permanently reserved CPU or memory.

## Job execution

```mermaid
flowchart LR
    Gitea[Gitea Actions] -->|Queue job| Controller[Runner controller]
    Controller -->|Scoped Kubernetes API| Job[Ephemeral job Pod]
    Image[Digest-pinned toolchain] --> Job
    Job -->|Status / artifacts| Gitea
    Job -->|Cleanup| Gone[Job removed]
```

The core pool requests **1 CPU, 1 GiB memory and 2 GiB ephemeral storage** per job, with limits of **2 CPU, 4 GiB and 8 GiB**. The `wowdecomp-linux` pool requests **2 CPU, 2 GiB and 4 GiB ephemeral**, with limits of **3 CPU, 8 GiB and 32 GiB**. These are per-job requests/limits; actual concurrency depends on available node capacity and job namespace quotas.

Workspaces and build caches are ephemeral `emptyDir` volumes. The full-client toolchain is a private digest-pinned Gitea image. Its build cache is private to the job and does not impose a shared Longhorn RWO node-placement constraint; a retained old cache PVC remains available for rollback rather than active use.

## Security boundaries

The controller's ServiceAccount can create, list, inspect and remove job Pods and temporary Secrets within its designated job namespace. Jobs do not receive Kubernetes API tokens, host sockets or broad cluster authority. The ordinary core job runs as an unprivileged UID with dropped capabilities and runtime-default seccomp.

The sanitizer and `wowdecomp` toolchain jobs have narrowly defined image-bound exceptions needed for their tested build processes. The `wowdecomp` job image may use a controlled root identity and specified capabilities inside its Pod, but **not** privileged containers or unrestricted host access. Separate namespace policies enforce the exact allowed image and job shape.

> [!WARNING]
> A runner toolchain update changes the job security boundary. Review its digest, namespace policy, required capabilities and real CI acceptance together. Do not loosen admission or attach a Docker socket to bypass a failed build.

The main runner namespace remains PSA restricted. Job namespaces have deliberate admission exceptions and explicit resource quotas rather than blanket trust.

## Operate

```bash
kubectl -n gitea-runners get deployments,pods,pvc,services
kubectl -n gitea-jobs get pods,resourcequota
kubectl -n wowdecomp-ci-jobs get pods,resourcequota
flux get kustomizations -A
```

Check the Gitea runner registration and current job status alongside Kubernetes. Runner readiness is monitored by Gatus, but controller readiness does not prove a queued build can be scheduled or complete.

Policy admission can be checked with the repository's reviewed harness:

```bash
python3 ops/gitea/check-job-policy.py --server
python3 ops/gitea/check-job-policy.py --pool wowdecomp --server
```

These checks validate admission expectations. They do not substitute for a real build and artifact retrieval test.

### Troubleshoot

| Symptom | First check |
| --- | --- |
| Job queued indefinitely | Runner connectivity, free slot and registration |
| Pod Pending | Node capacity, quota, placement and admission events |
| Pod rejected | Exact pinned image and namespaced job policy |
| Build slow | Actual scheduled CPU/memory and image/cache behaviour |
| Runner offline | Controller readiness and retained registration PVC |
| Jobs cancelled during upgrade | Runner shutdown grace and active job state |

Do not scale a controller to multiple replicas against a shared runner registration file. Review and drain active jobs before changing controller config; a restart can cancel running work after its grace period.

## Related pages

- [[Gitea]] · [[CI and GitHub Actions]] · [[Kubernetes RBAC]] · [[Cluster Maintenance]]
- [Runner manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/gitea-runners).
- [Detailed runner operating notes](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/runners.md).
