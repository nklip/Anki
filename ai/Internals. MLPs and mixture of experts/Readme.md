# Internals. MLPs and mixture of experts

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A multilayer perceptron (MLP) is a small neural network inside every transformer block. Its job is to turn the numbers at one token position into an update for that position. A mixture of experts (MoE) keeps several MLPs in a block and runs only a few of them for each token.**

Why does a transformer need an MLP at all? Attention, the other half of a block, moves information *between* positions: it lets `bank` look at `river`. Something still has to *compute* with that information at each position, for example to turn “bank, after river” into features that predict words like `water` or `shore`. That is the MLP’s job, and it holds most of a dense model’s weights. In Llama 3 8B, the MLPs hold more than 5.6 billion of its roughly 8 billion parameters. Researchers have found that MLP layers behave partly like a memory of patterns learned from training text.

Making that memory bigger makes every token more expensive, because every token runs through every weight. A mixture of experts breaks that link. DeepSeek-V3 stores 671 billion parameters but uses only 37 billion for each token.

This article follows one small update from input to output with numbers you can check by hand. Then it shows how a router chooses which experts run, and what that choice costs in production.

[**Prerequisites:** Vectors, weights, and the running vector](#prerequisites-vectors-weights-and-the-running-vector)

**The seven questions:**

1. [Where does the MLP sit, and what is it for?](#1-where-does-the-mlp-sit-and-what-is-it-for)
2. [How does one vector become an update?](#2-how-does-one-vector-become-an-update)
3. [Why do the same weights give different updates?](#3-why-do-the-same-weights-give-different-updates)
4. [Why put a nonlinear rule in the middle?](#4-why-put-a-nonlinear-rule-in-the-middle)
5. [How does a gate change the calculation?](#5-how-does-a-gate-change-the-calculation)
6. [How does a mixture of experts choose what to run?](#6-how-does-a-mixture-of-experts-choose-what-to-run)
7. [Why count both total and active parameters?](#7-why-count-both-total-and-active-parameters)

[**Advanced:** Keeping experts busy in production](#advanced-keeping-experts-busy-in-production)

## Prerequisites: Vectors, weights, and the running vector

Four words are used throughout the article.

1. **Token and vector.** A **token** is a piece of text, such as a word or part of a word. The model keeps a **vector**, an ordered list of numbers, at each token position. Real models use thousands of numbers per position. The examples here use two so you can do the arithmetic by hand. [Internals. Tokens and tokenization](../Internals.%20Tokens%20and%20tokenization/Readme.md) and [Internals. Embeddings and position information](../Internals.%20Embeddings%20and%20position%20information/Readme.md) explain where the first vector comes from.
2. **Weight, or parameter.** A **weight** is a number the model learned during training. A **weighted sum** multiplies each input by a weight and adds the results. With inputs `2` and `1` and weights `3` and `−1`, the weighted sum is `2 × 3 + 1 × (−1) = 5`. Weights are also called **parameters**, and a model’s size is usually given as a parameter count.
3. **Block.** A transformer is a stack of repeated **blocks**. Each block contains attention followed by an MLP. Llama 3 8B has 32 blocks, and each has its own weights.
4. **Running vector.** Each block does not replace a position’s vector. It computes an **update** and adds it to the vector it received. The vector that keeps receiving these updates is called the **residual stream**, described in [Internals. The residual stream and normalization](../Internals.%20The%20residual%20stream%20and%20normalization/Readme.md). If a position holds `[3, 6]` and the MLP produces `[−1, 2]`, the next block receives `[2, 8]`.

For the whole journey from text to the next token, see [Internals. The transformer forward pass](../Internals.%20The%20transformer%20forward%20pass/Readme.md).

## 1. Where does the MLP sit, and what is it for?

![where-this-fits.svg — Inside a transformer block, attention gathers context and the feed-forward network updates each position](images/where-this-fits.svg)

Find the box labeled **MLP / MoE** in the enlarged block. Attention runs first and brings information from other allowed positions into the current one. By the time the MLP processes `bank`, the vector can already reflect whether the preceding word was `river` or `savings`. The MLP then works on that one position by itself. It never looks at another position. For the calculation that brings context across positions, see [Internals. Attention](../Internals.%20Attention/Readme.md).

The MLP is also called a **feed-forward network** because information flows one way, from its input through a hidden layer to its output. Its input is a normalized (rescaled) copy of the position’s running vector. Its output is an update of the same width. The second plus sign in the diagram adds that update to the running vector.

**What the MLP is for.** Attention mostly copies and mixes information that is already present at other positions. The MLP adds new information computed from what is there. Geva and colleagues described MLP layers as **key-value memories**. Some hidden units respond to patterns in the input, such as a phrase about a particular topic. When one responds, it adds an update that pushes the prediction toward words that often followed that pattern in training text. Interpretability work on individual MLP units is covered in [Internals. Features and the linear representation hypothesis](../Internals.%20Features%20and%20the%20linear%20representation%20hypothesis/Readme.md).

**Where the weights are.** In Llama 3 8B, each block’s MLP has about 176 million weights, and its attention has about 42 million. Across 32 blocks, the MLPs hold more than 5.6 billion of the model’s roughly 8 billion parameters. Most of the size of a dense model is MLP weights. This is why mixture of experts, which changes only the MLP, has such a large effect on model size.

## 2. How does one vector become an update?

![dense-mlp-example.svg — A two-number input expands to three numbers, passes through ReLU, and returns to two numbers](images/dense-mlp-example.svg)

Follow the token `The` in “The cat.” Suppose its input vector is `[2, 1]`. A **projection** makes new coordinates by taking several weighted sums of the inputs. Training learns those weights. Here is one small set of rules that produces the numbers in the diagram.

1. **Expand.** Call the input numbers `a` and `b`. Make three coordinates using `[a + b, b − a, a]`. With `a = 2` and `b = 1`, the result is `[3, −1, 2]`. Each intermediate coordinate is the value of one hidden **neuron**. We still have one token.
2. **Apply an activation.** An **activation function** transforms each intermediate value. Here the rule is the **rectified linear unit (ReLU)**, which keeps positive values and changes negative ones to zero. The three values become `[3, 0, 2]`.
3. **Project back.** Call those three values `p`, `q`, and `r`. Use `[p + r, p + q]` to get `[3 + 2, 3 + 0] = [5, 3]`. The MLP now has a two-number update that the block can add to this position’s running vector.

The same three steps fit in a few lines of Python:

```python
def relu(x):
    return max(0, x)

def toy_mlp(a, b):
    hidden = [a + b, b - a, a]          # 1. expand: 2 numbers -> 3
    p, q, r = [relu(h) for h in hidden] # 2. activation
    return [p + r, p + q]               # 3. project back: 3 -> 2

print(toy_mlp(2, 1))  # [5, 3]
```

Why expand at all? Each hidden neuron can respond to a different combination of the inputs, so more neurons can detect more patterns. The final projection mixes those responses into an update that fits the running vector. Real models expand a lot. The original Transformer went from 512 coordinates to 2,048 and back to 512. Llama 3 8B goes from 4,096 to 14,336 and back.

## 3. Why do the same weights give different updates?

![dense-weight-sharing.svg — The and cat pass through the same MLP with different input vectors](images/dense-weight-sharing.svg)

In a **dense** transformer MLP, every token position goes through the full network. Within one block, all positions share the same projection weights. A different block has its own weights.

Take the two positions in “The cat.” The first row reuses section 2’s calculation for `The`, giving the update `[5, 3]`. For `cat`, start with `[1, 0]` and apply exactly the same rules: `toy_mlp(1, 0)`. Expansion gives `[1, −1, 1]`, ReLU gives `[1, 0, 1]`, and the final projection gives `[2, 1]`. The updates differ only because the inputs differ.

Each row uses only its own input numbers, so the rows do not wait for each other. A GPU stacks all positions into one matrix and runs the MLP for all of them in a single matrix multiplication. That is a large part of why reading a long prompt is fast compared with writing the answer one token at a time, as [Inference. Prefill](../Inference.%20Prefill/Readme.md#3-how-can-the-model-read-the-prompt-in-parallel) explains.

## 4. Why put a nonlinear rule in the middle?

![nonlinear-activations.svg — ReLU has a sharp bend at zero, while SiLU changes smoothly](images/nonlinear-activations.svg)

Multiplying a number by 2 and then by 3 has the same effect as multiplying it once by 6. Projections behave the same way. If both stages only take weighted sums, they can be combined into one projection, and the expanded hidden layer would add nothing. A **nonlinear** rule in between, one that is not just a weighted sum, lets the result change in ways a single weighted sum cannot express. ReLU’s “negative becomes zero” is the simplest such rule: a neuron is either on or off depending on its input.

On each graph, choose an input on the horizontal axis and read its output on the vertical axis.

- **ReLU** has a sharp bend at zero. Its output is flat for negative inputs and follows the input for positive ones. It maps `−2`, `0`, and `2` to `0`, `0`, and `2`. The original Transformer used ReLU.
- **SiLU** stands for *sigmoid linear unit*, also called *Swish* here. It multiplies its input by a smooth factor between 0 and 1 that depends on the input. The same three inputs produce about `−0.24`, `0`, and `1.76`. A negative input can therefore carry a small negative value into the next calculation. Llama models use SiLU. GPT-2 used a similar smooth function called GELU.

## 5. How does a gate change the calculation?

![gated-mlp.svg — Two projections read the same input and their outputs are multiplied coordinate by coordinate](images/gated-mlp.svg)

The plain MLP decides *what* to add. A gated MLP also learns *how much* of each hidden value to let through, depending on the input. A **gate** is a multiplier computed from the input. Llama 3 uses a **Swish-gated linear unit (SwiGLU)** in its MLP. Two learned projections read the same token vector. One produces **content** values. The other passes its values through SiLU to produce one gate multiplier per content coordinate.

In this separate example, the content is `[2, 4]` and the multipliers **after SiLU** are `[0.5, 2]`. Multiply matching coordinates to get `[2 × 0.5, 4 × 2] = [1, 8]`. The first value is halved and the second is doubled. Although the smooth factor *inside* SiLU lies between 0 and 1, the *output* of SiLU can exceed 1 or be negative. A gate can therefore amplify a value or reverse its sign. A final projection turns the product into the update for this position.

```python
content = [2, 4]
gate = [0.5, 2]  # already passed through SiLU
gated = [c * g for c, g in zip(content, gate)]
print(gated)  # [1.0, 8]
```

Why pay for a third matrix? In Shazeer’s experiments, SwiGLU gave better language-model quality than the plain ReLU MLP for the same number of parameters and the same computation. To keep the parameter count equal, the hidden layer is made about two-thirds as wide. You can see this in Llama 3 8B: a plain MLP four times as wide as 4,096 would have 16,384 hidden units, but Llama’s gated MLP has 14,336. Llama’s reference code shrinks the width by two-thirds, then scales and rounds it.

## 6. How does a mixture of experts choose what to run?

![sparse-expert-routing.svg — The router sends one token to experts 1 and 3 and blends their two output vectors](images/sparse-expert-routing.svg)

Section 1 showed that most of a dense model’s weights are in its MLPs and that every token uses all of them. To make a model know more, you add MLP weights, and every token gets slower. A mixture of experts stores many MLPs but runs only a few for each token.

In a **sparse mixture of experts (MoE)**, a block has several MLPs with different weights. Each MLP is an **expert**. A small learned layer called the **router** scores the experts for the current token vector, and the top-scoring ones run for that position. *Sparse* means that most experts are skipped. The router is learned along with everything else during training.

Follow the arrows to the two experts marked **RUN**. Experts 1 and 3 each process the same token vector. The router assigns 75% to expert 1 and 25% to expert 3. Suppose their output vectors are `[4, 0]` and `[0, 8]`. The combined update is `0.75 × [4, 0] + 0.25 × [0, 8] = [3, 0] + [0, 2] = [3, 2]`. The next token can use a different pair. A SwiGLU gate scales individual coordinates inside one MLP. A router chooses among entire MLPs and weights their outputs.

Real models make different choices about how many experts to keep and run.

- **Switch Transformer** (Google, 2021) runs one expert per token, the simplest routing.
- **Mixtral 8×7B** (Mistral AI, 2023) has eight experts per block and runs two.
- **DeepSeek-V3** (2024) has 256 small routed experts per MoE block and runs eight of them. It adds one **shared expert** that runs for every token, so knowledge that every token needs does not have to be copied into many routed experts. Its first three blocks use an ordinary dense MLP.

Does each expert specialize in a subject? Mixtral’s authors counted how often the router selected each expert for arXiv papers, biology abstracts, and philosophy texts. They found no obvious topic pattern: the selection rates were similar across all three. The routing followed syntax more than subject. For example, consecutive tokens often went to the same expert. Here, *expert* names an MLP the router can choose, not a specialist in a field.

## 7. Why count both total and active parameters?

![active-and-total-parameters.svg — Mixtral stores eight experts per layer and selects two per token](images/active-and-total-parameters.svg)

**Total parameters** count the whole stored model. **Active parameters per token** count the parameters used on one token’s path through it, including shared components such as attention. A dense model has one number. An MoE model needs both, because they answer different questions.

In **Mixtral 8×7B**, each block has eight feed-forward experts and selects two for each token. In the diagram, experts **2 and 5** are marked **selected**. The “8×” counts the experts in each block. All eight share the same attention layer, so multiplying seven billion by eight would count shared weights repeatedly. Across the whole model, Mixtral has about **46.7 billion total parameters** and **12.9 billion active per token**. Dividing the total by four would also divide the shared components by four, even though each token still uses them.

Here is what each number tells you in production.

- **Total parameters set the memory bill.** Every expert must be loaded, because the next token might choose any of them. At 2 bytes per parameter, Mixtral’s weights alone take about 93 GB, too much for a single 80 GB GPU without compressing the weights.
- **Active parameters set the compute per token.** Mixtral does roughly the arithmetic of a 13-billion-parameter dense model for each token, while storing far more learned weights. DeepSeek-V3 uses about 5.5% of its parameters per token (37 of 671 billion).

Actual speed also depends on routing tokens and moving data between devices, which the next section covers.

## Advanced: Keeping experts busy in production

![expert-load-balancing.svg — Without balancing, expert 1 receives five tokens and two skip; with a balancing pressure, each of the four experts receives two](images/expert-load-balancing.svg)

A Java developer might picture the router as a load balancer in front of a server pool. It is not. A load balancer spreads requests evenly by design, using rules such as round-robin. The router chooses experts by content, and nothing in that choice keeps the load even. Balance has to be trained in.

Read the top panel. Eight tokens each pick one expert. Experts that win early receive more tokens, get more training, and become even more likely to win. This feedback loop is called **routing collapse**. Two problems follow.

1. **Wasted capacity.** Expert 4 is stored and paid for in memory but does no work.
2. **Overflow.** Many MoE systems give each expert a fixed number of slots per batch, its **capacity**. Switch Transformer computes it as tokens ÷ experts × a **capacity factor**, here `8 ÷ 4 × 1.5 = 3`. Expert 1 receives five tokens, so tokens `t5` and `t7` are **dropped**: they skip the expert, and the residual connection carries their vector to the next layer unchanged. The model then learns less from those tokens.

The bottom panel shows the goal: every expert receives two tokens and nothing is dropped. Models use two kinds of balancing pressure.

- **An auxiliary loss.** Switch Transformer adds an extra term to the training loss that grows when the experts are used unevenly. The weights are trained to reduce both the normal loss and this term. The DeepSeek-V3 authors note that if this term is too large, it hurts model quality.
- **A routing bias.** DeepSeek-V3 adds a per-expert number to the router’s scores, which is used only to pick experts. After each training step, it lowers the number for overloaded experts and raises it for underused ones. DeepSeek-V3 reports that it drops no tokens during training or inference.

**Why balance also matters for speed.** A large MoE model does not fit on one GPU, so its experts are spread across many GPUs. This is called **expert parallelism**. Each token’s vector has to be sent to the GPUs that hold its chosen experts, and the results sent back. If one expert is overloaded, its GPU becomes the slowest worker and every other GPU waits for it. DeepSeek-V3 also limits each token’s experts to at most four machines to keep that network traffic down.

## Check your understanding

1. A position holds `[3, 6]`, and the MLP produces the update `[−1, 2]`. What vector does the next block receive, and why does the MLP not simply replace the old vector?

   <details>
   <summary>Answer</summary>

   `[2, 8]`. The block adds the update to the running vector, so information from earlier blocks is carried forward while some of its numbers change.

   </details>

2. In “river bank” and “savings bank,” the MLP processes the `bank` position on its own. How can the earlier word still affect its update?

   <details>
   <summary>Answer</summary>

   Attention runs first and can bring information from the earlier word into the vector at `bank`. The MLP therefore receives different input numbers in the two contexts and can produce different updates.

   </details>

3. Why does replacing the dense MLP with experts change a model’s size so much more than changing attention would?

   <details>
   <summary>Answer</summary>

   Most of a dense transformer’s weights are in its MLPs. In Llama 3 8B, each block’s MLP has about 176 million weights against about 42 million for attention. Adding experts multiplies the biggest part of the model.

   </details>

4. After ReLU, the example has three numbers, `[3, 0, 2]`. Why does the MLP project back to two, and what update does it produce?

   <details>
   <summary>Answer</summary>

   The update needs two coordinates so the block can add it to the two-coordinate running vector. The rule `[p + r, p + q]` gives `[3 + 2, 3 + 0] = [5, 3]`.

   </details>

5. Suppose a third token enters the same dense MLP with input `[1, 0]`, exactly like `cat`. Will it receive the same MLP update in this example?

   <details>
   <summary>Answer</summary>

   Yes. The same input and the same weights give the same update, `[2, 1]`. The written token’s identity has no separate role in this calculation.

   </details>

6. A hidden coordinate is `−2`. What would the next projection receive from that coordinate with ReLU? What would it receive with SiLU? And what would happen to the MLP if there were no activation at all?

   <details>
   <summary>Answer</summary>

   ReLU passes on zero. SiLU passes on about `−0.24`, so that coordinate can still make a signed contribution. Without an activation, the two projections would combine into a single projection, and the hidden layer would add nothing.

   </details>

7. A SwiGLU branch produces content `[6, 4]` and multipliers `[0.5, 2]` after SiLU. What reaches the final projection?

   <details>
   <summary>Answer</summary>

   The vector is `[3, 8]`. Multiply coordinate by coordinate. The first gate scales 6 by one half, and the second scales 4 by two.

   </details>

8. Why is Llama 3 8B’s hidden layer 14,336 wide instead of four times 4,096?

   <details>
   <summary>Answer</summary>

   SwiGLU uses three matrices instead of two. Shrinking the hidden layer to about two-thirds keeps the parameter count close to a plain MLP’s, and Llama then scales and rounds that width.

   </details>

9. The router selects experts 1 and 3. Would changing only expert 2’s weights affect this token’s update if the routing decision stays the same?

   <details>
   <summary>Answer</summary>

   No. Only the outputs from experts 1 and 3 enter this token’s weighted sum. Expert 2 may affect a different token if the router selects it there.

   </details>

10. DeepSeek-V3 runs eight routed experts and one shared expert for each token. What is the shared expert for?

    <details>
    <summary>Answer</summary>

    It runs for every token, so common knowledge that all tokens need can live in one place. Otherwise the routed experts would each need their own copy of it.

    </details>

11. Mixtral uses two of eight experts in each block. Why does one token use more than one quarter of the model’s total parameters? Which number tells you how much GPU memory you need?

    <details>
    <summary>Answer</summary>

    The one-quarter fraction applies only to the expert weights. Each token also uses shared parameters, including attention and the routers. Memory depends on the total, because every expert must be loaded in case a token chooses it.

    </details>

12. During training, one expert keeps getting most of the tokens. What two problems does this cause, and what is one way models counteract it?

    <details>
    <summary>Answer</summary>

    Idle experts waste memory, and tokens beyond the busy expert’s capacity are dropped and skip that layer’s MLP. On many GPUs, the overloaded GPU also slows everyone down. Switch Transformer adds an auxiliary balancing loss. DeepSeek-V3 adjusts a per-expert routing bias instead.

    </details>

# Sources

- [Vaswani et al., *Attention Is All You Need*, §3.3 on position-wise feed-forward networks](https://arxiv.org/html/1706.03762v7)
- [Geva et al., *Transformer Feed-Forward Layers Are Key-Value Memories*](https://arxiv.org/abs/2012.14913)
- [PyTorch documentation for ReLU](https://docs.pytorch.org/docs/2.15/generated/torch.nn.ReLU.html) and [SiLU](https://docs.pytorch.org/docs/2.15/generated/torch.nn.SiLU.html)
- [OpenAI’s GPT-2 reference implementation, including its GELU MLP](https://github.com/openai/gpt-2/blob/master/src/model.py)
- [Meta’s Llama 3 reference implementation of the feed-forward network and residual addition](https://github.com/meta-llama/llama3/blob/main/llama/model.py)
- [Llama Team, *The Llama 3 Herd of Models*, Table 3 with model and FFN dimensions](https://arxiv.org/html/2407.21783v3)
- [Shazeer, *GLU Variants Improve Transformer*, including the SwiGLU equation and the two-thirds width](https://arxiv.org/html/2002.05202v1)
- [Jiang et al., *Mixtral of Experts*, §§2 and 5 on expert routing and selection across topics](https://arxiv.org/html/2401.04088v1)
- [Mistral AI on Mixtral’s total and active parameter counts](https://mistral.ai/news/mixtral-of-experts/)
- [Fedus, Zoph, and Shazeer, *Switch Transformers*, on single-expert routing, expert capacity, and the load-balancing loss](https://arxiv.org/abs/2101.03961)
- [DeepSeek-AI, *DeepSeek-V3 Technical Report*, on shared experts, auxiliary-loss-free balancing, and node-limited routing](https://arxiv.org/html/2412.19437v2)
- [DeepSeek-AI, *Insights into DeepSeek-V3*, on routing each token to at most 4 nodes](https://arxiv.org/html/2505.09343v1)
- [DeepSeek-V3 model configuration](https://github.com/deepseek-ai/DeepSeek-V3/blob/main/inference/configs/config_671B.json)
