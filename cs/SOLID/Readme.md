# SOLID

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**SOLID** names five design principles that help you change one part of a program without breaking others. In each example, look for **what can change** and **what must keep working**.

1. [Single Responsibility](#1-single-responsibility)
2. [Open-Closed](#2-open-closed)
3. [Liskov Substitution](#3-liskov-substitution)
4. [Interface Segregation](#4-interface-segregation)
5. [Dependency Inversion](#5-dependency-inversion)

## 1. Single Responsibility

**Give a class one reason to change.** Suppose `Employee` rounds hours for both reports and payroll. If Operations wants whole hours on reports, changing the shared calculation could alter someone's pay.

Follow each row from the team that sets a rule to the class that implements it. Payroll, reporting and storage can then change independently.

![solid-single-responsibility.svg](images/solid-single-responsibility.svg)

## 2. Open-Closed

**Extend behavior without rewriting the code that uses it.** If every promotion adds another `if` to `Checkout`, move discount rules behind an **interface**, a set of operations callers can use.

All three policies implement `DiscountPolicy`. Adding `SeasonalDiscount` leaves the call to `discountFor(total)` unchanged.

![solid-open-closed.svg](images/solid-open-closed.svg)

<a id="l--liskov-substitution-principle"></a>

## 3. Liskov Substitution

**A subtype must honor the contract of the type it replaces.** It must accept every valid call and keep all promises about results and state changes.

`Rectangle` promises that setting height preserves width. Compare the areas after setting width to 5 and height to 4. A `Square` resets both sides to 4, giving 16 where the caller expects 20. Both shapes can share an `area()` operation without those setters.

![solid-liskov-substitution.svg](images/solid-liskov-substitution.svg)

## 4. Interface Segregation

**Design interfaces around what each caller needs.** The broad `OfficeDevice` interface forces `BasicPrinter` to offer scan and fax operations it cannot perform. In the second row, `PrintJob` uses only `Printer`, so the scanning interface can change independently.

![solid-interface-segregation.svg](images/solid-interface-segregation.svg)

## 5. Dependency Inversion

**Business rules and technical details should depend on a shared abstraction.** Here, `OrderService` defines what it needs through `OrderRepository`, an interface with `save(order)`.

The arrows show source-code dependencies. In the lower row, the storage class implements the service's interface. At runtime, the service still calls the storage object.

![solid-dependency-inversion.svg](images/solid-dependency-inversion.svg)

**Dependency injection** means supplying that object from outside the service.

## Check your understanding

1. Can `PayrollCalculator` have separate methods for base pay and overtime?

   <details>
   <summary>Answer</summary>

   Yes. Both serve the same payroll responsibility.

   </details>

2. How would you add a student discount without editing `Checkout`?

   <details>
   <summary>Answer</summary>

   Implement `DiscountPolicy` and configure checkout to use the new policy.

   </details>

3. The discount contract accepts any nonnegative total. Can a new policy reject totals below 10?

   <details>
   <summary>Answer</summary>

   No. Rejecting a total of 5 would break a promise to existing callers.

   </details>

4. Can an all-in-one device serve `PrintJob`?

   <details>
   <summary>Answer</summary>

   Yes. It can implement `Printer` alongside `Scanner` and `Fax`.

   </details>

5. A constructor requires `SqlOrderRepository`. Does injecting it invert the dependency?

   <details>
   <summary>Answer</summary>

   No. The service still names a storage class. Have it accept `OrderRepository` instead.

   </details>

# Sources

- [Robert C. Martin — The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)
- [Robert C. Martin — The Open Closed Principle](https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html)
- [Barbara Liskov and Jeannette Wing — A Behavioral Notion of Subtyping](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf)
- [Robert C. Martin — Design Principles and Design Patterns (PDF)](https://cdn2.f-cdn.com/files/download/625001/XQ4sUPrinciples_and_Patterns.pdf)
- [Robert C. Martin — SOLID Relevance](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
- [Robert C. Martin — The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Martin Fowler — Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html)
