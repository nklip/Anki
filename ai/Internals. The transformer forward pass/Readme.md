# Internals. The transformer forward pass

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A forward pass is one run of a model’s calculation over its input. In a text-generating transformer, it turns the token IDs of the text so far into one score for every token that could come next. A separate rule then uses those scores to choose one token.**

Why learn this one calculation? Because a chatbot repeats it for every token it writes. A 300-token reply takes about 300 forward passes. That is why replies appear word by word, why long answers cost more, and why a model cannot go back and fix a word it has already written: each chosen token becomes fixed input for the next pass.

Every pass has the same three stages. The model looks up a list of numbers for each token, updates those lists in a stack of identical **blocks**, and turns the last list into scores. Llama 3 8B, a small open model from Meta, runs 32 blocks with 4,096 numbers per token and ends with about 128,000 scores, one per token in its vocabulary.

This article follows “The cat” through a toy version with two numbers per token, so you can check every step by hand. Then it shows how the passes repeat to write a reply, and what each pass costs.

[**Prerequisites:** Vectors, weights, and activations](#prerequisites-vectors-weights-and-activations)

**The six questions:**

1. [What goes in, and what comes out?](#1-what-goes-in-and-what-comes-out)
2. [How does each token get a starting vector?](#2-how-does-each-token-get-a-starting-vector)
3. [How do the blocks add context?](#3-how-do-the-blocks-add-context)
4. [How does the last vector become scores?](#4-how-does-the-last-vector-become-scores)
5. [How does decoding choose the next token?](#5-how-does-decoding-choose-the-next-token)
6. [Why does a reply need one pass per token?](#6-why-does-a-reply-need-one-pass-per-token)

[**Advanced:** What one forward pass costs](#advanced-what-one-forward-pass-costs)

## Prerequisites: Vectors, weights, and activations

A model only works with numbers, so text has to become numbers first. A **token** is a piece of text, such as a word, part of a word, or punctuation. A **tokenizer** splits the text into tokens and replaces each one with its **token ID**, an integer that identifies it in the model’s **vocabulary**, the fixed list of tokens it knows. [Internals. Tokens and tokenization](../Internals.%20Tokens%20and%20tokenization/Readme.md) explains how.

From there on, the model works with two shapes of numbers.

![vectors-and-matrices.svg](images/vectors-and-matrices.svg)

1. **Vector.** An ordered list of numbers, such as `[2, 1]`. Each number is a **coordinate**. The model keeps one vector for each token position.
2. **Matrix.** A table of numbers. The matrix in the diagram has two rows, `[3, 1]` and `[0, 2]`.

A model applies a matrix to a vector by taking each row in turn, multiplying matching coordinates, and adding the products. This multiply-and-add is the main operation of a forward pass. The numbers in a learned matrix are **weights**, also called **parameters**. Training sets them. Using the trained model is called **inference**, and during inference the weights never change. The numbers computed for one particular input are **activations**. Read across each row of the next diagram to see what changes with the input.

![weights-and-activations.svg](images/weights-and-activations.svg)

1. For input `[2, 1]`, the first row gives `3 × 2 + 1 × 1 = 7` and the second row gives `0 × 2 + 2 × 1 = 2`. The output is `[7, 2]`.
2. For input `[1, 2]`, the same rows give `3 × 1 + 1 × 2 = 5` and `0 × 1 + 2 × 2 = 4`. The output changes to `[5, 4]`, while the matrix stays the same.

The same calculation in a few lines of Python:

```python
W = [[3, 1],
     [0, 2]]   # weights: learned once, fixed while the model answers

def apply(matrix, vector):
    return [row[0] * vector[0] + row[1] * vector[1] for row in matrix]

print(apply(W, [2, 1]))  # [7, 2]
print(apply(W, [1, 2]))  # [5, 4]
```

If you think in Java, the weights are like `static final` data loaded once when the class loads, and the activations are like the local variables of one method call. Every request reuses the first and creates fresh copies of the second.

## 1. What goes in, and what comes out?

Suppose the tokenizer turns “The cat” into the two IDs `[12, 87]`. These IDs are the whole input. In the top row of the map, follow them from **Embeddings** through **Repeated blocks** to **Final norm + projection**, where the scores leave the model.

![where-this-fits.svg](images/where-this-fits.svg)

The forward pass is the blue box. It does not see text and does not choose anything. Text becomes IDs before it starts, and the box labeled **Choose one token ID** sits outside it, because choosing what to append is a separate step.

What comes out is a table of scores. There is one row for each input position, and each row has one score for every token in the vocabulary. In Hugging Face Transformers, a popular Python library, this table is the `logits` field of the model’s output, with the shape *batch size × sequence length × vocabulary size*. For “The cat” in Llama 3 8B, that is 2 rows of about 128,000 scores.

The row at each position scores what should come *after* that position. To continue “The cat,” generation uses only the last row, the one at `cat`. A high score there for `sat` means the model favors “The cat sat.” The other rows matter in training, where one pass checks the prediction at every position at once, as [Training. Pretraining](../Training.%20Pretraining/Readme.md) shows.

| What | Toy example in this article | Llama 3 8B |
| --- | --- | --- |
| Input | 2 token IDs | the prompt’s token IDs |
| Numbers per position | 2 | 4,096 |
| Blocks | one shown, repeated | 32 |
| Scores per position | 3 shown (`sat`, `slept`, `ran`) | about 128,000 |

## 2. How does each token get a starting vector?

A token ID is only a label. The number 87 says nothing about cats, and ID 88 need not be similar to it. The model needs something it can calculate with, so it swaps each ID for a learned vector.

![token-embedding-lookup.svg](images/token-embedding-lookup.svg)

Read left to right. Each ID selects one row from the **embedding table**, a learned matrix with one row per vocabulary token. No multiplication happens. It is a plain lookup, like `table[id]` on an array.

1. At position 1, `The` has ID `12`. Row 12 supplies `[1, 0]`.
2. At position 2, `cat` has ID `87`. Row 87 supplies `[0, 1]`.

The model now has two working vectors, one per position. These IDs and vectors are invented for the example. In Llama 3 8B, the table has about 128,000 rows of 4,096 numbers each, more than 500 million weights.

Every occurrence of ID `87` starts from the same row, whether the text is about a pet or a jazz musician. The starting vector cannot know the context yet. Adding that context is the job of the blocks. [Internals. Embeddings and position information](../Internals.%20Embeddings%20and%20position%20information/Readme.md) explains what these vectors capture and how the model learns word order.

## 3. How do the blocks add context?

After the lookup, the vector at `cat` knows only “cat.” To predict the next word well, it must also reflect “The” and, in a long prompt, everything before it. A **transformer block** does this. It takes one vector per position and returns an updated vector at each position.

![transformer-block.svg](images/transformer-block.svg)

Read down to the two `+` signs. Before each update, **normalization** rescales the vector to a standard size, so the numbers stay in a stable range as they pass through many blocks.

1. **Attention moves information between positions.** At `cat`, it can draw on both `The` and `cat`. At `The`, it can use only `The`. The rule that hides later positions is called the **causal mask**. Without it, a position could peek at the word it is supposed to predict. Llama-style attention also uses position information, so the model knows which token came first. The first `+` adds the attention update to the incoming vector. [Internals. Attention](../Internals.%20Attention/Readme.md) works through the calculation.
2. **An MLP computes with what each position now holds.** A **multilayer perceptron (MLP)** is a small neural network that works on each position separately. At `cat`, it can now use what attention brought over from `The`. The second `+` adds the MLP’s update. [Internals. MLPs and mixture of experts](../Internals.%20MLPs%20and%20mixture%20of%20experts/Readme.md) covers it.

The side arrows carry the current vector straight to each addition, so a block adds to the vector instead of replacing it. If a position carries `[2, 1]` and an update is `[0, 3]`, the sum is `[2, 4]`. The running vector built up this way is called the **residual stream**, and [Internals. The residual stream and normalization](../Internals.%20The%20residual%20stream%20and%20normalization/Readme.md) explains why adding works better than replacing.

Why many blocks? Each block can build on what the earlier ones found, so the model refines its picture of the text step by step. Every block has the same structure but its own weights. Llama 3 8B stacks 32. After the last block, there is still one vector per position.

## 4. How does the last vector become scores?

![vector-to-logits.svg](images/vector-to-logits.svg)

To predict what comes after “The cat,” use the vector at `cat`, the last position. After the blocks, it carries information from the whole prompt. Suppose that after the blocks and one final normalization, this vector is `[2, 1]`. The diagram starts from that value so we can work out the scores by hand.

The **output projection** is a learned matrix with one row per vocabulary token. Each score is the multiply-and-add of the final vector with that token’s row, the same operation as in the prerequisites. The diagram shows two of the rows. A third row, for `slept`, is `[2, 2]`.

1. `sat` has row `[3, 1]`, so its score is `2 × 3 + 1 × 1 = 7`.
2. `ran` has row `[0, 2]`, so its score is `2 × 0 + 1 × 2 = 2`.
3. `slept` has row `[2, 2]`, so its score is `2 × 2 + 1 × 2 = 6`.

These raw scores are called **logits**. They can be negative and do not need to add up to anything. Only their order and the gaps between them matter, as the [Logit](../Logit/Readme.md) card explains. Here `sat` ranks first, `slept` second, and `ran` far behind.

```python
final_vector = [2, 1]
output_rows = {"sat": [3, 1], "ran": [0, 2], "slept": [2, 2]}

for token, row in output_rows.items():
    print(token, row[0] * final_vector[0] + row[1] * final_vector[1])
# sat 7
# ran 2
# slept 6
```

A real model does this for every row: Llama 3 8B computes about 128,000 such sums of 4,096 products each, one per token in its vocabulary. A high logit means “this fits the pattern,” not “this is true.” A fluent but false continuation can still score highest.

## 5. How does decoding choose the next token?

The scores are ready, but the model has not picked anything. A **decoding rule** now chooses one token. In this article, *decoding* means choosing the next token, as in [Inference. From logits to text with decoding and sampling](../Inference.%20From%20logits%20to%20text%20with%20decoding%20and%20sampling/Readme.md). A tokenizer’s *decode* step, which turns IDs back into text, is a different operation.

To keep the arithmetic small, pretend the vocabulary has only the three tokens from section 4.

![softmax-and-token-choice.svg](images/softmax-and-token-choice.svg)

**Softmax** turns logits into probabilities. It raises the number `e` (about 2.718) to the power of each logit, then divides each result by their sum. Read the middle panel: `e^7 ≈ 1096.6`, `e^6 ≈ 403.4`, and `e^2 ≈ 7.4`, which add up to about 1507.5. So `sat` gets about 72.7%, `slept` 26.8%, and `ran` 0.5%. The one-point gap between `sat` and `slept` makes `sat` about 2.7 times as likely, the same rule as in the [Softmax](../Softmax/Readme.md) card’s cat, dog, and fox example.

1. **Greedy decoding** always picks the highest score, here `sat`. It can compare the logits directly, because softmax keeps their order.
2. **Sampling** makes a weighted random draw. It picks `slept` about one time in four, and `ran` about one time in 200.

Meta’s Llama 3 reference code does exactly this with the last row of scores. With a temperature of zero, it takes the highest score. Otherwise it divides the logits by the **temperature**, a setting that makes the choice sharper or flatter, applies softmax, and samples from the most likely tokens. The decoding article explains temperature and these filters.

## 6. Why does a reply need one pass per token?

One forward pass gives one next token. To write “The cat sat on the,” the model has to append each chosen token and run again.

![generation-loop.svg](images/generation-loop.svg)

1. **Pass 1, prefill.** The first pass reads the whole prompt, `The cat`, in one go and the rule chooses `sat`. Running the prompt in one pass is called **prefill**.
2. **Pass 2 and later, the decoding phase.** `sat` is appended. The next pass needs scores after “The cat sat,” but most of that work was already done. Attention at a new position needs two kinds of numbers from every earlier position, called **keys** and **values**. The **key–value (KV) cache** stores them, so pass 2 processes only the new token `sat`. The rule chooses `on`, and the loop continues.
3. **Stop.** Generation ends when the rule chooses an end-of-sequence token or the reply reaches a length limit.

Meta’s Llama 3 reference code has this same shape: one call with the prompt, then one call per new token, each reusing the cache. Without the cache, every pass would recompute all earlier positions, and a long reply would get slower with every word. [Inference. Prefill and KV cache](../Inference.%20Prefill%20and%20KV%20cache/Readme.md) follows the cache step by step.

## Advanced: What one forward pass costs

A forward pass is mostly multiply-and-add, and almost every weight takes part once per token: it is multiplied by an activation and the product is added to a sum. Kaplan and colleagues at OpenAI estimate a forward pass at roughly **2 operations per weight per token**, plus a part for attention that grows with the length of the text. The embedding table is only looked up, so it does not count. That leaves about 7.5 billion of Llama 3 8B’s weights, so each token costs roughly 15 billion operations.

Arithmetic is often not the bottleneck, though. To run a pass, the GPU has to read every weight from its memory. At 2 bytes per weight, Llama 3 8B’s weights take about 16 GB. An NVIDIA H100 GPU reads memory at 3.35 TB per second, so just reading the weights takes about 5 ms. For a single conversation, that caps the decoding phase at roughly 200 tokens per second, no matter how fast the GPU calculates. Pope and colleagues at Google put it this way: at small batch sizes, the time to load the weights dominates.

This explains two things you see in production.

1. **Prefill is fast per token, decoding is slow.** Prefill processes the whole prompt with one read of the weights, so the GPU’s arithmetic units stay busy. In the decoding phase, each pass reads all 16 GB to produce a single token.
2. **Servers batch requests.** If one read of the weights serves 32 conversations, each conversation pays only a share of it. This is the same trade as batching database writes in a Java service: one round trip carries many items. Batching has a limit: each conversation brings its own KV cache, and with large batches and long texts, reading those caches becomes the main cost.

## Check your understanding

1. In the prerequisites, the same matrix gives `[7, 2]` for one input and `[5, 4]` for another. Which numbers are weights, which are activations, and which ones change while the model answers?

   <details>
   <summary>Answer</summary>

   The matrix rows `[3, 1]` and `[0, 2]` are weights. The inputs and outputs are activations. Only activations change while the model answers; the weights stay fixed until the model is trained again.

   </details>

2. The model has finished a forward pass on “The cat,” but the application has not chosen anything yet. What does the output contain, and which part does generation use?

   <details>
   <summary>Answer</summary>

   A table with one row per input position and one score per vocabulary token in each row. Generation uses only the last row, at `cat`, because it scores what comes after the whole prompt.

   </details>

3. If ID `87` occurs twice in a prompt, what does each position receive from the embedding table? What can make those vectors differ later?

   <details>
   <summary>Answer</summary>

   Both positions receive the same row 87, `[0, 1]` in this example. The blocks can then update them differently, because each position sees a different set of earlier tokens.

   </details>

4. Replace “The cat” with “The dog.” Can this change the vector at the first position inside a block? Which part of the block lets the second position use the first position’s information?

   <details>
   <summary>Answer</summary>

   No. The causal mask lets the first position see only `The`, so a change at position 2 cannot reach it. Attention at the second position brings in information from the first, and the MLP then works on that updated vector.

   </details>

5. Why does a block add its update to the incoming vector instead of replacing it?

   <details>
   <summary>Answer</summary>

   Adding keeps what earlier blocks already found, so each block only has to contribute a change. If the update is `[0, 3]` and the vector is `[2, 1]`, the result is `[2, 4]`, and the original information is still part of it.

   </details>

6. A fourth candidate, `jumped`, has output row `[1, 3]`. With the final vector `[2, 1]`, what is its logit, and where does it rank?

   <details>
   <summary>Answer</summary>

   `2 × 1 + 1 × 3 = 5`. It ranks below `sat` (7) and `slept` (6) and above `ran` (2).

   </details>

7. `sat` has logit 7 and `slept` has logit 6. Which token does greedy decoding choose, and how often does sampling choose `slept` in the three-token example?

   <details>
   <summary>Answer</summary>

   Greedy decoding chooses `sat`, the highest score. Sampling chooses `slept` with probability about 26.8%, roughly one time in four.

   </details>

8. A reply is 300 tokens long. Roughly how many forward passes does it take, and what does the KV cache save in each pass after the first?

   <details>
   <summary>Answer</summary>

   About 300: one prefill pass that reads the prompt and yields the first token, then one pass per further token. The cache stores the keys and values of earlier positions, so each later pass processes only the newest token instead of the whole text again.

   </details>

9. A server runs Llama 3 8B for a single user on one H100 and gets well under the GPU’s arithmetic limit. Why, and what would raise its total throughput?

   <details>
   <summary>Answer</summary>

   Each decoding pass must read about 16 GB of weights to produce one token, so memory speed, not arithmetic, sets the pace. Batching many conversations into each pass lets one read of the weights serve all of them.

   </details>

# Sources

- [Touvron et al. — LLaMA architecture and model sizes, §2.2 and Table 2](https://arxiv.org/html/2302.13971v1)
- [Llama Team — *The Llama 3 Herd of Models*, Table 3 with layers, model dimension, and vocabulary size](https://arxiv.org/html/2407.21783v3)
- [Meta — Llama 3 transformer blocks and forward pass](https://github.com/meta-llama/llama3/blob/main/llama/model.py)
- [Meta — How Llama 3 uses the last position’s scores to generate the next token](https://github.com/meta-llama/llama3/blob/a0940f9cf7065d45bb6675660f80d305c041a754/llama/generation.py#L179-L185)
- [Elhage et al. — A Mathematical Framework for Transformer Circuits, residual streams and attention](https://transformer-circuits.pub/2021/framework/index.html)
- [Vaswani et al. — Attention Is All You Need, transformer architecture and attention figures](https://arxiv.org/abs/1706.03762)
- [PyTorch — Embedding](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Embedding.html), [Linear](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Linear.html), and [Softmax](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Softmax.html)
- [Hugging Face — Model outputs, including the shape of `logits`](https://huggingface.co/docs/transformers/main_classes/output)
- [Hugging Face — Generation strategies](https://huggingface.co/docs/transformers/en/generation_strategies)
- [Hugging Face — How key–value caching works](https://huggingface.co/docs/transformers/en/cache_explanation)
- [Kaplan et al. — *Scaling Laws for Neural Language Models*, §2.1 on forward-pass compute](https://arxiv.org/abs/2001.08361)
- [Pope et al. — *Efficiently Scaling Transformer Inference*, on memory costs at small batch sizes](https://arxiv.org/abs/2211.05102)
- [NVIDIA — H100 specifications, including memory bandwidth](https://www.nvidia.com/en-us/data-center/h100/)
