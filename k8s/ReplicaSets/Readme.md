# ReplicaSets

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**A ReplicaSet keeps a fixed number of identical Pods running: if one disappears, it creates a replacement.** You rarely write one yourself, because a [Deployment](../Deployments/Readme.md) creates and manages ReplicaSets for you. Still, every Deployment's Pods belong to a ReplicaSet, so knowing it explains how Kubernetes heals your app. In Java terms, it behaves like `Executors.newFixedThreadPool(3)`: when a worker thread dies, a new one takes its place.

## A minimal ReplicaSet

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: users
spec:
  replicas: 3              # how many Pods to keep
  selector:
    matchLabels:
      app: users           # which Pods count as "mine"
  template:                # blueprint for new Pods
    metadata:
      labels:
        app: users         # must match the selector
    spec:
      containers:
        - name: users
          image: registry.example.com/users:2.0
```

The ReplicaSet only counts. It compares the number of Pods matching its selector with `replicas`, creates Pods from the template when there are too few, and deletes some when there are too many.

## Where it works in the cluster

Read the picture from the top. The control plane holds the `users` Deployment and its ReplicaSet, which are only records. The **ReplicaSet controller**, part of the controller manager, watches them and does the counting: 3 wanted, 3 found. When it creates a Pod, the **scheduler** picks the node.

The worker nodes below show the result: two Pods on Node A, one on Node B, none on Node C. **Three replicas does not mean one per node.** The bottom box shows self-healing: if Node B fails, the count drops to 2 of 3, and a new Pod is created on a node that has room.

![replicaset-pod-count.svg](images/replicaset-pod-count.svg)

## Watch it heal

```bash
kubectl get rs users             # DESIRED 3, CURRENT 3, READY 3
kubectl delete pod users-7xk2p   # remove one Pod by hand
kubectl get pods -l app=users    # a replacement is already starting
```

A deleted Pod is replaced within seconds. After a node failure it takes longer: by default, Pods on an unreachable node are evicted after about 5 minutes.

### Common surprises

- **Label collisions:** a Pod you create by hand with `app: users` and no owner is adopted by the ReplicaSet. It now counts 4 and deletes one Pod to get back to 3.
- **No updates:** changing the template's image does not touch running Pods, only future ones. Rolling out a new version is the Deployment's job.
- **One per node** is a different need: use a [DaemonSet](../DaemonSets/Readme.md).

# Sources

- [Kubernetes — ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes — Cluster components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes — Scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Kubernetes — Taints and tolerations: taint-based evictions](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-based-evictions)
- [Oracle — Executors.newFixedThreadPool](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html#newFixedThreadPool(int))
- [Kubernetes — DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
