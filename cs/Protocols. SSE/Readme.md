# Protocols. SSE

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Server-Sent Events (SSE) let a server send many text updates in one [Hypertext Transfer Protocol (HTTP)](../Protocols.%20HTTP/Readme.md) response.** A browser’s `EventSource` sends a `GET`. The server replies with `200 OK` and `Content-Type: text/event-stream`, then writes updates as they happen.

Follow a price feed through a disconnect. Then compare how four services use SSE and what each client needs after a gap.

1. [When to use SSE](#1-when-to-use-sse)
2. [How text becomes an event](#2-how-text-becomes-an-event)
3. [Listening for updates](#3-listening-for-updates)
4. [When the browser retries or stops](#4-when-the-browser-retries-or-stops)
5. [Pattern. Resumable change feeds at Wikimedia](#5-pattern-resumable-change-feeds-at-wikimedia)
6. [Pattern. Keeping a scoreboard in sync with Firebase](#6-pattern-keeping-a-scoreboard-in-sync-with-firebase)
7. [Pattern. Streaming a reply from Claude](#7-pattern-streaming-a-reply-from-claude)
8. [Pattern. Timeline fan-out at Mastodon](#8-pattern-timeline-fan-out-at-mastodon)

## 1. When to use SSE

A page that checks prices every ten seconds can lag by almost ten seconds or miss a brief dip entirely.

Read downward. On the left, count three requests. In the middle, four orange arrows share one response. On the right, the browser can send messages back.

![sse-vs-polling.svg](images/sse-vs-polling.svg)

| Approach | How the next update arrives | A good fit |
| --- | --- | --- |
| Polling | The browser asks again on a timer. | A summary that can be a minute old. |
| Long polling | The server replies when it has news or times out. The browser asks again. | A service that can wait but cannot stream. |
| SSE | The server adds text to the open response. | Live prices, build logs or a progress bar. |
| [WebSocket](../Protocols.%20WebSocket/Readme.md) | Either side can send text or binary messages on the same channel. | A game where both players send frequent moves. |

HTTP/1.1 can reuse a **connection** for many polling **requests**. SSE keeps one response open per subscriber.

### A live feed

Follow the three prices the server sends after one `GET /prices`.

![pattern-live-feed.svg](images/pattern-live-feed.svg)

SSE is one-way. The page can still set a price alert with a separate `POST` while prices arrive.

## 2. How text becomes an event

The **event stream** is the response body. Each **event** is one update. The browser reads text line by line using UTF-8, a Unicode encoding. A **field** such as `data: hello` has a name and a value.

Each price update ends with a blank line.

```text
data: {"AAPL": 189.42}

data: {"AAPL": 189.61}

```

**A blank line ends a block. If the block contains a `data` field, the browser queues one event.** In `data: hello\n\n`, the first newline ends the field and the second supplies the blank line. A network read can contain half an event or several. The browser discards an unfinished block at the end of the response.

Follow the sensor’s orange blank lines to see why six blocks produce three events. Both `data` lines in the alert belong to one event.

![sse-wire-format.svg](images/sse-wire-format.svg)

### The four fields

| Field | Effect | How long it lasts |
| --- | --- | --- |
| `data: hello` | Adds text. Multiple values join with a newline. | This block. |
| `event: alert` | Names the event. A missing or empty name defaults to `message`. | This block. |
| `id: 42` | Sets a string identifier (ID) at the blank line. | Later events inherit it until it changes. |
| `retry: 5000` | Sets the retry delay in milliseconds. Digits `0`–`9` only. | Until the next valid `retry`. |

A line starting with `:` is a **comment**. The browser ignores it.

### Predict the result

The browser splits a field at its first colon and removes at most one space after it. Field names are case-sensitive and unknown names are ignored. A line without a colon has an empty value. Here `\n` means a line feed. A carriage return (`\r`) or the pair `\r\n` can also end a line.

| Stream text | What reaches the page |
| --- | --- |
| `data:  a:b\n\n` (two spaces after `data:`) | One `message` with `" a:b"` (one leading space). |
| `data: A\ndata: B\n\n` | One `message` with `"A\nB"`. |
| `data:\n\n` | One `message` with the empty string. |
| `id: 42\n\n` | No event. The remembered ID becomes `"42"`. |
| `Data: A\n\n` | No event. The capital `D` makes the field unknown. |
| `data: A\n` followed by end of response | No event. The blank line is missing. |

## 3. Listening for updates

`new EventSource("/prices")` starts a `GET` and reads the stream. A **listener** runs when its event type arrives.

Follow each row to its listener on the right. Only the third event goes to `onmessage`.

![pattern-named-events.svg](images/pattern-named-events.svg)

```javascript
const es = new EventSource("/prices");
es.addEventListener("price", e => console.log(JSON.parse(e.data).AAPL));
es.addEventListener("alert", e => console.log("Alert", e.data));
es.onmessage = e => console.log(e.data);
```

Each `MessageEvent` has a `type` (event name), `lastEventId` (remembered ID) and `data` (a string). The price listener parses JavaScript Object Notation (JSON). Plain text works too.

`onmessage` handles only the default type and explicit `event: message`.

### Private streams

A stream on the page’s [origin](../Same-origin%20policy/Readme.md) (scheme, host and port) can use its session cookies. Other origins require **Cross-Origin Resource Sharing (CORS)**.

For cross-origin cookies, pass `{ withCredentials: true }` as the second constructor argument. Cookie rules still apply. For a page on `https://app.example.com`, the stream server must allow that origin and credentials.

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

Check access on every request, including retries. Keep secrets out of addresses that servers may log. Native `EventSource` cannot set custom headers or send a body. For those, use a library or `fetch()` with your own parsing and retries.

### Sharing a stream across tabs

Browsers often allow about six HTTP/1.1 connections per domain across tabs. Each open stream occupies one. Combine related updates with named events or let a `SharedWorker` share a stream across same-origin tabs. HTTP/2 can carry many streams per connection, up to the server’s advertised limit.

## 4. When the browser retries or stops

Follow `readyState` down the right. When the stream breaks after the sensor alert, the same `EventSource` sends a new `GET`. The bottom row shows three ways to stop.

![sse-lifecycle.svg](images/sse-lifecycle.svg)

| `readyState` | What it means |
| --- | --- |
| `CONNECTING` (0) | Opening the stream or trying again. |
| `OPEN` (1) | Ready to deliver events, even if the stream is quiet. |
| `CLOSED` (2) | Stopped, with no further attempts. |

After redirects, the browser expects `200` and `text/event-stream`. Each successful attempt sets `OPEN` and fires `open`.

### One error event, two outcomes

When a valid response ends or a recoverable network failure occurs, the browser sets `CONNECTING` and fires `error`. It can wait longer than the retry delay, especially while offline.

A final `404`, `502` or even `200 OK` with `Content-Type: application/json` causes `CLOSED` and `error`. The event exposes no HTTP status. Check `readyState` in the handler. Calling `close()` on every error cancels recovery.

### How a finite job ends

A build server can send `event: done\ndata: success\n\n`. Without `data`, the `done` listener never runs. The listener displays the result and calls `es.close()` to stop the stream without an error.

A server can also answer a new `GET` with `204 No Content` to stop retries. This produces `CLOSED` and `error`. A response that began with `200` cannot switch to `204` halfway through.

### Keeping a quiet stream open

A proxy between the browser and the application may close a quiet stream. NGINX’s `proxy_read_timeout` defaults to 60 seconds between reads from the application. An Amazon Web Services (AWS) Application Load Balancer also defaults to 60 seconds of inactivity.

A **heartbeat** sends a few bytes during a lull. Follow the comments at 15, 30 and 45 seconds. Only when the server restarts at 52 seconds does `retry: 5000` come into play.

![pattern-heartbeat.svg](images/pattern-heartbeat.svg)

Send and flush `: keep-alive\n\n` well before the shortest idle timeout. A comment held in a proxy’s buffer cannot keep the next connection alive.

## 5. Pattern. Resumable change feeds at Wikimedia

**Use a change feed when every edit matters.** An editor adds a paragraph to Wikipedia. A second editor removes it a minute later. A bot counting edits should count two, even though the article looks unchanged.

Wikimedia’s **EventStreams** sends changes from its wikis over SSE at `https://stream.wikimedia.org/v2/stream/recentchange`. Bot authors can subscribe through Pywikibot, filter for edits on their wiki and skip test records where `meta.domain` is `canary`.

### Resuming from an ID

A **cursor** marks a position in the feed. Wikimedia can encode positions in several parts of its event log in a single `id`. A client returns that string unchanged in the `Last-Event-ID` header to request missed changes. If history expires, a bot needs another source to fill the gap.

The price feed uses simpler IDs. Follow `id: 42` from the response to the next request.

![pattern-resume.svg](images/pattern-resume.svg)

An `EventSource` remembers one ID across all event types. Here it sends `Last-Event-ID: 42` on reconnect. The server can **replay** saved updates 43 and 44. A **snapshot** of the latest price at 44 would hide the dip below 189 at 43.

An empty `id:` followed by a blank line clears the cursor. A new `EventSource` also starts empty. To resume across a reload, a price app could save its position and open `/prices?after=42`. Its server should prefer a newer `Last-Event-ID` on retries.

**The browser can remember an ID before the listener finishes saving the result.** An edit counter should save its position with its count and resume from that position after a failure. Check each edit’s revision ID to avoid counting a replay twice.

<details>
<summary>Try replay with a local price feed</summary>

The server ends its first response after 42. Save this page as `index.html`. It prints each update and closes the stream on `done`.

```html
<!doctype html>
<meta charset="utf-8">
<title>Price feed</title>
<pre id="feed"></pre>
<script>
  const show = line => document.querySelector("#feed").append(line + "\n");
  const es = new EventSource("/prices");
  es.onopen = () => show("open");
  es.onerror = () => show(es.readyState === EventSource.CONNECTING
    ? "retrying" : "closed");

  function quote(e) {
    show(e.lastEventId + " " + e.type + " " + JSON.parse(e.data).AAPL);
  }
  es.addEventListener("price", quote);
  es.addEventListener("alert", quote);
  es.addEventListener("done", () => {
    show("done");
    es.close();
  });
</script>
```

Save this Node.js server as `server.mjs` beside the page. It logs the incoming ID and sends only later updates.

```javascript
import { createServer } from "node:http";
import { readFileSync } from "node:fs";

const page = readFileSync("index.html");
const updates = [
  [41, "price", 189.42],
  [42, "price", 189.61],
  [43, "alert", 188.97],
  [44, "price", 189.50]
];

createServer((req, res) => {
  if (req.url === "/") {
    res.writeHead(200, { "Content-Type": "text/html" });
    return res.end(page);
  }
  if (req.url !== "/prices") return res.writeHead(404).end();

  const last = req.headers["last-event-id"];
  console.log("Last-Event-ID", last ?? "(absent)");
  const after = Number(last ?? 0);
  res.writeHead(200, { "Content-Type": "text/event-stream" });
  res.write("retry: 1000\n\n");

  for (const [id, type, price] of updates) {
    if (id <= after) continue;
    const data = JSON.stringify({ AAPL: price });
    res.write(`id: ${id}\nevent: ${type}\ndata: ${data}\n\n`);
    if (id === 42) return res.end();
  }
  res.end("event: done\ndata: ok\n\n");
}).listen(8080, "127.0.0.1");
```

Run `node server.mjs` in that directory and open `http://127.0.0.1:8080/`. The terminal should show `(absent)` and then `42`. The page shows the result of both requests.

```text
open
41 price 189.42
42 price 189.61
retrying
open
43 alert 188.97
44 price 189.5
done
```

What if the server ignored the cursor? Without `if (id <= after) continue;`, every request would repeat 41 and 42. The browser would keep reconnecting and never reach 43.

</details>

## 6. Pattern. Keeping a scoreboard in sync with Firebase

**Keep a local copy in sync when the latest value is enough.** After a disconnect, a scoreboard can recover by fetching the current score. A play-by-play report needs the missing plays too.

Firebase Realtime Database lets apps subscribe to a database location over HTTP. Suppose a sports app sends `GET /games/7.json` with `Accept: text/event-stream` and receives these events.

```text
event: put
data: {"path":"/","data":{"home":1,"away":1}}

event: patch
data: {"path":"/","data":{"home":2}}

```

The path `/` means the root of the subscription, here game 7. **`put` replaces** the data at that path. **`patch` updates** the listed children and leaves the others alone. The score goes from 1–1 to 2–1. If the second event were `put`, the away score would disappear.

Firebase also sends `event: keep-alive` with `data: null`. Unlike an SSE comment, this reaches a listener. It leaves the score unchanged.

## 7. Pattern. Streaming a reply from Claude

**Stream a single result when the reader can use the first part before the rest is ready.** A chat app can display Claude’s opening sentence while the model generates the next one.

The app’s server sends Anthropic a `POST /v1/messages` request with `"stream": true` in the JSON body. The response uses SSE. Since `EventSource` only sends `GET`, the app can use Anthropic’s client library instead.

`message_start` opens the reply. Each **delta** is a change to one content block. Here are two text fragments from block 0.

```text
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Good"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":" morning"}}

```

For each `text_delta`, append `delta.text` to the block identified by `index`. Preserving the space gives `"Good morning"`.

Wait for `message_stop` before marking the answer complete. Even after HTTP `200`, Anthropic can report a failure inside the stream with `event: error`. If the connection breaks mid-answer, mark the reply incomplete. Repeating the prompt can generate different text.

### Why the whole answer might appear at once

Suppose your backend forwards each piece to the browser. Trace the response from right to left. Any intermediary can **buffer** bytes, holding them until more arrive.

![sse-over-internet.svg](images/sse-over-internet.svg)

Compare direct and public requests with `curl --no-buffer`. If only the public stream arrives in bursts, check the proxy. Flush each event through any compression layer. NGINX buffers by default. Set `proxy_buffering off;` on the stream route or send `X-Accel-Buffering: no` if NGINX honors it.

## 8. Pattern. Timeline fan-out at Mastodon

**Use fan-out when one post belongs on many readers’ timelines.** Suppose Bea and Dev follow the same author on the same Mastodon site. Their apps already have separate, authenticated `GET /api/v1/streaming/user` streams open. How does a new post reach both timelines?

Follow the author’s `POST /api/v1/statuses` down to the broker. Only the last two arrows are SSE responses.

![pattern-fanout.svg](images/pattern-fanout.svg)

Mastodon decides whose home timelines should include the post. Background workers publish updates to those timelines’ channels through Redis Pub/Sub. Redis acts as a **broker**, forwarding each update to the streaming servers subscribed to that channel. Each server writes `event: update` and the post to its reader’s open response.

Mastodon clients insert a post on `update`, replace it on `status.update` and remove it by ID on `delete`. The same stream carries `notification` events. Clients can also choose WebSocket.

Redis Pub/Sub cannot replay updates a server missed while disconnected. Refresh the timeline after a gap. Limit the data queued for a slow reader so one stalled connection cannot exhaust the server’s memory.

## Check your understanding

1. A trader watches prices and changes an alert once a day. Is SSE enough?

   <details>
   <summary>Answer</summary>

   Yes. Use SSE for prices and a separate `POST` to change the alert.

   </details>

2. What reaches the page for `retry: 5000\n\n` and then `data:\n\n`?

   <details>
   <summary>Answer</summary>

   Only a `message` with an empty string. The first block sets a five-second retry delay.

   </details>

3. Why does `onmessage` go quiet after the server adds `event: update`?

   <details>
   <summary>Answer</summary>

   The type changed from `message` to `update`. Register a listener for `update`.

   </details>

4. Can `withCredentials` send cookies and a custom `Authorization` header?

   <details>
   <summary>Answer</summary>

   It permits eligible cookies. A custom header needs another client, such as `fetch()`.

   </details>

5. Why might a seventh tab wait for a stream?

   <details>
   <summary>Answer</summary>

   The tabs may have used all HTTP/1.1 connections to that host. Share a feed or use HTTP/2.

   </details>

6. A feed returns `200 OK` with `application/json`. Will `EventSource` retry?

   <details>
   <summary>Answer</summary>

   No. The wrong media type causes `CLOSED` and an `error`.

   </details>

7. Why does calling `close()` on every `error` break recovery?

   <details>
   <summary>Answer</summary>

   A recoverable failure also fires `error`. Closing while `CONNECTING` cancels the retry.

   </details>

8. Is ending a build’s `200` response enough to stop retries?

   <details>
   <summary>Answer</summary>

   No. Send a completion event so the page can call `close()`, or answer the next request with `204`.

   </details>

9. A quiet stream drops every minute. Would a shorter `retry` keep it open?

   <details>
   <summary>Answer</summary>

   No. A heartbeat flushed before the idle timeout can prevent the drop. `retry` applies afterward.

   </details>

10. A bot reconnects and finds the same Wikipedia text. Can it assume zero edits?

    <details>
    <summary>Answer</summary>

    No. One edit may have undone another. Resume the change feed from the saved cursor.

    </details>

11. What would the local price server send for `Last-Event-ID: 41`?

    <details>
    <summary>Answer</summary>

    It skips 41, sends 42 and ends the response. The next retry carries 42 and receives 43 and 44.

    </details>

12. Which Firebase event can change just the home score at the game root without losing the away score?

    <details>
    <summary>Answer</summary>

    Use `patch` with just `home`. A `put` at the game root would replace the whole game.

    </details>

13. Claude sends a few words and the connection closes. Is the reply complete?

    <details>
    <summary>Answer</summary>

    Treat it as incomplete without `message_stop`. A new request could produce a different answer.

    </details>

14. Text arrives in bursts only through a proxy. What would you check?

    <details>
    <summary>Answer</summary>

    Compare both routes with `curl --no-buffer`. Check proxy buffering and compression.

    </details>

15. How can Bea and Dev see the same post through different servers?

    <details>
    <summary>Answer</summary>

    Mastodon publishes to both timeline channels. Each subscribed server forwards the post on its reader’s open response.

    </details>

# Sources

- [HTML Standard — Server-sent events, EventSource and the parsing rules](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [MDN — Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) and [EventSource error events](https://developer.mozilla.org/en-US/docs/Web/API/EventSource/error_event)
- [RFC 6202 — HTTP polling and streaming](https://www.rfc-editor.org/rfc/rfc6202.html) and [RFC 6455 — The WebSocket protocol](https://www.rfc-editor.org/rfc/rfc6455.html)
- [RFC 9112 — HTTP/1.1 persistent connections](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.3) and [RFC 9113 — HTTP/2 streams and concurrency](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.1.2)
- [MDN — Cross-origin requests with credentials](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS#requests_with_credentials) and [reading a streaming response with Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#streaming_the_response_body)
- [OWASP — Access control and sensitive information in HTTP requests](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [Wikimedia — EventStreams, recent changes and resuming by ID](https://wikitech.wikimedia.org/wiki/Event_Platform/EventStreams_HTTP_Service) and [the recent change schema](https://schema.wikimedia.org/repositories/primary/jsonschema/mediawiki/recentchange/latest.yaml)
- [Firebase — Streaming from the Realtime Database REST API](https://firebase.google.com/docs/reference/rest/database)
- [Anthropic — Creating a message](https://platform.claude.com/docs/en/api/messages/create) and [streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)
- [Mastodon — Posting a status](https://docs.joinmastodon.org/methods/statuses/) and [streaming timelines and notifications](https://docs.joinmastodon.org/methods/streaming/)
- [Mastodon — Selecting recipients](https://github.com/mastodon/mastodon/blob/main/app/services/fan_out_on_write_service.rb), [publishing to Redis](https://github.com/mastodon/mastodon/blob/main/app/workers/push_update_worker.rb) and [delivering events to clients](https://github.com/mastodon/mastodon/blob/main/streaming/index.js)
- [Node.js — HTTP requests and responses](https://nodejs.org/api/http.html) and [reading files](https://nodejs.org/api/fs.html#fsreadfilesyncpath-options)
- [NGINX — Response buffering](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffering) and [upstream read timeout](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_read_timeout)
- [AWS — Request routing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) and [Application Load Balancer connection idle timeout](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html#connection-idle-timeout)
- [Express — Compression and server-sent events](https://expressjs.com/en/resources/middleware/compression/) and [curl — Disabling output buffering](https://curl.se/docs/manpage.html#--no-buffer)
- [Redis — Pub/Sub delivery semantics](https://redis.io/docs/latest/develop/pubsub/#delivery-semantics)
- [Apache Kafka — Saving a processing position with the result](https://kafka.apache.org/41/design/design/#message-delivery-semantics) and [Redis — Output buffer limits for slow clients](https://redis.io/docs/latest/develop/reference/clients/#output-buffer-limits)
- Diagram icons from [chat servers](../../system%20design/12.%20Chat%20System/images/high-level-statefull-arch.svg), [chat routing](../../system%20design/12.%20Chat%20System/images/high-level-design.svg), [Google Maps](../../system%20design/18.%20Google%20Maps/images/cdn-vs-no-cdn.svg), [YouTube](../../system%20design/14.%20Youtube/images/high-level-design.svg) and [Google Drive](../../system%20design/15.%20Google%20Drive/images/high-level-design.svg)
