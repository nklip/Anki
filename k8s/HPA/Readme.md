# HPA

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**The Horizontal Pod Autoscaler (HPA) adds or removes Pods of a Deployment or StatefulSet so that a metric, usually CPU use, stays near a target.** It changes how many Pods run, not how big they are and not how many nodes exist. In Java terms, it is like a thread pool that grows its worker count when every worker is busy.

## A minimal HPA

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: checkout-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60   # % of each Pod's CPU request
```

**Utilization is usage divided by the request**, not by the node's CPU. Each `checkout` Pod requests `200m` (0.2 CPU) and uses `160m`, so it runs at 80%.

## Where it works in the cluster

The HPA is not a Pod on some node. It is a control loop inside the controller manager, in the control plane. Like every component, it talks only to the API server. Follow the numbers in the picture:

1. **Metrics Server**, an ordinary Pod, collects CPU use from each node's kubelet.
2. Every 15 seconds the HPA controller reads it: 3 Pods at 80%, target 60%.
3. It sets `replicas: 4` on the Deployment.
4. The ReplicaSet controller creates `checkout` Pod 4.
5. The scheduler places it on any node with room. The load spreads, and the average drops.

![hpa-feedback.svg](images/hpa-feedback.svg)

```text
desired replicas = ceil(current replicas × current metric / target)
                 = ceil(3 × 80 / 60) = 4
```

`ceil` rounds up. Watch it work with `kubectl get hpa checkout-hpa --watch`.

### Common surprises

- **No requests, no scaling.** Without a CPU request, utilization is undefined and the HPA does nothing.
- **More Pods still need room.** If no node fits Pod 4, it stays Pending until a node autoscaler such as [Karpenter](../Karpenter/Readme.md) adds one.
- **It reacts, it does not predict.** It acts on past metrics and waits about 5 minutes before scaling down, so a sudden spike still hits the current Pods first.
- **Don't combine it with [VPA](../VPA/Readme.md) on the same CPU request.** VPA changing the request moves the HPA's signal.

# Sources

- [Kubernetes — Horizontal Pod Autoscaling, algorithm, metrics, and scaling policies](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Kubernetes — HorizontalPodAutoscaler walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- [Kubernetes — Resource requests, CPU units, and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes — Node autoscaling](https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/)
- [Kubernetes Autoscaler — VPA limitations and combining it with HPA](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/known-limitations.md)
