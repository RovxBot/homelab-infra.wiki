# SOPS and secrets

[Home](Home) / [Identity and Access](Identity-and-Access) / **SOPS and Secrets**

SOPS encrypts sensitive YAML values before they enter the public infrastructure repository. age supplies the encryption identity; Flux decrypts Kubernetes Secrets during reconciliation. OCI Terraform uses a separate CI-controlled materialisation workflow rather than relying on Flux.

## Secret flow

```mermaid
flowchart LR
    Editor[Authorised editor] -->|SOPS encryption| Git[Git ciphertext]
    Git -->|Flux reconciliation| SOPS[Flux SOPS decryption]
    Age[Protected age identity] --> SOPS
    SOPS --> Secret[Kubernetes Secret]
    Secret --> App[Application]
```

The `.sops.yaml` creation rules cover application Secrets under `secrets/*.enc.yaml`, WireGuard configuration under `infra/wireguard/*.enc.yaml`, and the OCI encrypted peer configuration. These rules use a shared age recipient; that private identity must have an independent protected recovery copy.

## What encryption protects

SOPS encrypts Kubernetes Secret `data` and `stringData` payloads. Resource names, namespaces, labels, field names and most surrounding metadata remain readable to Git and CI.

Kubernetes receives decrypted Secrets. SOPS does **not** encrypt the cluster's etcd data by itself, stop an authorised administrator reading Secrets, or prevent Pods from accessing their mounted credentials. See [[Kubernetes RBAC]].

## Edit an existing Secret

On an authorised workstation with the protected age identity:

```bash
export SOPS_AGE_KEY_FILE="$HOME/.config/sops/age/keys.txt"
sops secrets/example.enc.yaml
sops --decrypt secrets/example.enc.yaml >/dev/null
git diff -- secrets/example.enc.yaml
```

The example path is illustrative. The decryption test discards plaintext output. Review the diff before staging; do not use an editor that persists temporary plaintext copies into synchronised storage or version control.

## Create and rotate credentials

Create new Kubernetes Secret manifests with the metadata in cleartext and sensitive values encrypted, then add them to the consuming Kustomization. Review both actual secret consumption and whether a workload restart is required.

For credential rotation, prefer overlapping old/new credentials: issue the replacement, encrypt and reconcile it, test new access, and revoke the old credential only after acceptance. Rotating the **age identity** is different: update recipients, re-encrypt every affected manifest, test both Flux and Terraform, then safely retire the old private identity.

> [!WARNING]
> Re-encrypting current manifests does not erase older Git revisions. If an age identity is compromised, rotate the *underlying application credentials* that it could decrypt from repository history.

## Bootstrap and Terraform

Flux requires `flux-system/sops-age` before it can decrypt repository manifests. This bootstrap material is not stored as a self-encrypted Git Secret. OCI Terraform decrypts an encrypted WireGuard peer file into tightly controlled temporary variables for an authorised plan/apply; Terraform plans and state can expose derived sensitive values.

Never publish private age keys, Talos recovery credentials, complete kubeconfigs, plaintext Terraform variables, rendered recovery archives or decrypted Secret manifests.

## Checks and recovery

The repository runs secret-reference validation, forbidden-file checks and Gitleaks. Some ciphertext paths are excluded from generic scanning, so the review process must still verify that sensitive payloads actually use SOPS encryption.

A verified independent encrypted recovery archive preserves the age identity and critical application credentials. Its decryption mechanism and passphrase must not depend solely on the cluster or the Restic repository it unlocks.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| `sops` cannot decrypt | Correct age identity and creation-rule recipient |
| Flux decryption error | Bootstrap `sops-age` Secret and manifest ciphertext |
| New Secret not visible | Kustomization resource and reconciliation |
| Application still uses old password | Restart/reload requirements and upstream credential rotation |
| OCI variable missing | SOPS materialisation step, not Flux |

## Related pages

- [[Flux GitOps]] · [[Kubernetes RBAC]] · [[Backup and Recovery]] · [[Oracle Cloud Infrastructure]]
- [.sops.yaml](https://github.com/RovxBot/homelab-infra/blob/main/.sops.yaml).
- [Secret validation](https://github.com/RovxBot/homelab-infra/blob/main/scripts/ci/check_secret_refs.py).
