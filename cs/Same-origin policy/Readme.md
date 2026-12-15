# Same-origin policy

<sub>[Back to Computer Science](../Readme.md#content)</sub>

By default, the browser’s **same-origin policy (SOP)** prevents JavaScript on a page from reading data from another origin. A news page can link to your inbox, but its scripts can’t read your messages just because you’re signed in.

## What counts as the same origin?

For `http` and `https` addresses, the **scheme**, **host**, and **port** together define the **origin**. A request is **cross-origin** if any of these three differs between the page and the address it requests. Changing only the path from `/inbox` to `/sent` keeps the same origin.

Compare each page with the inbox address at the top. The highlights show what changed. For `https`, omitting `:443` makes no difference because `443` is the default port.

![same-origin-policy.svg](images/same-origin-policy.svg)

## Can the request still reach the server?

Yes. If a script on `news.example.com` uses `fetch()` to request the inbox at `mail.example.com`, the browser can send the request and receive a reply. The hosts differ, so the browser blocks the script from **reading the reply** by default.

The mail server can use **Cross-Origin Resource Sharing (CORS)** headers to tell the browser which other origins may read that response.

# Sources

- [MDN — Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy)
- [HTML Standard — How browsers compare origins](https://html.spec.whatwg.org/multipage/browsers.html#same-origin)
- [URL Standard — Default ports](https://url.spec.whatwg.org/#default-port)
- [Fetch Standard — Cross-origin resource sharing](https://fetch.spec.whatwg.org/#cors-protocol)
