# Standalone Envoy

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**With standalone Envoy, your team runs the Envoy proxy and writes its configuration yourself.** Envoy is the same proxy that Istio uses. "Standalone" means no mesh generates its settings for you. You can place it at the cluster edge to receive client requests, or beside an application to handle the calls that application makes.

The article covers Envoy's two placements, its configuration, how changes reach it, and when you need Envoy, Istio, or neither.

[**Prerequisites:** What a proxy is and why you would add one](#prerequisites-what-a-proxy-is-and-why-you-would-add-one)

**The four core topics:**

1. [Envoy at the cluster edge](#1-envoy-at-the-cluster-edge)
2. [Envoy beside an application](#2-envoy-beside-an-application)
3. [What you configure: listener, route, cluster](#3-what-you-configure-listener-route-cluster)
4. [How configuration changes reach Envoy](#4-how-configuration-changes-reach-envoy)

[**Advanced:** When you need Envoy, Istio, or neither](#advanced-when-you-need-envoy-istio-or-neither)

## Prerequisites: What a proxy is and why you would add one

A **proxy** is a program that receives a network request and forwards it to a destination. Every request passes through it, so it can route, balance load, retry, enforce timeouts, and count errors.

**Why not do this in the application?** In a Java service you might: Resilience4j gives you retries and timeouts, and Spring Cloud LoadBalancer picks an instance. But a company with Java, Go, and Python services then needs three libraries that behave the same way, and changing a retry rule means rebuilding every service. Envoy runs as a separate process, so one configuration works for every language. The price is one more program to run and one extra network hop.

## 1. Envoy at the cluster edge

**The problem:** browsers need one public address, but the shop is several services, each of which would otherwise need its own address and its own routing, encryption, and logging rules.

An **edge reverse proxy** solves this. Envoy runs in its own Deployment behind a `LoadBalancer` Service, receives every incoming request, and forwards it by path to the right internal Service. Green arrows trace a shopper's request to `/checkout`. Blue arrows trace a call that Checkout makes to Payments inside the cluster.

![standalone-envoy-in-kubernetes-cluster.svg](images/standalone-envoy-in-kubernetes-cluster.svg)

- **User request:** user → Envoy → Checkout. An unmatched path gets a `404` from Envoy.
- **Payment call:** Checkout → Payments bypasses the edge Envoy, so its rules and metrics miss it.
- **Configuration:** a ConfigMap mounts `envoy.yaml`.

**In production:** in 2020, Dropbox replaced Nginx with Envoy for most of its traffic, including the edge.

## 2. Envoy beside an application

**The problem:** when Checkout calls Payments, nothing limits how long Checkout waits. If Payments hangs, Checkout's request threads hang with it.

The fix is a second Envoy as an extra container in the Checkout Pod, a placement called a **sidecar**. Checkout calls `http://localhost:9001`, and the local Envoy forwards the call to a Payments Pod with your rules applied.

![standalone-envoy-beside-checkout.svg](images/standalone-envoy-beside-checkout.svg)

1. **Checkout calls** `localhost:9001`, with no retry or timeout code of its own.
2. **Envoy forwards the call** with a 2-second timeout, retrying only when it cannot connect, so a payment is never sent twice.
3. **Envoy picks one Payments Pod** per request.

If Payments is slower than 2 seconds, Checkout gets `504 Gateway Timeout` instead of hanging.

**The cost:** every such Pod needs the container and a ConfigMap, kept up to date by hand. Istio automates exactly this.

## 3. What you configure: listener, route, cluster

A request meets three parts of the configuration in order:

- **Listener:** where does Envoy accept connections, such as `127.0.0.1:9001`?
- **Route:** where should this request go, with what timeout and retries?
- **Cluster:** which servers make up that destination? This Envoy term is unrelated to a Kubernetes cluster.

The core of the Checkout sidecar's `envoy.yaml`:

```yaml
static_resources:
  listeners:
  - name: payments_egress                  # Listener: where Checkout sends calls
    address:
      socket_address: { address: 127.0.0.1, port_value: 9001 }
    filter_chains:
    - filters:
      - name: envoy.filters.network.http_connection_manager
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
          stat_prefix: payments_egress
          route_config:
            virtual_hosts:
            - name: payments
              domains: ["*"]
              routes:
              - match: { prefix: "/" }     # Route: every path...
                route:
                  cluster: payments        # ...goes to the payments cluster
                  timeout: 2s              # default would be 15s
                  retry_policy: { retry_on: connect-failure, num_retries: 2 }
          http_filters:
          - name: envoy.filters.http.router
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  clusters:
  - name: payments                         # Cluster: the Payments Pods
    type: STRICT_DNS
    load_assignment:
      cluster_name: payments
      endpoints:
      - lb_endpoints:
        - endpoint:
            address:
              socket_address: { address: payments-headless.default.svc.cluster.local, port_value: 8080 }
```

**Why a headless Service?** A normal Service has one virtual IP, so Envoy would see one server and could not balance requests or spot a failing Pod. A headless Service (`clusterIP: None`) returns every ready Pod's IP, and `STRICT_DNS` treats each as a server, re-resolving every 5 seconds by default.

## 4. How configuration changes reach Envoy

**Static configuration**, as above, is read once at startup, so after editing the ConfigMap you restart Envoy. Pods that come and go are still found through DNS.

**Dynamic configuration** removes the restart: a configuration server pushes listeners, routes, clusters, and endpoints through the **xDS** APIs (LDS, RDS, CDS, EDS). Istio and Envoy Gateway are such servers. Dropbox runs its own, so standalone does not have to mean static.

## Advanced: When you need Envoy, Istio, or neither

**Istio is not an alternative to Envoy but a control plane that runs Envoy for you:** it deploys the proxies, configures them through xDS, and issues their certificates. So the question is who writes Envoy's configuration: nobody, your team, or Istio. For where Envoy runs in each Istio mode, see [Istio, section 6](../Istio/Readme.md#6-where-envoy-runs-in-istio).

![envoy-istio-or-neither.svg](images/envoy-istio-or-neither.svg)

**You probably need neither** for a few services in one language: a library such as Resilience4j, plus a Kubernetes Service and an Ingress controller or cloud load balancer, covers it.

**Use standalone Envoy** for an edge proxy or API gateway (TLS termination, routing by path or header, rate limiting, gRPC), or when a few services need timeouts and retries outside their code and your team can maintain each proxy's configuration.

**Use Istio** when you run many services on Kubernetes and need the same rules everywhere without touching each codebase: mutual TLS between all services with rotating certificates, "only Checkout may call Payments" policies, canary splits, and the same metrics for every call.

**Resilience4j to Envoy:** `Retry` and `TimeLimiter` become route retries and timeouts. A `CircuitBreaker` opens on a failure rate; Envoy's closest feature is **outlier detection**, which ejects one host after repeated `5xx` errors. Envoy's **circuit breakers** are concurrency limits, such as 1,024 connections per cluster by default, closer to a `Bulkhead`.

Rule of thumb: start with nothing, add Envoy when edge needs grow, and adopt Istio when hand-managing rules across services hurts.

## Check your understanding

1. Your services are in Java, Go, and Python, and need the same retry rule. Why might a proxy beat a library?

   <details>
   <summary>Answer</summary>

   One proxy configuration works for every language and changes need no rebuild. Libraries would need three matching versions.

   </details>

2. Payments becomes slow. Does the edge Envoy's timeout protect Checkout's call to it?

   <details>
   <summary>Answer</summary>

   No. That call never passes through the edge Envoy, and a proxy only affects traffic routed through it.

   </details>

3. Why does the example retry only on `connect-failure`, and why does its cluster use a headless Service?

   <details>
   <summary>Answer</summary>

   A failed connection never reached Payments, so retrying cannot charge twice. The headless Service gives Envoy every Pod's IP to balance across.

   </details>

4. You change a route in the ConfigMap, but Envoy keeps the old one. Why, and what are your options?

   <details>
   <summary>Answer</summary>

   Static resources are read only at startup. Restart Envoy, or let an xDS server push the route.

   </details>

5. A team asks: "Should we use Envoy or Istio?" Why is that a misleading question, and when is each the answer?

   <details>
   <summary>Answer</summary>

   Istio runs and configures Envoy, so the question is who writes Envoy's configuration. Standalone fits an edge gateway or a few services; Istio fits many services needing shared mTLS, policies, and traffic shifting.

   </details>

6. Your Java team relies on Resilience4j's `CircuitBreaker`. Which Envoy feature behaves most like it?

   <details>
   <summary>Answer</summary>

   Outlier detection, which removes a host from load balancing after repeated errors. Envoy's circuit breakers are limits on connections and requests, closer to a `Bulkhead`.

   </details>

# Sources

- [Envoy — What is Envoy?](https://www.envoyproxy.io/docs/envoy/latest/intro/what_is_envoy)
- [Envoy — Edge (front) proxy deployment](https://www.envoyproxy.io/docs/envoy/latest/intro/deployment_types/front_proxy)
- [Envoy — How applications send requests through a local proxy](https://www.envoyproxy.io/docs/envoy/latest/intro/deployment_types/service_to_service)
- [Envoy — Router filter: retry conditions and 504 on timeout](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/router_filter)
- [Envoy — Route timeout default of 15 seconds (`RouteAction.timeout`)](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto)
- [Envoy — Listeners, upstreams, and clusters](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/intro/terminology)
- [Envoy — Strict DNS service discovery](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/service_discovery)
- [Envoy — Cluster DNS refresh rate default (`Cluster.dns_refresh_rate`)](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/cluster.proto)
- [Envoy — Cluster statistics such as `upstream_rq_timeout`](https://www.envoyproxy.io/docs/envoy/latest/configuration/upstream/cluster_manager/cluster_stats)
- [Envoy — Static reloads and dynamic xDS configuration](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/operations/dynamic_configuration)
- [Envoy — Circuit breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking)
- [Envoy — Outlier detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier)
- [Envoy Gateway — About](https://gateway.envoyproxy.io/about)
- [CNCF — CNCF hosts Envoy (origin at Lyft)](https://www.cncf.io/blog/2017/09/13/cncf-hosts-envoy/)
- [Dropbox — How we migrated Dropbox from Nginx to Envoy (2020)](https://dropbox.tech/infrastructure/how-we-migrated-dropbox-from-nginx-to-envoy)
- [Kubernetes — Services, headless Services, and LoadBalancer exposure](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Istio — Architecture: Envoy and istiod](https://istio.io/latest/docs/ops/deployment/architecture/)
- [Resilience4j — Getting started: CircuitBreaker, Retry, Bulkhead, TimeLimiter](https://resilience4j.readme.io/docs/getting-started)
