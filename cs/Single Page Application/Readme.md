# SPA — Single Page Application

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**A single-page application (SPA) is a web app that loads one HTML page once and then uses JavaScript to change what that page shows, instead of asking the server for a whole new page on every click.** After the first load, only data travels, so moving around feels fast. The price is extra work in the browser: the app must handle navigation, state, and search-engine visibility itself.

## Multi-page app vs SPA

In a classic **multi-page app**, each click is a normal page request. The browser asks for `/orders`, the server builds a complete HTML page, and the browser throws the old page away and draws the new one from scratch.

In an SPA, the first visit downloads `index.html` and the app's JavaScript. From then on, a click does not leave the page. The JavaScript calls the server's API with `fetch`, gets back only data, usually **JSON**, and replaces just the part of the page that changed.

![spa-vs-multi-page.svg](images/spa-vs-multi-page.svg)

In the top panel, the server answers with "a full new HTML page" and the whole browser area is redrawn. In the bottom panel, the app arrives once, then each click returns only JSON, and only the order list changes while the header and menu stay.

## How the URL still changes

Users still expect the address bar, Back, and Forward to work. SPA **routers** (the part of a framework, such as Angular Router, that maps URLs to screens) do this with the browser's **History API**:

```javascript
// The user clicked "Orders": show the new screen, then update the URL.
showOrders();
history.pushState({ screen: "orders" }, "", "/orders");

// Back or Forward: the browser fires popstate with the saved state.
window.addEventListener("popstate", (event) => {
  if (event.state) render(event.state.screen);
});
```

`pushState()` adds a history entry and changes the address bar **without** loading anything from the server.

### Important limit: refresh and deep links

The `/orders` URL exists only inside the running app. If the user presses refresh or opens that link in a new tab, the browser sends a real `GET /orders` to the server. A plain file server has no such file, so the user sees **404 Not Found**. The fix is a server **fallback**: answer unknown paths with `index.html`, so the app loads, reads the URL, and shows the right screen.

## Trade-offs

- **Faster moves after the first load**, but the app's JavaScript must download and run before the first screen appears.
- **SEO (search engine optimization):** content is built by JavaScript, so a crawler that does not run it sees a nearly empty page. Frameworks offer server-side rendering or prerendering to send real HTML first.
- **More to build:** state, navigation, and performance monitoring that a multi-page app gets from the browser for free.

# Sources

- [MDN Web Docs — SPA (Single-page application)](https://developer.mozilla.org/en-US/docs/Glossary/SPA)
- [MDN Web Docs — Working with the History API: pushState, popstate, and SPA navigation](https://developer.mozilla.org/en-US/docs/Web/API/History_API/Working_with_the_History_API)
- [MDN Web Docs — History: pushState() method](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState)
- [Angular — Deployment: server configuration and the `index.html` fallback for routed apps](https://angular.dev/tools/cli/deployment)
