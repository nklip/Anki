# VPA

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**The Vertical Pod Autoscaler (VPA) watches how much CPU and memory your containers really use and sets their resource requests to match.** It is an add-on you install separately, not part of core Kubernetes. Think of tuning a JVM's `-Xmx` from production metrics instead of guessing.

## Requests in one minute

A container's **request** is what the scheduler reserves for it on a node, for example `cpu: 100m` (0.1 CPU) and `memory: 128Mi`. Too low, and the app is slowed down or killed when it runs out of memory. Too high, and you pay for idle nodes. VPA picks the numbers from real usage.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: checkout-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout
  updatePolicy:
    updateMode: "Off"        # only recommend; see the modes below
```

Read its advice with `kubectl describe vpa checkout-vpa`.

## Where it works in the cluster

VPA is three ordinary Pods, plus **Metrics Server** for usage data. They run on whatever nodes the scheduler picks, and they never reach into another node: every step is a request to the API server. Follow the numbers in the picture:

1. The **recommender** reads the usage Metrics Server collected and writes a target, here 250m CPU and 256Mi, into the VPA object.
2. The **updater** asks the API server to evict a `checkout` Pod that still asks for 100m and 128Mi. Its ReplicaSet creates a replacement.
3. Before storing the new Pod, the API server calls the **admission controller**, which writes the new requests into it.
4. The scheduler places the new Pod on any node with room, not necessarily the old one.

The number of Pods stays the same. Only each Pod's size changes.

![vpa-resource-sizing.svg](images/vpa-resource-sizing.svg)

## Update modes

| Mode | What VPA does |
| --- | --- |
| `Off` | Recommends only. Steps 2 and 3 never happen. |
| `Initial` | Only step 3: sets requests when a Pod is created for another reason. |
| `Recreate` | Also evicts running Pods to apply new requests. |
| `InPlaceOrRecreate` | Resizes running Pods without a restart when the cluster supports it, otherwise evicts. |

### Common surprises

- **Applying advice can restart Pods.** In `Recreate` mode the updater evicts them. Start with `Off`, and set a PodDisruptionBudget.
- **Bigger Pods still need room.** If no node fits the new request, the Pod stays Pending until a node autoscaler such as [Karpenter](../Karpenter/Readme.md) adds one.
- **Don't fight the HPA.** The [Horizontal Pod Autoscaler](../HPA/Readme.md) measures CPU use divided by the CPU request. If VPA changes that request, it moves the HPA's signal. Let the HPA scale on another metric.

# Sources

- [Kubernetes — Vertical Pod Autoscaling and installation requirements](https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/)
- [Kubernetes — Resource requests, limits, CPU units, and memory units](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes Autoscaler — VPA components and recommendation flow](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/components.md)
- [Kubernetes Autoscaler — VPA update modes and resource policies](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/api.md)
- [Kubernetes Autoscaler — VPA limitations and combining it with HPA](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/known-limitations.md)
- [Kubernetes — Horizontal Pod Autoscaling and utilization targets](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Kubernetes — Pod disruption budgets](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
