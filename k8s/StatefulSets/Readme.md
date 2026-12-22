# StatefulSets

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**A StatefulSet, generally available since Kubernetes 1.9, gives each replica a stable identity across Pod replacements.**

A **Pod** groups one or more containers that run together. A **replica** is one copy of an application. A web shop can run two separate groups of Pods.

- **Web servers.** The **Deployment** `web` uses a **ReplicaSet** to keep two Pods running. Both read carts from the same database, so either can serve a shopper.
- **Database.** The **StatefulSet** `db` manages `db-0` and `db-1` directly. Each member needs a stable name so its peer can find it after a failure.

Solid branches show Pod ownership. A **Service** helps clients reach Pods. Dashed lines show how each Service selects Pods by label, such as `app=db`.

![statefulset-identity.svg](images/statefulset-identity.svg)

## Why does a deleted `db-0` come back?

With `replicas: 2`, the StatefulSet replaces the missing `db-0`. The number, or *ordinal*, stays the same even if the machine and Internet Protocol (IP) address change.

The StatefulSet uses the `data` template in `volumeClaimTemplates` to create a storage request called a **PersistentVolumeClaim (PVC)** per member. The new `db-0` reuses `data-db-0` to reopen files on its **persistent volume**, which outlives the Pod.

## Why is the address `db-0.db`?

A **headless Service** has no shared IP address (`clusterIP: None`). Create one named `db` and set `serviceName: db` on the StatefulSet.

In `db-0.db`, `db-0` names the Pod and `db` names the Service. Within the same namespace (a group of Kubernetes resources), the Domain Name System (DNS) can return the new Pod’s IP address once it is ready.

## In what order do the Pods change?

By default, the Pods change one at a time.

- **Start up.** `db-1` starts once `db-0` is ready.
- **Roll out an update.** Kubernetes updates `db-1`, waits for it to be ready, then updates `db-0`.
- **Scale down.** Setting `replicas: 1` removes `db-1`, leaving only `db-0`.

You can set `podManagementPolicy: Parallel` to let Pods start or stop together during scaling.

## What happens to the claims?

The StatefulSet’s **retention policy** controls whether scaling down or deleting the StatefulSet also deletes claims. By default, it keeps them, so `db-1` can reuse `data-db-1` when you scale back up. If a claim is deleted, the volume’s **reclaim policy** determines what happens to the storage.

## When is a StatefulSet a good fit?

Use one when it matters *which member* a replacement becomes.

- **MySQL.** The shop configures `db-0` to accept writes and `db-1` to copy them from `db-0.db`. If `db-0` is replaced, `db-1` can reconnect by name. Replication and backups need separate setup.
- **ZooKeeper.** A startup script can assign each server its Pod’s ordinal plus one. In a StatefulSet named `zk`, a new `zk-1` then rejoins as server 2.

## Do sticky sessions need a StatefulSet?

**No.** The shop can keep its **Deployment**. With `sessionAffinity: ClientIP`, the `web` Service tries to send new connections from one IP to the same ready Pod. The app uses a cookie to find your cart.

What if a **StatefulSet** replaced the web **Deployment**? Two Services select Pods labeled `app=web`. The headless Service (`serviceName: peers`) provides Pod DNS names. The regular `web` Service handles **sticky sessions**.

A new `web-0` keeps the name (**sticky identity**) but starts with fresh memory. Either Pod can load your cart from the shared database.

![sticky-sessions.svg](images/sticky-sessions.svg)

# Sources

- [Kubernetes — StatefulSets, identity, ordering, and PVC retention](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes — StatefulSet walkthrough with network names and per-Pod storage](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)
- [Kubernetes — Choosing a Deployment or a StatefulSet](https://kubernetes.io/docs/concepts/workloads/)
- [Kubernetes — How a Deployment uses ReplicaSets to manage Pods](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes — Service selectors and headless Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes — DNS names for Pods and Services](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes — Service session affinity](https://kubernetes.io/docs/reference/networking/virtual-ips/#session-affinity)
- [Kubernetes — What changes when a Pod is replaced](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-lifetime)
- [Kubernetes — PersistentVolumes, claims, and reclaim policies](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes — Configuring database replication in a StatefulSet](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)
- [Kubernetes — ZooKeeper server identities and hostnames](https://kubernetes.io/docs/tutorials/stateful-application/zookeeper/)
- [Django — Storing web sessions in a database](https://docs.djangoproject.com/en/5.2/topics/http/sessions/#using-database-backed-sessions)
- [Kubernetes — Pods and containers](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes 1.9 release — General availability of StatefulSet](https://kubernetes.io/blog/2017/12/kubernetes-19-workloads-expanded-ecosystem/)
