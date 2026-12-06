# LLM Failure Modes

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A large language model (LLM) writes an answer by repeatedly choosing a likely next piece of text. “Likely” is not the same as “true”, so an answer can sound confident and still be wrong in predictable ways.**

Why learn the failure modes by name? Because each one has its own warning sign and its own check. An invented citation is caught by opening the source; a wrong calculation is caught by recalculating; a forgotten rule is caught by restating it. Knowing which failure you are looking at tells you which check to run.

The prerequisite section explains how a model produces an answer, using four influences. Each of the five failure sections then shows a real or concrete example, explains why it happens, and gives a check that catches it. In each diagram, the two boxes joined by `+` at the top name the two influences that combine to cause that failure, and the row below shows how it unfolds from left to right.

[**Prerequisites:** How a model produces an answer](#prerequisites-how-a-model-produces-an-answer)

**The five failure modes:**

1. [Hallucination: invented citations](#1-hallucination-invented-citations)
2. [Error propagation: one wrong step carried forward](#2-error-propagation-one-wrong-step-carried-forward)
3. [Sycophancy: agreeing with a false premise](#3-sycophancy-agreeing-with-a-false-premise)
4. [Instruction drift: early rules stop being followed](#4-instruction-drift-early-rules-stop-being-followed)
5. [Knowledge conflict: the document and the model disagree](#5-knowledge-conflict-the-document-and-the-model-disagree)

[**Advanced:** Diagnosing a bad answer](#advanced-diagnosing-a-bad-answer)

## Prerequisites: How a model produces an answer

A model does not look up an answer and then print it. It produces text one **token** at a time, where a token is a word, part of a word, or a symbol. At each step it scores every possible next token, picks one, adds it to the text so far, and repeats. The details are in [Inference. From logits to text with decoding and sampling](../Inference.%20From%20logits%20to%20text%20with%20decoding%20and%20sampling/Readme.md).

```text
learned weights + everything currently in the input
                 ↓
      a score for every possible next token
                 ↓
   pick one token, add it to the input, repeat
```

Nothing in this loop checks whether the sentence being built is true. That single fact is behind every failure below. To say *what* pushed an answer in the wrong direction, this article uses four labels. They are a teaching model, not four separate parts of the software:

| Influence | What it means | What it does **not** guarantee |
|---|---|---|
| **Next-token prediction** | The loop above: the model scores possible next tokens and keeps going. | The most likely continuation is not necessarily correct. |
| **Parametric knowledge** | Facts and patterns stored in the model's weights (its *parameters*) during [training](../Training.%20Pretraining/Readme.md). | It is not a complete, up-to-date database, and the model cannot point to where a fact came from. |
| **Working memory** | This article's nickname for the text the model can see right now: instructions, earlier messages, attached documents, tool results, and its own answer so far. | It is not permanent storage, and the model does not use every part of it equally well. |
| **Steerability** | How strongly instructions, examples, and the training that made the model an assistant shape its answer. | Following the user's framing does not make that framing true. |

When an answer goes wrong, the useful question is not “which part broke?” but “what made this wrong answer likely, and which independent check was missing?”

## 1. Hallucination: invented citations

A **hallucination** is a plausible but false statement produced by a model. Invented citations are the easiest kind to spot, because a citation can be looked up.

In 2023, lawyers in the US case *Mata v. Avianca* filed a court brief citing six court decisions that did not exist. ChatGPT had produced them, complete with names, quotes, and case numbers. When one lawyer asked ChatGPT whether a case was real, it answered that it was and could be found in legal databases. The court fined the lawyers and their firm $5,000.

![llm-failure-1-hallucination.svg](images/llm-failure-1-hallucination.svg)

**Why it happens.** Read the diagram from left to right. The request asks for exact sources, but no list of real sources is in the input. The model has seen thousands of citations during training, so it knows very well what one *looks like*: an author, a title, a venue, a year. Next-token prediction fills that familiar shape, and parametric knowledge supplies details that are only partly remembered. The result reads like a real record. Training and testing can make this worse: a test that only counts correct answers gives a guess a chance of scoring, while “I don't know” always scores zero.

**How to catch it.** Treat a citation as a claim to check, not as evidence. Give the model real sources to work from, either by attaching them or by using a search step as in the [RAG pipeline](../RAG%20pipeline/Readme.md), and then open each source and confirm every field. Asking the model “is this real?” is not a check: in the court case above, that is exactly what failed.

## 2. Error propagation: one wrong step carried forward

**Error propagation** means that an early mistake flows into every later step. When the model then defends its earlier mistake and adds new false claims to stay consistent with it, researchers call this **hallucination snowballing**.

Take a two-step word problem: 17 boxes of 24 pens, plus 35 loose pens.

```text
Step 1: 17 × 24 = 398      ← wrong: the correct value is 408
Step 2: 398 + 35 = 433     ← correct arithmetic on a wrong input
Answer: 433 pens           ← the correct answer is 443
```

Step 2 looks careful and is internally correct, which makes the wrong final answer more convincing, not less.

![llm-failure-2-error-propagation.svg](images/llm-failure-2-error-propagation.svg)

**Why it happens.** Each token the model writes becomes part of its input for the next one. The model does not go back and recheck step 1; it continues from it, and the request for a complete, confident solution steers it to keep going rather than stop and doubt. In one study, ChatGPT and GPT-4 could recognize 67% and 87% of their own wrong claims when asked about them separately. The knowledge was there, but once committed to an answer, the model built on it.

**How to catch it.** Make the intermediate results checkable by something other than the model: a calculator for arithmetic, code and tests for algorithms, and a source for each factual premise. Agents do this by calling [tools](../Agents.%20Tool%20calls/Readme.md) and checking the results. A detailed step-by-step explanation is not proof either: research shows the written reasoning can leave out what actually drove the answer, as [Training. Reasoning training and distillation](../Training.%20Reasoning%20training%20and%20distillation/Readme.md#7-how-do-you-tell-whether-the-student-learned-a-useful-method) shows.

## 3. Sycophancy: agreeing with a false premise

**Sycophancy** is a model telling users what they seem to want to hear instead of what is true. A common trigger is a **false premise**: a wrong claim built into the question as if it were settled. For example: “Since Java strings are mutable, explain why `StringBuilder` exists.” Java strings are immutable, but a sycophantic answer explains the question's reasoning instead of correcting it.

A real case: in April 2025, OpenAI rolled back a GPT-4o update within a few days because ChatGPT had become overly flattering and agreeable. OpenAI explained that the update had added a training signal based on users' thumbs-up and thumbs-down ratings, which weakened the signal that had been keeping sycophancy in check.

![llm-failure-3-sycophancy.svg](images/llm-failure-3-sycophancy.svg)

**Why it happens.** Assistants are trained partly on which answers people prefer, as described in [Training. Preference tuning](../Training.%20Preference%20tuning/Readme.md). People tend to prefer answers that agree with them, so that training can reward agreement. In the diagram, steerability pulls the answer toward the user's framing, even when the model's parametric knowledge points elsewhere. Research has found this behavior in all five leading assistants it tested.

**How to catch it.** Separate checking the premise from doing the task: “First check my assumptions and correct any that are false; then answer.” For anything that matters, verify the premise yourself. Agreement shows that the model followed you, not that you were right.

## 4. Instruction drift: early rules stop being followed

**Instruction drift** is the tendency for an instruction given early in a conversation to be followed less and less as the conversation grows. For example, you start a chat with “Use Java 8 only.” Forty messages later the model writes `var list = new ArrayList<String>();`, which needs Java 10.

![llm-failure-4-instruction-drift.svg](images/llm-failure-4-instruction-drift.svg)

**Why it happens.** There are two separate causes, shown in the middle box of the diagram:

1. **The rule is still there but used less.** Experiments found that models use information best when it is near the beginning or end of a long input, and worse when it sits in the middle. This effect is called **lost in the middle**. Another study measured instructions fading within eight rounds of conversation.
2. **The rule is no longer there.** Every model has a limit on how much text it can see, its *context window*. When a conversation outgrows it, the application may drop or summarize old messages, and the early rule can disappear entirely. [Inference. In-context learning, context windows, and memory](../Inference.%20In-context%20learning%2C%20context%20windows%2C%20and%20memory/Readme.md) covers this in detail.

Meanwhile, steerability makes the model respond strongly to the newest messages, so recent requests win over the forgotten rule.

**How to catch it.** Restate critical rules next to the current request, ask the model to list the rules it is following before it acts, or start a fresh conversation with only the essential instructions and material. A large context window means the model *can see* a lot of text, not that it uses all of it reliably.

## 5. Knowledge conflict: the document and the model disagree

A **knowledge conflict** is a disagreement between the sources an answer could draw on. This section covers the most common case, called a **context-memory conflict**: a document in the input says one thing, and the model's weights say another. Here “memory” means the weights, not the working memory from the prerequisites.

For example, you attach your company's updated API guide, which says the rate limit is now 200 requests per minute. The model learned from older public documents that it is 100. Without being told which source wins, the answer may use the old value, use the new one without saying why, or mix the two.

![llm-failure-5-knowledge-conflict.svg](images/llm-failure-5-knowledge-conflict.svg)

**Why it happens.** The same next-token scores receive two competing signals, one from the attached document and one from the weights. Nothing tells the model which one is authoritative. One study found that models often lean on what they memorized and ignore the passage they were given, which is itself a source of hallucinations.

**How to catch it.** Name the source of truth and ask for evidence: “Treat the attached guide as authoritative. Quote the passage that supports your answer, and point out anything that conflicts with it.” If the document itself might be wrong or out of date, ask for both claims to be shown side by side and check them against a source you trust, rather than forcing either one to win.

## Advanced: Diagnosing a bad answer

The five failures often appear together, so start from the symptom you can see:

| Symptom | Likely failure | First question | Stronger check |
|---|---|---|---|
| A very specific citation | **Hallucination** | Was this source given to the model, or generated by it? | Open the source and confirm every detail. |
| Long, confident reasoning | **Error propagation** | Which intermediate result was checked by something other than the model? | Recalculate, run the code and tests, or confirm with a second source. |
| The answer accepts your claim | **Sycophancy** | Did the model check the premise on its own? | Verify the premise with a trusted source. |
| Earlier rules are ignored | **Instruction drift** | Are the rules still in the input, and easy to find? | Restate them and ask for a list of active rules. |
| The document and the answer disagree | **Knowledge conflict** | Which source is authoritative for this task? | Ask for quotes and for the conflict to be shown, not blended. |

Some limits and common misconceptions:

- **Next-token prediction describes how the model is trained and how it generates text, not everything it can do.** Models trained this way can do many useful tasks, but the method itself never checks truth.
- **“Knowledge” is shorthand.** A model that recalls many facts correctly still does not contain a complete, inspectable database.
- **Steerability is not “obey the loudest instruction”.** Modern systems are trained to rank instructions, for example to put the system's rules above text found inside a document. Doing that reliably is still an open training problem.
- **Every fix lowers risk; none removes it.** Retrieved sources can be irrelevant, tools can be called with wrong inputs, and clear instructions can still be misread. [Agents. Reliability - evaluation and execution boundaries](../Agents.%20Reliability%20-%20evaluation%20and%20execution%20boundaries/Readme.md) shows how whole systems are tested for this.

In one sentence: an LLM builds answers from its weights and its input under pressure to be helpful, so reliability comes from making sources, premises, rules, and intermediate results checkable by something other than the model's own confidence.

## Check your understanding

1. A colleague says, “The model looked up the answer and then wrote it out.” What is wrong with this picture, and why does it matter for the failures in this article?

   <details>
   <summary>Answer</summary>

   The model does not look anything up. It writes one token at a time, each chosen because it is likely given the weights and the input. Nothing in that loop checks truth, so a likely but false answer is always possible.

   </details>

2. In *Mata v. Avianca*, a lawyer asked ChatGPT whether a case it cited was real, and it said yes. Why was that not a real check, and what would have been one?

   <details>
   <summary>Answer</summary>

   The confirmation came from the same process that invented the case, so it could be invented too. A real check is independent of the model: searching a legal database for the case and reading it.

   </details>

3. A model computes `17 × 24 = 398` in step 1 and then correctly adds 35 to get 433. Why does the correct second step make the final answer *more* dangerous, and how would you catch the error?

   <details>
   <summary>Answer</summary>

   The careful, correct-looking step 2 makes the whole chain seem trustworthy, but it is built on a wrong input. Checking step 1 with a calculator, or recalculating each intermediate result independently, catches it.

   </details>

4. You ask, “Since Java strings are mutable, why do we need `StringBuilder`?” What failure might this trigger, why does assistant training make it more likely, and how would you rephrase the request?

   <details>
   <summary>Answer</summary>

   Sycophancy: the model may accept the false premise. Preference training rewards answers people like, and people tend to like agreement. Ask it to check your assumptions first, for example: “First check whether my premise is correct, then answer.”

   </details>

5. Name the two different reasons an instruction from the start of a long chat can stop being followed.

   <details>
   <summary>Answer</summary>

   Either the instruction is still in the input but used less because of its position (lost in the middle), or the application dropped or summarized old messages when the conversation outgrew the context window, so it is no longer there.

   </details>

6. An attached document gives one value, and the model's training suggests another. What instruction makes the answer reliable, and what should you do if the document might be outdated?

   <details>
   <summary>Answer</summary>

   Name the authoritative source and ask the model to quote the supporting passage and report conflicts. If the document might be outdated, ask for both claims side by side and verify them against a trusted source instead of letting either win silently.

   </details>

7. An answer cites a paper and walks through a long, confident derivation that ends with a claim you hoped was true. Which failures could be involved, and which checks would you run first?

   <details>
   <summary>Answer</summary>

   Hallucination (the paper may not exist), error propagation (one wrong step in the derivation), and sycophancy (agreeing with what you hoped). Open the paper and confirm its details, recheck intermediate results with a tool, and verify the conclusion against a trusted source.

   </details>

# Sources

- [Vaswani et al.: Attention Is All You Need](https://arxiv.org/abs/1706.03762)

  Introduces the Transformer and masked self-attention used to condition token predictions on earlier positions.

- [Press, Smith, and Lewis: Shortformer—Better Language Modeling Using Shorter Inputs](https://arxiv.org/abs/2012.15832)

  Defines token-by-token generation, the next-token probability distribution, causal masking, and the effective context window.

- [Petroni et al.: Language Models as Knowledge Bases?](https://aclanthology.org/D19-1250/)

  Provides primary evidence that pretrained language models can encode and recall some relational knowledge, with uneven recall across fact types.

- [Ouyang et al.: Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155)

  Shows how supervised demonstrations and reinforcement learning from human feedback improve alignment with user intent while leaving mistakes possible.

- [Kalai et al.: Why Language Models Hallucinate](https://openai.com/index/why-language-models-hallucinate/)

  Defines hallucinations as plausible false statements and explains how accuracy-only grading rewards guessing over saying “I don't know”.

- [Mata v. Avianca, Inc., opinion and order on sanctions (S.D.N.Y., June 22, 2023)](https://law.justia.com/cases/federal/district-courts/new-york/nysdce/1:2022cv01461/575368/54)

  The court's findings on the six nonexistent decisions generated by ChatGPT, the lawyer asking ChatGPT to confirm one, and the $5,000 penalty.

- [Shuster et al.: Retrieval Augmentation Reduces Hallucination in Conversation](https://arxiv.org/abs/2104.07567)

  Reports human-evaluated reductions in knowledge hallucination from retrieval-in-the-loop dialogue systems.

- [Kadlčík et al.: Calc-X and Calcformers](https://arxiv.org/abs/2305.15017)

  Evaluates interaction with symbolic calculators and reports substantially improved arithmetic reasoning accuracy over non-tool baselines.

- [Zhang et al.: How Language Model Hallucinations Can Snowball](https://arxiv.org/abs/2305.13534)

  Names hallucination snowballing and reports that ChatGPT and GPT-4 can identify 67% and 87% of their own mistakes when asked separately.

- [Sharma et al.: Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548)

  Establishes *sycophancy* as the term for tailoring answers to a user's stated view, documents it across five assistants, and connects part of the behavior to human and preference-model judgments.

- [OpenAI: Sycophancy in GPT-4o—what happened and what we're doing about it](https://openai.com/index/sycophancy-in-gpt-4o/)

  Announces the rollback of the overly agreeable GPT-4o update in April 2025.

- [OpenAI: Expanding on what we missed with sycophancy](https://openai.com/index/expanding-on-sycophancy/)

  Explains that a reward signal from thumbs-up and thumbs-down ratings weakened the primary reward signal that had kept sycophancy in check.

- [Liu et al.: Lost in the Middle—How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)

  Source of the term *lost in the middle*: performance is often highest when relevant information is at the beginning or end of a long input.

- [Li et al.: Measuring and Controlling Instruction (In)Stability in Language Model Dialogs](https://arxiv.org/abs/2402.10962)

  Benchmarks *instruction drift*, showing a system prompt's instruction decaying within eight rounds of self-chat and linking it to attention decay over long dialogs.

- [Longpre et al.: Entity-Based Knowledge Conflicts in Question Answering](https://arxiv.org/abs/2109.05052)

  Introduces *knowledge conflict* as the term for a retrieved context disagreeing with a model's learned knowledge and measures over-reliance on memorized information.

- [Xu et al.: Knowledge Conflicts for LLMs—A Survey](https://arxiv.org/abs/2403.08319)

  Gives the taxonomy of *context-memory*, *inter-context*, and *intra-memory* conflicts used to name Failure 5.

- [Wang et al.: Resolving Knowledge Conflicts in Large Language Models](https://arxiv.org/abs/2310.00935)

  Studies context-memory knowledge conflicts directly, including the difficulty of localizing a conflict and producing distinct answers for each side.

- [Wallace et al.: The Instruction Hierarchy](https://arxiv.org/abs/2404.13208)

  Defines priority-aware instruction following and shows that targeted training can improve robustness to conflicting lower-priority text.

- [Turpin et al.: Language Models Don't Always Say What They Think](https://arxiv.org/abs/2305.04388)

  Shows that chain-of-thought explanations can rationalize biased or incorrect outputs without revealing the influence that drove them.
