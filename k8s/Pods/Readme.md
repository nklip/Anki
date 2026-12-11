# Pods

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**A Pod is the smallest thing Kubernetes runs: one or more containers that always run together on one node and share one network address.** Most Pods hold a single application container. In Java terms, one Pod is like one running instance of your Spring Boot service, with its own IP. To handle more load, you run more Pods.

## A minimal Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: checkout
  labels:
    app: checkout           # Services and controllers find Pods by label
spec:
  containers:
    - name: checkout
      image: registry.example.com/checkout:2.0
      ports:
        - containerPort: 8080
```

You rarely write a bare Pod like this. A [Deployment](../Deployments/Readme.md) uses the same container spec as a template and keeps several copies running. A bare Pod that dies is not recreated.

## Where Pods run in the cluster

Read the picture from the top left. An engineer or pipeline applies a Deployment that asks for 4 `checkout` replicas, and the **API server** stores it. In the control plane, the controller manager creates 4 Pod records through a ReplicaSet, and the **scheduler** assigns each one to a node. On each worker node, the **kubelet** sees the Pods assigned to its node and tells the **container runtime** to start their containers. Pods A and B land on node 1, Pods C and D on node 2, and each gets its own IP.

On the right, a user's request passes the cloud load balancer and an Ingress or Gateway proxy to the `checkout` **Service**. The Service sends it to one ready Pod labelled `app=checkout`, on either node.

![k8s-cluster.svg](images/k8s-cluster.svg)

Check it yourself:

```bash
kubectl get pods -l app=checkout -o wide   # shows each Pod's IP and node
```

## Inside one Pod

Containers in the same Pod share the Pod's IP address and ports. They talk to each other over `localhost`, so two of them cannot both listen on port 8080. They can also share a volume when both mount it, but each keeps its own container filesystem. A typical second container is a helper, called a sidecar, such as a log shipper.

![pod-shared-resources.svg](images/pod-shared-resources.svg)

### Common surprises

- **Pods never move.** When a node fails or a Pod is deleted, the controller creates a new Pod, possibly on another node, with a new name and a new IP. That is why clients call the Service, not Pod IPs.
- **Restart is not replace.** A crashed container restarts inside the same Pod and keeps its IP. `kubectl get pods` shows the RESTARTS count growing.
- **Scale with Pods, not containers.** Four web containers in one Pod share one node and live and die together. Set `replicas: 4` on the Deployment instead.

# Sources

- [Kubernetes — Pods and shared resources](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes — Pod lifecycle and replacement](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes — Sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Kubernetes — Cluster components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes — Service](https://kubernetes.io/docs/concepts/services-networking/service/)
