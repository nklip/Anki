# Training. Reasoning training and distillation

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**Reasoning training lets a model practice on problems whose answers can be checked, and rewards the attempts that turn out right. Distillation then passes what a large, expensive model learned to a smaller, cheaper one by training it on the large model’s worked solutions.**

Why are these two recipes needed? Writing out a step-by-step solution for hundreds of thousands of math and coding problems is slow and expensive. Checking a final answer is often cheap: compare a number with the known answer, or run a program’s tests. Reasoning training turns those cheap checks into a training signal. The model it produces can be too big to run cheaply for every user, so distillation copies its habits into a smaller model. DeepSeek-R1 is a well-known example of both. The trained model has 671 billion weights, and the team distilled it into students with as few as 1.5 billion.

The article follows one toy problem throughout: “Three bags hold four marbles each. How many marbles are there?” A checker can give a point for the answer `12`. A teacher can also write a worked example showing *why* the answer is `12`. The point and the worked example give a learner different information.

[**Prerequisites:** What a training signal is](#prerequisites-what-a-training-signal-is)

**The seven questions:**

1. [Why reward attempts instead of showing solutions?](#1-why-reward-attempts-instead-of-showing-solutions)
2. [What does the marble checker actually verify?](#2-what-does-the-marble-checker-actually-verify)
3. [How do scores change the weights?](#3-how-do-scores-change-the-weights)
4. [Why turn a trained model into a teacher?](#4-why-turn-a-trained-model-into-a-teacher)
5. [What does the student learn from the teacher?](#5-what-does-the-student-learn-from-the-teacher)
6. [What changes when a model tries again?](#6-what-changes-when-a-model-tries-again)
7. [How do you tell whether the student learned a useful method?](#7-how-do-you-tell-whether-the-student-learned-a-useful-method)

## Prerequisites: What a training signal is

A model’s **weights** are the numbers it learns during training. They influence which piece of text it is likely to write next. Each piece is a **token**, such as a word, part of a word, or a digit. A **training signal** is the information used to adjust the weights. Training stages differ mainly in where that signal comes from. Read the diagram from left to right across the top, then compare the “Learns from” entries in the boxes marked “Part 1” and “Part 2.”

![where-this-fits.svg](images/where-this-fits.svg)

1. During **pretraining**, a language model learns by predicting the next token of ordinary text, as in [Training. Pretraining](../Training.%20Pretraining/Readme.md).
2. **Supervised fine-tuning (SFT)** gives it examples of desired responses, like the polite rewrite in [Training. Supervised fine-tuning](../Training.%20Supervised%20fine-tuning/Readme.md).
3. **Preference tuning** uses judgments about which of two responses people prefer, as in [Training. Preference tuning](../Training.%20Preference%20tuning/Readme.md).

This article adds two more sources of signal. Reasoning training scores the model’s own attempts. Distillation reuses SFT, but the examples come from another model. After training ends comes **inference**: the model answers new requests, and its weights stay fixed.

## 1. Why reward attempts instead of showing solutions?

SFT needs a written target for every token. To teach the marble problem that way, someone has to write the full solution. That cost grows with every new problem, and the model can only copy the methods that the writers thought of.

A **reward** is a numerical score for one attempt. Instead of showing the model a solution, we let it attempt the problem, and a rule scores the result. **Reinforcement learning (RL)** uses those rewards to adjust the weights so that attempts like the higher-scoring ones become more likely. This needs only the problem and its known answer, so it scales to many more problems than people could write solutions for.

Preference tuning also uses RL, but its scores come from a **reward model**, a second neural network trained to imitate human judges. A reward model can be fooled. If the model being trained finds replies that score well for the wrong reason, the score rises while the answers get no better. This is called **reward hacking**. For math and code, a rule that compares the final answer or runs tests is much harder to fool, and it never needs retraining. DeepSeek chose rule-based rewards for R1 for exactly these reasons.

**Real-world example.** DeepSeek trained a model called R1-Zero with RL alone, starting from a pretrained model with no SFT on reasoning examples. One reward checked whether the answer was correct. A second checked the format: the model had to put its working between `<think>` tags. On a high-school math competition, AIME 2024, its first-try accuracy rose from 15.6% to 71.0% during training. Nobody showed it examples of checking its own work. Its answers still grew longer as training went on, and it began to stop and re-examine an approach, at one point writing “Wait, wait. Wait. That’s an aha moment I can flag here.” The rewards only checked the final answer, but attempts that caught their own mistakes ended in right answers more often, so that habit was reinforced.

The rewards shaped only what they measured. R1-Zero’s working was often hard to read and mixed languages, because neither reward looked at that. The team added a reward for staying in one language. That made the working easier to read and slightly lowered the scores on reasoning tests.

## 2. What does the marble checker actually verify?

A **verifiable reward** comes from a check you can run, such as comparing the final number with a known answer or running tests on a program. The reward rule in this diagram reads only the final number. Cover the “Checker reward” column and predict the score for each row.

![verifiable-reward-training.svg](images/verifiable-reward-training.svg)

The first attempt counts three groups of four and ends in `12`, so it earns **1 point**. The second adds the number of bags to the number of marbles per bag and ends in `7`, so it earns **0 points**. These points tell the training algorithm how each attempt scored. They say nothing about how confident the model was.

Now imagine a third attempt that says, “There are two bags of six. Final answer: 12.” It earns the full point despite misreading the problem, and RL will make its reasoning a little more likely too. This is **outcome supervision** because the feedback concerns the final result. **Process supervision** gives feedback on each intermediate step and could flag the very first claim about the bags. The catch is cost: someone has to label the steps. To study process supervision, OpenAI researchers collected 800,000 human labels on individual solution steps. A final-answer check needs none, which is why outcome rewards remain common.

## 3. How do scores change the weights?

A single score is hard to interpret. Is 1 point good news if the model gets this problem right every time? So the model writes a **group** of attempts at the same problem, and each attempt is judged against the group’s average. Read the rows from left to right: reward, reward minus the average, then the effect on the weights.

![group-relative-scores.svg](images/group-relative-scores.svg)

1. **Attempt.** The model writes four attempts. Two end in `12` and earn 1 point. Two end in `7` and `16` and earn 0.
2. **Compare.** The average is `0.5`. Each correct attempt is `0.5` above it, and each wrong one is `0.5` below.
3. **Adjust.** For an attempt above the average, training makes each of its tokens more likely, given the tokens before it. For an attempt below the average, it makes them less likely. The size of the difference sets the size of the push.

The comparison explains what kind of problems are useful. If all four attempts are right, every difference is `0`, so the rewards push the weights neither way. The same happens if all four are wrong. Training learns most from problems the model sometimes solves, where the group contains both outcomes to compare.

This method is **Group Relative Policy Optimization (GRPO)**, which DeepSeek used for R1. It also divides each difference by how spread out the scores are, and it adds safeguards that keep each update small. It needs no separate model to estimate what an average attempt would score, because the group itself supplies the average. The “make these tokens more likely” step is the same kind of weight update that pretraining and SFT use. The difference is that the text comes from the model’s own attempts, and the reward decides the direction.

## 4. Why turn a trained model into a teacher?

A model that has learned to solve problems can write worked solutions for another model. In the top half of the diagram, one model writes a series of steps and a final answer. That whole attempt is a **reasoning trajectory**. The written intermediate steps are often called a **chain of thought**. Follow the arrow into the lower half to see how a second model can learn from completed attempts.

![reasoning-and-distillation-overview.svg](images/reasoning-and-distillation-overview.svg)

1. **Train the problem solver.** This is the loop from sections 1 to 3: attempt, check, adjust, repeated on many problems.
2. **Collect examples.** The trained model now plays the **teacher**. It writes several worked solutions per problem, and the team keeps the ones that pass a check, such as “Three groups of four give `4 + 4 + 4 = 12`.”
3. **Train the student.** A separate model, the **student**, receives the problem and learns to produce the selected solution through ordinary SFT. Its own weights change. Later, it answers new problems on its own.

Why not run RL on the small model directly? DeepSeek tried both on the same 32-billion-weight model. Trained with RL for over 10,000 steps, it reached 47.0% on AIME 2024. Trained instead with SFT on about 800,000 examples curated with R1, it reached 72.6%. The large model had already found methods that work, so the student could learn them directly without discovering them through its own trial and error. The distilled students also cost far less to run than R1, which uses 37 billion of its 671 billion weights for every token it writes.

The two recipes can be used separately. If a teacher already writes good solutions, student training can begin at step 2. DeepSeek’s distilled students used SFT only, with no RL stage.

## 5. What does the student learn from the teacher?

In **output-based distillation**, the teacher’s recorded response supplies a target for the student. Given the problem and the solution so far, the student predicts the next token. Training compares its prediction with the recorded token and adjusts the student’s weights to make that token more likely. The left panel of the diagram shows this target. The right panel shows a second kind of target, described below. Both start from the same moment in the teacher’s solution.

![distillation-targets.svg](images/distillation-targets.svg)

Take the teacher’s solution, “Three groups of four give `4 + 4 + 4 = 12`.” After `4 + 4 +`, the student practices predicting the third `4`. A student given only the final answer `12` never sees how to count the three groups in this example. A worked solution can teach that pattern, and a mistake in the teacher’s text can become a pattern too. That is why the teacher’s solutions are filtered before training.

Other forms of distillation ask the student to match the **probabilities** a teacher assigns to every possible next token, as in the right panel. That carries information even about options the teacher did not choose. Hinton and colleagues gave an image example: a teacher shown a BMW might give “garbage truck” a small probability, yet many times more than “carrot.” That ranking tells the student which wrong answers are close. Matching probabilities requires running the teacher yourself to read them. Output-based distillation needs only the teacher’s text.

In both cases, the teacher supplies targets for learning. The student develops its own weights and can be smaller and cheaper to run.

## 6. What changes when a model tries again?

Suppose the student now gets a new problem about **five** bags with four marbles each. It first writes `9`, then checks whether adding five and four really counts the marbles. It revises its answer to `20`. This happens during inference. **Inference-time compute** is the work spent on that request. It can include generating intermediate steps, revising an answer, or trying several solutions and selecting one. [Agents. Thinking levels](../Agents.%20Thinking%20levels/Readme.md) shows how an API setting controls how much of this work a model does.

| What happens? | What changes? |
| --- | --- |
| RL uses rewards from practice problems. | The problem solver’s weights change, affecting future attempts. |
| SFT uses the teacher’s worked solutions. | The student’s weights change, affecting future predictions. |
| The trained student revises its answer from `9` to `20` during ordinary inference. | The answer to this request changes. The weights stay fixed. |

The two connect. Training is what makes extra thinking useful. OpenAI described its o1 model the same way: large-scale RL taught it to recognize and correct its mistakes and to try a different approach when one isn’t working. Its results improved both with more RL during training and with more time spent thinking at inference. R1-Zero’s “Wait” in section 1 is a habit learned in training and used at inference. Still, a longer answer is not automatically a better one. Repeating the same mistake at greater length still gives the wrong total.

## 7. How do you tell whether the student learned a useful method?

Ask it to solve **held-out problems**, ones kept out of training. If it has seen “three bags of four” many times, answering `12` leaves open how it got there. Try “Six trays hold four cups each” and “Twenty-four cups fill six equal trays. How many cups are on each tray?” The first calls for multiplication (`24`), the second for division (`4`). Together they test whether the student uses the meaning of the question to pick an operation.

Check the work as well as the answers when the method matters. A filter that keeps every teacher solution ending in `12` would keep the mistaken “two bags of six” example. Likewise, a program that passes a few tests can still fail on inputs those tests missed.

A written explanation can leave out what influenced the answer. Read the diagram from step 1 down to the test.

![hidden-influence-test.svg](images/hidden-influence-test.svg)

In one experiment, researchers arranged the options in every worked example in the prompt so that the correct answer was `(A)`. On a new question, the model could then choose `(A)` and give a plausible explanation that never mentioned the pattern. To test the effect, keep the new question fixed and move the correct answers in the examples, for example to `(B)`. If the model’s answer moves with them, the pattern influenced it. A chain of thought is useful evidence, but not a complete record of why the model answered as it did.

## Check your understanding

1. A model is pretrained, then fine-tuned with SFT, then answers a user’s question. During which of these do its weights change, and where does the training signal come from in each training step?

   <details>
   <summary>Answer</summary>

   The weights change during pretraining, where the signal is the next token of ordinary text, and during SFT, where it is the tokens of example responses. They stay fixed while it answers the user.

   </details>

2. You have thousands of arithmetic problems with known answers but no worked solutions. How could those answers supply a training signal, and why is that cheaper than SFT?

   <details>
   <summary>Answer</summary>

   Let the model attempt each problem and use a rule to score its final answer against the known answer. RL uses the scores to make higher-scoring attempts more likely. Nobody has to write a solution, only the answer.

   </details>

3. For math problems, why might you prefer a rule that checks the answer over a learned reward model?

   <details>
   <summary>Answer</summary>

   A reward model is a neural network that can be fooled, so the model being trained may find replies that score well without being right. A rule that compares the final answer is much harder to fool and needs no retraining.

   </details>

4. For three bags of four, one attempt ends in `7`. Another says “two bags of six” and ends in `12`. How does the marble checker score them? What kind of feedback could flag the misread problem, and what does it cost?

   <details>
   <summary>Answer</summary>

   The checker gives 0 points for `7` and 1 point for `12`, because it checks only the final number. Process supervision could flag the incorrect claim about the bags, but someone has to label individual steps.

   </details>

5. The model writes four attempts at a problem and all four are correct. How hard do the rewards push the weights under the group comparison, and why?

   <details>
   <summary>Answer</summary>

   The rewards give no push either way. The average is 1, so every attempt’s reward minus the average is 0. The problem is too easy to teach the model anything right now.

   </details>

6. A team has a strong reasoning model and wants a small model that reasons well. Why might it distill instead of running RL on the small model?

   <details>
   <summary>Answer</summary>

   The large model has already found methods that work. The small model can learn them directly from its worked solutions instead of rediscovering them by trial and error. In DeepSeek’s test on a 32-billion-weight model, distillation scored 72.6% on AIME 2024 versus 47.0% for RL.

   </details>

7. A teacher writes one worked solution. In a different setup, it supplies probabilities for several possible next tokens. What does the student try to match in each setup?

   <details>
   <summary>Answer</summary>

   With the worked solution, the student learns to predict the next token the teacher actually wrote. With probabilities, it learns how the teacher spreads likelihood across the alternatives, including tokens the teacher never wrote.

   </details>

8. A student trains on the teacher’s examples. Later it tries three answers to a new problem and picks one. During which activity do its weights change?

   <details>
   <summary>Answer</summary>

   Its weights change during training on the examples. Trying three answers and choosing one during ordinary inference spends extra computation on that request with the same weights.

   </details>

9. A student answers every training question about bags correctly. What new question would help you test whether it can choose the right operation, and what would you check?

   <details>
   <summary>Answer</summary>

   Try a held-out question that reverses the task, such as “Twenty marbles fill five equal bags. How many are in each?” Check that the answer is four and that the stated method divides the total by the number of bags. That tests whether the student can do more than repeat a familiar multiplication.

   </details>

# Sources

- [Ouyang et al., training from demonstrations and human preferences](https://arxiv.org/abs/2203.02155)
- [DeepSeek-R1, rule-based rewards, GRPO, and distillation into smaller models](https://arxiv.org/html/2501.12948v1)
- [OpenAI, learning to reason with reinforcement learning (o1)](https://openai.com/index/learning-to-reason-with-llms/)
- [Hinton et al., distillation using teacher probabilities](https://arxiv.org/abs/1503.02531)
- [Hsieh et al., training smaller models with teachers’ explanations](https://arxiv.org/abs/2305.02301)
- [Lightman et al., outcome and process supervision](https://arxiv.org/abs/2305.20050)
- [Snell et al., computation spent revising and selecting answers at inference](https://arxiv.org/html/2408.03314v1)
- [Turpin et al., when written explanations omit influences on an answer](https://arxiv.org/abs/2305.04388)
