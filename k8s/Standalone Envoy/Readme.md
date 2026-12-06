# Standalone Envoy

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**With standalone Envoy, your team runs the Envoy proxy and writes its configuration yourself.** Envoy is the same proxy that Istio uses. "Standalone" describes who is in charge of it: no mesh generates its settings for you. You can place it at the cluster edge to receive client requests, or beside an application to handle the calls that application makes.

This article first explains what a proxy is and why you would add one. It then walks through Envoy's two main placements, the three pieces of configuration you write, and how changes to that configuration reach a running Envoy.

[**Prerequisites:** What a proxy is and why you would add one](#prerequisites-what-a-proxy-is-and-why-you-would-add-one)

**The four core topics:**

1. [Envoy at the cluster edge](#1-envoy-at-the-cluster-edge)
2. [Envoy beside an application](#2-envoy-beside-an-application)
3. [What you configure: listener, route, cluster](#3-what-you-configure-listener-route-cluster)
4. [How configuration changes reach Envoy](#4-how-configuration-changes-reach-envoy)

[**Advanced:** Comparing standalone Envoy, Gateway API, and Istio](#advanced-comparing-standalone-envoy-gateway-api-and-istio)

## Prerequisites: What a proxy is and why you would add one

A **proxy** is a program that receives a network request and forwards it to a destination. Because every request passes through it, the proxy can make decisions and keep records along the way. Envoy can route traffic, balance load across servers, retry failed requests, enforce timeouts, check backend health, and count requests and errors.

**Why not let each application do this itself?** It can, using a library such as an HTTP client with retry support. But a company with Java, Go, and Python services then needs three libraries that must behave the same way, and changing a retry rule means rebuilding every service. Envoy runs as a separate process, so it works with an application written in any language and can be upgraded without changing the applications. The price is one more program to run and one extra network hop on each request.

Envoy was built at Lyft to help the company move away from a single large application to many smaller services. It is now a Cloud Native Computing Foundation (CNCF) project.

A few Kubernetes terms appear below:

- **Pod:** one or more containers that run together and share a network address. Containers in the same Pod reach each other at `localhost`.
- **Deployment:** keeps a chosen number of identical Pods running and replaces them when they fail or when you roll out a change.
- **Service:** a stable name for a changing set of Pods. Pods come and go, but clients keep using the same name. See [Services](../Services/Readme.md).
- **ConfigMap:** a Kubernetes object that stores non-secret configuration, such as a file that a container mounts. See [ConfigMaps and Secrets](../ConfigMaps%20and%20Secrets/Readme.md).

## 1. Envoy at the cluster edge

**The problem:** browsers outside the cluster need one public address, but the shop is several services. Without a shared entry point, each service needs its own public address and its own copy of rules for routing, encryption, and logging.

An **edge reverse proxy** solves this. Envoy runs in its own Deployment and receives every incoming request on behalf of the application servers. A Kubernetes Service of type `LoadBalancer` gives it a public address. Envoy looks at each request, for example its path, and forwards it to the right internal Service.

As in the [Istio example](../Istio/Readme.md), green arrows trace the user's request to `/checkout`. Blue arrows trace a separate call that Checkout makes to Payments inside the cluster.

![standalone-envoy-in-kubernetes-cluster.svg](images/standalone-envoy-in-kubernetes-cluster.svg)

- **User request:** user → Envoy → Checkout Service → Checkout application. Envoy sends it to Checkout because a route matches the `/checkout` path. A request whose path matches no route gets a `404` response from Envoy itself.
- **Payment call:** Checkout application → Payments Service → Payments application. This call bypasses the edge Envoy, so its rules and metrics do not cover this traffic. [Section 2](#2-envoy-beside-an-application) shows how to cover it.
- **Configuration:** a ConfigMap supplies `envoy.yaml` as a mounted file. Envoy reads its static settings at startup.

Responses return along the same connections. The Kubernetes API server and the ConfigMap are outside the request path.

**Why this matters:** one place now decides how outside traffic enters, and one place records it. Envoy can report request counts, response codes, and response times for every route without any change to Checkout's code.

**In production:** in 2020, Dropbox described replacing Nginx with Envoy for most of its traffic, including its edge. That traffic means tens of millions of open connections and millions of requests per second. The team named Envoy's detailed metrics, its HTTP/2 and gRPC features toward backends, and its typed configuration as reasons for the switch.

## 2. Envoy beside an application

**The problem:** the edge Envoy only sees traffic that enters the cluster. When Checkout calls Payments, nothing limits how long Checkout waits. If Payments hangs, Checkout's request threads wait with it, and the slowdown spreads to the shopper.

The fix is a second Envoy, placed **beside** Checkout as an extra container in the Checkout Pod. This placement is often called a **sidecar**. Checkout sends its call to `http://localhost:9001`, a port where the local Envoy listens. Envoy forwards the call to a Payments Pod and applies the rules your team configured.

![standalone-envoy-beside-checkout.svg](images/standalone-envoy-beside-checkout.svg)

Follow the numbered blue labels:

1. **Checkout calls Payments** at `localhost:9001`. Checkout needs no retry or timeout code of its own.
2. **Envoy forwards the call** and enforces a 2-second timeout. It retries only when it cannot open a connection, so a payment is never sent twice.
3. **Envoy picks one Payments Pod** for each request. It can see both Pods because the call goes through a headless Service, explained in [section 3](#3-what-you-configure-listener-route-cluster).

**What you would observe:** if Payments takes longer than 2 seconds, Envoy stops waiting and returns `504 Gateway Timeout` to Checkout. Checkout can then show a friendly error instead of freezing. On Envoy's admin page, the `cluster.payments.upstream_rq_timeout` counter goes up by one.

**Why this matters:** the timeout, retry rule, and metrics live outside Checkout's code. A Python service and a Java service get the same behavior from the same Envoy configuration.

**The cost:** you add the Envoy container and its ConfigMap to every Pod that needs one, and you keep all of those copies up to date. Istio automates exactly this step by injecting the proxy into Pods for you.

**In production:** Lyft placed an Envoy next to every application in its system. Each service talks only to its local Envoy, which gives the company consistent metrics and easier debugging for every call between services.

## 3. What you configure: listener, route, cluster

Envoy's configuration answers three questions, in the order a request meets them:

- **Listener:** where does Envoy accept connections? This is an address and port, such as `127.0.0.1:9001`.
- **Route:** which destination should this request go to, and with what rules? For example, send every path to Payments with a 2-second timeout.
- **Upstream cluster:** which servers make up that destination? Envoy calls this group a **cluster**. It is different from a Kubernetes cluster.

This is the `envoy.yaml` for the Checkout sidecar in [section 2](#2-envoy-beside-an-application):

```yaml
admin:                                   # Envoy's own status page, used to read metrics
  address:
    socket_address: { address: 127.0.0.1, port_value: 9901 }
static_resources:
  listeners:
  - name: payments_egress                # Listener: where Checkout sends its calls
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
              - match: { prefix: "/" }   # Route: every path...
                route:
                  cluster: payments      # ...goes to the payments cluster
                  timeout: 2s
                  retry_policy:
                    retry_on: connect-failure
                    num_retries: 2
          http_filters:
          - name: envoy.filters.http.router
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  clusters:
  - name: payments                       # Upstream cluster: the Payments Pods
    type: STRICT_DNS
    lb_policy: ROUND_ROBIN
    load_assignment:
      cluster_name: payments
      endpoints:
      - lb_endpoints:
        - endpoint:
            address:
              socket_address: { address: payments-headless.default.svc.cluster.local, port_value: 8080 }
```

Read it from the top. The **listener** binds to `127.0.0.1`, so only containers in the same Pod can reach it. The `http_connection_manager` filter makes Envoy understand HTTP, so it can look at paths and apply routes. The **route** sends every path to the `payments` cluster with a 2-second `timeout`. Without that line, Envoy would wait up to 15 seconds, its default. The `retry_policy` retries only `connect-failure`, because a request that never reached Payments cannot have charged anyone. Retrying on every server error could charge a customer twice. The **cluster** lists where the Payments Pods are.

The edge Envoy in [section 1](#1-envoy-at-the-cluster-edge) uses the same three parts: a public listener, a route matching the `/checkout` prefix, and a `checkout` cluster. That example points at the normal `checkout` Service, which is simpler. The next subsection explains what that choice gives up.

### Why the cluster points to a headless Service

A normal Kubernetes Service has one virtual IP address. When a client connects to it, Kubernetes picks a backend Pod for that connection. If Envoy used that address, it would see only **one** server. It could not balance requests between Pods, and it could not notice that one Pod is failing while another is healthy.

A **headless Service** is a Service with `clusterIP: None`. It has no virtual IP, and Kubernetes does not balance its traffic. Instead, its DNS name returns the IP address of every ready Pod. With `type: STRICT_DNS`, Envoy treats each returned address as a separate server. It looks the name up again every 5 seconds by default, so it notices new and removed Pods.

**What you would observe:** Envoy's admin page at `/clusters` lists one host for a normal Service but one host per Pod for a headless Service.

## 4. How configuration changes reach Envoy

**Static configuration** is what the example above uses. Everything under `static_resources` is read once, when Envoy starts. Editing the ConfigMap changes the mounted file, but a running Envoy does not reload it. To apply a change, you restart Envoy, for example by rolling out its Deployment again. Envoy also has a **hot restart** feature, where a new Envoy process takes over the listening ports while the old one drains its open connections and then exits.

**Why static is often enough:** with a `STRICT_DNS` cluster, Pods that come and go are found through DNS without any restart. You only restart Envoy when you change listeners, routes, or the list of clusters, which is rare for a small number of services.

**Dynamic configuration** removes the restart. Envoy connects to a configuration server that you run and asks for updates through the **xDS** APIs, a family of "discovery service" APIs. Each one matches a part you already know:

- **LDS** (Listener Discovery Service) sends listeners.
- **RDS** (Route Discovery Service) sends routes. Envoy swaps them in without affecting requests already in flight.
- **CDS** (Cluster Discovery Service) sends clusters.
- **EDS** (Endpoint Discovery Service) sends the servers inside each cluster, without the limits of DNS.

Move to xDS when routes change often, when there are too many proxies to restart by hand, or when you need more information about endpoints than DNS can give. You can write your own configuration server, or run a product that is one. Istio and Envoy Gateway both act as xDS servers for Envoy.

**In production:** Dropbox runs its own xDS configuration server. It connects Envoy to the company's existing service discovery, secret management, and routing systems. So standalone does not have to mean static: Dropbox still chose and runs Envoy directly, without a mesh.

## Advanced: Comparing standalone Envoy, Gateway API, and Istio

All three can put Envoy in the request path. They differ in **who writes Envoy's configuration** and how much they do for you.

| Option | Who writes Envoy's configuration? | Best fit |
| --- | --- | --- |
| Standalone, static | Your team, as `envoy.yaml` | A few proxies with stable routes |
| Standalone, your own xDS server | Your team's configuration service | Large fleets with existing internal systems, as at Dropbox |
| Gateway API with Envoy Gateway | A controller, from `Gateway` and `HTTPRoute` objects | Traffic entering the cluster, described with standard Kubernetes objects |
| Istio mesh | `istiod`, from Istio and Kubernetes objects | Shared security and traffic rules for calls between many services |

**Use standalone Envoy for outgoing calls** when only a few services need timeouts, retries, or metrics, as in [section 2](#2-envoy-beside-an-application). You gain those controls outside the application, at the cost of a proxy to configure and upgrade in every Pod that uses it.

**Use Gateway API to describe how clients reach Checkout.** A controller configures the gateway from a `Gateway` and an `HTTPRoute` for `/checkout`. In the edge diagram, only Checkout has a public route. Checkout calls Payments by its Kubernetes Service name, bypassing the gateway. If Service discovery and Kubernetes load balancing are enough, this call needs no extra proxy.

**Use an Istio mesh when you want shared security rules on calls between services.** You can keep the gateway route above and enroll Checkout and Payments in the mesh. On their internal connection, mutual TLS (Transport Layer Security) lets each service verify the other's identity. An authorization policy at Payments can then allow only Checkout to call it. Istio injects the proxies, distributes the policy, and rotates workload certificates.

## Check your understanding

1. Your company has services in Java, Go, and Python, and wants the same retry rule everywhere. Why might a proxy be a better place for that rule than a library in each service?

   <details>
   <summary>Answer</summary>

   A proxy runs as a separate process, so one configuration works for every language, and the rule can change without rebuilding the services. A library would need three versions that behave the same way. The cost is one more program to run and an extra network hop.

   </details>

2. In the edge diagram, Checkout calls Payments and Payments becomes slow. Will the edge Envoy's timeout or metrics help? Why or why not?

   <details>
   <summary>Answer</summary>

   No. The payment call goes from Checkout straight to the Payments Service and never passes through the edge Envoy. A proxy only affects traffic that is routed through it.

   </details>

3. Checkout sends its call to `localhost:9001` and Payments takes 5 seconds. Using the sidecar setup, what does Checkout receive, and where could you confirm what happened?

   <details>
   <summary>Answer</summary>

   After 2 seconds Envoy stops waiting and returns `504 Gateway Timeout` to Checkout. Envoy's admin page shows the `cluster.payments.upstream_rq_timeout` counter increase.

   </details>

4. Why does the example retry only on `connect-failure` instead of on every server error?

   <details>
   <summary>Answer</summary>

   A connection failure means the request never reached Payments, so retrying cannot charge a customer twice. A server error may come after Payments already did the work, so retrying it could repeat the payment.

   </details>

5. The Payments cluster points to a normal Service instead of a headless one. What can Envoy no longer do, and why?

   <details>
   <summary>Answer</summary>

   A normal Service has one virtual IP, so Envoy sees a single server and Kubernetes picks the Pod for each connection. Envoy can no longer balance requests across Pods or notice that one particular Pod is failing.

   </details>

6. You change a route in the ConfigMap, and the mounted file updates. Envoy keeps using the old route. Why, and what are your two options?

   <details>
   <summary>Answer</summary>

   Static resources are read only at startup. Either restart Envoy, for example by rolling out its Deployment or with a hot restart, or move to dynamic configuration, where an xDS server such as RDS sends the new route without a restart.

   </details>

7. A team wants Payments to accept calls only from Checkout, with verified identities on both sides, across dozens of services. Which option from the comparison fits, and why not standalone Envoy?

   <details>
   <summary>Answer</summary>

   An Istio mesh. It injects the proxies, issues and rotates the certificates for mutual TLS, and distributes the authorization policy to every proxy. With standalone Envoy, your team would have to build and run all of that itself.

   </details>

# Sources

- [Envoy — What is Envoy?](https://www.envoyproxy.io/docs/envoy/latest/intro/what_is_envoy)
- [Envoy — Request flow and deployment topologies](https://www.envoyproxy.io/docs/envoy/latest/intro/life_of_a_request)
- [Envoy — Edge (front) proxy deployment](https://www.envoyproxy.io/docs/envoy/latest/intro/deployment_types/front_proxy)
- [Envoy — How applications send requests through a local proxy](https://www.envoyproxy.io/docs/envoy/latest/intro/deployment_types/service_to_service)
- [Envoy — HTTP routing and request timeouts](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_routing)
- [Envoy — Router filter: retry conditions and 504 on timeout](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/router_filter)
- [Envoy — Route timeout default of 15 seconds (`RouteAction.timeout`)](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto)
- [Envoy — Listeners, upstreams, and clusters](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/intro/terminology)
- [Envoy — Static configuration](https://www.envoyproxy.io/docs/envoy/latest/start/quick-start/configuration-static)
- [Envoy — Strict DNS and logical DNS service discovery](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/service_discovery)
- [Envoy — Cluster DNS refresh rate default (`Cluster.dns_refresh_rate`)](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/cluster/v3/cluster.proto)
- [Envoy — Admin interface: `/stats` and `/clusters`](https://www.envoyproxy.io/docs/envoy/latest/operations/admin)
- [Envoy — Cluster statistics such as `upstream_rq_timeout`](https://www.envoyproxy.io/docs/envoy/latest/configuration/upstream/cluster_manager/cluster_stats)
- [Envoy — Static reloads and dynamic xDS configuration](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/operations/dynamic_configuration)
- [Envoy — Hot restart](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/operations/hot_restart)
- [Envoy Gateway — About](https://gateway.envoyproxy.io/about)
- [Envoy Gateway — Design: control plane and xDS server](https://gateway.envoyproxy.io/_print/community/design/)
- [CNCF — CNCF hosts Envoy (origin at Lyft)](https://www.cncf.io/blog/2017/09/13/cncf-hosts-envoy/)
- [The New Stack — Lyft's Envoy provides a move from monolith to SOA](https://thenewstack.io/lyfts-envoy-provides-move-monolith-soa/)
- [Dropbox — How we migrated Dropbox from Nginx to Envoy (2020)](https://dropbox.tech/infrastructure/how-we-migrated-dropbox-from-nginx-to-envoy)
- [Kubernetes — Pods and shared networking](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes — ConfigMaps and mounted configuration files](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes — Services, headless Services, and LoadBalancer exposure](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes — Virtual IPs and Service proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Istio — Proxy configuration and control-plane responsibilities](https://istio.io/latest/docs/ops/deployment/architecture/)
- [Istio — Sidecar injection](https://istio.io/latest/docs/setup/additional-setup/sidecar-injection/)
- [Kubernetes Gateway API — Gateways, HTTPRoutes, and request flow](https://gateway-api.sigs.k8s.io/docs/concepts/api-overview/)
- [Istio — Workload identity, certificate rotation, and authorization](https://istio.io/latest/docs/concepts/security/)
