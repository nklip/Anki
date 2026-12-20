# Protocols. WebSocket
<sub>[Back to Computer Science](../Readme.md#content)</sub>

**WebSocket lets a client and a server send messages independently over one open connection.** In a chat room, your browser can send “Are you there?” while the server delivers someone else’s message. Neither side has to wait for its turn. This is called **full-duplex** communication.

Follow a live price feed and a chat room from the opening handshake to a dropped connection. If the connection breaks just after you press Send, how can you tell whether the server saved your message?

1. [When to use WebSocket](#1-when-to-use-websocket)
2. [The opening handshake](#2-the-opening-handshake)
3. [Messages and frames](#3-messages-and-frames)
4. [A browser client](#4-a-browser-client)
5. [Proxies and idle timeouts](#5-proxies-and-idle-timeouts)
6. [Five application patterns](#6-five-application-patterns)
7. [What if the reply gets lost?](#7-what-if-the-reply-gets-lost)
8. [WebSocket in real clients](#8-websocket-in-real-clients)

## 1. When to use WebSocket

Suppose you’re watching the price of a stock with the symbol `AAPL`. The server knows when the price changes. Your browser knows when you switch to a different stock. How can each tell the other?

Read each panel from top to bottom. The orange arrows carry price updates. Look for the black arrow **inside** the right-hand box. That is the browser changing the feed while updates are arriving.

![websocket-vs-http.svg](images/websocket-vs-http.svg)

| Approach | How prices reach the browser | When it fits |
| --- | --- | --- |
| [Hypertext Transfer Protocol (HTTP)](../Protocols.%20HTTP/Readme.md) polling | The browser asks on a timer. A change just after a check waits until the next one. | A delay of a few seconds or minutes is acceptable. |
| [Server-Sent Events (SSE)](../Protocols.%20SSE/Readme.md) | The server writes text events into one ongoing HTTP response of type `text/event-stream`. The browser can send commands in separate requests. | A read-only dashboard needs prompt updates. |
| WebSocket | Both sides send text or binary messages on the same channel. | The browser frequently sends commands while the server streams updates. |

HTTP/1.1 can reuse one connection for many requests, and SSE lets the server push updates. The deciding question is **how often the browser needs to send something back**. For an occasional button click, SSE and a separate HTTP request can work well.

## 2. The opening handshake

A **handshake** is the exchange that establishes how the two sides will communicate. For a chat page, the address might be `wss://chat.example.com/chat`. The `wss://` scheme protects traffic with [Transport Layer Security (TLS)](../Protocols.%20HTTPS/Readme.md) and defaults to port 443. Plain `ws://` defaults to port 80.

### The HTTP/1.1 upgrade

In the diagram, follow the browser’s key from the left panel to the calculation in the middle. The result must match the server’s `Sec-WebSocket-Accept` value on the right.

![websocket-handshake.svg](images/websocket-handshake.svg)

The browser sends a `GET` request with `Connection: Upgrade` and `Upgrade: websocket`. The field `Sec-WebSocket-Version: 13` names the WebSocket version defined in RFC 6455. The server accepts with `101 Switching Protocols` and the required headers. Once the browser validates the response, the same Transmission Control Protocol (TCP) connection carries WebSocket messages. A `200 OK` page in response to this request fails the upgrade.

The browser generates a fresh 16-byte random value and sends its Base64 text in `Sec-WebSocket-Key`. The server appends a fixed public string to **that text**, computes the SHA-1 hash and Base64-encodes the result. This ties the reply to the request. Anyone who knows the key can compute the reply, so the exchange establishes no user identity.

### What changes with HTTP/2 and HTTP/3?

These versions can carry multiple independent streams on one connection. When the server advertises support for **Extended CONNECT**, the client can open one stream with `:protocol = websocket`. A successful response such as `:status = 200` opens the tunnel. This handshake omits the HTTP/1.1 upgrade and the key/accept calculation. WebSocket uses just that stream, leaving the others available for HTTP requests.

### What the server needs to check

- **Which origin started the handshake?** A web page’s [origin](../Same-origin%20policy/Readme.md) consists of its scheme, host and port. The browser sends it in a header such as `Origin: https://example.com`. A page on another origin can try to open a socket, and the browser may attach the visitor’s cookies. This is similar to [cross-site request forgery](../Cross-Site%20Request%20Forgery/Readme.md). For a browser-only service, allow only trusted origins and reject the rest, for example with `403 Forbidden`. A non-browser client can supply its own origin.
- **Who is the user?** Validate the session or other credentials. Check that the user may join the requested room and perform each action. Recheck access when a session expires.
- **What do the messages mean?** A **subprotocol** is an agreement about the format and meaning of messages. If browser code offers names in `Sec-WebSocket-Protocol`, the server must select one of them for the browser to open the connection. In the diagram both sides agree on `chat`.

## 3. Messages and frames

A **message** is one piece of application data, such as the text `Hello` or a binary audio clip. A **frame** is a unit the protocol sends on the wire. One message can span several data frames.

Read the header strip from left to right. The **opcode** identifies the frame type, **FIN** marks the final fragment, and **MASK** tells the receiver whether to apply a masking key. The **payload** is the data the frame carries. The middle panel shows three fragments that make up one message.

![websocket-frames.svg](images/websocket-frames.svg)

### What the receiver sees

Suppose the server sends `Hello` in three pieces. Between the second and third, it sends a **Ping** to check whether the browser still responds. Each row is one incoming frame. The prefix `0x` marks a hexadecimal number.

| Frame from the server | FIN | Browser action |
| --- | --- | --- |
| Text (`0x1`) carrying `He` | 0 | Start a text message. |
| Continuation (`0x0`) carrying `ll` | 0 | Append the bytes. The partial text is now `Hell`. |
| Ping (`0x9`) | 1 | Reply with a Pong (`0xA`). Leave the unfinished text alone. |
| Continuation (`0x0`) carrying `o` | 1 | Deliver **one** `message` event containing `Hello`. |

The first data frame declares text or binary (`0x2`). Later fragments use the continuation opcode. A text **message** must be valid UTF-8, a Unicode text encoding. A single character can span two frames. A binary message can carry arbitrary bytes.

### Reading the header

The server could also send the entire word in one uncompressed frame. In hexadecimal, that frame is `81 05 48 65 6c 6c 6f`.

- `81` combines `FIN = 1` with the text opcode `0x1`. This frame starts and ends the message.
- `05` means the data is unmasked and the payload is five bytes long.
- `48 65 6c 6c 6f` encodes `Hello`.

The seven-bit length field gives the payload size directly up to 125 bytes. Values `126` and `127` put the length in the next two or eight bytes, respectively. The two sides can also negotiate extensions through `Sec-WebSocket-Extensions` during the handshake. For example, `permessage-deflate` uses the reserved bit `RSV1` on the first frame to mark a compressed message.

### Why the client masks frames

Every client frame carries a fresh, unpredictable four-byte key, even over TLS. The client combines the payload with the repeating key using [exclusive OR (XOR)](../Bitwise%20operations/Readme.md). The server reverses that operation with the key in the frame. Frames from the server are unmasked.

Masking keeps a web page from choosing the exact bytes a confused proxy might interpret as an HTTP request. **The key travels with the data.** TLS provides confidentiality and integrity.

### Closing the connection

Ping, Pong and Close (`0x8`) are **control frames**. They cannot be fragmented and carry at most 125 bytes of payload each. To close normally, one side sends Close, optionally with a status code and reason. The other sends Close back if it has not already done so. The underlying connection or stream can then end.

| Code | What it tells you |
| --- | --- |
| `1000` | The sender considers the work complete. |
| `1001` | The sender is going away, for example during a server shutdown. |
| `1006` | This endpoint received no Close frame. It reports the code locally. Neither side may transmit it. |
| `1011` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

If the server sent Close just as the network failed, the browser could still report `1006`. The code alone cannot tell you what the server did.

## 4. A browser client

This browser client uses the WebSocket application programming interface (API) to subscribe once and close after three quotes. The address is a placeholder for a service that accepts `quotes.v1` and sends prices as JavaScript Object Notation (JSON) text such as `{"AAPL":189.42}`.

```javascript
const quotes = new WebSocket("wss://prices.example.com/feed", "quotes.v1");
let received = 0;

quotes.addEventListener("open", () => {
  quotes.send(JSON.stringify({ op: "subscribe", topic: "AAPL" }));
});

quotes.addEventListener("message", (event) => {
  const quote = JSON.parse(event.data);
  console.log("AAPL", quote.AAPL);
  received += 1;
  if (received === 3) quotes.close(1000, "Sample complete");
});

quotes.addEventListener("error", () => console.warn("WebSocket error"));
quotes.addEventListener("close", (event) => {
  console.log("Closed", event.code, event.wasClean);
});
```

The constructor returns while the handshake is still in progress. It accepts the address and optional subprotocols. Browser scripts cannot use it to set arbitrary request headers such as `Authorization`. The `open` handler is the first safe place to send the subscription.

| `readyState` | What happens if you call `send()` |
| --- | --- |
| `CONNECTING` (0) | It throws `InvalidStateError`. Wait for `open`. |
| `OPEN` (1) | The browser queues the data for transmission. If it cannot buffer the data, it closes the connection. |
| `CLOSING` (2) or `CLOSED` (3) | The browser silently discards the data. |

**What does a successful send tell you?** The browser’s `bufferedAmount` counts outgoing application bytes still queued for the network. Even zero cannot tell you whether the server processed a message. If the count keeps rising, slow down the sender. In a shared editor, for example, keep only the latest unsent mouse position.

Incoming traffic is a separate problem. The browser API has no built-in **backpressure** to make a fast producer slow down when the page falls behind. A price service can batch updates or send only the latest price if the user needs just the current value.

In the `close` handler, `wasClean` tells you whether the connection closed cleanly. A failed handshake can produce `error` followed by `close` with code `1006`. The script gets no HTTP response body or status to diagnose the rejection. Check the server or proxy logs.

## 5. Proxies and idle timeouts

A chat connection that never opens and one that drops after a minute of silence point to different problems. Follow the example path from the browser to the application server. The two boxes at the bottom show where to look first.

![websocket-over-internet.svg](images/websocket-over-internet.svg)

### The connection never opens

A **forward proxy** acts for the client. The browser can ask it to open a tunnel with `CONNECT`. A **reverse proxy** sits in front of the server. If it ends TLS, it can read the request and open another connection to the application.

In HTTP/1.1, `Upgrade` and `Connection` apply to one hop. The reverse proxy must request the upgrade on its own upstream connection. For a dedicated `/chat` endpoint, this NGINX example assumes an upstream named `chat_backend`.

```nginx
location = /chat {
    proxy_pass http://chat_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

### The connection opens, then goes quiet

By default, NGINX allows **60 seconds between reads from the upstream server**. A client sending data to a silent server may still hit that limit. An Amazon Web Services (AWS) Application Load Balancer also defaults to 60 seconds, but its idle timer counts time with **no data in either direction**.

A server can send a WebSocket **Ping** periodically. An open peer answers with a **Pong**. For a 60-second read timeout, a Ping every 25 seconds is one possible starting point. Check which traffic each intermediary counts and allow time for a delayed reply. The server can also use a missed Pong deadline to detect a broken connection.

### The server restarts

A load balancer sends an established WebSocket’s traffic to the same backend. Each open connection uses server resources even while idle. If that backend stops, many clients may need to reconnect at once.

A new connection may reach another backend. [Sticky sessions](../../distributed%20systems/Sticky%20Sessions/Readme.md) route related requests to the same server. They can matter for frameworks that use several HTTP requests to set up or maintain a session. A WebSocket that is already open needs no extra routing cookie for each message.

## 6. Five application patterns

WebSocket preserves message order in each direction on a live connection. Applications decide which events to send, who should receive them and what to do after a disconnect.

### 1. Server push

The price client sends one subscription. Each orange arrow is a separate quote triggered by a price change. With the sample client above, the third quote triggers a normal close.

![pattern-server-push.svg](images/pattern-server-push.svg)

Here `subscribe`, `topic` and `AAPL` belong to the price service’s vocabulary. WebSocket carries the text. The service keeps track of which symbols each client follows.

### 2. Heartbeat, reconnect and resume

A **heartbeat** checks whether the other side still responds. The break in the vertical lines separates two connections. The second handshake opens a new channel. The message carrying `4812` tells the application what the browser already processed.

![pattern-reconnect.svg](images/pattern-reconnect.svg)

- **Detect a failure.** Browser JavaScript cannot send or observe WebSocket Ping and Pong frames directly. A server can use them to test the connection. To test whether the application itself is responding, define a heartbeat message that its code must answer.
- **Spread out retries.** After an unexpected loss, wait a random interval before reconnecting. The WebSocket specification suggests 0–5 seconds as an example. Increase the delay after repeated failures, up to a limit. This spreads out the load after a restart.
- **Recover state.** As the client applies events, save a **cursor**, the sequence number of the last event it has fully processed. On reconnect, check credentials again and restore subscriptions. If the server kept the history, it can replay `4813` and `4814`. If the history expired, fetch a **snapshot**, a fresh copy of the current state.

The browser’s SSE client, `EventSource`, normally reconnects automatically and sends `Last-Event-ID` when it has a nonempty event identifier. Even there, replay depends on what the server retained. With the browser’s `WebSocket` API the application also has to initiate the reconnect.

### 3. Fan-out across servers

**Fan-out** means delivering one event to many recipients. A and E are in the same room, but their connections end on different servers. Follow the orange path from A through instance 1 to the broker and back up through instance 3 to E.

![pattern-fanout.svg](images/pattern-fanout.svg)

A **publish/subscribe broker** forwards a published event to the servers subscribed to that room. Each server then sends it to the right local connections. E and F can share a server without sharing a room.

Socket.IO’s Redis adapter uses this approach for broadcasts. Redis Pub/Sub delivers to active subscribers and has no replay. If instance 3 loses its broker connection, E can miss a message even while its WebSocket stays open. A chat service that needs history can store the messages separately.

### 4. Request and reply

The browser asks about order `991` and then asks for a price. The server finishes the price lookup first. Match the replies by their request identifiers (`id`), following `8` back to the second request and `7` to the first.

![pattern-request-response.svg](images/pattern-request-response.svg)

The requests arrived in the order `7, 8`. The server **sent** the replies in the order `8, 7`, so that is how the browser received them. Keep pending requests by identifier and set a deadline for each. JSON-RPC 2.0 uses the same matching rule for remote procedure calls. In that protocol a request without an `id` is a notification and gets no reply.

If a lookup is independent of the live updates, it can stay on HTTP. For example, a trading page could fetch an order by number over HTTP and use the WebSocket only for the changing prices.

### 5. Agree on a subprotocol

Before defining a message format, check whether an existing subprotocol fits. The name selected during the handshake tells both ends how to interpret the first message.

| Name offered by the client | What the agreement provides |
| --- | --- |
| `mqtt` | MQTT clients subscribe to topics. Control packets travel in binary WebSocket frames. A frame can hold several packets or part of one. |
| `v12.stomp` | The Simple Text Oriented Messaging Protocol (STOMP) gives each subscription an identifier and lets both ends negotiate heartbeats. |
| `graphql-transport-ws` | GraphQL operations have identifiers so results from several active subscriptions can be interleaved. |
| `wamp.2.json` | The Web Application Messaging Protocol (WAMP) supports publish/subscribe and routed procedure calls with JSON messages. |

For a private protocol, a name like `quotes.v1` lets a client and server agree on a particular version. Define how to handle retries and missed events as part of that agreement.

## 7. What if the reply gets lost?

Suppose the browser sends `{"op":"post","postId":"m42","text":"Are you there?"}`. The send queue drains, the connection drops and no reply arrives. Two different outcomes look identical to the sender.

| What happened on the server | What a blind retry could do |
| --- | --- |
| The post never arrived. | Create the missing message. |
| The server saved the post, but its reply was lost. | Create a duplicate message. |

Give each new post a unique identifier and reuse it for retries of **that same post**. The server can save the message and its identifier together in one transaction, enforcing uniqueness for that sender. After saving, it returns an **acknowledgement**, for example `{"saved":"m42","seq":4813}`. If the same sender retries the same post, the server returns the original result.

This makes the operation **idempotent**. Repeating it has the same effect as doing it once. The two identifiers answer different questions.

- `m42` lets the server answer “Have I already saved this post from this sender?”
- `4813` tells a reader where the post belongs in the room’s history. A reader who has processed through `4812` needs this event next.

A saved post can still be unread. If the interface shows “seen”, the application needs separate evidence from the recipient.

## 8. WebSocket in real clients

The same service can use different connections for different jobs. Identify **which client** opens the socket and **what it carries**.

| Client or interface | What the WebSocket carries |
| --- | --- |
| Telegram browser clients | Telegram recommends WebSocket for its MTProto transport in browsers. Its handshake uses `Sec-WebSocket-Protocol: binary`. Here `binary` is the agreed name of a subprotocol. |
| Discord Gateway apps | The Gateway sends events. An app sends heartbeats at the interval in `Hello`. A valid session and the last event sequence let the app request a replay with `Resume`. |
| Slack apps using Socket Mode | Slack sends events to an integration over a WebSocket. The app acknowledges each event by returning its `envelope_id` and handles periodic reconnects. |
| Signal Server | Separate WebSocket paths handle authenticated connections and device provisioning. |
| Third-party WhatsApp clients | The whatsmeow and Baileys libraries both use `wss://web.whatsapp.com/ws/chat`. Their configuration alone tells us nothing about the official phone app’s transport. |

Discord’s heartbeat illustrates the difference between layers. In its JSON format, `"op": 1` is an application command carried inside a message. A WebSocket Ping has opcode `0x9` in the frame header. The browser can answer a Ping without running your message handler.

### A phone can use both WebSocket and push

An active phone app can open a WebSocket, just like a browser tab. Compare the live connection above the dashed line with the separate route a notification can take below it.

![where-websockets-run.svg](images/where-websockets-run.svg)

Apple provides `URLSessionWebSocketTask` for native apps. But iOS can suspend background work, and Android’s Doze mode can restrict network access. A chat service can ask the Apple Push Notification service (APNs) or Firebase Cloud Messaging (FCM) to notify the device. When the app becomes active, it can reconnect and fetch events after its saved cursor, even if a notification was delayed or lost.

**WebSocket carries live messages.** The application decides what counts as saved, how to recognise a retry and where to pick up after a gap.

## Check your understanding

1. A dashboard streams prices and has a refresh button. Does the button alone justify WebSocket?

   <details>
   <summary>Answer</summary>

   No. SSE can stream the prices while the button uses a separate HTTP request. WebSocket becomes useful when both sides frequently send on the live channel.

   </details>

2. HTTP/1.1 already reuses connections. What does WebSocket add?

   <details>
   <summary>Answer</summary>

   After the handshake either side can send messages independently. A new price or a change of subscription can travel over the same channel.

   </details>

3. A server returns `200 OK`. Did the WebSocket open?

   <details>
   <summary>Answer</summary>

   Check the handshake. An HTTP/1.1 upgrade requires `101` and valid headers. A successful Extended CONNECT on an HTTP/2 or HTTP/3 stream can return `200`.

   </details>

4. Why check both the origin and the session when `Sec-WebSocket-Accept` is correct?

   <details>
   <summary>Answer</summary>

   The accept value is computed from public inputs. The server checks whether it trusts the page’s origin. The session identifies the user, whose permissions still need checking.

   </details>

5. A Ping arrives between two fragments of a text character. What reaches browser JavaScript?

   <details>
   <summary>Answer</summary>

   The browser handles the Ping and reassembles the data frames. If the complete text is valid UTF-8, the page gets one message event for that message.

   </details>

6. Why does a client still mask frames over `wss://`?

   <details>
   <summary>Answer</summary>

   All client frames require masking to limit a page’s control over the bytes a proxy sees. The masking key is in the frame. TLS protects the traffic.

   </details>

7. The browser reports `1006`. Could the server have sent Close?

   <details>
   <summary>Answer</summary>

   Yes. The frame may have been lost. The browser received no Close frame and reports `1006` locally.

   </details>

8. Why can `send()` throw just after construction, then appear to succeed while the outgoing queue grows?

   <details>
   <summary>Answer</summary>

   The first call can run during `CONNECTING`. Once open, the browser queues data. A rising `bufferedAmount` means the sender is outpacing transmission.

   </details>

9. A client sends every ten seconds, yet NGINX drops the connection after a quiet minute. What would you check?

   <details>
   <summary>Answer</summary>

   Check when NGINX last read from the upstream server. Client traffic alone may leave that timer running. Server Ping frames or a suitable read timeout can help.

   </details>

10. Thousands of clients lose their connections during a restart. What should they do before requesting missed events?

    <details>
    <summary>Answer</summary>

    Spread retries out with a random initial delay and increasing backoff. Open a new connection, confirm access and resume from the last event each client applied.

    </details>

11. E’s WebSocket stayed open, but E missed a room message from A. How could this happen?

    <details>
    <summary>Answer</summary>

    The two clients may be on different servers. If E’s server was disconnected from Redis Pub/Sub, it missed the broadcast. Recovery requires another source of history.

    </details>

12. Request `8` gets a reply before request `7`. Did WebSocket reorder the replies?

    <details>
    <summary>Answer</summary>

    The server may have sent reply `8` first. Match the identifiers to the pending requests. Ordering applies separately to each direction.

    </details>

13. A browser offers only `quotes.v1`. Can the server omit the subprotocol and send JSON anyway?

    <details>
    <summary>Answer</summary>

    The browser will fail the handshake. If the client offers subprotocols, the server must select one of the offered names.

    </details>

14. A chat post may have been saved before the connection failed. Why retry with `m42` instead of a new identifier?

    <details>
    <summary>Answer</summary>

    The server can recognise the same sender’s retry and return the saved result. A new identifier would look like a new post.

    </details>

15. Why fetch chat history when a phone already receives push notifications?

    <details>
    <summary>Answer</summary>

    The operating system can suspend the app, and notifications can be delayed or missed. A saved cursor lets the app recover the messages it still needs.

    </details>

# Sources

**WebSocket and HTTP**

- [RFC 6455 — The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html)
- [RFC 8441 — WebSocket over HTTP/2](https://www.rfc-editor.org/rfc/rfc8441.html) and [RFC 9220 — WebSocket over HTTP/3](https://www.rfc-editor.org/rfc/rfc9220.html)
- [RFC 7692 — Compression extensions for WebSocket](https://www.rfc-editor.org/rfc/rfc7692.html)
- [RFC 9112 — HTTP/1.1 connection persistence](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.3) and [RFC 9110 — CONNECT tunnels](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.6)
- [RFC 6202 — HTTP polling and streaming](https://www.rfc-editor.org/rfc/rfc6202.html) and [HTML Standard — Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)

**Browser behaviour and deployment**

- [WebSockets Standard — Handshake, browser API and close events](https://websockets.spec.whatwg.org/)
- [MDN — WebSocket and backpressure](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) and [WebSocket.send()](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/send)
- [RFC 6454 — The web origin concept](https://www.rfc-editor.org/rfc/rfc6454.html) and [OWASP — WebSocket security](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html)
- [NGINX — WebSocket proxying](https://nginx.org/en/docs/http/websocket.html) and [upstream read timeout](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_read_timeout)
- [AWS Application Load Balancer — Idle timeout](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html) and [target selection](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
- [Microsoft — Hosting and scaling SignalR](https://learn.microsoft.com/en-us/aspnet/core/signalr/scale)
- [Python websockets — Keepalive](https://websockets.readthedocs.io/en/stable/topics/keepalive.html) and [handling slow clients](https://websockets.readthedocs.io/en/stable/topics/broadcast.html)

**Application protocols and delivery**

- [Socket.IO — Delivery guarantees](https://socket.io/docs/v4/delivery-guarantees/), [state recovery](https://socket.io/docs/v4/connection-state-recovery/) and [Redis adapter](https://socket.io/docs/v4/redis-adapter/)
- [Redis — Pub/Sub delivery semantics](https://redis.io/docs/latest/develop/pubsub/)
- [Amazon Builders’ Library — Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [IANA — WebSocket protocol registries](https://www.iana.org/assignments/websocket/websocket.xhtml) and [JSON-RPC 2.0](https://www.jsonrpc.org/specification)
- [MQTT 5.0, section 6 — WebSocket transport](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html) and [STOMP 1.2](https://stomp.github.io/stomp-specification-1.2.html)
- [GraphQL over WebSocket](https://github.com/enisdenjo/graphql-ws/blob/master/PROTOCOL.md) and [WAMP — WebSocket transport and message formats](https://wamp-proto.org/wamp_latest_ietf.html)

**Clients and platforms**

- [Telegram — MTProto transports](https://core.telegram.org/mtproto/transports), [Discord — Gateway](https://docs.discord.com/developers/events/gateway) and [Slack — Socket Mode](https://docs.slack.dev/apis/events-api/using-socket-mode/)
- [Signal Server — WebSocket endpoint mappings](https://github.com/signalapp/Signal-Server/blob/main/service/src/main/java/org/whispersystems/textsecuregcm/WhisperServerService.java)
- [whatsmeow — WebSocket address](https://github.com/tulir/whatsmeow/blob/main/socket/constants.go) and [Baileys — Default connection settings](https://raw.githubusercontent.com/WhiskeySockets/Baileys/master/packages/baileys/src/Defaults/index.ts)
- [Apple — WebSocket in URLSession](https://developer.apple.com/videos/play/wwdc2019/712/), [background execution](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/EnergyGuide-iOS/WorkLessInTheBackground.html) and [remote notifications](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/CreatingtheNotificationPayload.html)
- [Android — Doze, App Standby and Firebase Cloud Messaging](https://developer.android.com/training/monitoring-device-state/doze-standby)

**Related diagrams**

- [Polling and SSE](../Protocols.%20SSE/images/sse-vs-polling.svg), [chat connections](../../system%20design/12.%20Chat%20System/images/high-level-statefull-arch.svg) and [chat architecture](../../system%20design/12.%20Chat%20System/images/high-level-design.svg)
- [Message synchronisation](../../system%20design/12.%20Chat%20System/images/message-synchronization.svg), [content delivery](../../system%20design/18.%20Google%20Maps/images/cdn-vs-no-cdn.svg) and [Google Drive architecture](../../system%20design/15.%20Google%20Drive/images/high-level-design.svg)
