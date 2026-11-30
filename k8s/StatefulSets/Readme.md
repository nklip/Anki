# StatefulSets

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**A StatefulSet, generally available since Kubernetes 1.9, gives each copy of an application a sticky identity that survives Pod replacement.**

A **Pod** is a group of one or more containers that Kubernetes runs together. Imagine a StatefulSet named `db` running two copies of the same database software, one per Pod. Kubernetes calls these copies **replicas** and names the Pods `db-0` and `db-1`. If Kubernetes replaces `db-0`, the new Pod gets the name `db-0` and can reconnect to that member's own storage. That's what makes the identity *sticky*.

## What happens if `db-0` is deleted?

1. **Kubernetes creates a new Pod named `db-0`.** The number at the end, called the *ordinal*, identifies this member of the set. The new Pod keeps that number even if it runs on a different machine and gets a different Internet Protocol (IP) address.
2. **The new Pod opens the same database files.** In this example, each member saves its files on a **persistent volume**, storage that outlives the Pod. The StatefulSet uses `volumeClaimTemplates` to create a separate storage request, called a **PersistentVolumeClaim (PVC)**, for each member. The replacement uses the existing claim for `db-0` to reconnect to its volume.

The top arrow shows the replacement. Both lower arrows lead to the same storage claim.

![statefulset-identity.svg](images/statefulset-identity.svg)

## How do other Pods find `db-0` again?

You create a **headless Service** so other Pods can look up each database member by name. If the Service is named `db` and the StatefulSet uses `serviceName: db`, a client in the same namespace (a named group of Kubernetes resources) can use `db-0.db`. Once the replacement is ready, the cluster's Domain Name System (DNS) can resolve that same name to its new address.

## In what order do the Pods change?

With the default settings, Kubernetes handles the two members one at a time.

- **Start up.** Kubernetes starts `db-0` and waits until it is ready before starting `db-1`.
- **Scale down.** Reducing the set from two Pods to one removes `db-1`. Its claim is kept, so if you scale back up, `db-1` can reopen its files.
- **Roll out a new version.** Kubernetes updates `db-1` first. Once it is ready, Kubernetes updates `db-0`.

You can set `podManagementPolicy: Parallel` to let several Pods start or stop together during scaling.

Deleting the StatefulSet also keeps claims by default. Its **retention policy** can delete claims on scale-down or deletion. After a claim is deleted, the volume's **reclaim policy** determines what happens to the storage.

## When is a StatefulSet a good fit?

Use a **StatefulSet** when it matters *which member* a replacement Pod becomes.

- **MySQL database.** Suppose `db-0` accepts writes and `db-1` copies its records. If `db-0` is replaced, it reopens its own files and `db-1` can still find it at `db-0.db`. Database roles, replication, and backups need separate setup.
- **ZooKeeper cluster.** The servers know each other by number and hostname. If `zk-1` is configured as server 2, its replacement can rejoin as server 2 at the hostname its peers already know.
- **Web shop with sticky sessions.** A **Deployment** works here. Set `sessionAffinity: ClientIP` on its load-balancing Service to route repeat connections from the same client IP to the same available Pod. If a cart lives only in that Pod's memory, replacing the Pod loses the cart. A shared database lets any Pod retrieve it.

# Sources

- [Kubernetes — StatefulSets, identity, ordering, and PVC retention](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes — StatefulSet walkthrough with network names and per-Pod storage](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)
- [Kubernetes — Service session affinity](https://kubernetes.io/docs/reference/networking/virtual-ips/#session-affinity)
- [Kubernetes — PersistentVolumes, claims, and reclaim policies](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes — Configuring database replication in a StatefulSet](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)
- [Kubernetes — ZooKeeper server identities and hostnames](https://kubernetes.io/docs/tutorials/stateful-application/zookeeper/)
- [Django — Storing web sessions in a database](https://docs.djangoproject.com/en/5.2/topics/http/sessions/#using-database-backed-sessions)
- [Kubernetes — Pods and containers](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes 1.9 release — General availability of StatefulSet](https://kubernetes.io/blog/2017/12/kubernetes-19-workloads-expanded-ecosystem/)
