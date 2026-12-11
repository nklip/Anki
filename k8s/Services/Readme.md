# Services

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**A Service is a fixed name and address in front of a group of Pods that keeps changing.** Pods are replaced all the time: after a crash, during a release, or when the app scales. Each new Pod gets a new IP address, so other apps should never call Pods directly. They call the Service, and Kubernetes forwards each request to one of the ready Pods behind it. It plays the role a load balancer's hostname plays in front of a pool of Java app servers.

## A small example

The `users` app runs in several Pods, each with the **label** `app: users`, a key-value tag. This Service picks them by that label:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: users-service
spec:
  selector:
    app: users         # send traffic to Pods with this label
  ports:
    - port: 80         # port that clients call
      targetPort: 8080 # port the app listens on in each Pod
```

Kubernetes gives the Service a virtual IP address, the **ClusterIP**, such as `10.96.0.20`, and a DNS name. A Pod in the same namespace calls `http://users-service`; from another namespace it adds the namespace, as in `users-service.shop`.

## Where it works in the cluster

A Service is not a program running on one machine. Read the picture from the top. The control plane stores the Service, and the **EndpointSlice** controller keeps a list of the Pods whose labels match and whether each is ready. On every node, **kube-proxy** (or a network plugin that replaces it) watches both and turns them into forwarding rules. When the orders Pod calls `users-service`, the rules on its own node send the request to Pod A on the same node or Pod B on another node.

![service-backends.svg](images/service-backends.svg)

Two consequences follow. A Pod that fails its readiness probe drops off the list and stops getting traffic without being deleted. And the Service never creates or restarts Pods; a Deployment does that.

## Traffic from outside the cluster

The **type** field decides who can reach a Service:

| Type | Reachable from |
| --- | --- |
| `ClusterIP` (default) | Only inside the cluster. |
| `NodePort` | Also a port, by default 30000–32767, on every node. |
| `LoadBalancer` | Also an external load balancer from the cloud provider. |
| `ExternalName` | No proxying: a DNS alias for an outside name. |

To route browser traffic by path, put **Gateway API** (or the older **Ingress**) in front. Follow `/users` and `/orders` down the picture: the proxy sends each path to its ClusterIP Service, and each Service picks its Pods by label. The Deployments only manage the Pods; requests never pass through them.

![gateway-routing.svg](images/gateway-routing.svg)

### Common surprises

- **Selector typo:** no Pod matches, so the Service has no backends and calls fail. `kubectl get endpointslices -l kubernetes.io/service-name=users-service` shows the empty list.
- **Headless Service:** with `clusterIP: None` there is no virtual IP; DNS returns the Pod IPs directly, as StatefulSets need.

# Sources

- [Kubernetes — Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes — EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Kubernetes — Virtual IPs and service proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Kubernetes — DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes — Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Kubernetes — Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
