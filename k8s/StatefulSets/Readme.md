# StatefulSets

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**A StatefulSet, generally available since Kubernetes 1.9, gives each replica a stable identity across Pod replacements.**

A **Pod** groups containers that run together. A **replica** is one copy of an application. A web shop shows what stays stable, how Pods change, and why sticky sessions need no StatefulSet.

1. [Stable identity](#1-stable-identity)
2. [Ordered changes](#2-ordered-changes)
3. [Sticky sessions](#3-sticky-sessions)

## 1. Stable identity

The shop’s **Deployment** `web` uses a **ReplicaSet** to keep two interchangeable web Pods running. Its **StatefulSet** `db` manages `db-0` and `db-1` directly.

Solid branches show ownership. A **Service** helps clients reach **ready** Pods: their containers run and pass any readiness checks. Dashed lines show each Service selecting Pods by label, such as `app=db`.

![statefulset-identity.svg](images/statefulset-identity.svg)

Delete `db-0`, and the StatefulSet, still at `replicas: 2`, creates a new `db-0`. Its machine and Internet Protocol (IP) address can change. Three things stay.

- **Ordinal.** The number in the name.
- **Storage.** `volumeClaimTemplates` creates a **PersistentVolumeClaim (PVC)**, a storage request, per member. The new `db-0` reuses `data-db-0` and its files.
- **Address.** A **headless Service** (`clusterIP: None`) named `db`, set as `serviceName: db`, gives each Pod a Domain Name System (DNS) name. In the same namespace (a group of Kubernetes resources), `db-0.db` resolves to the new Pod’s IP once it is ready.

Use a StatefulSet when it matters *which member* a replacement becomes.

- **MySQL.** `db-0` accepts writes and `db-1` copies them from `db-0.db`. If `db-0` is replaced, `db-1` reconnects by name. Replication needs separate setup.
- **ZooKeeper.** Each server’s id is its ordinal plus one, so a new `zk-1` rejoins as server 2.

## 2. Ordered changes

By default, Pods change one at a time.

- **Start up.** `db-1` starts once `db-0` is ready.
- **Update.** `db-1` is updated and ready before `db-0` changes.
- **Scale down.** `replicas: 1` removes `db-1`.

`podManagementPolicy: Parallel` lets Pods start or stop together when scaling.

Scaling down or deleting the StatefulSet keeps claims by default (its **retention policy**), so a new `db-1` reuses `data-db-1`. Deleting a claim triggers the volume’s **reclaim policy**. A volume created on demand defaults to `Delete`, which destroys its files.

## 3. Sticky sessions

Two different things are “sticky”.

- **Sticky identity:** which *name* a replacement Pod gets. A StatefulSet provides it.
- **Sticky session:** which *Pod* gets a client’s next connection. A Service provides it, so the shop keeps its Deployment.

With `sessionAffinity: ClientIP`, the `web` Service tries to send new connections from one source IP to the same ready Pod. That suits in-cluster clients. A browser often arrives through a proxying load balancer, so the Service sees the balancer’s IP. Stickiness is then set on the balancer, usually with its own cookie.

The diagram tries a StatefulSet for the web Pods. The headless Service `peers` only gives Pods DNS names. The regular `web` Service still does sticky routing. The app, not the Service, reads its session cookie to find your cart.

A new `web-0` keeps its name but starts with fresh memory. Only a cart saved in the shared database survives.

![sticky-sessions.svg](images/sticky-sessions.svg)

## Check your understanding

1. `db-0` is replaced on another machine. What does it keep?

   <details>
   <summary>Answer</summary>

   Its name, its claim `data-db-0`, and the address `db-0.db`.

   </details>

2. You scale `db` from 2 to 1. Which Pod leaves, and is its claim kept?

   <details>
   <summary>Answer</summary>

   `db-1` leaves. Yes, by default.

   </details>

3. The web Pods need sticky sessions. Does that call for a StatefulSet?

   <details>
   <summary>Answer</summary>

   No. The Service’s `sessionAffinity` does it. A StatefulSet keeps names, not memory.

   </details>

# Sources

- [Kubernetes — StatefulSets, identity, ordering, and PVC retention](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes — StatefulSet walkthrough with network names and per-Pod storage](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)
- [Kubernetes — Choosing a Deployment or a StatefulSet](https://kubernetes.io/docs/concepts/workloads/)
- [Kubernetes — How a Deployment uses ReplicaSets to manage Pods](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes — Service selectors and headless Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes — DNS names for Pods and Services](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes — Service session affinity](https://kubernetes.io/docs/reference/networking/virtual-ips/#session-affinity)
- [Kubernetes — Which source IP address a Service sees](https://kubernetes.io/docs/tutorials/services/source-ip/)
- [Kubernetes Gateway API — Cookie-based session persistence at a proxy](https://gateway-api.sigs.k8s.io/geps/gep-1619/)
- [Kubernetes — What changes when a Pod is replaced](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-lifetime)
- [Kubernetes — When a Pod counts as ready](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions)
- [Kubernetes — PersistentVolumes, claims, and reclaim policies](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes — Configuring database replication in a StatefulSet](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)
- [Kubernetes — ZooKeeper server identities and hostnames](https://kubernetes.io/docs/tutorials/stateful-application/zookeeper/)
- [Django — Storing web sessions in a database](https://docs.djangoproject.com/en/5.2/topics/http/sessions/#using-database-backed-sessions)
- [Kubernetes — Pods and containers](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes 1.9 release — General availability of StatefulSet](https://kubernetes.io/blog/2017/12/kubernetes-19-workloads-expanded-ecosystem/)
