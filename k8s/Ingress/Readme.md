# Ingress

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**The Ingress API became generally available in Kubernetes 1.19 with KEP-1453.**

An Ingress is a set of web routing rules: "requests for this host and path go to that Service". It lets many apps share one public address. The Ingress object only stores the rules. A separate program, the **Ingress controller**, reads them and does the routing.

## A small example

A shop runs two apps, `users` and `orders`. Each already has a [Service](../Services/Readme.md), a stable name in front of its Pods. One Ingress sends both paths of `example.com` to the right Service:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: traefik      # which controller applies these rules
  rules:
    - host: example.com
      http:
        paths:
          - path: /users
            pathType: Prefix
            backend: { service: { name: users-service, port: { number: 80 } } }
          - path: /orders
            pathType: Prefix
            backend: { service: { name: orders-service, port: { number: 80 } } }
```

`Prefix` matches whole path segments: `/orders` and `/orders/42` match, `/orders-old` does not.

## Where it works in the cluster

Two different things are drawn. The **Ingress** itself, the purple box, is only rules stored in the control plane; it does not live on any node or inside any Pod. The **Ingress controller**, the orange boxes, is a proxy program that runs as ordinary Pods. It usually runs several copies spread over the nodes, sometimes one per node, and each copy watches the same rules.

Follow a request for `example.com/orders`. The browser reaches a cloud load balancer that owns the public IP, which hands the request to any controller Pod. That Pod matches `/orders` and forwards the request to an orders app Pod behind `orders-service`, on whichever node it runs.

![ingress-routing.svg](images/ingress-routing.svg)

**Without a controller, an Ingress does nothing.** You must choose and install one, or use the one your cloud provides, which configures its own load balancer. For HTTPS, the proxy ends the TLS connection so it can read the path. Ingress covers HTTP and HTTPS only; for other traffic, such as a database port, use a Service of type `LoadBalancer`.

<a id="gateway-api-version"></a>

## Ingress today and Gateway API

The Ingress API is frozen: still supported, with no plans to remove it, but no new features. The popular **Ingress NGINX** controller was retired on March 24, 2026; other controllers still apply the same rules. For new designs, Kubernetes recommends **Gateway API**, which splits the job in two: a `Gateway` defines where traffic arrives, and an `HTTPRoute` holds the host and path rules, so platform and app teams can own them separately.

<details>
<summary>Follow the same routes with Gateway API</summary>

The `GatewayClass` picks the controller, the `Gateway` listens on port 443, and the `HTTPRoute` maps `/users` and `/orders` to the same two Services. Gateway API needs its Custom Resource Definitions (CRDs) installed and a compatible controller.

![gateway-routing.svg](images/gateway-routing.svg)

</details>

# Sources

- [Kubernetes — Ingress rules, path types, TLS, and API status](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes — Ingress controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Kubernetes — Ingress NGINX retirement announcement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) and [confirmation of the March 2026 retirement](https://kubernetes.io/blog/2026/03/30/kubernetes-v1-36-sneak-peek/#ingress-nginx-retirement)
- [Kubernetes — Services](https://kubernetes.io/docs/concepts/services-networking/service/) and [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes — Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Kubernetes — Deployments and their ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Enhancement Proposal 1453 — Ingress API graduation](https://github.com/kubernetes/enhancements/tree/master/keps/sig-network/1453-ingress-api)
