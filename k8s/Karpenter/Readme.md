# Karpenter

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**Karpenter adds worker nodes to a Kubernetes cluster when Pods have nowhere to run, and removes nodes that are no longer needed.** It is an open-source node autoscaler, most often used on AWS. A **node** is a machine, such as an EC2 instance, that runs Pods.

## The problem it solves

Your `checkout` Deployment runs 3 Pods. Traffic grows, and the [Horizontal Pod Autoscaler](../HPA/Readme.md) raises it to 5. The scheduler finds no node with enough free CPU and memory for Pods 4 and 5, so they stay **Pending**. Without Karpenter, someone has to add a machine.

## Where it works in the cluster

Karpenter is not part of the control plane. You install it, and it runs as an ordinary Pod on an existing node. Follow the picture:

1. The scheduler cannot place `checkout` 4 and 5, so they wait as Pending.
2. The Karpenter Pod watches the API server and sees them.
3. It asks the cloud provider API, outside the cluster, for a machine that fits their CPU and memory requests.
4. The machine boots, and its kubelet registers it as a new worker node.
5. The scheduler places `checkout` 4 and 5 there.

![karpenter-cluster-overview.svg](images/karpenter-cluster-overview.svg)

Karpenter only adds room. The Kubernetes scheduler still decides where each Pod runs. The same steps, short:

![karpenter-provisioning.svg](images/karpenter-provisioning.svg)

## What you configure

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
      nodeClassRef:              # how to launch, on AWS
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
  limits:
    cpu: "100"                   # at most 100 CPUs in total
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
```

- **NodePool:** which machines are allowed, and how many in total.
- **EC2NodeClass:** AWS launch settings, such as machine image, subnets, and security groups.
- **NodeClaim:** created by Karpenter, one per node it launches. You only read it.

### Common surprises

- **Requests, not usage.** Karpenter sizes nodes from the CPU and memory requests in the Pod spec, not from live load. Wrong requests mean wrong machines.
- **Consolidation moves Pods.** To save money, Karpenter removes or replaces underused nodes, which evicts and recreates their Pods. A PodDisruptionBudget limits how many go at once.
- **Not every Pending Pod can be fixed.** If a Pod needs a zone or machine type that no NodePool allows, Karpenter adds nothing.
- **Cluster Autoscaler** resizes predefined node groups. Karpenter picks individual machines that fit the waiting Pods.

# Sources

- [Karpenter — Concepts and controller placement](https://karpenter.sh/docs/concepts/)
- [Karpenter — NodePools](https://karpenter.sh/docs/concepts/nodepools/)
- [Karpenter — NodeClasses and AWS launch settings](https://karpenter.sh/docs/concepts/nodeclasses/)
- [Karpenter — NodeClaims](https://karpenter.sh/docs/concepts/nodeclaims/)
- [Karpenter — Consolidation and disruption](https://karpenter.sh/docs/concepts/disruption/)
- [Kubernetes — Node registration](https://kubernetes.io/docs/concepts/architecture/nodes/#self-registration-of-nodes)
- [Kubernetes — Node autoscaling, resource requests, and workload autoscaling](https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/)
- [Kubernetes — Pod disruption budgets](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
