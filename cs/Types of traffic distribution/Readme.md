# Types of traffic distribution

<sub>[Back to Computer Science](../Readme.md#content)</sub>

A **forward proxy** sends requests for clients such as browsers. A **reverse proxy** accepts requests for a site. A **load balancer** picks a server. An **application programming interface (API) gateway** applies rules and routes calls to services.

Compare the shaded networks in the first two rows. Then follow the numbered requests and the paths to the shop’s different services.

![traffic-distribution.svg](images/traffic-distribution.svg)

1. [Forward proxy](#1-forward-proxy)
2. [Reverse proxy](#2-reverse-proxy)
3. [Load balancer](#3-load-balancer)
4. [API gateway](#4-api-gateway)

## 1. Forward proxy

Three employees share a forward proxy at work. Each browser names a destination. The proxy checks the company’s access rules before connecting.

To reach the shop, a browser sends `CONNECT shop.example:443`. This asks the proxy to open a **tunnel**, a connection that relays data in both directions. Compare what happens when a second employee tries to reach a games site.

![forward-proxy.svg](images/forward-proxy.svg)

The proxy sees the host (`shop.example`) and port (`443`). Once the tunnel opens, the browser and shop encrypt their conversation end to end. The path `/orders/42` stays hidden from the proxy.

## 2. Reverse proxy

The shop puts its proxy at `shop.example`. Browsers and mobile apps use that public address without special proxy settings. Here the encrypted connection ends at the shop’s proxy, so it can read the path and decide where to send the request.

Follow the order lookup from top to bottom. The shop’s rule sends paths starting with `/orders/` to the Orders service. The proxy changes `/orders/42` to `/42` for the internal request, then passes the reply back to the browser.

![reverse-proxy.svg](images/reverse-proxy.svg)

Even with one server behind the proxy, the shop gains flexibility. If Orders moves, the shop updates the proxy’s routing rule and customers keep their bookmarks.

## 3. Load balancer

**Routing** sends `/orders/42` to the Orders service. **Load balancing** picks which copy handles it. Orders A and B can both look up order 42. Follow six requests under two different rules, then see what happens when B stops responding.

![load-balancer.svg](images/load-balancer.svg)

**Round robin** gives each server a turn. **Weighted round robin** gives more turns to a server with a higher weight. If A can handle twice as much work, weights of 2 and 1 give A about twice as many requests over time.

A **health check** tests whether a server can respond. If B fails the check, the balancer can send all new requests to A. The service can still overload if A can’t handle that much traffic.

## 4. API gateway

The shop’s API gateway acts as a reverse proxy for **microservices**, small services with separate jobs. It routes `/products/7` to Catalog and `/cart` to Cart. It can also check credentials and limit calls per minute. If an app exceeds its limit, the gateway can reply `429 Too Many Requests` before contacting any service.

The gateway can also combine replies. For the account screen, the app makes one call to `/summary`. The gateway asks Orders for the latest order and Cart for the item count.

![api-gateway.svg](images/api-gateway.svg)

This is **aggregation**. The app gets both results in one reply. If Cart is slow, the shop can choose to show the order status alone or wait for the full summary.

## Check your understanding

1. Can the company proxy block just `/orders/42` in this tunnel?

   <details>
   <summary>Answer</summary>

   No. The proxy sees the destination, but the path is encrypted.

   </details>

2. Orders moves. Why does the old bookmark still work?

   <details>
   <summary>Answer</summary>

   The shop updates the proxy’s destination and keeps the public address.

   </details>

3. With weights of 2 and 1, what share goes to B if A fails its health check?

   <details>
   <summary>Answer</summary>

   All of it once A is out of rotation. Only B remains available.

   </details>

4. Why call both Orders and Cart, but only one Orders server?

   <details>
   <summary>Answer</summary>

   The two services supply different facts. Either Orders copy can supply the same order.

   </details>

# Sources

- [Apache HTTP Server — Forward and reverse proxies](https://httpd.apache.org/docs/2.4/mod/mod_proxy.html#forwardreverse)
- [RFC 9110 — Tunnels and the CONNECT method](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.6)
- [NGINX — Reverse proxy routing](https://docs.f5.com/nginx/admin-guide/web-server/reverse-proxy/) and [load balancing, weights and health checks](https://nginx.org/en/docs/http/load_balancing.html)
- [AWS Elastic Load Balancing — Decrypting incoming requests](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html) and [health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Google Site Reliability Engineering — Handling overload](https://sre.google/sre-book/handling-overload/)
- [Azure Architecture Center — API gateways](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway), [gateway routing](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-routing) and [gateway aggregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation)
- [Azure API Management — Rate limits and 429 responses](https://learn.microsoft.com/en-us/azure/api-management/rate-limit-by-key-policy)
