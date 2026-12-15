# Recovery point objective

<sub>[Back to Computer Science](../Readme.md#content)</sub>

The **recovery point objective (RPO)** sets a limit on how much recent data a business can afford to lose. It’s measured in time, counting backward from the moment a system fails.

## A five-minute RPO

An online shop’s order database fails at **10:00** and checkout stops. With a **5-minute RPO**, the shop must be able to recover every order placed through **09:55**. The dashed line marks that cutoff. Orders placed during the orange part of each timeline could be missing after recovery.

![recovery-point-objective.svg](images/recovery-point-objective.svg)

- If the shop recovers all orders through **09:57**, the **3-minute gap** meets the target. An order from 09:58 could still be missing.
- If the shop can recover orders only through **09:53**, the **7-minute gap** exceeds the limit. Even an order from 09:54 could be lost.

## What if checkout reopens at 10:18?

With orders through 09:57, the shop still meets its RPO. Only **3 minutes** of orders are at risk, even though checkout was down for **18 minutes**. The **recovery time objective (RTO)** sets a separate limit on downtime.

# Sources

- [Google Cloud — Disaster recovery planning guide](https://docs.cloud.google.com/architecture/dr-scenarios-planning-guide)
- [AWS Well-Architected — Define recovery objectives for downtime and data loss](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html)
