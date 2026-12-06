# Internals. Embeddings and position information

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A token embedding gives a language model a starting list of numbers for a piece of text. Position information lets the model use the order of those pieces.**

Consider the word `bank` in “river bank” and “savings bank.” Suppose the model reads `bank` as the same piece of text in both phrases. It starts with the same numbers both times. How, then, can it tell the two uses apart? Follow `bank` from the lookup table into the model, then see how another kind of embedding can find a whole passage. Along the way, the word *embedding* names three different things: a row in a lookup table, information about position, and one vector for a whole passage. The table in [Which embedding is which](#which-embedding-is-which) tells them apart.

1. [How a token ID selects a vector](#1-how-a-token-id-selects-a-vector)
2. [How context changes the vector for bank](#2-how-context-changes-the-vector-for-bank)
3. [How adding a position vector records order](#3-how-adding-a-position-vector-records-order)
4. [How rotary position embeddings encode a gap](#4-how-rotary-position-embeddings-encode-a-gap)
5. [How retrieval embeddings find a passage](#5-how-retrieval-embeddings-find-a-passage)

## 1. How a token ID selects a vector

A **tokenizer** splits text into **tokens**, pieces such as words or parts of words. It gives each piece an integer ID from its vocabulary. In the top row of the diagram, follow the arrows from **Tokenizer** to **Embeddings** to **Repeated blocks**.

![where-this-fits.svg](images/where-this-fits.svg)

Suppose `bank` is one token with ID `17`. The model uses `17` as a row number in its **embedding table**. In this example, row 17 holds `[2, 1]`. That ordered list of numbers is a **vector**. The row gives the model a vector it can calculate with wherever `bank` occurs. The ID stays `17` whether the token appears first or fifth in a sentence.

In code, the lookup is plain indexing. Nothing is calculated:

```python
# Toy embedding table: token ID -> vector. Training sets these numbers.
embedding_table = {16: [0, 4], 17: [2, 1], 18: [-1, 2]}

bank_vector = embedding_table[17]  # [2, 1]
```

Real vectors are much longer. Llama 3's reference code uses 4,096 numbers per vector. The two-number vectors here are only small enough to follow by hand.

Training can change the numbers in the table. When the trained model answers a request, the table stays fixed. The **transformer blocks** are the layers that take the looked-up vectors and update them for this particular request.

## 2. How context changes the vector for bank

In both phrases below, `bank` is the second token. Read across each row in the lower half of the diagram. The token and its position stay the same. The earlier word changes.

![token-and-context.svg](images/token-and-context.svg)

1. In **river bank**, the lookup for `bank` gives `[2, 1]`. Inside a block, **attention** lets the vector at `bank` draw on information from `river`. [Internals. Attention](../Internals.%20Attention/Readme.md) explains how that mixing works. A later vector for `bank` might be `[4, 1]`.
2. In **savings bank**, the lookup again gives `[2, 1]`. This time `savings` supplies a different clue, and the later vector might be `[1, 5]`.

That working vector at one token position is called a **hidden state**. Once it incorporates information from other tokens, it is a **contextual representation**. The model computes new hidden states as it passes through the layers. The numbers above are invented so you can follow what changed. Reading one coordinate on its own would not tell you “river” or “money.”

One thing is still missing. Attention compares what vectors contain. Nothing in that comparison says which vector came first, so attention alone gets no signal about word order. The next two sections show two ways to supply it.

## 3. How adding a position vector records order

“Dog bites person” and “person bites dog” contain the same words, but swapping their positions changes who gets bitten. **Positional encoding** gives the model information about order. One design, used by the original Transformer, adds a vector for each token’s position before the first block. Compare the two rows below using the same starting vector for `bank`.

![added-position-vector.svg](images/added-position-vector.svg)

1. **At position 1**, the position vector is `[0, 3]`. Add matching entries to get `[2 + 0, 1 + 3] = [2, 4]`.
2. **At position 2**, the position vector is `[1, −1]`. The same token now enters the first block as `[2 + 1, 1 − 1] = [3, 0]`.

The table still holds `[2, 1]` for `bank`. Moving the token changes the position vector and therefore the sum passed to the block. The diagram uses small example numbers. The original Transformer calculated its position vectors using sine and cosine waves. Other models can learn position vectors during training.

Now return to “dog bites person.” There, `dog` is at position 1. In “person bites dog,” it is at position 3. Each time it gets a different position vector, so the first block receives different inputs for the two sentences even though they contain the same words.

## 4. How rotary position embeddings encode a gap

Newer models such as Llama 3 supply position information inside attention instead. Each token position computes a **query** and a **key** from its hidden state. A query is a vector used to look for relevant information. A key is a vector that another position’s query can match against. Think of a fuzzy lookup: instead of one exact hit, as in a `HashMap`, every key gets a partial match score. A higher score lets more information flow between the two positions. [Internals. Attention](../Internals.%20Attention/Readme.md#2-what-do-queries-keys-and-values-do) covers queries and keys in full.

**Rotary position embeddings (RoPE)** rotate pairs of numbers in each query and key before attention compares them. Picture one such pair as an arrow on a page. In the diagram, both arrows start in the same direction and turn 10° for each position.

![rotary-position-gap.svg](images/rotary-position-gap.svg)

1. A key at position 2 turns 20°. A query at position 5 turns 50°. The angle between them is 30°, corresponding to a gap of three positions.
2. Move the key to position 3 and the query to position 6. Both arrows turn another 10°. The angle between them is still 30° because the gap is still three positions.

If you move just the query one position farther away, its arrow turns another 10° while the key stays still. The angle between them grows to 40°. Rotation never changes an arrow’s length, so only the angle changes, and the match score is larger when the arrows point in similar directions. [Cosine similarity](../Cosine%20similarity/Readme.md) explains this angle-based comparison.

Why build position information this way? A useful pattern, such as “look at the word just before me,” should work the same at position 5 and at position 500. With RoPE, the comparison between two positions depends on their gap, so the same pattern holds everywhere in the text. In real RoPE, different pairs turn at different rates, and the original query and key also depend on the text. The two designs put order information in different places. The original Transformer adds it at the input. Llama 3 applies rotations when comparing queries and keys.

A separate rule, the **causal mask**, decides which positions a text generator may draw on at all. Position 5 can draw on position 2, but position 2 cannot look ahead to position 5. For how the mask gives future positions zero weight, see [Internals. Attention](../Internals.%20Attention/Readme.md#4-which-positions-can-a-token-use).

## 5. How retrieval embeddings find a passage

Imagine asking a help desk, “How do I reset my password?” A search system can encode the whole question as one **retrieval embedding** and compare it with vectors for help pages. In the diagram, each dot stands for a whole question or passage. Nearby dots indicate a likely match. Closeness is usually measured with cosine similarity, the same angle-based comparison as in section 4.

![retrieval-embedding-search.svg](images/retrieval-embedding-search.svg)

1. **Find a passage.** The search system compares the question’s vector with passage vectors in the same search space. A password-reset page can score well even if it uses different wording. A retrieval model such as Sentence-BERT builds each vector by running its own encoder over the whole text and averaging the contextual vectors it produces, the same kind of vectors as the hidden states in section 2. Passage vectors can be computed once and stored, so a search only needs to encode the new question.
2. **Give the passage to the generator.** The application puts the selected passage’s **text** into the prompt. The language model splits that text into tokens and looks up a starting vector for each one, just as it did for `bank`. This use of search to supply material for an answer is called **retrieval-augmented generation (RAG)**. For a walkthrough from question to answer, see [RAG pipeline](../RAG%20pipeline/Readme.md).

For that comparison to work, use a model trained to represent questions and passages in the same search space, or two models trained to work together. A generator’s hidden state and a search vector can have the same number of entries and still represent different things.

### Which embedding is which

| Item | One per | Comes from | Changes during a request? |
| --- | --- | --- | --- |
| Token embedding | Token ID | The generator’s embedding table | No |
| Hidden state | Token position, at each layer | The generator’s transformer blocks | Yes, at every layer |
| Added position vector | Position | A sine and cosine formula, or a learned table | No |
| RoPE rotation | Position, applied to queries and keys | A fixed formula; nothing is added to the token embedding | No |
| Retrieval embedding | Whole question or passage | A separate retrieval model | No; passages can be encoded once and stored |

## Check your understanding

1. Suppose `bank` has token ID `17` and is the fifth token in a sentence. Which number selects its embedding-table row? What does the other number tell you?

   <details>
   <summary>Answer</summary>

   The model looks up row 17 because the ID identifies the token. Five describes where this occurrence sits in the sentence. Moving it changes its position while the same ID still selects the same row.

   </details>

2. The model gives `bank` different hidden states in “river bank” and “savings bank.” What changed, given that the embedding table stayed fixed?

   <details>
   <summary>Answer</summary>

   In both phrases, the second token starts with the same lookup vector. Attention can bring information from the earlier word into that position. The model therefore has different information to work with when it computes the later hidden state.

   </details>

3. “Dog bites person” and “person bites dog” use the same words. Without any position information, what would let attention tell them apart?

   <details>
   <summary>Answer</summary>

   Nothing about order. The same word vectors are present in both sentences, and attention compares what vectors contain, not where they sit. An added position vector or a RoPE rotation supplies the missing signal.

   </details>

4. In the additive design, a token’s lookup vector is `[2, 1]` and its position vector is `[1, 2]`. Which vector enters the first block, and which vector will the next lookup of that token return?

   <details>
   <summary>Answer</summary>

   The block receives the sum, `[3, 3]`. Adding the position vector does not write back to the embedding table, so the next lookup still returns `[2, 1]`.

   </details>

5. In the 10° RoPE example, move the key from position 2 to 4 and the query from 5 to 7. What happens to their relative angle?

   <details>
   <summary>Answer</summary>

   Both arrows turn 20° more. The gap is still three positions, so the relative angle stays 30°.

   </details>

6. Why is it useful that, with RoPE, the comparison between a query and a key depends on their gap rather than on their exact positions?

   <details>
   <summary>Answer</summary>

   A pattern that depends on distance, such as looking at the previous word, then works the same everywhere in the text. Positions 2 and 5 are compared the same way as positions 102 and 105.

   </details>

7. A search system finds the password-reset page. What goes into the generator’s prompt, and where do the generator’s token vectors come from?

   <details>
   <summary>Answer</summary>

   The application puts the passage text in the prompt. Its retrieval vector helped select the passage. The generator tokenizes the text and uses its own embedding table to look up a vector for each token ID.

   </details>

# Sources

- [PyTorch — Embedding table lookup](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Embedding.html)
- [Ethayarajh — How Contextual Are Contextualized Word Representations?](https://arxiv.org/abs/1909.00512)
- [Vaswani et al. — Attention Is All You Need, architecture diagram and positional encoding in §3.5](https://arxiv.org/html/1706.03762v7)
- [Su et al. — RoFormer, rotary position embeddings in §3](https://arxiv.org/html/2104.09864v5)
- [Meta — Llama 3 token embeddings, attention, and RoPE](https://github.com/meta-llama/llama3/blob/main/llama/model.py)
- [Reimers and Gurevych — Sentence-BERT](https://arxiv.org/abs/1908.10084)
- [Sentence Transformers — Semantic search and search-space diagram](https://sbert.net/examples/sentence_transformer/applications/semantic-search/README.html)
- [Lewis et al. — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
