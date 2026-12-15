# Activations

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**Activations are the intermediate values a neural network computes for a given input.** During **inference** (when a trained model generates an answer), the model’s learned **weights** stay fixed. Its activations depend on what it reads.

How does a model tell a fruit bat from a baseball bat? First look at one neuron, then use the Jacobian lens to study a pattern of activations.

1. [One word in two contexts](#1-one-word-in-two-contexts)
2. [What one neuron computes](#2-what-one-neuron-computes)
3. [What an activation tells you](#3-what-an-activation-tells-you)
4. [How the Jacobian lens works](#4-how-the-jacobian-lens-works)

## 1. One word in two contexts

A **token** can be a word or part of one. Our toy model treats each word as one token. In “The fruit bat” and “The baseball bat”, `bat` starts with the same **vector** (list of numbers), `[1, 1]`.

[Attention](../Internals.%20Attention/Readme.md) uses earlier words to update that vector. Each bar shows the starting value in blue and the update in green.

![bat-in-context.svg](images/bat-in-context.svg)

After `fruit`, the vector becomes `[4, 1]`. After `baseball`, it becomes `[1, 4]`. **Both the update and the resulting vector are activations.**

A **layer** is one stage of the model. Later layers use these numbers to [score possible next tokens](../Logit/Readme.md). That’s one **prediction**. If the model picks `flew`, it scores what could follow “The fruit bat flew”, perhaps `away`. This is how it generates an answer one token at a time.

## 2. What one neuron computes

A **neuron** multiplies each input by a **weight**, a number learned during training, then adds the results. With weights `1` and `−1`, this **weighted sum** is the first input minus the second.

An **activation function** turns the sum into the neuron’s output. The **rectified linear unit (ReLU)** turns negative sums into zero and keeps the rest.

| Input at `bat` | Weighted sum | Output after ReLU |
| --- | --- | --- |
| `[4, 1]` after `fruit` | `4 − 1 = 3` | `3` |
| `[1, 4]` after `baseball` | `1 − 4 = −3` | `0` |

**ReLU is the rule. The activation is the result.** For “The fruit bat”, find `3` on the horizontal axis. The point’s height gives the output, also `3`.

![relu-outputs.svg](images/relu-outputs.svg)

ReLU is **nonlinear**. Raising the sum from `−3` to `−2` leaves the output at zero. Raising it from `3` to `4` adds one to the output.

## 3. What an activation tells you

Does the neuron respond to flying mammals or to the word `fruit`? Compare its output at the third word of “The vampire bat” and “The fruit bowl”.

![activation-tests.svg](images/activation-tests.svg)

Does the neuron **influence the next token**? Run “The fruit bat” again, changing only this activation from `3` to `0`. If the probability of `flew` drops, the neuron helped make `flew` more likely here.

## 4. How the Jacobian lens works

The **Jacobian lens (J-lens)** estimates which tokens an activation pattern tends to favor. Choose a layer and the position of `bat`. The lens reads the **residual stream**, the vector passed between layers there.

### Why average across prompts?

Imagine increasing the vector’s first number by `0.01`. For prompt A, the first number in the final layer rises by about `0.002`. The ratio `0.002 / 0.01 = 0.2` measures its **sensitivity**. For prompt B, the effect is four times as large.

A **Jacobian** is a matrix (table) showing how sensitive each final value is to each input value. To find typical effects, researchers average across prompts and token positions, including effects at later positions. The first cell gives `(0.2 + 0.8) / 2 = 0.5`.

![jacobian-lens.svg](images/jacobian-lens.svg)

### From a vector to ranked tokens

The lens replaces the remaining layers with this average matrix. Multiplying it by `[4, 1]` at `bat` gives `[3, 1]`. Our toy output layer scores each token with its own weights.

| Token | Output weights | Score | Share |
| --- | --- | --- | --- |
| `flew` | `[1, 0]` | `3 × 1 + 1 × 0 = 3` | 73.1% |
| `broke` | `[0, 2]` | `3 × 0 + 1 × 2 = 2` | 26.9% |

[Softmax](../Softmax/Readme.md) converts scores to percentages. Here `flew` gets 73.1% **among just these two tokens**. The full lens compares the whole vocabulary.

### Reading the results

In Anthropic’s viewer, select the `^` in a face drawn with text. Pick a layer to see the highest-ranked tokens. Pin `nose` to follow its rank across layers.

![j-lens-readout.svg](images/j-lens-readout.svg)

At layer 42, `nose` ranks first. Its **lens score of 10.3%** suggests an association between `^` and a nose. The model may still assign `nose` a low probability as the next token.

As Claude Sonnet 4.5 counted to five, the lens showed `halfway` and `done`. Neither word appeared in the prompt or the reply.

### What the lens can miss

Strong effects like `+0.8` and `−0.8` cancel out in the average. The lens ranks single tokens, so it can miss ideas expressed in phrases. To test cause and effect, change an activation and compare next-token probabilities as in section 3.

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

   No. The lens uses an average. The model runs the remaining layers on this prompt and may favor another token.

   </details>

# Sources

- [NVIDIA TensorRT glossary — activations and weights](https://docs.nvidia.com/deeplearning/tensorrt/10.x.x/reference/glossary.html)
- [Hugging Face — How a language model generates text during inference](https://huggingface.co/learn/llm-course/chapter1/8?fw=pt)
- [Elhage et al. — A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html)
- [Vaswani et al. — Attention Is All You Need, sections 3.2–3.4](https://arxiv.org/html/1706.03762v7)
- [Google Machine Learning Crash Course — Activation functions](https://developers.google.com/machine-learning/crash-course/neural-networks/activation-functions)
- [SciPy — Softmax formula and examples](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.softmax.html)
- [OpenAI — Language models can explain neurons in language models](https://openai.com/index/language-models-can-explain-neurons-in-language-models/)
- [Meng et al. — Locating and Editing Factual Associations in GPT](https://rome.baulab.info/)
- [Gurnee et al. — Verbalizable Representations Form a Global Workspace in Language Models](https://transformer-circuits.pub/2026/workspace/index.html)
- [Anthropic — Jacobian lens implementation and viewer guide](https://github.com/anthropics/jacobian-lens#readme)
- [Anthropic — Text face example, position 28 at layer 42](https://raw.githubusercontent.com/anthropics/jacobian-lens/main/assets/slice_vis.png)
