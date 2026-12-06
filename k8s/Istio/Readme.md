# Istio

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**Use Istio when many services need the same rules for how they call each other: who may call whom, how traffic is split between versions, and what gets measured.** Istio is a **service mesh**. It places Envoy proxies in the path of every call between your services and configures all of them from a few shared rules, so no team has to write that networking code into its own application.

This article builds on [Standalone Envoy](../Standalone%20Envoy/Readme.md), where your team runs Envoy and writes its configuration by hand. It first explains why that stops scaling and what a mesh adds. It then follows one shop, where a shopper's order goes to Checkout and Checkout calls Payments, through Istio's main jobs.

[**Prerequisites:** From one Envoy to a service mesh](#prerequisites-from-one-envoy-to-a-service-mesh)

**The five core topics:**

1. [How Istio is built: data plane and control plane](#1-how-istio-is-built-data-plane-and-control-plane)
2. [Securing calls between services](#2-securing-calls-between-services)
3. [Shifting traffic to a new version](#3-shifting-traffic-to-a-new-version)
4. [Letting outside traffic in](#4-letting-outside-traffic-in)
5. [Ambient mode: a mesh without sidecars](#5-ambient-mode-a-mesh-without-sidecars)

[**Advanced:** When you do not need Istio](#advanced-when-you-do-not-need-istio)

## Prerequisites: From one Envoy to a service mesh

In [Standalone Envoy](../Standalone%20Envoy/Readme.md#2-envoy-beside-an-application), Checkout got its own Envoy **sidecar**: an extra container in the Checkout Pod that applies a timeout and records metrics for calls to Payments. That works well for one service. The cost was also named there: you add the Envoy container and its `envoy.yaml` to every Pod that needs one, and you keep all the copies up to date.

**Why that stops scaling:** with 3 services, copying one file is fine. With 300 services owned by 30 teams, one change, such as a new timeout, means editing hundreds of files and restarting hundreds of Envoys, and some copies will drift.

A **service mesh** solves this with two parts:

- A **data plane**: proxies that sit in the path of every call between services and do the actual work.
- A **control plane**: a program that reads a few shared rules and keeps every proxy's configuration up to date.

Istio uses Envoy for its data plane, so the listeners, routes, and clusters from the Envoy article still exist. The difference is who writes them: Istio does, instead of your team.

A few more terms appear below:

- **TLS (Transport Layer Security)** encrypts a connection. In normal HTTPS, only the server proves who it is. **Mutual TLS (mTLS)** means both sides prove who they are.
- A **certificate** is a signed document that ties a name to a public key. A **certificate authority (CA)** is the party that signs certificates, so that others trust them.
- A Kubernetes **service account** is the identity a Pod runs as. Istio uses it as the name of the service in certificates and rules.
- **Layer 4 and Layer 7** describe how much of the traffic a proxy understands. At **Layer 4** it sees connections: addresses, ports, and encrypted bytes. At **Layer 7** it understands HTTP requests: methods such as `POST`, paths such as `/charge`, and headers.
- A **custom resource** is a new kind of Kubernetes object that a tool adds. Istio adds kinds such as `AuthorizationPolicy`, and you create them with `kubectl` like any other object.

## 1. How Istio is built: data plane and control plane

**The problem:** someone has to give every proxy the right configuration and change it when rules or Pods change. Istio's control plane does this, so your team writes rules, not proxy files.

The diagram shows Istio's default **sidecar mode**. Each participating Pod runs an Envoy sidecar next to the application. Follow the green arrows to Checkout, then the blue arrows through the same Checkout Envoy to Payments. The ingress gateway on the left is explained in [section 4](#4-letting-outside-traffic-in).

![istio-in-kubernetes-cluster.svg](images/istio-in-kubernetes-cluster.svg)

- **Data plane (solid arrows):** the Envoy proxies carry every request. Because each request passes through a proxy, Istio can encrypt it, apply rules, and measure it.
- **Control plane (dashed arrows):** `istiod` reads Services, endpoints, and Istio's rules from the Kubernetes API server. It turns those high-level rules into Envoy configuration and pushes it to every proxy while they run. This is the dynamic xDS configuration from [Standalone Envoy, section 4](../Standalone%20Envoy/Readme.md#4-how-configuration-changes-reach-envoy), with `istiod` as the configuration server. `istiod` is also the certificate authority for the mesh.
- **Requests never pass through `istiod`.** If `istiod` is briefly down, the proxies keep working with their last configuration. Only changes stop arriving.

### How the sidecar gets into the Pod

You do not add Envoy to your Deployment yourself. You label a namespace:

```bash
kubectl label namespace default istio-injection=enabled
```

From then on, whenever a Pod is **created** in that namespace, an Istio webhook adds the Envoy container to it. Kubernetes calls this kind of webhook a **mutating admission webhook**: it can change an object before Kubernetes stores it. Istio also sets up network rules inside the Pod that send the application's traffic through Envoy. So, unlike the Envoy article, where Checkout had to call `localhost:9001`, Checkout keeps calling Payments by its normal Service name and needs no code or configuration change.

**What you would observe:** `kubectl get pods` shows `READY 2/2` for a Pod with a sidecar, instead of `1/1`. Pods that were already running do not change. Injection only happens at creation, so you must restart them, for example by rolling out the Deployment again.

**The cost:** every sidecar uses CPU and memory. In Istio's own benchmark for version 1.24, one sidecar handling 1,000 requests per second used about 0.20 virtual CPU and 60 MB of memory. Each call also passes through two extra proxies, one at each end, which adds a little delay. And because the sidecar is added when the Pod is created, upgrading Istio's proxy means restarting your application Pods.

## 2. Securing calls between services

**The problem:** inside a Kubernetes cluster, any Pod can open a connection to Payments by default, and that traffic is usually not encrypted. A rule like "only this IP address may call Payments" does not help much, because Pods get new IP addresses every time they restart. Payments needs to know **which service** is calling, not which address.

Istio solves this in three steps.

**Step 1: every workload gets an identity.** When a Pod with a sidecar starts, Istio's agent in that Pod creates a private key and asks `istiod` to sign a certificate for the Pod's service account. Checkout running as service account `checkout` in namespace `default` gets the identity `cluster.local/ns/default/sa/checkout`. The private key never leaves the Pod, and Istio replaces the certificate regularly, so no team has to copy or renew certificates by hand.

**Step 2: proxies talk to each other with mTLS.** When the Checkout Envoy calls the Payments Envoy, both present their certificates. Each side checks that the other's certificate was signed by the mesh CA. The connection is encrypted, and the Payments Envoy now knows that the caller really is Checkout.

By default, Istio uses **`PERMISSIVE`** mode: a sidecar accepts both mTLS and plain unencrypted traffic. **Why not encrypt everything at once?** Services that have no sidecar yet cannot speak the mesh's mTLS, and they would be cut off. Permissive mode lets teams join the mesh one at a time. Once every client has a sidecar, switch the namespace to **`STRICT`**, so only mTLS connections are accepted:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default        # applies to every workload in this namespace
spec:
  mtls:
    mode: STRICT            # reject any connection that is not mTLS
```

**Step 3: an authorization policy decides who may call.** This policy lets only Checkout send `POST` requests to Payments:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-checkout
  namespace: default
spec:
  selector:
    matchLabels:
      app: payments                     # protects the Payments Pods
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/checkout"]   # the caller's mTLS identity
    to:
    - operation:
        methods: ["POST"]
```

The rule uses the identity from step 1, so it keeps working when Pods move or restart. **Watch out for one behavior:** a workload with no authorization policy allows every request. As soon as at least one `ALLOW` policy applies to it, every request that matches no `ALLOW` rule is denied.

**What you would observe:** if another service, say Reviews, calls Payments, the Payments Envoy rejects the request, and Reviews receives the response text `RBAC: access denied`. Payments' own code never sees the request.

**In production:** Auto Trader UK adopted Istio mainly to encrypt all traffic between its roughly 400 microservices, not only at the edge, as part of its privacy (GDPR) work and its move to the public cloud. The team had spent four months building this itself. With Istio, it delivered it in about a week.

## 3. Shifting traffic to a new version

**The problem:** the Payments team has built version 2. If they replace version 1 everywhere and version 2 has a bug, every shopper's payment fails. A safer plan is a **canary release**: send a small share of calls, such as 10%, to the new version, compare its errors and response times, and then either increase the share or go back.

**Why not just run 9 old Pods and 1 new Pod?** A Kubernetes Service spreads connections across all matching Pods, so the split follows the number of Pods. To send 1% you would need 99 old Pods. A mesh separates the two: the proxy picks a version for **each request** by weight, whatever the number of Pods.

Assume two Services, `payments-v1` and `payments-v2`, each selecting the Pods of one version. Istio supports the Kubernetes **Gateway API**, a standard set of routing objects. An `HTTPRoute` attached to the `payments` Service sets the split:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: payments-canary
spec:
  parentRefs:
  - group: ""
    kind: Service
    name: payments          # applies to calls made to the payments Service
    port: 8080
  rules:
  - backendRefs:
    - name: payments-v1
      port: 8080
      weight: 90            # 90 of every 100 requests
    - name: payments-v2
      port: 8080
      weight: 10            # 10 of every 100 requests
```

Checkout still calls `payments`. `istiod` turns this route into configuration for the Checkout Envoy, which then sends about 1 request in 10 to version 2. Istio also has its own older routing object, `VirtualService`, which does the same with `weight` fields. Both are in use, and Istio plans to make Gateway API the default.

**Why the metrics come for free:** every request passes through a proxy, so Istio records it without any code in the application. The metric `istio_requests_total` counts requests, and `istio_request_duration_milliseconds` records how long they take. Their labels include the calling workload (`source_workload`), the receiving version (`destination_version`), and the HTTP status (`response_code`).

**What you would observe:** on a dashboard, you compare the share of `5xx` responses for `destination_version="v2"` with `v1`. If version 2 is worse, set its weight to `0`. `istiod` pushes the new route to the running proxies, so nothing is restarted or redeployed.

The same kind of route rule can also set the timeouts and retries that you wrote into `envoy.yaml` by hand in the Envoy article. Here one rule reaches every Checkout Pod.

**In production:** Auto Trader UK's platform team gives its product teams retries, traffic splitting, and per-team dashboards from Istio. The company runs 200 to 250 deployments a day and reports finding problems in new releases faster, then rolling them back.

## 4. Letting outside traffic in

**The problem:** shoppers' browsers are outside the cluster, and the mesh's sidecars only handle calls between Pods. Like the edge Envoy in [Standalone Envoy, section 1](../Standalone%20Envoy/Readme.md#1-envoy-at-the-cluster-edge), the shop needs one public entry point. In Istio, that entry point is an **ingress gateway**: an Envoy in its own Pods at the edge of the mesh. Because `istiod` configures it like any other proxy, it can talk mTLS to Checkout's sidecar.

### Why are both called ingress?

**Ingress means incoming traffic.** A Kubernetes [`Ingress`](../Ingress/Readme.md) is an API object that declares rules for web requests entering the cluster. An **Istio ingress gateway** is the running Envoy proxy that receives and forwards those requests. When Istio acts as the Ingress controller, it reads those rules and configures the proxy. So one is a set of rules, and the other is the program that follows them.

### The request path with Gateway API

The shopper opens `https://shop.example.com/checkout`. The Domain Name System (DNS) resolves the shop's name to a public load balancer, which forwards the connection to the gateway. Only the gateway is exposed, so Checkout and Payments stay private.

Istio also accepts the Kubernetes Gateway API at the edge, instead of an `Ingress` object. The diagram shows the two objects, in gold:

- A **`Gateway`** named `shop` selects the `istio` class. Its HTTPS listener on port 443 references a Kubernetes Secret holding the site certificate and private key. Istio then creates the gateway's Deployment and Service for you.
- An **`HTTPRoute`** attaches to that `Gateway` and sends the path `/checkout` to the Checkout Service.

Envoy in the gateway decrypts the browser's HTTPS, reads the path, and forwards the request to a Checkout Pod over mTLS. The blue call from Checkout to Payments never passes through the gateway.

![istio-gateway-api.svg](images/istio-gateway-api.svg)

Notice that the same `HTTPRoute` kind appears twice in this article. In [section 3](#3-shifting-traffic-to-a-new-version) it attached to a Service and shaped calls **inside** the mesh. Here it attaches to a `Gateway` and shapes calls **entering** the mesh.

## 5. Ambient mode: a mesh without sidecars

**The problem:** sidecars have the costs listed in [section 1](#1-how-istio-is-built-data-plane-and-control-plane). Each Pod's sidecar must be sized for that Pod's busiest moment, Pods must restart to join the mesh, and they must restart again to get a new proxy. **Ambient mode** keeps the same mesh but moves the proxies out of the application Pods. It became generally available in Istio 1.24, in November 2024.

Ambient mode splits the sidecar's work into two layers:

- **`ztunnel`** is a small shared proxy that runs once on each node. It handles **Layer 4** work: mTLS, workload identity, authorization by identity, and connection metrics. Pods on that node send their traffic through it.
- A **waypoint** is an optional Envoy proxy that you deploy for a namespace or a service. It handles **Layer 7** work: HTTP routing such as the 90/10 split, authorization by method or path, retries and timeouts, and HTTP metrics.

![istio-ambient-mode.svg](images/istio-ambient-mode.svg)

Follow the blue path from Checkout to Payments:

1. **Checkout's ztunnel** picks up the call on node 1 and opens an mTLS tunnel. Checkout itself has no proxy in its Pod.
2. **The Payments waypoint** receives the call, reads the HTTP request, and applies Layer 7 rules, such as the canary split and the `POST`-only policy.
3. **Payments' ztunnel** on node 2 receives the call through a second mTLS tunnel and delivers it to the Payments Pod.

Without a waypoint, the call goes straight from ztunnel to ztunnel, shown by the grey dashed path. You still get encryption and "only Checkout may connect", but no HTTP-level rules. **Why the split matters:** you pay for a full Envoy only where you need HTTP features, instead of in every Pod.

**One rule changes in ambient mode:** a policy with HTTP rules, like the `POST`-only policy in [section 2](#2-securing-calls-between-services), must point at the waypoint or the `payments` Service with `targetRefs` instead of `selector`. ztunnel cannot read HTTP, so if it receives such a policy, it plays safe and treats it as a `DENY` policy. Payments would then reject the calls you meant to allow.

You add a namespace to the ambient mesh with a different label:

```bash
kubectl label namespace default istio.io/dataplane-mode=ambient
```

**What you would observe:** Pods keep `READY 1/1` and are not restarted. In Istio's 1.24 benchmark at 1,000 requests per second, a `ztunnel` used about 0.06 virtual CPU and 12 MB of memory, and a waypoint used about 0.25 virtual CPU and 60 MB. One ztunnel serves every Pod on its node, and one waypoint can serve many Pods.

**In production:** in the announcement for ambient's general availability, the Istio project reported that one user cut about 45% of its running containers by removing sidecars and a per-node identity agent.

## Advanced: When you do not need Istio

A mesh is one more system to install, upgrade, and understand. Before adding one, check whether a simpler tool already covers the need.

| What do you need? | What fits? |
| --- | --- |
| A stable name as Payments Pods change | A Kubernetes [**Service**](../Services/Readme.md) spreads connections across the ready Pods. |
| Only public routing for `/checkout` | An ingress gateway alone, configured with `Ingress` or Gateway API, without a mesh. |
| Limit access to the Payments port by Pod label | **NetworkPolicy**, with a network plugin that enforces it. It works by address and port, not by verified identity. |
| A timeout or retry on one or two calls | Set it in the client library, or use [standalone Envoy](../Standalone%20Envoy/Readme.md#2-envoy-beside-an-application) to enforce it outside the app. |
| Automatic mTLS and traffic metrics with per-Pod proxies | **Linkerd**, another service mesh, provides both through its own sidecars. |
| Verified identities, shared policies, and traffic shifting across many services | **Istio**, in sidecar or ambient mode. |

**HTTP/2 and HTTP/3 do not need Istio or Envoy either.** Services can use HTTP/2 over TCP, or HTTP/3 over QUIC over UDP, whenever both ends and the network support it. A gateway can accept HTTP/3 from browsers and forward over HTTP/2 to the backends. A mesh is about who may call, how calls are routed, and what is measured, not about which HTTP version is possible.

## Check your understanding

1. Your company has 300 services, each with a hand-written Envoy sidecar like the one in the Envoy article. What goes wrong when the timeout rule changes, and what does a service mesh add to fix it?

   <details>
   <summary>Answer</summary>

   Someone must edit and roll out hundreds of `envoy.yaml` copies, and some will drift. A mesh adds a control plane that turns a few shared rules into configuration for every proxy and pushes changes to them while they run.

   </details>

2. You label a namespace with `istio-injection=enabled`, but `kubectl get pods` still shows `1/1` for Checkout. Why, and what do you do?

   <details>
   <summary>Answer</summary>

   The webhook adds the sidecar only when a Pod is created. Existing Pods are unchanged. Restart them, for example by rolling out the Deployment again, and the new Pods show `2/2`.

   </details>

3. `istiod` crashes for a minute. Do calls from Checkout to Payments stop?

   <details>
   <summary>Answer</summary>

   No. Requests flow only through the Envoy proxies, which keep their last configuration. During the outage, new rule changes and new certificates are not delivered.

   </details>

4. Why does Istio's authorization policy name the caller as `cluster.local/ns/default/sa/checkout` instead of an IP address?

   <details>
   <summary>Answer</summary>

   Pods get new IP addresses when they restart, so an address does not reliably name a service. The identity comes from the service account and is proven by the certificate in the mTLS handshake, so the rule keeps working as Pods change.

   </details>

5. Payments has no authorization policy. You add one `ALLOW` policy for Checkout. A Reviews service that called Payments before now fails. What does Reviews see, and why?

   <details>
   <summary>Answer</summary>

   Reviews gets `RBAC: access denied`. A workload with no policy allows everything, but once an `ALLOW` policy applies, any request that matches no `ALLOW` rule is denied.

   </details>

6. Why does Istio start in `PERMISSIVE` mode instead of `STRICT`?

   <details>
   <summary>Answer</summary>

   Clients without a sidecar cannot speak the mesh's mTLS. In `STRICT` mode they would be cut off. `PERMISSIVE` accepts both, so teams can join one at a time, then switch to `STRICT`.

   </details>

7. You want 1% of payment calls to go to version 2. Why is a weighted `HTTPRoute` better than adjusting the number of Pods?

   <details>
   <summary>Answer</summary>

   A Service spreads connections by number of Pods, so 1% would need 99 old Pods for every new one. A route weight is applied by the proxy to each request, whatever the number of Pods, and can be changed back without redeploying anything.

   </details>

8. A Kubernetes `Ingress` and an Istio ingress gateway are both called ingress. What is the difference?

   <details>
   <summary>Answer</summary>

   An `Ingress` is an API object holding rules for incoming web requests. The Istio ingress gateway is the running Envoy proxy that receives those requests and follows the rules.

   </details>

9. In ambient mode, Payments only needs "accept connections from Checkout only, encrypted". Later it needs "allow only `POST` to `/charge`". What must you add for the second rule, and why?

   <details>
   <summary>Answer</summary>

   A waypoint proxy. `ztunnel` works at Layer 4 and sees connections and identities, not HTTP methods or paths. A waypoint is an Envoy that reads the HTTP request, so it can enforce Layer 7 rules.

   </details>

10. A team runs three services and only needs a 2-second timeout on one call. Should it install Istio?

    <details>
    <summary>Answer</summary>

    Probably not. A timeout in the client library, or a standalone Envoy sidecar, covers this need without running a control plane and upgrading a mesh. Istio pays off when many services need shared identity, policies, and traffic shifting.

    </details>

# Sources

- [Istio — Architecture: Envoy and istiod](https://istio.io/latest/docs/ops/deployment/architecture/)
- [Istio — Sidecar injection](https://istio.io/latest/docs/setup/additional-setup/sidecar-injection/)
- [Istio — CNI node agent and traffic redirection to the sidecar](https://istio.io/latest/docs/setup/additional-setup/cni/)
- [Istio — Security: identity, certificates, mTLS, and authorization](https://istio.io/latest/docs/concepts/security/)
- [Istio — PeerAuthentication reference](https://istio.io/latest/docs/reference/config/security/peer_authentication/)
- [Istio — HTTP traffic authorization and `RBAC: access denied`](https://istio.io/latest/docs/tasks/security/authorization/authz-http/)
- [Istio — Shifting traffic between versions](https://istio.io/latest/docs/tasks/traffic-management/traffic-shifting/)
- [Istio — Gateway API, mesh routes, and automatic gateway deployment](https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/)
- [Kubernetes Gateway API — Traffic splitting with weights](https://gateway-api.sigs.k8s.io/guides/traffic-splitting/)
- [Kubernetes Gateway API — Routing web requests by host and path](https://gateway-api.sigs.k8s.io/guides/user-guides/http-routing/)
- [Istio — Standard metrics and labels](https://istio.io/latest/docs/reference/config/metrics/)
- [Istio — Traffic metrics and observability](https://istio.io/latest/docs/concepts/observability/)
- [Istio — Proxy resource use and latency (Istio 1.24)](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)
- [Istio — Sidecar and ambient modes](https://istio.io/latest/docs/overview/dataplane-modes/)
- [Istio — Ambient data plane: ztunnel and waypoint traffic path](https://istio.io/latest/docs/ambient/architecture/data-plane/)
- [Istio — Adding workloads to the ambient mesh](https://istio.io/latest/docs/ambient/usage/add-workloads/)
- [Istio — Layer 7 features and policy attachment in ambient mode](https://istio.io/latest/docs/ambient/usage/l7-features/)
- [Istio — Configuring waypoint proxies](https://istio.io/latest/docs/ambient/usage/waypoint/)
- [Istio — Ambient mode reaches general availability in 1.24 (2024)](https://istio.io/latest/blog/2024/ambient-reaches-ga/)
- [Istio — Auto Trader UK case study](https://istio.io/latest/about/case-studies/autotrader/)
- [Kubernetes — Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes — Ingress resources and controllers](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Istio — Configuring a gateway with Kubernetes Ingress](https://istio.io/latest/docs/tasks/traffic-management/ingress/kubernetes-ingress/)
- [Istio — Terminating HTTPS with a certificate from a Kubernetes Secret](https://istio.io/latest/docs/tasks/traffic-management/ingress/secure-ingress/)
- [Istio — Public gateway addresses, DNS, and browser requests](https://istio.io/latest/docs/tasks/traffic-management/ingress/ingress-control/)
- [Kubernetes — Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Envoy — xDS protocol: last known configuration persists while the server is unreachable](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)
- [Istio — Traffic management: routing rules, timeouts, and retries](https://istio.io/latest/docs/concepts/traffic-management/)
- [Envoy — Request routing and timeouts](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_routing)
- [Linkerd — Sidecar architecture, mTLS, and metrics](https://linkerd.io/docs/reference/architecture/)
- [RFC 9113 — HTTP/2 over TCP](https://www.rfc-editor.org/rfc/rfc9113.html#section-2)
- [RFC 9114 — Establishing an HTTP/3 connection](https://www.rfc-editor.org/rfc/rfc9114.html#section-3)
- [Google Cloud — HTTP versions on client and backend connections](https://docs.cloud.google.com/load-balancing/docs/https)
