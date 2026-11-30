# CloudNativePG (CNPG)

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**CloudNativePG (CNPG) manages PostgreSQL databases on Kubernetes.** Imagine an online shop that uses PostgreSQL to store orders. CNPG is the open-source **operator** that sets up the database servers the shop asks for and watches them so it can act if one fails.

## What does the shop ask Kubernetes to run?

Installing CNPG adds a **custom resource**, a new kind of object you can ask Kubernetes to manage. In the example below, `kind: Cluster` describes a group of PostgreSQL servers **inside your existing Kubernetes cluster**. The shop names the group `shop-db`. The example assumes Kubernetes can supply disk space through its default storage class.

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

`instances: 3` asks for three running PostgreSQL servers in total. One is the **primary**, which accepts writes. The other two are **replicas**, which follow the primary’s changes and can serve reads. CNPG manages each server directly in its own **Pod**, the unit Kubernetes uses to run containers.

`size: 1Gi` requests one gibibyte of persistent disk space **per server**. CNPG makes a separate storage request (a `PersistentVolumeClaim`) for each Pod. Each server uses that space to store its own copy of the data.

## Where does a new order go?

Follow a new order across the middle row of the diagram. The shop connects to `shop-db-rw`, a Kubernetes **Service** that gives the app a stable name for reaching the current primary. The primary saves the order. The green arrows show how PostgreSQL sends the changes to both replicas. Each applies the changes to its own copy. This process is called **streaming replication**.

![cnpg-cluster.svg](images/cnpg-cluster.svg)

To display order history, the shop can use `shop-db-ro`, the read-only Service that directs connections to replicas. By default, replication is **asynchronous**. The primary can confirm a new order before a replica receives it, so the order might briefly be missing from that page.

## What if the primary fails?

If the primary fails, CNPG can promote a healthy replica to take over writes. This is **automatic failover**. The shop loses its connection to the old primary. Once the new primary is ready, the shop can reconnect using the same `shop-db-rw` name. If the new primary never received the latest confirmed order, that order can be lost.

If someone accidentally deletes an order, PostgreSQL copies the deletion to the replicas too. A separate **backup** taken while the order still existed gives the shop a copy it can restore.

# Sources

- [CloudNativePG 1.28 — Overview and operator responsibilities](https://cloudnative-pg.io/docs/1.28/)
- [CloudNativePG 1.28 — Quickstart and minimal Cluster manifest](https://cloudnative-pg.io/docs/1.28/quickstart/)
- [CloudNativePG 1.28 — Automated failover](https://cloudnative-pg.io/docs/1.28/failover/)
- [CloudNativePG 1.28 — Service management](https://cloudnative-pg.io/docs/1.28/service_management/)
- [CloudNativePG 1.28 — Custom Pod controller](https://cloudnative-pg.io/docs/1.28/controller/)
- [CloudNativePG 1.28 — Storage and per-instance claims](https://cloudnative-pg.io/docs/1.28/storage/)
- [CloudNativePG 1.28 — Replication and durability](https://cloudnative-pg.io/docs/1.28/replication/)
- [PostgreSQL — Streaming replication and how far replicas can lag](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION)
- [CloudNativePG 1.28 — Backup and recovery concepts](https://cloudnative-pg.io/docs/1.28/backup/)
