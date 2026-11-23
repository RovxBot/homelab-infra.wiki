
# Kubernetes RBAC

[Home](Home) / [Identity and Access](Identity-and-Access) / **Kubernetes RBAC**

## Overview

Kubernetes Role-Based Access Control (RBAC) determines which identities can access resources and perform operations within `cooked-k8s`.

Human authentication is provided by Microsoft Entra ID, while workloads use Kubernetes ServiceAccounts.

Permissions are managed declaratively through Flux GitOps.

| Component | Responsibility |
| :--- | :--- |
| Microsoft Entra ID | Human authentication |
| Application Roles | Human access classification |
| Kubernetes RBAC | API authorisation |
| ServiceAccounts | Workload identity |
| RoleBindings | Namespace-scoped permission assignments |
| ClusterRoleBindings | Cluster-wide permission assignments |

## Architecture

~~~mermaid
flowchart TD
    User[Human Identity]
    Workload[Workload Identity]

    User --> Entra[Microsoft Entra ID]
    Entra --> Claims[OIDC Role Claims]
    Claims --> Groups[Kubernetes Groups]
    Groups --> CRB[ClusterRoleBinding]

    Workload --> SA[ServiceAccount]
    SA --> RB[RoleBinding]
    SA --> CRB

    RB --> Roles[Roles and ClusterRoles]
    CRB --> Roles

    Roles --> Auth[Kubernetes RBAC Authorisation]
    Auth --> API[Permitted API Operations]
~~~

Authentication identifies the caller. Kubernetes RBAC independently determines whether the requested operation is permitted.

## Configuration

### Human Access Roles

Three Entra application roles provide different levels of Kubernetes access.

| Entra Role | Kubernetes Group | Assigned ClusterRole |
| :--- | :--- | :--- |
| `homelab.admin` | `entra:homelab.admin` | `cluster-admin` |
| `homelab.operator` | `entra:homelab.operator` | `entra-homelab-operator` |
| `homelab.viewer` | `entra:homelab.viewer` | `entra-homelab-viewer` |

All three assignments use ClusterRoleBindings.

See [[Microsoft Entra ID]] for identity configuration and application role mapping.

### Permission Matrix

The following table describes the permissions granted by the defined human access roles.

| Permission | Administrator | Operator | Viewer |
| :--- | :---: | :---: | :---: |
| Read supported workloads | Yes | Yes | Yes |
| Read nodes and namespaces | Yes | Yes | Yes |
| Read pod logs | Yes | Yes | Yes |
| Read ConfigMaps | Yes | Yes | Yes |
| Read events | Yes | Yes | Yes |
| Read resource metrics | Yes | Yes | Yes |
| Read supported Flux resources | Yes | Yes | Yes |
| Read Longhorn nodes and volumes | Yes | Yes | Yes |
| Execute commands in pods | Yes | Yes | No |
| Attach to containers | Yes | Yes | No |
| Port-forward to pods | Yes | Yes | No |
| Read Secrets directly | Yes | No | No |
| Modify workloads directly | Yes | No | No |
| Modify RBAC | Yes | No | No |
| Manage namespaces | Yes | No | No |

RBAC permissions are additive. Additional role bindings can expand an identity's effective permissions beyond those shown here.

### Administrator

The administrator role is bound to Kubernetes' built-in `cluster-admin` ClusterRole.

It provides unrestricted RBAC access to Kubernetes API resources, subject to applicable admission controls.

Administrative access should be limited to trusted infrastructure administrators.

### Operator

The operator role provides the same resource-reading permissions as the viewer role, with additional interactive pod operations.

| API Subresource | Granted Verb |
| :--- | :--- |
| `pods/exec` | `create` |
| `pods/attach` | `create` |
| `pods/portforward` | `create` |

These permissions are granted cluster-wide.

> [!WARNING]
> Operator access must be treated as privileged. Pod execution, attachment and port-forwarding can expose mounted Secrets, application credentials and ServiceAccount tokens, or modify application state without directly modifying Kubernetes workload resources.

### Viewer

The viewer role provides read-only access to an explicit set of Kubernetes resources.

Supported resources include:

- Nodes, namespaces, pods and Services.
- Deployments, StatefulSets, DaemonSets and ReplicaSets.
- Events and pod logs.
- Jobs and CronJobs.
- PersistentVolumes and PersistentVolumeClaims.
- ConfigMaps.
- Ingresses and NetworkPolicies.
- HorizontalPodAutoscalers.
- Kubernetes metrics.
- Selected Flux resources.
- Longhorn nodes and volumes.

Most resources grant `get`, `list` and `watch`. Metrics resources grant `get` and `list`.

The viewer role does not grant direct Secret access or interactive container operations.

Read-only access is still sensitive because application logs, ConfigMaps and workload specifications may contain confidential information.

## Workload Identities

Applications and infrastructure components use independent ServiceAccounts rather than human administrative credentials.


### Security and Incident Automation

Security assessment and incident enrichment use dedicated Kubernetes ServiceAccounts.

| Identity | Scope | Permissions |
| :--- | :--- | :--- |
| `kubescape-assessment` | Selected cluster inventory and namespace resources | Assessment requests, read-only inventory and bounded status updates |
| `gatus-github-issue-sync` | Explicitly allowlisted namespaces and resources | Read-only diagnostic enrichment |

The Kubescape assessment identity uses read-only workload and metrics inventory access, namespace-scoped assessment operations and permission to update one named status ConfigMap.

The Gatus incident enrichment identity uses namespace-scoped permissions for selected workload, Pod, Event and Flux observations.

Neither identity receives unrestricted cluster administration.

> [!IMPORTANT]
> These automation identities have different permissions from the Kubernetes Diagnostics MCP ServiceAccount. OAuth access to the MCP endpoint does not grant the caller access to the other automation identities.

### Scope

| Resource | Purpose |
| :--- | :--- |
| ServiceAccount | Identifies a workload |
| Role | Defines namespace-scoped permissions |
| ClusterRole | Defines reusable or cluster-scoped permissions |
| RoleBinding | Grants permissions within one namespace |
| ClusterRoleBinding | Grants permissions across the cluster |

Namespace-scoped permissions are preferred where an application does not require cluster-wide visibility.

### ServiceAccount Examples

| ServiceAccount | Namespace | Purpose | Scope |
| :--- | :--- | :--- | :--- |
| `homepage` | `homepage` | Kubernetes dashboard information | Cluster-wide read |
| `pod-report` | `homepage` | Workload and infrastructure reporting | Cluster-wide list |
| `kubernetes-mcp` | `diagnostics` | Restricted diagnostic access | Cluster-wide read |
| `runner` | `gitea-runners` | CI job lifecycle management | `gitea-jobs` |
| `wotlk-restart` | `wotlk` | Game-server maintenance | `wotlk` |
| `snapshot-controller` | `kube-system` | CSI snapshot management | Cluster-wide controller |

These are selected examples rather than a complete inventory of controller and application identities.

### ServiceAccount Tokens

Applications should only receive Kubernetes API credentials when required.

Workloads that do not interact with the Kubernetes API should disable automatic ServiceAccount token mounting:

~~~yaml
spec:
  automountServiceAccountToken: false
~~~

Applications requiring API access should use dedicated ServiceAccounts and narrowly scoped permissions.

Explicitly projected ServiceAccount tokens may be used where controlled token mounting is required.

## Kubernetes Diagnostics MCP

The Kubernetes Diagnostics MCP service uses a dedicated ServiceAccount and ClusterRole.

| Property | Configuration |
| :--- | :--- |
| Namespace | `diagnostics` |
| ServiceAccount | `kubernetes-mcp` |
| ClusterRole | `kubernetes-mcp-diagnostics` |
| Authentication | Entra OAuth |
| Kubernetes API Access | Restricted read-only |
| Namespace Visibility | All namespaces |

### Diagnostic Permissions

| Resource Category | Granted Access |
| :--- | :--- |
| Nodes and namespaces | Get, list |
| Pods and workload controllers | Get, list |
| Pod logs | Get |
| Services and EndpointSlices | Get, list |
| Events | Get, list |
| Jobs and CronJobs | Get, list |
| Persistent storage | Get, list |
| Resource metrics | Get, list |
| Supported Flux resources | Get, list |
| Longhorn nodes and volumes | Get, list |

The service does not receive permissions for:

- Secrets or ConfigMaps.
- Container execution or attachment.
- Pod port-forwarding or API proxying.
- Workload creation, modification or deletion.
- ServiceAccount token creation.
- Resource watching.

The diagnostic adapter also restricts returned fields, validates resource requests and applies credential-pattern redaction.

> [!IMPORTANT]
> The MCP service does not impersonate the authenticated Entra user. Its Kubernetes permissions remain those of its dedicated ServiceAccount, even when the connecting user is a cluster administrator.

See [[Kubernetes Diagnostics]].

## Application Automation

Automation workloads receive permissions appropriate to their operational responsibilities.

### Gitea Runners

The Gitea runner ServiceAccount uses a RoleBinding in the `gitea-jobs` namespace.

Its permissions support:

- Creating and removing CI job pods.
- Reading job pod information and logs.
- Executing commands within job pods.
- Creating and deleting job-related Secrets.

The runner is not granted general cluster administration through this binding.

See [[Gitea]].

### WotLK Maintenance

The WotLK maintenance ServiceAccount uses a namespace-specific Role.

Its permissions allow:

- Reading and watching pods.
- Executing maintenance commands in pods.
- Reading and patching Deployments.

The permissions are confined to the `wotlk` namespace.

See [[AzerothCore]].

### Infrastructure Controllers

Infrastructure controllers such as Flux, Longhorn and the CSI snapshot controller require specialised permissions to perform their functions.

Controller permissions must be evaluated against their reconciliation requirements rather than ordinary application access models.

## GitOps Management

Human RBAC definitions are maintained in:

[`infra/access/entra-oidc-rbac.yaml`](https://github.com/RovxBot/homelab-infra/blob/main/infra/access/entra-oidc-rbac.yaml)

Workload-specific RBAC definitions are maintained alongside their corresponding application or infrastructure manifests.

Changes follow the standard reviewed GitOps process.

> [!IMPORTANT]
> Kubernetes RBAC also applies to automation identities. Access to the GitOps repository and its deployment branch must be protected because Flux can reconcile privileged infrastructure and permission changes.

See [[Flux GitOps]].

## Operations

### Inspect Permissions

Use the normal Entra-authenticated kubeconfig.

~~~bash
export KUBECONFIG="$HOME/.config/talos/cooked-k8s/kubeconfig-entra"

kubectl auth whoami

kubectl auth can-i --list
~~~

The first command identifies the authenticated user and associated groups. The second reports effective permissions within the selected namespace.

### Inspect RBAC Resources

~~~bash
# Cluster-wide definitions and assignments
kubectl get clusterroles
kubectl get clusterrolebindings

# Namespace-scoped definitions and assignments
kubectl get roles,rolebindings -A

# Workload identities
kubectl get serviceaccounts -A
~~~

### Validate Human Permissions

Run the following checks using the identity being evaluated.

~~~bash
kubectl auth can-i get pods --all-namespaces

kubectl auth can-i get secrets --all-namespaces

kubectl auth can-i create pods \
  --subresource=exec -n default

kubectl auth can-i patch deployments \
  -n default
~~~

Expected results should match the assigned access role.

### Validate ServiceAccount Permissions

An authorised administrator can use impersonation to check individual workload permissions.

~~~bash
SA="system:serviceaccount:diagnostics:kubernetes-mcp"

kubectl auth can-i list pods \
  --all-namespaces --as="$SA"

kubectl auth can-i get secrets \
  -n diagnostics --as="$SA"

kubectl auth can-i create pods \
  --subresource=exec -n diagnostics --as="$SA"

kubectl auth can-i delete deployments \
  -n diagnostics --as="$SA"
~~~

For the diagnostics ServiceAccount, the first check should return `yes`. The remaining checks should return `no`.

Impersonation tests validate Kubernetes authorisation, not the application's OAuth authentication or diagnostic filtering.

### Access Reviews

Periodic reviews should verify:

- Entra role assignments.
- ClusterRoleBindings and RoleBindings.
- Workloads using administrative identities.
- Unnecessary ServiceAccount token mounting.
- Wildcard resource or verb permissions.
- Unused roles and bindings.
- Interactive pod access.
- Automation permissions after component upgrades.

Review both expected access and expected denial.

## RBAC and Other Security Controls

RBAC is one layer of the cluster's security architecture.

| Control | Responsibility |
| :--- | :--- |
| Entra ID | Authentication |
| RBAC | Kubernetes API authorisation |
| Pod Security Admission | Workload security restrictions |
| Kyverno | Admission policy and governance |
| NetworkPolicy | Network traffic restrictions |
| SOPS | Encryption of Git-stored secrets |

RBAC does not provide network isolation or application-level authorisation.

SOPS protects credentials stored in Git. It does not prevent authorised Kubernetes identities from accessing decrypted Secrets or credentials available inside running containers.

See [[Identity and Access]], [[Kyverno]] [[SOPS and Secrets]] and [[Cilium]].

## Troubleshooting

| Symptom | Investigation |
| :--- | :--- |
| Kubernetes HTTP 401 | Authentication or token validity |
| Kubernetes HTTP 403 | Effective RBAC permissions |
| Missing Entra group | Application role assignment and OIDC claims |
| ServiceAccount access denied | Role, binding, namespace and resource verbs |
| Pod execution denied | `pods/exec` subresource permission |
| Port-forward denied | `pods/portforward` subresource permission |
| Controller reconciliation denied | Controller identity and required API permissions |
| Admission request rejected | Pod Security Admission or admission policies |

Do not resolve permission failures by granting unrestricted cluster administration.

Identify the exact API resource, subresource, verb and namespace required, then review the smallest appropriate permission change.

---

## Related Documentation

- [[Identity and Access]]
- [[Microsoft Entra ID]]
- [[Kubernetes]]
- [[Flux GitOps]]
- [[SOPS and Secrets]]
- [[Kyverno]]
- [[Kubernetes Diagnostics]]

## Configuration Sources

| Resource | Source |
| :--- | :--- |
| Human RBAC | [infra/access](https://github.com/RovxBot/homelab-infra/tree/main/infra/access) |
| Diagnostics RBAC | [infra/kubernetes-mcp/rbac.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/kubernetes-mcp/rbac.yaml) |
| Gitea Runner RBAC | [apps/gitea-runners/rbac.yaml](https://github.com/RovxBot/homelab-infra/blob/main/apps/gitea-runners/rbac.yaml) |
| Homepage RBAC | [apps/homepage/rbac.yaml](https://github.com/RovxBot/homelab-infra/blob/main/apps/homepage/rbac.yaml) |
| Pod Report RBAC | [infra/pod-report/rbac.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/pod-report/rbac.yaml) |
| WotLK Maintenance RBAC | [apps/wotlk/restart-rbac.yaml](https://github.com/RovxBot/homelab-infra/blob/main/apps/wotlk/restart-rbac.yaml) |
| Snapshot Controller RBAC | [infra/snapshot-controller/rbac.yaml](https://github.com/RovxBot/homelab-infra/blob/main/infra/snapshot-controller/rbac.yaml) |
