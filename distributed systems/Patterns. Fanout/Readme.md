# Patterns. Fanout

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**Fanout** happens when one event or request sends work to several destinations. When you place an order, the shop can use that one event to start a shipment, email your receipt, and update its sales figures.

1. [Message fanout](#1-message-fanout)
2. [Request fanout and fan-in](#2-request-fanout-and-fan-in)
3. [When to build a feed](#3-when-to-build-a-feed)
4. [How much work one order creates](#4-how-much-work-one-order-creates)

## 1. Message fanout

<a id="message-fanout-independent-reactions"></a>

After checkout, the order service publishes one message named `OrderPlaced`. The dispatcher sends a copy along each of the three arrows below. Each copy goes to a separate **queue**, where it waits until a worker is ready to process it.

![message-fanout.svg](images/message-fanout.svg)

This is **publish–subscribe**. Each interested service gets the event and works at its own pace. If email falls behind, shipping can still go ahead. Within the shipping queue, several workers can share the load because only one of them needs to handle each delivery.

## 2. Request fanout and fan-in

When a shopper opens a page, the page service asks three other services for the shopper’s profile, available inventory, and recommendations. Sending the calls out is **fanout**. Bringing their answers together to build one page is **fan-in**.

![request-fanout.svg](images/request-fanout.svg)

In the diagram, the calls start together and take 40, 50, and 180 milliseconds. If the page needs all three answers, it waits at least **180 milliseconds** for the slowest. The same calls in sequence would take 270 milliseconds. If recommendations are optional, the page can leave them out when they miss its deadline.

## 3. When to build a feed

Bob follows Alice and Dan. His home feed shows posts from both. When Alice publishes a post, should the system update Bob’s feed right away or assemble it when he opens it?

**Fanout on write.** Alice publishes post `P42`. Workers add its identifier to Bob’s and Cara’s feed lists. When Bob opens his feed, the list is ready and the service can load the posts. A million followers would mean a million list updates, even if few of them open their feeds.

![fanout-on-write.svg](images/fanout-on-write.svg)

**Fanout on read.** Alice’s post stays in her timeline, the list of posts she wrote. When Bob opens his feed, the service fetches recent posts from Alice’s and Dan’s timelines and merges them. Publishing takes less work, but Bob waits for that lookup and merge.

![fanout-on-read.svg](images/fanout-on-read.svg)

**Hybrid fanout** combines the two. Suppose Dan has millions of followers. Bob’s feed can use prepared entries for Alice and fetch Dan’s posts when Bob opens it. This saves millions of updates each time Dan posts, at the cost of merging the two lists when Bob reads.

![hybrid-fanout.svg](images/hybrid-fanout.svg)

## 4. How much work one order creates

The **fanout factor** counts how many destinations one input reaches. With 200 orders per second and three queues per order, the shop generates **600 message deliveries per second** before retries. Each queue receives 200. If email can handle only 150 per second, its backlog grows by 50 receipts every second.

A shipping worker could create a shipment record and then crash before confirming success. The queue may deliver the order again. If the shop enforces one shipment record per order ID, a retry can reuse the existing record. An operation is **idempotent** when repeating it has the same effect as doing it once.

## Check your understanding

1. Shipping and email both need every order. What would happen if they shared one queue?

   <details>
   <summary>Answer</summary>

   Each delivery would go to just one worker. Giving shipping and email separate queues lets both act on every order.

   </details>

2. In the page example, profile and inventory are ready after 50 milliseconds. Why might the page still be waiting?

   <details>
   <summary>Answer</summary>

   If recommendations are required, the page must wait for their 180-millisecond call too. The calls overlap, but all three still run.

   </details>

3. A musician posts to a million followers. Which feed strategy avoids a million list updates, and when does the work happen instead?

   <details>
   <summary>Answer</summary>

   Fanout on read stores the post in the musician’s timeline. Each reader’s feed fetches and merges it when that reader opens the feed. A hybrid can use this rule just for large accounts.

   </details>

4. The shop adds a fourth queue for fraud checks. At 200 orders per second, how much extra work does that add before retries?

   <details>
   <summary>Answer</summary>

   One extra delivery per order adds 200 deliveries per second, bringing the total to 800.

   </details>

# Sources

- [RabbitMQ — Publish/Subscribe](https://www.rabbitmq.com/tutorials/tutorial-three-python)
- [RabbitMQ — Reliability Guide](https://www.rabbitmq.com/docs/reliability)
- [Microsoft Azure Architecture Center — Gateway Aggregation pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-aggregation)
- [LinkedIn Engineering — FollowFeed and the choice between fanout on write and on read](https://www.linkedin.com/blog/engineering/feed/followfeed-linkedin-s-feed-made-faster-and-smarter)
- [Silberstein et al. — Feeding Frenzy: Selectively Materializing Users’ Event Feeds](https://sns.cs.princeton.edu/assets/papers/2010-sigmod-silberstein.pdf)
- [AWS Builders’ Library — Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/)
