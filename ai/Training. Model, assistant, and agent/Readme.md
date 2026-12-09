# Training. Model, assistant, and agent

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**The assistant is the application you talk to. The model generates its replies. An agent lets the model choose the next action, see the result, and decide how to continue toward a goal.**

Why does this matter? Most beginner confusion comes from mixing these parts up. “The model ran my tests” is wrong: ordinary code ran them. “The model remembers me” is wrong too: the application saved something and sent it again. Once you can name the part that does each job, you can tell whether a claim is plausible.

**One line to remember:** the model *writes*, the runtime *runs*, tools *act*, and saved state *keeps*.

The running example: you type “What is 18 × 22? Use the calculator.” You see one answer, but behind it the model asks for a calculation, a calculator does the arithmetic, and the application passes the result back.

**The four questions:**

1. [When does an assistant use an agent?](#1-when-does-an-assistant-use-an-agent)
2. [What does the model see on each call?](#2-what-does-the-model-see-on-each-call)
3. [Who does the arithmetic?](#3-who-does-the-arithmetic)
4. [Where does information go between turns?](#4-where-does-information-go-between-turns)

[**Advanced:** Workflow or agent?](#advanced-workflow-or-agent)

## 1. When does an assistant use an agent?

- The **assistant** is the application that receives your message and shows the answer, such as the Claude app.
- The **model** generates a reply from the input it receives, such as Claude Sonnet 5.5. A reply is either text for you or a request for an action.
- An **agent** is a system where the model chooses the next action. To spot one, ask: *who picks the next step, the developer's code or the model?*

Take a failing test.

1. **Fixed workflow.** A CI bot always runs the tests, asks the model to summarize the output, then stops. The developer chose that sequence in advance.
2. **Agent.** You ask Claude Code to fix the failure. After reading the test output, the model may open a source file, propose an edit, rerun one test, or ask you a question. Each result shapes the next choice.

Both designs can use the same model and tools, and both can sit behind the same chat window. An agent can also run with no chat window at all, for example as a scheduled job.

## 2. What does the model see on each call?

A **model call** sends the model some input and gets output back. Running the trained model this way is **inference** ([Inference. What happens when a model answers](../Inference.%20What%20happens%20when%20a%20model%20answers/Readme.md)). The input for one call is the **context**: instructions, the messages chosen for this call, and descriptions of the available **tools**. A tool is a program the model may ask to use, and a **tool call** is that request.

The code that does everything else is the **runtime**. It builds the context, calls the model, checks each tool call, runs the allowed ones, and puts their results into the next context. For a Java developer: the model is like a stateless function `String generate(List<Message> context)`, and the runtime is the service that calls it in a loop.

![assistant-system-map.svg](images/assistant-system-map.svg)

**How to read this map.** Start at Interface, where your message arrives, and follow the arrow down to the runtime. Everything inside the dashed box is the agent. Then follow the purple arrow from Tools back to the runtime: a tool result never goes straight to the model; it reaches it only on the next call.

The loop the runtime runs, as pseudo-code:

```text
context = instructions + messages + tool descriptions
loop:
    reply = model(context)               # one model call
    if reply is a tool call and allowed:
        result = run_tool(reply)         # the runtime runs it, not the model
        context += reply + result        # the next call sees the result
    else:
        show(reply) and stop
```

[Agents. Tool calls](../Agents.%20Tool%20calls/Readme.md) shows what the runtime checks before running a tool.

## 3. Who does the arithmetic?

**How to read this diagram.** Read top to bottom; each vertical line is one participant. Compare the two dashed arrows that return to the runtime from the right: the model sends back a *request*, and the calculator sends back a *number*.

![calculator-message-flow.svg](images/calculator-message-flow.svg)

1. **The user asks.** The runtime sends the question and the calculator's description to the model.
2. **The model requests the tool.** Its reply is `calculate(18, 22)`. Nothing has been computed yet.
3. **The calculator returns a result.** The runtime runs the calculator and gets `396`.
4. **The model answers.** The runtime calls the same model again, now with the result in the context. The model writes “18 × 22 = 396.”

So the calculator does the arithmetic, the runtime runs it, and the model only asks for it.

If the calculator returns an error, the runtime puts the error into the next context, and the model can fix its request or explain the failure. The run ends with an answer, a question for you, or a runtime limit such as a maximum number of calls ([Agents. Loop - act, observe, continue, stop](../Agents.%20Loop%20-%20act%2C%20observe%2C%20continue%2C%20stop/Readme.md)). To check what an agent says it did, look for the tool result that proves it.

## 4. Where does information go between turns?

Your next message is “Double that.” The model needs `396` to know what *that* means. Three places hold information, and each is like something you already know from Java.

| Place | What it holds | Java analogy | In this example |
| --- | --- | --- | --- |
| **Model weights** | Numbers learned in training | Compiled code | Unchanged by the chat; both calls use the same weights. |
| **Context** | Input for this one call | Method arguments | Must contain `396` for the model to double it. |
| **Saved state** | Chat history, notes, files kept by the application | A database | Holds the earlier answer; the runtime copies it into the next context. |

**How to read this diagram.** Start at Saved state and go clockwise: the runtime copies `396` into the context, the model replies, and the runtime saves the reply. The red panel shows the arrow that never exists: a chat does not write to the weights.

![context-between-turns.svg](images/context-between-turns.svg)

A long chat may not fit into one call, so the runtime picks recent messages, summarizes, or retrieves a record. The same copying is how an assistant “remembers” your name next week.

## Advanced: Workflow or agent?

Anthropic's guide *Building effective agents* draws the same line: workflows orchestrate the model and tools “through predefined code paths,” while agents “dynamically direct their own processes and tool usage.” Its advice is to find the simplest solution and add complexity only when needed.

| Choose | When | Cost |
| --- | --- | --- |
| **Workflow** | The steps are known in advance, such as “extract fields from each invoice, then validate them.” | Predictable time, cost, and behavior. |
| **Agent** | The next step depends on what the last one found, such as debugging an unknown failure. | More model calls, more latency, and a need for limits and checks. |

## Check your understanding

1. Two assistants use the same model and test runner. One always runs the tests and summarizes them. The other can inspect a file or run another test depending on what failed. Which one is an agent, and what tells you?

   <details>
   <summary>Answer</summary>

   The second one, because the model uses the failure to choose its next action. The first follows a sequence its developer fixed in advance. Both can show their answers in a chat.

   </details>

2. The first model call includes the calculator's description. Why is that enough to request a calculation, and what must happen before the model can use the result?

   <details>
   <summary>Answer</summary>

   The description tells the model which tool exists and what inputs it takes. The runtime must run the calculator and put the returned value into the context of a later model call.

   </details>

3. A coding assistant says “the tests passed.” Its first model reply requested a test run. What would you check before trusting it?

   <details>
   <summary>Answer</summary>

   The test runner's output for that run. A request to run tests shows only what the model asked for, just as `calculate(18, 22)` alone does not show the answer.

   </details>

4. Yesterday's chat contains `396`. Today you open a new chat and type “Double that.” How could the assistant know the number, and what should it do if it cannot?

   <details>
   <summary>Answer</summary>

   The application could retrieve the earlier exchange from saved state and put it into the current context. The weights do not change. If nothing in the context identifies the number, the assistant should ask which number you mean.

   </details>

5. Every night a job reads each new invoice, asks a model to extract the total, and saves it. Should this be an agent?

   <details>
   <summary>Answer</summary>

   No. The steps are the same for every invoice, so a fixed workflow is simpler, cheaper, and more predictable.

   </details>

# Sources

- [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [Anthropic — Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Anthropic — Claude Code overview](https://code.claude.com/docs/en/overview)
- [OpenAI — Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
