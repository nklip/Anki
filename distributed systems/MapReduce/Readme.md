# MapReduce

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

**MapReduce is a programming model for processing large datasets in parallel.** You write two functions. `map` handles one input at a time and `reduce` combines related results.

Suppose you want to count how often each word appears in a million documents. You can split the reading by **document**, but you need totals by **word**. If two computers both see `cat`, how do you get one count?

1. [Counting words in two documents](#1-counting-words-in-two-documents)
2. [What changes at scale](#2-what-changes-at-scale)
3. [Where MapReduce fits](#3-where-mapreduce-fits)

## 1. Counting words in two documents

Start with two documents, A (`cat dog`) and B (`cat cat`). Each is one input **record**. The software that runs your two functions is called the **framework**. It groups the output of `map` for `reduce`.

### Step 1 — Map each word to a count of one

![mapreduce-map.svg](images/mapreduce-map.svg)

Each row shows a **mapper** running `map` on one document. Our function produces a pair for every word it sees. In `(cat, 1)`, the **key** `cat` names the word to count. The **value** `1` means “I saw it once.”

Mapper B produces `(cat, 1)` twice. Each mapper needs only its own document, so both can run at once.

### Step 2 — Shuffle and group by word

![mapreduce-shuffle.svg](images/mapreduce-shuffle.svg)

Follow the orange arrows. Mapper A saw `cat` once and mapper B saw it twice. During the **shuffle**, the framework routes pairs with the same key to the same **reducer**, which runs `reduce`.

The pairs are now grouped by **word**. `cat` has `[1, 1, 1]` and `dog` has `[1]`. All four values are still there. The sum comes next.

### Step 3 — Reduce each group to a total

![mapreduce-reduce.svg](images/mapreduce-reduce.svg)

Each row now shows one call to `reduce`. It receives a word and all its counts across both documents. For `cat`, our function adds `1 + 1 + 1` and writes `(cat, 3)`. For `dog`, the single `1` gives `(dog, 1)`.

## 2. What changes at scale

The Apache Hadoop framework splits a **job** (the whole word count) into **tasks**. It distributes them across a **cluster**, a group of computers working together.

Hadoop can run a map task where its input is stored. If a computer fails, Hadoop can retry the task elsewhere. If the task also updates a counter in a separate database, a retry could add the same count twice.

Reducers can work in parallel. Each can handle many words, but all counts for a common word like `the` go to one reducer. That can slow the whole job.

Mappers can send less data by adding up counts before the shuffle. Mapper B could send `(cat, 2)` and the reducer would still get `1 + 2 = 3`.

## 3. Where MapReduce fits

Hadoop MapReduce suits **batch processing**, where one job handles a fixed set of data. It can count requests per page in yesterday's logs. Network transfers and disk writes make a job per request costly.

- **Amazon EMR** (formerly Elastic MapReduce) can run Hadoop jobs on a managed cluster.
- **Apache CouchDB** uses map and reduce in database views to keep totals such as comments per post up to date.
- **Google** used MapReduce to build its web search index. For a simple index, `map` pairs each word with its document name. Then `reduce` lists distinct names, giving `[A, B]` for `cat`.

## Check your understanding

1. Add a third document, `dog cat dog`. With one pair per occurrence, what values reach `reduce` for `dog`?

   <details>
   <summary>Answer</summary>

   `[1, 1, 1]`. A contributes one and the new document contributes two.

   </details>

2. Why can mapper B send `(cat, 2)` in place of two `(cat, 1)` pairs?

   <details>
   <summary>Answer</summary>

   `1 + 2` gives the same total as `1 + 1 + 1` with one fewer pair to send.

   </details>

3. To count requests per page, what pair should `map` produce for a request to `/help`?

   <details>
   <summary>Answer</summary>

   `(/help, 1)`. The page is the key because each page needs its own total.

   </details>

# Sources

- [Jeffrey Dean and Sanjay Ghemawat, *MapReduce: Simplified Data Processing on Large Clusters* (2004)](https://storage.googleapis.com/gweb-research2023-media/pubtools/4449.pdf)
- [Apache Hadoop MapReduce Tutorial](https://hadoop.apache.org/docs/current/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html)
- [What is Amazon EMR?](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)
- [Amazon EMR architecture and service layers](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-overview-arch.html)
- [Apache CouchDB — Introduction to Views](https://docs.couchdb.org/en/latest/ddocs/views/intro.html)
