# Cross-Site Request Forgery

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Cross-Site Request Forgery (CSRF) tricks a browser into making an unwanted request using the victim's existing credentials.** A vulnerable server recognizes the user's session and performs an action the user never intended. The attacker usually needs neither the password nor the session cookie's value.

The attack works because of one browser habit: the browser attaches a site's cookies to a request based on **where the request is going**, not on **which page started it**. So a request that an attacker's page triggers can arrive at the bank looking exactly like one Alice made herself.

This article follows Alice's bank session through an attack, explains why the browser's usual isolation rules do not stop it, and then shows how a CSRF token and other defenses break the sequence.

1. [The actors and the trust mistake](#1-the-actors-and-the-trust-mistake)
2. [Step 1 — Establish the bank session](#2-step-1--establish-the-bank-session)
3. [Step 2 — Make the browser submit the attacker's action](#3-step-2--make-the-browser-submit-the-attackers-action)
4. [Why browser isolation does not stop this form](#4-why-browser-isolation-does-not-stop-this-form)
5. [How a CSRF token breaks the sequence](#5-how-a-csrf-token-breaks-the-sequence)
6. [Additional defenses and important limits](#6-additional-defenses-and-important-limits)

## 1. The actors and the trust mistake

| Actor or term | Meaning in this example |
| --- | --- |
| Alice and her browser | Alice is the victim. Her browser stores cookies and sends them back with matching requests. |
| Bank, `bank.example` | The legitimate application. Its `/transfer` endpoint moves money. |
| Attacker site, `evil.example` | A separate site that serves a deceptive page containing a form aimed at the bank. |
| Session cookie | A small value the browser keeps and sends to the bank, so the bank can tell that a request belongs to Alice's signed-in session. |
| State-changing request | A request that changes data on the server, such as a transfer or an email-address change. |

**The trust mistake.** After Alice signs in, the bank treats "this request carries Alice's session cookie" as "Alice wants this to happen." Those are different claims. The cookie proves **who** the browser is acting for. It does not prove that Alice clicked anything on the bank's own page. Visiting another site does not end the bank session either, so the cookie stays available while Alice browses elsewhere.

Two browser rules in this article use similar words with different meanings, so it helps to separate them now:

- An **origin** is the scheme, full host, and port, such as `https://shop.example.com:443`. The same-origin policy in [§4](#4-why-browser-isolation-does-not-stop-this-form) uses origins.
- A **site** is coarser: the scheme plus the **registrable domain**, which is a public suffix such as `com` or `co.uk` plus the one label just before it. The cookie attribute `SameSite`, which appears in [§2](#2-step-1--establish-the-bank-session), uses sites.

| URLs compared | Same origin? | Same site? |
| --- | --- | --- |
| `https://shop.example.com` and `https://account.example.com` | No: hosts differ | Yes: both are `example.com` |
| `https://example.com` and `https://example.com:8080` | No: ports differ | Yes: ports do not affect the site |
| `https://bank.example` and `https://evil.example` | No | No: registrable domains differ |

The attack in this article is **cross-site**, which is why `SameSite` cookie settings matter to it.

## 2. Step 1 — Establish the bank session

![csrf-session-setup.svg](images/csrf-session-setup.svg)

Read the diagram downward: the vertical dashed lines are the two participants over time, and the horizontal arrows are messages. Before this step, Alice has no signed-in bank session. She sends her credentials, the bank creates a session, and its response tells the browser to store a cookie. The two boxes at the bottom show the result: the browser now holds `session=s123` for `bank.example`, and the bank maps `s123` to Alice. From now on, any request that carries that cookie identifies her to the bank.

For this deliberately vulnerable example, suppose the bank sends:

```http
Set-Cookie: session=s123; Path=/; Secure; HttpOnly; SameSite=None
```

`s123` is an illustrative placeholder. Each attribute limits the cookie in one way:

- `Secure` means the browser sends the cookie only over HTTPS.
- `HttpOnly` means JavaScript on the page cannot read the cookie.
- `SameSite=None` means the browser may send the cookie on cross-site requests too. Browsers require `Secure` alongside it.
- With no `Domain` attribute, the cookie belongs only to `bank.example`, not to its subdomains.

**Why the example sets `SameSite=None`.** Chromium-based browsers treat a cookie with no `SameSite` attribute as `Lax`, which would block the cross-site POST in the next step. A site sets `None` when it really needs its cookie in cross-site contexts, such as an embedded widget. Here it simply makes the attack possible, so the sequence is easy to follow.

**Assumption for the attack:** the browser attaches this cookie to the cross-site form submission, and the bank has no effective CSRF check. Neither notice that `Secure` and `HttpOnly` do nothing to stop the attack: the attacker never needs to read or intercept the cookie, only to get the browser to send it.

## 3. Step 2 — Make the browser submit the attacker's action

![csrf-attack-sequence.svg](images/csrf-attack-sequence.svg)

The diagram adds the attacker's site on the left; its orange label and arrows mark content the attacker controls. Follow the letters:

1. **A · Visit the decoy page.** Alice, still signed in to the bank, follows a link to `evil.example`.
2. **B · Form + auto-submit script.** The attacker's server returns a page containing a hidden form aimed at the bank. The bank cookie is never sent to this attacker server, because cookies go only to the site they belong to.
3. **C · Browser submits to bank.** The page submits the form, so **Alice's browser** sends `POST /transfer` to the bank. The attacker chose the form fields; the browser adds the bank cookie by itself, because the request is going to `bank.example`.
4. **D · Bank accepts.** The bank sees a valid session cookie, identifies Alice, and transfers 100 units to the attacker. From the bank's side, this request looks the same as one Alice made on purpose.
5. **E · Result goes to the browser.** The response returns to Alice's browser, not to the attacker. The attacker does not need it: the money has already moved. This is why CSRF is often called a "blind" attack.

A minimal teaching example of the page served by `evil.example` is:

```html
<form id="decoy" action="https://bank.example/transfer" method="post">
  <input type="hidden" name="to" value="attacker">
  <input type="hidden" name="amount" value="100">
</form>
<script>
  document.getElementById("decoy").submit();
</script>
```

This uses illustrative domains and assumes the bank accepts these form fields. The page never reads or sets the bank cookie. The script only saves Alice a click; a deceptive "Claim your prize" button that submits the same form works just as well.

## 4. Why browser isolation does not stop this form

A natural question at this point is: "Don't browsers stop one site from talking to another?" They stop one site from **reading** another, not from **sending** to it.

The **same-origin policy** prevents a page from one origin from reading private content from another origin. For example, a script on `evil.example` cannot read Alice's bank balance page. But the policy still permits many cross-origin **writes**, including ordinary form submissions, because forms have posted to other sites since the early web and blocking them would break existing sites. Hiding the response from the attacker does not undo a transfer the server has already performed.

**Cross-Origin Resource Sharing (CORS)** is the mechanism a server uses to let other origins' scripts read its responses or send non-simple requests. A plain HTML form POST, with a body type such as `application/x-www-form-urlencoded`, counts as a "simple" request. The browser sends it immediately, without a **preflight**: the separate `OPTIONS` permission-check request it sends before riskier cross-origin requests. So leaving CORS headers off the bank's responses does not stop this form from reaching the bank. Adding them can make things worse: if the bank's responses allow the attacker's origin and also send `Access-Control-Allow-Credentials`, script-based CSRF from that origin becomes possible too.

One API design uses this rule as a defense. If every state-changing endpoint **requires a custom request header**, a plain form cannot send it, and a cross-origin script that adds it triggers a preflight, which the server can refuse unless the origin is on its allowlist. This works only if the server actually rejects requests without the header and offers no equivalent form endpoint that skips the check.

## 5. How a CSRF token breaks the sequence

[§4](#4-why-browser-isolation-does-not-stop-this-form) gives the key idea: the attacker can make Alice's browser **send** requests to the bank, but cannot **read** the bank's pages. So the bank can put a secret value in its own pages and require that value back with every state-changing request. The bank's own form has it; the attacker's form cannot learn it. The browser never adds this value automatically, the way it adds cookies; the page must submit it explicitly in a form field or request header.

Token defenses differ in where the server keeps the value it compares against.

### Synchronizer tokens: the reference is in the session

A **synchronizer CSRF token** is an unpredictable secret that the server stores in the user's server-side session. The bank includes it in its own page, for example as a hidden form field. When a form arrives, the bank compares the submitted token with the session's copy **before** changing anything.

![csrf-token-validation.svg](images/csrf-token-validation.svg)

The diagram compares two requests. Both carry Alice's valid session cookie, so the cookie alone cannot tell them apart. In the top row, the bank's own form sends the correct token, the comparison matches, and the request passes the CSRF check. In the bottom row, the attacker's form has no valid token, the comparison fails, and the bank rejects the request with no transfer. The attacker can invent the `to` and `amount` fields but cannot normally read the bank page to copy its token.

### Double-submit cookies: compare two copies sent by the browser

A **double-submit cookie** pattern skips server-side storage. The server puts the token in a cookie **and** the trusted page sends the same token again in a form field or header. The server checks that the two copies match. This blocks the basic attack because the attacker's page can make the browser send the cookie but cannot read it to put the same value in the form. **Checking only that the cookie is present** gives no protection, because the browser attaches that cookie to the forged request too.

The plain equality check has a weakness called **cookie injection**. If an attacker controls a sibling subdomain, such as `forum.example.com` next to `bank.example.com`, it may be able to plant a cookie for the parent domain with a token value it chose, then submit the same value in its form. OWASP therefore discourages the plain version and recommends a **signed double-submit token bound to the current login session**: the server uses a secret key to check that the token was issued by the server for this session, rather than trusting equality alone.

### What frameworks do by default

You rarely build this yourself. Use your framework's maintained CSRF protection, keep tokens out of URLs (where they leak into logs and browser history), and know which storage model it uses, because the defaults differ:

- **Spring Security 7.0** enables CSRF protection by default for unsafe methods such as POST. By default it uses the **synchronizer pattern**: `HttpSessionCsrfTokenRepository` stores the expected token in the `HttpSession`, and the page submits it as the `_csrf` parameter or an `X-CSRF-TOKEN` header. A missing or invalid token raises an `AccessDeniedException`, which the default handler turns into HTTP `403 Forbidden`. The optional `CookieCsrfTokenRepository` keeps the token in an `XSRF-TOKEN` cookie for JavaScript clients, which is the double-submit pattern.
- **Django 6.0** defaults to `CSRF_USE_SESSIONS=False`: the CSRF secret lives in a **cookie**, independent of the login session, so even anonymous visitors without a session are protected. Django rotates the secret each time a user logs in. It checks that the secret recovered from the submitted token matches the cookie's secret, rejects failures with `403 Forbidden`, and also checks the `Origin` header, falling back to strict `Referer` checking on HTTPS when `Origin` is absent. Setting `CSRF_USE_SESSIONS=True` moves the secret into the Django session.

Both frameworks **mask** the token: they mix fresh randomness into the value placed in each page, so the text changes on every response while the underlying secret stays the same. This defends against BREACH, an attack that can recover a repeated secret from compressed HTTPS responses.

The diagram above shows the synchronizer pattern, which matches Spring Security's default but **not Django's default storage model**.

## 6. Additional defenses and important limits

A token is the main defense, but browsers and servers offer further layers. Each one is useful for a specific reason and has a specific gap:

| Control | What it contributes |
| --- | --- |
| Explicit `SameSite=Lax` or `Strict` | Stops the browser from attaching the cookie to cross-site requests. `Strict` blocks all cross-site requests. `Lax` blocks the cross-site POST from [§3](#3-step-2--make-the-browser-submit-the-attackers-action), but still sends the cookie when Alice follows a link to the bank, a top-level navigation with a safe method such as GET. Choose the setting that keeps legitimate flows working. |
| Origin validation | Browsers add an `Origin` header to POST requests. The server compares it with an exact list of trusted origins, uses a carefully validated `Referer` header as a fallback when appropriate, and decides explicitly what to do when both are absent. |
| Fetch Metadata | The browser's `Sec-Fetch-Site` header says whether a request came from the same origin, the same site, a different site, or the user directly (such as a typed URL). The server rejects cross-site state changes and defines a fallback for older browsers that omit the header. |
| Safe GET handlers | GET must never perform actions such as transfers. Otherwise a simple link or image tag can trigger them, and `Lax` cookies are sent on top-level GET navigation. But moving a vulnerable action from GET to POST is not a defense by itself, as the form in [§3](#3-step-2--make-the-browser-submit-the-attackers-action) shows. |

Some limits catch people out:

- **A missing `SameSite` attribute is not the same as `Lax`.** Firefox and Safari do not apply `Lax` by default, and Chromium's default still sends a newly set cookie on cross-site top-level POST requests for about two minutes. Set the attribute explicitly.
- **An untrusted sibling subdomain causes two problems.** Its requests count as same-site, so `SameSite` alone does not stop them, and it may plant parent-domain cookies that defeat plain double-submit checks.
- **Method override can reopen the GET hole.** If a framework lets a parameter turn an incoming GET into a POST, make sure a cross-site GET carrying `Lax` cookies cannot become an unprotected state change.
- **HTTPS and `HttpOnly` are not CSRF defenses.** HTTPS protects data in transit, and `HttpOnly` keeps scripts from reading the cookie. Neither proves that Alice meant to send the request.
- **Cross-site scripting (XSS) defeats CSRF defenses.** XSS means attacker-controlled script runs inside the trusted site's own pages. That script is same-origin, so it can read the token and send requests that look fully legitimate.

## Check your understanding

1. Alice's bank session cookie is `HttpOnly` and `Secure`. Why does that not prevent CSRF?

   <details>
   <summary>Answer</summary>

   CSRF never needs to read or intercept the cookie. The attacker only needs Alice's browser to send a request to the bank, and the browser attaches the cookie on its own because of the request's destination. `HttpOnly` stops scripts from reading the cookie, and `Secure` keeps it on HTTPS; neither controls which page started the request.

   </details>

2. Are `https://app.example.com` and `https://api.example.com` the same origin, the same site, both, or neither?

   <details>
   <summary>Answer</summary>

   Same site but not the same origin. Their hosts differ, so the origins differ, but both have the registrable domain `example.com`.

   </details>

3. In the session setup, what does the bank store, and what does the browser store? What does the cookie prove, and what does it not prove?

   <details>
   <summary>Answer</summary>

   The browser stores `session=s123` for `bank.example`; the bank maps `s123` to Alice's signed-in session. The cookie proves which session a request belongs to. It does not prove that Alice intended a particular action.

   </details>

4. In the attack, the bank's response goes back to Alice's browser, not to the attacker. Why does the attack still succeed?

   <details>
   <summary>Answer</summary>

   The harm is the state change itself. The bank performs the transfer while handling the request, before any response exists. The attacker does not need to see the result.

   </details>

5. The bank sends no CORS headers at all. Does that stop the attacker's form? Why or why not?

   <details>
   <summary>Answer</summary>

   No. A plain form POST is a simple request, so the browser sends it without a preflight. The same-origin policy only stops the attacker's page from reading the response; the bank still receives and processes the request.

   </details>

6. Both the real form and the forged form carry Alice's valid session cookie. How does a synchronizer token let the bank tell them apart, and why can't the attacker copy it?

   <details>
   <summary>Answer</summary>

   The real form includes the token from the bank's page, and the bank compares it with the copy in Alice's session. The forged form has no valid token, so the comparison fails and the bank rejects it. The attacker cannot copy the token because the same-origin policy stops their page from reading the bank's pages.

   </details>

7. A double-submit implementation only checks that the CSRF cookie is present in the request. What is wrong with that?

   <details>
   <summary>Answer</summary>

   The browser attaches that cookie to the forged request too, so its presence proves nothing. The protection comes from requiring a second copy that the page must submit explicitly and that the attacker cannot read, and from checking that the two copies match, ideally with a signed token bound to the session.

   </details>

8. A Spring Security application's POST is rejected with `403 Forbidden` after a form was added without a token. Where does Spring Security keep the expected token by default, and how is Django's default different?

   <details>
   <summary>Answer</summary>

   Spring Security stores it in the `HttpSession` through `HttpSessionCsrfTokenRepository`, which is the synchronizer pattern. The form must submit it as `_csrf` or in a header. Django's default keeps the CSRF secret in a cookie, independent of the login session, unless `CSRF_USE_SESSIONS=True`.

   </details>

9. A team sets `SameSite=Lax` on the session cookie but keeps `GET /transfer?to=...&amount=...`. Is the endpoint protected?

   <details>
   <summary>Answer</summary>

   No. `Lax` still sends the cookie on top-level cross-site GET navigations, so a link that Alice clicks can trigger the transfer. GET handlers must not change state.

   </details>

# Sources

- [OWASP — Cross Site Request Forgery: attack model, form attacks, and ineffective defenses](https://owasp.org/www-community/attacks/csrf)
- [MDN — Cross-site request forgery: attack prerequisites and defense choices](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- [MDN — Using HTTP cookies: session storage and request cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [MDN — Set-Cookie: cookie scope, HttpOnly, Secure, and SameSite](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [MDN — Site: registrable domains and schemeful same-site rules](https://developer.mozilla.org/en-US/docs/Glossary/Site)
- [MDN — Same-origin policy: origins, cross-origin writes, and restricted reads](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy)
- [MDN — CORS: simple requests and preflight](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
- [OWASP — CSRF Prevention Cheat Sheet: synchronizer and double-submit tokens, cookie injection, SameSite defaults, origin checks, Fetch Metadata, and XSS limits](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Spring Security 7.0 — Cross Site Request Forgery (CSRF) for servlet applications: default session repository, cookie repository, BREACH protection, and access-denied handling](https://docs.spring.io/spring-security/reference/7.0/servlet/exploits/csrf.html)
- [Django 6.0 — CSRF protection: cookie secret, masked token and BREACH, login rotation, origin checks, and session-independent design](https://docs.djangoproject.com/en/6.0/ref/csrf/)
- [Django 6.0 — CSRF_USE_SESSIONS: default cookie storage and optional session storage](https://docs.djangoproject.com/en/6.0/ref/settings/#csrf-use-sessions)
