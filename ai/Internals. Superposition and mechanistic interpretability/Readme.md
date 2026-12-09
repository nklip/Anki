# Internals. Superposition and mechanistic interpretability

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

A model can use the same numbers to represent several properties of its input. When it represents more properties than it has numerical coordinates by letting their directions overlap, researchers call this **superposition**. **Mechanistic interpretability** asks how the model uses those internal signals to produce a particular answer.

Superposition makes that investigation harder. In the two-number example below, two different combinations of features produce the same numbers. To learn which signals a language model uses, we can change one inside the model and see whether its prediction changes. A sentence about Anna and Ben shows how this test works.

**Why this matters:** superposition is why you cannot just open a model and label its neurons. The tools in this article are how researchers found millions of readable features in Claude 3 Sonnet, including the Golden Gate Bridge feature described in [Internals. Features and the linear representation hypothesis](../Internals.%20Features%20and%20the%20linear%20representation%20hypothesis/Readme.md).

**The seven questions:**

1. [What researchers can observe inside a model](#1-what-researchers-can-observe-inside-a-model)
2. [How three features can share two dimensions](#2-how-three-features-can-share-two-dimensions)
3. [How one feature can affect another feature’s score](#3-how-one-feature-can-affect-another-features-score)
4. [Why sparsity makes sharing easier](#4-why-sparsity-makes-sharing-easier)
5. [What one neuron can tell us](#5-what-one-neuron-can-tell-us)
6. [How a sparse autoencoder finds candidate features](#6-how-a-sparse-autoencoder-finds-candidate-features)
7. [Mechanistic interpretability in practice](#7-mechanistic-interpretability-in-practice)

## 1. What researchers can observe inside a model

Consider “Anna and Ben arrived. Ben gave the map to ___.” A language model assigns scores to possible next pieces of text, called **tokens**. A higher score for “Anna” than for “Ben” tells us which name the model favors. How did it reach that preference?

Researchers can record **activations**, the numbers the model computes as it processes the prompt. At one position in one layer, a list of those numbers is an **activation vector**. A **feature** is a property the model represents. For example, we might ask whether a vector carries information about which name appeared twice. We can record the numbers directly. Figuring out what they mean and how the model uses them takes an experiment.

In the map, follow the top row from text to scores. The dashed branches show where a researcher can inspect or change a vector during an experiment.

![where-this-fits.svg](images/where-this-fits.svg)

## 2. How three features can share two dimensions

Imagine a vector with two numbers. Each number is a **coordinate**, so the vector has two **dimensions**. Start at `[0, 0]`. In this toy model, switching on a feature adds a particular change to the vector. The arrow for that change shows the feature’s **direction**.

![overlapping-feature-directions.svg](images/overlapping-feature-directions.svg)

1. Feature A adds `[1, 0]`, one unit to the right.
2. Feature B adds `[0, 1]`, one unit up.
3. Feature C adds `[1, 1]`, one unit both right and up.

The model can distinguish A, B, and C when each appears alone. The ambiguity appears when A and B occur together. Adding their contributions gives `[1, 1]`, exactly the same pair as C alone. In real models the overlap can be partial.

A single feature can also use several coordinates, as shown in [Internals. Features and the linear representation hypothesis](../Internals.%20Features%20and%20the%20linear%20representation%20hypothesis/Readme.md). What makes this example *superposition* is that three feature directions share a space with only two dimensions.

## 3. How one feature can affect another feature’s score

Suppose we want one number that estimates the strength of C. A rule that turns a vector into a measurement is called a **readout**. Our toy readout averages the two coordinates. Both rows in the diagram use that same rule.

![interference-readout.svg](images/interference-readout.svg)

With C alone, the readout gives `(1 + 1) ÷ 2 = 1`. With A alone, it gives `(1 + 0) ÷ 2 = 0.5`. C is absent in the second case, yet A moves the first coordinate in a direction the readout counts toward C. That effect is **interference**.

If we report C only for scores above `0.75`, we can reject the signal from A alone. But A and B together still score `1`. Any rule looking only at those two coordinates must give the same answer for identical vectors.

```python
def readout(v):
    return (v[0] + v[1]) / 2

inputs = {"A": [1, 0], "B": [0, 1], "C": [1, 1], "A+B": [1, 1]}
for name, v in inputs.items():
    print(name, readout(v), readout(v) > 0.75)
# A 0.5 False / B 0.5 False / C 1.0 True / A+B 1.0 True
```

## 4. Why sparsity makes sharing easier

Feature activity is **sparse** when only a few of the possible features are active on a typical input. An inactive feature adds zero to the vector. When just one feature is active, the vector points in that feature’s direction. When several are active, their contributions add together.

In the grids, each row is one input and each column is one possible feature. Count the shaded squares in the first row. Seven of the eight features contribute to the vector in the dense example. Only one contributes in the sparse example.

![sparse-feature-activity.svg](images/sparse-feature-activity.svg)

Imagine 100 inputs to our two-coordinate model. Keep the rule from section 3 for detecting C. It reports C when the average of the two coordinates exceeds `0.75`.

| Active features | Number of inputs | Vector | Does the rule report C? |
| --- | ---: | --- | --- |
| A alone | 33 | `[1, 0]` | No |
| B alone | 33 | `[0, 1]` | No |
| C alone | 33 | `[1, 1]` | Yes |
| A and B together | 1 | `[1, 1]` | Yes (false alarm) |

The same two coordinates carry information about all three features. The rule picks up C all 33 times it appears and gives just one false alarm. **Sparsity helps here because the combination that mimics C is rare.** If A and B often occur together without C, the rule will often report C by mistake.

## 5. What one neuron can tell us

At a given position, a **neuron** in a model’s feed-forward layer produces one activation value. Researchers can look at inputs that give this neuron a high value and ask what they have in common. A neuron that responds to several seemingly unrelated properties is called **polysemantic**.

![polysemantic-neuron.svg](images/polysemantic-neuron.svg)

The bars show the **same neuron** on three groups of toy inputs. It responds strongly to French sentences (`0.9`) and to computer code (`0.8`), and weakly to ordinary English prose (`0.15`). Seeing only the French examples, we might label it “French”; the code examples show why that label would mislead.

Superposition is one possible explanation. Several feature directions could each contribute to this neuron’s value. Another possibility is that the two groups share a property we have overlooked. The bars alone cannot tell us which explanation holds.

## 6. How a sparse autoencoder finds candidate features

A **sparse autoencoder (SAE)** is a separate model that learns to rebuild saved activation vectors using a few contributions at a time. The language model stays fixed while the SAE learns. Follow the top row of the diagram from the original vector to its reconstruction.

![sparse-autoencoder.svg](images/sparse-autoencoder.svg)

1. The **encoder** takes the saved vector `[1, 1]` and assigns a strength to each candidate feature. Its **sparse code**, `[0, 0, 1]`, is wider than the input. It has three slots for two input coordinates, and only C is active.
2. The **decoder** has a learned collection of directions called a **dictionary**. It multiplies each direction by its strength and adds the results. With strength 1 for C and 0 for A and B, it rebuilds `[1, 1]`.
3. **Reconstruction error** measures what the SAE missed. Here the original and rebuilt vectors match exactly. During training, the aim is to keep the error small while using few active features.

Real SAEs are far wider. Gao and colleagues trained one with 16 million slots on GPT-4 activations, and Anthropic trained one with about 34 million on Claude 3 Sonnet.

Even zero error leaves a question open. In our toy model, A and B together would have produced the same saved vector as C alone. On real data, an SAE can also miss features or combine several patterns in one candidate. Researchers still have to test what a candidate represents and whether it affects behavior.

## 7. Mechanistic interpretability in practice

Return to “Anna and Ben arrived. Ben gave the map to ___.” We can guess “Anna” because Ben is the giver. **Mechanistic interpretability** asks how the model itself arrived at that prediction. Which parts picked up on the repeated name “Ben”? How did that information reach the part that assigns a score to “Anna”?

A set of connected model components that performs a particular computation is called a **circuit**. Suppose one component passes along a signal about the likely recipient. If the model uses that signal, replacing it with one from a sentence where Ben is the likely recipient should shift the scores toward Ben. The diagram shows how to test that prediction.

![testing-a-circuit.svg](images/testing-a-circuit.svg)

1. **Establish a baseline.** Run the original prompt and record the score for Anna minus the score for Ben. A positive difference favors Anna. The pairs in brackets in the diagram are internal activations. The name scores are measured *after* the rest of the model runs.
2. **Remove a contribution.** An **ablation** removes information at a chosen location, for example by setting a component’s output to zero. If it helped favor Anna, we predict a smaller score difference than in the baseline.
3. **Replace a contribution.** For **activation patching**, take a value from a second run, called the *donor*. Change the donor sentence to “Anna and Ben arrived. **Anna** gave the map to ___,” where Ben is the likely recipient. Copy the candidate component’s output at the final prompt position from the donor into the same location in the original run. If it carries recipient information, we predict a shift toward Ben.

As a **sanity check**, copy the original value back into place. The scores should match the baseline. For a **negative control**, use a donor that changes only “map” to “book” and patch the same component at the same position. Ben still gives the gift, so Anna is still the likely recipient. If the component specifically tracks the recipient, the difference between the name scores should stay close to the baseline.

A shift toward Ben that is larger than the control shift supports the hypothesis on these prompts. Other components may compensate for an ablation, and an edit may disturb more than one feature. Testing more prompts and locations helps narrow the explanation.

Wang and colleagues traced a circuit in GPT-2 small on sentences like this. Some components detected that a name appeared twice. Others used that information to steer attention away from the repeated name, helping later components raise the score of the other name. In the example above, that would favor “Anna.”

Ameisen and colleagues tested a different prediction about Michael Jordan’s sport. Suppressing a group of features associated with his name changed the model’s score for “basketball.”

## Check your understanding

1. A model scores “Anna” above “Ben.” What can you record inside the model to investigate that preference, and what would still need testing?

   <details>
   <summary>Answer</summary>

   **Record its activation vectors as it processes the prompt.** You can check whether their values track which name repeats. To learn whether the model uses that information to favor Anna, test what happens when you change it.

   </details>

2. In the two-dimensional example, you observe `[1, 1]`. Can you tell from that vector alone whether C was active?

   <details>
   <summary>Answer</summary>

   **No.** C alone gives `[1, 1]`, and A plus B gives exactly the same vector. The two coordinates contain no way to distinguish the cases.

   </details>

3. Only B is active, giving `[0, 1]`. What does the readout for C report, and why?

   <details>
   <summary>Answer</summary>

   **It reports `0.5`.** The readout averages the coordinates, so the second coordinate contributes even though B is the only active feature. This is interference.

   </details>

4. Suppose 20 inputs contain A and B together without C. How many false alarms will the C detector give on those inputs? Could a higher threshold remove them and still detect C alone?

   <details>
   <summary>Answer</summary>

   **All 20 inputs give false alarms.** A and B together produce `[1, 1]` and score `1`, exactly like C alone. Any threshold that accepts C alone also accepts all 20.

   </details>

5. A neuron responds strongly to French sentences. You then find equally strong responses to code. Can you use a high response alone to identify French?

   <details>
   <summary>Answer</summary>

   **No.** Either kind of input can give a high value. Several features could contribute to the neuron, or both groups could share a property you have yet to identify.

   </details>

6. An SAE selects only C and reconstructs `[1, 1]` with zero error. What has it established, and what is still uncertain?

   <details>
   <summary>Answer</summary>

   **C alone can rebuild the saved vector.** That establishes an accurate reconstruction. Whether C caused the original activation is still uncertain because A and B together fit the same numbers.

   </details>

7. You patch the same component twice. One donor changes the giver from Ben to Anna. The other changes the gift from a map to a book. Which result would support a role in tracking the recipient?

   <details>
   <summary>Answer</summary>

   **Changing the giver should shift the scores toward Ben, while changing the gift alone should have little effect on the score difference.** Ben can still score below Anna after the patch. What matters is how far the difference moved from the original baseline.

   </details>

# Sources

- [Meta, Llama 3 reference implementation of the transformer](https://github.com/meta-llama/llama3/blob/main/llama/model.py)
- [Elhage et al., Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html)
- [Cunningham et al., Sparse Autoencoders Find Highly Interpretable Features in Language Models](https://arxiv.org/abs/2309.08600)
- [Gao et al., Scaling and Evaluating Sparse Autoencoders](https://arxiv.org/html/2406.04093v1)
- [Templeton et al., Scaling Monosemanticity](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html)
- [Wang et al., Interpretability in the Wild — A Circuit for Indirect Object Identification in GPT-2 small](https://arxiv.org/html/2211.00593v1)
- [Ameisen et al., Circuit Tracing — Revealing Computational Graphs in Language Models](https://transformer-circuits.pub/2025/attribution-graphs/methods.html)
