# Application catalog

[Home](Home) / **Application Catalog**

The application catalog is a starting point for services deployed to `cooked-k8s`. It groups related components by purpose and identifies their primary namespace, access model and operational dependencies without duplicating each HelmRelease or Deployment manifest.

> [!NOTE]
> A catalog entry means the service is declared in the GitOps repository; it is not a live uptime guarantee. Use [[Monitoring and Alerts]] and Kubernetes status for current health.

OpenBrew is retired from the maintained catalog by the [maintainer decision](https://github.com/RovxBot/homelab-infra/issues/2299#issuecomment-7206458691). [PR #2330](https://github.com/RovxBot/homelab-infra/pull/2330) proposes the repository and deployment removal. Cluster rollout, permanent storage deletion and external cleanup remain pending; catalog removal does not claim those gates have passed. The former application page is preserved in Wiki Git history.

## Personal and productivity services

| Application | Namespace | Purpose / access |
| --- | --- | --- |
| [[Immich]] | `immich` | Photos and videos; public OCI edge and native application login |
| [[Vaultwarden]] | `security` | Encrypted password vault; Entra-integrated authentication |
| Home Assistant | `home-assistant` | Home automation, dashboards and local integrations |
| [[Stirling PDF]] | `stirling-pdf` | PDF conversion and processing; Entra OIDC |
| [[Memos]] | `memos` | Notes and writing |
| [[Wger]] | `wger` | Fitness and activity management |
| [[Invoice Ninja]] | `invoiceninja` | Invoicing and business records |

The exact public route configuration belongs to [[Cloudflare Tunnel]] and [[Network Architecture]]. Service identities and access controls are described in [[Identity and Access]].

## Media and entertainment

| Application | Namespace | Purpose |
| --- | --- | --- |
| [[Media Stack]] (Jellyfin) | `media` | Media playback; OCI public edge with native authentication |
| Jellyseerr ([[Media Stack]]) | `media` | Media requests |
| Sonarr / Radarr ([[Media Stack]]) | `media` | TV and film library automation |
| Prowlarr ([[Media Stack]]) | `media` | Indexer management |
| SABnzbd ([[Media Stack]]) | `media` | Download processing |
| [[Koito]] | `koito` | Listening history and ListenBrainz-compatible scrobbling |

The media stack uses multiple Services with distinct connectivity and authentication needs. Do not assume a Cloudflare Access browser gate can be added to machine-to-machine or native playback clients without testing them.

## Home and local services

| Application | Namespace | Purpose |
| --- | --- | --- |
| [[BirdNET-Go]] | `birdnet-go` | Local bird-sound detection from network camera audio |
| [[Mosquitto MQTT]] | Infrastructure-managed | MQTT message distribution for integrations |
| [[Homepage]] | `homepage` | Application landing page and infrastructure status presentation |
| Homepage assets | `homepage` | Separately served static dashboard assets |

BirdNET-Go publishes events to Home Assistant via MQTT. Homepage's `pod-report` component also provides a health endpoint used by Gatus; it is not a general-purpose log archive.

## Gaming and development

| Application | Namespace | Purpose |
| --- | --- | --- |
| [[AzerothCore WotLK]] | `wotlk` | WoW 3.3.5a game world, auth, databases and custom modules |
| [[SkyFire MoP]] | `mop` | Separate Mists of Pandaria game realm |
| [[Grimguzzler Registration]] | `wotlk` | Game account registration frontend |
| [[Gitea]] | `gitea` | Private Git, Actions, issues, releases and recovery |
| [[Gitea Runners]] | `gitea-runners` | Two on-demand Linux CI runner pools |

AzerothCore and MoP image builds are controlled by distinct GitHub Actions workflows. Game server credentials and database data are separate from immutable image build artifacts.

## Platform services

| Platform capability | Documentation |
| --- | --- |
| Kubernetes networking | [[Cilium]] · [[Network Architecture]] |
| Namespace provisioning | [[Namespace Onboarding]] |
| GPU scheduling | [[GPU Operator]] |
| MQTT distribution | [[Mosquitto MQTT]] |
| Architecture decisions | [[Architecture Decisions]] |
| Storage maintenance | [[Longhorn Maintenance]] |
| Persistent volumes | [[Longhorn]] |
| Encrypted configuration | [[SOPS and Secrets]] |
| Identity and access | [[Microsoft Entra ID]] · [[Kubernetes RBAC]] |
| Security assessments | [[Kubescape]] |
| Health and incident management | [[Monitoring and Alerts]] |
| Operator diagnostics | [[Kubernetes Diagnostics]] |
| Backups and recovery | [[Backup and Recovery]] · [[Disaster Recovery]] |

## Add or change an application

Add an application by reviewing its manifest directory under [`apps/`](https://github.com/RovxBot/homelab-infra/tree/main/apps), choosing an explicit Flux owner, securing its namespace and Secrets, and validating storage, authentication and backup boundaries. New namespaces may use the explicit, reviewed opt-in bundle documented in [[Namespace Onboarding]]. A separate page is warranted when a service has important recovery, identity or operational complexity.

After deployment, confirm representative health and update the catalog entry. Keep image pins, ephemeral IPs and transient replica counts in Git or live monitoring rather than reproducing them here.

## Related pages

- [[Cluster Architecture]] · [[Flux GitOps]] · [[Cloudflare Tunnel]] · [[Home Assistant]]
- [[Namespace Onboarding]] · [[Architecture Decisions]]
- [Application manifests](https://github.com/RovxBot/homelab-infra/tree/main/apps).