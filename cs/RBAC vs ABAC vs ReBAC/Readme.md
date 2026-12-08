# RBAC vs ABAC vs ReBAC

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**RBAC, ABAC, and ReBAC are three ways to answer one authorization question: may this user perform this action on this resource?** Logging in proves who you are; authorization then decides what you may do.

Follow one question through all three models: may Alice read the Q3 budget document?

1. [RBAC: access through roles](#1-rbac-access-through-roles)
2. [ABAC: access through attributes](#2-abac-access-through-attributes)
3. [ReBAC: access through relationships](#3-rebac-access-through-relationships)
4. [Choosing and combining](#4-choosing-and-combining)

## 1. RBAC: access through roles

A **role** is a named bundle of permissions, such as `FinanceReader`. Permissions go to roles and roles go to users; a user never holds a permission directly. Alice has `FinanceReader`, so she may read budgets.

In Spring Security, this method runs only for users with that role:

```java
@PreAuthorize("hasRole('FinanceReader')")
public Document readBudget(long id) { ... }
```

RBAC is easy to audit: list the role's members. It struggles when access depends on details. "Finance readers, but only their own department's documents" becomes one role per department, and roles multiply. The diagram shows Alice's check and those extra roles.

![rbac-roles.svg](images/rbac-roles.svg)

## 2. ABAC: access through attributes

An **attribute** is a property of the user, the resource, the action, or the environment, such as a department or the time of day. A **policy** is a rule over attributes: allow `read` when Alice's department equals the document's department **and** it is working hours.

The diagram applies this rule to Alice's request, then to two requests it denies.

![abac-rule.svg](images/abac-rule.svg)

AWS IAM works this way with tags: one policy can allow access when the user's `access-project` tag matches the resource's tag. A new project needs new tags, not a new policy.

The cost is visibility. To answer "who can read this document?" you must test the rule against every user.

## 3. ReBAC: access through relationships

ReBAC stores links between users and objects and rules that say which links grant access. The check starts at Alice and follows links until it reaches the document or runs out of them.

![rebac-check-path.svg](images/rebac-check-path.svg)

This fits per-object sharing. Google's Zanzibar stores such links for Drive, YouTube, Calendar, and other services, answering millions of checks per second. OpenFGA is an open-source system built on the same model.

## 4. Choosing and combining

The diagram answers Alice's question with each model. Read each row from left to right.

![access-control-models.svg](images/access-control-models.svg)

- **RBAC** fits when job titles decide access, as in an admin panel.
- **ABAC** fits when context decides: department, region, time, device.
- **ReBAC** fits when users share individual objects, such as documents or projects.

Real systems mix them: a folder viewer (ReBAC) may still need working hours (ABAC).

## Check your understanding

1. Bob joins finance and needs to read budgets. What does an RBAC admin change?

   <details>
   <summary>Answer</summary>

   Bob's role assignment: give him `FinanceReader`. The role's permissions stay the same.

   </details>

2. Under the ABAC rule, Alice opens the budget at 23:00. Is she allowed?

   <details>
   <summary>Answer</summary>

   No. The departments match, but the working-hours condition fails, and both must hold.

   </details>

3. Alice leaves the Finance team. Can she still read the Q3 budget under the ReBAC rules?

   <details>
   <summary>Answer</summary>

   No, unless another link connects her to it. The path from Alice to the document is broken.

   </details>

4. Users share single files with chosen colleagues. Which model fits best, and why?

   <details>
   <summary>Answer</summary>

   ReBAC: each share is one stored link. RBAC would need a role per file.

   </details>

# Sources

- [NIST — RBAC: roles, permissions, and additional constraints](https://csrc.nist.gov/projects/role-based-access-control/faqs)
- [NIST — Definition of attribute-based access control](https://csrc.nist.gov/glossary/term/attribute_based_access_control)
- [AWS IAM — What is ABAC for AWS?](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html)
- [Spring Security — Method security with `@PreAuthorize` and `hasRole`](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
- [Zanzibar: Google's consistent, global authorization system (USENIX ATC 2019)](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)
- [OpenFGA — Authorization concepts and relationship-based access](https://openfga.dev/docs/authorization-concepts)
- [OpenFGA — Combining attribute and relationship checks](https://openfga.dev/docs/learn/abac-vs-rebac)
