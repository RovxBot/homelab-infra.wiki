# Certificate management

[Home](Home) / [Identity and access](Identity-and-Access) / **Certificate management**

`cooked-k8s` uses cert-manager to issue and renew Kubernetes service certificates. Public browser connections and private origin connections have separate TLS endpoints. Check the issuer that serves the connection when diagnosing a trust or expiry error.

## Where TLS terminates

| Connection | Certificate owner | How it works |
| --- | --- | --- |
| Browser to a Cloudflare hostname | Cloudflare | Cloudflare terminates public HTTPS for tunnelled applications and the MCP portal. The connector makes a separate connection to the configured origin. |
| Internet client to the OCI media edge | Caddy | Caddy terminates HTTPS for Immich and Jellyfin and forwards requests to the lab over WireGuard. |
| Connector to a private MCP origin, or Zabbix to StackRox Central | cert-manager with Let's Encrypt | A publicly trusted certificate identifies the private origin by DNS name. Resolution and access follow the private service path. |
| Zabbix MCP to the in-cluster Zabbix API | cert-manager with a dedicated private CA | The adapter verifies HTTPS using the explicitly mounted CA bundle and the API Service hostname. |
| Talos and Kubernetes recovery clients | Talos and Kubernetes bootstrap configuration | Admin client certificates belong to the protected recovery configuration. |

See [Cloudflare Tunnel](Cloudflare-Tunnel), [the OCI edge](Oracle-Cloud-Infrastructure) and [Talos Linux](Talos-Linux) for the corresponding connection paths.

## How cert-manager is set up

Flux installs the official OCI chart in the `cert-manager` namespace. The controller handles issuance and renewal, cainjector populates CA bundles for configured targets, and the webhook validates certificate resources. Each application declares a namespaced `Issuer` and `Certificate`. The `Certificate` names the destination TLS Secret, which the service mounts to serve HTTPS. Flux supplies credentials through SOPS. cert-manager stores the ACME account key and generated TLS keypair in separate Secrets. [Controller configuration](https://github.com/RovxBot/homelab-infra/tree/main/infra/cert-manager) · [Certificate resource](https://cert-manager.io/docs/usage/certificate/)

### Let's Encrypt certificates

| Consumer | Namespace | Certificate | Issuer |
| --- | --- | --- | --- |
| Kubernetes Portal origin | `diagnostics-pilot` | `kubernetes-mcp-pilot-tls` | `letsencrypt-production` |
| Kubernetes Portal staging | `diagnostics-pilot` | `kubernetes-mcp-pilot-tls-staging` | `letsencrypt-staging` |
| Private Gitea MCP origin | `gitea-mcp-private` | `gitea-mcp-private-tls-readonly` | `gitea-mcp-private-acme` |
| Zabbix MCP origin | `zabbix` | `zabbix-mcp-origin` | `zabbix-mcp-acme` |
| StackRox Central origin | `stackrox` | `stackrox-origin` | `stackrox-acme` |

Let's Encrypt proves control of each private origin name through DNS-01. The exact public `_acme-challenge` name is a DNS-only CNAME into a dedicated validation zone. The Issuer follows the CNAME and uses a zone-scoped Cloudflare token to create the temporary TXT proof. cert-manager removes the proof after validation. The application address resolves separately through the [MCP connector](Cloudflare-MCP-Portals#private-upstream-routing) or [private DNS](Private-DNS). [DNS-01 configuration](https://cert-manager.io/docs/configuration/acme/dns01/)

The Kubernetes Portal uses a production leaf on its private MCP listener and OAuth origin listener. It keeps a separate staging leaf and TLS Secret for issuance tests. The shared tunnel connects to the OAuth origin using the private certificate name for TLS verification while preserving the public HTTP hostname.

### Zabbix API private CA

A namespaced self-signed Issuer bootstraps the Zabbix MCP API root certificate. A separate CA Issuer uses that root to sign the certificate for `zabbix-mcp-api.zabbix.svc.cluster.local`. The Zabbix MCP adapter trusts the mounted root bundle for this connection. This chain is separate from the public-trust Zabbix MCP origin certificate. [Root configuration](https://github.com/RovxBot/homelab-infra/tree/main/infra/zabbix-mcp/certificates/api-root) · [API certificate configuration](https://github.com/RovxBot/homelab-infra/tree/main/infra/zabbix-mcp/certificates/api)

The private API leaf rotates its key on renewal. The root keeps its key across scheduled certificate renewal. A root key rollover requires distributing and verifying the replacement trust bundle with the client and reissuing the leaf. [CA Issuer](https://cert-manager.io/docs/configuration/ca/)

## Check issuance and renewal

1. From an authorised Kubernetes workstation, check controller health, Issuers and Certificates.

   ```bash
   cmctl check api --wait=2m
   kubectl -n cert-manager get deployments
   kubectl get issuers,certificates -A
   flux get kustomizations -n flux-system
   ```

2. If a certificate is unready, describe it and inspect the associated CertificateRequest. For ACME issuance, also check the related Order and Challenge. Verify the challenge CNAME and TXT answers at the authoritative DNS servers.
3. Check the Certificate's `status.renewalTime` and expiry. For the ACME leaves, `rotationPolicy: Always` generates a new key on reissuance. From the intended client path, verify the served certificate's name, chain and expiry. Certificate status and the certificate loaded by the application are separate checks. [Certificate renewal](https://cert-manager.io/docs/usage/certificate/)
4. Check [Gatus and Zabbix](Monitoring-and-Alerts#cert-manager-monitoring-requirements) for webhook availability, controller rollout, and staging certificate readiness and expiry.

## Rotate the DNS-01 credential

1. Create a replacement Cloudflare token with zone read and DNS edit on the validation zone.
2. Update the encrypted credential in Git for each Issuer that uses it. Let Flux reconcile those copies while the previous token remains valid.
3. Verify a staging challenge that needs fresh ACME authorisation. Check temporary TXT creation and cleanup. Verify that the Issuers are healthy and serving applications still present a trusted leaf.
4. Revoke the previous token after validation. If verification fails, restore the previous encrypted value and inspect the challenge.

## Troubleshoot

| Symptom | First check |
| --- | --- |
| cert-manager admission fails | Webhook Deployment, EndpointSlice and injected CA bundle |
| Challenge stays pending | Exact CNAME target, authoritative TXT answer, propagation and token scope |
| Certificate is Ready but HTTPS fails | Origin name, TLS trust bundle, mounted Secret and certificate actually served |
| Renewal succeeds but the origin serves the old leaf | Secret projection and the application's reload or rollout behaviour |
| Zabbix MCP cannot reach its API | Internal API Service name, leaf and mounted private CA bundle |

Preserve a still-valid TLS Secret while investigating. To remove a staging issuance path, remove the Certificate first and allow challenges to clean up while its Issuer and DNS credential are available. See [Flux controller recovery](Flux-GitOps#cert-manager-installation-and-recovery) for controller failures.
