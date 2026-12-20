# OWASP

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**OWASP** stands for the **Open Worldwide Application Security Project**. It’s a nonprofit foundation that helps people build more secure software. Its community creates free guides, tools, and standards.

## Which OWASP project should I start with?

- **What could go wrong?** The **OWASP Top 10** introduces ten major categories of security risks for web applications. Even if you address all ten, your app can still have other security problems.
- **How can I prevent it?** The **OWASP Cheat Sheet Series** gives practical advice on specific tasks, such as checking who can view a customer’s private information.

## Which OWASP Top 10 applies in 2026?

For web applications, **OWASP Top 10:2025** is the latest edition in 2026. OWASP ranks the categories from A01 to A10.

| OWASP category | What could go wrong in an online bookshop? |
| --- | --- |
| **A01 · Broken Access Control** | Leo signs in to his own account and can see Maya’s private order. |
| **A02 · Security Misconfiguration** | A storage setting makes every customer’s invoice public. |
| **A03 · Software Supply Chain Failures** | A company that supplies the checkout software unknowingly ships an update containing malicious code. |
| **A04 · Cryptographic Failures** | The checkout page sends card details over the internet without encrypting them. |
| **A05 · Injection** | The database treats part of a book search as a command. |
| **A06 · Insecure Design** | The shop’s reservation rules let one customer hold every copy of a new book indefinitely without paying. |
| **A07 · Authentication Failures** | The sign-in page allows unlimited password guesses with no delay. |
| **A08 · Software or Data Integrity Failures** | The shop imports a price list without checking who sent it or whether anyone changed it. |
| **A09 · Security Logging & Alerting Failures** | Hundreds of failed sign-ins go unrecorded and nobody gets an alert. |
| **A10 · Mishandling of Exceptional Conditions** | The payment service stops responding, but the shop marks the order as paid. |

## How do A01 and A07 differ?

**Authentication** checks who you are. If the shop mistakenly accepts Leo as Maya when he signs in, that’s an authentication failure (**A07**).

**Authorization** checks what you’re allowed to do. In **A01** above, the shop correctly identifies Leo but still shows him Maya’s delivery address. Customers should see only their own orders.

The OWASP *Authorization Cheat Sheet* recommends checking permission on every request. Each time a customer asks to see an order, the shop’s server checks whether that customer placed it. Follow Leo’s column to see what changes.

![Maya can still view her order, while the ownership check blocks Leo (owasp-order-access.svg)](images/owasp-order-access.svg)

# Sources

- [OWASP Foundation — About OWASP](https://owasp.org/about)
- OWASP Top 10 — [Current release](https://owasp.org/projects/top-ten), [2025 categories and ranking](https://top10.owasp.org/2025/0x00_2025-Introduction/), and [the limits of the list](https://top10.owasp.org/2025/0x03_2025-Establishing_a_Modern_Application_Security_Program/)
- OWASP risk descriptions and examples — [A01](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/) · [A02](https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/) · [A03](https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/) · [A04](https://top10.owasp.org/2025/A04_2025-Cryptographic_Failures/) · [A05](https://top10.owasp.org/2025/A05_2025-Injection/) · [A06](https://top10.owasp.org/2025/A06_2025-Insecure_Design/) · [A07](https://top10.owasp.org/2025/A07_2025-Authentication_Failures/) · [A08](https://top10.owasp.org/2025/A08_2025-Software_or_Data_Integrity_Failures/) · [A09](https://top10.owasp.org/2025/A09_2025-Security_Logging_and_Alerting_Failures/) · [A10](https://top10.owasp.org/2025/A10_2025-Mishandling_of_Exceptional_Conditions/)
- [OWASP Cheat Sheet Series](https://owasp.org/projects/cheat-sheet-series) — [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
