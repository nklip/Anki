# Softmax

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**Softmax turns a list of scores into a list of probabilities.** Every result is between 0 and 1, the results add up to 1 (100%), and a higher score always gets a bigger share. The scores can be any numbers, including negative ones.

## The rule in two steps

1. Raise `e` (about 2.718) to the power of each score. This makes every value positive and keeps the order.
2. Divide each value by the total of all the values, so the shares add up to 100%.

As a formula, for scores `x1` to `xn`:

```text
softmax(xi) = e^xi / (e^x1 + e^x2 + ... + e^xn)
```

A language model's raw scores are called **logits**. With logits 2, 1, and 0 for `cat`, `dog`, and `fox`, softmax gives 66.5%, 24.5%, and 9.0%. The [Logit](../Logit/Readme.md) card works through that arithmetic step by step.

## Why “soft” max

A **hard max** gives 100% to the single highest score and 0% to everything else. Softmax is the soft version: the favorite still gets the biggest share, but every option keeps some chance. Read the four rows of the diagram from top to bottom.

![softmax-soft-vs-hard-max.svg](images/softmax-soft-vs-hard-max.svg)

Smaller gaps between the scores (row A) make the shares flatter. Bigger gaps (row C) make softmax look almost like the hard max (row D). The order never changes: `cat` comes first in every row.

Language models use this effect on purpose. **Temperature** divides every logit by one number before softmax to make the choice flatter or sharper. See [Inference. From logits to text with decoding and sampling](../Inference.%20From%20logits%20to%20text%20with%20decoding%20and%20sampling/Readme.md).

The name is a little misleading. Softmax softens the question “which score is biggest?” (often called arg max), not the biggest value itself.

## Where you meet it

- **Next token:** the logits for every token in the vocabulary become the chances of each token coming next.
- **Attention:** scores between word positions become weights that add up to 1. See [Internals. Attention](../Internals.%20Attention/Readme.md).
- **Classifiers:** a model that sorts inputs into several classes outputs one probability per class.

## A trap when you code it

`e` raised to a large score is too big for a floating-point number. In Python, `math.exp(1002.0)` raises `OverflowError: math range error`. The fix is to subtract the largest score from every score first. The shares stay the same, because only the gaps between scores matter, and the largest power becomes `e^0 = 1`.

```python
import math

def softmax(scores):
    top = max(scores)
    powers = [math.exp(s - top) for s in scores]
    total = sum(powers)
    return [round(p / total, 3) for p in powers]

print(softmax([2.0, 1.0, 0.0]))
print(softmax([1002.0, 1001.0, 1000.0]))
```

```text
[0.665, 0.245, 0.09]
[0.665, 0.245, 0.09]
```

In real code, use a library function such as PyTorch's `torch.softmax` instead of writing your own.

# Sources

- [PyTorch: `torch.nn.Softmax`](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Softmax.html)

  Gives the softmax formula and states that the outputs lie in `[0, 1]` and sum to 1.

- [Goodfellow, Bengio, and Courville: Deep Learning, chapter 6 (softmax units)](https://www.deeplearningbook.org/contents/mlp.html)

  Uses softmax for a probability distribution over n classes and explains that the name relates to arg max, with “soft” meaning continuous and differentiable.

- [Goodfellow, Bengio, and Courville: Deep Learning, chapter 4 (overflow and underflow)](https://www.deeplearningbook.org/contents/numerical.html)

  Shows that softmax can overflow and that subtracting the largest input fixes this without changing the result.

- [Python: `math` module](https://docs.python.org/3/library/math.html)

  Defines `math.exp` and notes that `exp(1000.0)` raises `OverflowError`.

- [Hugging Face Transformers: Model outputs](https://huggingface.co/docs/transformers/main_classes/output)

  Describes language model `logits` as scores for each vocabulary token before softmax.

- [Vaswani et al.: Attention Is All You Need](https://arxiv.org/abs/1706.03762)

  Defines scaled dot-product attention, which applies softmax to query-key scores to get the weights on the values.
