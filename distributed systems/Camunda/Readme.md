# Camunda

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Camunda is a process orchestration platform: it drives a business process step by step across services and people, and remembers where each case is.** This article covers **Camunda 8** and its engine, **Zeebe**.

Why does that matter? An order must reserve stock, charge a card, and book delivery. If a crash hits halfway, Camunda knows which steps ran and what comes next.

1. [One order, one process](#1-one-order-one-process)
2. [Zeebe coordinates; workers do the work](#2-zeebe-coordinates-workers-do-the-work)
3. [Retries can charge twice](#3-retries-can-charge-twice)
4. [Undoing with compensation](#4-undoing-with-compensation)

## 1. One order, one process

You draw the steps in **BPMN** (Business Process Model and Notation), a diagram language. The diagram is the **process definition**, like a Java class. Each order that runs it is a **process instance**, like an object. **Variables** hold its data, such as `orderId` and `amount`.

- **Modeler** draws and deploys the diagram.
- **Tasklist** shows people their steps, such as approving a large order.
- **Operate** shows running instances and where they got stuck.

## 2. Zeebe coordinates; workers do the work

When an instance reaches a service task, Zeebe creates a **job** with a type, such as `charge-payment`. A **job worker**, code in your application, asks for jobs of that type, does the work, and reports complete or fail.

![camunda-architecture.svg](images/camunda-architecture.svg)

With the Camunda Spring Boot Starter, a worker feels like `@KafkaListener`: Spring calls your method per job and completes it on return.

```java
@JobWorker(type = "charge-payment")
public void charge(@Variable String orderId, @Variable BigDecimal amount) {
    // same ID on every attempt (see section 3)
    payments.charge("payment-" + orderId, amount);
}
```

Zeebe copies each instance's progress to several servers with [Raft](../Raft/Readme.md), so losing one server loses no orders.

## 3. Retries can charge twice

Suppose the worker charges the card, then crashes before reporting complete. When the job's activation timeout runs out, Zeebe hands it out again. Delivery is **at least once**, so your code can run twice for one job.

![camunda-retry.svg](images/camunda-retry.svg)

The fix is to make the action **idempotent**: doing it twice has the same effect as once. Send `payment-42` on every attempt and let the payment service skip IDs it has seen. A fresh ID per attempt would charge twice.

If the method throws, the job fails and its retry count drops by one; a timeout does not lower it. At zero retries Zeebe raises an **incident**, shown in Operate, and the instance waits for a person to fix it.

## 4. Undoing with compensation

Camunda cannot roll back a card charge. If delivery fails after payment, you model a **compensation** step, such as a refund, that cancels out the old action. This is the [Saga](../Transactions.%20Saga/Readme.md) pattern, run by an engine.

Use Camunda when a process spans services or waits for people; a call inside one service does not need it.

## Check your understanding

1. What is the difference between a process definition and a process instance?

   <details>
   <summary>Answer</summary>

   The definition is the BPMN diagram, like a class. An instance is one order running through it, like an object.

   </details>

2. Who calls the payment service: Zeebe or the job worker?

   <details>
   <summary>Answer</summary>

   The job worker. Zeebe only creates the job.

   </details>

3. A worker charges a card and crashes before reporting complete. What happens next, and what prevents a double charge?

   <details>
   <summary>Answer</summary>

   Zeebe gives the job out again after the timeout. Reusing the payment ID lets the payment service skip the repeat.

   </details>

4. Delivery fails after the card was charged. Can Camunda roll back the charge?

   <details>
   <summary>Answer</summary>

   No. You model a compensation step: a refund.

   </details>

# Sources

- [Camunda 8 overview and components](https://docs.camunda.io/docs/components/concepts/concepts-overview/)
- [Processes, BPMN, and variables](https://docs.camunda.io/docs/components/concepts/processes/)
- [Job workers, timeouts, and retries](https://docs.camunda.io/docs/components/concepts/job-workers/)
- [Camunda Spring Boot Starter: job workers](https://docs.camunda.io/docs/8.8/apis-tools/camunda-spring-boot-starter/configuration/)
- [Zeebe partitions](https://docs.camunda.io/docs/components/zeebe/technical-concepts/partitions/) and [clustering with Raft](https://docs.camunda.io/docs/components/zeebe/technical-concepts/clustering/)
- [Failure handling, idempotency, and Saga compensation](https://docs.camunda.io/docs/components/best-practices/development/dealing-with-problems-and-exceptions/)
- [BPMN compensation handlers](https://docs.camunda.io/docs/components/modeler/bpmn/compensation-handler/)
