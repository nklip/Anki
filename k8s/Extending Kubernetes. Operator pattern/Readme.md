# Extending Kubernetes. Operator pattern

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**Think of an operator as a plugin that teaches Kubernetes how to manage a particular application.** Kubernetes can start a PostgreSQL container. A PostgreSQL operator also knows how to set up a second server and keep its copy of the data up to date.

The operator runs as a separate program. It uses the Kubernetes application programming interface (API) to check what's running and request changes.

An online shop's database, `shop-db`, has two **instances** (PostgreSQL servers). The **primary** records new orders. A **replica** copies those changes and handles order history lookups. As more customers check their orders, the shop wants a second replica.

## What do you change?

The shop uses [CloudNativePG](../CloudNativePG/Readme.md), a PostgreSQL operator. Here, `kind: Cluster` describes a group of PostgreSQL servers inside the existing Kubernetes cluster.

In `shop-db.yaml`, change `instances` from `2` to `3`. This example assumes a default storage class can provide disk space.

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: shop-db
spec:
  instances: 3
  storage:
    size: 1Gi
```

The `spec` section describes the **desired state**. `instances: 3` means **one primary and two replicas**. `size: 1Gi` requests one gibibyte of disk space per instance.

Submit the file with `kubectl`, the Kubernetes command-line tool.

```bash
kubectl apply -f shop-db.yaml
```

## How does Kubernetes understand this request?

CloudNativePG installs a **CustomResourceDefinition (CRD)** that registers `Cluster` as a new kind of object in the Kubernetes API. The CRD sets rules the API server checks. For example, `instances` must be a positive whole number.

The `Cluster` named `shop-db` is one **custom resource (CR)** of that kind. You could create another called `test-db` with its own settings.

**A CRD alone can't start a database.** The **operator pattern** pairs custom resources with a **controller**, a program that watches those objects and manages the application they describe.

## Where does the operator run?

A **Pod** groups one or more containers that run together on a machine called a **worker node**. Here, the CloudNativePG controller runs in its own green Pod on node 1. The green line shows how it watches `shop-db` through the API server in the **control plane**, which manages the cluster.

Why four Pods for three instances? Only the three orange Pods run PostgreSQL.

![operator-in-cluster.svg](images/operator-in-cluster.svg)

## How does the third server become ready?

The controller sees two instances and a target of three. It requests storage and a new Pod through the API. The scheduler picks a node for the Pod. CloudNativePG sets up the replica to copy the primary's data and keep receiving changes.

The controller compares what it observes with `spec`, acts if needed, and checks again. This loop is called **reconciliation**. The controller reports what it sees in `status`.

Compare the first two rows below. Both show `status.readyInstances: 2`, meaning two servers are ready. In the second row, the third server already exists, so the controller waits for it to finish starting.

![operator-reconciliation.svg](images/operator-reconciliation.svg)

The controller keeps watching even when all three instances are ready. If the primary fails, CloudNativePG can promote a healthy replica to take its place. This is **failover**, and it can happen without another change to `spec`.

# Sources

- [Kubernetes — Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Kubernetes — Control plane and worker nodes](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes — Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes — Custom resources, CRDs and controllers](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Kubernetes — Controllers and the control loop](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Kubernetes — Object specifications and status](https://kubernetes.io/docs/concepts/overview/working-with-objects/#object-spec-and-status)
- [CloudNativePG 1.28 — Primary, replicas and failover](https://cloudnative-pg.io/docs/1.28/)
- [CloudNativePG 1.28 — Operator deployment](https://cloudnative-pg.io/docs/1.28/installation_upgrade/#details-about-the-deployment)
- [CloudNativePG 1.28 — One Pod per PostgreSQL instance](https://cloudnative-pg.io/docs/1.28/controller/)
- [CloudNativePG 1.28 — Pod placement](https://cloudnative-pg.io/docs/1.28/scheduling/)
- [CloudNativePG 1.28 — Example Cluster configuration](https://cloudnative-pg.io/docs/1.28/quickstart/)
- [CloudNativePG 1.28 — Cluster specification and status fields](https://cloudnative-pg.io/docs/1.28/cloudnative-pg.v1/#clusterspec)
- [CloudNativePG 1.28 — Scaling replicas](https://cloudnative-pg.io/docs/1.28/operator_capability_levels/#scale-up-and-down-of-replicas)
- [CloudNativePG 1.28 — Storage for each instance](https://cloudnative-pg.io/docs/1.28/storage/)
