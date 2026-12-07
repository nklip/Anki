# Internals. Attention

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**Attention is the step inside a transformer block where one token position can use information from other positions. For each position, it scores every position it is allowed to see, turns the scores into weights, and mixes their information into an update.**

Why does a model need this? A token starts as a fixed vector that knows nothing about its neighbors. The `bank` in “river bank” and the `bank` in “savings bank” start from the same numbers. Something has to let `bank` look at `river` or `savings`. In a transformer, attention is that something: the other main step in a block, the MLP, works on each position by itself and never looks at another.

Attention is everywhere in a modern model. Llama 3 8B, the small open model from Meta used across these articles, runs attention in each of its 32 blocks, and each block has 32 **attention heads**, separate copies of the calculation that can each look for something different.

This article follows one tiny example by hand. Take “The cat sat” and suppose each word is one token. Watch the middle position, `cat`, to see which positions it may draw on, how much each contributes, and how the mixture updates its vector.

[**Prerequisites:** Tokens, vectors, and blocks](#prerequisites-tokens-vectors-and-blocks)

**The six questions:**

1. [What does attention change?](#1-what-does-attention-change)
2. [What do queries, keys, and values do?](#2-what-do-queries-keys-and-values-do)
3. [How does a head score a match?](#3-how-does-a-head-score-a-match)
4. [Which positions can a token use?](#4-which-positions-can-a-token-use)
5. [How do scores become a mixture?](#5-how-do-scores-become-a-mixture)
6. [How do several heads update one position?](#6-how-do-several-heads-update-one-position)

[**Advanced:** Why long text makes attention expensive](#advanced-why-long-text-makes-attention-expensive)

## Prerequisites: Tokens, vectors, and blocks

These terms are used throughout. [Internals. The transformer forward pass](../Internals.%20The%20transformer%20forward%20pass/Readme.md#prerequisites-vectors-weights-and-activations) explains them with more examples.

1. **Token.** A piece of text the model processes as a unit, such as a word or part of a word. Each token occupies one **position** in the sequence: in “The cat sat,” `The` is position 1, `cat` is position 2, and `sat` is position 3.
2. **Vector.** An ordered list of numbers, such as `[2, 1]`. The model keeps one vector per position. It starts as the token’s embedding and collects context as it moves through the model. Llama 3 8B uses 4,096 numbers per position. The examples here use two or four.
3. **Block.** One of the repeated layers of a transformer. Each block takes one vector per position and adds an update to each. The running vector that collects these updates is called the **residual stream**.
4. **Projection.** A learned matrix applied to a vector: each row is multiplied coordinate by coordinate with the vector and the products are added, giving one output number per row. The matrix numbers are **weights**, fixed after training. The vectors computed for one particular input are **activations**.

If you think in Java, the weights are like `static final` data loaded once, and the activations are like the local variables of one method call. Attention adds one new idea on top: activations at one position can now flow into another position.

## 1. What does attention change?

![where-this-fits.svg — Attention inside a transformer block, with a worked mixture for the cat position below](images/where-this-fits.svg)

Start with the problem. After the embedding lookup, the vector at `cat` describes only the word “cat.” To predict what comes next, it also needs to reflect `The` and, in a long prompt, everything before it. The block must move information *between* positions.

In the upper diagram, follow the path through the box labeled **Attention**. This is where information from `The` can reach the vector at `cat`. Later in the same block, a feed-forward network called a **multilayer perceptron (MLP)** works on each position separately, using whatever attention has already brought in. A short way to remember the split, used in [Internals. MLPs and mixture of experts](../Internals.%20MLPs%20and%20mixture%20of%20experts/Readme.md): attention moves information, the MLP computes with it.

The lower diagram previews the calculation. One **attention head** makes one mixture for `cat`. In this example, it takes 25% of the information offered by `The` and 75% of the information offered by `cat`. A position can contribute to its own update. The weights always add up to 100%, so a head chooses *how to divide* its attention, not how much attention to pay in total.

Before transformers, **recurrent networks** read text one token at a time and handed a single running vector from each step to the next, so information from far back had to survive many steps. Attention lets any position draw on any earlier position directly, in one step, and lets the model process all positions of a training text at once.

## 2. What do queries, keys, and values do?

![query-key-value-roles.svg — One token vector produces a query for matching, a key for comparison, and a value to pass along](images/query-key-value-roles.svg)

A head needs to answer two separate questions: which earlier positions are relevant here, and what should they hand over? It uses three learned projections, so the same position can play different roles. The head applies the same three projections at every position. To follow information from `The` to `cat`, keep track of whose vector is used.

1. The **query (Q)** at `cat` represents what that position is looking for.
2. The **key (K)** at `The` is compared with that query. The key at `cat` is another candidate for the same query.
3. The **value (V)** at `The` carries the numbers that `The` can contribute. Its share depends on how its key scored relative to the other allowed keys.

Keeping keys and values separate matters: what makes a position a good match need not be what it should pass along. The diagram shows all three vectors for a single position using separate toy numbers. In Llama 3 8B, each head’s query, key, and value have 128 numbers each, projected from the 4,096-number vector.

A Java developer can read this as a fuzzy `HashMap` lookup:

```text
HashMap:    map.get(query)  ->  the one value whose key equals the query, or null
Attention:  compare the query with every allowed key  ->  weights that add up to 1
            ->  a weighted blend of all their values
```

No key has to match exactly, and nothing is ever missing. Every allowed position contributes something, in proportion to how well its key fits the query. The projection weights are learned in training and stay fixed while the model answers. The queries, keys, values, and resulting weights depend on the input.

## 3. How does a head score a match?

![dot-product-and-scaling.svg — A four-coordinate query and key give a dot product of 4 and a scaled score of 2](images/dot-product-and-scaling.svg)

The head needs one number per candidate that says how well its key fits the query. It gets that **score** with a multiply-and-add, the same operation as a projection row. Try the four-coordinate example in the diagram on its own.

1. **Multiply and add.** For query `[1, 2, 0, 1]` and key `[2, 0, 1, 2]`, multiply corresponding numbers and add the products. This **dot product** is `1×2 + 2×0 + 0×1 + 1×2 = 4`. Coordinates that are large in both vectors push the score up.
2. **Scale the result.** The query and key each have four coordinates. Divide by the square root of that width to get `4 ÷ √4 = 2`.

Why scale? A dot product adds one product per coordinate, so wider vectors give bigger sums. The original transformer paper notes that if the coordinates are random numbers of typical size 1, the dot product of width *d* has a typical size of about √*d*. For a Llama 3 head with width 128, that is about 11. Unscaled scores that far apart would give one key nearly all the weight and leave almost no signal for training to learn from. Dividing by √128 ≈ 11.3 brings the scores back to a workable range. Llama 3’s reference code does exactly this division.

A score of 2 only becomes meaningful when compared with the other allowed scores for the same query. Position also affects the comparison. Before the dot product, Llama 3 rotates pairs of numbers in the query and key according to their positions, so the score can depend on how far apart the tokens are. See [Internals. Embeddings and position information](../Internals.%20Embeddings%20and%20position%20information/Readme.md#4-how-rotary-position-embeddings-encode-a-gap).

## 4. Which positions can a token use?

![causal-mask.svg — A triangular grid shows that cat can read The and cat, while sat is blocked](images/causal-mask.svg)

A text generator learns by predicting the next token at every position of a training text, all in one pass. If the position at `cat` could see `sat`, predicting “what comes after `cat`?” would be trivial: the answer would be in plain view. A **causal mask** prevents this. It lets each position draw only on itself and earlier positions.

Read the diagram one row at a time. The row names the position being updated, and the columns name the positions it could draw from. In the `cat` row, both `The` and `cat` are allowed. The diagonal is open because each position can use itself. The mask gives the later position, `sat`, a score of negative infinity (`−∞`), which section 5 turns into zero weight. In the `sat` row, all three positions are available.

The mask has two consequences you can observe.

1. **Earlier positions never change.** Appending a word cannot alter the vectors at earlier positions, so their keys and values stay valid. That is why a generator can store them in the **KV cache** and reuse them for every new token, as [Inference. Prefill and KV cache](../Inference.%20Prefill%20and%20KV%20cache/Readme.md) shows.
2. **Not every model is causal.** BERT, a model built to understand text rather than generate it, has no causal mask: every position sees both its left and right context. It cannot write text token by token the way a chatbot does.

## 5. How do scores become a mixture?

![softmax-and-value-mixture.svg — Weights of 25%, 75%, and 0% produce a vector with coordinates 1 and 6](images/softmax-and-value-mixture.svg)

Scores can be any numbers, but a mixture needs weights that are zero or positive and add up to 1. Return to `The cat sat`. For this example, choose scores of `0` for `The` and `ln 3` for `cat`. The mask supplies `−∞` for `sat`.

1. **Turn scores into weights.** The **softmax** operation raises the number `e` (about 2.718) to each score and divides each result by the total. Raising `e` to zero gives 1. The score `ln 3` is chosen because raising `e` to that power gives 3. Raising `e` to `−∞` gives 0, so the masked position contributes nothing. The total is 4, so the weights are `1/4`, `3/4`, and `0`. The [Softmax](../Softmax/Readme.md) card explains why this rule keeps the order of the scores and favors the largest ones.
2. **Mix the values.** Suppose `The` offers `[4, 0]` and `cat` offers `[0, 8]`. Multiply each vector by its weight, then add matching coordinates. The result is `[1, 0] + [0, 6] = [1, 6]`.

The same calculation in a few lines of Python. The value at `sat` gets weight 0, so its numbers never reach the result:

```python
import math

scores = {"The": 0.0, "cat": math.log(3), "sat": float("-inf")}  # sat is masked
values = {"The": [4, 0], "cat": [0, 8], "sat": [9, 9]}

exps = {t: math.exp(s) for t, s in scores.items()}  # e to the -inf is 0.0
total = sum(exps.values())
weights = {t: round(e / total, 2) for t, e in exps.items()}
print(weights)  # {'The': 0.25, 'cat': 0.75, 'sat': 0.0}

mixture = [sum(weights[t] * values[t][i] for t in values) for i in range(2)]
print(mixture)  # [1.0, 6.0]
```

The 75% answers “How much weight does this head give the value at `cat`?” It is not a probability of any next word. Predicting the next token is a later calculation over the model’s whole vocabulary.

## 6. How do several heads update one position?

![multiple-attention-heads.svg — Two heads contribute four numbers at the cat position, then a projection makes a two-coordinate update](images/multiple-attention-heads.svg)

One head produces one set of weights, so it can follow only one pattern at a time. A position often needs several kinds of information at once, for example which word came just before and which name was mentioned earlier. **Multi-head attention** runs several heads in parallel on the same input vectors. Each head has its own query, key, and value projections, so each can learn a different way of matching and mixing.

1. **Join the results.** At `cat`, keep the first head’s result of `[1, 6]` from section 5. Suppose a second head produces `[3, 2]`. Placing the two lists end to end gives `[1, 6, 3, 2]`. This is called **concatenation**.
2. **Make an update that fits.** The **attention output projection** combines those four numbers into an update with the same width as the position’s running vector. In the diagram that width is two. The block adds the update to the running vector at `cat`, so later parts of the model can use the combined information.

The real sizes follow the same pattern. Llama 3 8B has 32 heads per block, each returning 128 numbers. Joined, they give `32 × 128 = 4,096` numbers, and the output projection turns them into a 4,096-number update for the running vector.

Nobody assigns heads their jobs. Training determines what each head picks up, and researchers can sometimes read it back. In GPT-2 small, a 2019 model, Wang and colleagues studied how it completes “When Mary and John went to the store, John gave a drink to” with “Mary.” They traced the behavior to 26 heads in 7 classes. In the last step, a few **name mover heads** at the final position attend to the earlier name `Mary` and copy it toward the output.

Each block has its own attention output projection for updating token vectors. After the last block, a separate **vocabulary output projection** produces one score per possible next token, as shown in [Internals. The transformer forward pass](../Internals.%20The%20transformer%20forward%20pass/Readme.md#4-how-does-the-last-vector-become-scores).

## Advanced: Why long text makes attention expensive

Attention compares every position with every allowed earlier position, so its cost grows faster than the text.

1. **Scores grow with the square of the length.** Processing a prompt of *n* tokens at once, each head in each block builds an *n* × *n* grid of scores, like the causal mask diagram but larger. For 8,192 tokens, that is about 67 million scores per head, and the mask blocks about half of them. Doubling the prompt quadruples the grid. During generation, each new token compares its query with all *n* cached keys, so every token costs a little more than the one before.
2. **The KV cache grows with every token.** To avoid recomputing earlier positions, a generator stores each position’s keys and values in every block. [Inference. Prefill and KV cache](../Inference.%20Prefill%20and%20KV%20cache/Readme.md#5-how-much-memory-does-the-cache-use) works out 512 KiB per token for Llama 2 7B, which gives every one of its 32 heads its own keys and values.

![grouped-query-attention.svg — Eight query heads with their own keys and values above, and two groups of four query heads sharing one key and value below](images/grouped-query-attention.svg)

**Grouped-query attention (GQA)** attacks the cache size. In the top panel, every query head has its own key and value, so all of them must be stored. In the bottom panel, each group of four query heads shares one key and value, so only a quarter as many are stored. Each query head still computes its own scores, so heads in a group can still weight the same positions differently.

Llama 3 8B uses this design: its 32 query heads share 8 key/value heads in every block. Meta’s paper gives the reasons as faster inference and smaller key/value caches. The cache for one token works out as:

```text
2 (keys and values) × 32 blocks × 8 key/value heads × 128 numbers × 2 bytes
  = 131,072 bytes = 128 KiB per token
```

A full 8,192-token context then needs 1 GiB of cache per conversation. With a separate key and value for all 32 heads, it would need 4 GiB. Since the cache, not the weights, often limits how many conversations a GPU can serve at once, a 4 times smaller cache means more users per GPU.

## Check your understanding

1. The weights of Llama 3 8B are the same for every request. What, then, makes the attention weights at `cat` different in “The cat sat” and “A cat sat”?

   <details>
   <summary>Answer</summary>

   The attention weights are activations, not learned weights. They are computed from the queries and keys of this particular input, so a different first word gives different keys and scores. Only the projection matrices stay fixed.

   </details>

2. Compare `The cat sat` with `A cat sat`. Inside the first block, which operation lets the change in the first word reach the vector at `cat`?

   <details>
   <summary>Answer</summary>

   Attention lets information travel from the first position to `cat`. The feed-forward network at `cat` can then process that information within its own vector, but it cannot read another position itself.

   </details>

3. When `cat` draws information from `The`, which two vectors are compared, and which vector supplies the numbers to mix?

   <details>
   <summary>Answer</summary>

   The query at `cat` is compared with the key at `The`. The value at `The` supplies the numbers that enter the mixture with the resulting weight.

   </details>

4. A colleague says attention is “just a `HashMap` lookup.” What is the same, and what is different?

   <details>
   <summary>Answer</summary>

   Both use a query to find keys and return values. A `HashMap` returns the one value whose key matches exactly, or nothing. Attention scores every allowed key, turns the scores into weights that add up to 1, and returns a weighted blend of all the values.

   </details>

5. A query and a key each have four coordinates. If their dot product is 6, what score goes forward to masking and softmax?

   <details>
   <summary>Answer</summary>

   The scaled score is 3. The width is four, so the divisor is `√4 = 2`, giving `6 ÷ 2 = 3`.

   </details>

6. A Llama 3 head has width 128. What does it divide its dot products by, and what would go wrong without the division?

   <details>
   <summary>Answer</summary>

   It divides by √128, about 11.3. Without it, scores would typically be about 11 times larger, softmax would give nearly all the weight to one key, and training would get almost no signal to adjust the others.

   </details>

7. If the final word changes from `sat` to `ran`, can that change the vector at the earlier position `cat` in this causal model?

   <details>
   <summary>Answer</summary>

   No. The causal mask gives every later position zero weight in the `cat` row. This restriction holds in every block, so information from the changed word cannot reach `cat`.

   </details>

8. Why can a chatbot reuse the keys and values of earlier positions when it appends a new token, and why would that not work for a model like BERT?

   <details>
   <summary>Answer</summary>

   With a causal mask, a new token cannot change any earlier position, so their keys and values stay valid and can be cached. BERT lets every position see its right-hand context, so adding a token could change every earlier vector.

   </details>

9. Keep the weights at 25% for `The` and 75% for `cat`. If their values are now `[4, 0]` and `[0, 4]`, what does this head produce?

   <details>
   <summary>Answer</summary>

   The head produces `[1, 3]`. One quarter of `[4, 0]` is `[1, 0]`, and three quarters of `[0, 4]` is `[0, 3]`. Add the two vectors coordinate by coordinate.

   </details>

10. Two heads at `cat` each return two numbers. How does the block use all four numbers to update a running vector that has only two coordinates?

    <details>
    <summary>Answer</summary>

    It joins the two head outputs into a four-coordinate vector. The learned attention output projection maps it to two coordinates, and the block adds that update to the running vector at `cat`.

    </details>

11. Why does a model use many heads per block instead of one wider head?

    <details>
    <summary>Answer</summary>

    One head makes one set of weights, so it follows one pattern at a time. Separate heads can attend to different positions for different reasons, such as the name mover heads in GPT-2 small that copy an earlier name, and the output projection combines all their results.

    </details>

12. A prompt grows from 4,096 to 8,192 tokens. What happens to the number of scores per head, and to the Llama 3 8B KV cache?

    <details>
    <summary>Answer</summary>

    The scores grow about 4 times, because the grid is *n* × *n*. The cache only doubles, from 512 MiB to 1 GiB, because it grows by 128 KiB per token.

    </details>

13. In grouped-query attention, four query heads share one key and value. What does that save, and what can the four heads still do differently?

    <details>
    <summary>Answer</summary>

    It stores a quarter as many keys and values, so the KV cache is 4 times smaller. Each head still has its own query, so it computes its own scores and can weight the same positions differently.

    </details>

# Sources

- [Vaswani et al., *Attention Is All You Need*, §§3.2–3.3 and §4, with the note on scaling](https://arxiv.org/html/1706.03762v7)
- [PyTorch documentation for scaled dot-product attention and causal masking](https://docs.pytorch.org/docs/2.15/generated/torch.nn.functional.scaled_dot_product_attention.html)
- [PyTorch documentation for softmax](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Softmax.html)
- [Meta’s Llama 3 reference implementation of attention, the causal mask, and shared key/value heads](https://github.com/meta-llama/llama3/blob/main/llama/model.py)
- [Llama Team, *The Llama 3 Herd of Models*, Table 3 and the note on grouped-query attention](https://arxiv.org/html/2407.21783v3)
- [Su et al., *RoFormer*, on rotary position embeddings](https://arxiv.org/abs/2104.09864)
- [Devlin et al., *BERT*, on bidirectional context](https://arxiv.org/abs/1810.04805)
- [Elhage et al., *A Mathematical Framework for Transformer Circuits*, on how heads move information](https://transformer-circuits.pub/2021/framework/index.html)
- [Wang et al., *Interpretability in the Wild*, on the indirect object circuit in GPT-2 small](https://arxiv.org/abs/2211.00593)
- [Ainslie et al., *GQA*, on sharing keys and values across query heads](https://arxiv.org/abs/2305.13245)
