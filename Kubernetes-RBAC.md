# Kubernetes RBAC

[Home](Home) / [Identity and Access](Identity-and-Access) / **Kubernetes RBAC**

Kubernetes Role-Based Access Control defines what authenticated users and ServiceAccounts can do through the cluster API. Human access is expressed by Entra OIDC application roles; application and infrastructure automation use dedicated Kubernetes identities.

## Human roles

| Entra application role | Kubernetes group | Role binding |
| --- | --- | --- |
| `homelab.admin` | `entra:homelab.admin` | Built-in `cluster-admin` |
| `homelab.operator` | `entra:homelab.operator` | `entra-homelab-operator` |
| `homelab.viewer` | `entra:homelab.viewer` | `entra-homelab-viewer` |

The operator and viewer roles provide explicit read access to supported workload, node, Flux, metric and Longhorn resources. The operator also has `pods/exec`, `pods/attach` and `pods/portforward` creation permissions across namespaces.

| Capability | Admin | Operator | Viewer |
| --- | --- | --- | --- |
| Read supported workloads, events and logs | Yes | Yes | Yes |
| Read ConfigMaps | Yes | Yes | Yes |
| Execute, attach and port-forward | Yes | Yes | No |
| Directly read Kubernetes Secrets | Yes | No | No |
| Mutate arbitrary workloads or RBAC | Yes | No | No |

> [!WARNING]
> `pods/exec`, attachment and port-forwarding can expose mounted credentials or affect running application state. Operator access is privileged even though it does not have direct Secret API permissions.

Permissions are additive. The matrix reflects the declared principal roles, not a guarantee that no additional binding affects a particular user.

## Workload identities

| Identity | Key boundary |
| --- | --- |
| `kubernetes-mcp` | Restricted read-only diagnostics; no exec, Secret/ConfigMap reads or watch |
| `kubescape-assessment` | Read inventory; namespace-scoped assessment operations and one named status ConfigMap |
| `gatus-github-issue-sync` | Selected namespaced workloads, Pods, Events and Flux objects; no cluster-wide write |
| `runner` | CI Job lifecycle in the dedicated job namespace |
| `wotlk-restart` | Namespace-specific game-server maintenance |
| `homepage` / `pod-report` | Approved cluster data for dashboards and health |

The diagnostics MCP runs under its **own** ServiceAccount, not with the effective permissions of the signed-in Entra user. Gatus enrichment uses a separate allowlisted read identity; it cannot read application Secrets, execute commands or mutate workloads.

For application Pods that do not call the Kubernetes API, disable token automounting. Namespace-scoped Roles and RoleBindings are preferable to broad ClusterRoles when the workload does not require global access.

## Runner isolation

Gitea's controller namespace uses restricted PSA. Job namespaces have narrowly reviewed exceptions and resource quotas, including specific controls for native sanitizer workloads. Do not describe these exceptions as general unrestricted CI privileges; they are bounded by additional policy and image constraints.

## Review effective permissions

```bash
kubectl auth whoami
kubectl auth can-i --list
kubectl auth can-i get secrets -A
kubectl auth can-i create pods --subresource=exec -n default
kubectl get clusterrolebindings
kubectl get rolebindings -A
```

An administrator can independently test a ServiceAccount identity with impersonation:

```bash
kubectl auth can-i get pods -A \
  --as=system:serviceaccount:diagnostics:kubernetes-mcp
kubectl auth can-i get secrets -n diagnostics \
  --as=system:serviceaccount:diagnostics:kubernetes-mcp
```

These checks test Kubernetes RBAC only; they do not prove that the MCP's OAuth gateway or output filtering works correctly.

## Troubleshoot

| Symptom | Check |
| --- | --- |
| HTTP 401 | Token/issuer/audience, not RBAC |
| HTTP 403 | Exact verb, resource, subresource and namespace |
| Deployment automation denied | Controller ServiceAccount and binding |
| Pod execution denied | `pods/exec` permission |
| Gatus enrichment incomplete | Namespace Role and available source evidence |

Prefer a narrowly reviewed permission fix to adding `cluster-admin`.

## Related pages

- [[Microsoft Entra ID]] · [[Identity and Access]] · [[Kubernetes]] · [[Kubescape]]
- [Human RBAC](https://github.com/RovxBot/homelab-infra/blob/main/infra/access/entra-oidc-rbac.yaml).
- [Diagnostics RBAC](https://github.com/RovxBot/homelab-infra/blob/main/infra/kubernetes-mcp/rbac.yaml).
- [Assessment RBAC](https://github.com/RovxBot/homelab-infra/blob/main/infra/kubescape/recurring/rbac.yaml).
