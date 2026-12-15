# Markov table

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A Markov table shows how likely each next state is, given the current one.** A **state** is the information used for that prediction, such as today’s weather or the last word you typed.

We’ll read a weather forecast, then build a program that learns from three sentences and writes a fourth.

1. [Reading a weather table](#1-reading-a-weather-table)
2. [Building a word generator](#2-building-a-word-generator)
3. [How a new sentence appears](#3-how-a-new-sentence-appears)
4. [What changes with more context](#4-what-changes-with-more-context)
5. [The generator in Python](#5-the-generator-in-python)

## 1. Reading a weather table

It’s sunny today. What’s the chance of rain tomorrow? Follow today’s `Sunny` row to tomorrow’s `Rainy` column.

![markov-table-reading.svg](images/markov-table-reading.svg)

The highlighted `0.3` means a **30% chance of rain tomorrow**. The only other possibility here is another sunny day, at 70%. Each complete row covers all outcomes, so it adds up to `1` (100%).

A **transition** is one step from the current state to the next. Even `Sunny → Sunny` counts. The table is called a **transition matrix**. Check the labels, since some books put the current state in columns.

In `P(Rainy | Sunny)`, `P` means probability and `|` means “given.” **Read the right side first** to find today’s row. Reversing the order changes the question. `P(Sunny | Rainy) = 0.4` gives a 40% chance of sun after a rainy day.

What if it rained yesterday? With sun today, this model still predicts a 30% chance of rain. That’s the **Markov assumption**. Once we know the current state, earlier history adds no information about the next one. A sequence of states following this rule is a **Markov chain**.

## 2. Building a word generator

Now the current word selects the row. What word might come next? Our training text, or **corpus**, has three sentences.

```text
i like tea
i like coffee
you like tea
```

Add `<s>` at the start of each sentence so we can count which words come first. Add `</s>` at the end so the program knows when to stop. Each word or marker is one **token**, a unit the program reads.

### Step 1 — Count neighboring pairs

![markov-table-1-count.svg](images/markov-table-1-count.svg)

Each pair of adjacent tokens is a **bigram**. The first sentence gives us four overlapping pairs.

```text
<s> → i      i → like      like → tea      tea → </s>
```

Count each sentence separately. Look just after each `like` in the diagram. You’ll find `tea`, `coffee`, then `tea` again. Count both occurrences of `tea`.

### Step 2 — Turn counts into probabilities

![markov-table-2-normalize.svg](images/markov-table-2-normalize.svg)

**Divide each count by its row total.** This is called *normalizing* the row. Tea gets twice the space on the bar because its count is twice as high.

```text
P(tea | like)    = 2 / (2 + 1) = 2/3
P(coffee | like) = 1 / (2 + 1) = 1/3
```

Why divide by 3 when there are 12 pairs in all?

- Among **all 12 pairs**, 2 are `like → tea`. That’s `2/12`.
- Among **the 3 pairs starting with `like`**, 2 end in `tea`. That’s `2/3`, the chance we need.

Here are all six rows. Unlisted choices have probability zero in this model.

| Current token | What followed it | Next token and chance |
|---|---|---|
| `<s>` | `i`, `i`, `you` | `i` (2/3), `you` (1/3) |
| `i` | `like`, `like` | `like` (1) |
| `you` | `like` | `like` (1) |
| `like` | `tea`, `coffee`, `tea` | `tea` (2/3), `coffee` (1/3) |
| `tea` | `</s>`, `</s>` | `</s>` (1) |
| `coffee` | `</s>` | `</s>` (1) |

Both occurrences of `i` lead to `like`, so `P(like | i) = 2/2 = 1`. Generation stops at `</s>`, so we never need its row.

### Step 3 — Choose a word and move to its row

![markov-table-3-sample.svg](images/markov-table-3-sample.svg)

**Sampling** means choosing at random according to a row’s probabilities. Pick a point along the bar with every position equally likely. The first two thirds belong to `tea`. The draw of `0.80` lands in the last third, so we choose `coffee`.

Follow the arrows from `<s>`. Draw a token from the current row. If it’s `</s>`, stop. Otherwise, print the word and use its row for the next draw. The table stays fixed.

| Row we use | Choice | Chance | Text so far |
|---|---|---:|---|
| `<s>` | `you` | 1/3 | `you` |
| `you` | `like` | 1 | `you like` |
| `like` | `coffee` | 1/3 | `you like coffee` |
| `coffee` | `</s>` | 1 | `you like coffee` |

**Greedy selection** always picks the most likely token. Here it produces `i like tea` every time.

## 3. How a new sentence appears

The only example starting with `you` was `you like tea`. How did we get `you like coffee`?

Cover the first word of `i like` and `you like`. Both leave `like`, so both use the **same row**. The model can combine `you → like` from the third sentence with `like → coffee` from the second.

To find the chance of the **whole sentence**, multiply along the path, including the stop marker.

```text
 you     like    coffee    end
 1/3  ×   1   ×   1/3   ×   1  =  1/9
```

The two factors of `1/3` come from picking `you` at the start and `coffee` after `like`.

## 4. What changes with more context

Could we keep track of who likes what? Change the **context**, the words used to pick a row. A **bigram model** looks back one token. A **trigram model** looks back two. The name counts the predicted token too, so an **n-gram model** looks back `n − 1` tokens.

| Model | Context | Chance of `coffee` |
|---|---|---|
| Bigram | `like` | 1 out of 3 |
| Trigram | `i like` | 1 out of 2 |
| Trigram | `you like` | 0 out of 1 |

The trigram model still follows the Markov rule. Its state is now a pair. When it chooses `tea` after `you like`, the state shifts to `like tea`.

**More context splits the evidence across more rows.** We saw `you like` only once. The zero for coffee says little about your taste in drinks.

**Smoothing** can give unseen choices some probability. A missing row has zero counts, so we can’t normalize it. **Backoff** uses a shorter context. A prompt ending in `like you` could use the `you` row.

A Transformer text generator also predicts one token at a time. It uses **attention** to weigh information from earlier tokens, so even in `i really like`, the word `i` can influence the next prediction.

## 5. The generator in Python

In Python 3.10 or later, `pairwise` gives us overlapping pairs. A `Counter` tallies each row. By default, `choices` gives each option an equal chance. With counts as weights, `[2, 1]` works just like `[2/3, 1/3]`.

```python
from collections import Counter, defaultdict
from itertools import pairwise
from random import Random

sentences = ["i like tea", "i like coffee", "you like tea"]
counts = defaultdict(Counter)

for sentence in sentences:
    tokens = ["<s>"] + sentence.split() + ["</s>"]
    for current, following in pairwise(tokens):
        counts[current][following] += 1

row = counts["like"]
print(round(row["tea"] / row.total(), 3))

rng = Random(248)
state = "<s>"
output = []

for _ in range(20):
    row = counts[state]
    options = list(row)
    weights = list(row.values())
    state = rng.choices(options, weights=weights, k=1)[0]
    if state == "</s>":
        break
    output.append(state)

if state != "</s>":
    raise RuntimeError("No end marker within 20 transitions")

print(" ".join(output))
```

`k=1` requests one draw and `[0]` takes it from the returned list. The seed `248` makes the sample repeatable. The first line shows the chance of tea after `like`.

```text
0.667
you like coffee
```

Change `248` to `7` and you get `i like tea` with the same table. The 20-step limit guards against loops in other texts.

## Check your understanding

1. Today is rainy. What’s the chance it will still be rainy tomorrow?

   <details>
   <summary>Answer</summary>

   60%. Read the `Rainy` row and the `Rainy` column.

   </details>

2. Add `you like coffee` once. What’s the new chance of tea after `like`?

   <details>
   <summary>Answer</summary>

   `2/4 = 1/2`. Tea still follows `like` twice, but there are now four examples in that row.

   </details>

3. With the original counts, what’s the chance of sampling `i like coffee`?

   <details>
   <summary>Answer</summary>

   `2/3 × 1 × 1/3 × 1 = 2/9`. We need both `i` at the start and `coffee` after `like`.

   </details>

4. With the original counts, why does switching from bigrams to trigrams rule out `you like coffee`?

   <details>
   <summary>Answer</summary>

   The bigram model uses the shared `like` row. The trigram model uses the `you like` row, where only `tea` appeared.

   </details>

5. What would happen if you removed the `weights` argument from `choices`?

   <details>
   <summary>Answer</summary>

   Tea and coffee would be equally likely after `like`. Each appears once in the list of choices.

   </details>

# Sources

- [Stanford STAT 217, Markov Chains, §0.1.1](https://web.stanford.edu/class/stat217/New12.pdf)
- [BYU ACME Labs, Markov Chains](https://labs.acme.byu.edu/Volume2/MarkovChains/MarkovChains.html)
- [Jurafsky and Martin, N-gram Language Models](https://web.stanford.edu/~jurafsky/slp3/3.pdf)
- [Princeton, Markov Model of Natural Language](https://www.cs.princeton.edu/courses/archive/spring17/cos126/assignments/markov.html)
- [Hugging Face, Greedy search and sampling](https://huggingface.co/docs/transformers/generation_strategies)
- [Vaswani et al., Attention Is All You Need, §§3.1–3.2](https://arxiv.org/html/1706.03762v7)
- Python documentation for [pairwise](https://docs.python.org/3/library/itertools.html#itertools.pairwise), [Counter and defaultdict](https://docs.python.org/3/library/collections.html) and [random.choices](https://docs.python.org/3/library/random.html#random.choices)
