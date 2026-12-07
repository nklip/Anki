# Logit

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A logit is the raw score a model gives each possible answer before the scores are turned into probabilities.** A higher logit means the model favors that answer more. Logits can be any number, positive or negative, and they do not have to add up to anything.

## Where logits come from

A **token** is a word, part of a word, or punctuation mark that a language model handles as one unit. After reading the text so far, the model's last step outputs one logit for every token in its vocabulary, often tens of thousands of numbers. In Hugging Face Transformers you see them as the `logits` field of the model output. For how the model computes them, see [Internals. The transformer forward pass](../Internals.%20The%20transformer%20forward%20pass/Readme.md).

## From logits to probabilities

**Softmax** turns logits into probabilities. It raises `e` (about 2.718) to the power of each logit, then divides each result by the total, so the shares add up to 100%.

Suppose the text is “I saw a” and the only candidates are `cat`, `dog`, and `fox`, with logits 2, 1, and 0. Read row A of the diagram from left to right.

![logit-scores-to-chances.svg](images/logit-scores-to-chances.svg)

```text
e^2 = 7.389   e^1 = 2.718   e^0 = 1.000   total = 11.107
cat: 7.389 / 11.107 ≈ 66.5%
dog: 2.718 / 11.107 ≈ 24.5%
fox: 1.000 / 11.107 ≈  9.0%
```

`fox` has a logit of 0 but still a 9% chance. A logit of 0 does not mean “impossible”, and a negative logit is not a negative probability.

## Only the gaps matter

Row B adds 10 to every logit, and the chances stay exactly the same. Adding 10 multiplies every `e` power by the same factor, and that factor cancels in the division. So one logit on its own tells you nothing; it only means something next to the other logits.

The gap is what counts. Each extra point of logit makes a token about 2.7 times as likely as the other. `cat` is one point above `dog`, so it is 66.5 ÷ 24.5 ≈ 2.7 times as likely.

## Try it in Python

```python
import math

tokens = ["cat", "dog", "fox"]
logits = [2.0, 1.0, 0.0]

powers = [math.exp(x) for x in logits]
total = sum(powers)

for token, power in zip(tokens, powers):
    print(token, round(power / total * 100, 1))
```

```text
cat 66.5
dog 24.5
fox 9.0
```

## Where the name comes from

In statistics, the **logit** of a probability `p` is `ln(p / (1 - p))`, the logarithm of the odds. With exactly two candidates, the gap between their logits equals this log of the odds. Machine-learning libraries use the word for any raw scores that go into softmax.

To see how the next token is picked from these probabilities, with greedy choice, temperature, top-k, and top-p, read [Inference. From logits to text with decoding and sampling](../Inference.%20From%20logits%20to%20text%20with%20decoding%20and%20sampling/Readme.md).

# Sources

- [Hugging Face Transformers: Model outputs](https://huggingface.co/docs/transformers/main_classes/output)

  Describes `logits` in causal language model outputs as scores for each vocabulary token before softmax, with shape `(batch_size, sequence_length, vocab_size)`.

- [PyTorch: `torch.nn.Softmax`](https://docs.pytorch.org/docs/stable/generated/torch.nn.Softmax.html)

  Gives the softmax formula and states that its outputs lie in `[0, 1]` and sum to 1.

- [PyTorch: `torch.nn.CrossEntropyLoss`](https://docs.pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html)

  Expects unnormalized logits, which do not need to be positive or sum to 1.

- [SciPy: `scipy.special.logit`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.logit.html)

  Defines the statistical logit as `log(p / (1 - p))` and its inverse, `expit`.
