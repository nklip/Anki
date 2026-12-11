# Role-Based Access Control (RBAC)

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**RBAC decides what each caller may do in a Kubernetes cluster: which actions, on which resources, in which namespace.** Every request to the API server is checked, whether it comes from a person with `kubectl` or from an app in a Pod. In Spring Security terms, it is like `@PreAuthorize("hasRole('READER')")`, but for Kubernetes objects.

## Who and what

- A **subject** is who is calling: a user, a group, or a **ServiceAccount**, the identity a Pod runs as.
- A **Role** lists allowed actions, called verbs (`get`, `list`, `create`), on resources in one namespace.
- A **RoleBinding** gives a Role to subjects in that namespace.
- A **ClusterRole** and **ClusterRoleBinding** do the same cluster-wide, or for cluster-level resources such as nodes.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: team-a
rules:
  - apiGroups: [""]          # "" = core API: Pods, Secrets, ...
    resources: ["pods"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: reporter-reads-pods
  namespace: team-a
subjects:
  - kind: ServiceAccount
    name: reporter
    namespace: team-a
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

## Where it works in the cluster

RBAC is not a separate program. It is a check inside the **API server**, the control plane's front door. In the picture, the `reporter` Pod and a developer with `kubectl` both call the API server. It first authenticates the caller, here the ServiceAccount `reporter`. Then RBAC compares the request with the Roles and RoleBindings, which are ordinary objects stored in etcd. Then admission checks the object itself. Any "no" ends with **403 Forbidden**.

![rbac-binding-scope.svg](images/rbac-binding-scope.svg)

The answers on the right follow from the YAML. `reporter` may list Pods in `team-a`. Reading Secrets fails because `pod-reader` does not mention them, and `team-b` fails because the binding lives in `team-a`. This is how you keep a [Secret](../ConfigMaps%20and%20Secrets/Readme.md) away from apps that do not need it.

```bash
SA=system:serviceaccount:team-a:reporter
kubectl auth can-i list pods -n team-a --as=$SA     # yes
kubectl auth can-i get secrets -n team-a --as=$SA   # no
```

### Common surprises

- **No deny rules.** Permissions only add up, so a narrow Role cannot cancel a broad grant from another binding.
- **A ClusterRole alone grants nothing.** Referenced from a RoleBinding, it applies only in that binding's namespace.
- **Creating Pods is powerful.** Whoever may create Pods in a namespace can mount its Secrets and run as its ServiceAccounts.

# Sources

- [Kubernetes — RBAC roles, bindings, and additive permissions](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Kubernetes — Authentication and authorization](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Kubernetes — Controlling access to the API](https://kubernetes.io/docs/concepts/security/controlling-access/)
- [Kubernetes — Check access with kubectl auth can-i](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/)
- [Kubernetes — ServiceAccounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Kubernetes — RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
- [Spring Security — Method security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
