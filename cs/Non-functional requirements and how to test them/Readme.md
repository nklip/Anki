# Non-functional requirements and how to test them

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Functional requirements say what a system must do. Non-functional requirements say how well it must do it: how fast, how reliably, how securely, and how easily people can use it.** A product search that returns the right result after 20 seconds is correct and still useless.

Why care? Many production incidents are not wrong answers. They are right answers that arrive too slowly, stop arriving under load, or vanish when a server dies. Unit tests miss them, because they send one request at a time to a healthy system. Non-functional testing recreates the load and the failures on purpose.

The article follows one running example, **product lookup in an online shop**. It defines the requirement, makes it measurable, then tests performance, resilience, and recovery, and ends with what Netflix, Shopify, and Cloudflare learned. Numbers outside those company examples are **invented for illustration**.

1. [Functional versus non-functional requirements](#1-functional-versus-non-functional-requirements)
2. [Make the requirement measurable](#2-make-the-requirement-measurable)
3. [Match the quality to the test](#3-match-the-quality-to-the-test)
4. [Performance testing: choose the right workload](#4-performance-testing-choose-the-right-workload)
5. [Resilience testing: verify the customer outcome during failure](#5-resilience-testing-verify-the-customer-outcome-during-failure)
6. [Recovery testing: separate downtime from data loss](#6-recovery-testing-separate-downtime-from-data-loss)
7. [Production examples: what companies actually tested](#7-production-examples-what-companies-actually-tested)
8. [Keep evidence useful after release](#8-keep-evidence-useful-after-release)

## 1. Functional versus non-functional requirements

A **functional requirement** describes a behavior: given this input, what must come back? "Looking up product `42` returns product `42` and its stored price."

A **non-functional requirement (NFR)**, also called a **quality attribute**, describes how well that behavior must work under stated conditions. "At 500 lookups per second, 95% of lookups finish within 300 ms."

In the figure, the left box asks *what* must come back for the same lookup, and the right box asks *how fast* under a stated load. Each has its own test.

![functional-vs-non-functional.svg](images/functional-vs-non-functional.svg)

**The line is blurry.** "A customer cannot open another customer's order" is a functional rule that an ordinary integration test checks, yet it serves a quality goal, confidentiality. That is why much of security testing is functional testing.

A requirement states the outcome, not the solution. "Use a cache" is a design decision; "answer 95% of lookups within 300 ms" is the requirement, and a cache is one way to meet it.

## 2. Make the requirement measurable

"Fast" cannot pass or fail. To turn "product lookup must be fast" into an **acceptance criterion**, a condition a test can pass or fail, answer five questions:

- **Which operation?** One product lookup by ID.
- **Under what conditions?** 500 lookups per second against a one-million-product catalog, after a warm-up.
- **Measured how?** Request duration as the client sees it, summarized as p95.
- **What limit?** p95 at most 300 ms, and at least 99.9% of lookups return the right product.
- **Over what window?** 30 minutes.

Four terms make it precise:

- **Latency** (or *duration*) is how long one request takes. **p95**, the 95th percentile, is the time that 95% of requests finish within. An average hides the slow tail: if 90% of requests take 50 ms and 10% take a second, the average is about 150 ms, while p95 shows the full second. See the [p50 vs p95](../p50%20vs%20p95/Readme.md) card.
- The **arrival rate** is how many requests you send per second; **throughput** is how many the system completes. Once the system falls behind, they differ, so sending 500 per second does not prove 500 succeed.
- A fresh service is slow: caches are empty and connections are not open yet. A **warm-up** of realistic traffic gets this out of the way before you measure.
- The **load generator**, the tool that sends test traffic, can fall behind too. The requirement must also say "it sent every request it scheduled."

### SLI, SLO, and error budget

Production uses the same idea with standard names. A **service level indicator (SLI)** measures how well users are served, such as the share of successful requests. A **service level objective (SLO)** is its target over a window, and the **error budget** is the failure the target still allows. A **service level agreement (SLA)** is different: a contract that pays customers when service falls short.

```text
success SLI  = successful eligible requests / all eligible requests
example SLO  = success SLI >= 99.9% over a rolling 30 days
error budget = 0.1% of eligible requests in that window
```

In 1,000,000 requests, a 99.9% SLO allows 1,000 failures. That is "43 minutes a month" only if traffic is even; ten minutes of failures at peak can burn more budget than an hour at 3 a.m. When the budget runs out, Google's SRE Workbook describes policies such as freezing feature launches until the service recovers. A 30-minute load test cannot prove a 30-day SLO; only production measurement can.

## 3. Match the quality to the test

NFR testing is broader than load testing. Each quality needs its own evidence:

| Quality | Example acceptance criterion | How to test it |
| --- | --- | --- |
| **Performance** | p95 ≤ 300 ms, 99.9% correct at 500 lookups/s | Load test at that workload ([§4](#4-performance-testing-choose-the-right-workload)) |
| **Scalability** | Double the instances, get ≥ 1.7× throughput | The same load test on both sizes |
| **Availability** | 99.9% of lookups succeed over 30 days | Measure the SLI in production |
| **Resilience** | Losing one instance under load keeps 99.9% success | Fault injection while traffic flows ([§5](#5-resilience-testing-verify-the-customer-outcome-during-failure)) |
| **Durability** | No acknowledged order is lost after a node failure | Compare an independent log of acknowledged writes with what survives |
| **Recoverability** | Back within 15 min, losing ≤ 5 min of data | Recovery drill from a real backup ([§6](#6-recovery-testing-separate-downtime-from-data-loss)) |
| **Security** | Every role-and-resource pair is enforced | Integration tests for allowed and denied pairs, plus penetration testing |
| **Accessibility and usability** | Checkout meets WCAG 2.2 level AA; 9 of 10 participants finish unaided | Accessibility tools plus human review; observed usability sessions |

An automated accessibility scan alone cannot show conformance to the Web Content Accessibility Guidelines (WCAG); people must review the pages too.

## 4. Performance testing: choose the right workload

In this layout, the "Load generator" sends the requests. Its "Client evidence" decides whether the run met the target. The service's own **telemetry** (processor, memory, connections), in "Service evidence", explains what limited it.

![load-test-evidence.svg](images/load-test-evidence.svg)

Different traffic shapes answer different questions. Durations are rough guides from the k6 documentation, which calls the expected-load test an "average-load" test:

| Test | Workload | Question it answers |
| --- | --- | --- |
| Smoke | A handful of requests; seconds or minutes | Does the test itself work (script, data, endpoint) before a big run? |
| Expected-load | Normal or agreed peak traffic; 5–60 minutes | Does the system meet its targets at the expected traffic? |
| Stress / breakpoint | Above the expected load, 5–60 minutes; a breakpoint test keeps increasing it until something fails | What fails first, and where is the limit? |
| Spike | A sudden, short burst, then back to normal; a few minutes | Does the system survive the burst and return to normal? |
| Soak | Normal load for hours | Does anything slowly get worse, such as memory use or queue length? |

Read each panel below as load (up) over time (right). The dashed line is the expected load, so you can see which tests stay under it, hold at it, or go above it.

![load-test-profiles.svg](images/load-test-profiles.svg)

**Open versus closed workload.** In a **closed** model, a fixed number of **virtual users (VUs)** each send a request, wait for the answer, then send the next. When the service slows, they send less, so load drops exactly when the system struggles. In an **open** model, requests start on a schedule, such as 500 per second, whatever happened to earlier ones, the way independent shoppers arrive. Use an open model when the requirement is an arrival rate.

### A k6 acceptance-test template

**k6** is an open-source load-testing tool scripted in JavaScript. This script turns the §2 requirement into an open-model test, assuming `/products/42` returns JSON with `id: 42`:

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    catalog: {
      executor: 'constant-arrival-rate', // open model
      rate: 500, timeUnit: '1s', duration: '30m',
      preAllocatedVUs: 500, maxVUs: 1500,
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<=300'],   // p95 at most 300 ms
    checks: ['rate>=0.999'],             // 99.9% correct
    dropped_iterations: ['count==0'],    // every request was sent
  },
};

export default function () {
  const res = http.get(`${__ENV.BASE_URL}/products/42`, { timeout: '2s' });
  let correct = false;
  try { correct = res.status === 200 && res.json().id === 42; } catch {}
  check(correct, { 'expected product returned': v => v });
}
```

Run it after the warm-up with `k6 run -e BASE_URL=http://127.0.0.1:8080 catalog.js`. Three things trip up first-time users:

1. **A failed check does not fail the run.** k6 only counts it. **Thresholds** decide pass or fail, and a failed threshold gives a nonzero exit code that a CI pipeline treats as failure.
2. **VUs are workers, not users.** Each runs one request at a time, so you need about *rate × response time*: 100 VUs at 0.2 s, 1,000 if responses slow to 2 s. When all are busy, k6 counts the skipped start in `dropped_iterations`; above zero means 500 per second was never applied.
3. **Look at results over time.** One terrible minute is about 3% of a 30-minute run, small enough to hide in the slowest 5% that p95 ignores.

## 5. Resilience testing: verify the customer outcome during failure

**Fault injection** means breaking something on purpose, such as stopping an instance or delaying a dependency. Netflix calls running such controlled experiments **chaos engineering**.

Here one of two instances stops while traffic keeps flowing. The red dashed arrow shows requests the load balancer still sends to the crossed-out "Instance A" because it has not noticed yet; they may fail. The solid arrows show the surviving path through "Instance B serves requests" to the database.

![failure-under-load.svg](images/failure-under-load.svg)

A load balancer such as AWS's Application Load Balancer notices through **health checks**, small test requests sent at an interval, and stops routing only after several fail in a row. With a 10-second interval and three failures required, A keeps getting traffic for about 30 seconds.

Write the hypothesis first: "Stopping one of two instances at 500 lookups per second keeps 99.9% success." It demands that B carry all 500 per second alone, the *surviving capacity* in the subtitle. Measure before, during, and after the failure. In production, limit how many users the experiment can affect (its **blast radius**) and know how to stop it. Each failure, such as a crash, a slow dependency, or a lost data center, needs its own experiment.

## 6. Recovery testing: separate downtime from data loss

The **recovery point objective (RPO)** is how much recent data you can afford to lose, counted back from the failure. The **recovery time objective (RTO)** is how long the service can be down, counted forward.

Read the timeline from the crossed-out server at 10:00. Look left: data is complete only through 09:57, so 3 minutes of writes are lost, within the 5-minute RPO. Look right: users work again at 10:12, so recovery took 12 minutes, within the 15-minute RTO.

![recovery-objectives.svg](images/recovery-objectives.svg)

Test restoring, not just backing up. Restore a real backup into an isolated environment, run customer operations, and compare the data with an independent log of acknowledged writes. Time the whole path, including detection and decisions.

An RPO of zero is a different promise. Backups every 5 minutes can lose up to 5 minutes of writes, so zero loss needs each write stored durably *before* the customer is told it was saved: the durability row in [§3](#3-match-the-quality-to-the-test).

## 7. Production examples: what companies actually tested

These past reports show what each team tested then.

### 7.1. Netflix: dependency latency and customer engagement — 2015

Netflix judged health by video plays starting per second, a number customers feel. Engineers added 30 ms of latency to calls from the Subscriber service to its cache, first for 20% of that traffic, then 50%. At 50%, plays moved noticeably off their normal pattern, disproving the hypothesis. After fixes, later experiments confirmed Subscriber was more resilient. **Lesson:** measure the customer outcome, grow the blast radius step by step, and rerun to prove the fix.

### 7.2. Shopify: full-scale holiday rehearsals — report published January 2023

Before Black Friday/Cyber Monday, Shopify scaled to holiday deployment sizes and generated browsing, buying, and flash-sale traffic. Some problems appeared before any test traffic arrived: each new instance opened its own connections, so more Storefront Renderer instances overloaded an upstream application even at idle. **Lesson:** rehearse the deployment size as well as the request rate.

### 7.3. Cloudflare: an outage exposed gaps in recovery assumptions — November 2023

Cloudflare ran its **control plane**, the dashboard and APIs customers use to manage settings, in three data centers near Hillsboro, Oregon, designed so any two could carry it. On November 2, 2023, the largest lost all power. Customer traffic kept flowing, but settings could not be changed for a time, and some services stayed down until November 4. The two healthy facilities could not fully take over, because some services depended on systems that ran only in the failed one. Cloudflare had never tested losing that whole facility. **Lesson:** an architecture diagram is not a recovery test; remove the real dependency and watch the customer journey.

## 8. Keep evidence useful after release

Store each result with its conditions: workload, software revision, data size, and window. Run small correctness tests on every change, performance comparisons on a stable environment, and larger load or recovery drills on a schedule. When an incident exposes a missing condition, update the requirement and its test together.

Keep asking: **what must the user be able to do, under which conditions, and what evidence shows it holds?**

## Check your understanding

1. "A customer cannot open another customer's order." Functional or non-functional?

   <details>
   <summary>Answer</summary>

   Functional: an integration test checks that the request is refused. It serves a quality goal, confidentiality, which is why much security testing is functional.

   </details>

2. A test sends 500 requests per second and reports p95 = 250 ms. Why is that not yet proof that the system handles 500 per second?

   <details>
   <summary>Answer</summary>

   Sending is not completing. Count correct completions, and check that the generator dropped no scheduled requests.

   </details>

3. Why is "43 minutes of downtime a month" a risky reading of a 99.9% SLO?

   <details>
   <summary>Answer</summary>

   The budget is 0.1% of requests, not minutes. A minute of failures at peak burns more budget than a minute at night.

   </details>

4. Which quality does losing one instance under load test, and which does "no acknowledged order is lost" describe?

   <details>
   <summary>Answer</summary>

   Resilience, tested by fault injection; and durability, tested by comparing a log of acknowledged writes with what survives.

   </details>

5. Name the test: (a) does the script work, (b) does memory slowly grow, (c) where is the limit, (d) can we survive a sudden burst?

   <details>
   <summary>Answer</summary>

   (a) Smoke, (b) Soak, (c) Stress / breakpoint, (d) Spike. The Expected-load test checks targets at normal peak traffic.

   </details>

6. Why can a closed workload hide overload, and why does a failed k6 check alone not fail the run?

   <details>
   <summary>Answer</summary>

   Closed-model users wait for each answer, so they send less when the service slows. k6 only counts failed checks; a threshold fails the run.

   </details>

7. You stop instance A of two. What must be true of instance B, and why do some requests still fail?

   <details>
   <summary>Answer</summary>

   B must handle all 500 lookups per second alone. Requests fail until enough health checks in a row tell the load balancer A is gone.

   </details>

8. Data is complete through 09:57, the failure is at 10:00, service returns at 10:12. Which interval goes with the RPO and which with the RTO?

   <details>
   <summary>Answer</summary>

   RPO: 09:57 to 10:00, 3 minutes of lost data. RTO: 10:00 to 10:12, 12 minutes down.

   </details>

9. What went wrong when Shopify scaled up before sending test load?

   <details>
   <summary>Answer</summary>

   Extra instances opened extra connections that overloaded upstream services even at idle. Rehearse the deployment size, not just the request rate.

   </details>

10. Why store the software revision and workload with a load-test result?

    <details>
    <summary>Answer</summary>

    Without its conditions, nobody can repeat the test or compare it with the next run.

    </details>

# Sources

- [SEBoK — Non-functional requirements](https://sebokwiki.org/wiki/Non-Functional_Requirements_(glossary))
- [Google SRE Workbook — SLIs, SLOs, and error budgets](https://sre.google/workbook/implementing-slos/)
- [Grafana k6 — Load test types](https://grafana.com/docs/k6/latest/testing-guides/test-types/)
- [Grafana k6 — Open versus closed workload models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)
- [Grafana k6 — Constant-arrival-rate executor](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/)
- [Grafana k6 — Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)
- [AWS — Application Load Balancer health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [AWS Well-Architected — RTO and RPO](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html)
- [W3C WAI — Evaluating accessibility](https://www.w3.org/WAI/test-evaluate/)
- [Netflix TechBlog — Chaos Engineering Upgraded, 2015](https://netflixtechblog.com/chaos-engineering-upgraded-878d341f15fa)
- [Shopify Engineering — Performance Testing At Scale, 2023](https://shopify.engineering/scale-performance-testing)
- [Cloudflare — Control plane outage postmortem, 2023](https://blog.cloudflare.com/post-mortem-on-cloudflare-control-plane-and-analytics-outage/)
