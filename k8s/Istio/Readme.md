# Istio

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**Use Istio when many services need the same rules for how they call each other: who may call whom, how traffic is split between versions, and what gets measured.** Istio is a **service mesh**. It ships its own build of the Envoy proxy, places proxies in the path of calls between your services, and configures all of them from a few shared rules.

It builds on [Standalone Envoy](../Standalone%20Envoy/Readme.md) and follows Checkout calling Payments through Istio's jobs and modes.

[**Prerequisites:** From one Envoy to a service mesh](#prerequisites-from-one-envoy-to-a-service-mesh)

**The six core topics:**

1. [How Istio is built: data plane and control plane](#1-how-istio-is-built-data-plane-and-control-plane)
2. [Securing calls between services](#2-securing-calls-between-services)
3. [Shifting traffic to a new version](#3-shifting-traffic-to-a-new-version)
4. [Letting outside traffic in](#4-letting-outside-traffic-in)
5. [Ambient mode: a mesh without sidecars](#5-ambient-mode-a-mesh-without-sidecars)
6. [Where Envoy runs in Istio](#6-where-envoy-runs-in-istio)

[**Advanced:** When you do not need Istio](#advanced-when-you-do-not-need-istio)

## Prerequisites: From one Envoy to a service mesh

In [Standalone Envoy](../Standalone%20Envoy/Readme.md#2-envoy-beside-an-application), Checkout got an Envoy **sidecar** with a hand-written `envoy.yaml`. With 300 services, one new timeout means editing hundreds of files, and copies drift.

A **service mesh** splits the job: the **data plane** is the proxies that carry calls, and the **control plane** turns a few shared rules into every proxy's configuration. Envoy's listeners, routes, and clusters still exist, but Istio writes them.

Terms: in **mutual TLS (mTLS)** both ends prove who they are with certificates. A **service account** is a Pod's Kubernetes identity. **Layer 4** means connections and bytes; **Layer 7** means HTTP methods, paths, and headers.

## 1. How Istio is built: data plane and control plane

In the default **sidecar mode**, every mesh Pod runs an Envoy beside the app. Green arrows go to Checkout, blue ones to Payments.

![istio-in-kubernetes-cluster.svg](images/istio-in-kubernetes-cluster.svg)

- **Data plane (solid arrows):** the Envoys carry every request.
- **Control plane (dashed arrows):** `istiod` turns Services and Istio rules into Envoy configuration, pushes it over xDS, and issues certificates.
- **Requests never pass through `istiod`.** If it is briefly down, proxies keep their last configuration.

Label a namespace `istio-injection=enabled`, and a webhook adds Envoy to every Pod **created** there (`READY 2/2`); running Pods need a restart. Checkout keeps calling `payments` by name. **The cost:** in Istio's 1.24 benchmark, a sidecar at 1,000 requests per second used about 0.20 vCPU and 60 MB.

## 2. Securing calls between services

**The problem:** any Pod can call Payments, usually unencrypted, and IP rules break as Pods change IPs. Payments needs to know **which service** is calling.

1. **Identity:** each Pod gets a certificate from `istiod` for its service account, such as `cluster.local/ns/default/sa/checkout`, rotated automatically.
2. **mTLS:** the Checkout and Payments proxies verify each other's certificates. Istio starts in `PERMISSIVE` mode, also accepting plain traffic so services can join one at a time. A `PeerAuthentication` with mode `STRICT` then rejects anything else.
3. **Authorization:** a policy names the allowed callers.

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-checkout
spec:
  selector:
    matchLabels: { app: payments }
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/checkout"]
    to:
    - operation: { methods: ["POST"] }
```

With no policy, everything is allowed. Once an `ALLOW` policy applies, any other caller gets `RBAC: access denied`.

**In production:** Auto Trader UK encrypted traffic between about 400 microservices with Istio in about a week.

## 3. Shifting traffic to a new version

**The problem:** a **canary release** sends a small share of calls, say 10%, to Payments v2 first. Plain Services split by Pod count, so 1% would need 99 old Pods. A mesh proxy picks a version **per request** by weight:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: payments-canary
spec:
  parentRefs:
  - { group: "", kind: Service, name: payments, port: 8080 }
  rules:
  - backendRefs:
    - { name: payments-v1, port: 8080, weight: 90 }
    - { name: payments-v2, port: 8080, weight: 10 }
```

The metric `istio_requests_total`, labeled by `destination_version` and `response_code`, compares v2's errors with v1's. If v2 is worse, set its weight to `0`, with no restarts.

## 4. Letting outside traffic in

Browsers are outside the mesh, so Istio adds an **ingress gateway**: Envoy in its own Pods, like the [edge Envoy](../Standalone%20Envoy/Readme.md#1-envoy-at-the-cluster-edge) but configured by `istiod`. You write a Gateway API `Gateway` and an `HTTPRoute` for `/checkout`; Istio deploys the gateway, which forwards to Checkout over mTLS.

## 5. Ambient mode: a mesh without sidecars

**The problem:** sidecars cost memory in every Pod, and Pods restart to join or upgrade. **Ambient mode**, generally available since Istio 1.24 (November 2024), moves the proxies out of the Pods:

- **ztunnel** is a small proxy written in Rust that runs once per node. It does **Layer 4** work: mTLS, identity, and authorization by identity.
- A **waypoint** is an optional Envoy that you deploy for a namespace or service. It does **Layer 7** work: HTTP routing, retries, and authorization by method or path.

![istio-ambient-mode.svg](images/istio-ambient-mode.svg)

Checkout's ztunnel tunnels the call to the Payments waypoint, which applies HTTP rules and passes it to Payments' ztunnel. Without a waypoint, the call goes ztunnel to ztunnel: encrypted, but with no HTTP rules. Joining needs only the namespace label `istio.io/dataplane-mode=ambient`, with no restart.

**Watch out:** target HTTP policies at the waypoint with `targetRefs`. ztunnel cannot read HTTP, so it treats them as `DENY`.

## 6. Where Envoy runs in Istio

**Istio includes Envoy.** You never install Envoy separately: Istio ships an extended Envoy build, and `istiod` configures every copy. How many copies run depends on the mode.

![where-envoy-runs-in-istio.svg](images/where-envoy-runs-in-istio.svg)

- **Sidecar mode:** Envoy in every Pod, plus the gateways. Istio cannot work without it.
- **Ambient mode:** ztunnel is not Envoy. Envoy appears only in waypoints and ingress gateways. With mTLS and identity rules alone, no Envoy carries calls between services.
- **Proxyless gRPC (experimental):** gRPC apps fetch xDS configuration from `istiod` themselves. A small agent handles certificates outside the request path. Only part of Istio's features work.

**Can Istio run without Envoy?** Partly: ambient mode without waypoints carries calls with no Envoy, but HTTP features bring it back. Experimental agentgateway can replace Envoy in waypoints and gateways.

## Advanced: When you do not need Istio

A mesh is one more system to upgrade and debug. For a fuller guide, see [Standalone Envoy: when you need Envoy, Istio, or neither](../Standalone%20Envoy/Readme.md#advanced-when-you-need-envoy-istio-or-neither).

| What do you need? | What fits? |
| --- | --- |
| Public routing for `/checkout` | An ingress gateway alone, no mesh |
| Timeouts and retries on a few calls | Resilience4j in the app, or [standalone Envoy](../Standalone%20Envoy/Readme.md#2-envoy-beside-an-application) |
| Verified identities, shared policies, and canaries across many services | Istio |

## Check your understanding

1. You have 300 services with hand-written Envoy sidecars. What breaks when a timeout changes, and what does a mesh add?

   <details>
   <summary>Answer</summary>

   Hundreds of copies change and drift. A control plane pushes shared rules to all proxies.

   </details>

2. You label a namespace for injection, but Checkout still shows `1/1`. Why? And does a brief `istiod` outage stop calls?

   <details>
   <summary>Answer</summary>

   Injection happens only at Pod creation, so restart it. No: requests flow through proxies; only updates stop.

   </details>

3. Why does the authorization policy name `cluster.local/ns/default/sa/checkout` instead of an IP?

   <details>
   <summary>Answer</summary>

   Pod IPs change on restart. The service account identity is proven by the mTLS certificate, so it keeps working.

   </details>

4. Why is a weighted `HTTPRoute` better than Pod counts for a 1% canary?

   <details>
   <summary>Answer</summary>

   The proxy applies weights per request whatever the Pod count, and you can change them without redeploying.

   </details>

5. In ambient mode, Payments needs "Checkout only" and later "only `POST`". What does the second rule need?

   <details>
   <summary>Answer</summary>

   A waypoint. ztunnel works at Layer 4 and cannot read HTTP methods, while the waypoint is an Envoy that can.

   </details>

6. Shoppers reach Checkout through Istio. What runs at the edge, and who configures it?

   <details>
   <summary>Answer</summary>

   An ingress gateway, which is Envoy in its own Pods, configured by `istiod` from a `Gateway` and an `HTTPRoute`.

   </details>

7. Does Istio include Envoy, and can it run without it?

   <details>
   <summary>Answer</summary>

   Yes, it ships and configures its own Envoy. Sidecar mode needs Envoy in every Pod. Ambient mode without waypoints carries traffic through ztunnel only, and proxyless gRPC skips the proxy for limited features.

   </details>

8. Three services in one language need a timeout on one call. Do they need Istio?

   <details>
   <summary>Answer</summary>

   Probably not. Resilience4j or a standalone Envoy covers it without a control plane to run.

   </details>

# Sources

- [Istio — Architecture: extended Envoy proxy and istiod](https://istio.io/latest/docs/ops/deployment/architecture/)
- [Istio — Sidecar injection](https://istio.io/latest/docs/setup/additional-setup/sidecar-injection/)
- [Istio — Security: identity, certificates, mTLS, and authorization](https://istio.io/latest/docs/concepts/security/)
- [Istio — PeerAuthentication reference](https://istio.io/latest/docs/reference/config/security/peer_authentication/)
- [Istio — HTTP traffic authorization and `RBAC: access denied`](https://istio.io/latest/docs/tasks/security/authorization/authz-http/)
- [Istio — Shifting traffic between versions](https://istio.io/latest/docs/tasks/traffic-management/traffic-shifting/)
- [Istio — Gateway API, mesh routes, and automatic gateway deployment](https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/)
- [Istio — Standard metrics and labels](https://istio.io/latest/docs/reference/config/metrics/)
- [Istio — Proxy resource use and latency (Istio 1.24)](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)
- [Istio — Sidecar and ambient modes](https://istio.io/latest/docs/overview/dataplane-modes/)
- [Istio — Ambient mode overview: ztunnel in Rust, waypoint as Envoy](https://istio.io/latest/docs/ambient/overview/)
- [Istio — Ambient data plane: ztunnel and waypoint traffic path](https://istio.io/latest/docs/ambient/architecture/data-plane/)
- [Istio — Layer 7 features and policy attachment in ambient mode](https://istio.io/latest/docs/ambient/usage/l7-features/)
- [Istio — Ambient mode reaches general availability in 1.24 (2024)](https://istio.io/latest/blog/2024/ambient-reaches-ga/)
- [Istio — gRPC proxyless service mesh (experimental)](https://istio.io/latest/blog/2021/proxyless-grpc/)
- [Istio — Use agentgateway (experimental)](https://istio.io/latest/docs/ambient/usage/agentgateway/)
- [Istio — Auto Trader UK case study](https://istio.io/latest/about/case-studies/autotrader/)
- [Kubernetes — Services](https://kubernetes.io/docs/concepts/services-networking/service/)
