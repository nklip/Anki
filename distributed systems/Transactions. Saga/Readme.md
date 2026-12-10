# Transactions. Saga

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**A saga runs one business operation across several databases as a chain of local transactions, each committed on its own. If a later step fails, the saga runs compensating transactions that undo the effects of the steps that already committed.** Nothing commits the whole operation at once, so others can see it half done: a saga gives up isolation so that each database stays in charge of its own data.

**Why this matters.** Once each service owns its own database, an ordinary payment or order touches several databases. No single `COMMIT` covers them all, and a crash between two commits can lose or create money. A saga is the most common answer, and its traps, such as a timeout that looks like a failure, are where real systems go wrong.

This article follows one example throughout: moving **$1 from Alice's account in database A to Bob's account in database B**. It runs the saga in SQL, including a failure, then adds what a real saga needs: rules for the half-done state, someone to run the steps, safe retries, reliable messages, and recovery.

[**Prerequisites:** One transfer, two databases](#prerequisites-one-transfer-two-databases)

**The saga, from plan to production:**

1. [The plan: steps and their compensations](#1-the-plan-steps-and-their-compensations)
2. [Step 1 — Debit Alice in database A](#2-step-1--debit-alice-in-database-a)
3. [Step 2 — Credit Bob in database B](#3-step-2--credit-bob-in-database-b)
4. [Step 3 — If Bob's account is closed, refund Alice](#4-step-3--if-bobs-account-is-closed-refund-alice)
5. [Between the steps, others see half-done work](#5-between-the-steps-others-see-half-done-work)
6. [Who runs the steps: orchestration or choreography](#6-who-runs-the-steps-orchestration-or-choreography)
7. [Timeouts and retries: make each step safe to repeat](#7-timeouts-and-retries-make-each-step-safe-to-repeat)
8. [Hand off each step reliably: the outbox](#8-hand-off-each-step-reliably-the-outbox)
9. [The point of no return and recovery](#9-the-point-of-no-return-and-recovery)
10. [Saga in practice](#10-saga-in-practice)

[**Advanced:** Saga, TCC, and two-phase commit](#advanced-saga-tcc-and-two-phase-commit)

## Prerequisites: One transfer, two databases

A **local transaction** is an ordinary transaction inside one database: its changes commit together, or not at all. **Service A** owns database A, which holds Alice's account, and **service B** owns database B, which holds Bob's. Both are PostgreSQL with the same table:

```sql
CREATE TABLE accounts (
    id      text PRIMARY KEY,
    balance numeric(12, 2) NOT NULL CHECK (balance >= 0),
    status  text NOT NULL DEFAULT 'open'    -- 'open' or 'closed'
);
-- Database A holds ('alice', 10.00); database B holds ('bob', 5.00).
```

`numeric` keeps money exact, and the `CHECK` stops any balance from going below zero. If both rows lived in one database, one transaction would move the dollar:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 1.00 WHERE id = 'alice';
UPDATE accounts SET balance = balance + 1.00 WHERE id = 'bob';
COMMIT;
```

Across two databases this is impossible. A PostgreSQL connection works inside exactly one database; a query that names another fails with `cross-database references are not implemented`. The `postgres_fdw` extension can make Bob's table look local, but it commits the remote side separately.

So the transfer needs two commits. If the app debits Alice and crashes before crediting Bob, a dollar vanishes. **Two-phase commit** makes both databases commit together, at the price of locks held until a coordinator decides; see [Two-phase commit](../Transactions.%20Two-phase%20commit/Readme.md). A **saga** accepts two commits and manages the gap: it turns it into a known state that the system can always finish or undo. The System Design chapter [Digital Wallet](../../system%20design/27.%20Digital%20Wallet/Readme.md) uses a saga for this same transfer.

## 1. The plan: steps and their compensations

A saga starts with a plan. This one has three local transactions:

- **T1** debits Alice by $1 in database A.
- **T2** credits Bob by $1 in database B.
- **C1** refunds Alice's $1 in database A. It is the **compensating transaction** for T1 and runs only if T2 fails. It rolls nothing back: it commits a new change that cancels T1's effect.

The 1987 paper by Hector Garcia-Molina and Kenneth Salem states the promise: the system runs either all forward steps, T1 … Tn, or the first few followed by their compensations in reverse order, T1 … Tj, Cj … C1. Here that means three outcomes: the transfer is **completed**, **compensated**, or T1 is rejected and nothing changes. The last step needs no compensation, because nothing after it can fail. That is why a saga is called **eventually consistent**: it reaches one of these outcomes, but not at once.

![saga-plan.svg](images/saga-plan.svg)

Read the top row left to right for the success path. A rejected T1 stops with nothing to undo; a rejected T2 starts C1.

The component that follows the plan and remembers how far it got is the **orchestrator**. It records each step's outcome durably, so after a crash it continues the saga instead of forgetting it.

**Saga is a name, not an acronym**; the paper credits Bruce Lindsay with it. A saga is a long story told in parts: the operation is the story, and its local transactions are the chapters.

## 2. Step 1 — Debit Alice in database A

![saga-step-1-debit.svg](images/saga-step-1-debit.svg)

The orchestrator asks service A to debit Alice:

```sql
-- Database A
UPDATE accounts
SET    balance = balance - 1.00
WHERE  id = 'alice' AND status = 'open' AND balance >= 1.00;
```

A single statement runs as its own transaction. `UPDATE 1` means the debit committed. `UPDATE 0` means Alice's account is closed or short of $1: T1 is rejected and the saga ends with nothing to undo.

Now Alice has $9 and Bob still $5. The orchestrator records “debit done” for transfer `tr-42`. This state is real: a report that adds up balances now finds $14, because the dollar is in flight.

## 3. Step 2 — Credit Bob in database B

![saga-step-2-credit.svg](images/saga-step-2-credit.svg)

Next, service B credits Bob:

```sql
-- Database B
UPDATE accounts
SET    balance = balance + 1.00
WHERE  id = 'bob' AND status = 'open';
```

`UPDATE 1`: Bob has $6, the total is $15 again, and `tr-42` is **completed**. These were still two separate commits.

The client need not wait. The app can return `tr-42` as “pending” at once and let the client check later, so a client timeout does not mean the transfer failed.

## 4. Step 3 — If Bob's account is closed, refund Alice

![saga-step-3-compensate.svg](images/saga-step-3-compensate.svg)

Rewind to after Step 1, and suppose Bob closed his account a minute earlier. Step 2 reports `UPDATE 0`: a definite rejection. Alice has already paid, so the orchestrator runs C1:

```sql
-- Database A
UPDATE accounts SET balance = balance + 1.00 WHERE id = 'alice';
```

Alice is back to $10, and `tr-42` is **compensated**. The debit and the refund both stay in the history. Three rules keep compensation correct:

- **Undo only what committed.** Bob's balance never changed, so there is nothing to undo in database B.
- **Compensate only after a definite “no”.** A timeout is not one, as [section 7](#7-timeouts-and-retries-make-each-step-safe-to-repeat) shows.
- **Retry the compensation until it commits.** Never report “compensated” before that.

### Compensation repairs an effect, not a snapshot

If Alice receives a $20 deposit between the debit and the refund, she has $29. Writing back her old $10 would erase the deposit; C1 adds $1 instead, leaving $30. The business defines what undoing means: canceling a flight may keep a fee.

## 5. Between the steps, others see half-done work

**A saga does not isolate the whole operation.** Each local transaction is isolated, but between steps everyone sees the in-between state, like the $14 total. Microsoft's saga guidance names three anomalies:

- **Lost update:** a saga writes a value computed earlier and overwrites a concurrent deposit.
- **Dirty read:** another workflow uses a result before the saga is final, such as cashback for a payment that is later refunded. This is not a SQL dirty read; PostgreSQL never exposes uncommitted data.
- **Nonrepeatable read:** a funds check passes, and a later step finds the money gone.

Step 1 already uses two of the listed countermeasures. It adjusts the balance instead of writing a new total, a **commutative update**. And its `balance >= 1.00` checks funds in the same statement that spends them: if another transaction changes Alice's row first, PostgreSQL re-checks the condition on the new row. A check and a write in separate statements would race. A **semantic lock**, such as a pending amount other withdrawals must respect, is another option.

## 6. Who runs the steps: orchestration or choreography

There are two coordination styles. They use three kinds of messages: a **command** asks a service to act (`CreditBob`), a **reply** answers one command (`DebitCommitted`), and an **event** announces a fact to all subscribers (`AliceDebited`).

![saga-coordination.svg](images/saga-coordination.svg)

In the top row, the orchestrator reads service A's reply and sends the next command. In the bottom row, a broker carries the event and service B decides on its own to credit Bob. Orchestration keeps the workflow in one place but needs a durable orchestrator; choreography spreads it across event handlers, which gets hard to follow as the flow grows.

Orchestration suits a transfer. In Java, the whole decision logic fits in one small class. Each `Step` is a remote call that reuses one idempotency key on every retry, and `SagaLog` is a durable table:

```java
enum Outcome { DONE, REJECTED, UNKNOWN }        // UNKNOWN: the call timed out

interface Step { Outcome call(String transferId); }   // same key on every retry
interface SagaLog { void record(String transferId, String state); }  // durable

record TransferSaga(Step debit, Step credit, Step settleCredit, Step refund, SagaLog log) {

    /** Safe to call again after a crash, because every step is idempotent. */
    String run(String id) {
        Outcome debited;
        do { debited = debit.call(id); } while (debited == Outcome.UNKNOWN);
        if (debited == Outcome.REJECTED) return finish(id, "REJECTED");
        log.record(id, "DEBITED");
        Outcome credited = credit.call(id);
        while (credited == Outcome.UNKNOWN) credited = settleCredit.call(id);
        if (credited == Outcome.DONE) return finish(id, "COMPLETED");
        while (refund.call(id) != Outcome.DONE) { /* back off, then retry */ }
        return finish(id, "COMPENSATED");
    }

    private String finish(String id, String state) { log.record(id, state); return state; }
}
```

A timed-out credit never goes straight to `refund`; it goes through `settleCredit`. The next section explains why.

## 7. Timeouts and retries: make each step safe to repeat

Suppose service B credits Bob, but its reply is lost. The orchestrator sees a timeout. Refunding Alice now would leave her $10 and Bob $6: the saga would create a dollar. **A timeout means “unknown”, not “no”.**

![saga-timeout-unknown.svg](images/saga-timeout-unknown.svg)

In both upper panels the orchestrator sees the same timeout, but Bob's balance differs. The settle step below them turns “unknown” into an answer that is safe to act on.

### Record each step once

A step is **idempotent** if running it twice has the same effect as once. Give each step a stable **idempotency key**, here `tr-42` plus `credit`, and let each database remember its keys:

```sql
CREATE TABLE transfer_log (
    transfer_id text NOT NULL,
    step        text NOT NULL,     -- 'debit', 'credit', or 'refund'
    result      text NOT NULL,     -- 'done', 'rejected', or 'canceled'
    PRIMARY KEY (transfer_id, step)
);
```

Service B credits Bob and logs the result in one statement, so both commit or neither does:

```sql
-- Database B: credit Bob at most once for tr-42
WITH credit AS (
    UPDATE accounts SET balance = balance + 1.00
    WHERE  id = 'bob' AND status = 'open'
    RETURNING id
)
INSERT INTO transfer_log (transfer_id, step, result)
SELECT 'tr-42', 'credit',
       CASE WHEN EXISTS (SELECT 1 FROM credit) THEN 'done' ELSE 'rejected' END;
```

A repeated request hits the primary key with SQLSTATE `23505` (`unique_violation`), and PostgreSQL cancels the whole statement, `UPDATE` included. Service B then returns the recorded result. Rejections are recorded too, so a late copy cannot credit Bob after Alice's refund.

### Settle an unknown outcome before compensating

Asking “did the credit happen?” is not enough: with no record yet, the original request may still land after the refund. `settleCredit` closes the door instead:

```sql
-- Database B
INSERT INTO transfer_log (transfer_id, step, result)
VALUES ('tr-42', 'credit', 'canceled')
ON CONFLICT DO NOTHING;

SELECT result FROM transfer_log WHERE transfer_id = 'tr-42' AND step = 'credit';
```

`done` means the credit happened: complete, no refund. `canceled` or `rejected` means any late copy will hit the key, so refunding Alice is safe.

## 8. Hand off each step reliably: the outbox

Service A commits Alice's debit, then crashes before sending “debit done”. The **transactional outbox** closes this gap: service A writes the debit and the outgoing message, as an outbox row, in the same local transaction. A **relay** then publishes committed rows; see [Transactional Outbox](../Patterns.%20Transactional%20Outbox/Readme.md).

![saga-reliable-handoff.svg](images/saga-reliable-handoff.svg)

Read the figure left to right: one local commit holds the step key, the debit, and the event; the relay and broker deliver the event to an idempotent receiver. A relay that crashes after publishing publishes again, so receivers still need section 7's keys; on the receiving side the `transfer_log` key acts as a **transactional inbox**. A relay can poll the table or use **change data capture (CDC)**, reading the database's log, as Debezium's outbox event router does.

## 9. The point of no return and recovery

Microsoft's guidance sorts saga steps into three kinds:

- **Compensable:** can be undone. T1: C1 refunds it.
- **Pivot:** the point of no return. T2: once Bob is credited, the transfer must finish.
- **Retryable:** after the pivot, retried until it succeeds, never undone. Emailing Alice a receipt: an outage delays it but never reverses the transfer.

Put every check that can reject the operation before the pivot; a later business failure has no way out.

A saga is only as reliable as the process that finishes it. Store each transfer's state, step results, attempts, and last error; retry with growing delays, saving the next attempt time so a restart keeps the schedule. Alert on transfers pending too long, and reconcile states against `transfer_log` in both databases. When a recovery deadline passes, the transfer is **unresolved and needs a person**, not compensated. Carry `tr-42` through every message, log line, and trace.

## 10. Saga in practice

**Airbnb runs compensation-based workflows with Skipper, its embedded Java/Kotlin workflow engine, described in April 2026.** Skipper records progress so work resumes after a crash. Its `@Compensate` annotation pairs an action with an operation that counteracts it, and after a failure the engine runs the applicable compensations in reverse order, such as releasing inventory or refunding a charge. Airbnb does not call it a saga, but that is the mechanism. Skipper ran for over a year across **more than 15 use cases**, including payments and wallet workflows, peaking at **10,000 workflows per second** on DynamoDB.

AWS, Microsoft Azure, and Google Cloud all recommend considering a saga for operations across independent services when compensation and temporary inconsistency are acceptable. Engines such as Skipper and Apache Seata's saga mode run progress and retries, but **the team still writes each compensation**: no framework invents a refund policy.

## Advanced: Saga, TCC, and two-phase commit

In **Try-Confirm/Cancel (TCC)**, **Try** checks prerequisites and reserves resources; then **Confirm** finalizes every reservation, or **Cancel** releases them. Both TCC and saga commit locally early. The difference is the first write: the saga's Step 1 completes the debit, so a rejection needs a refund; TCC's Try only reserves, leaving Alice **$9 available and $1 reserved** until Confirm or Cancel. TCC moves every check before any final change.

![tcc-versus-saga.svg](images/tcc-versus-saga.svg)

The figure books a flight and hotel. In the left panel, TCC holds a seat and releases the hold if the hotel says no. In the right panel, the saga buys the seat and must cancel the purchase under its refund policy. A hotel that sells only immediately cannot join TCC: a `PENDING` row in your database reserves nothing. See [Try-Confirm/Cancel](../Transactions.%20Try-Confirm-Cancel/Readme.md#advanced-tcc-saga-and-two-phase-commit).

First ask: **can the rule you must protect stay inside one local transaction?**

| Approach | Choose it when |
| --- | --- |
| One local transaction | The data can live in one database |
| Two-phase commit | Participants support it and held locks are acceptable |
| TCC | Every participant can hold a reservation |
| Saga | The business accepts pending states and has real compensations |

The [Hotel Reservation System](../../system%20design/22.%20Hotel%20Reservation%20System/Readme.md) chapter keeps reservations and inventory in one database for that reason.

## Check your understanding

1. Why can one PostgreSQL transaction not move the dollar between the two databases?

   <details>
   <summary>Answer</summary>

   A connection works inside one database, so the transfer needs two commits, and a crash between them leaves it half done.

   </details>

2. Why does the plan have no C2?

   <details>
   <summary>Answer</summary>

   T2 is the last step: once it commits, nothing later can fail.

   </details>

3. After Step 1, what does a report that adds up all balances show?

   <details>
   <summary>Answer</summary>

   $14 instead of $15: the debit committed, but the credit has not happened yet.

   </details>

4. Does a client's own request timeout mean the transfer failed?

   <details>
   <summary>Answer</summary>

   No. It may be pending or completed; the client checks the status of `tr-42`.

   </details>

5. Alice gets a $20 deposit before the refund. Why does C1 add $1 instead of restoring $10?

   <details>
   <summary>Answer</summary>

   A compensation undoes an effect, not a snapshot. Restoring $10 would erase the deposit.

   </details>

6. Cashback is paid for a payment the saga later refunds. Is that a SQL dirty read?

   <details>
   <summary>Answer</summary>

   No. The data was committed locally but not final for the business: a saga-level dirty read.

   </details>

7. In the Java orchestrator, why does `UNKNOWN` lead to `settleCredit`, not `refund`?

   <details>
   <summary>Answer</summary>

   The credit may have committed with only the reply lost; refunding would create a dollar.

   </details>

8. How does `transfer_log` stop a retried credit from paying Bob twice?

   <details>
   <summary>Answer</summary>

   The retry hits the `('tr-42', 'credit')` key, and the error cancels the whole statement, balance update included.

   </details>

9. Why does `settleCredit` insert a `canceled` row instead of just asking?

   <details>
   <summary>Answer</summary>

   A late original request could land after the refund. The row makes it fail on the key.

   </details>

10. Why does an outbox still need idempotent receivers?

    <details>
    <summary>Answer</summary>

    The relay can publish, crash before recording it, and publish again.

    </details>

11. Which step is the pivot, and where must rejecting checks run?

    <details>
    <summary>Answer</summary>

    T2, Bob's credit. Every check that can reject must run before it.

    </details>

12. Does Skipper's `@Compensate` decide what a refund means?

    <details>
    <summary>Answer</summary>

    No. It pairs an action with a team-written compensation and runs them in reverse order after a failure.

    </details>

13. How does TCC's Try differ from the saga's Step 1?

    <details>
    <summary>Answer</summary>

    Try only reserves the dollar, and Cancel releases it. Step 1 completes the debit, so undoing it needs a refund.

    </details>

# Sources

The SQL walkthrough uses PostgreSQL 18.6.

- [Timofei Ivankov — Distributed transactions in microservices: from Saga to Two-Phase Commit (Habr, Russian)](https://habr.com/ru/articles/906484/)
- [Garcia-Molina and Salem — Sagas: definition, the guarantee of T1 … Tn or T1 … Tj, Cj … C1, and semantic compensation](https://www.cs.princeton.edu/techreports/1987/070.pdf)
- [Princeton — Sagas publication record: authors and 1987 date](https://www.cs.princeton.edu/research/techreps/598)
- [PostgreSQL 18 — Managing databases: one database per connection](https://www.postgresql.org/docs/18/manage-ag-overview.html)
- [PostgreSQL 18 — postgres_fdw: remote transactions committed separately, no two-phase commit](https://www.postgresql.org/docs/18/postgres-fdw.html)
- [PostgreSQL 18 — Numeric types: numeric for monetary amounts](https://www.postgresql.org/docs/18/datatype-numeric.html)
- [PostgreSQL 18 — UPDATE: the UPDATE count command tag](https://www.postgresql.org/docs/18/sql-update.html)
- [PostgreSQL 18 — Transactions tutorial: every statement runs inside a transaction](https://www.postgresql.org/docs/18/tutorial-transactions.html)
- [PostgreSQL 18 — WITH queries: data-modifying statements and RETURNING](https://www.postgresql.org/docs/18/queries-with.html)
- [PostgreSQL 18 — INSERT: ON CONFLICT DO NOTHING](https://www.postgresql.org/docs/18/sql-insert.html)
- [PostgreSQL 18 — Error codes: 23505 unique_violation](https://www.postgresql.org/docs/18/errcodes-appendix.html)
- [PostgreSQL 18 — Transaction isolation: no dirty reads and concurrent conditional updates](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL documentation — PREPARE TRANSACTION: prepared transactions hold locks until resolved](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
- [Microsoft Azure Architecture Center — Saga pattern: compensable, pivot, and retryable steps, anomalies, and countermeasures](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga)
- [Microsoft Azure Architecture Center — Compensating Transaction pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction)
- [Microsoft Azure — Retry pattern: transient failures, backoff, and retry limits](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)
- [Chris Richardson — Saga pattern: local commits, compensation, and lack of isolation](https://microservices.io/patterns/data/saga.html)
- [Chris Richardson — Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Chris Richardson — Idempotent Consumer: processed-message identities in the local transaction](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- [AWS Builders' Library — Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [AWS Prescriptive Guidance — Saga orchestration](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)
- [AWS Prescriptive Guidance — Saga choreography](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-choreography.html)
- [Debezium — Outbox event router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [Airbnb Engineering — Skipper: Java/Kotlin workflows, compensation, production use, and throughput (April 28, 2026)](https://medium.com/airbnb-engineering/skipper-building-airbnbs-embedded-workflow-engine-f6c34552146f)
- [AWS Prescriptive Guidance — Saga pattern: when to use it and the cost of compensation](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/saga-pattern.html)
- [AWS Decision Guides — Choosing a serverless service: Saga and orchestration](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-serverless-service.html)
- [Google Cloud — Workflows best practices: apply retries and the Saga pattern](https://docs.cloud.google.com/workflows/docs/best-practice#apply_retries_and_the_saga_pattern)
- [Apache Seata — Saga mode: orchestration, retries, and application-defined compensation](https://seata.apache.org/docs/user/mode/saga/)
- [Oracle MicroTx — Try-Confirm/Cancel: reservations and prerequisites for confirmation](https://docs.oracle.com/en/database/oracle/transaction-manager-for-microservices/24.2/tmmdg/tcc-transaction-model.html)
- [Transactions. Try-Confirm/Cancel — companion article](../Transactions.%20Try-Confirm-Cancel/Readme.md)
- [System Design — Digital Wallet: the same transfer across account partitions](../../system%20design/27.%20Digital%20Wallet/Readme.md)
- [System Design — Hotel Reservation System: data consistency among services](../../system%20design/22.%20Hotel%20Reservation%20System/Readme.md)
