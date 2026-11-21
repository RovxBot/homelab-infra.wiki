
# SOPS and Secrets

[Home](Home) / [Identity and Access](Identity-and-Access) / **SOPS and Secrets**

## Overview

SOPS provides encrypted secrets management for the `cooked-k8s` infrastructure.

Sensitive configuration is encrypted using age before being committed to Git. Flux decrypts Kubernetes Secrets during reconciliation, while the OCI Terraform workflow handles its own encrypted configuration.

| Property | Configuration |
| :--- | :--- |
| Encryption Tool | SOPS |
| Encryption Provider | age |
| Repository Storage | Encrypted YAML |
| Kubernetes Decryption | Flux |
| Terraform Decryption | GitHub Actions |
| Secret Validation | GitHub Actions / Gitleaks |
| Recovery | Independent encrypted archives |

This allows sensitive configuration to remain version-controlled without exposing plaintext credentials in the public repository.

## Architecture

~~~mermaid
flowchart TD
    Admin[Administrator]
    SOPS[SOPS Encryption]
    Git[Git Repository]

    Admin --> SOPS
    SOPS --> Git

    Git --> Flux[Flux Reconciliation]
    Git --> CI[Terraform Workflow]

    Age[Protected age Identity] --> Flux
    CIKey[GitHub Actions Secret] --> CI

    Flux --> Secret[Kubernetes Secret]
    Secret --> App[Application]

    CI --> Vars[Temporary Terraform Variables]
    Vars --> Terraform[HCP Terraform]
    Terraform --> OCI[OCI Infrastructure]

    Recovery[Independent Encrypted Recovery]
    Recovery -.-> Age
~~~

The repository stores encrypted secret payloads. Decryption takes place only within authorised management and deployment environments.

## Configuration

### SOPS Creation Rules

SOPS configuration is maintained in the root `.sops.yaml` file.

| Path | Purpose |
| :--- | :--- |
| `secrets/*.enc.yaml` | Kubernetes application and infrastructure credentials |
| `infra/wireguard/*.enc.yaml` | Kubernetes WireGuard configuration |
| `terraform/oci-free-tier/*.enc.yaml` | OCI WireGuard configuration |

The creation rules encrypt values beneath the Kubernetes Secret `data` and `stringData` fields.

Resource metadata remains readable so Kustomize, Flux and CI tooling can process the manifests.

All three creation rules currently use the same age recipient.

> [!IMPORTANT]
> Secret names, namespaces, labels and field names are not encrypted by these rules. Sensitive values must remain inside the encrypted payload.

### age Encryption

age uses public-key encryption to protect SOPS data.

| Component | Responsibility |
| :--- | :--- |
| Public Recipient | Encrypts new secret material |
| Private Identity | Decrypts existing secret material |
| SOPS Metadata | Stores encryption and integrity information |
| Encrypted Payload | Protects sensitive configuration values |

The public recipient is stored in `.sops.yaml`.

The private identity must remain outside the public repository and be accessible only to authorised decryption environments.

### Secret Organisation

Secrets are maintained separately according to their consumers and responsibilities.

| Category | Examples |
| :--- | :--- |
| Application Credentials | Database passwords and internal application keys |
| Identity | Entra OIDC client credentials and OAuth signing material |
| Networking | Cloudflare Tunnel and WireGuard credentials |
| Backups | Backblaze B2 credentials and Restic passwords |
| Automation | GitHub tokens and Gitea runner credentials |
| Recovery | Independent application administrator credentials |

Separate Secrets reduce unnecessary credential sharing between applications.

### Flux Decryption

Flux Kustomizations containing encrypted resources use SOPS decryption.

~~~yaml
spec:
  decryption:
    provider: sops
    secretRef:
      name: sops-age
~~~

The `sops-age` bootstrap Secret is maintained in the `flux-system` namespace.

Flux uses this identity to decrypt encrypted manifests before applying them to Kubernetes.

The decryption identity is not managed as an ordinary repository Secret because it must be available before encrypted resources can be reconciled.

> [!CAUTION]
> Loss of the age private identity can prevent cluster recovery. Never rely on the running cluster as its only storage location.

See [[Flux GitOps]].

### Kubernetes Secret Consumption

Applications consume Kubernetes Secrets through mechanisms such as:

- Environment variables.
- Mounted credential files.
- HelmRelease configuration references.
- Initialisation containers.

SOPS protects credentials stored in Git. Once decrypted, the resulting Kubernetes Secrets are subject to Kubernetes API security, RBAC and the cluster's storage configuration.

Base64 encoding in Kubernetes Secret resources is not encryption.

See [[Kubernetes RBAC]].

## Operations

### Local Requirements

Authorised secret management requires:

| Tool | Purpose |
| :--- | :--- |
| `sops` | Encryption, decryption and editing |
| `age` | Encryption identity management |
| `kubectl` | Kubernetes Secret creation and validation |
| `flux` | Reconciliation diagnostics |
| `git` | Reviewed configuration changes |

Configure SOPS to use the protected local identity appropriate to the repository:

~~~bash
export SOPS_AGE_KEY_FILE="$HOME/.config/sops/age/keys.txt"
~~~

Keep local private identity files restricted to their authorised owner.

### Editing Existing Secrets

Use SOPS directly when modifying encrypted manifests.

~~~bash
sops secrets/example.enc.yaml
~~~

SOPS opens the decrypted content in the configured editor and encrypts the updated file when saved.

Replace the example path with the existing Secret manifest.

Use a trusted local editor that does not synchronise decrypted contents to external services or retain unwanted plaintext backups.

### Creating a New Secret

Create the encrypted manifest from the repository root.

The following example uses interactive input to avoid placing the credential in shell history:

~~~bash
umask 077

read -rs -p "Secret value: " SECRET_VALUE
printf '\n'

printf '%s' "$SECRET_VALUE" \
  | kubectl create secret generic example \
      --namespace example \
      --from-file=password=/dev/stdin \
      --dry-run=client -o yaml \
  | sops --encrypt \
      --filename-override secrets/example.enc.yaml \
      --input-type yaml \
      --output-type yaml /dev/stdin \
  > secrets/example.enc.yaml

unset SECRET_VALUE
~~~

Add the encrypted manifest to the appropriate Kustomize resource list and follow the reviewed GitOps deployment process.

> [!IMPORTANT]
> Confirm that encryption completed successfully and the sensitive payload contains SOPS-encrypted values before staging the file in Git.

### Validating Encrypted Secrets

Validate that an encrypted manifest can be decrypted without displaying its contents:

~~~bash
sops --decrypt secrets/example.enc.yaml >/dev/null
~~~

Check the Git changes before committing:

~~~bash
git status --short
git diff --stat
git diff -- secrets/example.enc.yaml
~~~

Only encrypted payload changes and intended resource metadata should appear in the diff.

### Credential Rotation

Credential rotation changes the underlying application password, token or private key.

The general process is:

1. Create a replacement credential where the provider supports overlapping credentials.
2. Update the appropriate SOPS-encrypted manifest.
3. Merge the reviewed GitOps change.
4. Verify Flux reconciliation.
5. Reload or restart the consuming workload where required.
6. Test authentication using the replacement credential.
7. Revoke the previous credential.

Application-specific rotation requirements take precedence over this general procedure.

Updating a Kubernetes Secret does not automatically restart every workload. Environment variables, subPath mounts and staged configuration files may require pod replacement.

Database credentials may also require changes to accounts within the existing database rather than only updating the Kubernetes Secret.

### Encryption Identity Rotation

Rotating the age identity is separate from rotating application credentials.

A planned identity rotation requires:

1. Generate a new age identity in a protected environment.
2. Create and verify an independent encrypted recovery copy.
3. Make the new identity available to authorised decryption environments.
4. Update the SOPS recipient configuration.
5. Re-encrypt the affected manifests.
6. Validate Flux and Terraform decryption.
7. Retire the previous identity after successful migration.

SOPS provides commands for updating recipients and rotating data encryption keys.

~~~bash
sops updatekeys secrets/example.enc.yaml

sops rotate --in-place secrets/example.enc.yaml
~~~

These commands serve different purposes. Updating recipients changes access to the encrypted data key; rotating replaces that data key and re-encrypts the payload.

> [!WARNING]
> Re-encrypting the current files does not protect historical Git revisions from a compromised previous identity. If an identity is compromised, treat credentials encrypted to that identity as potentially exposed and rotate the underlying credentials.

## Terraform Secrets

The OCI Terraform workflow uses a separate decryption process from Flux.

The encrypted WireGuard peer configuration is maintained in:

`terraform/oci-free-tier/wireguard-peer-config.enc.yaml`

GitHub Actions:

1. Retrieves the protected SOPS decryption identity.
2. Creates a temporary identity file.
3. Decrypts the WireGuard configuration.
4. Generates a Terraform variables file.
5. Executes the Terraform plan or approved apply.

The generated variables file is restricted to mode `0600`.

Terraform state, instance bootstrap metadata and saved plans may contain decrypted credentials.

> [!CAUTION]
> Never upload saved Terraform plans, generated secret variables or Terraform state as ordinary build artifacts. Restrict access to HCP Terraform and remove temporary plaintext material after local operations.

See [[Oracle Cloud Infrastructure]].

## Repository Security

### Secret Scanning

GitHub Actions performs checks intended to prevent sensitive files from entering the repository.

| Control | Purpose |
| :--- | :--- |
| Gitleaks | Detects potential credentials in Git history |
| Forbidden File Check | Rejects specified private key and sensitive file types |
| Secret Reference Validation | Detects unresolved Kubernetes Secret references |
| Git Ignore Rules | Reduces accidental staging of local sensitive files |

Selected SOPS-encrypted files are excluded from Gitleaks scanning to avoid ciphertext-related false positives.

> [!IMPORTANT]
> An encrypted filename does not guarantee that its contents are encrypted. Automated scanning and reference validation do not replace reviewing the actual secret payload before committing.

### Prohibited Repository Content

The public repository must not contain:

- Plaintext application credentials.
- age identities or other private keys.
- Decrypted SOPS manifests.
- Kubernetes or Talos administrative credentials.
- Terraform state and saved plans.
- Unencrypted recovery archives.

If sensitive material is exposed, removing the current file is insufficient. Revoke or rotate the affected credentials and assess historical repository exposure.

See [[CI and GitHub Actions]].

## Backup and Recovery

The secrets recovery process must not depend entirely on the availability of Kubernetes, Flux, Gitea or the backup repository being recovered.

| Recovery Material | Protection |
| :--- | :--- |
| SOPS age Identity | Independent encrypted recovery archive |
| Talos Recovery Credentials | Private encrypted recovery storage |
| Gitea Recovery Credentials | GPG-encrypted bootstrap archive |
| Archive Passphrase | Independently protected password manager |
| Application Secrets | SOPS-encrypted repository manifests |

The Gitea recovery tooling exports selected application Secrets and the existing SOPS identity directly into a GPG AES256-encrypted archive.

It does not write a plaintext archive to disk during normal export.

### Recovery Validation

Encrypted recovery archives must be independently verified.

The existing Gitea tooling supports archive verification:

~~~bash
python3 ops/gitea/export-recovery.py OUTPUT.gpg --verify

sha256sum --check OUTPUT.gpg.sha256
~~~

A matching checksum verifies archive integrity, while successful decryption verifies access to the encrypted contents.

Verified recovery material must remain available off-cluster.

> [!CAUTION]
> Never encrypt the only copy of an age private identity solely to itself. The recovery archive must have an independent decryption mechanism.

The Gitea bootstrap archive is stored separately from the Restic repository it unlocks, avoiding a circular recovery dependency.

See [[Backup and Recovery]] and [[Disaster Recovery]].

## Troubleshooting

### Flux Decryption Diagnostics

~~~bash
flux get kustomizations -A

kubectl -n flux-system describe kustomization infrastructure

kubectl -n flux-system logs \
  deployment/kustomize-controller --tail=100

kubectl -n flux-system get secret sops-age
~~~

These commands inspect reconciliation and Secret existence without dumping Secret values.

### Common Symptoms

| Symptom | Investigation |
| :--- | :--- |
| SOPS cannot decrypt file | Incorrect identity or recipient |
| SOPS integrity validation fails | Modified or corrupt encrypted content |
| Flux decryption fails | Missing bootstrap identity or incorrect recipient |
| Kubernetes Secret is missing | Kustomize resource reference or Flux reconciliation |
| Application still uses old credentials | Workload restart or credential reload |
| Database authentication fails | Database account and deployed credential mismatch |
| Entra authentication fails after rotation | Client secret, application reload or credential expiry |
| Terraform secret variable missing | SOPS materialisation workflow |
| Recovery archive cannot decrypt | Independent passphrase and archive integrity |

Do not bypass encryption or commit plaintext credentials to resolve a deployment failure.

---

## Related Documentation

- [[Identity and Access]]
- [[Microsoft Entra ID]]
- [[Kubernetes RBAC]]
- [[Flux GitOps]]
- [[Oracle Cloud Infrastructure]]
- [[Backup and Recovery]]
- [[Disaster Recovery]]
- [[CI and GitHub Actions]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| SOPS Creation Rules | [.sops.yaml](https://github.com/RovxBot/homelab-infra/blob/main/.sops.yaml) |
| Encrypted Secrets | [secrets](https://github.com/RovxBot/homelab-infra/tree/main/secrets) |
| Flux Bootstrap | [flux-system](https://github.com/RovxBot/homelab-infra/tree/main/clusters/home/flux-system) |
| Secret Reference Validation | [check_secret_refs.py](https://github.com/RovxBot/homelab-infra/blob/main/scripts/ci/check_secret_refs.py) |
| Secret Scanning | [.gitleaks.toml](https://github.com/RovxBot/homelab-infra/blob/main/.gitleaks.toml) |
| Terraform Secret Handling | [materialize_terraform_secret_vars.py](https://github.com/RovxBot/homelab-infra/blob/main/terraform/oci-free-tier/materialize_terraform_secret_vars.py) |
| Recovery Export | [export-recovery.py](https://github.com/RovxBot/homelab-infra/blob/main/ops/gitea/export-recovery.py) |
| SOPS Documentation | [getsops.io](https://getsops.io/) |
