# Recovery time objective

<sub>[Back to Computer Science](../Readme.md#content)</sub>

The **recovery time objective (RTO)** is the maximum downtime a business can tolerate for a service in a single outage. Measure actual downtime from the start of the outage until users can complete the affected task again.

## Did checkout recover in time?

An online shop’s checkout fails at **10:00**. Its **15-minute RTO** means customers must be able to place orders again by **10:15**. The top bracket shows those 15 minutes. The bottom bracket starts when the team gets the alert at **10:05**, with only 10 minutes left.

![checkout-recovery.svg](images/checkout-recovery.svg)

Checkout works again at **10:18**. The team needed 13 minutes after the alert, but customers couldn’t place orders for **18 minutes**. The shop **missed its RTO by 3 minutes**.

### What if no orders were lost?

The shop still missed its RTO. A separate **recovery point objective (RPO)** sets how many minutes of recent orders the shop can afford to lose.

# Sources

- [AWS Well-Architected Framework — Define recovery objectives for downtime and data loss](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html)
- [AWS — How detection time affects disaster recovery](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/detection.html)
