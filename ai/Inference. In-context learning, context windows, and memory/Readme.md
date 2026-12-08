# Inference. In-context learning, context windows, and memory

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A model can use examples, notes, and documents in its current input without being retrained. Anything it should “remember” has to be put back into that input on the call where it is needed.**

Why does this matter? It explains three things that surprise most first-time users. A chatbot can follow a format you showed it a minute ago, yet forget a fact you told it yesterday. A system that looks up documents and adds them to the question, often called RAG, can answer from documents the model never saw in training, even though nothing about the model changed. And a very long chat can start to lose early details, even though the model’s capacity has not shrunk.

All three come from one rule. The model’s **weights**, the numbers it learned in training, stay fixed while it answers. The only thing that changes from one call to the next is the text the application sends. So every kind of “learning” or “memory” in this article is really a way of choosing what goes into that text.

This article follows one small question through every section. You ask, “How do I build this project?” The chat application might send those words alone, or it might add a saved note saying the project uses Maven, the Java build tool. Your question is identical in both cases. The information available for answering it has changed.

Real tools work this way. Claude Code reads a project file called `CLAUDE.md` at the start of every session, so a line such as “Build with `mvn package`” reaches the model without you repeating it. The Claude API offers a memory tool that lets the model ask your application to save notes and read them back later. Sections 5 to 7 show both.

[**Prerequisites:** Tokens, model calls, and why the model forgets](#prerequisites-tokens-model-calls-and-why-the-model-forgets)

**The seven questions:**

1. [What goes into one model call?](#1-what-goes-into-one-model-call)
2. [How can examples teach a pattern?](#2-how-can-examples-teach-a-pattern)
3. [What changes inside the model?](#3-what-changes-inside-the-model)
4. [How much context can fit?](#4-how-much-context-can-fit)
5. [How does a saved note help on a later call?](#5-how-does-a-saved-note-help-on-a-later-call)
6. [How does retrieval help answer a question?](#6-how-does-retrieval-help-answer-a-question)
7. [How does a summary make room?](#7-how-does-a-summary-make-room)

[**Advanced:** Examples, retrieval, memory, or fine-tuning?](#advanced-examples-retrieval-memory-or-fine-tuning)

## Prerequisites: Tokens, model calls, and why the model forgets

A **token** is the unit a model reads and writes. A short common word is often one token, and a longer or rarer word can be split into several. Limits and prices are counted in tokens, not characters or words. [Internals. Tokens and tokenization](../Internals.%20Tokens%20and%20tokenization/Readme.md) shows how text splits.

A **model call** is one request to the model, usually one HTTP request to an API. The model keeps nothing between calls. When a chat seems to remember your earlier message, it is because the application sent that message again.

Here is a second chat turn with the Claude API in Python. The `messages` list carries the whole conversation so far, not just the newest question:

```python
import anthropic

client = anthropic.Anthropic()

messages = [
    {"role": "user", "content": "This project uses Maven."},
    {"role": "assistant", "content": "Understood. I'll suggest Maven commands."},
    {"role": "user", "content": "How do I build this project?"},
]

reply = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=500,
    messages=messages,
)
```

If the application sent only the last message, the model would see “How do I build this project?” with no evidence about Maven. Chat apps such as claude.ai do this resending for you behind the scenes, which is why it is easy to miss.

If you build Java web services, you already know this pattern. It is a stateless REST endpoint with no `HttpSession`: the server forgets you between requests, so the client sends everything the handler needs each time. [Agents. Loop - act, observe, continue, stop](../Agents.%20Loop%20-%20act%2C%20observe%2C%20continue%2C%20stop/Readme.md#2-what-does-the-next-model-call-know) uses the same comparison for agents.

## 1. What goes into one model call?

The **application**, the program around the model, assembles the input. It can include a **system prompt** (standing instructions such as “You are a build assistant”), your question, examples, selected earlier messages, passages from a document, and descriptions of tools the model may use. Together these form the starting **context**, the information the model can use on this call. As it writes a reply, the words it has generated also become part of the context for what comes next.

![where-this-fits.svg](images/where-this-fits.svg)

Find “Assemble context” on the map, then read the three boxes along the bottom. The note “This project uses Maven” starts outside the call. When the application includes it with the question, the model has a reason to suggest a Maven command for *this* project. If the question goes in alone, the model might still guess Maven, but the question gives it no evidence that this project uses it.

Why does this step deserve its own article? Because it is the one part of a request that you, as the application’s author, fully control. The weights are fixed, and token selection follows from the scores. What reaches “Assemble context” decides what the model can know.

## 2. How can examples teach a pattern?

**In-context learning** is when a model uses information in its input to work out the task you want it to perform. A **demonstration** shows one input paired with its desired output. Try the unfinished pair in the diagram before looking at the answer on the right.

![learning-from-examples.svg](images/learning-from-examples.svg)

The demonstrations are “red ball → ball, red” and “blue car → car, blue.” For “green bike,” the intended answer is **“bike, green.”** The examples show both the order of the words and the comma.

Count the completed pairs to distinguish three common setups. **Zero-shot** gives the instruction without a demonstration. **One-shot** adds one demonstration. **Few-shot** gives a small number, such as the two pairs above. “Green bike” is the question to answer, so it does not count as a third demonstration.

In an API call, demonstrations are often written as earlier turns of a pretend conversation. The model sees two finished exchanges, then the open question:

```python
messages = [
    {"role": "user", "content": "red ball"},
    {"role": "assistant", "content": "ball, red"},
    {"role": "user", "content": "blue car"},
    {"role": "assistant", "content": "car, blue"},
    {"role": "user", "content": "green bike"},
]
```

Why was this a big deal? The GPT-3 paper in 2020 showed that a 175-billion-parameter model could do many tasks from a few demonstrations in its input, “without any gradient updates or fine-tuning.” Before that, teaching a model a new task usually meant training it on that task. Today, few-shot examples are an everyday tool: teams use them to fix an output format, show what a good label looks like, or demonstrate a tone.

Examples have one weakness. A few examples may fit more than one rule, so the model can infer a different pattern from the one you meant. The intended rule is “noun first, then a comma and the description,” but “red ball → ball, red” also fits “move the first word to the end, after a comma.” For two-word inputs both rules agree. For “bright green bike” they split: one gives “bike, bright green” and the other “green bike, bright.” When the rule matters, state it in words as well, or pick examples that rule out the wrong readings.

## 3. What changes inside the model?

Read the three top panels from left to right. Follow the word-pair example through the first two and the project note through the third. The bottom panel shows which calculations can be reused.

![weights-context-and-storage.svg](images/weights-context-and-storage.svg)

1. **Weights** are the numbers the model learned during training. Ordinary inference, using the trained model to answer, keeps them fixed.
2. **Activations** are the working numbers the model computes from its input using those weights. Adding the word pairs changes that computation and can change how the model formats its answer.
3. **External memory** is information the application keeps outside the model, such as a saved project note. The note can survive the end of a call. It becomes evidence for a later answer when its contents reach that later call.

The examples leave the weights unchanged, so following the comma pattern once gives the model no lasting preference for it. To request that format tomorrow, the application can include the examples again or say “Put the noun first, then a comma and the color.” For how training changes the weights, see [Training. Training vs. Inference](../Training.%20Training%20vs.%20Inference/Readme.md).

The bottom panel shows a **cache**, which saves work the model has already done. A **key–value (KV) cache** holds numbers computed for earlier text so the model can use them as it writes the reply. A **prompt cache** can reuse that work across requests that start with the same text. To use the Maven note on a later call, the application still needs to include it in that call’s input. A cache saves time and money; it never adds information the input did not contain.

### Why can a fixed model follow a new pattern?

If the weights never change, how can the model “learn” a pair it has never seen? Part of the answer is that training taught it a general habit: look back through the input for something similar, and reuse what came after it. Researchers at Anthropic found a concrete version of this habit inside trained transformers and called it an **induction head**. It is built from **attention**, the step that lets each token pull information from earlier tokens (see [Internals. Attention](../Internals.%20Attention/Readme.md#2-what-do-queries-keys-and-values-do)).

![induction-head-copying.svg](images/induction-head-copying.svg)

Follow the two numbered arcs. In step 1, the current token “Build:” looks back for an earlier “Build:”. In step 2, the token that followed the earlier match, “mvn”, becomes the model’s guess for the next token. The two panels below say what came from where. The *habit* lives in the weights. *Which* token to match and *what* to copy come from this prompt, so a prompt that said “Build: gradle build” earlier would make the model guess “gradle” instead.

Keep the claim in proportion. Induction heads explain exact copying well. The researchers suggested that induction heads, including fuzzier versions that match similar rather than identical tokens, might be the mechanism behind most in-context learning in large models. They also called their evidence only a beginning, not a proof. The safe takeaway is the split in the diagram: training builds general look-back abilities, and the prompt supplies the specific pattern for this call.

## 4. How much context can fit?

The **context window** is the capacity available to a call, measured in tokens. Everything counts toward it: the system prompt, every message, tool descriptions, tool results, documents, and the reply the model is writing, including any hidden reasoning it produces first.

Instructions, history, retrieved notes, and the growing reply all use space. The diagram shows how much room remains after the application assembles the input.

![context-token-budget.svg](images/context-token-budget.svg)

1. **Count the input.** In this 4,000-token example, instructions use 600 tokens, selected history uses 1,400, and notes use 800. The model starts with **2,800 input tokens**.
2. **Leave room for the reply.** That leaves 1,200 tokens free. If the application reserves 1,000 for the reply, it can add only **200 more input tokens** and still keep that reserve. The dashed spaces are empty until filled.

Real windows are far larger than this toy one. Current Claude models such as Claude Opus 5.5 and Claude Sonnet 5.5 have a 1-million-token window, and other Claude models have 200,000 tokens. The arithmetic is the same at any size, and a big window fills faster than you might expect once an agent starts reading files and running commands. In Claude Code, the `/context` command shows how the current session’s window is being used, broken down by category.

Even if all 800 tokens of notes were cached, they would still count toward the 2,800 input tokens. Prompt caching changes what you pay for tokens, not whether they count. For how the model reuses work during a reply, see [Inference. Prefill and KV cache](../Inference.%20Prefill%20and%20KV%20cache/Readme.md). For reuse across calls, see [Inference. Prompt caching across requests](../Inference.%20Prompt%20caching%20across%20requests/Readme.md).

What does running out look like? If the input alone exceeds a Claude model’s window, the Messages API rejects the request with HTTP 400 and the message “prompt is too long.” On Claude 4.5 models and later, the input can fit and the window can still fill up as the model writes. If that happens, the API returns the partial reply with `stop_reason` set to `model_context_window_exceeded`.

Fitting is not the same as being used well. Anthropic’s documentation warns that as the token count grows, accuracy and recall degrade, which it calls **context rot**. A well-known study, “Lost in the Middle,” hid the answer to a question in one of many documents and moved it around. Models often did best when the relevant document came near the beginning or the end of the input, and noticeably worse when it sat in the middle. So a bigger window is not a reason to send everything. Send what the question needs, and put the most important material where it is easy to find.

## 5. How does a saved note help on a later call?

**Memory**, for a model, means **external memory**: storage the application controls, such as a file or a database row. The diagram follows the Maven note from that storage into a later call. Saving it and using it can happen days apart.

![memory-into-context.svg](images/memory-into-context.svg)

1. **Save.** When you say “This project uses Maven,” the application can write that fact to a project note. A reply saying “I’ll remember” is not evidence that a write happened.
2. **Use.** When you later ask how to build the project, the application can select the Maven note and include it with the question. A note about a different project that uses Gradle can stay in storage.

Two real systems show each half of the diagram.

- **Claude Code’s `CLAUDE.md`.** You write project instructions in this file, such as “Build with `mvn package`. Run tests with `mvn test`.” Claude Code loads it into the context at the start of every session. Its documentation is explicit that the file is context, not enforced configuration: Claude reads it and tries to follow it, but nothing forces compliance. Claude Code also keeps **auto memory**, notes Claude writes for itself, and loads the first 200 lines or 25 KB of its `MEMORY.md` index at session start.
- **The Claude API memory tool.** The model can ask to `view`, `create`, or edit files under a `/memories` directory, using ordinary tool calls. The tool runs on the client side: your application performs each file operation and decides where the data really lives. A later conversation sees the same notes only if your application serves the same store.

In both systems, the write is a real file operation you could inspect, and the read is text placed into the input. Nothing is stored in the model.

An old message can still be visible when you scroll up even if the application left it out of today’s model input. To tell whether a reply had access to a fact from the chat, check what information reached that call.

## 6. How does retrieval help answer a question?

**Retrieval-augmented generation (RAG)** gives the model source material selected for the question it is answering. For the Maven project, a note naming the build tool is a clue. The project’s build guide can supply the exact command.

![retrieval-augmented-generation.svg](images/retrieval-augmented-generation.svg)

1. A **retriever** searches the available material for passages relevant to “How do I build this project?”
2. The application includes a selected passage with the question. In this example, the guide says “Package with `mvn package`.”
3. The model can now answer “Run `mvn package`” using that passage.

RAG is a pattern in the application, not a mode of the model. The retriever is ordinary code: a keyword search, a database query, or a search over **embeddings**, lists of numbers that place similar texts close together (see [Internals. Embeddings and position information](../Internals.%20Embeddings%20and%20position%20information/Readme.md#5-how-retrieval-embeddings-find-a-passage)). Telling a chatbot to “use RAG mode” changes nothing unless the application around it actually searches and inserts text. The model receives the same kind of input it always does: more text in the context.

How is this different from memory in section 5? Mechanically, it is not: both put stored text into the input. The difference is where the text comes from. Memory holds facts saved from earlier conversations, usually a small set of notes. RAG searches a larger body of documents, such as a company wiki, for each new question. [RAG pipeline](../RAG%20pipeline/Readme.md) covers the components in more detail.

If the answer gives the wrong command, inspect the passage that actually reached the model. The search may have missed the guide or found an outdated version. If the current guide was supplied, the model may have misread it.

## 7. How does a summary make room?

**Compaction** replaces part of a long conversation with a shorter summary for a later call. Recent messages can stay alongside it. Compare what survives in the two excerpts.

![context-compaction.svg](images/context-compaction.svg)

The diagram shows a few lines from a 2,500-token conversation and a few lines from its 400-token summary. The summary keeps “Maven project” and “release v2.1” while freeing **2,100 tokens** for other input or output in the same window.

The summary leaves out “Call Dana before the release.” If the next question is “Who needs a call?”, the summary alone cannot supply Dana’s name. If the application kept the original history or a separate reminder, it can retrieve the missing detail and include it in the new input. For how a model can request that lookup, see [Agents. Tool calls](../Agents.%20Tool%20calls/Readme.md).

Claude Code shows this trade-off in practice. It compacts automatically as a session nears its window limit, and you can run `/compact` yourself with a focus, such as `/compact focus on the build failure`, to steer what the summary keeps. After compaction, Claude Code reloads the project-root `CLAUDE.md` from disk, so instructions written there survive. An instruction you only typed in the chat is summarized with everything else and can disappear. Its documentation gives the fix: move instructions that must persist into `CLAUDE.md`. In the terms of this article, that turns a fragile chat message into external memory that is read back after every summary.

The Claude API offers the same tools for your own applications. Server-side compaction summarizes older turns when a conversation nears the limit, and context editing can clear old tool results that are no longer needed. Anthropic suggests pairing compaction with the memory tool: compaction keeps the active context small, and memory keeps what must survive the summary.

## Advanced: Examples, retrieval, memory, or fine-tuning?

Sections 2 to 7 described four ways to get information into a model call. A fifth option, **fine-tuning**, works differently: it trains the model further, so the information ends up in the weights. Here is how they compare.

| Approach | Where the information lives | Weights change? | Good for | Watch out for |
| --- | --- | --- | --- | --- |
| Examples in the prompt | This call’s input | No | Output format, labels, tone | Costs tokens on every call; a few examples can fit the wrong rule |
| Whole document in the prompt | This call’s input | No | One-off questions about a document that fits | Cost per call, context rot, lost in the middle |
| Retrieval (RAG) | A searchable document store | No | Large or changing knowledge, such as a wiki | The search can miss or return an outdated passage |
| Memory | The application’s note store | No | Facts that should carry across sessions | Notes go stale; they help only when read back |
| Fine-tuning | The model’s weights | Yes | Consistent behavior or style across many calls | Needs training data and time; slow to update when facts change |

The first four rows share one property: changing the information is as cheap as editing text. Fix a wrong note or update the build guide, and the next call sees the change. That is why most applications reach for them first. For how fine-tuning changes weights, see [Training. Supervised fine-tuning](../Training.%20Supervised%20fine-tuning/Readme.md).

Cost is often what decides between “send the whole document” and “retrieve a passage.” Suppose the project documentation is 200,000 tokens and you ask 1,000 questions a day. At Claude Sonnet 5.5’s list price of $2 per million input tokens:

```text
Whole documentation each time:  200,000 tokens × $2 / 1,000,000 = $0.40 per question
                                 × 1,000 questions                 = $400 per day

Retrieved passages only:           3,000 tokens × $2 / 1,000,000 = $0.006 per question
                                 × 1,000 questions                 = $6 per day
```

Prompt caching narrows the gap when the same documentation starts every request. Cached input on that model is read at $0.10 per million tokens, so the 200,000-token prefix costs about $0.02 per question on a cache hit. Writing to the cache costs more than normal input, so the saving depends on how often the prefix is reused. [Agents. A complete agent request, explained at every level](../Agents.%20A%20complete%20agent%20request%2C%20explained%20at%20every%20level/Readme.md#advanced-which-setting-changes-which-level) shows where prompt caching fits among the other settings. Caching still does not shrink the window: those 200,000 tokens count against it on every call.

## Check your understanding

1. A chat app seems to remember that your project uses Maven. The API it calls keeps nothing between requests. Where does the “memory” come from?

   <details>
   <summary>Answer</summary>

   The application sends the earlier messages again with each new request, as in the `messages` list. The model reads the Maven message on this call because it was resent, not because the model stored it.

   </details>

2. Two people type “How do I build this project?” Only one request includes the note “This project uses Maven.” Why does that request give the model a stronger basis for suggesting a Maven command?

   <details>
   <summary>Answer</summary>

   Its context identifies the tool this particular project uses. The other request contains the same question, but nothing in that question identifies Maven.

   </details>

3. A prompt contains “red ball → ball, red” and “blue car → car, blue,” then asks about “yellow cup.” How many demonstrations are there, and what answer follows the intended pattern?

   <details>
   <summary>Answer</summary>

   Two demonstrations make this a few-shot prompt. The intended answer is “cup, yellow.” The unanswered item is the test of the pattern.

   </details>

4. Your two examples are meant to teach “noun first, then a comma and the description.” Which input could expose a model that learned a different rule, and how would you prevent the confusion?

   <details>
   <summary>Answer</summary>

   An input with three words, such as “bright green bike.” The intended rule gives “bike, bright green,” while “move the first word to the end” gives “green bike, bright.” State the rule in words or add a three-word example that only the intended rule fits.

   </details>

5. The model starts using commas after you add the examples. Did its weights change? What explains the new behavior?

   <details>
   <summary>Answer</summary>

   No. The examples changed the input, which changed the working numbers, or activations, computed with the same weights. The model used the pattern for this answer.

   </details>

6. A prompt says “Build: gradle build” near the top and ends with “Build:”. Using the induction head picture, what is the model likely to predict next, and which part of that came from the weights?

   <details>
   <summary>Answer</summary>

   “gradle.” The weights supply only the habit of finding an earlier match and copying what followed it. The specific pair, “Build:” followed by “gradle,” comes from this prompt.

   </details>

7. A 4,000-token window already holds 2,800 input tokens. Can you add a 350-token note and still leave 1,000 tokens for the reply?

   <details>
   <summary>Answer</summary>

   No. Only 200 tokens are available beyond the reply reserve. Adding the whole note brings the planned total to 4,150. To keep the full reserve, shorten the input by at least 150 tokens.

   </details>

8. A model has a 1-million-token window, so a teammate pastes 40 documents into every request and puts the one that matters in the middle. What two problems should you expect?

   <details>
   <summary>Answer</summary>

   Every call pays for all those tokens, and accuracy can drop: recall degrades as the context grows, and information in the middle of a long input is used less reliably than information near the start or end. Send fewer documents and put the important one where it is easy to find.

   </details>

9. You can still see “This project uses Maven” in yesterday’s chat. Does that prove the model received it with today’s question? How could the application make it available?

   <details>
   <summary>Answer</summary>

   No. The visible chat and the current model input can differ. The application can include the earlier message or retrieve a saved project note and supply the relevant text.

   </details>

10. An assistant replies “Got it, I’ll remember that this project uses Maven,” but the request had no memory tool and the application wrote nothing. Will a new conversation tomorrow know about Maven?

    <details>
    <summary>Answer</summary>

    No. Saying “I’ll remember” is just generated text. Memory needs a real write, such as a memory tool call that the application performs or a line added to `CLAUDE.md`, and a later read that puts the note back into the input.

    </details>

11. Someone asks whether switching a chatbot into “RAG mode” makes the model learn the company wiki. What actually has to happen for RAG to work?

    <details>
    <summary>Answer</summary>

    The application must search the wiki for passages relevant to each question and put them into the input. The weights do not change, and the model learns nothing permanent. Without that search-and-insert step, “RAG mode” does nothing.

    </details>

12. The correct build guide is in storage, yet a RAG answer gives an old command. What would you inspect first to locate the mistake?

    <details>
    <summary>Answer</summary>

    Inspect the passage supplied with the question. A missing or outdated passage points to a problem finding or selecting the source. If the supplied passage contains the correct command, check how the answer used it.

    </details>

13. A 400-token summary replaces 2,500 tokens of history and omits the reminder to call Dana. How much room did compaction free, and how could a later answer recover the reminder?

    <details>
    <summary>Answer</summary>

    It freed 2,100 tokens within the same window. The application can retrieve the reminder from the original history or another saved note, if one exists, and include it with the later question.

    </details>

14. In Claude Code you typed “always run `mvn verify` before committing,” and after a `/compact` Claude stopped doing it. Why, and what is the durable fix?

    <details>
    <summary>Answer</summary>

    The instruction existed only in the conversation, so it was summarized and lost. Put it in the project-root `CLAUDE.md`, which Claude Code reloads from disk after compaction.

    </details>

15. Your build guide changes every week, and you want answers to use the current version. Would you choose fine-tuning or retrieval, and why?

    <details>
    <summary>Answer</summary>

    Retrieval. Updating the guide in the document store changes the next answer immediately. Fine-tuning would put the old guide into the weights and need another training run for every change.

    </details>

16. Your 200,000-token documentation goes into every request, 1,000 times a day, at $2 per million input tokens. What does that cost per day, and what are two ways to cut it?

    <details>
    <summary>Answer</summary>

    $400 per day. Retrieve only the relevant passages, about $6 per day at 3,000 tokens per question, or cache the documentation prefix so most requests read it at the cached rate.

    </details>

# Sources

- [Brown et al. — Language Models are Few-Shot Learners, especially Figure 2.1](https://arxiv.org/pdf/2005.14165#page=7)
- [Olsson et al. — In-context Learning and Induction Heads](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html)
- [Claude — Context windows and token accounting](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Claude — Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- [Claude — Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude Code — How Claude remembers your project](https://code.claude.com/docs/en/memory)
- [Claude Code — Explore the context window and compaction](https://code.claude.com/docs/en/context-window)
- [Anthropic — Selecting context, saving notes, and compacting history](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Lewis et al. — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Liu et al. — Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- [Hugging Face — How the key–value cache works](https://huggingface.co/docs/transformers/en/cache_explanation) · [vLLM — Reusing a prompt prefix across requests](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)
