# Disaster recovery

[Home](Home) / [Backup and Recovery](Backup-and-Recovery) / **Disaster Recovery**

Disaster recovery rebuilds the `cooked-k8s` control plane, restores independent access to GitOps and off-site backups, and recovers application data **without overwriting evidence or surviving healthy volumes**. This page defines the recovery order and decision boundaries; exact Talos, Longhorn and Gitea restoration commands remain in their specialist runbooks.

## Recovery dependencies

```mermaid
flowchart TD
    Access[Independent recovery access and credentials] --> Network[LAN / VPN / OCI connectivity]
    Network --> Talos[Talos and Kubernetes control plane]
    Talos --> CNI[Cilium and API services]
    CNI --> Flux[Trusted GitOps source and Flux]
    Access --> SOPS[SOPS age identity]
    SOPS --> Flux
    Flux --> Storage[Longhorn and external NFS paths]
    Access --> B2[B2 / Restic credentials]
    Storage --> Restore[Isolated application data restore]
    B2 --> Restore
    Restore --> Apps[Applications and verified service recovery]
```

The diagram shows **logical dependencies**, not a universal command sequence. Some services may need temporary controlled recovery manifests before ordinary Flux reconciliation can resume. Do not start a GitOps restore that overwrites an intentionally isolated recovery volume.

## Recovery material

Store independently accessible, encrypted copies of the required inputs:

| Material | Why it is needed |
| --- | --- |
| Talos machine/cluster recovery archives | Restore or rebuild control planes and etcd |
| Certificate-based Talos and Kubernetes recovery credentials | Recover access without Entra |
| GitOps source snapshot or independent Git bundle | Restore reviewed infrastructure configuration |
| SOPS age identity | Decrypt Kubernetes and Terraform secret material |
| B2 access keys and Restic passwords | Retrieve and decrypt off-site backup data |
| Gitea bootstrap archive | Recover local Git, repositories and its own credentials |

The private recovery repository and encrypted archives must be usable even if the cluster, Microsoft Entra, Gitea, GitHub or public DNS is unavailable. Never store the only decryption credential solely inside the archive or repository it unlocks.

## Recovery decision sequence

1. **Assess the failure boundary.** Determine whether this is a workload outage, lost storage node, broken GitOps state, identity failure or complete cluster loss. Do not escalate directly to full reconstruction.
2. **Preserve evidence and healthy state.** Record surviving node, PV/PVC and backup identities. Do not wipe nodes, prune namespaces, clear SOPS identities or delete damaged volumes to make reconciliation pass.
3. **Verify independent credentials.** Confirm recoverable Talos, Kubernetes, SOPS and B2/Restic access without displaying secrets in public logs.
4. **Restore a trustworthy control plane.** Follow the private Talos recovery documentation, preserving etcd quorum or restoring from a qualified backup as the chosen scenario requires.
5. **Establish cluster networking and management access.** Confirm Cilium primary networking, kube-proxy and API health. Keep `policyEnforcementMode: never` unchanged.
6. **Restore GitOps deliberately.** Use a trusted infrastructure source and required Flux bootstrap material. Confirm the age decryption identity before reconciling encrypted applications.
7. **Restore storage dependencies.** Validate Longhorn disks, CSI, healthy replica placement, external NFS availability and B2 backup inventory before attaching or restoring application claims.
8. **Restore application data into isolated storage.** Verify integrity, application version compatibility, authentication and referenced external data before cutover.
9. **Reopen services and verify stable recovery.** Validate monitoring, backups, repository access and representative application functions, then document remaining gaps.

> [!CAUTION]
> Never run an unreviewed full-cluster restore over partially healthy infrastructure. Choose a documented failure scenario, verify its backup and recovery inputs, and preserve original PV/PVC identities until an isolated restore is proven.

## Recovery scenarios

### Identity provider or tunnel outage

Use independent certificate-based Kubernetes/Talos access and permitted private WireGuard/LAN paths. Gitea's local recovery administrator can be reached via a trusted localhost port-forward. An unavailable public hostname or Entra login does not imply data loss.

### Network policy rollback rehearsal

Keep an offline copy of pinned bootstrap and policy rollback inputs and verify tested client-certificate Kubernetes and Talos access to each control plane by IP. Rehearse restoring the exact policy boundary in an isolated environment with Flux and cluster DNS unavailable, a fail-closed webhook and an interrupted write. Read back the exact API state and verify normal admission and application health before resuming GitOps. The independent direct-access baseline passed on 6 December 2026 ACDT. The isolated rehearsal remains pending. [Rehearsal design and approval](https://github.com/RovxBot/homelab-infra/issues/2350#issuecomment-7448160326)

### Direct control-plane access

Retain a trusted LAN route and current escrowed credentials for authenticated, TLS-verified Kubernetes TCP 6443 and Talos TCP 50000 access to each literal control-plane IP. Repeat these tests using the offline recovery inputs when Flux and cluster DNS are unavailable in the isolated rehearsal. Recheck the separate remote administrator route end to end before qualification. [Direct-access baseline and pending rehearsal](https://github.com/RovxBot/homelab-infra/pull/2429)

### Storage or application failure

Use [[Longhorn]] and [[Backup and Recovery]] to select a completed remote recovery point. Restore into new storage and validate data/app consistency. Longhorn volume snapshots alone may not be transactional across multiple PVCs; Gitea cold backups and Immich media/database restoration have separate procedures.

### Local Git unavailable

The GitOps infrastructure source is GitHub, while active `wowdecomp` work is Gitea-primary. Preserve this difference. An independent Gitea bootstrap bundle contains tested inputs for bringing local development services back without treating GitHub imports as a source of current working history.

The retained failover exercise is historical and mirror-only. Its default `wowdecomp` source is writable-primary and ineligible. Follow [Gitea's mirror-only exercise gates](Gitea#historical-mirror-only-exercise): explicitly select and verify a protected read-only mirror before any invocation, and do not execute the exercise if none is eligible. Keep all writes in disposable scratch targets and preserve production sources, protection bundles, independent backups and isolated restore gates. Do not re-enable imports or promote repositories for a drill; scratch success does not establish production recovery acceptance.

### Complete cluster loss

Recover trusted Talos and etcd state, then CNI/API/Flux, storage, applications and independent monitoring in that order as far as the scenario permits. A full end-to-end complete-cluster-loss drill and guaranteed RTO are **not established by the presence of periodic backups**. Treat untested steps as acceptance gaps, not assumed capabilities.

## Validate recovered service

| Verification | Required evidence |
| --- | --- |
| Access | Authorised administration and independent break-glass path |
| GitOps | Expected source revision and Ready reconciliations |
| Storage | Bound claims, healthy replicas and no unexpected identity replacement |
| Application data | Restored database/files and functional application test |
| Security | SOPS decryption, identity boundaries and required policy checks |
| Monitoring | Fresh healthy observations and appropriately resolved incidents |
| Backups | A new independently readable recovery point after restoration |

## Related pages

- [[Backup and Recovery]] · [[SOPS and Secrets]] · [[Talos Linux]] · [[Flux GitOps]]
- [[Longhorn]] · [[Gitea]] · [[WireGuard]] · [[Monitoring and Alerts]]
- [Gitea independent bootstrap procedure](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/github-failover.md#infrastructure-bootstrap-without-github).
- [Gitea isolated restore verification](https://github.com/RovxBot/homelab-infra/blob/main/docs/gitea/backup-restore.md).
