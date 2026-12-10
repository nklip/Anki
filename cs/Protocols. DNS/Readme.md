# DNS — Domain Name System

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**DNS (Domain Name System)** turns a name people can remember, such as `www.example.com`, into the **IP address** a computer needs to connect to, such as `203.0.113.10`. It works like the internet's phone book, but no single server holds the whole book: the work is split across many servers, and answers are cached along the way.

## How a lookup works

Domain names form a tree that you read from right to left. At the top is the **root**. Below it are **top-level domains (TLDs)** such as `com` and `org`, then names such as `example.com`. Each part of the tree is run by its own **authoritative name servers**, which hold the official records for that part.

Your computer does not walk this tree itself. It sends the question to one **recursive resolver**, usually run by your internet provider, your company, or a public DNS service, and the resolver does the legwork:

1. Your computer asks the resolver for `www.example.com`.
2. The resolver asks a **root name server**, which does not know the address but replies "ask the `.com` servers". This kind of pointer is called a **referral**.
3. The resolver asks a **`.com` TLD name server**, which refers it to the name servers for `example.com`.
4. The resolver asks the **authoritative name server** for `example.com`, which returns the real answer.
5. The resolver sends the address back to your computer and keeps a copy in its cache.

Read the diagram by its numbers. Blue arrows are questions and green arrows are answers. The cache box shows why steps 2 to 4 are skipped most of the time.

![dns-lookup.svg](images/dns-lookup.svg)

DNS messages normally travel over **UDP port 53**. When an answer is too large for one UDP message, the server marks it as truncated and the client asks again over **TCP**, on the same port.

## Common record types

A domain's answers are stored as **records**. Each has a type:

| Type | What it holds |
| --- | --- |
| `A` | An IPv4 address |
| `AAAA` | An IPv6 address |
| `CNAME` | An alias: "this name is another name for that name" |
| `MX` | The mail server that accepts email for the domain |
| `NS` | The authoritative name servers for the domain |

## Caching and TTL

Every record carries a **TTL (time to live)**: the number of seconds a resolver may keep it in its cache. The domain's owner chooses it. While the TTL lasts, repeat questions are answered from the cache, which is fast and keeps load off the other servers.

### Important limit

Caching is also why DNS changes are not instant. If you point `www.example.com` at a new server, resolvers that cached the old record keep handing out the **old address** until its TTL runs out. That is why some users still reach the old server for a while after a move.

# Sources

- [RFC 1034 — Domain names: concepts and facilities (§§2.3–2.4 resolvers and name servers, §3.6 TTL, §4 zones and authority)](https://datatracker.ietf.org/doc/html/rfc1034)
- [RFC 1035 — Domain names: implementation and specification (§3.2.2 record types, §4.2 UDP and TCP on port 53)](https://datatracker.ietf.org/doc/html/rfc1035)
- [RFC 3596 — DNS extensions to support IP version 6 (AAAA record)](https://datatracker.ietf.org/doc/rfc3596)
- [Cloudflare Learning Center — DNS server types: recursive resolver, root, TLD, and authoritative name servers](https://www.cloudflare.com/learning/dns/dns-server-types/)
