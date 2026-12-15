# Activations

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**Activations are the intermediate values a neural network computes for a particular input.** During **inference** (making predictions), the model’s learned **weights** stay fixed. Its activations depend on what it reads.

How can a model tell a fruit bat from a baseball bat? Follow one neuron’s response, then use the Jacobian lens to read a whole vector.

1. [One word in two contexts](#1-one-word-in-two-contexts)
2. [What one neuron computes](#2-what-one-neuron-computes)
3. [What an activation tells you](#3-what-an-activation-tells-you)
4. [How the Jacobian lens works](#4-how-the-jacobian-lens-works)

## 1. One word in two contexts

A **token** is a piece of text. Our toy model treats each word as one token and looks up a **vector**, an ordered list of numbers, for each. In both prompts, `bat` is the third token and starts with `[1, 1]`.

[Attention](../Internals.%20Attention/Readme.md) uses earlier words to update the vector at `bat`. In each bar, add the green update to the blue starting value.

![bat-in-context.svg](images/bat-in-context.svg)

After `fruit`, the vector becomes `[4, 1]`. After `baseball`, it becomes `[1, 4]`. **Both the update and the resulting vector are activations.** Later layers can use the difference to [score possible next tokens](../Logit/Readme.md) like `flew` or `broke`.

## 2. What one neuron computes

A **neuron** combines several numbers into one output. It multiplies each input by its weight and adds the products. With weights `1` and `−1`, this **weighted sum** is the first input minus the second.

An **activation function** turns the sum into the neuron’s output. The **rectified linear unit (ReLU)** replaces negative sums with zero and leaves the rest unchanged.

| Input at `bat` | Weighted sum | Output after ReLU |
| --- | --- | --- |
| `[4, 1]` after `fruit` | `4 − 1 = 3` | `3` |
| `[1, 4]` after `baseball` | `1 − 4 = −3` | `0` |

Read the sum horizontally and the output vertically. **ReLU is the rule.** For “The fruit bat”, the **activation** is `3`.

![relu-outputs.svg](images/relu-outputs.svg)

The bend makes ReLU **nonlinear**. Raising the sum from `−3` to `−2` leaves the output at zero. Raising it from `3` to `4` increases the output by one.

## 3. What an activation tells you

Does the neuron respond to flying mammals or to the word `fruit`? Compare what each explanation predicts at the third token of “The vampire bat” and “The fruit bowl”.

![activation-tests.svg](images/activation-tests.svg)

To test whether the neuron **affects the prediction**, run “The fruit bat” again, changing only its activation from `3` to `0`. If the probability of `flew` drops, the neuron helped favor `flew` here.

## 4. How the Jacobian lens works

The **Jacobian lens (J-lens)** estimates which tokens an activation pattern tends to promote. Pick a layer and token position. The lens reads the **residual stream** there, the vector a transformer’s layers pass along and update.

### Why average across prompts?

If you nudge one entry, how much would each final-layer value change? A **Jacobian** is a matrix (table) of these sensitivities. A single prompt can’t tell us which effects recur across contexts. In the diagram, the same nudge has four times the effect in B as in A.

To estimate the typical effect, researchers average sensitivities across many prompts and positions, including effects on current and later tokens. This gives one matrix per layer. Follow the average `(0.2 + 0.8) / 2 = 0.5` into the first cell.

![jacobian-lens.svg](images/jacobian-lens.svg)

### From a vector to ranked tokens

The lens applies that average matrix to the **current prompt’s vector**. For “The fruit bat”, `[4, 1]` becomes `[3, 1]`. Suppose our toy output layer scores two tokens directly from this pair. Each token has its own weights.

| Token | Output weights | Score | Share |
| --- | --- | --- | --- |
| `flew` | `[1, 0]` | `3 × 1 + 1 × 0 = 3` | 73.1% |
| `broke` | `[0, 2]` | `3 × 0 + 1 × 2 = 2` | 26.9% |

[Softmax](../Softmax/Readme.md) gives `flew` the larger share, `e³ / (e³ + e²) ≈ 0.731`. Here `e ≈ 2.718`. The percentages cover just these two tokens. A full readout includes the whole vocabulary.

### Reading the results

In Anthropic’s viewer, select a layer and position to see the top tokens. Pin a token to track its rank across layers. Below, follow `nose` at the `^` in a face drawn with text.

![j-lens-readout.svg](images/j-lens-readout.svg)

At layer 42, `nose` ranks first with a **lens score** of `10.3%`. This points to a concept the model could express. The model’s next-token probabilities can differ.

As Claude Sonnet 4.5 counted to five, the lens showed `halfway` and `done`. Neither word appeared in the prompt or the reply.

### What the lens can miss

Averaging can hide a strong effect. Sensitivities of `+0.8` and `−0.8` cancel out. The lens also ranks individual tokens, so a concept expressed by a phrase can be hard to spot. To test whether an activation affected an answer, change it and compare predictions as in section 3.

## Check your understanding

1. Why can `bat` have different vectors if both start at `[1, 1]`?

   <details>
   <summary>Answer</summary>

   Attention adds a different update because the preceding word changed.

   </details>

2. What does the neuron output for `[2, 5]`? Which numbers are its weights?

   <details>
   <summary>Answer</summary>

   The weights are `1` and `−1`. They give a sum of `2 − 5 = −3`, so ReLU returns `0`.

   </details>

3. The neuron also responds strongly to “The fruit bowl”. Which explanation does this weaken?

   <details>
   <summary>Answer</summary>

   It weakens the idea that the neuron responds only to flying mammals. Both prompts contain `fruit`.

   </details>

4. If `nose` ranks first at layer 42, must the model say it next?

   <details>
   <summary>Answer</summary>

   No. The lens uses an average across many contexts. The model runs the remaining layers to predict the next token for this prompt.

   </details>

# Sources

- [NVIDIA TensorRT glossary — activations and weights](https://docs.nvidia.com/deeplearning/tensorrt/10.x.x/reference/glossary.html)
- [Elhage et al. — A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html)
- [Vaswani et al. — Attention Is All You Need, sections 3.2–3.4](https://arxiv.org/html/1706.03762v7)
- [Google Machine Learning Crash Course — Activation functions](https://developers.google.com/machine-learning/crash-course/neural-networks/activation-functions)
- [SciPy — Softmax formula and examples](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.softmax.html)
- [OpenAI — Language models can explain neurons in language models](https://openai.com/index/language-models-can-explain-neurons-in-language-models/)
- [Meng et al. — Locating and Editing Factual Associations in GPT](https://rome.baulab.info/)
- [Gurnee et al. — Verbalizable Representations Form a Global Workspace in Language Models](https://transformer-circuits.pub/2026/workspace/index.html)
- [Anthropic — Jacobian lens implementation and viewer guide](https://github.com/anthropics/jacobian-lens#readme)
- [Anthropic — Text face example, position 28 at layer 42](https://raw.githubusercontent.com/anthropics/jacobian-lens/main/assets/slice_vis.png)
