# Transactions. Try-Confirm/Cancel

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Try-Confirm/Cancel (TCC) runs one business operation across several services in two phases. In phase 1, every service runs Try: it checks the request and reserves what it needs, such as money or a seat. In phase 2, a coordinator tells all of them either Confirm, which turns each reservation into the real change, or Cancel, which releases it.** Each operation commits its own local transaction, so no database holds locks while the coordinator decides.

**Why this matters.** Once each service owns its own database, a payment touches several databases, and no single `COMMIT` covers them. [Two-phase commit](../Transactions.%20Two-phase%20commit/Readme.md) holds database locks until everyone agrees; a [Saga](../Transactions.%20Saga/Readme.md) commits real changes and refunds them later. TCC sits between: it commits early, but only a *hold*, so cancelling never needs a refund. Ant Group, which runs Alipay, uses it for bank balances. Its bugs come from a few traps: a lost reply, a Cancel before its Try, an expired hold.

This article follows the sibling articles' transfer, **$1 from Alice to Bob**, in the layout of the System Design [Digital Wallet](../../system%20design/27.%20Digital%20Wallet/Readme.md) chapter: Alice's account **A** lives in database A, Bob's account **C** in database C. We run the three operations, then add recovery, safe retries, reordered messages, and Java with Apache Seata.

[**Prerequisites:** One transfer, two databases](#prerequisites-one-transfer-two-databases)

**Try-Confirm/Cancel, from the idea to production:**

1. [The idea: reserve now, decide later](#1-the-idea-reserve-now-decide-later)
2. [Phase 1 — Try: reserve A's dollar](#2-phase-1--try-reserve-as-dollar)
3. [Phase 2 — Confirm: finish the transfer](#3-phase-2--confirm-finish-the-transfer)
4. [Phase 2 alternative — Cancel: release the hold](#4-phase-2-alternative--cancel-release-the-hold)
5. [The coordinator's log: decide, then deliver](#5-the-coordinators-log-decide-then-deliver)
6. [Safe retries: one record per branch](#6-safe-retries-one-record-per-branch)
7. [Cancel before Try: empty rollback and hanging](#7-cancel-before-try-empty-rollback-and-hanging)
8. [TCC in Java with Apache Seata](#8-tcc-in-java-with-apache-seata)
9. [What TCC does not give you: isolation and expiring holds](#9-what-tcc-does-not-give-you-isolation-and-expiring-holds)
10. [TCC in practice](#10-tcc-in-practice)

[**Advanced:** TCC, Saga, and two-phase commit](#advanced-tcc-saga-and-two-phase-commit)

## Prerequisites: One transfer, two databases

A **local transaction** is an ordinary transaction inside one database: its changes commit together, or not at all. Before the transfer, Alice's account **A = $1** and Bob's account **C = $0**.

If both accounts lived in one database, one `BEGIN … COMMIT` would move the dollar. Here the transfer needs two commits, and a crash between them can make a dollar vanish.

TCC needs one more idea: a balance can have a part that is **set aside**. Each database keeps two numbers per account:

```sql
CREATE TABLE accounts (
    id        text PRIMARY KEY,
    available numeric(12, 2) NOT NULL CHECK (available >= 0),  -- can be spent now
    reserved  numeric(12, 2) NOT NULL DEFAULT 0                -- held for unfinished transfers
);
-- Database A holds ('A', 1.00, 0); database C holds ('C', 0.00, 0).
```

Moving money from `available` to `reserved` is an ordinary local transaction. Once it commits, the lock is gone, yet no other transfer can spend that dollar, because every spending path checks `available`. That committed hold is the whole trick of TCC.

## 1. The idea: reserve now, decide later

A **participant** owns one part of the operation: service A or service C. A **branch** is one participant's share of one transfer, such as A's debit of `tr-42`. A **reservation**, or **hold**, sets a resource aside for one operation. The **coordinator** calls Try everywhere, decides, records the decision, and drives phase 2.

| Operation | What the participant does | Result |
| --- | --- | --- |
| **Try** | Checks the request and reserves what completion needs | A committed hold |
| **Confirm** | Turns the hold into the final change | The resource is used |
| **Cancel** | Releases the hold | The resource is free again |

**Three names, two phases.** Try is phase 1. Confirm and Cancel are the two endings of phase 2: the coordinator picks one for all participants, Confirm if every Try succeeded, Cancel if any failed or timed out.

A successful Try promises: "if you ask me to confirm, I can." So Try runs every check that could refuse the operation and secures the resource, not just looks at it: checking that a seat is free and buying it later is not a hold. A hold is sometimes called a **semantic lock**: the rule lives in application state, and others see its effect, such as one seat fewer.

## 2. Phase 1 — Try: reserve A's dollar

![tcc-try-phase.svg](images/tcc-try-phase.svg)

In this and the next two figures, time runs left to right, each row is the coordinator or a database, and slanted arrows are requests and replies. Spans between `lock` and `unlock` ticks are short database locks. **NOP** means *no operation*: no balance change. Balances shown are **available** money.

The coordinator sends Try for transfer `tr-42` to both services. Service A reserves the dollar in one local transaction:

```sql
-- Database A: Try
UPDATE accounts
SET    available = available - 1.00, reserved = reserved + 1.00
WHERE  id = 'A' AND available >= 1.00;
```

`UPDATE 1` means the hold committed; `UPDATE 0` means Alice has less than $1 available, and Try fails. Check and hold are one statement, so two transfers cannot reserve the same dollar: PostgreSQL re-checks the `WHERE` condition if another transaction changed the row first. Separate check and write statements would race.

C's Try shows **NOP** because receiving money needs no hold, but it must still check that Bob's account is open. If C could refuse later, Confirm could fail after A was told to finish.

After both Try calls: **A available $0, $1 reserved, C $0**. The dollar is neither Alice's to spend nor Bob's yet.

## 3. Phase 2 — Confirm: finish the transfer

![tcc-confirm-phase.svg](images/tcc-confirm-phase.svg)

Every Try succeeded, so the coordinator records **Confirm** and sends it to both services. A runs `reserved = reserved - 1.00`: it consumes the hold, so the figure shows NOP for its available balance, and no second dollar is subtracted. C runs `available = available + 1.00`. The result is **A = $0, C = $1**, still two separate commits.

Confirm must not fail for a business reason: Try checked everything. It can fail for a technical one, such as database C being down. Then the coordinator **retries Confirm until it succeeds** and never switches to Cancel: C may already have credited Bob, with only the reply lost.

## 4. Phase 2 alternative — Cancel: release the hold

![tcc-cancel-phase.svg](images/tcc-cancel-phase.svg)

The other ending of phase 2: A's Try commits but C's Try fails, say because Bob's account is closed. The coordinator records **Cancel**, and service A releases its hold in a new local transaction:

```sql
-- Database A: Cancel, the hold goes back
UPDATE accounts SET available = available + 1.00, reserved = reserved - 1.00 WHERE id = 'A';
```

C has nothing to undo. The result is **A = $1, C = $0**, as if nothing happened.

Two rules keep Cancel correct:

- **Release only what was reserved.** If A's Try never committed, adding $1 back would create money. A repeated Cancel must not add it twice either; [section 6](#6-safe-retries-one-record-per-branch) shows how.
- **Undo the effect, not the snapshot.** If Alice receives a $5 deposit while `tr-42` is pending, Cancel adds the held $1 back and she has $6. Restoring a saved balance of $1 would erase the deposit.

## 5. The coordinator's log: decide, then deliver

The coordinator remembers more than any one request. Chapter 27 keeps a **Phase Status Table** next to each partition's balances:

![phase-status-tables.svg](images/phase-status-tables.svg)

Wallet services coordinate transfers; **Partition Info**, labelled ZooKeeper, only maps accounts to partitions and is not part of TCC. Two kinds of record matter:

| Record | What it holds |
| --- | --- |
| Coordinator progress | Transfer `tr-42`, its participants, each Try result, the chosen phase 2, and which branches still need it |
| Participant progress | This branch's state and the result to return to a repeated request |

The rule: **log the decision, then deliver it.** If the coordinator sends Confirm and crashes before logging it, its replacement finds no decision while C may already have credited Bob, and might choose Cancel. Logged first, the decision survives, and the replacement only finishes it.

Tables alone recover nothing: a background worker resends the logged phase 2 with growing delays and alerts a person about stuck transfers. Two-phase commit uses the same rule; see its [crash recovery](../Transactions.%20Two-phase%20commit/Readme.md#6-crash-recovery-the-logs-decide).

## 6. Safe retries: one record per branch

An operation is **idempotent** if running it twice has the same effect as once. Any reply can be lost: C credits Bob, the reply disappears, the coordinator retries Confirm, and an unguarded `available + 1.00` pays Bob twice.

The fix is a **branch record**: one row per branch, keyed by transfer and branch, written in the **same local transaction** as the balance change. The figure shows its states for A's branch:

![tcc-branch-states.svg](images/tcc-branch-states.svg)

Follow the arrows: Try records `TRIED`; from there Confirm records `CONFIRMED`, or Cancel records `CANCELED`. The bottom table is the idempotency rule: a request whose answer is already recorded returns it and changes nothing.

Row and balance commit together, so a crash leaves both or neither: never a hold without the record that releases it. Keep records longer than the longest possible retry.

A **timeout on Try is not a failure**. The coordinator may decide Cancel, but Try may have committed with only the reply lost, so Cancel must handle both "a hold exists" and "no hold exists".

## 7. Cancel before Try: empty rollback and hanging

Networks reorder messages. In this figure, A's Try fails while the Try to C is delayed, so the coordinator's Cancel reaches C **before** its Try; follow the two arrowheads on C's row.

![out-of-order-execution.svg](images/out-of-order-execution.svg)

Two traps follow, named in Apache Seata's documentation:

- **Empty rollback.** Cancel finds no Try to undo. It must change no balance, or it would release a dollar that was never held.
- **Hanging**, or **suspension**. The delayed Try then arrives. If it runs, it reserves resources for a finished transfer, and nothing will ever release them.

The cure is the right side of the branch-state figure in [section 6](#6-safe-retries-one-record-per-branch): an empty Cancel still **records `CANCELED`**, and a Try that finds `CANCELED` refuses, as the yellow box shows. Finished states never reverse: `CONFIRMED` never accepts Cancel, `CANCELED` never accepts Confirm.

Check and write must be atomic: "read the record, then write" lets a Try and a Cancel arriving together both pass. Insert the record under a primary key, or lock its row, in the same local transaction.

## 8. TCC in Java with Apache Seata

**[Apache Seata](../Apache%20Seata/Readme.md)** is an open-source transaction coordinator for Java. Its server, the **TC**, records each global transaction and drives phase 2. A participant marks its Try method with `@TwoPhaseBusinessAction`, naming its Confirm and Cancel methods; the method that starts the transfer is `@GlobalTransactional`.

With `useTCCFence = true`, Seata keeps section 6's branch record for you in its `tcc_fence_log` table (since Seata 1.5.1), keyed by global transaction and branch, with states *tried*, *committed*, *rollbacked*, and *suspended*, committed together with your SQL. A Cancel with no record inserts *suspended*, so a late Try fails.

Service A's participant, with Seata 2.6.0 and Spring's `JdbcTemplate`:

```java
@LocalTCC
interface DebitAction {
    @TwoPhaseBusinessAction(name = "debitA", commitMethod = "confirm",
                            rollbackMethod = "cancel", useTCCFence = true)
    boolean tryDebit(BusinessActionContext ctx,
                     @BusinessActionContextParameter(paramName = "account") String account,
                     @BusinessActionContextParameter(paramName = "amount") BigDecimal amount);

    boolean confirm(BusinessActionContext ctx);

    boolean cancel(BusinessActionContext ctx);
}

class DebitActionImpl implements DebitAction {
    private final JdbcTemplate db;   // database A

    DebitActionImpl(JdbcTemplate db) { this.db = db; }

    public boolean tryDebit(BusinessActionContext ctx, String account, BigDecimal amount) {
        int rows = db.update("""
            UPDATE accounts SET available = available - ?, reserved = reserved + ?
            WHERE id = ? AND available >= ?""", amount, amount, account, amount);
        if (rows == 0) throw new IllegalStateException("not enough available funds");
        return true;
    }

    public boolean confirm(BusinessActionContext ctx) {
        db.update("UPDATE accounts SET reserved = reserved - ? WHERE id = ?", amount(ctx), id(ctx));
        return true;
    }

    public boolean cancel(BusinessActionContext ctx) {
        db.update("UPDATE accounts SET available = available + ?, reserved = reserved - ? WHERE id = ?",
                  amount(ctx), amount(ctx), id(ctx));
        return true;
    }

    private static String id(BusinessActionContext ctx) {
        return ctx.getActionContext("account", String.class);
    }

    private static BigDecimal amount(BusinessActionContext ctx) {
        return new BigDecimal(String.valueOf(ctx.getActionContext("amount")));
    }
}

interface CreditAction {   // service C's participant, annotated the same way
    boolean tryCredit(BusinessActionContext ctx, String account, BigDecimal amount);
}

record TransferService(DebitAction debitA, CreditAction creditC) {
    @GlobalTransactional(name = "transfer", timeoutMills = 30_000)
    public void transfer(String from, String to, BigDecimal amount) {
        debitA.tryDebit(null, from, amount);   // Seata fills in the context
        creditC.tryCredit(null, to, amount);   // an exception here means Cancel for both
    }
}
```

Imports come from `org.apache.seata.rm.tcc.api` and `org.apache.seata.spring.annotation`. Parameters marked `@BusinessActionContextParameter` are saved with the branch, so `confirm` and `cancel` can read them after a restart. If both Try calls return, Seata confirms both branches; if either throws, or the 30-second timeout passes, it cancels them. `@LocalTCC` marks a participant called as a local Spring bean; a Dubbo service needs none.

Seata does *not* write the hold: the `available >= ?` check and what Cancel means are business decisions. The fence only makes each run at most once, in an allowed order.

## 9. What TCC does not give you: isolation and expiring holds

**Isolation** is about what concurrent operations can see. Between Try and Confirm, a report adding up available money in both databases sees $0: A has given its dollar, C has not received it. The hold protects one rule, "no one spends this dollar twice", and only if every spending path respects `available`; a batch job writing balances directly bypasses it.

**Holds can expire.** In Guy Pardon and Cesare Pautasso's RESTful TCC, a participant that hears nothing in time cancels on its own, and a late Confirm gets `404 Not Found`. If another participant already confirmed, the transfer is split: a **heuristic mixed outcome**, which Jakarta Transactions reports as `HeuristicMixedException`. No retry fixes it, because the released dollar may already be spent; a person must reconcile it.

Keep three clocks apart: a **request timeout** only stops a caller waiting; a **hold's lifetime**, if any, must exceed the coordinator's worst time to decide and deliver; a **recovery deadline** alerts a person and never turns a logged Confirm into Cancel.

## 10. TCC in practice

**Ant Group's international banking team uses Seata TCC for account balances**, as two of its engineers described on the SOFAStack blog in July 2022. Rebuilding an overseas bank on Spring, Dubbo, and Seata 1.4.2, they used TCC for accounts and Seata's simpler AT mode for transaction records. Their reasons: AT would lock the whole account row during a transfer, XA's long transactions hurt performance, and Saga's isolation was too weak for money.

Their Try freezes only the amount moving. An outgoing amount is held where other transactions see it, like this article's `reserved`; an incoming one is visible only inside its own transaction, so no one spends money that may still be canceled. That is why C's Try in [section 2](#2-phase-1--try-reserve-as-dollar) credits nothing. Their load test ran 200 transactions per second, four times normal peak, at about 400 ms each.

**Oracle MicroTx** coordinates TCC over HTTP: a participant answers a `POST` with a reservation URI, which MicroTx later calls with `PUT` to confirm or `DELETE` to cancel. In every framework, **the team writes the hold, Confirm, and Cancel**. TCC fits when every participant can hold something real, such as funds, seats, or inventory; the price is three operations per service plus the recovery work above.

## Advanced: TCC, Saga, and two-phase commit

The three approaches differ in **what stays pending** while the decision is open. The figure compares 2PC with TCC on the same transfer: red spans are row locks; the blue span labelled **A's $1 remains reserved** is TCC's hold, not a lock.

![tcc-versus-2pc-locks.svg](images/tcc-versus-2pc-locks.svg)

In the upper panel, 2PC keeps the debit **uncommitted**, locks held through both phases; abort is a rollback. In the lower panel, TCC's Try commits and unlocks at once; Cancel must be a new local transaction.

TCC and Saga both commit early, but a saga's first step *completes* the debit, so undoing it needs a refund; TCC's Try only *holds*.

![tcc-versus-saga.svg](images/tcc-versus-saga.svg)

The figure books a flight, then a hotel. In the left panel, TCC holds a seat and releases it when the hotel says no; in the right panel, the saga buys the seat and must cancel the purchase under refund rules that may cost a fee.

**A participant that cannot hold cannot join TCC.** If the hotel sells only immediately, a `PENDING` row in your database reserves nothing in theirs; that step belongs in a saga.

| Approach | What stays pending | How a failure is undone | Choose it when |
| --- | --- | --- | --- |
| 2PC | Uncommitted branches holding locks | Roll back | All participants speak the protocol and short waits are acceptable |
| TCC | Committed holds, no locks | Cancel releases each hold | Every participant can hold a resource |
| Saga | Committed steps | Compensations, such as a refund | Steps cannot hold, and compensation is acceptable |

If the data can live in one database, one local transaction beats all three. See [Saga](../Transactions.%20Saga/Readme.md#advanced-saga-tcc-and-two-phase-commit) and [Two-phase commit](../Transactions.%20Two-phase%20commit/Readme.md#advanced-two-phase-commit-tcc-and-saga) for the same comparison from their side.

## Check your understanding

1. After TCC's Try commits A's hold, why can another transfer not spend that dollar, even though no database lock is held?

   <details>
   <summary>Answer</summary>

   The dollar moved to `reserved`, and every spending path checks `available`.

   </details>

2. Why are there two phases despite three operation names?

   <details>
   <summary>Answer</summary>

   Try is phase 1; Confirm and Cancel are the two endings of phase 2.

   </details>

3. C's Try changes no balance. What must it still do?

   <details>
   <summary>Answer</summary>

   Every check that could refuse the credit, such as a closed account, so Confirm cannot fail later.

   </details>

4. A Confirm reply is lost. Why must the coordinator retry Confirm instead of switching to Cancel?

   <details>
   <summary>Answer</summary>

   C may already have credited Bob. Cancelling A then would split the transfer.

   </details>

5. Alice gets a $5 deposit while `tr-42` is pending, then the transfer is canceled. What is her available balance, and why?

   <details>
   <summary>Answer</summary>

   $6. Cancel adds back the held $1; it does not restore a saved balance.

   </details>

6. Why must the coordinator log its decision before sending phase 2?

   <details>
   <summary>Answer</summary>

   A crash after sending would leave no decision to recover while participants may have acted.

   </details>

7. Why must the branch record commit in the same local transaction as the balance change?

   <details>
   <summary>Answer</summary>

   So a crash leaves both or neither, never a hold without its record.

   </details>

8. A Cancel arrives for a branch with no record. What should the participant do?

   <details>
   <summary>Answer</summary>

   Change no balance but record `CANCELED`, so a delayed Try refuses: no hanging.

   </details>

9. In the Seata example, what does `useTCCFence = true` add, and what does it not write for you?

   <details>
   <summary>Answer</summary>

   The `tcc_fence_log` branch record: idempotency, empty rollback, and hanging protection. Not the hold, Confirm, or Cancel logic.

   </details>

10. A participant cancels its own hold after a timeout, but another participant already confirmed. What is this outcome called, and can a retry fix it?

    <details>
    <summary>Answer</summary>

    A heuristic mixed outcome. No: the released resource may be used already; a person reconciles it.

    </details>

11. Why does C's Try in Ant Group's design not make incoming money spendable?

    <details>
    <summary>Answer</summary>

    The transfer may still be canceled. Incoming amounts stay visible only inside their own transaction until Confirm.

    </details>

12. On a cancel, why does 2PC need only a rollback while TCC needs a new local transaction?

    <details>
    <summary>Answer</summary>

    2PC's debit never committed; TCC's hold did.

    </details>

# Sources

The SQL examples use PostgreSQL syntax; the Java example compiles against Apache Seata 2.6.0 and Spring Framework 6.2.

- [Timofei Ivankov — Distributed transactions in microservices: from Saga to Two-Phase Commit (Habr, Russian)](https://habr.com/ru/articles/906484/)
- [System Design — chapter 27, Digital Wallet](../../system%20design/27.%20Digital%20Wallet/Readme.md): [Try](../../system%20design/27.%20Digital%20Wallet/images/tcc-try-phase.svg), [Confirm](../../system%20design/27.%20Digital%20Wallet/images/tcc-confirm-phase.svg), [Cancel](../../system%20design/27.%20Digital%20Wallet/images/tcc-cancel-phase.svg), [phase-status tables](../../system%20design/27.%20Digital%20Wallet/images/phase-status-tables.svg), and [out-of-order execution](../../system%20design/27.%20Digital%20Wallet/images/out-of-order-execution.svg)
- [Pardon and Pautasso — Atomic Distributed Transactions: a RESTful Design (WWW'14 Companion): autonomous cancel after timeout, PUT to confirm, heuristic anomalies](https://design.inf.usi.ch/sites/default/files/biblio/wsrest2014-pardon-pautasso-rest-tcc-8.pdf)
- [Apache Seata — TCC mode: @TwoPhaseBusinessAction, @LocalTCC, BusinessActionContext](https://seata.apache.org/docs/user/mode/tcc/)
- [Apache Seata — TCC developer guide: branch prepare, commit, and rollback](https://seata.apache.org/docs/dev/mode/tcc-mode/)
- [Apache Seata — In-depth analysis of TCC mode: empty rollback, idempotence, and suspension (January 18, 2022)](https://seata.apache.org/blog/seata-tcc/)
- [Apache Seata — TCC fence: tcc_fence_log, its states, and useTCCFence since 1.5.1](https://seata.apache.org/blog/seata-tcc-fence/)
- [Apache Seata — AT, TCC, and Saga: business-defined Try and second-phase recovery](https://seata.apache.org/blog/seata-at-tcc-saga/)
- [Maven Central — org.apache.seata:seata-all 2.6.0](https://repo1.maven.org/maven2/org/apache/seata/seata-all/)
- [Ant Group engineers / SOFAStack — Seata in Ant international banking: TCC for accounts, AT for transaction records, frozen amounts, load test (July 26, 2022; Chinese)](https://www.sofastack.tech/blog/seata-in-practice-in-ant-international-banking/)
- [Ant Group / Alipay+ — About Ant Group: operator of Alipay](https://docs.alipayplus.com/alipayplus/alipayplus/news/2c2p_Ant_Group)
- [Oracle MicroTx — Try-Confirm/Cancel: POST reservations, PUT to confirm, DELETE to cancel](https://docs.oracle.com/en/database/oracle/transaction-manager-for-microservices/24.2/tmmdg/tcc-transaction-model.html)
- [Oracle — Making Try-Confirm/Cancel Easy with MicroTx: lock duration and heuristic outcomes](https://blogs.oracle.com/database/making-try-confirmcancel-easy-with-microtx)
- [Jakarta Transactions — HeuristicMixedException](https://jakarta.ee/specifications/transactions/2.0/apidocs/jakarta/transaction/heuristicmixedexception)
- [AWS Builders' Library — Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [Microsoft Azure — Retry pattern: retry scheduling and limits](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)
- [Microsoft — Compensating Transaction pattern: business rules and recovery of completed actions](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction)
- [PostgreSQL — UPDATE: re-checking the WHERE condition after a concurrent update](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — PREPARE TRANSACTION: prepared transactions hold locks until resolved](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
- [Garcia-Molina and Salem — Sagas: local transactions and compensation](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
- [Transactions. Two-phase commit — companion article](../Transactions.%20Two-phase%20commit/Readme.md)
- [Transactions. Saga — companion article](../Transactions.%20Saga/Readme.md)
