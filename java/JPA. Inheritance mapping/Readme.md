# JPA. Inheritance mapping

<sub>[Back to Java](../Readme.md#content)</sub>

A card payment and a wire transfer are both payments. With Jakarta Persistence (JPA), you can query both through their common Java type, `Payment`. **The inheritance strategy decides which database rows make up each payment.** `SINGLE_TABLE` stores both kinds in one table. `JOINED` splits each payment across related rows. `TABLE_PER_CLASS` gives each concrete payment type a complete table.

Follow a card payment of 25.00 through all three layouts. Then consider which layout you would defend if a receipt must be able to reference any payment.

1. [What a query for Payment returns](#1-what-a-query-for-payment-returns)
2. [SINGLE_TABLE stores the type in the row](#2-single_table-stores-the-type-in-the-row)
3. [JOINED connects two rows by ID](#3-joined-connects-two-rows-by-id)
4. [TABLE_PER_CLASS repeats the shared fields](#4-table_per_class-repeats-the-shared-fields)
5. [When to use a mapped superclass](#5-when-to-use-a-mapped-superclass)
6. [Choosing a mapping in an interview](#6-choosing-a-mapping-in-an-interview)

## 1. What a query for Payment returns

An **entity** is a Java class whose instances JPA can store and retrieve by ID. Our abstract `Payment` is the **root entity**, the first class marked `@Entity` in this hierarchy. It declares the fields that every payment has, `id` and `amount`. The two concrete entities are the classes we can instantiate.

| Java object | ID | Amount | Field specific to its type |
|---|---:|---:|---|
| `CardPayment` | 41 | 25.00 | `cardLast4 = "4242"` |
| `WirePayment` | 42 | 80.00 | `bankCode = "BOFAUS3N"` |

Suppose these are the only two payments. The application asks its `EntityManager` to run a query in the Jakarta Persistence Query Language (JPQL). In `from Payment p`, `Payment` names the entity and `p` stands for each matching payment.

```java
List<Payment> payments = entityManager.createQuery(
        "select p from Payment p order by p.id", Payment.class
).getResultList();
```

You get two objects in order, a `CardPayment` followed by a `WirePayment`. A query is **polymorphic** when asking for a base type also includes matching instances of its subclasses. That works even though Java cannot instantiate the abstract class. To select only the exact card type, use `where type(p) = CardPayment`.

A **provider** such as Hibernate turns that JPQL into Structured Query Language (SQL) for the database. Put `@Inheritance` on the root entity to choose how it stores these objects. Define the primary key once for the hierarchy, either on the root or on a mapped superclass above it. If you omit `@Inheritance` or its strategy, JPA uses `SINGLE_TABLE`.

## 2. SINGLE_TABLE stores the type in the row

Find payment 41 in the diagram. Its `amount` and `card_last4` sit in the same row. The **discriminator** is the column that tells the provider which Java class to create. Here, `payment_kind = 'CARD'` selects `CardPayment`. Payment 42 uses the same columns, with `WIRE` in the discriminator and `NULL` in `card_last4` because a wire transfer has no card.

![jpa-inheritance-single-table.svg](images/jpa-inheritance-single-table.svg)

Here is the mapping for those rows. Each public class belongs in its own file. The annotations come from `jakarta.persistence`, and `BigDecimal` comes from `java.math`. The application assigns the example IDs.

```java
@Entity
@Table(name = "payment")
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "payment_kind")
public abstract class Payment {
    @Id
    protected Long id;
    protected BigDecimal amount;
}

@Entity
@DiscriminatorValue("CARD")
public class CardPayment extends Payment {
    @Column(name = "card_last4")
    protected String cardLast4;
}

@Entity
@DiscriminatorValue("WIRE")
public class WirePayment extends Payment {
    @Column(name = "bank_code")
    protected String bankCode;
}
```

If you omit the discriminator annotations, the default column is `DTYPE` and its type is `STRING`. For a string discriminator, the default value is the entity name. Explicit values such as `CARD` let you keep the stored value when an entity is renamed.

**The trade-off shows up in a constraint.** A query for all payments can read one table, and inserting either payment takes one row. But `card_last4 NOT NULL` would also apply to wire transfers. To require the field only for cards, the database can use `CHECK (payment_kind <> 'CARD' OR card_last4 IS NOT NULL)`. Each new subtype with its own fields adds columns that the other types leave empty.

## 3. JOINED connects two rows by ID

With `@Inheritance(strategy = InheritanceType.JOINED)` on `Payment`, the shared fields live in `payment`. Follow ID 41 from `payment` to `card_payment` in the diagram. The two rows together describe **one** card payment. ID 42 connects the wire payment to its own details in the same way.

![jpa-inheritance-joined.svg](images/jpa-inheritance-joined.svg)

In `card_payment`, `payment_id` is both the **primary key** (it identifies the card row) and a **foreign key** (it must reference an existing `payment.id`). Each subtype uses `@Table` to name its table. Put `@PrimaryKeyJoinColumn(name = "payment_id")` on each subtype for the column name shown here. Without that annotation, the default join column has the parent's primary key column name, `id` in this example.

When the application asks for card payment 41, this SQL reads its shared fields and card details together.

```sql
SELECT p.id, p.amount, c.card_last4
FROM payment p
JOIN card_payment c ON c.payment_id = p.id
WHERE p.id = 41;
```

Now `card_payment.card_last4` can be `NOT NULL` because only cards enter that table. A new card payment requires inserts into both tables. For a query that returns **all** payments as entities, Hibernate typically left-joins the subtype tables. A left join keeps a payment row even when it has no match in one of those tables. Hibernate can identify the subtype from the matching key, so this mapping can work without a discriminator column.

## 4. TABLE_PER_CLASS repeats the shared fields

With `@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)` on `Payment`, each concrete entity names its own table with `@Table` and stores all its fields there. Read the left table for card payment 41 and the right table for wire payment 42. The abstract `Payment` has no table in this layout.

![jpa-inheritance-table-per-class.svg](images/jpa-inheritance-table-per-class.svg)

A card-only query can get the amount and the last four digits from `card_payment` alone. For a report of **all** payment IDs and amounts, the following SQL illustrates a **union**. It appends the rows from the second result to the first. The join in the previous section matched columns from two rows describing the same object.

```sql
SELECT id, amount FROM card_payment
UNION ALL
SELECT id, amount FROM wire_payment;
```

Hibernate can use the same idea to return full entities, adding a type marker and `NULL` placeholders so the two sets of columns line up. Those placeholders are in the query result. The `wire_payment` table has no `card_last4` column.

Adding a shared field such as `currency` means changing both tables. IDs also need to identify payments across the hierarchy. If both tables independently issued ID 41, `find(Payment.class, 41L)` would be ambiguous. A shared database sequence is one way to assign distinct numeric IDs.

**Portability matters here.** Jakarta Persistence 3.2 requires providers to support `SINGLE_TABLE` and `JOINED`. Support for `TABLE_PER_CLASS` and for mixing strategies in one hierarchy is optional. Hibernate supports all three individual strategies.

## 5. When to use a mapped superclass

Suppose `Customer` and `Product` both need an ID and a creation time. No one needs a query for “all things with a creation time.” Mark their shared base class `@MappedSuperclass`. Each entity inherits its mappings, so the customer and product tables each get their own ID and creation-time columns.

```java
@MappedSuperclass
public abstract class AuditedEntity {
    @Id
    protected Long id;

    @Column(name = "created_at")
    protected Instant createdAt;
}
```

Here `Instant` is `java.time.Instant`. Each subclass is a separate `@Entity` root and can override an inherited column name with `@AttributeOverride`, or an inherited association mapping with `@AssociationOverride`.

The tables might resemble `TABLE_PER_CLASS`, but the distinction is visible in Java. With an abstract `@Entity Payment`, you can query `Payment` and declare a relationship such as `@ManyToOne Payment payment` on a receipt. A mapped superclass has no entity identity or table of its own. You can query `Customer` or call `find(Customer.class, id)`. Using `AuditedEntity` as the query root, the class passed to `find`, or the target of a relationship is invalid.

## 6. Choosing a mapping in an interview

Start with two questions. **Which objects must the application retrieve together? Which rules must the database enforce?** If the Java classes only share fields, a mapped superclass may already solve the problem. If a receipt *has a* payment, model that link as an association. The *is-a* relationship is between a card payment and its `Payment` parent.

| Requirement | Starting point | Cost to mention |
|---|---|---|
| A timeline lists every payment, and each subtype adds few fields | `SINGLE_TABLE` reads one table | Subtype-only columns allow nulls. Conditional checks can enforce rules for each type. |
| Each card must have its last four digits, and every receipt must reference an existing payment | `JOINED` puts the card rule on `card_payment` and gives the receipt one `payment` table to reference | Writing a card touches two tables. Loading all payment entities can join every subtype. |
| Reports usually read one concrete type, and the provider supports the mapping | `TABLE_PER_CLASS` reads one complete table for that type | Root queries combine tables. A single ordinary foreign key cannot reference either of two concrete tables. |

**A possible spoken answer.** “For the receipt system, I’d choose `JOINED`. A receipt can point to `payment.id` regardless of how the customer paid. The card table can require `card_last4` on every row. I’d expect joins on the payment timeline. If that timeline dominated the workload, I’d compare its execution plan with a single-table design using a conditional check.”

JPA defines the objects a query returns. Hibernate chooses the SQL, and the database chooses how to execute it. For a performance decision, compare the generated SQL and execution plans using representative data.

<details>
<summary>How six real applications map inheritance</summary>

| Project | Mapping | What to look for |
|---|---|---|
| OpenRemote | `SINGLE_TABLE` | `ThingAsset` shares the `ASSET` table with other asset types. The `TYPE` column distinguishes them. |
| Broadleaf Commerce | `JOINED` | A discrete order item occupies a `BLC_ORDER_ITEM` row and a `BLC_DISCRETE_ORDER_ITEM` row. Its subtype table requires a product variant in `SKU_ID`. |
| OpenMRS | `JOINED` | Hibernate XML uses `<joined-subclass>` to connect `drug_order` to `orders` by `order_id`. Only the drug-order table needs a dose column. |
| Axelor Open Suite | `TABLE_PER_CLASS` | The bank-statement model declares `strategy="CLASS"`. Axelor generates `TABLE_PER_CLASS` for the root. AFB120 and CAMT53 statement lines each have a complete table. |
| Apollo | `@MappedSuperclass` | `App` inherits its ID and audit fields from `BaseEntity`. The `@Inheritance` annotation also present on that base does not make it an entity root. |
| ThingsBoard | `@MappedSuperclass` | `DeviceEntity` inherits its device name and tenant ID mappings from `AbstractDeviceEntity`. |

</details>

## Check your understanding

1. The database holds card payment 41 and wire payment 42. What does `select p from Payment p order by p.id` return when `Payment` is abstract?

   <details>
   <summary>Answer</summary>

   A `CardPayment` followed by a `WirePayment`. The query names their common entity type and includes its concrete subtypes. The ID determines the order.

   </details>

2. A team omits `@Inheritance` and the discriminator annotations. Which table layout and discriminator does JPA use, and what value identifies a card?

   <details>
   <summary>Answer</summary>

   The hierarchy shares one table. With the defaults, the string column `DTYPE` holds the entity name, here `CardPayment`.

   </details>

3. A wire transfer fails to insert after someone adds `NOT NULL` to `payment.card_last4`. How could you keep the shared table and still require the last four digits for cards?

   <details>
   <summary>Answer</summary>

   Allow nulls in the column. Add a check that requires a value whenever `payment_kind = 'CARD'`. A wire row then satisfies the check without inventing card digits.

   </details>

4. Under `JOINED`, should saving one new card payment allocate a second ID for the card row? How many payments do the two rows represent?

   <details>
   <summary>Answer</summary>

   Both rows use the same ID and represent one payment. The subtype key is also a foreign key to the root. Matching the keys brings the amount and card details back together.

   </details>

5. Under `TABLE_PER_CLASS`, what changes when you add a shared `currency` field, and how would a report read currencies for all payments?

   <details>
   <summary>Answer</summary>

   Add the column to both concrete tables. The report can use `UNION ALL` to collect the rows from both tables. A card-only report needs just `card_payment`.

   </details>

6. A developer replaces `@Entity` on the abstract `Payment` root with `@MappedSuperclass` to share the same fields. Which part of the receipt model breaks?

   <details>
   <summary>Answer</summary>

   The receipt’s `@ManyToOne Payment` loses its entity target, and `from Payment` loses its queryable root. The concrete entities can still inherit the fields. Keep an abstract entity root when the application needs those operations.

   </details>

7. A receipt needs one database foreign key to any payment. Which layouts can provide it, and what further question would help you choose?

   <details>
   <summary>Answer</summary>

   Both `SINGLE_TABLE` and `JOINED` give every payment a row in a common table. Ask how often the application reads all payment types and which subtype rules need database enforcement. `SINGLE_TABLE` simplifies that read. `JOINED` makes a rule such as a required card field a simple column constraint.

   </details>

# Sources

- Jakarta Persistence 3.2 specification. [Entity identity](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2#a132), [entity inheritance and mapped superclasses](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2#a765), [mapping strategies and required provider support](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2#a966).
- Jakarta Persistence 3.2 query language. [Polymorphic queries](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2#polymorphism), [exact entity types and the TYPE operator](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2#a5381).
- Jakarta Persistence 3.2 mapping annotations. [Inheritance](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/Inheritance.html), [DiscriminatorColumn](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/DiscriminatorColumn.html), [DiscriminatorValue](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/DiscriminatorValue.html), [PrimaryKeyJoinColumn](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/PrimaryKeyJoinColumn.html).
- Hibernate ORM. [7.4 User Guide, inheritance mappings and generated SQL](https://docs.hibernate.org/orm/7.4/userguide/html_single/#entity-inheritance), [7.4 Short Guide, choosing a mapping](https://docs.hibernate.org/orm/7.4/introduction/html_single/#mapping-inheritance), [5.0 manual, shared identifiers with table per concrete class](https://docs.hibernate.org/orm/5.0/manual/en-US/html/ch10.html#inheritance-tableperconcrete).
- [PostgreSQL documentation on check constraints and foreign keys](https://www.postgresql.org/docs/current/ddl-constraints.html)
- OpenRemote 1.30.0. [Asset root and discriminator](https://github.com/openremote/openremote/blob/bf6ea01acd63552bfc9eaae07d44d10dd4000424/model/src/main/java/org/openremote/model/asset/Asset.java#L245-L248), [ThingAsset subtype](https://github.com/openremote/openremote/blob/bf6ea01acd63552bfc9eaae07d44d10dd4000424/model/src/main/java/org/openremote/model/asset/impl/ThingAsset.java#L25-L30).
- Broadleaf Commerce 7.0.7-GA. [OrderItemImpl root](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/179117fddfb05a9bb302dc63cda07291f4fed781/core/broadleaf-framework/src/main/java/org/broadleafcommerce/core/order/domain/OrderItemImpl.java#L94-L104), [DiscreteOrderItemImpl subtype](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/179117fddfb05a9bb302dc63cda07291f4fed781/core/broadleaf-framework/src/main/java/org/broadleafcommerce/core/order/domain/DiscreteOrderItemImpl.java#L67-L89).
- OpenMRS 2.7.6. [Order root mapping](https://github.com/openmrs/openmrs-core/blob/d8057a05f2796c8286bbba914350cce45793736c/api/src/main/resources/org/openmrs/api/db/hibernate/Order.hbm.xml#L19-L24), [DrugOrder joined-subclass mapping](https://github.com/openmrs/openmrs-core/blob/d8057a05f2796c8286bbba914350cce45793736c/api/src/main/resources/org/openmrs/api/db/hibernate/Order.hbm.xml#L103-L110).
- Axelor Open Suite 9.1.7. [BankStatementLine root](https://github.com/axelor/axelor-open-suite/blob/d83c5402faf5abf801a9299e000e16441035ee36/axelor-bank-payment/src/main/resources/domains/BankStatementLine.xml#L8-L15), [AFB120 subtype](https://github.com/axelor/axelor-open-suite/blob/d83c5402faf5abf801a9299e000e16441035ee36/axelor-bank-payment/src/main/resources/domains/BankStatementLineAFB120.xml#L8-L13), [CAMT53 subtype](https://github.com/axelor/axelor-open-suite/blob/d83c5402faf5abf801a9299e000e16441035ee36/axelor-bank-payment/src/main/resources/domains/BankStatementLineCAMT53.xml#L8-L12).
- Axelor Open Platform 8.2.3. [generator translates CLASS to TABLE_PER_CLASS](https://github.com/axelor/axelor-open-platform/blob/1c4f31a16f876d2ce3e1a0bb26dc0e8f445eaebd/axelor-tools/src/main/java/com/axelor/tools/code/entity/model/Entity.java#L616-L624).
- Apollo 2.5.2. [mapped superclass](https://github.com/apolloconfig/apollo/blob/ed9785c87b390c22efece9ea7ec7eeab2d20a042/apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/BaseEntity.java#L39-L61), [App entity](https://github.com/apolloconfig/apollo/blob/ed9785c87b390c22efece9ea7ec7eeab2d20a042/apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/App.java#L31-L37).
- ThingsBoard 4.3.1.4. [mapped superclass](https://github.com/thingsboard/thingsboard/blob/a488a4c138971c0264bf7fdc879871f68eead1e4/dao/src/main/java/org/thingsboard/server/dao/model/sql/AbstractDeviceEntity.java#L43-L56), [DeviceEntity](https://github.com/thingsboard/thingsboard/blob/a488a4c138971c0264bf7fdc879871f68eead1e4/dao/src/main/java/org/thingsboard/server/dao/model/sql/DeviceEntity.java#L27-L29).
