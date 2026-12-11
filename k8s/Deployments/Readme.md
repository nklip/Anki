# Deployments and ReplicaSets

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**A Deployment is how you usually run a stateless app on Kubernetes.** You write down the desired state, such as "keep 3 copies of image `checkout:1.4` running", and Kubernetes keeps it true. When you change the image, the Deployment replaces the Pods gradually, so the app keeps serving during the release.

## A minimal Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout
  strategy:
    rollingUpdate:
      maxSurge: 1         # at most 1 Pod above replicas
      maxUnavailable: 0   # never fewer than 3 ready Pods
  template:               # the Pod template: what each Pod looks like
    metadata:
      labels:
        app: checkout
    spec:
      containers:
        - name: checkout
          image: registry.example.com/checkout:1.4
          readinessProbe:
            httpGet: { path: /ready, port: 8080 }
```

A Deployment does not create Pods itself. For each version of the **Pod template** it creates a **ReplicaSet**, whose only job is to keep N matching Pods alive. Changing `replicas` just scales the current ReplicaSet. Changing the template, for example the image, creates a new ReplicaSet and starts a **rollout**.

## Where it works in the cluster

Run `kubectl set image deployment/checkout checkout=registry.example.com/checkout:1.5` and look at the cluster halfway through. The top box is the control plane. The Deployment and both ReplicaSets exist only there, as records in etcd, and their controllers act on them. The controllers have scaled the old ReplicaSet down to 2 Pods and the new one up to 2. The bottom boxes are worker nodes, where only Pods run. The kubelet on each node starts the containers of the Pods assigned to it.

![deployment-rollout.svg](images/deployment-rollout.svg)

Note `checkout-e`, still starting. The Deployment removes another v1.4 Pod only after this new Pod passes its **readiness probe**, meaning the app answers on `/ready`. With `maxSurge: 1` and `maxUnavailable: 0`, there are never more than 4 Pods or fewer than 3 ready ones.

`RollingUpdate` is the default strategy; without settings it allows 25% surge and 25% unavailable. The other built-in strategy, `Recreate`, stops all old Pods before starting new ones, causing a short outage. Blue-green and canary releases need extra tools, such as Argo Rollouts.

## Watch and roll back

```bash
kubectl rollout status deployment/checkout    # wait for the rollout to finish
kubectl rollout history deployment/checkout   # list kept revisions
kubectl rollout undo deployment/checkout      # go back to the previous template
```

### Important limit

**A failed rollout does not roll back by itself.** If new Pods never become ready, the rollout stalls, and after `progressDeadlineSeconds` (600 s by default) the Deployment reports `ProgressDeadlineExceeded`. A person or a CI/CD pipeline must run `undo`. Undo restores only the Pod template, not database migrations.

# Sources

- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes — ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes — Liveness, readiness, and startup probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Kubernetes — Cluster components](https://kubernetes.io/docs/concepts/overview/components/)
- [Argo Rollouts — Overview](https://argo-rollouts.readthedocs.io/en/stable/)
