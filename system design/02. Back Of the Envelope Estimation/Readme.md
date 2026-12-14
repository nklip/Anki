# Chapter 2: Back-of-the-Envelope Estimation
<sub>[Back to System Design](../Readme.md#content)</sub>

## Introduction

Back-of-the-envelope estimation is a crucial skill in system design interviews. It involves making quick, rough calculations to assess a system’s capacity or performance. Google Senior Fellow Jeff Dean recommends using thought experiments and common performance benchmarks to judge whether a design will meet its requirements.

This chapter introduces key concepts and shows how to estimate Twitter’s traffic and storage needs.

## Section 1: Key Concepts

### Powers of Two

The table pairs powers of two with approximate storage values to help you estimate storage and bandwidth needs.

![power-of-two.svg](images/power-of-two.svg)

### Latency Numbers Every Programmer Should Know

Latency is the time it takes to complete an operation.

| Operation | Latency (2020) |
|-----------|----------------|
| L1 cache access | 0.5 ns |
| L2 cache access | 7 ns |
| Main memory access | 100 ns |
| Random read from a solid-state drive (SSD) | 150 µs |
| Random seek on a hard disk drive (HDD) | 10 ms |
| Round trip within a data center | 500 µs |
| Round trip between regions | 150 ms |

**Key Insights**

- Accessing memory is faster than accessing a disk.
- Avoid disk seeks whenever possible.
- To save bandwidth, compress data before sending it over the internet.

### Availability Numbers

High availability (HA) minimizes downtime. Availability is often expressed in **nines**. The list below shows the approximate annual downtime for each level.

- **99% (two nines)** — 3.65 days
- **99.9% (three nines)** — 8.8 hours
- **99.99% (four nines)** — 52 minutes
- **99.999% (five nines)** — 5.3 minutes
- **99.9999% (six nines)** — 31.56 seconds

Cloud providers such as Amazon, Google, and Microsoft offer service level agreements (SLAs) with availability targets of **99.9% or higher**.

## Section 2: Estimating Twitter’s Queries per Second (QPS) and Storage Requirements

### Assumptions

- Twitter has **300 million monthly active users (MAU)**.
- On any given day, **50%** of these users are active.
- On average, each active user posts **2 tweets per day**.
- **10% of tweets** contain media.
- Twitter retains data for **5 years**.

### Estimates

1. **Queries per second (QPS)**
   - Daily active users (DAU) = 300 million × 50% = 150 million
   - Average QPS for posting tweets = 150 million × 2 tweets ÷ (24 hours × 3,600 seconds per hour) ≈ 3,500
   - Peak QPS ≈ 2 × 3,500 = 7,000

2. **Media storage**
   - **Size of each tweet component**
     - `tweet_id`: 64 bytes
     - `text`: 140 bytes
     - `media`: 1 MB
   - **Daily media storage** = 150 million × 2 × 10% × 1 MB = 30 TB
   - **Media storage over five years** = 30 TB × 365 × 5 ≈ 55 PB

## Section 3: Tips for Effective Estimation

### 1. Round Numbers to Simplify Calculations

Focus on the estimation process. For example, you can approximate 99,987 ÷ 9.1 by calculating 100,000 ÷ 10 = 10,000.

### 2. Write Down Your Assumptions

Document your assumptions clearly for future reference.

### 3. Include Units

To avoid ambiguity, write `5 MB` instead of `5`.

### 4. Common Estimation Scenarios

- **QPS** — Estimate how many queries the system handles per second.
- **Peak QPS** — Account for traffic spikes.
- **Storage requirements** — Estimate how much data you need to store.
- **Cache requirements** — Estimate how much memory the cache needs.
- **Number of servers** — Calculate how many servers you need to handle the workload.

# Sources

- [Google Pro Tip: Use Back-of-the-Envelope Calculations to Choose the Best Design](http://highscalability.com/blog/2011/1/26/google-pro-tip-use-back-of-the-envelope-calculations-to-choo.html)
- [The System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Latency Numbers Every Programmer Should Know](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
- [AWS Compute Service Level Agreement](https://aws.amazon.com/compute/sla/)
- [Google Compute Engine Service Level Agreement](https://cloud.google.com/compute/sla)
- [SLA Summary for Azure Services](https://azure.microsoft.com/en-us/support/legal/sla/summary/)
