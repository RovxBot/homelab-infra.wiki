# Homepage

[Home](Home) / [Application Catalog](Application-Catalog) / **Homepage**

Homepage is the `cooked-k8s` landing page for applications, bookmarks and selected infrastructure status. Its dashboard consumes Kubernetes information through a limited ServiceAccount; a separate `pod-report` service supplies health evidence to Gatus. The dashboard is **not** the authoritative incident store or a substitute for the Kubernetes API.

| Property | Current design |
| --- | --- |
| Namespace | `homepage` |
| Dashboard | `homepage` Deployment |
| Assets | `homepage-assets` Deployment and Service |
| Health publisher | `pod-report` infrastructure Deployment |
| Dashboard access | `homepage.cooked.beer`, trusted-LAN NodePort `30300` |
| Configuration | Git-managed ConfigMaps and dashboard assets |

## Architecture

```mermaid
flowchart TD
    Viewer[Browser] -->|HTTPS| Tunnel[Cloudflare Tunnel]
    Tunnel -->|Application route| Home[Homepage dashboard]
    Tunnel -->|Static asset route| Assets[Homepage assets]
    Home -->|Read-only API| API[Kubernetes API]
    Home -->|Application widgets| Services[Configured services]
    Report[pod-report] -->|health.json| Gatus[Gatus]
    Gatus -->|Health incidents| GitHub[GitHub Issues]
```

The dashboard's UI configuration lives in [`apps/homepage/config`](https://github.com/RovxBot/homelab-infra/tree/main/apps/homepage). Service entries, bookmarks, widgets, Kubernetes settings, CSS and browser enhancements are reviewed as ordinary GitOps changes. The assets Deployment serves a separate static route rather than extending the dashboard's Kubernetes API permissions.

## Component responsibilities

**Homepage** renders the service directory and configured widgets. It reads selected Kubernetes node, Pod and metrics information but does not control Deployments or repair failed applications.

**Homepage assets** supplies the separately maintained images and other static resources used by the dashboard. Its storage and lifecycle are independent of application status data.

**Pod report** is a separate read-only infrastructure service in the same namespace. It publishes bounded cluster-health and Kubescape-assessment reports used by Gatus. Its health checks, freshness requirements and incident handling belong to [[Monitoring and Alerts]], not the Homepage UI.

## Kubernetes access

The Homepage ServiceAccount has a ClusterRole that allows `get` and `list` for selected resources:

- Namespaces, nodes and pods.
- Ingresses.
- Node and pod metrics from the Kubernetes metrics API.

It does not receive broad Kubernetes admin permissions. Homepage should not be granted Secrets access or workload mutation rights to make a display widget work.

> [!IMPORTANT]
> A service link, widget badge or successful dashboard page load does not establish that the downstream application is healthy. Use the relevant application checks and [[Monitoring and Alerts]] when investigating an outage.

The dashboard's list of allowed request hosts is declared in its Deployment. Changes to Cloudflare routing, the internal Service or trusted-LAN entry should preserve those host settings and avoid adding unreviewed public paths.

## Configuration and upgrades

Review `settings.yaml`, `services.yaml`, `widgets.yaml` and related files before changing layout or integrations. Service credentials must never be embedded in public ConfigMaps or client-side JavaScript. Keep sensitive integration values in approved Secrets and use a server-side integration pattern if an API requires credentials.

`homepage` and `homepage-assets` run as separate workloads. A broken image or asset route may affect presentation without bringing down the dashboard application. Check the correct Service and Deployment before rolling back unrelated components.

See [Homepage manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps/homepage) and [pod-report sources](https://github.com/RovxBot/homelab-infra/tree/main/infra/pod-report).

Homepage Assets serves `/assets/998981.jpg` from a CI-built, digest-pinned
NGINX image. The Pod uses an ephemeral `/tmp` and disables API token
automount. On 6 December 2026 ACDT, the Service and authenticated Cloudflare
route returned identical JPEG bytes matching the source. Gatus separately
verified the in-cluster image and the unauthenticated Access redirect. Keep
the original Bound PVC for rollback pending a separate disposition decision.
[Image and rollout evidence](https://github.com/RovxBot/homelab-infra/pull/2423)

## Operate

Check the three workloads independently:

```bash
kubectl -n homepage get deployments,pods,services,pvc
kubectl -n flux-system get kustomization apps-homepage
kubectl -n homepage get service homepage homepage-assets pod-report
```

Inspect the source of dashboard content before assuming Kubernetes data is stale:

```bash
kubectl -n homepage describe deployment homepage
kubectl -n homepage describe deployment homepage-assets
kubectl -n homepage describe deployment pod-report
```

A healthy deployment has its expected replicas available. Verify the dashboard route in a browser and confirm both ordinary service links and assets load. For cluster-health evidence, use the Gatus endpoints and collector timestamps rather than trusting cached widget data.

| Symptom | First investigation |
| --- | --- |
| Homepage returns an error | Dashboard readiness, allowed-host configuration and tunnel route |
| Service cards disappear | Git-managed service configuration and generated ConfigMap |
| Images do not display | Assets Deployment, Service and asset route |
| Kubernetes widgets are blank | Homepage RBAC, metrics API and pod logs |
| Gatus cluster-health alert fires | `pod-report` output and evidence freshness, not dashboard layout |
| Unexpected access failure | Public hostname, LAN NodePort and configured application authentication |

## Related pages

- [[Application Catalog]] · [[Monitoring and Alerts]] · [[Kubernetes RBAC]]
- [[Cloudflare Tunnel]] · [[Gitea]] · [[Flux GitOps]]
- [Homepage configuration](https://github.com/RovxBot/homelab-infra/tree/main/apps/homepage).
