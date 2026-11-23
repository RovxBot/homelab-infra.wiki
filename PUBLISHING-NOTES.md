# Nine-page wiki expansion — publishing notes

Created for `RovxBot/homelab-infra` GitHub Wiki, 23 November 2026, using the current public infrastructure repository and read-only Kubernetes status. These are **new pages**, not in-place modifications to the existing Wiki; the separate `.wiki.git` repository contents were unavailable for line-by-line diff. No existing wiki pages or GitOps resources were changed.

## New files

- `Monitoring-and-Alerts.md`
- `Gitea.md`
- `CI-and-GitHub-Actions.md`
- `Gitea-Runners.md`
- `Kubernetes-Diagnostics.md`
- `Cluster-Maintenance.md`
- `Disaster-Recovery.md`
- `Application-Catalog.md`
- `Immich.md`

## Suggested `_Sidebar.md` update

Keep your current sections and add these GitHub Wiki links in their matching categories:

```markdown
### Identity and security
- [[Kubernetes Diagnostics]]

### Storage and recovery
- [[Disaster Recovery]]

### Operations and automation
- [[Monitoring and Alerts]]
- [[Cluster Maintenance]]
- [[CI and GitHub Actions]]
- [[Gitea]]
- [[Gitea Runners]]
- [[Renovate]]

### Applications
- [[Application Catalog]]
- [[Immich]]
- [[Home Assistant]]
```

This is a **section-level example**, not a complete replacement sidebar. Preserve its existing links and remove duplicated entries when merging.

## Editorial notes

- Gitea `wowdecomp` is local-primary; older `docs/gitea/repository-mirroring.md` contains historic GitHub-primary instructions and must not be treated as the current operating model.
- The Gitea page deliberately links the operational ledger and backup runbook for recovery detail rather than reproducing destructive commands.
- Disaster Recovery defines dependency and proof gates. It does **not** claim an accepted full-cluster catastrophe test or guaranteed RTO.
- The Immich page distinguishes external NFS media files from Longhorn PostgreSQL data. Backup schedules are not the same as verified completed recovery points.
- Monitoring distinguishes an application check, a fresh security assessment and evidenced resolution of an incident.
- Gitea runner privileges are not homogeneous: the core pool is restrictive, while the client toolchain has reviewed, image-bound exceptions.
- No secrets, tenant-specific IDs, passwords or private diagnostic output are included.

## Publishing validation

Render the pages after adding them to `.wiki.git`, verify Mermaid diagrams and GitHub alert formatting, and use `git diff --check` plus a sidebar link inspection before commit.
