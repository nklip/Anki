# Agents. Loop - act, observe, continue, stop

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**An agent loop repeats four moves until a task is done or a limit ends it: act through a tool, observe the result, decide whether to continue, and stop with a report the evidence supports.**

Why a loop at all? A single model call can only write text from the information it was given. It cannot see a file before it asks for it, and it cannot tell whether its own edit worked. A loop fixes both problems. After each action, the result goes back to the model, so the next decision rests on what actually happened rather than on a guess.

This is how real coding agents work. Claude Code describes its own work as three blended phases: gather context, take action, and verify results. Asked to “fix the failing tests,” it might run the tests, read the errors, read the source, edit it, and run the tests again. Each tool result decides the next step.

This article follows a much smaller job so that every step stays visible. You ask, “Change the meeting time in `notes.txt` from 10:00 to 11:00, then check the saved file.” A language model can suggest the edit. To carry it out, the application needs a tool that can change the file. To know when to stop, it needs evidence that the saved meeting time is 11:00.

The four moves in the title map onto the sections. Sections 3 to 5 **act** and **observe**: read, edit, and check the file. Section 2 explains how an observation reaches the next decision, which is how the loop can **continue**. Sections 6 and 7 cover the two hard parts: when to **stop**, and what to do when an action fails.

[**Prerequisites:** Model, runtime, tool, and one tool call](#prerequisites-model-runtime-tool-and-one-tool-call)

**The eight questions:**

1. [How does an agent loop work?](#1-how-does-an-agent-loop-work)
2. [What does the next model call know?](#2-what-does-the-next-model-call-know)
3. [Read the current meeting time](#3-read-the-current-meeting-time)
4. [Make the edit and interpret the receipt](#4-make-the-edit-and-interpret-the-receipt)
5. [Check the saved meeting time](#5-check-the-saved-meeting-time)
6. [When should the loop stop?](#6-when-should-the-loop-stop)
7. [When is a retry useful?](#7-when-is-a-retry-useful)
8. [How does an agent differ from a fixed workflow?](#8-how-does-an-agent-differ-from-a-fixed-workflow)

[**Advanced:** The whole run as API messages](#advanced-the-whole-run-as-api-messages)

## Prerequisites: Model, runtime, tool, and one tool call

Three parts share the work in every agent loop.

1. The **model** reads text and writes text. It can write “please read `notes.txt`,” but it cannot open the file itself.
2. The **runtime** is the application coordinating the task, sometimes called the **agent harness**. It sends each request to the model, checks what the model asks for, runs allowed tools, and decides when the run ends.
3. A **tool** is a function the runtime offers to the model, such as `read_file`. A **tool call** is the model’s structured request to run one, with a name and inputs.

If you think in Java, picture the model as a planner that returns a command object, and the runtime as the dispatcher that decides whether to execute it. The command does nothing until the dispatcher runs it.

Here is one tool call in the shape the Claude API uses, written as Python dictionaries. The model’s reply contains a `tool_use` block. The runtime runs the tool and answers in its next request with a `tool_result` block that repeats the same ID:

```python
# In the model's reply
{"type": "tool_use", "id": "toolu_01", "name": "read_file",
 "input": {"path": "notes.txt"}}

# In the runtime's next request to the model
{"type": "tool_result", "tool_use_id": "toolu_01",
 "content": "Meeting starts at 10:00."}
```

The ID matters when the model asks for several tools at once: each result must be matched to its request. Real IDs are longer, such as `toolu_01A09q90qw90lq917835lq9`. Later diagrams shorten them to labels like `T1`. [Agents. Tool calls](../Agents.%20Tool%20calls/Readme.md) covers tool definitions and the checks before a tool runs. [Agents. A complete agent request, explained at every level](../Agents.%20A%20complete%20agent%20request%2C%20explained%20at%20every%20level/Readme.md#2-which-machine-runs-each-step) shows which machine runs each part: with Claude Code, the runtime and file tools run on your computer, and the model runs in Anthropic’s data center.

## 1. How does an agent loop work?

![where-this-fits.svg](images/where-this-fits.svg)

Start at “Prepare context” and follow the arrows. A **model call** sends the model one request and gets back either a plain reply or a request for an **action**, such as reading a file. The runtime checks whether that action is allowed and, if so, runs the tool. The result comes back as an **observation**, information returned from the outside world. Follow the return arrow from “Control the loop” to “Prepare context”: the observation becomes part of the next model call.

Here are the four moves of the title on that map.

1. **Act.** The model requests a tool, and the runtime validates and runs it (“Validate and execute”).
2. **Observe.** The tool result is recorded and included in the next call (“Control the loop” back to “Prepare context”).
3. **Continue.** The model sees the result and requests another action. A missing-file result calls for a different next step from a read that finds the meeting at 10:00.
4. **Stop.** The model writes a final reply, or the runtime ends the run because of a limit (“Report the result”).

In code, the loop is short. This sketch follows the Claude API’s documented pattern. `run_allowed_tool` stands for your own code that checks permissions and runs the tool.

```python
messages = [{"role": "user", "content": "Change the meeting in notes.txt from 10:00 "
                                        "to 11:00, then check the saved file."}]

for turn in range(MAX_TURNS):                       # a limit, see section 6
    response = client.messages.create(model=MODEL, max_tokens=16000,
                                      tools=TOOLS, messages=messages)
    messages.append({"role": "assistant", "content": response.content})
    if response.stop_reason != "tool_use":          # stop: no tool requested
        break
    results = []
    for block in response.content:
        if block.type == "tool_use":                # act
            output = run_allowed_tool(block.name, block.input)
            results.append({"type": "tool_result", "tool_use_id": block.id,
                            "content": output})
    messages.append({"role": "user", "content": results})   # observe, then continue
```

Read it as a Java developer would read a `for` loop around a dispatcher. Each pass is one **turn**: one model call, plus the tools it asked for. Note who owns the loop. The model never decides to call itself again. It only asks for tools, and the runtime’s code decides whether to run them and whether to make another call. That is why limits, permissions, and logging can live in ordinary, testable code.

## 2. What does the next model call know?

**State** is the runtime’s working record for the whole task. It can hold the goal, earlier actions and results, work still to do, and the number of attempts left. **Context** is the information supplied to one particular model call.

![agent-loop.svg](images/agent-loop.svg)

The diagram takes a snapshot just after the edit. On the left, the record says the file originally contained 10:00, the edit tool returned “Saved,” and verification is pending. Two of four tool attempts remain. On the right, the runtime selects what the model needs for its next decision, including the goal, the tool result, and the available tools.

Why keep the two apart? Because the model keeps nothing between calls. Each request to the Claude API must carry the earlier messages again: the documented loop keeps the earlier messages and adds the newest reply and results at the end. A Java web developer knows this pattern from stateless HTTP. The server keeps the session (the state), but each request handler sees only what arrives with the request (the context). A result kept only in the runtime’s storage cannot guide the next call until the runtime puts it into the request.

The context grows with every turn. Claude’s Agent SDK documentation says so directly: the context window does not reset between turns, and every tool input and output accumulates. A long run can fill the window. Claude Code then **compacts** the history, replacing older messages with a summary, and instructions from early in the conversation may be lost. That is why Claude Code recommends keeping lasting rules in a `CLAUDE.md` file, which is sent again with every request. [Agents. Context engineering for long-running agents](../Agents.%20Context%20engineering%20for%20long-running%20agents/Readme.md) shows how to choose what survives.

## 3. Read the current meeting time

![read-current-state.svg](images/read-current-state.svg)

Start at the beginning of the example, in the left box. The user has named the file and the new time, but nobody has seen the file yet. To find out what it actually says, the model requests `read_file` with `notes.txt` as its input, as in the middle box. The runtime checks and runs it, and the tool returns the line “Meeting starts at 10:00.”

Reading changes what the agent knows. The file itself still says 10:00. The runtime records that line and includes it in the next model call, so the model can identify the exact text to edit.

Why not skip the read and edit straight away? The model has never seen this file. It might guess “Meeting at 10:00” when the file says “Meeting starts at 10:00,” or miss that the file mentions 10:00 twice. Edit tools usually need the exact text to replace, so a guess produces a failed edit or, worse, a change in the wrong place. One read turns a guess into an observation.

## 4. Make the edit and interpret the receipt

![edit-and-observe.svg](images/edit-and-observe.svg)

Read the three boxes from left to right. The first shows the observed time and the requested time. In the second, the model asks to replace 10:00 with 11:00 on the meeting line. The runtime checks the request, and the edit tool writes the change. The third box shows the tool’s reply, shortened here to “Saved.”

Claude’s text editor tool is a real example of such an edit. Its `str_replace` command takes the exact old text and the new text, which is why the read in [§3](#3-read-the-current-meeting-time) mattered:

```python
{"type": "tool_use", "id": "toolu_02", "name": "str_replace_based_edit_tool",
 "input": {"command": "str_replace", "path": "notes.txt",
           "old_str": "Meeting starts at 10:00.",
           "new_str": "Meeting starts at 11:00."}}
```

The application runs this command on its own files. Anthropic’s documentation suggests these replies:

1. **Success:** “Successfully replaced text at exactly one location.”
2. **No match:** “Error: No match found for replacement. Please check your text and try again.”
3. **Several matches:** “Error: Found 3 matches for replacement text. Please provide more context to make a unique match.”

An error result is sent with `"is_error": true`. A reply like this is **feedback** about the action, and it is just as useful when it reports failure. After “Found 3 matches,” the model can continue by sending a longer `old_str` that includes the words around the time. That is observe and continue in miniature.

After “Saved,” the runtime can record “edit reported saved.” The user also asked for a check of the saved file, and that check is still pending.

## 5. Check the saved meeting time

![verify-and-stop.svg](images/verify-and-stop.svg)

**Verification** means comparing the observed result with the user’s goal. Here the relevant evidence is the meeting line in a fresh read of `notes.txt`. Follow the branch that matches what the read returns.

1. **“Meeting starts at 11:00.”** The saved line matches the requested time. The agent can stop and report, “I reread `notes.txt` and confirmed the meeting starts at 11:00.”
2. **“Meeting starts at 10:00.”** The check found the old time. The agent can investigate the edit if another action is allowed. If it must stop, it can report, “The edit tool returned ‘Saved,’ but the file still reads 10:00.”

Why read again after “Saved”? The receipt describes what the tool believes it did. The fresh read shows what is in the file now. They can differ: the edit may have gone to another `notes.txt` in a different folder, or a text editor that still had the old version open may have saved it over the change. Anthropic’s guidance on building agents makes the same point: an agent needs “ground truth” from the environment at each step. For code, the ground truth is usually a test run. Claude Code’s “fix the failing tests” loop ends by running the tests again, because only a fresh run says anything about the edited code.

## 6. When should the loop stop?

A loop can end in two ways. The model can decide it is finished, or the runtime can end the run for it.

The model signals its decision through the response’s **`stop_reason`**. The loop in [§1](#1-how-does-an-agent-loop-work) continues only on `tool_use`. These are the values the Claude API documents:

| `stop_reason` | What it means | What the runtime does |
| --- | --- | --- |
| `tool_use` | The model is requesting a tool | Run it, send the result, call again |
| `end_turn` | The model finished its reply | Leave the loop and deliver the reply |
| `max_tokens` | The reply hit the `max_tokens` limit | Treat it as cut short: continue it or report that it is incomplete |
| `model_context_window_exceeded` | The reply filled the context window | Treat it as cut short |
| `stop_sequence` | The model wrote one of your stop strings | Handle as your application defines |
| `pause_turn` | A tool that runs on Anthropic’s servers paused a long turn | Send the reply back unchanged to let it continue |
| `refusal` | The model declined the request | Do not run anything; report or retry on another model |

One trap: `end_turn` means the model stopped writing, not that the task succeeded. A final reply can say “I could not verify the change.” The runtime should deliver that honestly, not label it a success.

The runtime’s own limit is a **budget**, a cap on what a run may use, such as turns, elapsed time, money, or tool attempts. Anthropic recommends stopping conditions “such as a maximum number of iterations to maintain control.” Claude’s Agent SDK offers two: `max_turns` and `max_budget_usd`. When either is reached, the run ends with the result `error_max_turns` or `error_max_budget_usd`. The SDK documentation traces “Fix the failing tests in auth.ts”: run the tests, read two files, edit and rerun the tests, then a final reply. That is four turns, so `max_turns=2` would have stopped the run before the edit.

![budget-and-stopping.svg](images/budget-and-stopping.svg)

The diagram uses a toy budget of four tool attempts, and a failed attempt counts too. Read, edit, and verify use three attempts, so `4 − 3 = 1` remains. If the read confirms 11:00, the task is complete and the last attempt can go unused. If two files have the same name and the agent cannot tell which one the user meant, it can pause and ask for the intended file. If time runs out or the user cancels, it must stop and report what it has checked and what is unfinished. An edit already saved can remain on disk even if the run ends before verification. Claude Code can undo its own file edits with checkpoints, but changes to outside systems such as databases or deployments cannot be rolled back that way.

## 7. When is a retry useful?

A **retry** means trying an operation again. The right response depends on what went wrong and whether the first attempt might already have changed something. Compare the three cases in the diagram.

![retry-decisions.svg](images/retry-decisions.svg)

1. **A read fails during a brief outage.** Waiting and trying the read again may work once the service recovers. That retry uses another attempt.
2. **The requested path is `notes.tx`.** If the intended file is `notes.txt`, correct the path. Repeating the same typo would look for the same missing file.
3. **The edit request times out.** A **timeout** means the runtime stopped waiting for a reply. The write may already have happened. Read the meeting line first. If it says 11:00, that read can also serve as verification. If the outcome is still uncertain, check the status of the first attempt before issuing another edit.

The third case is the one people get wrong. Amazon’s Builders’ Library puts it plainly: a timeout or failure does not necessarily mean that side effects have not happened, so APIs with side effects are not safe to retry unless they provide **idempotency**, meaning a repeat has no extra effect. Repeating a successful “add a line” edit after its reply was lost would add the line twice. Payment services guard against this with an idempotency key. Stripe accepts an `Idempotency-Key` header and answers a repeated key with the saved result of the first request instead of performing the operation again. [Agents. Reliability - evaluation and execution boundaries](../Agents.%20Reliability%20-%20evaluation%20and%20execution%20boundaries/Readme.md#6-how-to-retry-a-request-without-creating-a-duplicate) shows how that works.

Two more rules keep retries from making things worse.

1. **Bound them and space them out.** Amazon recommends limiting the number of retries and waiting longer after each one, with some randomness (backoff with jitter), so many clients do not all retry at once. A Spring Retry or Resilience4j policy in Java does the same job.
2. **Retry at one layer only.** The Anthropic Python SDK already retries connection errors, timeouts, rate limits (HTTP 429), and server errors up to two times by default. An agent loop that also retries every failed model call multiplies the attempts. Amazon’s advice is to retry at a single point in the stack.

The model can retry too. When a tool result arrives with `"is_error": true`, Claude may request the same tool again, which is why the Claude API documentation tells you to limit how many retries your loop allows.

## 8. How does an agent differ from a fixed workflow?

A **fixed workflow** follows paths written in code. In a **model-directed agent loop**, the model chooses the next action using what it has observed. Anthropic’s definitions draw the same line: workflows orchestrate models and tools “through predefined code paths,” while agents “dynamically direct their own processes and tool usage.” Both can use the same tools, and both can have branches, retries, and limits.

![workflow-vs-agent.svg](images/workflow-vs-agent.svg)

Use “file not found” to compare the two rows. If code says “try the backup folder whenever this path is missing,” the fallback is part of a fixed workflow, like an `if` branch in a Java service. If the model reads the error, considers the available tools, and chooses to search for the file, that decision is model-directed. In both cases the runtime enforces file permissions, and completing the task still requires checking the saved meeting time.

Which should you build? Anthropic recommends the simplest solution that works. Workflows give predictability for well-defined tasks, and agents pay off when the steps cannot be known in advance.

1. **Workflow.** Every night, change “10:00” to “11:00” in 500 files with the same layout. A script with a fixed read-replace-check sequence is cheaper, faster, and easier to test.
2. **Agent.** “Move my Tuesday meeting to 11:00 wherever it is written.” Nobody knows in advance which files mention it or how, so the next step depends on what each search and read returns.

Many real systems mix the two. A CI pipeline that runs the tests on every commit is a fixed workflow. Inside it, an agent might be asked to fix a failing test, and that repair is model-directed.

## Advanced: The whole run as API messages

Put the earlier sections together and the run becomes one list of messages. The runtime keeps appending to it and sends the whole list with every call.

![run-as-messages.svg](images/run-as-messages.svg)

Read the diagram from top to bottom. Message 1 is the request. Each assistant row is one model reply, and the box to its right shows its `stop_reason` and what the runtime did next. The three `tool_use` replies are the read, the edit, and the verification read, each followed by a user message carrying the tool result. Message 8 is plain text with `end_turn`, so the loop leaves. The fourth call received all seven earlier messages, which is how it knew the edit had been saved and checked.

The sketch in [§1](#1-how-does-an-agent-loop-work) handled only the happy path. A runtime you would trust with real files also handles the other endings from [§6](#6-when-should-the-loop-stop) and the failures from [§7](#7-when-is-a-retry-useful):

```python
def run_agent(messages):
    for turn in range(MAX_TURNS):
        response = client.messages.create(model=MODEL, max_tokens=16000,
                                          tools=TOOLS, messages=messages)
        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason == "end_turn":
            return final_text(response)            # may still report unverified work
        if response.stop_reason == "pause_turn":
            continue                               # server tool paused: send it back
        if response.stop_reason != "tool_use":     # max_tokens, refusal, ...
            return f"Stopped early: {response.stop_reason}"

        results = []
        for block in response.content:
            if block.type != "tool_use":
                continue
            try:
                output, failed = run_allowed_tool(block.name, block.input), False
            except ToolError as error:             # denied, missing file, timeout
                output, failed = str(error), True
            results.append({"type": "tool_result", "tool_use_id": block.id,
                            "content": output, "is_error": failed})
        messages.append({"role": "user", "content": results})

    return "Stopped: turn limit reached before the task finished."
```

Every request gets a result, even a failed one, because a missing `tool_result` would leave the model’s request unanswered. A failed tool becomes an observation the model can react to rather than an exception that kills the run. And every exit returns a report, so the user learns why the run ended.

Most loop failures in practice fall into a few patterns, each with a matching guard:

| What goes wrong | What you would see | Guard |
| --- | --- | --- |
| The model repeats the same failing call | The same tool error in turn after turn | Cap retries per call, and return clear error text |
| The run wanders on an open-ended task | Many turns and rising cost, with no finish | `max_turns`, a spending budget |
| The history outgrows the context window | `model_context_window_exceeded`, or forgotten instructions | Compaction, short tool outputs, lasting rules in `CLAUDE.md` |
| The agent claims success without checking | “Done!” with no fresh read or test run | A verification step before the final reply, such as a `Stop` hook in the Agent SDK |
| A timed-out write is repeated | Duplicate lines or records | Check the state first, or use idempotency keys |

## Check your understanding

1. A model replies, “I’ll edit `notes.txt`.” Has the file changed yet? Who actually performs the edit?

   <details>
   <summary>Answer</summary>

   No. That sentence describes an intention. The model must request the edit tool, and the runtime must allow and run it for the tool to change the file.

   </details>

2. In the loop code from section 1, which line decides whether the model gets called again: something the model does, or something the runtime does?

   <details>
   <summary>Answer</summary>

   The runtime does. The model only returns a reply with `stop_reason`. The runtime’s code checks for `tool_use`, runs the tools, appends the results, and goes round the `for` loop again. The model never calls itself.

   </details>

3. The runtime recorded “Saved,” but the next model call receives only the original user request. Is that call aware of the receipt? What context would help it decide what to do?

   <details>
   <summary>Answer</summary>

   No. The receipt is in the run’s state, but this call has not received it, and the model keeps nothing between calls. Include the receipt, the filename, and the user’s requirement to check the saved time so the model can request a verification read.

   </details>

4. A long run gets compacted, and afterwards the agent ignores a rule you gave in your very first message. What happened, and where should the rule live instead?

   <details>
   <summary>Answer</summary>

   Compaction replaced the early messages with a summary, and the rule did not survive it. Put lasting rules somewhere the runtime sends with every request, such as a `CLAUDE.md` file.

   </details>

5. The first read returns “Meeting starts at 10:00.” What has changed as a result of that read?

   <details>
   <summary>Answer</summary>

   The agent now has evidence of the current meeting time and knows which line to edit. The read left the file at 10:00.

   </details>

6. The edit tool answers “Error: Found 3 matches for replacement text.” Was this a wasted step? What can the model do next?

   <details>
   <summary>Answer</summary>

   No. The error is an observation: the text `10:00` appears in three places, so a bare replacement would be ambiguous. The model can continue with a longer `old_str` that includes the surrounding words, so it matches only the meeting line.

   </details>

7. The edit tool returns “Saved.” What can the runtime record now, and what task should it keep open?

   <details>
   <summary>Answer</summary>

   Record that the tool reported saving the edit. Keep the check of the saved meeting time open until a fresh read shows what is in the file.

   </details>

8. After “Saved,” a fresh read still shows 10:00. Can the agent report that the meeting moved to 11:00? What should it do with that result?

   <details>
   <summary>Answer</summary>

   No. The read shows that the saved meeting line still has the old time. Investigate if further work is allowed. If the run ends here, report the mismatch and the unfinished change.

   </details>

9. A response arrives with `stop_reason` set to `max_tokens`. Should the runtime deliver its text as the final answer?

   <details>
   <summary>Answer</summary>

   No. The reply was cut off at the token limit, so it may be missing its end, or a tool request may be incomplete. Continue the response or report that it is incomplete.

   </details>

10. With four tool attempts available, the first read fails. A second read succeeds, and the edit returns “Saved.” How many attempts remain, and how should the agent use them?

    <details>
    <summary>Answer</summary>

    One attempt remains. Both reads and the edit count, so three attempts are spent. Use the last one to read the saved meeting line. If it shows 11:00, report success. If the read fails, report that the edit was acknowledged and the time could not be verified.

    </details>

11. An edit times out before the runtime receives “Saved.” Should the agent immediately repeat it? What evidence could settle the question?

    <details>
    <summary>Answer</summary>

    No. The reply may have been lost after the tool wrote the file. Read `notes.txt` to see whether the meeting already says 11:00. If it does, the requested change is confirmed and another write is unnecessary.

    </details>

12. Your agent loop retries every failed model call three times, and it uses the Anthropic Python SDK with its default settings. A rate-limit error persists. How many requests could one model call produce, and what is the fix?

    <details>
    <summary>Answer</summary>

    Up to 12. Each of the loop’s four attempts lets the SDK make three (the original plus two retries). Retry at one layer only: rely on the SDK’s retries, or set `max_retries=0` and keep your own.

    </details>

13. Two systems both search for a missing file. One always searches a backup folder because its code prescribes that step. The other lets the model choose a search after reading the error. Which decision is model-directed?

    <details>
    <summary>Answer</summary>

    The second one. The model chose the search based on the error and its available tools. In the first system, the developer chose that branch in advance.

    </details>

14. You need to rename one field in 500 configuration files that all share the same layout. Would you build an agent or a fixed workflow?

    <details>
    <summary>Answer</summary>

    A fixed workflow. The steps are known in advance and the same for every file, so a script is cheaper, faster, and easier to test. An agent pays off when the next step depends on what each observation reveals.

    </details>

15. In the message-list diagram, how many model calls happened, how many tool results did the runtime send, and why does call 4 know the edit was checked?

    <details>
    <summary>Answer</summary>

    Four model calls and three tool results. Call 4 received all seven earlier messages, including the verification read’s result “Meeting starts at 11:00,” so the check is in its input.

    </details>

# Sources

- [Anthropic — Building effective agents, with definitions of workflows and agents, ground truth, and stopping conditions](https://www.anthropic.com/research/building-effective-agents)
- [Claude Code — How Claude Code works: gather context, take action, verify results; checkpoints](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Agent SDK — How the agent loop works: turns, max_turns, max_budget_usd, context growth, compaction](https://code.claude.com/docs/en/agent-sdk/agent-loop)
- [Claude — How applications handle tool requests and return results, including is_error](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
- [Claude — Stop reasons and how to handle them](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
- [Claude — Text editor tool: str_replace and its error messages](https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool)
- [Claude — Python SDK: automatic retries](https://platform.claude.com/docs/en/api/sdks/python)
- [Anthropic — Selecting context for an agent](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Strands Agents — The agent loop, conversation history, limits, and stop reasons](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/agents/agent-loop/)
- [AWS Builders’ Library — Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Stripe — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
