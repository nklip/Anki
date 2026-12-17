# Chaos engineering

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Chaos engineering** uses controlled experiments to find out whether a system can still serve its users when something goes wrong. Suppose an online shop’s reviews service slows down. Will shoppers have to wait for the reviews just to see the price?

1. [What counts as a working page](#1-what-counts-as-a-working-page)
2. [A controlled slowdown](#2-a-controlled-slowdown)
3. [Why the price arrived late](#3-why-the-price-arrived-late)

## 1. What counts as a working page

The shop asks its catalog for the product name and price. At the same time, it asks another service for customer reviews. Shoppers can still see what’s for sale and how much it costs without the reviews.

The **steady state** describes normal behavior in measurable terms. Suppose the shop normally sends a page with the correct name and price within **one second** on at least **99 out of 100** visits each minute. A fast error page counts as a failure.

The team’s **hypothesis** is a prediction it can test. If reviews take two extra seconds on 10 visits out of 100, the shop will still meet its target because it can skip late reviews.

## 2. A controlled slowdown

The team sends the same mix of 100 simulated visits per minute to each of two copies of the shop. Once both copies meet the target, the team deliberately slows some calls for reviews. Introducing a problem this way is called **fault injection**.

The **control group** runs as usual. Only the **test group** gets the delay. Each clock below marks one visit with a delayed call for reviews.

![review-delay.svg](images/review-delay.svg)

Running both groups at once helps separate the effect of the delay from other changes. If both slow down, a shared problem could explain the result.

### How far could the fault spread?

The **blast radius** is the set of users and systems the experiment could affect. Even a small test could overload a database that real shoppers depend on. The team starts in an isolated test environment.

The test runs for at most five minutes. An automatic **stop condition** ends it early if either group falls below **95 successful visits** in a minute. Before trying a small share of real traffic, the team verifies that the alarm works and that it can remove the delay and restore service.

## 3. Why the price arrived late

Suppose the control group records **100 successes** in the first minute and the test group records **90**. That triggers the automatic stop. The team checks that both groups return to normal. All ten delayed visits eventually got the correct page, but each missed the one-second deadline.

The timing of one visit reveals why. The catalog answered in 0.2 seconds, yet the shop waited 2.1 seconds for reviews before sending anything. A **timeout** limits how long the shop waits for a reply. Compare the original wait with a 0.3-second timeout on reviews.

![review-timeout.svg](images/review-timeout.svg)

When the timeout expires, the shop already has the name and price. It can send the page without reviews. Keeping the essential part working while dropping an optional feature is called **graceful degradation**.

The team repeats the test with the same traffic and checks the logs to confirm that ten calls per minute still have the extra delay. If both groups now meet the target, that supports the fix under these conditions. A catalog outage is a different question. The shop can skip reviews, but it still needs the price.

### What Netflix measured

Netflix added 30 milliseconds to half the requests from its Subscriber service to its cache, a fast store for frequently used data. The team saw a change in **how many videos started playing each second**. That measurement connected a small internal delay to what viewers could do.

## Check your understanding

1. The shop returns an empty page in 0.1 seconds. Does that visit count as a success?

   <details>
   <summary>Answer</summary>

   No. A successful page must include the correct name and price within one second.

   </details>

2. The control group has 100 successes and the test group has 98 in one minute. Has the stop condition fired? Does the hypothesis hold?

   <details>
   <summary>Answer</summary>

   The automatic stop hasn’t fired because 98 is above 95. The result already contradicts the prediction of at least 99 successes.

   </details>

3. The catalog replies in 0.2 seconds and reviews take 2.1 seconds. Why can the shop send the page at 0.3 seconds after the fix?

   <details>
   <summary>Answer</summary>

   The calls start together. By the time the shop gives up waiting for reviews, it already has the name and price.

   </details>

4. Both groups pass on the next run, but the logs show that no calls were delayed. What did the team learn about the fix?

   <details>
   <summary>Answer</summary>

   The shop worked under normal conditions. The team still needs to test it with slow reviews.

   </details>

# Sources

- [Principles of Chaos Engineering](https://principlesofchaos.org/)
- [AWS Well-Architected Framework — Test resiliency using chaos engineering](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_testing_resiliency_failure_injection_resiliency.html)
- [AWS Well-Architected Framework — Implement graceful degradation](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_graceful_degradation.html)
- [Amazon Builders’ Library — Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Netflix TechBlog — Chaos Engineering Upgraded](https://netflixtechblog.com/chaos-engineering-upgraded-878d341f15fa)
