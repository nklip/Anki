# Internals. The residual stream and normalization

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**The residual stream carries one running vector, or list of numbers, for each token position. Every part of every block reads that vector and adds an update to it. Normalization rescales what each part reads, so the numbers stay in a usable range.**

Why care? This running vector is the only way information gets from one block to the next. Adding updates, instead of replacing the vector, is what makes deep models trainable, and normalization keeps numbers that pass through dozens of blocks from growing until training becomes unstable.

In Python terms, each part of a block runs `x = x + update(norm(x))`, not `x = transform(x)`. This article follows one position, `cat` in “The cat,” through those additions with numbers you can check by hand. [Internals. Attention](../Internals.%20Attention/Readme.md) and [Internals. MLPs and mixture of experts](../Internals.%20MLPs%20and%20mixture%20of%20experts/Readme.md) explain how the two updates are calculated. This article covers what happens to them afterwards.

[**Prerequisites:** Tokens, vectors, and blocks](#prerequisites-tokens-vectors-and-blocks)

**The five questions:**

1. [What travels through a transformer block?](#1-what-travels-through-a-transformer-block)
2. [How does an update change the running vector?](#2-how-does-an-update-change-the-running-vector)
3. [Which vector gets normalized in a pre-norm block?](#3-which-vector-gets-normalized-in-a-pre-norm-block)
4. [How does LayerNorm center and rescale a vector?](#4-how-does-layernorm-center-and-rescale-a-vector)
5. [How does RMSNorm measure size?](#5-how-does-rmsnorm-measure-size)

[**Advanced:** What breaks without residuals and normalization](#advanced-what-breaks-without-residuals-and-normalization)

## Prerequisites: Tokens, vectors, and blocks

Four words are used throughout the article.

1. **Token.** A piece of text the model processes, such as a word. “The cat” is two tokens, so the model works on two **positions**.
2. **Vector and coordinate.** A **vector** is an ordered list of numbers, like a Python list of numbers with a fixed length. Each entry is a **coordinate**. Adding two vectors adds matching coordinates: `[1, 7] + [2, −1] = [3, 6]`. Real models use thousands of coordinates per position. Llama 3 8B uses 4,096. The examples here use two.
3. **Weight.** A number the model learned during training. Weights stay fixed while the model reads a prompt. The vectors are the working values that change.
4. **Block.** A transformer is a stack of repeated **blocks**. Each contains **attention**, which moves information between positions, and a **multilayer perceptron (MLP)**, a small network that works on each position separately. Llama 3 8B stacks 32 blocks.

For the whole path from text to the next token, see [Internals. The transformer forward pass](../Internals.%20The%20transformer%20forward%20pass/Readme.md).

## 1. What travels through a transformer block?

Each position starts with an **embedding**, a vector looked up for its token. From then on, that position’s vector travels through every block, and each block returns a vector of the same width for the same position.

![where-this-fits.svg](images/where-this-fits.svg)

**How to read the diagram.** In the top row, follow the vectors from “Embeddings” into “Repeated blocks.” The blue box enlarges one block. Inside it, follow the two `+` signs: each is where an update joins the running vector. The lines under the boxes, “carry input unchanged” and “carry updated vector,” are the direct paths around attention and the MLP. The bottom panel shows one step with numbers: `[1, 7]` is normalized and read, the component returns `[2, −1]`, and the original `[1, 7]` goes around to the addition, giving `[3, 6]`. Ignore the dashed research boxes here.

At `cat`, attention can bring in information from `The`, and the first `+` adds that update. The MLP then reads the result and produces the second update. Two positions enter the block and two leave it. Each passes its own vector to the next block.

## 2. How does an update change the running vector?

A **residual connection** gives the incoming vector a direct path around a component to an addition. The component supplies one change per coordinate, and the `+` adds them.

![residual-vector-updates.svg](images/residual-vector-updates.svg)

Follow just the `cat` position. The updates are given so you can trace the additions by hand.

1. **Attention update.** Start with `[1, 7]` and add `[2, −1]`. The result is `[1 + 2, 7 − 1] = [3, 6]`.
2. **MLP update.** Start with that result, `[3, 6]`, and add `[−1, 2]`. The vector passed to the next block is `[2, 8]`.

The width stays at two coordinates even though the values change. An update can also cancel an earlier contribution, so the stream holds the current sum, not a history of past values.

**Why add instead of replace?** The direct path means a component only has to learn the *change* it wants to make. If it has nothing useful to add, it can return roughly zero and the vector passes through untouched. He and colleagues introduced this idea for image networks in 2015. They showed that a 56-layer plain network had *higher training error* than a 20-layer one, and with residual connections they trained networks up to 152 layers deep.

Elhage and colleagues at Anthropic call the residual stream a **communication channel**: every attention and MLP part reads from it and writes to it, so block 20 can use what block 3 added. In Llama 3 8B, each position’s 4,096 coordinates receive 64 updates, two per block.

## 3. Which vector gets normalized in a pre-norm block?

**Normalization** rescales a vector’s coordinates so a component gets input on a consistent scale, no matter how large the running sum has grown. **Pre-norm** says *where* that happens: on the copy a component reads, before it calculates. In the diagram, start at `x = [3, 4]` and follow both paths to the `+`.

![pre-norm-read-and-add.svg](images/pre-norm-read-and-add.svg)

1. **Upper path.** Normalize the input. Attention or the MLP uses that version to calculate an update.
2. **Lower path.** Carry the original `[3, 4]` directly to the addition. If the upper path produces `[1, −2]`, the sum is `[3, 4] + [1, −2] = [4, 2]`.

The normalized copy is only read. It is never added. The block uses this pattern twice, and the MLP gets its own normalized copy of the sum *after* attention. Meta’s Llama 3 code says exactly this:

```python
h = x + attention(attention_norm(x))   # first +
out = h + feed_forward(ffn_norm(h))    # second +
```

`attention_norm` and `ffn_norm` are separate normalization layers with their own learned weights. After the last block, a **final norm** rescales the stream itself, the only place the full sum is normalized, before it becomes next-token scores. Llama 3 8B therefore has 32 × 2 + 1 = 65 normalization layers.

The original Transformer used **post-norm**: it normalized *after* each addition. Llama’s authors chose pre-norm for training stability, as the Advanced section explains.

## 4. How does LayerNorm center and rescale a vector?

**Layer normalization (LayerNorm)** works on one position’s vector at a time. It first subtracts the vector’s mean, or average, from every coordinate. This is **centering**. Then it divides by the **standard deviation**, a measure of how far the values spread around their mean. Follow the input `[2, 4]` across the diagram.

![layernorm-centering.svg](images/layernorm-centering.svg)

1. **Find the mean.** `(2 + 4) ÷ 2 = 3`.
2. **Subtract it from each coordinate.** The centered vector is `[2 − 3, 4 − 3] = [−1, 1]`. One entry is below the mean and the other is equally far above it.
3. **Rescale.** Square the centered values, average the squares, and take the square root: `√((1 + 1) ÷ 2) = 1`. Dividing by 1 leaves `[−1, 1]`.

The arithmetic here and in the next section omits **epsilon**, a tiny positive number that implementations add inside the square root so the division never divides by zero. Llama 3 uses `1e-5`. After normalizing, LayerNorm multiplies each coordinate by a learned scale and adds a learned offset, so the final output can have a mean other than zero. The original Transformer, GPT-2 and BERT use LayerNorm.

## 5. How does RMSNorm measure size?

**Root mean square normalization (RMSNorm)** skips the centering step and measures size from the original coordinates. The name gives the calculation in reverse order: square the values, take their mean, then take the square root. Llama uses RMSNorm for all 65 of its normalization layers.

![rmsnorm-scale.svg](images/rmsnorm-scale.svg)

1. **Measure the size of `[3, 4]`.** The squares are 9 and 16. Their mean is 12.5, and its square root is about 3.54.
2. **Divide both coordinates by that size.** `3 ÷ 3.54 ≈ 0.85` and `4 ÷ 3.54 ≈ 1.13`. Both stay positive because nothing was subtracted. Then each coordinate is multiplied by its learned scale. There is no offset.

The whole method is a few lines of Python, in the same shape as Meta’s Llama 3 code:

```python
import math

def rms_norm(x, scale, eps=1e-5):
    rms = math.sqrt(sum(v * v for v in x) / len(x) + eps)
    return [v / rms * s for v, s in zip(x, scale)]

rms_norm([3, 4], scale=[1, 1])   # ≈ [0.85, 1.13]
```

Why switch? Skipping the mean saves work. Zhang and Sennrich found task results similar to LayerNorm with 7% to 64% less running time, depending on the model and implementation.

Compare both methods on **the same input** `[3, 4]`, before learned adjustments. LayerNorm subtracts the mean 3.5 to get `[−0.5, 0.5]`, then divides by 0.5 to get `[−1, 1]`. RMSNorm gives about `[0.85, 1.13]`. Neither looks at other positions, and neither result is a probability.

## Advanced: What breaks without residuals and normalization

Each piece in this article prevents a specific failure.

| Remove or change | What goes wrong | Evidence |
| --- | --- | --- |
| Residual connections | Deeper networks train *worse*: a 56-layer plain network had higher training error than a 20-layer one. | He et al., 2015 |
| Pre-norm → post-norm | Training needs a carefully tuned **learning-rate warm-up**, a slow start, or it becomes unstable. | Xiong et al., 2020 |
| Final norm in a pre-norm model | The summed stream reaches the output layer without ever being rescaled. | Llama 3 code adds `self.norm` for this |

The **learning rate** sets how big a step training takes each time it adjusts the weights. Xiong and colleagues showed that in a post-norm Transformer, the gradients, the signals that say how to adjust each weight, are large near the output layer at the start of training. A large learning rate then makes training unstable, so post-norm models start with tiny steps and raise them slowly. With pre-norm, the gradients were well behaved from the start, and the warm-up could be dropped.

The additive design also helps research. Because the final vector is the embedding plus a sum of updates, researchers can split it into contributions per attention head and MLP. [Internals. Features and the linear representation hypothesis](../Internals.%20Features%20and%20the%20linear%20representation%20hypothesis/Readme.md) continues from there.

## Check your understanding

1. If “The cat” occupies two token positions, how many running vectors leave a block? Which component can bring information from `The` into the vector at `cat`?

   <details>
   <summary>Answer</summary>

   Two vectors leave the block, one per position. Attention at `cat` can use information from `The`. The MLP then processes each position’s updated vector separately.

   </details>

2. Suppose attention leaves a position at `[3, 6]` and the MLP supplies the update `[−3, 2]`. What vector goes to the next block?

   <details>
   <summary>Answer</summary>

   `[0, 8]`. Add matching coordinates: `3 − 3 = 0` and `6 + 2 = 8`. The update cancels the first value, and the vector still has two coordinates.

   </details>

3. Why can a residual block safely “do nothing,” and why does that help a deep network train?

   <details>
   <summary>Answer</summary>

   If the component returns an update of roughly zero, the direct path passes the vector through unchanged. Each component only has to learn a change, not rebuild the whole vector, so extra blocks do not have to hurt. Without this, He and colleagues saw a 56-layer plain network train worse than a 20-layer one.

   </details>

4. A pre-norm branch reads a normalized version of `[3, 4]` and returns an update of `[0, 0]`. Does the `+` output the normalized vector?

   <details>
   <summary>Answer</summary>

   No. It outputs `[3, 4]`. The direct path carries the original vector to the `+`, and adding a zero update leaves it unchanged. The normalized copy is only read.

   </details>

5. How many normalization layers does Llama 3 8B have, and why is there one after the last block?

   <details>
   <summary>Answer</summary>

   65: two per block for 32 blocks, plus the final norm. Inside the blocks only the copies that components read are rescaled, never the stream itself, so the final norm is the only place the full sum is normalized before it becomes next-token scores.

   </details>

6. LayerNorm receives `[4, 8]`. Ignoring epsilon and the learned adjustments, what do you get after centering and after rescaling?

   <details>
   <summary>Answer</summary>

   Centering gives `[−2, 2]` because the mean is 6. The standard deviation is 2, so dividing both centered coordinates by 2 gives `[−1, 1]`.

   </details>

7. For `[3, 4]`, which method leaves both coordinates positive before any learned adjustments? What explains the difference?

   <details>
   <summary>Answer</summary>

   RMSNorm. It divides 3 and 4 by the same positive size, so both stay positive. LayerNorm first subtracts their mean of 3.5, which makes the first coordinate negative and the second positive.

   </details>

8. A post-norm Transformer becomes unstable early in training unless the learning rate starts small. What did Xiong and colleagues find, and what fixes it?

   <details>
   <summary>Answer</summary>

   In post-norm, the gradients near the output layer are large at the start of training, so a large learning rate makes training unstable and a warm-up is needed. Moving normalization onto the branch input (pre-norm) keeps the gradients well behaved, so the warm-up can be dropped.

   </details>

# Sources

- [Elhage et al. — The residual stream as a communication channel](https://transformer-circuits.pub/2021/framework/index.html)
- [He et al. — Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)
- [Vaswani et al. — Normalization after residual addition in the original Transformer, §3.1](https://arxiv.org/html/1706.03762v7#S3.SS1)
- [Touvron et al. — Pre-normalization for training stability in LLaMA, §2.2](https://arxiv.org/html/2302.13971v1#S2.SS2)
- [Meta — Llama 3 RMSNorm, transformer blocks, and final normalization](https://github.com/meta-llama/llama3/blob/main/llama/model.py)
- [Xiong et al. — On Layer Normalization in the Transformer Architecture](https://arxiv.org/abs/2002.04745)
- [PyTorch — LayerNorm formula and learned parameters](https://docs.pytorch.org/docs/2.15/generated/torch.nn.LayerNorm.html)
- [PyTorch — RMSNorm formula and learned scale](https://docs.pytorch.org/docs/2.15/generated/torch.nn.RMSNorm.html)
- [Zhang and Sennrich — Root Mean Square Layer Normalization](https://arxiv.org/abs/1910.07467)
